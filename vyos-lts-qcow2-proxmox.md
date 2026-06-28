# VyOS on Proxmox — build a qcow2 from source → cloud-init template

The VyOS equivalent of the "download a qcow2, import, customize, templatize"
Proxmox one-liner. End state: a Proxmox **template** with **qemu-guest-agent**
and **cloud-init** working, ready to clone.

---

## Why it can't be a literal copy of the Parrot block

The Parrot recipe works because Parrot publishes a ready-made `.qcow2` you can
`wget`. Two facts break a line-for-line port to VyOS:

1. **There is no free downloadable VyOS *LTS* qcow2.** Since 1.4, only the
   rolling release (`current` branch) ships free source + a public package
   mirror. Numbered-LTS source, the `.deb` mirror, *and* the prebuilt qcow2
   (on `support.vyos.io`) are **subscription-only**. → the *download* step
   becomes a *build* step.
2. **You can't `virt-customize --run-command 'apt-get install …'` into a VyOS
   image.** VyOS is not a normal Debian rootfs — it's a read-only squashfs
   live-image with a config overlay. So the Parrot trick of installing
   `cloud-init` / `qemu-guest-agent` into the disk after import does not apply.
   Instead:
   - **`qemu-guest-agent` is baked in at build time** via the flavor's
     `packages` array (official VyOS guidance).
   - **cloud-init is already in the image**; the login + config is seeded
     through cloud-init **`vyos_config_commands`**, not `apt`.

So Parrot's `virt-customize` stage collapses into "bake at build" +
"seed via cloud-init". The block below does the whole thing.

---

## The block (run on the Proxmox node)

Mirrors the Parrot flow: prepare image → `qm create` → `import-from` →
attach cloud-init → `qm template`. It builds the qcow2 from source with Docker
(installs `docker.io` if missing), so it is self-contained on the PVE node. The
build needs ~15 GB free and ~20–40 min.

```bash
( set -e
# ---------- knobs ----------
VMID=9010
NAME=vyos
BRANCH=current            # FREE rolling. Paid LTS: sagitta (1.4) or circinus (1.5) + --vyos-mirror
ARCH=amd64
DISK_GB=10
STORAGE=local-lvm
BUILDER="proxmox@local"
WORK=/var/lib/vz/template/iso/vyos-build

# ---------- 1. toolchain ----------
command -v docker >/dev/null 2>&1 || { apt-get update; apt-get install -y docker.io; systemctl enable --now docker; }

# ---------- 2. build the qcow2 from source (qemu-guest-agent baked in) ----------
[ -d "$WORK/.git" ] || git clone -b "$BRANCH" --single-branch https://github.com/vyos/vyos-build "$WORK"
cd "$WORK"
cat > data/build-flavors/proxmox.toml <<'EOF'
# Proxmox-friendly qcow2: guest agent baked in; cloud-init already in the image
image_format = "qcow2"
packages = ["qemu-guest-agent"]
EOF
#   For a PAID LTS build add to the line below:  --vyos-mirror "https://<token>@<subscriber-mirror>/"
docker run --rm --privileged -v "$WORK":/vyos -v /dev:/dev -w /vyos \
  vyos/vyos-build:"$BRANCH" \
  bash -c "sudo ./build-vyos-image --architecture $ARCH --build-by '$BUILDER' --disk-size $DISK_GB proxmox"
IMG=$(readlink -f "$(find build -maxdepth 1 -name '*.qcow2' | head -n1)")
[ -n "$IMG" ] && [ -f "$IMG" ] || { echo "build produced no qcow2"; exit 1; }
echo "BUILT: $IMG"

# ---------- 3. cloud-init seed (VyOS qcow2 ships with NO default user) ----------
pvesm set local --content images,rootdir,vztmpl,backup,iso,snippets >/dev/null 2>&1 || true
mkdir -p /var/lib/vz/snippets
cat > /var/lib/vz/snippets/vyos-${VMID}.yaml <<'EOF'
#cloud-config
vyos_config_commands:
  - set system host-name 'vyos'
  - set service ssh port '22'
  - set interfaces ethernet eth0 address 'dhcp'
  - set system login user vyos authentication plaintext-password 'vyos'
EOF

# ---------- 4. create VM, import disk, attach cloud-init ----------
if qm status $VMID >/dev/null 2>&1; then qm destroy $VMID --purge; fi
qm create $VMID --name "$NAME" --memory 2048 --cores 2 --cpu host \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci --ostype l26 \
  --agent enabled=1 --serial0 socket
qm set $VMID --scsi0 ${STORAGE}:0,import-from="$IMG"
qm set $VMID --ide2 ${STORAGE}:cloudinit
qm set $VMID --boot order=scsi0
qm set $VMID --cicustom "user=local:snippets/vyos-${VMID}.yaml"

# ---------- 5. templatize ----------
qm template $VMID
echo "TEMPLATE $VMID REBUILT OK"
)
```

