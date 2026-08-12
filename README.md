# PSX2EBOOT

PSX2EBOOT is a Linux desktop application that converts PlayStation BIN/CUE disc images into PSP-compatible `EBOOT.PBP` files. The generated GAME ID directory can be copied directly into `PSP/GAME` on a PSP or `ux0:pspemu/PSP/GAME` on a PS Vita running Adrenaline.

The actual PBP generation is performed by [pop-fe](https://github.com/sahlberg/pop-fe) inside a rootless Podman container. PSX2EBOOT adds folder selection, recursive batch discovery, strict CUE validation, safe output handling and a desktop GUI.

## Features

- Single game folder selection
- Multiple game folders in one queue
- Recursive detection below a collection/parent folder
- Sequential batch conversion with per-game status
- Automatic clean game titles from folder and CUE/image names
- Single-BIN, multi-BIN/multi-track and multi-disc CUE sets
- Case-insensitive recovery of incorrectly cased CUE references
- Automatic full CDDA mode when AUDIO tracks are present
- PBP header, PS1 section and SHA-256 validation
- Existing output folders are skipped without being touched
- Original disc images are never modified
- NAS paths work when they are mounted in the local filesystem

## Output layout

With the suffix checkbox enabled:

```text
Diablo/
├── Diablo.cue
├── Diablo Track 01.bin
└── Diablo [PS Vita EBOOT]/
    └── SLUS00619/
        ├── EBOOT.PBP
        └── DOCUMENT.DAT
```

There is intentionally no additional `PSP/GAME` wrapper inside the result. Copy `SLUS00619` directly into:

```text
PSP:     PSP/GAME/
PS Vita: ux0:pspemu/PSP/GAME/
```

When **Add " [PS Vita EBOOT]" to each output folder name** is disabled, the result folder is named only after the detected clean game title.

## Run from the source directory

On CachyOS or Arch Linux:

```bash
sudo pacman -S --needed python tk podman git
python psx2eboot.py
```

The official pop-fe container image is built automatically during the first conversion and reused afterwards.

## Arch Linux

PSX2EBOOT is available through the Arch User Repository as `psx2eboot`.

The AUR package installs the `psx2eboot` command, desktop entry and application icon.

## Legal

PSX2EBOOT is not affiliated with or endorsed by Sony Interactive Entertainment. Use it only with disc images you are permitted to use. pop-fe is a separate upstream project and is not bundled into this repository.

PSX2EBOOT is licensed under GPL-3.0-only. See `LICENSE`.
