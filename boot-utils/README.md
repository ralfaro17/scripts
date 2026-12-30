<p align="center">
  <a href="README.md"><img src="../.github/lg-button-en.svg" alt="Read in English" height="40"></a>
  <a href="README.es.md"><img src="../.github/lg-button-es.svg" alt="Leer en español" height="40"></a>
</p>

# Boot Utils — Ready-Made GLIM Multiboot USB

A ready-to-copy [GLIM](https://github.com/thias/glim) (GRUB2 Live ISO Multiboot) USB setup with prebuilt GRUB2 modules, signed UEFI Secure Boot shims (Debian-based and Fedora-based), and a couple of workarounds so you can just format a USB stick, copy the files over, drop in ISOs, and boot.

## What's Inside

```text
glim/
├── boot/
│   ├── grub/                  # Prebuilt GRUB2 modules (x86_64-efi, i386-pc), font, theme, and GLIM configs
│   └── iso/                   # Drop distro ISOs into matching subfolders here
├── debian-based-EFI/
│   └── EFI/BOOT/              # Signed shim + GRUB from Debian/Ubuntu (includes grub.cfg)
└── fedora-based-EFI/
    └── EFI/BOOT/              # Signed shim + GRUB from Fedora (includes grub.cfg)
```

### Changes from Upstream GLIM
1. **`boot/grub/grub.cfg`** — adds `rmmod tpm` at the top to avoid TPM-related GRUB errors under UEFI.
2. **`boot/grub/inc-fedora.cfg`** — infers the Fedora live ISO label from the filename and checks it with `search --label` (falling back to `probe` and then `live:/dev/loop0`), so it works under both Debian's and Fedora's signed GRUB (Fedora's omits the `probe` command).
3. **`EFI/BOOT/grub.cfg`** (in both EFI variants) — locates the USB partition by filesystem label `GLIM` instead of a hardcoded UUID.

## Recommended Tools (not bundled)

- **Windows:** [Rufus](https://rufus.ie/) (portable) — to format the USB stick as MBR + FAT32.
- **Writing single Fedora ISOs:** [Fedora Media Writer](https://fedoraproject.org/workstation/download) (optional alternative).

## How to Use

1. **Format the USB drive:**
   - Partition scheme: **MBR** (recommended for best BIOS + UEFI compatibility).
   - Filesystem: **FAT32** (safest across distros; note the 4 GB max single-file limit).
   - Volume label: **`GLIM`** (must match `EFI/BOOT/grub.cfg` — see below if you want a different label or UUID).

   In Rufus, select your USB drive, set *Boot selection* to **Non bootable**, *Partition scheme* to **MBR**, *File system* to **FAT32**, and *Volume label* to **`GLIM`**, then click **Start**.

2. **Copy `boot/` to the root of the USB drive:**
   - Copy `glim/boot/` → `<USB>:\boot\`.

3. **Copy *one* EFI folder to the root of the USB drive:**
   - **Debian-based (default choice):** copy `debian-based-EFI/EFI/` → `<USB>:\EFI\`.
   - **Fedora-based:** copy `fedora-based-EFI/EFI/` → `<USB>:\EFI\`.

4. **Add ISO images:**
   Place ISOs into the matching subfolders under `<USB>:\boot\iso\` (for example `boot/iso/fedora/`, `boot/iso/ubuntu/`, `boot/iso/debian/`, `boot/iso/arch/`, etc.). See the [GLIM supported distro list](https://github.com/thias/glim#installation) for exact folder names and special cases (e.g., iPXE `.efi`, Memtest86+ `.bin`/`.efi`, >4 GB Ubuntu ISOs on FAT32).

   Empty subfolders are automatically hidden from the boot menu.

5. **Boot from the USB drive** and pick an ISO from the GLIM menu.

## Using a Different Label or Partition UUID

Both `EFI/BOOT/grub.cfg` files contain:

```text
search --no-floppy --set=root --label GLIM
set prefix=($root)'/boot/grub'
configfile $prefix/grub.cfg
```

If you label the USB something else, update `GLIM` to match. If you prefer matching by FAT32 volume UUID instead, replace the first line with:

```text
search.fs_uuid YOUR-UUID-HERE root
```

## Notes & Troubleshooting

- **Legacy BIOS booting:** This folder only copies the files (`boot/grub/i386-pc/` is included), so UEFI booting works out of the box. To also boot in Legacy BIOS mode, you need to install the GRUB bootloader to the MBR using `grub-install` from Linux (see upstream [GLIM](https://github.com/thias/glim)).
- **Files > 4 GB on FAT32:** Some desktop ISOs (e.g., Ubuntu with bundled NVIDIA drivers) exceed 4 GB and won't fit on FAT32. See GLIM's [Special Cases](https://github.com/thias/glim#special-cases) for shrinking them, or use a distro/filesystem combination that supports exFAT/ext4.
- **Secure Boot:** The signed `BOOTX64.EFI` / `grubx64.efi` / `mmx64.efi` shims come from Debian and Fedora. Firmware revocation (SBAT/DBX) updates can occasionally invalidate older signed shims — if Secure Boot blocks them, either disable Secure Boot or refresh the EFI files from a newer Debian/Fedora ISO.
- **Fedora-based EFI & `probe`:** Fedora's signed GRUB omits the `probe` command. `boot/grub/inc-fedora.cfg` already handles this, but `boot/grub/grub.cfg` (`rootuuid`) and several other `inc-*.cfg` files (`arch`, `manjaro`, `opensuse`, `popos`, `almalinux`, `rockylinux`, `systemrescue`, etc.) still rely on `probe` or `$rootuuid` — so prefer the **Debian-based EFI** for a multi-distro USB when possible.

## Credits & Licenses

- Configuration files and menu layout are from [thias/glim](https://github.com/thias/glim) (Copyleft 2012–2023 Matthias Saou — configuration files are public domain).
- Background image (`invader` theme): "Wallpaper grey" © 2008 payalnic (DeviantArt).
- GRUB2 modules, font, and EFI binaries are from [GNU GRUB](https://www.gnu.org/software/grub/) (GPLv3+) and Debian/Fedora distributions.