Clone and boot:

```bash
qm clone 9010 200 --name r1 && qm start 200      # then: ssh vyos@<dhcp-ip>  (password: vyos)
```

---

## Line-by-line: Parrot block → VyOS block

| Parrot step | VyOS equivalent |
|---|---|
| `wget … Parrot.qcow2.zip` + sha256 + unzip | **Build** the qcow2 from `vyos-build` in Docker (no free LTS download exists) |
| `qm create … --bios ovmf --machine q35` + `efidisk0` | `qm create` SeaBIOS/i440fx (VyOS images are hybrid; UEFI optional — see below) |
| `qm set --scsi0 …,import-from=$IMG` | identical |
| `virt-customize … apt-get install cloud-init qemu-guest-agent …` | **not possible** on VyOS → `qemu-guest-agent` baked via flavor `packages`; cloud-init already present |
| `--upload …/90-pve-datasource.cfg` (NoCloud,ConfigDrive) | VyOS cloud-init already reads the Proxmox NoCloud drive (`--ide2 …:cloudinit`) |
| `cloud-init clean` + reset machine-id/ssh keys | unnecessary — a fresh build is already clean |
| (login baked in the source image) | **VyOS has no default user** → seeded via `vyos_config_commands` |
| `qm template 9003` | `qm template $VMID` (identical) |

---

## Notes / gotchas

* **`vyos_config_commands` format:** one full `set`/`delete` command per line,
  values in single quotes; cloud-init runs `commit` + `save` automatically.
  Replace the seed config with your real router config (firewall, NAT, VLANs…).
* **Why `--cicustom` and not `--ciuser`/`--cipassword`:** VyOS users live in the
  config, not `/etc/passwd`, so Proxmox's generic `ciuser` doesn't create a
  working VyOS login — `vyos_config_commands` does. `--cicustom` needs the
  `snippets` content type on `local`, which the block enables.
* **Network:** brought up by `set interfaces ethernet eth0 address 'dhcp'` in
  user-data. Keep network config here rather than also setting `--ipconfig0` —
  feeding network config from both the datasource renderer *and* user-data can
  conflict on VyOS.
* **`--cpu host`** ties the template to that host's CPU; use
  `--cpu x86-64-v2-AES` for portability across mixed Proxmox nodes.
* **Build elsewhere?** If you'd rather not build on the PVE node, run sections
  1–2 on any Docker host, `scp` the resulting qcow2 over, set `IMG=/path/...`,
  and run sections 3–5 only.
* **Branch ↔ mirror must match.** `current` → public rolling packages.
  `sagitta`/`circinus` → subscriber mirror (401/403 without a token); use the
  matching container tag (`vyos/vyos-build:sagitta`) and `--vyos-mirror`.
* **UEFI variant:** add `--bios ovmf --machine q35` to `qm create` and
  `qm set $VMID --efidisk0 ${STORAGE}:0,efitype=4m,pre-enrolled-keys=0`.

---

### Sources

* VyOS blog — image build flavor system (qcow2 + `packages = ["qemu-guest-agent"]`): <https://blog.vyos.io/introducing-the-image-build-flavor-system>
* VyOS docs — Build VyOS / rolling: <https://docs.vyos.io/en/rolling/contributing/build-vyos.html>
* VyOS docs — Running on Proxmox: <https://docs.vyos.io/en/rolling/installation/virtual/proxmox.html>
* VyOS docs — cloud-init / `vyos_config_commands`: <https://docs.vyos.io/en/latest/automation/cloud-init.html>
* `vyos/vyos-build@current` — `data/build-flavors/generic.toml`, `scripts/image-build/build-vyos-image`: <https://github.com/vyos/vyos-build>
* Proxmox VE — Cloud-Init custom config / snippets: <https://pve.proxmox.com/wiki/Cloud-Init_Support>
