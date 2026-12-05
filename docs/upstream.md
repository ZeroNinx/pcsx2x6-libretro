# Upstream Sources

## Emulation base

| Project | Revision | Integration |
| --- | --- | --- |
| [PCSX2x6](https://github.com/PS2Homebrew-arcade/pcsx2x6) | `583f0e90907d69bb2db670f570d0865260fcc71b` | Selected source snapshot; upstream Git history is not merged |

The retained source was imported at this revision. Build configuration is adapted for libretro; emulation and resource differences are documented below. Source paths are preserved for upstream comparisons.

## Build differences

The root and emulator CMake files define the emulation libraries, the `pcsx2x6_libretro` shared library, and optional unit tests. Multi-ISA compilation is the default so that one core runs across supported CPUs, and MSVC builds use the static CRT.

`libretro/deps/` builds and pins the static libraries the core links. Its revisions match the PCSX2x6 Windows dependency set, except for shaderc, which is pinned to a newer tag with a newer glslang revision as explained in that file. The recipe is adapted from the [PCEE2](https://github.com/WizzardSK/pcee2-libretro) dependency build at `5719627731beb90e379ff1be1223391b7f563b3b`. `libretro/libretro.h` and `libretro/libretro_vulkan.h` are the libretro API headers from the same PCEE2 revision, with their original notices preserved. `libretro/libretro_d3d11.h` is the [RetroArch](https://github.com/libretro/RetroArch) `v1.22.2` copy of `libretro-common/include/libretro_d3d11.h` (render interface version 1), unmodified with its original notice.

## Resources and notices

Runtime resources under `bin/resources/` include `GameIndex.yaml`, `fonts/`, and `shaders/`. Retained third-party components keep their license and copyright notices. The upstream distribution notice is `bin/docs/ThirdPartyLicenses.html`.

The Windows source dependency `3rdparty/winpixeventruntime/` includes upstream-vendored import libraries and DLLs.

## Emulation changes

The changes below cover core lifecycle, persistence, and libretro integration. Selected fixes from other upstream projects are listed separately with their sources.

| Change | Files |
| --- | --- |
| The page-fault handler can be removed; fastmem allocation installs it and fastmem release removes it | `common/HostSys.h`, `common/Windows/WinHostSys.cpp`, `common/Linux/LnxHostSys.cpp`, `common/Darwin/DarwinMisc.cpp`, `pcsx2/vtlb.cpp` |
| The VU1 thread is closed by the code that opened it instead of by a static destructor | `pcsx2/x86/microVU.cpp`, `pcsx2/VMManager.cpp` |
| A failed CPU-thread initialization releases what it acquired | `pcsx2/VMManager.cpp`, `pcsx2/VMManager.h` |
| Arcade content keeps the extended EE and IOP RAM whenever the core settings are loaded, instead of only at startup; a reset after the configuration was reloaded (for example when the ELF changed) no longer switches the VM to standard RAM sizes | `pcsx2/VMManager.cpp` |
| A failed startup clears arcade identity, clocks, and media the same way shutdown does; the arcade image handle is cleared on close and never overwritten | `pcsx2/VMManager.cpp`, `pcsx2/DEV9/ACATA_IO.cpp` |
| Arcade SRAM is read without write access, limited to 32 KiB and closed on every path; only an image reported as absent starts blank, any other open or read failure keeps write protection for the session, an existing image is never recreated on save, a new image is written to a temporary file and renamed into place, and the SRAM path is reset at the start of each session | `pcsx2/DEV9/ACSRAM.cpp`, `pcsx2/VMManager.cpp` |
| The patch archive is opened for each lookup and closed when the lookup ends instead of being cached until process exit; source creation failures are reported as open failures, and archive entries are closed after reading | `pcsx2/Patch.cpp`, `common/ZipHelpers.h` |
| Opening arcade media sets the sector size from the session's declared media instead of keeping the previous session's value; the CHD sector size check compares against that declaration and is skipped with a warning for an unknown media type | `pcsx2/DEV9/ACATA_IO.cpp` |
| Arcade startup failures name the file involved: a missing or unreadable media image, a missing dongle or save card, with the full path of the expected file | `pcsx2/DEV9/ACATA_IO.cpp`, `pcsx2/VMManager.cpp` |
| A disabled input source is created without being initialized, instead of being initialized once and shut down again | `pcsx2/Input/InputManager.cpp` |
| SPU2 can create its output stream through a factory set by the host, and `AudioStream` subclasses can read how many frames are buffered | `pcsx2/SPU2/spu2.h`, `pcsx2/SPU2/spu2.cpp`, `pcsx2/Host/AudioStream.h` |
| The Vulkan GS can use a host-owned instance and negotiated device, load functions through the host resolver, serialize graphics-queue access and disable the spin queue; failed negotiation releases objects not handed to the host | `pcsx2/GS/Renderers/Vulkan/GSDeviceVK.h`, `pcsx2/GS/Renderers/Vulkan/GSDeviceVK.cpp`, `pcsx2/GS/Renderers/Vulkan/VKLoader.h`, `pcsx2/GS/Renderers/Vulkan/VKLoader.cpp` |
| GS-thread queries report the current output dimensions and display aspect ratio; a draw operation renders the composite into a host target using the snapshot source region, sampling and opaque-alpha conversion | `pcsx2/GS/GS.h`, `pcsx2/GS/GS.cpp`, `pcsx2/GS/Renderers/Common/GSRenderer.h`, `pcsx2/GS/Renderers/Common/GSRenderer.cpp` |
| Vulkan texture creation accepts optional image creation flags for frontend-shared output targets | `pcsx2/GS/Renderers/Vulkan/GSTextureVK.h`, `pcsx2/GS/Renderers/Vulkan/GSTextureVK.cpp` |
| The D3D11 GS can be created on an adapter the host selects by LUID, failing when that adapter is absent, so its shared output textures can be opened by the frontend's device; adapter enumeration errors are reported and terminate enumeration | `pcsx2/GS/Renderers/DX11/GSDevice11.h`, `pcsx2/GS/Renderers/DX11/GSDevice11.cpp` |
| An optional boot parameter keeps arcade SRAM in `<directory>/<gameid>/sram.bin`, seeded from the manifest's image when no save exists; startup rejects a save location that is the source location. File identity comparison is shared through `FileSystem::IsSamePath` | `pcsx2/VMManager.h`, `pcsx2/VMManager.cpp`, `pcsx2/DEV9/ACSRAM.h`, `pcsx2/DEV9/ACSRAM.cpp`, `common/FileSystem.h`, `common/FileSystem.cpp` |
| An optional dongle directory separates slot-1 firmware from save cards; absolute memory-card filenames are respected. Startup can load folder settings without creating unused directories | `pcsx2/VMManager.h`, `pcsx2/VMManager.cpp`, `pcsx2/Pcsx2Config.cpp` |
| The Windows-only `Optimus.cpp` export is removed because it only takes effect in an executable | `pcsx2/windows/Optimus.cpp`, `pcsx2/CMakeLists.txt` |
| shaderc is linked statically and its compiler is owned by the Vulkan shader cache instead of a runtime-loaded library released at process exit | `pcsx2/GS/Renderers/Vulkan/VKShaderCache.cpp`, `cmake/FindShaderc.cmake`, `pcsx2/CMakeLists.txt` |
| In-memory save states: the shared state buffer accepts a fixed, caller-owned span as well as growable storage, and every read, write, block and nested stream is bounds-checked. Freeze functions record the fields used as lengths, indices or offsets with their limits, so a complete state is validated before anything is restored. A segmented memory interface measures, saves, validates and loads states; EE, IOP and arcade RAM are stored as page bitmaps with their non-zero pages. Desktop states retain the ZIP container; the payload changes listed below use an updated internal state version | `pcsx2/SaveState.h`, `pcsx2/SaveState.cpp`, `pcsx2/StateWrapper.h`, `pcsx2/StateWrapper.cpp`, and the freeze functions in `pcsx2/Counters.cpp`, `pcsx2/IopCounters.cpp`, `pcsx2/Memory.cpp`, `pcsx2/VUmicroMem.cpp`, `pcsx2/Vif.cpp`, `pcsx2/Sif.cpp`, `pcsx2/IPU/IPU.cpp`, `pcsx2/Gif.cpp`, `pcsx2/Gif_Unit.cpp`, `pcsx2/CDVD/CDVD.cpp`, `pcsx2/CDVD/Ps1CD.cpp`, `pcsx2/IopBios.cpp` |
| Arcade device state previously outside save states (ATA registers with PIO and pending DMA transfers, ATAPI packet transfers, arcade RAM banking, the JVS bus and UART registers) is saved in its own segment with a validator; PAD, SIO0/SIO2 and multitap state is checked before loading, and memory-card and dongle content fingerprints let a state be refused when those files changed | `pcsx2/DEV9/ACSTATE.h`, `pcsx2/DEV9/ACSTATE.cpp`, `pcsx2/DEV9/ACATA.*`, `pcsx2/DEV9/ACATAPI.*`, `pcsx2/DEV9/ACATA_IO_CHD.*`, `pcsx2/DEV9/ACJV.*`, `pcsx2/SIO/Pad/Pad.*`, `pcsx2/SIO/Sio0.*`, `pcsx2/SIO/Sio2.*`, `pcsx2/SIO/Multitap/MultitapProtocol.*`, `pcsx2/SIO/Memcard/MemoryCardFile.*`, `pcsx2/CMakeLists.txt` |
| SPU2 saves its partly filled output block, DC filter and decoded voice blocks with its state, and checks DMA ranges, voice positions and reverb addresses before loading. The GS reads its texture cache back for a state and validates a saved GS block before loading it. The active patch set has a fingerprint for state identity | `pcsx2/SPU2/spu2.h`, `pcsx2/SPU2/spu2.cpp`, `pcsx2/SPU2/spu2freeze.cpp`, `pcsx2/GS/GS.h`, `pcsx2/GS/GS.cpp`, `pcsx2/GS/GSState.h`, `pcsx2/GS/GSState.cpp`, `pcsx2/Patch.h`, `pcsx2/Patch.cpp` |
| A state loaded with MTVU enabled restores VU1 memory and registers first and rebuilds the VU1 thread afterwards, applying the saved thread counters | `pcsx2/MTVU.h`, `pcsx2/MTVU.cpp` |
| A restore that fails after it started changing the VM marks persistent data untrusted, so SRAM and BIOS NVRAM are not written back for that session; a complete restore clears the mark | `pcsx2/VMManager.h`, `pcsx2/VMManager.cpp` |
| The GS thread handle can be released while the process terminates, after the system ended the thread, so the static thread object is destroyed without reporting an unjoined thread; normal shutdown still joins it | `pcsx2/MTGS.h`, `pcsx2/MTGS.cpp` |
| The host can override core settings after user hardware fixes are masked and game fixes are applied, on every load of the core settings; the core uses it for its Texture Inside Render Target option without enabling manual hardware fixes | `pcsx2/VMManager.h`, `pcsx2/VMManager.cpp` |
| Unknown video modes use NTSC display parameters for offset and divider calculations, keeping reset and presentation table indices valid | `pcsx2/GS/GSState.cpp` |

## Version identity

The core must report both this project's build revision and the PCSX2x6 base revision above. Upstream CMake version detection alone reports the project checkout's revision.

The internal save-state version is `0x9A5B0000`; earlier epochs are incompatible. PS1 CD states store a buffer offset and transfer byte count, and VU block offsets are signed 32-bit values. The ZIP container remains unchanged, but its serialized payload is not interchangeable with older versions. Libretro states also require the same reported core build and compatible content and settings.

## Additional upstream changes

These are selected backports, not a full update to either upstream project. Local adaptations are identified below.

| Source | Change | Purpose |
| --- | --- | --- |
| [PCSX2 `24eea4392`](https://github.com/PCSX2/pcsx2/commit/24eea4392) | The D3D11 device initializes its null texture pointer and clears it after deletion | Early device-creation failure does not delete an uninitialized pointer during cleanup |
| [PCSX2 `cddc48935`](https://github.com/PCSX2/pcsx2/commit/cddc48935ccdc8bfe37443707fd9052d203fbe95) | VIF mask table addressing | Use the correct unpack mask table base. |
| [PCSX2 `e1bbcfc41`](https://github.com/PCSX2/pcsx2/commit/e1bbcfc4143c08351fd34e1dad2daa31f538df4b) | MTVU VIF unpack length | Convert the VIF unpack length to bytes for the VU thread copy. |
| [PCSX2 `a886f8efd`](https://github.com/PCSX2/pcsx2/commit/a886f8efdf2e895f305fbdaca8ec373cf77854be) | VIF staging capacity | Bound runtime UNPACK staging writes; retain the existing state-load validation. |
| [PCSX2 `29ea20f06`](https://github.com/PCSX2/pcsx2/commit/29ea20f06e17ebf6ce8e1acd90504ff79cff285c) | EE LWR merge width | Use the correct operation width when merging a partial load. |
| [PCSX2 `d9dcb0abd`](https://github.com/PCSX2/pcsx2/commit/d9dcb0abd7375b3cd592a26af59f9f0fb700cfaa), [PCSX2 `969c3b54b`](https://github.com/PCSX2/pcsx2/commit/969c3b54b8af2a8e629a04e33ad2b6a09f2b2958) | EE recompiler RAM copy | Backport the combined byte-indexing fix, including its follow-up; retain arcade ExposedRam sizing. |
| [PCSX2 `f0c84e938`](https://github.com/PCSX2/pcsx2/commit/f0c84e93813ae3d5e9eefd0ac9edf1bbd86e315f) | IOP branch target writeback | Allocate and identify the IOP PC writeback type for JR/JALR. |
| [PCSX2 `4102a0bd2`](https://github.com/PCSX2/pcsx2/commit/4102a0bd2c6a7b7d64fe4031d65e5b08aedac2c2) | VU fast block matching | Correct the non-exact block match mask. |
| [PCSX2 `d20a95c38`](https://github.com/PCSX2/pcsx2/commit/d20a95c389d3387e84de4e2aef6a5313abe6dc02) | VU FBRST ordering | Write FBRST before the VU reset calls. |
| [PCSX2 `82cac38b2`](https://github.com/PCSX2/pcsx2/commit/82cac38b2af19d593dedfd9ddaa63448e7ec493c) | COP0 Count write width | Update the 32-bit Count field without a 64-bit memory write. |
| [PCSX2 `62a79afff`](https://github.com/PCSX2/pcsx2/commit/62a79afff984dcf919fbb5ba8bdb5679d181ca57) | VU XGKICK cycle width | Use matching 64-bit cycle arithmetic and storage. |
| [PCSX2 `645a37ad5`](https://github.com/PCSX2/pcsx2/commit/645a37ad586905df134a434f3b9fbd44a66baebd) | Vulkan device cleanup | Guard device-owned cleanup when no device was created. |
| [PCSX2 `904a0942f`](https://github.com/PCSX2/pcsx2/commit/904a0942f059544ff208d63b7d8d875e0ea4df5b) | D3D11 cached view cleanup | Release cached render-target and depth-stencil views during destruction. |
| [PCSX2 `785675708`](https://github.com/PCSX2/pcsx2/commit/78567570875dd55fcc05b0f03992a5199313c058) | Audio parameter comparison | Compare fields instead of object padding, avoiding unnecessary output stream recreation. |
| [LRPS2 `d082be9b3`](https://github.com/libretro/parallel-ps2/commit/d082be9b3487704aba49da0719d31c50bfc17699) | Copy list stable grouping | Locally adapted: stable groups by source, filter and write mask only when preloading is absent; lists over 64 entries retain their order. |
| [PCSX2 `d1662db34`](https://github.com/PCSX2/pcsx2/commit/d1662db34afa310d2665b85af98405f61e440911) | PSMT4 odd-width transfers | Adapted to absolute x6 transfer coordinates and the original rectangle endpoint; ignore the unused final high nibble. Odd-width writes bypass generic row-table handling, and state validation accepts positions within the original row. Other formats calculate full rows after consuming the continuation prefix. |
| [PCSX2 `d88510e3a`](https://github.com/PCSX2/pcsx2/commit/d88510e3a68e10ac2fbae8b13f9e7bf101bee906) | Vertex buffer growth | Grow the shared active and spare vertex buffers consistently, retaining local identifiers and sprite behavior. |
| [PCSX2 `0094351cb`](https://github.com/PCSX2/pcsx2/commit/0094351cb17723abc1ffd72033c8d572f3fb43f2) | PS1 card protocol bounds | Bound the read/write command positions and clear ACK on out-of-range requests. |
| [PCSX2 `174fc2531`](https://github.com/PCSX2/pcsx2/commit/174fc2531233da382039e68b5fa65b1b5ebae0a3) | PS1 CD transfer window | PIO and DMA use an issued byte window. State data uses stable buffer offsets, mode-independent recovery and pre-load validation; DMA invalidates every affected instruction word. |
| [PCSX2 `222285122`](https://github.com/PCSX2/pcsx2/commit/2222851226644208117edf28754c821765098374) | VU block offset width | Use signed 32-bit block offsets; adapt both 64-bit JIT consumers to sign-extend before subtraction. |
| [PCSX2 `4918b0aa0`](https://github.com/PCSX2/pcsx2/commit/4918b0aa09b6dba329e5ea85222dddb7102deeee) | Partial target invalidation | Preserve untouched target channels after a partial clear. |
| [PCSX2 `3c8df07e8`](https://github.com/PCSX2/pcsx2/commit/3c8df07e8e367caef8386fd949d6ca44bf2f7ad0) | Vulkan feedback dimensions | The Vulkan feedback copy uses the destination image dimensions. |
| [PCSX2 `77236c594`](https://github.com/PCSX2/pcsx2/commit/77236c594989781b3efbe0730bf2e6c1e7a6911a) | Disabled display background | Output a correctly sized background when both display circuits are disabled; preserve missing-texture failure with active circuits. |
| [PCSX2 `76f690d96`](https://github.com/PCSX2/pcsx2/commit/76f690d96e20475ca610a35ca38b28bc8f27fdca) | Feedback sampling coverage | Use computed coverage and the revised D3D11/GL copy fallback; remove the obsolete texture-bbox chain and explicitly initialize the local untextured result. |
