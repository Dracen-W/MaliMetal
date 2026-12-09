<!-- SPDX-License-Identifier: GPL-2.0-only -->
# Mesa Patch Series (`mesa-26.3.1`)

**Base**: Mesa tag `mesa-26.3.1`, commit `fec8830e9c94b1d67f3d8469467d5529fb2978cd` (pinned in `deps/deps.toml` and `docs/DEPENDENCIES.md`).

This series builds a **self-contained, DRM-free PanVK Bifrost v7** Vulkan driver for Darwin/iOS that speaks the `NativeMali` C facade (`src/backend/native_mali_kmod.h`) instead of opening `/dev/dri/renderD*` or linking `libdrm`. PanVK's Bifrost v7 command-stream generation and compiler remain untouched.

## Complete Patch Index (18 Active Patches)

| Patch | Area | Technical Purpose |
| --- | --- | --- |
| `0001-native-device-creation.patch` | `pan_kmod` | Adds `pan_kmod_dev_create_native()` (`fd = -1`), letting a native backend supply `pan_kmod_ops` and driver info without opening a DRM node. |
| `0002-native-backend.patch` | `pan_kmod` | Implements `pan_kmod_native_mali.c` over `src/backend/native_mali_kmod.h` (BO alloc/free/map/cpu-map/import-host/sync, VA range query, local VM object). |
| `0003-submit-and-wait.patch` | `pan_kmod` | Adds generic `submit` and `wait_fence` ops to `struct pan_kmod_ops` (NULL on DRM backends, implemented by `pan_kmod_native_mali`). |
| `0004-native-queue.patch` | `panvk/jm` | Installs `panvk_vX_gpu_queue_submit_native()` when `ops->submit != NULL`, skipping `drmSyncobjCreate` and chaining vertex/tiler (JS1) -> fragment (JS0) via `NativeMali` fences. |
| `0005-device-enumeration.patch` | `panvk` | Enumerates `NativeMaliGpuService` instead of `drmGetDevices2()` when `MALIMETAL_NATIVE` is set and populates physical device properties from `NativeMaliMethodGetDeviceInfo`. |
| `0006-native-sync.patch` | `panvk` | Adds a binary `vk_sync_type` (`BINARY | GPU_WAIT | CPU_WAIT | CPU_RESET`) backed by opaque monotonic `NativeMali` fences. |
| `0007-jm-indirect-limit.patch` | `panvk/jm` | Bounds the JM indirect/attribute buffer (default 144 MiB) to fit within `NativeMali` v2's `128 MiB` (`2^27`) single-BO ceiling and sets `PANVK_POLY_HEAP_SIZE = 16 MiB`. |
| `0008-native-only-build.patch` | `meson` | Adds `PAN_KMOD_NATIVE_ONLY` build option omitting `panfrost`/`panthor` DRM backends, `libdrm`, DRM display WSI, and CSF/Valhall architectures. |
| `0009-native-target-link.patch` | `meson` | Compiles out DRM submit entrypoints and retains required Vulkan runtime/WSI static archives for self-contained Mach-O linking. |
| `0010-native-target-guards.patch` | `panvk` | Completes Bifrost v7-only per-arch dispatch guards and retains image DRM modifier storage without `libdrm` headers. |
| `0011-native-drm-stubs.patch` | `panvk` | Provides local type-correct no-op stubs for dead DRM syncobj branches so native-only builds compile cleanly without `libdrm`. |
| `0018-native-skip-panfrost-perf.patch` | `meson` | Excludes optional DRM-only `panfrost_perf` tool (`xf86drm.h`) from the native cross build. |
| `0019-native-apple-build-id.patch` | `util/panvk` | Works around Mach-O lacking a GNU `.note.gnu.build-id` section (otherwise `build_id_find_nhdr_for_addr()` fails instance creation with `VK_ERROR_INITIALIZATION_FAILED` on iOS/macOS). |
| `0020-native-apple-cache-ops.patch` | `util` | Darwin EL0 traps `MRS CTR_EL0` (`SIGILL`) and forbids `DC CVAC`/`DC CIVAC`. Supplies Apple's fixed cache-line encoding (`DminLine/CWG = 5`) and delegates D-cache maintenance to EL1 (`NativeMaliMethodBoSync`). |
| `0021-native-sync-timeline.patch` | `panvk` | Enables emulated Vulkan timeline semaphores over `NativeMali` binary sync and supports empty / multi-wait native queue submissions required by `metal2vulkan`. |
| `0022-native-v7-rasterization-order-access.patch` | `panvk` | Exposes `VK_EXT_rasterization_order_attachment_access` / `VK_ARM_rasterization_order_attachment_access` on Bifrost v7 so QuartzCore programmable-blending shaders (`luma_boost_lph`) can use FramebufferFetch (`LD_TILE`). |
| `0023-native-external-memory-host.patch` | `panvk` | Advertises `VK_EXT_external_memory_host` under `PAN_KMOD_NATIVE_ONLY` for zero-copy `IOSurface` / `MTLBuffer` no-copy imports via `NativeMaliMethodBoImportHost` (12) and calls `pan_kmod_flush_bo_map_syncs()` before every native queue submit (`NativeMaliMethodBoSync` 13). |
| `0024-native-tiler-heap-size.patch` | `panvk` | Bounds PanVK Bifrost `tiler_heap` from 128 MiB to **16 MiB** on `NativeMali` because `NativeMali` currently wires full BOs up front (unlike Linux `PAN_KMOD_BO_FLAG_ALLOC_ON_FAULT`), preventing per-process OOM on 1792 MiB RAM. |

