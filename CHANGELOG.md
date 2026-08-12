# Changelog

## 1.0.0 - 2026-08-04

- Added the complete English desktop GUI
- Added single-folder, multi-folder and recursive parent-folder selection
- Added a sequential conversion queue with per-game progress and failure isolation
- Added clean automatic title detection using folder, CUE and image names
- Added common region, revision, language, serial and disc-tag cleanup
- Changed the final layout to `<Clean title> [PS Vita EBOOT]/<GAME ID>/EBOOT.PBP`
- Removed the additional `PSP/GAME` wrapper and report files from result folders
- Kept automatic skip behavior for every existing output folder
- Added full CDDA detection and embedding for CUE AUDIO tracks
- Added PBP structure and checksum verification
- Added desktop entry, scalable icon, Arch/AUR package metadata and automated tests
