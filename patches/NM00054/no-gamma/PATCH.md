# Disable gamma processing

An optional patch for **Taiko Drum Master 12 Asian Edition** (NM00054, T121004-NA-A, Ver.A03).

Skips the game's per-page gamma enhancement while retaining the palette upload and GS state restoration. The image appears darker and more saturated, and the renderer has fewer draws to process. This changes the game's intended brightness; performance gains depend on the scene and device.

## Install

1. Close the content.
2. Copy `NM00054_nogamma.pnach` directly into `<system>/pcsx2x6/patches/`, where `<system>` is the frontend's configured System/BIOS directory. Create the directory if needed.
3. Keep **Texture Inside Render Target** set to **Automatic** and keep the existing region-check bypass patch installed.
4. Reload the content. The patch is enabled automatically when present.

The repository's GameID and patch subdirectories are for organization; do not copy that directory structure into the runtime patches directory.

To remove the patch, close the content, delete the installed PNACH file and reload. Start from boot after adding or removing it; save states require matching patches.

## Compatibility

The patch checks local DMA data signatures before changing two chain links. These checks do not identify every game revision; other revisions are unsupported. It does not modify the game files on disk and does not replace the region-check bypass.
