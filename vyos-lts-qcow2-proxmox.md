# Building a VyOS qcow2 from source → Proxmox template

Research notes + copy-paste scripts for producing a VyOS disk image from
the official `vyos-build` toolkit and turning it into a Proxmox VM template.

---

## The one thing that makes this different from the Parrot recipe

The Parrot script you started from just `wget`s a ready-made `.qcow2`. **VyOS
does not work that way.** Since VyOS 1.4, only the **rolling release** (the
public `current` branch) ships free source and a public Debian package
repository. **The source and prebuilt packages for the numbered LTS releases
(1.4 "sagitta", 1.5 "circinus") are behind a paid subscription.**

So there is no free URL to download a VyOS *LTS* qcow2 from. You have three
honest options:

| Path | What you get | Cost | How |
|------|--------------|------|-----|
| **A. Build rolling `current`** | The in-development next-LTS codebase, branded `1.5-rolling-…`. Functionally the same software the LTS is cut from. | Free | Public branch + public package mirror. **This is the recommended free path and what the build script below does.** |
| **B. Build a real numbered LTS** | A genuine `1.4.x` / `1.5.x` image | Paid VyOS subscription | Clone the `sagitta`/`circinus` branch and point `--vyos-mirror` at your subscriber package mirror (the URL with your token). |
| **C. Community self-built LTS** | An LTS-equivalent you compile every component package for yourself, bypassing the subscriber `.deb` mirror | Free, lots of effort | Out-of-tree community tooling (e.g. `naa0yama/vyos-build-lts`). Not officially supported. |

The build step is therefore **mandatory** and is not a one-liner you can run on
the Proxmox node alone — it needs Docker and ~20–40 min. The workflow is two
stages:

1. **Stage 1 — Build the qcow2** on any Debian/Ubuntu host with Docker.
2. **Stage 2 — Import + templatize** on the Proxmox node (the Parrot-style
   pastable block).

---

## How the build actually works (verified against `vyos/vyos-build@current`)

* The build is driven by `./build-vyos-image <flavor>` inside the official
  `vyos/vyos-build` container.
* A **flavor** is a small TOML file in `data/build-flavors/`. The stock
  `generic.toml` is literally just:

  ```toml
  # Generic (aka "universal") ISO image
  image_format = "iso"
  ```

* `image_format` accepts `iso`, `raw`, `qcow2`, `ova`, `ovf`. Selecting
  `qcow2` builds the ISO internally, then converts it to a disk image.
