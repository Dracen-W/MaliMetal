<!-- SPDX-License-Identifier: GPL-2.0-only -->
# MaliMetal (PanVK + Metal Bridge for Mali-G52 / UniXNU)

English | [简体中文](README.zh-CN.md)

`MaliMetal` is the userspace **Metal-over-Vulkan** graphics stack for **Arm Mali-G52 r1 MC2 (Bifrost v7)** on [UniXNU-merlinx](https://github.com/Dracen-W/UniXNU-merlinx) (Xiaomi Redmi Note 9 `merlinx`, MediaTek MT6768). It layers a Darwin Metal plugin and frontend (derived from [UniXNU/AdrenoMetal](https://github.com/UniXNU/AdrenoMetal)) over [`metal2vulkan`](https://github.com/steelbrain/metal2vulkan) and a DRM-free **Mesa PanVK (`mesa-26.3.1`)** backend talking directly to the [Mali-G52](https://github.com/Dracen-W/Mali-G52) (`NativeMali` ABI v2) XNU kernel service.

## Current Status (Hardware-Verified on iOS 16.7.16 / `20H392`)

- **Full iOS 16 UI Rendering**: Drives `backboardd`, `SpringBoard`, QuartzCore programmable blending (`luma_boost_lph`), Lock Screen, and App Switcher on real `merlinx` hardware.
- **Native-Only Mesa PanVK (`mesa-26.3.1`, `fec8830e`)**: 18 curated patches (`0001..0011`, `0018..0024`) removing `libdrm` / `/dev/dri`, adding the `pan_kmod_native_mali` seam, Mach-O build-id handling (`0019`), Darwin EL0 `CTR_EL0`/`DC` trap guards (`0020`), emulated timeline semaphores (`0021`), `VK_EXT_rasterization_order_attachment_access` for QuartzCore FramebufferFetch (`0022`), zero-copy `VK_EXT_external_memory_host` + EL1 BO sync (`0023`), and `tiler_heap` wired-RAM cap from 128 MiB to 16 MiB (`0024`).
- **iOS 16 Frontend & Runtime Bring-Up (0 Resprings Verified)**: Fixed iOS cross-compilation (`825aa92`), runtime `SIGSEGV` (`42b2e68`), GPU ID reporting (`6730e21`), sandboxed XPC routing (`23212f6`), `purgeHold` pairing leak (`d722306`), `IOSurface` use-count pinning (`f02d274`), and `patches/metal2vulkan/0001-ios-disable-host-shadow-splice.patch` (`763ffaa`, keeping unaligned `IOSurface` shadow merges on GPU-pinned pages to eliminate `MergeDrain::run -> store_differing` `SIGSEGV` Resprings). Verified on `merlinx` with **0 SpringBoard Resprings** across 340 s+ runs.
- **Active Next Steps (Step 4)**: Audit non-coherent GPU-to-CPU cache invalidation; tune Bifrost v7 shader pipeline cache persistence; evaluate migrating pinned `AdrenoMetal` (`cc0a4e8e` -> `bfb49d4e`, +76 upstream commits including `metal2vulkan` runtime v2, zero-copy in-place host-import textures, Phase 2 wired memory reclaim, and interactive compositor worker scheduling).

## Stack Architecture

```text
iOS Apps / SpringBoard / backboardd (QuartzCore / Metal)
  -> NativeMaliMetalPlugin.mm           (MTLDevice plugin & IOKit/XPC discovery)
  -> NativeBridgeMetalFrontend.mm       (Objective-C++ Metal API frontend, from AdrenoMetal)
  -> src/bridge/ + metal2vulkan         (Rust Metal->Vulkan runtime, commit 46e7cc96)
  -> Mesa PanVK v7 (mesa-26.3.1)        (Bifrost v7 Vulkan driver + 18 native patches)
  -> src/backend/native_mali_kmod.*     (C facade: pan_kmod_ops + native JM submit/sync)
  -> src/native_mali/ + src/transport/  (Userspace NativeMali ABI v2 client, BO/IOVA/fence)
  -> IOKit IOUserClient (13 selectors)
  -> Mali-G52 NativeMaliGpuService      (XNU kernel driver -> MT6768 Mali-G52 r1 MC2)
```

Userspace never touches GPU registers or physical addresses directly. Every memory import, cache flush, and job submission crosses the versioned `NativeMali` ABI v2 boundary (`docs/NATIVE_MALI_ABI.md`).

## Pinned Dependencies (`deps/deps.toml`)

| Dependency | Pinned Revision | License | Role |
| --- | --- | --- | --- |
| [Mesa](https://gitlab.freedesktop.org/mesa/mesa) | `mesa-26.3.1` (`fec8830e9c94`) | MIT | PanVK Bifrost v7, Bifrost compiler, `pan_kmod` (`patches/mesa/`) |
| [metal2vulkan](https://github.com/steelbrain/metal2vulkan) | `46e7cc96a284` | GPL-2.0-or-later OR LGPL-3.0-or-later (elected GPLv2) | Metal-to-Vulkan runtime behind `NativeMetalObjects` |
| [AdrenoMetal](https://github.com/UniXNU/AdrenoMetal) | [`cc0a4e8e57d2`](https://github.com/UniXNU/AdrenoMetal/tree/cc0a4e8e57d20f4a4698753c2530875f2b10c0ca) | MIT | Metal frontend & bridge source (upstream +76 commits tracked in `docs/TODO.md`) |

Verify checkouts before building:

```sh
python3 tools/deps.py verify --checkout mesa=<path> --checkout metal2vulkan=<path> --checkout adrenometal=<path>
```

## Documentation

| Document | Contents |
| --- | --- |
| [patches/README.md](patches/README.md) | Complete index and technical rationale for all 18 Mesa `mesa-26.3.1` patches (`0001..0024`) |
| [docs/IOS16_BRINGUP_PITFALLS.md](docs/IOS16_BRINGUP_PITFALLS.md) | Hard-won iOS 16.7.16 / Bifrost / PanVK bring-up pitfalls & fixes (for other porters) |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Layer-by-layer contracts from Metal plugin down to `pan_kmod` |
| [docs/NATIVE_MALI_ABI.md](docs/NATIVE_MALI_ABI.md) | `NativeMali` ABI v2 (13 methods) as consumed by `MaliMetal` |
| [docs/MESA_INTEGRATION.md](docs/MESA_INTEGRATION.md) | Native-only PanVK cross-build and linking rules |
| [docs/DEPENDENCIES.md](docs/DEPENDENCIES.md) | Dependency pin policy, SHA-256 verification, and licensing |
| [docs/PORTING.md](docs/PORTING.md) | What is reused from `AdrenoMetal` vs. forked/written for Mali |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Core architectural decisions (D1–D9) |
| [docs/SEAM.md](docs/SEAM.md) | `pan_kmod_native_mali` seam & non-coherent cache policy |
| [docs/OPEN_QUESTIONS.md](docs/OPEN_QUESTIONS.md) | Active open questions & resolved historical decisions |
| [docs/TODO.md](docs/TODO.md) | Completed milestones (MM0–MM7), roadmap, and upstream `AdrenoMetal` migration assessment |

## Credit & License

Derived from [UniXNU/AdrenoMetal](https://github.com/UniXNU/AdrenoMetal) (MIT), [`steelbrain/metal2vulkan`](https://github.com/steelbrain/metal2vulkan) (GPL-2.0-or-later elected under GPLv2), and Mesa PanVK (MIT). This repository is `GPL-2.0-only`; see [LICENSE](LICENSE) and [NOTICE](NOTICE).
