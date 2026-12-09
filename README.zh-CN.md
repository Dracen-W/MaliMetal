<!-- SPDX-License-Identifier: GPL-2.0-only -->
# MaliMetal（面向 Mali-G52 / UniXNU 的 PanVK + Metal 图形栈）

[English](README.md) | 简体中文

`MaliMetal` 是为 [UniXNU-merlinx](https://github.com/Dracen-W/UniXNU-merlinx)（Redmi Note 9 `merlinx`，MediaTek MT6768 / **Arm Mali-G52 r1 MC2，Bifrost v7**）构建的用户态 **Metal-over-Vulkan** 图形栈。它基于 [UniXNU/AdrenoMetal](https://github.com/UniXNU/AdrenoMetal) 的 Darwin Metal 前端与 [`metal2vulkan`](https://github.com/steelbrain/metal2vulkan) 运行时，底层对接无 DRM 依赖的 **Mesa PanVK（`mesa-26.3.1`）** 驱动，并通过 `NativeMali` ABI v2 与内核态 [Mali-G52](https://github.com/Dracen-W/Mali-G52) 驱动通信。

## 当前状态（已在 iOS 16.7.16 / `20H392` 真机验证）

- **完整驱动 iOS 16 界面**：已在 `merlinx` 真机上支撑 `backboardd`、`SpringBoard`、QuartzCore 可编程混合（`luma_boost_lph`）、锁屏与多任务视图。
- **无 DRM 原生 PanVK（`mesa-26.3.1`，`fec8830e`）**：共维护 18 个补丁（`0001..0011`、`0018..0024`），彻底剥离 `libdrm` 与 `/dev/dri`，实现 `pan_kmod_native_mali` 适配层、Mach-O 无 GNU build-id 兼容（`0019`）、Darwin EL0 `CTR_EL0`/`DC` 指令防陷入（`0020`）、模拟 timeline semaphore（`0021`）、QuartzCore 所需的 `VK_EXT_rasterization_order_attachment_access`（`0022`）、零拷贝 `VK_EXT_external_memory_host` + EL1 BO sync（`0023`），以及将 `tiler_heap` wired 内存上限从 128 MiB 收敛至 16 MiB（`0024`）。
- **iOS 16 真机联调修复（0 Respring 已验证）**：完成 iOS 交叉编译适配（`825aa92`）、运行时 `SIGSEGV` 修复（`42b2e68`）、GPU ID 修正（`6730e21`）、XPC 沙盒打通（`23212f6`）、`purgeHold:NO` 配对泄漏修复（`d722306`）、`IOSurface` usecount 锁页修复（`f02d274`），以及 `patches/metal2vulkan/0001-ios-disable-host-shadow-splice.patch`（`763ffaa`，在 iOS 上禁用异步 CPU `shadow_splice` 写回以消除 `MergeDrain::run -> store_differing` `SIGSEGV`）。已在 `merlinx` 真机实测 340 秒以上 **0 次 SpringBoard Respring**。
- **后续计划（Step 4）**：审计非一致性总线 GPU→CPU 缓存失效；优化 Bifrost v7 着色器管线缓存持久化；按需规划将绑定的 `AdrenoMetal` 从 `cc0a4e8e` 迁移至上游新基线（`bfb49d4e`，领先 76 个提交，含 `metal2vulkan` runtime v2、零拷贝原地 host-import 纹理、Phase 2 wired 内存回收及交互级合成器工作线程调度）。

## 分层数据流

```text
iOS 应用 / SpringBoard / backboardd (QuartzCore / Metal)
  -> NativeMaliMetalPlugin.mm           (MTLDevice 插件与 IOKit/XPC 发现)
  -> NativeBridgeMetalFrontend.mm       (Objective-C++ Metal API 前端，源自 AdrenoMetal)
  -> src/bridge/ + metal2vulkan         (Rust Metal->Vulkan 运行时，46e7cc96)
  -> Mesa PanVK v7 (mesa-26.3.1)        (Bifrost v7 Vulkan 驱动 + 18 个原生补丁)
  -> src/backend/native_mali_kmod.*     (C 适配门面：pan_kmod_ops + 原生 JM 提交/同步)
  -> src/native_mali/ + src/transport/  (用户态 NativeMali ABI v2 客户端、BO/IOVA/Fence)
  -> IOKit IOUserClient (13 个方法)
  -> Mali-G52 NativeMaliGpuService      (XNU 内核驱动 -> MT6768 Mali-G52 r1 MC2)
```

## 固定依赖基线（`deps/deps.toml`）

| 依赖 | 固定版本 | 许可证 | 作用 |
| --- | --- | --- | --- |
| Mesa | `mesa-26.3.1`（`fec8830e9c94`） | MIT | PanVK Bifrost v7、Bifrost 编译器、`pan_kmod`（`patches/mesa/`） |
| metal2vulkan | `46e7cc96a284` | GPL-2.0-or-later（按 GPLv2 选用） | `NativeMetalObjects` 背后的 Metal→Vulkan 运行时 |
| AdrenoMetal | `cc0a4e8e57d2` | MIT | Metal 前端与 bridge 源码（上游 76 个新提交评估见 `docs/TODO.md`） |

## 技术文档导航

- [patches/README.md](patches/README.md)：18 个 `mesa-26.3.1` 补丁（`0001..0024`）逐条技术说明
- [docs/IOS16_BRINGUP_PITFALLS.md](docs/IOS16_BRINGUP_PITFALLS.md)：iOS 16.7.16 / Bifrost / PanVK 真机踩坑与排错手册（面向后来移植者）
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)：Metal 插件到 `pan_kmod` 的逐层契约
- [docs/NATIVE_MALI_ABI.md](docs/NATIVE_MALI_ABI.md)：`MaliMetal` 视角的 `NativeMali` ABI v2（13 个方法）
- [docs/MESA_INTEGRATION.md](docs/MESA_INTEGRATION.md)：无 DRM PanVK 交叉编译与链接规则
- [docs/DEPENDENCIES.md](docs/DEPENDENCIES.md)：依赖钉死与 SHA-256 校验规范
- [docs/PORTING.md](docs/PORTING.md)：从 `AdrenoMetal` 复用与针对 Mali 重写的文件对照表
- [docs/DECISIONS.md](docs/DECISIONS.md)：核心架构决策（D1–D9）
- [docs/SEAM.md](docs/SEAM.md)：`pan_kmod_native_mali` 接缝与非一致性缓存策略
- [docs/OPEN_QUESTIONS.md](docs/OPEN_QUESTIONS.md)：当前未解问题与历史已决清单
- [docs/TODO.md](docs/TODO.md)：里程碑进度、待办路线图与上游 `AdrenoMetal` 迁移评估

## 致谢与许可证

衍生自 [UniXNU/AdrenoMetal](https://github.com/UniXNU/AdrenoMetal)（MIT）、[`steelbrain/metal2vulkan`](https://github.com/steelbrain/metal2vulkan)（GPLv2）与 Mesa PanVK（MIT）。本仓库采用 `GPL-2.0-only`，详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
