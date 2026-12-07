<!-- SPDX-License-Identifier: GPL-2.0-only -->
# Open Questions

## Active Engineering Questions

1. **Non-Coherent GPU-to-CPU Cache Invalidation on Shared `IOSurface`s**
   - Pre-submit CPU-to-GPU clean (`NativeMaliMethodBoSync` via `pan_kmod_flush_bo_map_syncs`) is active (`0023`), but App Switcher transitions still show transient horizontal black lines on `merlinx`. We need to audit whether every GPU-written imported `IOSurface` receives a post-fence `invalidateForCpu` before `backboardd` CPU scanout or `StagedScatter` reads it.
2. **Timing of Upstream `AdrenoMetal` Migration (`cc0a4e8e` -> `bfb49d4e`, +76 commits)**
   - Upstream `UniXNU/AdrenoMetal` has migrated to `metal2vulkan` runtime v2 (`UniXNU/metal2vulkan` fork, PR `#72`) and landed major performance and memory wins (zero-copy in-place host-import textures, Phase 2 wired memory reclaim, pass fusion, interactive compositor worker scheduling). See `docs/TODO.md` for the full migration assessment and staging plan.
3. **Demand-Paged / Purgeable GPU BOs vs. Wired Allocation**
   - `tiler_heap` is capped at 16 MiB (`0024`), but large scratch/render-target BOs are still wired up front by `Mali-G52`. Long-term, coordinating `MaliMetal`'s purgeable state with `NativeMali` (or upstream `AdrenoMetal`'s Phase 2 wired memory reclaim) will significantly reduce Jetsam pressure on 1792 MiB RAM.

## Resolved Historical Questions (Summary)

- **Mesa / PanVK pin**: Rebased from `mesa-26.2.6` to **`mesa-26.3.1`** (`fec8830e9c94`, `deps/deps.toml`).
- **`pan_kmod` seam**: Implemented as 18 clean patches in `patches/mesa/` (`0001..0011`, `0018..0024`), zero `libdrm` dependency.
- **Kernel ABI gaps**: Closed by `NativeMali` ABI v2 (`NativeMaliMethodBoImportHost` 12 and `NativeMaliMethodBoSync` 13).
- **Bifrost v7 / QuartzCore support**: Confirmed on hardware (`0022` `VK_EXT_rasterization_order_attachment_access` for `luma_boost_lph`, `0021` emulated timeline semaphores).
- **Display & scanout**: Working via `GopFramebuffer` (`NativeLegacyDisplay` + `offline-legacy-cpu-present=1`).
- **Sandbox & XPC**: Resolved in `23212f6` (`sandbox fix via xpc`).
