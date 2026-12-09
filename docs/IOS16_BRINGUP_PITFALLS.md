<!-- SPDX-License-Identifier: GPL-2.0-only -->
# iOS 16.7.16 / Mali-G52 (PanVK) Bring-Up Pitfalls & Solutions

This document distills the concrete bugs and platform quirks solved while bringing up **iOS 16.7.16 (`20H392`) `SpringBoard` and `backboardd`** on **Mali-G52 r1 MC2 (Bifrost v7)** via `MaliMetal`. If you are porting PanVK + `metal2vulkan` to another non-Apple SoC on UniXNU, you will hit almost all of these.

## 1. Mach-O Has No GNU `build-id` (`patches/mesa/0019`)

- **Symptom**: `vkCreateInstance` fails immediately with `VK_ERROR_INITIALIZATION_FAILED` before reaching `pan_kmod`.
- **Root cause**: Mesa's PanVK instance init calls `build_id_find_nhdr_for_addr()`, which expects an ELF `.note.gnu.build-id` note. Darwin Mach-O binaries use `LC_UUID` instead.
- **Fix**: Patch `0019-native-apple-build-id.patch` supplies a Mach-O-compatible fallback so PanVK initializes cleanly on iOS/macOS.

## 2. Darwin EL0 Traps `MRS CTR_EL0` (`SIGILL`) and `DC CVAC`/`DC CIVAC` (`patches/mesa/0020`)

- **Symptom**: `vk_physical_device_init()` dies immediately with `SIGILL` inside `util_cache_granularity()`.
- **Root cause**: Darwin traps `MRS CTR_EL0` and `DC CVAC`/`DC CIVAC` from EL0.
- **Fix**: Patch `0020-native-apple-cache-ops.patch` returns a fixed cache-line encoding (`(5u << 24) | (5u << 16)`) and turns EL0 `DC` ops into no-ops, delegating all actual D-cache maintenance to EL1 via `NativeMaliMethodBoSync` (patch `0023`).

## 3. QuartzCore `luma_boost_lph` Requires FramebufferFetch (`patches/mesa/0022`)

- **Symptom**: QuartzCore shader compilation / pipeline creation fails on iOS 16 Lock Screen / vibrancy / wallpaper compositing (`luma_boost_lph`).
- **Root cause**: QuartzCore uses Metal programmable blending (`[[color(0)]]`), which `metal2vulkan` lowers to Vulkan `VK_EXT_rasterization_order_attachment_access`. Stock PanVK v7 did not advertise the extension even though Bifrost v7 already lowers input attachment loads to tilebuffer `LD_TILE`.
- **Fix**: Patch `0022-native-v7-rasterization-order-access.patch` enables `rasterizationOrderColorAttachmentAccess` on Bifrost v7.

## 4. Wired `tiler_heap` OOM on 1792 MiB RAM (`patches/mesa/0024`)

- **Symptom**: Opening just 2–3 iOS processes triggers immediate `R1:4` Jetsam storms and allocation failures.
- **Root cause**: Linux `panfrost` allocates `tiler_heap` with `PAN_KMOD_BO_FLAG_ALLOC_ON_FAULT`, so a 128 MiB request only consumes VA space until pages fault in. `NativeMali` currently wires the full physical BO up front, costing **128 MiB wired RAM per Metal client**.
- **Fix**: Patch `0024-native-tiler-heap-size.patch` (with `0007`) caps `tiler_heap` to **16 MiB** on `NativeMali`.

## 5. App Sandbox & IOKit / XPC Access (`23212f6`, `6730e21`, `42b2e68`)

- **Symptom**: `backboardd` works, but sandboxed apps / extensions fail to open `NativeMaliGpuService` or report mismatched GPU identity.
- **Fix**: `23212f6` (`sandbox fix via xpc`), `6730e21` (`gpuid fix`), and `42b2e68` (`SIGSEGV fix`) align plugin discovery, GPU ID reporting, and sandboxed client access.

## 6. App Switcher Respring: `StagedScatter::drain` vs. Jetsam `IOSurface` Purge (`9145168` + `IOSurfaceLock`)

- **Symptom**: Pausing in the iOS 16 App Switcher causes `SpringBoard` to die with `SIGSEGV` inside `NativeMaliMetal` (`StagedScatter::drain` in `metal2vulkan-runtime/src/host_ram/copy.rs`) mid-copy of a `756×1638×4` (`4.72 MiB`) card snapshot — faulting on different page boundaries (`512 KiB`, `1088 KiB`) milliseconds after a `9 R1:4` Jetsam burst.
- **Root cause**:
  1. `NBTexture::purgeHold:` only held `metal2vulkan`'s internal Vulkan BO (`nmb_texture_hold`), **never locking or un-volatilizing the backing `IOSurfaceRef`**. Worse, `IOSurfaceIncrementUseCount` was gated to `backboardd` (`gCountsSurfaceUse = nativeIsRenderServer()`), so `SpringBoard` surfaces were completely unprotected.
  2. Under `R1:4` memory pressure, XNU VM purged `kIOSurfacePurgeableVolatile` `IOSurface` pages out from under `StagedScatter::drain`'s background CPU write loop, while `native_bridge_metal_relieve_memory()` also called `trimHeldImports(true)`.
- **Fix (`d722306`, `f02d274`)**:
  - Fix `purgeHold:NO` pairing leak (`d722306`) and pin `_surface` via `IOSurface` use-count + `IOSurfaceSetPurgeable(NonVolatile)` + `IOSurfaceLock(kIOSurfaceLockAvoidSync)` (`f02d274`), releasing symmetrically in `purgeHold:NO` and `dealloc`.
  - Use `trimHeldImports(false)` in `native_bridge_metal_relieve_memory()` so live surface imports are not dropped mid-flight.

## 7. Unaligned `IOSurface` Async CPU `shadow_splice` `SIGSEGV` (`763ffaa`)

- **Symptom**: Even after `IOSurface` pinning, unaligned textures such as SpringBoard's `756×1638` BGRA8 App Switcher snapshot (`bytesPerRow = 3024`, `3024 % 64 = 16` against Mali-G52 `nonCoherentAtomSize = 64`) triggered `shadow_splice::splices() == true`, routing shadow writebacks to async CPU `MergeDrain::run -> store_differing` through raw userspace VA (`host: *mut u8`) and faulting with `SIGSEGV` if SpringBoard unmapped or changed VM protection concurrently.
- **Fix (`763ffaa`)**: Added `patches/metal2vulkan/0001-ios-disable-host-shadow-splice.patch` to return `false` on `target_os = "ios"`, keeping shadow merges (`ShadowMerge` compute shader) and copy-backs (`vkCmdCopyImageToBuffer`) on the GPU path targeting physical pages already pinned in EL1 by `NativeMaliMethodBoImportHost`. Verified on `merlinx` with **0 SpringBoard Resprings**.

## 8. Non-Coherent Bus & Visual Artifacts (Ongoing)

- On non-coherent platforms like MT6768, `VK_EXT_external_memory_host` zero-copy `IOSurface` textures require **both** pre-submit CPU-to-GPU clean (`clean_dcache64`, already wired in `0023`) and post-GPU GPU-to-CPU invalidate (`flush_dcache64`) before CPU scanout (`offline-legacy-cpu-present=1`) or CPU readback. Missing post-GPU invalidates show up as thin horizontal black cache-line flashes during rapid transitions.