* Relevant `build-vyos-image` flags (confirmed from the script's argparse):
  `--architecture {amd64,arm64}`, `--build-by`, `--version`, `--build-type`,
  `--disk-size <GB>` (disk size for non-ISO formats), `--reuse-iso <file>`
  (build extra formats from an existing ISO), `--vyos-mirror` (point at a
  subscriber mirror for LTS), positional `build_flavor`.
* A custom flavor can pull in extra packages with a top-level `packages` array,
  e.g. `packages = ["qemu-guest-agent"]` — this is how you bake in the Proxmox
  guest agent. (VyOS images already ship cloud-init support.)

---

## Stage 1 — Build the qcow2 (run on a Docker host)

Needs: Debian/Ubuntu, Docker, internet, ~15 GB free, ~30 min. Does **not** have
to be the Proxmox node (though it can be if Docker is installed there).

```bash
( set -e
BRANCH=current                       # free/public (rolling). For paid LTS use: sagitta (1.4) or circinus (1.5)
ARCH=amd64
BUILDER="me@example.net"
VMDISK_GB=10

# 1. Get the build toolkit (matches the package mirror of the same branch)
[ -d vyos-build ] || git clone -b "$BRANCH" --single-branch https://github.com/vyos/vyos-build
cd vyos-build

# 2. Define a Proxmox-friendly qcow2 flavor (qemu-guest-agent baked in)
cat > data/build-flavors/proxmox.toml <<'EOF'
# Proxmox-friendly qcow2: qemu guest agent baked in, cloud-init already present
image_format = "qcow2"
packages = ["qemu-guest-agent"]
EOF

# 3. Build inside the official container.
#    --privileged + /dev are needed because qcow2 creation uses loop devices.
#    For a PAID LTS build add:  --vyos-mirror "https://<your-subscriber-mirror>/"
docker run --rm --privileged \
  -v "$(pwd)":/vyos -v /dev:/dev -w /vyos \
  vyos/vyos-build:"$BRANCH" \
  bash -c "sudo ./build-vyos-image --architecture $ARCH --build-by '$BUILDER' --disk-size $VMDISK_GB proxmox"

# 4. Show the artifact
IMG=$(find build -maxdepth 1 -name '*.qcow2' | head -n1)
echo "BUILT: $(readlink -f "$IMG")"
)
```

The result lands in `vyos-build/build/vyos-<version>-<arch>.qcow2`. Copy it to
the Proxmox node, e.g.:

```bash
scp vyos-build/build/vyos-*.qcow2 root@proxmox:/var/lib/vz/template/iso/vyos.qcow2
```

---

## Stage 2 — Import to Proxmox + make a template (run on the PVE node)

Parrot-style, idempotent, self-contained. Point `QCOW` at the file you copied
over. Defaults to SeaBIOS/i440fx (VyOS is happy there); a UEFI variant is noted
below.

```bash
( set -e
VMID=9010
NAME=vyos
STORAGE=local-lvm
QCOW=/var/lib/vz/template/iso/vyos.qcow2     # the qcow2 you built in Stage 1

[ -f "$QCOW" ] || { echo "missing $QCOW"; exit 1; }
if qm status "$VMID" >/dev/null 2>&1; then qm destroy "$VMID" --purge; fi

qm create "$VMID" --name "$NAME" --memory 2048 --cores 2 --cpu host \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci --ostype l26 \
  --agent enabled=1 --serial0 socket --vga serial0
qm set "$VMID" --scsi0 "${STORAGE}:0,import-from=$QCOW"
qm set "$VMID" --ide2 "${STORAGE}:cloudinit"
qm set "$VMID" --boot order=scsi0
qm template "$VMID"
echo "TEMPLATE $VMID READY"
)
```

### Logging in — VyOS qcow2 has NO default user

The VyOS disk image ships with **no preconfigured account**, so you must seed
one via cloud-init before first boot, or you'll have no way in. Two ways:

* **Quick (Proxmox native fields)** — works for SSH key / password:
  ```bash
  qm set 9010 --ciuser vyos --cipassword 'changeme' --sshkeys ~/.ssh/id_ed25519.pub
  qm set 9010 --ipconfig0 ip=dhcp
  ```
* **Full VyOS config via cloud-init user-data** — VyOS's cloud-init also
  accepts `vyos_config_commands` (a list of `set …` config lines). Put a YAML
  snippet on the node and attach it:
  ```bash
  qm set 9010 --cicustom "user=local:snippets/vyos-user.yaml"
  ```
  Keep network config out of user-data; let Proxmox's `--ipconfig0` handle it.

Then clone the template normally (`qm clone 9010 <newid> --name r1`) and boot.

### UEFI variant (optional)

If you want UEFI instead of SeaBIOS, add `--bios ovmf --machine q35` to
`qm create` and an EFI disk:

```bash
qm set 9010 --efidisk0 ${STORAGE}:0,efitype=4m,pre-enrolled-keys=0
```

VyOS images are hybrid (boot under both), so SeaBIOS is the simpler default.

---

## Gotchas / notes

* **Build host ≠ NFS/SMB.** `vyos-build` must run on a local filesystem; the
  container fails on network shares.
* **Branch ↔ mirror must match.** The `vyos-build` branch you clone determines
  which package mirror it pulls from. `current` → public rolling packages.
  `sagitta`/`circinus` → subscriber mirror (will 401/403 without a token).
* **`--cpu host`** ties the template to that CPU; use `--cpu x86-64-v2-AES`
  for portability across mixed Proxmox hosts.
* **qemu-guest-agent** is baked in by the custom flavor above; `--agent
  enabled=1` turns it on so Proxmox sees the guest IP / can do clean shutdowns.

---

### Sources

* VyOS docs — Build VyOS (rolling): <https://docs.vyos.io/en/rolling/contributing/build-vyos.html>
* VyOS docs — Build VyOS (1.5 circinus LTS): <https://docs.vyos.io/en/1.5/contributing/build-vyos.html>
* VyOS blog — Introducing the image build flavor system: <https://blog.vyos.io/introducing-the-image-build-flavor-system>
* `vyos/vyos-build` (`current` branch): `data/build-flavors/generic.toml`, `scripts/image-build/build-vyos-image` — <https://github.com/vyos/vyos-build>
* VyOS docs — Running on Proxmox: <https://docs.vyos.io/en/rolling/installation/virtual/proxmox.html>
* VyOS docs — cloud-init: <https://docs.vyos.io/en/latest/automation/cloud-init.html>
* Proxmox VE — Cloud-Init Support: <https://pve.proxmox.com/wiki/Cloud-Init_Support>
* Community LTS self-build reference: <https://github.com/naa0yama/vyos-build-lts>
