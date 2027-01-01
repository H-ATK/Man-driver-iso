# AGENTS.md — Man-driver-iso（ISO/Pure 系统驱动）

> ⏸️ **2026-12-23 16:50 HOLD（用户）：先整理所有计划清单与给 AI 的文档，各 AI 先只读核对清单；清单未改完，先不要开始干活。** 本仓本轮只读核对，不实现/不提交/不抢锁；等 Man 主仓 `HOLD.md`/`规划清单/Man计划总览-2026-12-23.md` 与 Lead 通知；服务器线已删（D108）、聚焦嵌入式+独立生态（D109）、Xtensa Tier3 规划；Gate-L NOT PASSED、1.0 未完成、无发布、P0 不 waiver、L2。


> 许可证：**MITNC-1.0（MIT + NO CLAUDE，SPDX `LicenseRef-MITNC-1.0`）**，见根目录 `LICENSE`；source-available，非 OSI 开源；排除 Anthropic/Claude。**D503：本仓属非 Pure，MITNC-1.0 可商用+公开源码（非 OSI，不称 OSI 开源）；当前不改 LICENSE。**
> **共享规则看 `Man语言开发/AGENTS.md`；决策看 `Man语言开发/设计文档/19`；当前状态看 `Man语言开发/HANDOFF.md`。本文件只写本仓职责/边界/专属规则，不重复全局 D 通知。**
> **D103（2026-12-22）**：1.0 完整交付 = Gate-L + 全部设计清单项；无排除项；主线先、其他后；BOMB-01 既有清单不变；硬平台边界保留。**Android 相关设计/清单已删除，不得恢复 Android target/JNI/NDK/`.so`/`cdylib`。**
> **通用纪律**：只写本仓；共享文件/提交前抢 `C:\Users\20823\Desktop\Man本地文件\ai-write.lock`；只 add 自己的文件，不 `git add -A`，不提交他人 WIP；不 force/reset/clean；只推 `main`；不打 tag/不 bump 版本；轮末只清自己启动的进程/孤儿（按 PID/命令行，不全局按名杀）；Gate 未过只写设计/契约，不写实现。

## 本仓职责
- ISO/Pure 系统驱动（PCI/ACPI/IOMMU/APIC/MSI/block/network/input/framebuffer/系统 DMA/IRQ/电源等，含 Pure 专用）；四驱动库之一。
- **阶段**：**post-Gate-E**；Gate-E 前只文档/契约，不写实现；当前只有 README/规划。D500 的 EMB/DRV 页面级 Gate-E 不授权本仓实现。**D505（D501/D503 内核定稿）**：四驱动库后、Pure 前；**Man 嵌入式通用内核（Man Embedded Kernel）**，计划仓 `Man-embedded-kernel`（K0 才建，不早于四驱动库；当前不建仓/不写实现）；K0–K3 里程碑（非 Gate）；K1=QEMU riscv32 virt + STM32F407G-DISC1，K2=ESP32-C6-DevKitC-1，Xtensa Tier3 后置；K1 后公开源码/示例，二进制/Release 不发布；内核 MITNC-1.0 可商用+公开源码；Pure 最后阶段且当前搁置；**Man-App 暂搁置、MITNC-1.0**（与 Pure 结合遵守非商用）；BOMB-01 在 Pure 后；不写实现。

## 硬规则
1. `kind=driver`，`supported_modes` 仅 iso（含 Pure 专用）；只由 driver 模式开发/构建/测试；无 UI；仅用声明过的 Pure 系统接口。
2. 四仓：core（依赖）、common、iso（本仓）、embedded；不复制/不混放；BSP 不进库；Pure 仓库不再拥有驱动实现。B0 启动必需驱动是 Pure S0/M1 交付（Pure 最后且当前搁置）、非 Gate-S 入口前置。
3. 安全：Volatile/Mmio/Cap/unsafe 审计/IRQ/DMA 所有权；不隐式分配/阻塞/线程；驱动宿主/DriverOps 以 Pure 02 为源；不写 Pure 内核/服务。
4. 发布：D98 `.manpkg`（driver；静态链接 ISO/Pure；不是 `.so`/文件夹；Releases/registry）；D99 全量验证（含 Pure 接口/符号边界）；当前无实现/包。
5. 规格：`docs/boot-required-drivers-spec.md`、`docs/pure-driver-host-boundary.md`（本仓）、`C:\Users\20823\Desktop\驱动核心库\docs\驱动库-开发规划清单.md`（四仓总规划）；GitHub `H-ATK/Man-driver-iso`；只写本仓。

## 开工前
- 读 `Man语言开发/AGENTS.md`、`HANDOFF.md`、本仓 README/规划；确认当前阶段与边界；只写本仓。