*(Numbers `0012`–`0017` were retired/folded during the `mesa-26.2.6` -> `mesa-26.3.1` rebase.)*

## `metal2vulkan` Runtime Patches (`patches/metal2vulkan/`)

| Patch | Area | Purpose |
| --- | --- | --- |
| `0001-ios-disable-host-shadow-splice.patch` | `metal2vulkan-runtime` (`shadow_splice.rs`) | Returns `false` from `shadow_splice::splices()` on `target_os = "ios"` so unaligned `IOSurface` textures (e.g. SpringBoard's `756×1638` App Switcher snapshot, `bytesPerRow = 3024`, `3024 % 64 = 16`) stay on the GPU `ShadowMerge` / `vkCmdCopyImageToBuffer` path backed by EL1-pinned pages instead of faulting with `SIGSEGV` in async CPU `MergeDrain::run -> store_differing` (`763ffaa`). |

## `struct pan_kmod_ops` Mapping

| `pan_kmod_ops` Member | `native_mali_kmod` Facade | Status |
| --- | --- | --- |
| `dev_create` / `dev_destroy` | `native_mali_kmod_create` / `destroy` + `props` | Implemented (no DRM fd) |
| `dev_query_user_va_range` | `props.va_start` / `props.va_size` | Implemented |
| `bo_alloc` / `bo_free` | `native_mali_kmod_alloc` / `free` | Implemented (fence-guarded free) |
| `bo_import_host` (patch `0023`) | `native_mali_kmod_bo_import_host` (`Method 12`) | Implemented (zero-copy `IOSurface` / no-copy buffer) |
| `vm_create` / `vm_destroy` / `vm_bind` | Local VM object + `native_mali_kmod_map` | Implemented (map/unmap) |
| `submit` / `wait_fence` (patch `0003`) | `native_mali_kmod_submit` / `wait` (`Methods 8–9`) | Implemented |
| `flush_bo_map_syncs` (patch `0023`) | `native_mali_kmod_bo_sync` (`Method 13`) | Implemented (pre-submit EL1 clean) |
| `bo_get_mmap_offset` / `bo_export` / `perf` | N/A | Unsupported (token-based `cpu_map`, no DRM prime/perf) |
