<p align="center">
  <a href="README.md"><img src="../.github/lg-button-en.svg" alt="Read in English" height="40"></a>
  <a href="README.es.md"><img src="../.github/lg-button-es.svg" alt="Leer en español" height="40"></a>
</p>

# Boot Utils — USB multiarranque GLIM listo para usar

Una configuración de USB [GLIM](https://github.com/thias/glim) (GRUB2 Live ISO Multiboot) lista para copiar, con módulos GRUB2 precompilados, shims firmados para UEFI Secure Boot (basados en Debian y en Fedora) y un par de soluciones a problemas conocidos, para que solo tengas que formatear una memoria USB, copiar los archivos, añadir las ISO y arrancar.

## Contenido

```text
glim/
├── boot/
│   ├── grub/                  # Módulos GRUB2 precompilados (x86_64-efi, i386-pc), fuente, tema y configuraciones de GLIM
│   └── iso/                   # Coloca aquí las ISO, en la subcarpeta de cada distribución
├── debian-based-EFI/
│   └── EFI/BOOT/              # Shim firmado + GRUB de Debian/Ubuntu (incluye grub.cfg)
└── fedora-based-EFI/
    └── EFI/BOOT/              # Shim firmado + GRUB de Fedora (incluye grub.cfg)
```

### Cambios respecto al GLIM original
1. **`boot/grub/grub.cfg`** — añade `rmmod tpm` al principio para evitar errores de GRUB relacionados con el TPM en UEFI.
2. **`boot/grub/inc-fedora.cfg`** — deduce la etiqueta de la ISO live de Fedora a partir del nombre del archivo y la comprueba con `search --label` (si falla, recurre a `probe` y después a `live:/dev/loop0`), de modo que funciona tanto con el GRUB firmado de Debian como con el de Fedora (el de Fedora no incluye el comando `probe`).
3. **`EFI/BOOT/grub.cfg`** (en ambas variantes EFI) — localiza la partición USB por la etiqueta del sistema de archivos `GLIM` en lugar de un UUID fijo.

## Herramientas recomendadas (no incluidas)

- **Windows:** [Rufus](https://rufus.ie/) (portable) — para formatear la memoria USB como MBR + FAT32.
- **Para grabar una sola ISO de Fedora:** [Fedora Media Writer](https://fedoraproject.org/workstation/download) (alternativa opcional).

## Cómo usarlo

1. **Formatea la unidad USB:**
   - Esquema de partición: **MBR** (recomendado para la mejor compatibilidad con BIOS + UEFI).
   - Sistema de archivos: **FAT32** (el más seguro entre distribuciones; ten en cuenta el límite de 4 GB por archivo).
   - Etiqueta de volumen: **`GLIM`** (debe coincidir con `EFI/BOOT/grub.cfg`; consulta más abajo si quieres usar otra etiqueta o un UUID).

   En Rufus, selecciona tu unidad USB, configura *Elección de arranque* como **No arrancable**, *Esquema de partición* como **MBR**, *Sistema de archivos* como **FAT32** y *Etiqueta de volumen* como **`GLIM`**, y haz clic en **Empezar**.

2. **Copia `boot/` a la raíz de la unidad USB:**
   - Copia `glim/boot/` → `<USB>:\boot\`.

3. **Copia *una sola* carpeta EFI a la raíz de la unidad USB:**
   - **Basada en Debian (opción predeterminada):** copia `debian-based-EFI/EFI/` → `<USB>:\EFI\`.
   - **Basada en Fedora:** copia `fedora-based-EFI/EFI/` → `<USB>:\EFI\`.

4. **Añade las imágenes ISO:**
   Coloca las ISO en las subcarpetas correspondientes dentro de `<USB>:\boot\iso\` (por ejemplo, `boot/iso/fedora/`, `boot/iso/ubuntu/`, `boot/iso/debian/`, `boot/iso/arch/`, etc.). Consulta la [lista de distribuciones compatibles con GLIM](https://github.com/thias/glim#installation) para ver los nombres exactos de las carpetas y los casos especiales (por ejemplo, `.efi` de iPXE, `.bin`/`.efi` de Memtest86+ o ISO de Ubuntu de más de 4 GB en FAT32).

   Las subcarpetas vacías se ocultan automáticamente del menú de arranque.

5. **Arranca desde la unidad USB** y elige una ISO en el menú de GLIM.

## Usar otra etiqueta o el UUID de la partición

Ambos archivos `EFI/BOOT/grub.cfg` contienen:

```text
search --no-floppy --set=root --label GLIM
set prefix=($root)'/boot/grub'
configfile $prefix/grub.cfg
```

Si le pones otra etiqueta al USB, cambia `GLIM` para que coincida. Si prefieres identificarlo por el UUID del volumen FAT32, sustituye la primera línea por:

```text
search.fs_uuid TU-UUID-AQUÍ root
```

## Notas y solución de problemas

- **Arranque en BIOS heredado (Legacy):** Aquí solo se copian los archivos (se incluye `boot/grub/i386-pc/`), por lo que el arranque UEFI funciona directamente. Para arrancar también en modo Legacy BIOS, tienes que instalar el gestor de arranque GRUB en el MBR con `grub-install` desde Linux (consulta el proyecto original, [GLIM](https://github.com/thias/glim)).
- **Archivos de más de 4 GB en FAT32:** Algunas ISO de escritorio (por ejemplo, Ubuntu con los controladores de NVIDIA incluidos) superan los 4 GB y no caben en FAT32. Consulta los [casos especiales](https://github.com/thias/glim#special-cases) de GLIM para reducirlas, o usa una combinación de distribución y sistema de archivos compatible con exFAT/ext4.
- **Secure Boot:** Los shims firmados `BOOTX64.EFI` / `grubx64.efi` / `mmx64.efi` provienen de Debian y Fedora. Las actualizaciones de revocación del firmware (SBAT/DBX) pueden invalidar ocasionalmente shims firmados antiguos; si Secure Boot los bloquea, desactiva Secure Boot o actualiza los archivos EFI con los de una ISO más reciente de Debian/Fedora.
- **EFI basado en Fedora y `probe`:** El GRUB firmado de Fedora no incluye el comando `probe`. `boot/grub/inc-fedora.cfg` ya lo tiene en cuenta, pero `boot/grub/grub.cfg` (`rootuuid`) y varios otros archivos `inc-*.cfg` (`arch`, `manjaro`, `opensuse`, `popos`, `almalinux`, `rockylinux`, `systemrescue`, etc.) siguen dependiendo de `probe` o `$rootuuid`; por eso, para un USB con varias distribuciones, usa el **EFI basado en Debian** siempre que sea posible.

## Créditos y licencias

- Los archivos de configuración y la estructura del menú son de [thias/glim](https://github.com/thias/glim) (Copyleft 2012–2023 Matthias Saou; los archivos de configuración son de dominio público).
- Imagen de fondo (tema `invader`): "Wallpaper grey" © 2008 payalnic (DeviantArt).
- Los módulos GRUB2, la fuente y los binarios EFI son de [GNU GRUB](https://www.gnu.org/software/grub/) (GPLv3+) y de las distribuciones Debian/Fedora.
