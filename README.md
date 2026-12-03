# FNOnDeck

# How I Got Fortnite Running on Linux (Steam Deck LCD) Without Reinstalling My OS

Running EndeavourOS on a Steam Deck LCD and wanted to play Fortnite without switching to CachyOS entirely. The trick: keep EndeavourOS or whatever else linux you use as-is and add a *separate* CachyOS-signed boot entry just for Fortnite.

---

## ⚠️ Disclaimer

This modifies Secure Boot keys, EFI variables, bootloaders, and kernels. **A mistake can leave your device unbootable.** Back up everything first. CachyOS's own docs list the Steam Deck as unsupported — this is my experimental method, not an official procedure. You do this at your own risk.

---

## What We're Doing (Overview)

1. Enable Secure Boot with your own keys via `sbctl`
2. Sign your existing GRUB bootloader and kernels
3. Install the CachyOS EAC signing certificate + kernel
4. Add a separate CachyOS-signed `systemd-boot` entry
5. Boot into it → play Fortnite

Your normal EndeavourOS boot is untouched throughout.

---

## Part 1 — Enable Secure Boot

```bash
sudo pacman -S sbctl
sudo sbctl create-keys
sudo sbctl enroll-keys -m   # may need to unlock immutable EFI vars first (see below)
```

If enrol fails due to immutable EFI variables:

```bash
sudo chattr -i /sys/firmware/efi/efivars/KEK-8be4df61-93ca-11d2-aa0d-00e098032b8c
sudo chattr -i /sys/firmware/efi/efivars/db-d719b2cb-3d3a-4596-a3bc-dad00e67656f
sudo sbctl enroll-keys -m
```

> Those GUIDs are specific to my firmware — verify yours before running.

Reinstall GRUB with Secure Boot support:

```bash
sudo grub-install --target=x86_64-efi \
  --efi-directory=/boot/efi \
  --bootloader-id=endeavouros \
  --modules="tpm" \
  --disable-shim-lock
```

Sign your existing files:

```bash
sudo sbctl sign -s /boot/efi/EFI/boot/bootx64.efi
sudo sbctl sign -s /boot/efi/EFI/endeavouros/grubx64.efi
sudo sbctl sign -s /boot/vmlinuz-linux
sudo sbctl sign -s /boot/vmlinuz-linux-lts
```

Reboot and verify: `sudo sbctl status` should show Secure Boot enabled.

---

## Part 2 — Get the CachyOS EAC Packages

```bash
mkdir -p ~/cachyos-eac && cd ~/cachyos-eac
REPO="https://mirror.cachyos.org/repo/x86_64/cachyos"

curl -s "$REPO/" |
  grep -oE 'href="(cachyos-eac-signing-key|linux-cachyos-eac|systemd-boot-cachyos-signed)-[0-9][^"]+\.pkg\.tar\.zst"' |
  sed 's/href="//;s/"//' |
  grep -vE 'headers|nvidia|zfs|r8125|\.sig' |
  while read pkg; do curl -O "$REPO/$pkg"; done

sudo pacman -U \
  ~/cachyos-eac/cachyos-eac-signing-key-*.pkg.tar.zst \
  ~/cachyos-eac/linux-cachyos-eac-*.pkg.tar.zst
```

DKMS warnings are expected and can be ignored — the EAC kernel enforces signed modules anyway.

Extract the signed systemd-boot binary (I couldn't install the full package due to a systemd version mismatch):

```bash
sudo mkdir -p /boot/efi/EFI/cachyos-eac /boot/efi/loader/entries

sudo tar --use-compress-program=unzstd \
  -xOf ~/cachyos-eac/systemd-boot-cachyos-signed-*.pkg.tar.zst \
  usr/lib/systemd/boot/efi/systemd-bootx64.efi.signed |
  sudo tee /boot/efi/EFI/cachyos-eac/systemd-bootx64.efi > /dev/null
```

---

## Part 3 — Enrol the CachyOS EAC Certificate

My first boot attempt got `prohibited by boot policy` — the CachyOS CA wasn't trusted yet. Fix: reset the PK and re-enrol with the custom cert included.

```bash
sudo pacman -S --needed efitools
sudo sbctl reset

# Unlock EFI vars again
sudo chattr -i /sys/firmware/efi/efivars/KEK-8be4df61-93ca-11d2-aa0d-00e098032b8c
sudo chattr -i /sys/firmware/efi/efivars/db-d719b2cb-3d3a-4596-a3bc-dad00e67656f

sudo sbctl enroll-keys --microsoft --custom
sudo sbctl list-enrolled-keys   # should show "CachyOS EAC CA" under DB
```

---

## Part 4 — Copy the EAC Kernel to the EFI Partition

```bash
sudo cp /boot/vmlinuz-linux-cachyos-eac /boot/efi/
sudo cp /boot/initramfs-linux-cachyos-eac.img /boot/efi/
```

> Do **not** re-sign these with your own sbctl key. The CachyOS signatures are what EAC trusts.

---

## Part 5 — Create the Boot Entry

```bash
sudo efibootmgr --create \
  --disk /dev/nvme0n1 \
  --part 1 \
  --loader '\EFI\cachyos-eac\systemd-bootx64.efi' \
  --label "CachyOS EAC"
```

Then create the boot config — **replace both UUIDs with your own from `lsblk -f`**:

```
title   CachyOS EAC (Fortnite)
linux   /vmlinuz-linux-cachyos-eac
initrd  /initramfs-linux-cachyos-eac.img
options root=UUID=YOUR_ROOT_UUID rw resume=UUID=YOUR_SWAP_UUID loglevel=3 nowatchdog nvme_load=YES lockdown=integrity lsm=landlock,lockdown,yama,integrity,bpf iommu.passthrough=0 amd_iommu=on intel_iommu=on module.sig_enforce=1 sysctl.kernel.kexec_load_disabled=1
```

Save that to `/boot/efi/loader/entries/cachyos-eac.conf`.

---

## Part 6 — Boot and Play

Reboot and select "CachyOS EAC" from the boot menu (Steam Deck: hold Volume Down + Power). Verify:

```bash
uname -r          # should show the cachyos-eac kernel
cat /proc/cmdline # EAC parameters should be present
```

Then launch Fortnite. It worked for me on first try once the cert was enrolled correctly.

---

## Keeping It Updated

The kernel files in `/boot/efi/` don't update automatically. After any EAC kernel update:

```bash
sudo cp /boot/vmlinuz-linux-cachyos-eac /boot/efi/
sudo cp /boot/initramfs-linux-cachyos-eac.img /boot/efi/
```

---

Happy to answer questions. If you try this on a different setup, let me know how it goes.
