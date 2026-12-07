<!-- SPDX-License-Identifier: GPL-2.0-only -->
# Roadmap, TODO & Upstream `AdrenoMetal` Migration Assessment

## Completed Milestones (Hardware-Verified on `merlinx` iOS 16.7.16)

- **MM0–MM3 (Scaffold, Dependency Pins, Userspace ABI v2 Client, `pan_kmod` Seam)**: `deps/deps.toml`, `src/native_mali/`, `src/backend/native_mali_kmod.*`, and Mesa patches `0001..0011`, `0018`.
- **MM4–MM5 (PanVK Device + Metal Plugin on iOS 16)**: Mach-O build-id (`0019`), Darwin EL0 cache-op trap guards (`0020`), emulated timeline semaphores (`0021`), `VK_EXT_rasterization_order_attachment_access` (`0022`), zero-copy `VK_EXT_external_memory_host` + EL1 BO sync (`0023`), `tiler_heap` 16 MiB cap (`0024`), iOS cross-compile (`825aa92`), `SIGSEGV`/`gpuid`/XPC sandbox fixes (`42b2e68`, `6730e21`, `23212f6`).
- **MM6–MM7 (QuartzCore / System UI Bring-Up)**: `backboardd`, `SpringBoard`, Lock Screen, Home Screen, and App Switcher live on `merlinx` (`9145168` `purgeHold` + `IOSurface` pinning in progress).

## Active Backlog (Prioritized)

1. **Verify `IOSurface` Pinning Eliminates App Switcher Resprings**
   - Hardware-test `NBTexture::purgeHold:` `IOSurfaceSetPurgeable(NonVolatile)` + `IOSurfaceLock(kIOSurfaceLockAvoidSync)` and `trimHeldImports(false)` under App Switcher `R1:4` Jetsam storms.
2. **Audit Non-Coherent Post-GPU Cache Invalidation**
   - Verify GPU-to-CPU `invalidateForCpu` coverage on imported `IOSurface` BOs to eliminate transient horizontal black-line flashes.
3. **Migrate Pinned `UniXNU/AdrenoMetal` (`cc0a4e8e` -> `bfb49d4e`, +76 Commits) — Scheduled for Post-Step-3 Stabilization**
   - Full assessment below.
4. **Shader Pipeline Cache Persistence & Warm-Up**
   - Tune on-disk shader cache priming for Bifrost v7 to cut cold App Switcher / app-launch frame drops.

## Upstream `UniXNU/AdrenoMetal` Migration Assessment (`cc0a4e8e` -> `bfb49d4e`)

As of **2026-12-07**, our pinned `AdrenoMetal` revision (`cc0a4e8e`, 2026-11-20) is **76 commits behind** `UniXNU/AdrenoMetal` `main` (`bfb49d4e`, 2026-12-01). **Verdict: Worth migrating, but schedule it as a dedicated step right after Step 3 (`IOSurface` pinning + tearing + AMP/IRQ) stabilizes** rather than mixing it into active Respring debugging.

### High-Value Upstream Changes to Pull In

| Upstream PR / Commits | Key Changes | Direct Benefit for `MaliMetal` / `merlinx` |
| --- | --- | --- |
| **PR `#72`** (`0b7094bf`: `2fbbdcca`..`b25e48e5`) | Migrates bridge & frontend to **`metal2vulkan` runtime v2** (`UniXNU/metal2vulkan` fork), drops carried runtime patches; adds **zero-copy in-place textures over host memory imports** (`bb38a2a6`), sub-page/unaligned host imports (`1189e2de`), read-only host imports (`b27440f9`), and bounded-VRAM two-plane YCbCr compute conversion (`96ad2781`, `e06ac3b8`). | **Huge**: In-place host-import textures directly reduce `StagedScatter` CPU copies for linear `IOSurface`s (both faster App Switcher and far less exposure to `StagedScatter` memory pressure), plus cleaner video/YCbCr support. |
| **PR `#74` & `#77`** (`85832c3a`, `ba9a4bc5`) | Fixes iOS linear `IOSurface` row alignment (`e0d8c3c9`, `35f60e8b` clamp to 64 B). | Prevents linear `IOSurface` texture creation refusals on iOS 16. |
| **PR `#78`** (`a4f768f6`, M4.6–M5.0 wave) | **Phase 2 wired memory reclaim** (`59ec7970`), render-server `IOSurface` use-count tracking on `NBCommandBuffer` lifetime (`397283c0`), same-CB adjacent render-encoder pass fusion (`1e18f811`, `eb4150fb`), in-pass `BY_REGION` feedback barriers (`758725bc`), O(1) `host_import` fast-reject + `last_hit` cache (`046d7b75`), atomic Mutex commit after `vkQueueSubmit2` (`5d9d948b`), and failed-CB scheduled handler delivery (`e14b5d02`). | **Huge**: Directly attacks `merlinx`'s two biggest bottlenecks — 1792 MiB wired-RAM pressure and per-frame CPU/render-pass overhead on Cortex-A55/A75. |
| **PR `#79`** (`1b96b83c`) | Fixes caller-held command buffer monitor deadlocks (`545f65bf`). | Improves stability under heavy multi-threaded UI workloads. |
| **PR `#84`** (`bfb49d4e`) | Runs compositor runtime workers in the interactive scheduling class & propagates compositor encoder scheduling policy (`68c8ea37`, `2e4d5192`). | Pairs directly with `merlinx` Step 3 AMP 2-cluster scheduling (`__ARM_AMP__=1`) so GPU worker threads stay on Cortex-A75 P-cores. |

### Migration Cost & Checklist (When Ready)

1. Switch `deps/deps.toml` `metal2vulkan` pin from `steelbrain/metal2vulkan@46e7cc96` to the `UniXNU/metal2vulkan` fork revision pinned by `AdrenoMetal@bfb49d4e`.
2. Rebase `src/bridge/` (`NativeMetalObjects.h` / Rust bridge) and `src/frontend/NativeBridgeMetalFrontend.mm` onto `bfb49d4e`, re-applying our Mali-specific fixes (`23212f6` XPC sandbox, `6730e21` GPU ID, `9145168` `purgeHold`, and `IOSurfaceLock` pinning where not already covered by `397283c0`).
3. Verify `VK_EXT_external_memory_host` + PanVK v7 alignment requirements against `bb38a2a6` (in-place host-import textures) and `35f60e8b` (64-byte linear alignment).
