<!-- SPDX-License-Identifier: GPL-2.0-only -->
# The `NativeMali` ABI v2 as Seen from `MaliMetal`

## Header Provenance

The canonical ABI definition lives in [`Dracen-W/Mali-G52/NativeMaliABI.h`](https://github.com/Dracen-W/Mali-G52/blob/main/NativeMaliABI.h). `MaliMetal` copies only the wire constants/structs into `src/native_mali/NativeMaliAbiTable.*` and verifies ABI version `2` at client open (`NativeMaliMethodQuery`).

## ABI v2 Methods (13 Selectors)

| Selector | Name | `MaliMetal` Consumer | Purpose |
| --- | --- | --- | --- |
| `1` | `NativeMaliMethodQuery` | `NativeMaliClient::open()` | Verify ABI version `2` and supported feature flags |
| `2` | `NativeMaliMethodGetDeviceInfo` | `panvk_physical_device` (`0005`) | Query `GPU_ID` (`0x74021000`), core masks, VA bounds, `max_bo_bytes` (`128 MiB`) |
| `3` | `NativeMaliMethodBoAlloc` | `pan_kmod_native_mali_bo_alloc` | Allocate wired GPU BO (up to 4096 live BOs per client) |
| `4` | `NativeMaliMethodBoMap` | `pan_kmod_native_mali_vm_bind` | Map/unmap BO at client-allocated GPU IOVA (`NativeMaliIovaAllocator`) |
| `5` | `NativeMaliMethodBoFree` | `pan_kmod_native_mali_bo_free` | Free BO handle after in-flight fence completion |
| `6` | `NativeMaliMethodBoCpuMap` | `NativeMaliClient::cpuMap()` | Acquire userspace `clientMemoryForType()` mapping token |
| `7` | `NativeMaliMethodBoCpuUnmap` | `NativeMaliClient::cpuUnmap()` | Clean D-cache for device and release CPU mapping |
| `8` | `NativeMaliMethodSubmit` | `panvk_gpu_queue_submit_native` (`0004`) | Submit Bifrost job chain (JS0 fragment / JS1 vertex+tiler) with optional `wait_fence`, returning `out_fence` |
| `9` | `NativeMaliMethodWaitFence` | `pan_kmod_native_mali_wait_fence` (`0006`, `0021`) | Block until `fence` completes or `timeout_ns` elapses |
| `10` | `NativeMaliMethodGetStatus` | Diagnostics / recovery | Query last completed fence watermarks & fault state |
| `11` | `NativeMaliMethodReset` | Fault recovery | Request soft GPU reset after unrecoverable fault |
| `12` | `NativeMaliMethodBoImportHost` | `VK_EXT_external_memory_host` (`0023`) | Zero-copy import of `IOSurface` / `MTLBuffer` no-copy host pointer into GPU VA space |
| `13` | `NativeMaliMethodBoSync` | `pan_kmod_flush_bo_map_syncs()` (`0023`) | Explicit EL1 physical D-cache clean/invalidate for non-coherent BOs |

## Key Constraints & Design Consequences

- **Single-BO ceiling (`128 MiB`)**: Enforced by `NATIVE_MALI_ABI_MAX_BO_BYTES`. Handled by patch `0007` (JM indirect buffer cap) and patch `0024` (`tiler_heap` capped to 16 MiB).
- **Single `wait_fence` per submit**: `NativeMaliMethodSubmit` accepts one hardware wait fence per call. Patch `0004` + `0021` drain any extra wait fences before submitting the dependent job and emulate Vulkan timeline semaphores on top of monotonic binary fences.
- **Zero-copy `IOSurface` imports + non-coherent bus**: `Method 12` (`BoImportHost`) eliminated the v1 copy-only gap, and `Method 13` (`BoSync`) lets PanVK trigger EL1 physical D-cache maintenance before every submission because Darwin EL0 cannot execute `DC CVAC`/`DC CIVAC` (`0020`).
