# AGENTS.md — Man-driver-iso（ISO/Pure 系统驱动）

> **默认入口 [`AI-INDEX.md`](AI-INDEX.md)；HOLD（2026-12-23 16:50 用户）：清单未改完前只读核对，不实现/提交/抢锁，等 Lead；Gate-L NOT_PASSED、无发布、P0 不 waiver、L2。**
> **当前（D495–D508）**：四驱动库全部 **post-Gate-E**；Gate-E 前只文档/契约，不写实现；随后 **Man 嵌入式通用内核（Man Embedded Kernel）**，**Pure 最后阶段且当前搁置**；B0/Pure 宿主与运行时 P1 随 Pure 恢复；B0 属 Pure S0/M1、**不是 Gate-S 入口前置**；不要求 common P0 全量；Man-App 暂搁置、MITNC-1.0；BOMB 在 Pure 后；不新增 Gate。**本仓已公开（D507）**；D508 历史入备份，不删证据。
> **内核/许可（D505）**：计划仓 `Man-embedded-kernel`（K0 才建，不早于四驱动库；当前不建/不写）；K0–K3 非 Gate；K1=QEMU riscv32 virt+STM32F407G-DISC1，K2=ESP32-C6-DevKitC-1+I2C/SPI；Xtensa Tier3 后置；K1 后源码公开，二进制/Release 不发布；复用 common/embedded、PlatformSpec、C ABI、可选嵌入式 UI；非 Pure 克隆。本仓非 Pure，**MITNC-1.0 可商用+公开源码**（反 Anthropic/Claude；非 OSI）；Pure 恢复时计划 PolyForm Noncommercial 1.0.0+反 Claude（当前 LICENSE 仍 MITNC、不改、非 OSI；系统 UI 仓同）。

## 职责与阶段
- ISO/Pure 系统驱动（PCI/ACPI/IOMMU/APIC/MSI/block/network/input/framebuffer/系统 DMA/IRQ/电源等，含 Pure 专用、启动必需 B0/B1）；四驱动库之一；GitHub `H-ATK/Man-driver-iso`；只写本仓。
- 阶段：post-Gate-E；当前只有 README/规划；D500 的 EMB/DRV 页面级 Gate-E 不授权本仓实现；B0 随 Pure 恢复（最后/搁置）。

## 硬规则
1. `kind=driver`，`supported_modes` 仅 `iso`（含 Pure 专用）；只由 driver 模式开发/构建/测试；无 UI；仅用声明过的 Pure 系统接口。
2. 四仓：core（依赖）、common、iso（本仓）、embedded；不复制/不混放；BSP 不进库；Pure 只留宿主/DriverOps/系统集成/镜像；B0 启动必需驱动是 Pure S0/M1 交付、非 Gate-S 入口前置。
3. 安全：Volatile/Mmio/Cap/unsafe 审计/IRQ/DMA 所有权；不隐式分配/阻塞/线程；驱动宿主/DriverOps 以 Pure 02 为源；不写 Pure 内核/服务。
4. 发布：D98 `.manpkg`（driver；静态链接；非 `.so`/文件夹）；D99 全量验证（含 Pure 接口/符号边界）；当前无实现/包；D103：1.0=Gate-L+全部清单项、Android 设计已删不得恢复。
5. D194/D196：Ethernet/WiFi/蓝牙 1.0 有限 HCL（Ethernet 先、WiFi/蓝牙后；服务/栈 P4；非 boot-required；不承诺所有芯片）；B0/B1 范围不变。
6. 规格：`docs/boot-required-drivers-spec.md`、`docs/pure-driver-host-boundary.md`（本仓）、`..\驱动核心库\docs\驱动库-开发规划清单.md`（四仓总规划）。
7. 通用纪律：共享规则看 `Man语言开发/AGENTS.md`；共享文件/提交前抢 `ai-write.lock`；只 add 自己文件、不 `git add -A`；不 force/reset/clean；只推 main；不打 tag/bump；只清自己进程；Gate 未过只写设计/契约。

开工前读 `Man语言开发/AGENTS.md`、`HANDOFF.md`、本仓 AI-INDEX/README/规划；只写本仓。
