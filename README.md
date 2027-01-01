# Man-driver-iso

> **默认先读 [`AI-INDEX.md`](AI-INDEX.md)**（≤3KB）；旧长版见备份 `C:\Users\20823\Desktop\Man大文件\token-slim-2027-01-01\iso驱动库\`（D508，不删证据）。
>
> **当前口径（D495–D508）**：Gate-E 前只文档/契约；**HOLD 对实现仍有效，不写实现**。四驱动库全部 **post-Gate-E**；随后 **Man 嵌入式通用内核（Man Embedded Kernel）**，**Pure 最后阶段且当前搁置**；B0/Pure 宿主与运行时 P1 随 Pure 恢复，B0 属 Pure S0/M1、**不是 Gate-S 入口前置**；B0 不要求 common P0 全量；Man-App 暂搁置、MITNC-1.0；BOMB 在 Pure 后；不新增 Gate。**本仓已公开（D507）**。
> **内核/许可（D505）**：计划仓 `Man-embedded-kernel`（K0 才建，不早于四驱动库；当前不建/不写）；K0–K3 非 Gate；K1=QEMU riscv32 virt + STM32F407G-DISC1，K2=ESP32-C6-DevKitC-1+I2C/SPI；Xtensa Tier3 后置；K1 后公开源码，二进制/Release 不发布；复用 `Man-driver-common/embedded`、PlatformSpec、C ABI、可选嵌入式 UI；非 Pure 克隆。本仓 **MITNC-1.0** 可商用+公开源码（反 Anthropic/Claude；非 OSI）；Pure 恢复时计划 PolyForm Noncommercial 1.0.0+反 Anthropic/Claude（当前 LICENSE 仍 MITNC、不改、非 OSI；系统 UI 仓同）。

Man 语言的**ISO/Pure 系统驱动库**（含 Pure 专用：PCI/ACPI/IOMMU/APIC/MSI/block/network/input/framebuffer/系统 DMA/IRQ/电源等）。

## 四仓与边界
- 四仓：core（HAL/框架/harness，本仓依赖）、common（便携外设）、iso（本仓：ISO/Pure 系统驱动，含 Pure 专用）、embedded（嵌入式专用）；`H-ATK/Man-driver-*`；不复制/不混放；BSP 不进库；Pure 只留宿主/DriverOps/系统集成/镜像，不再拥有驱动实现。
- 本仓 `kind=driver`，`supported_modes=["iso"]`，只由 driver 模式开发/构建/测试；无 UI；应用不直接使用驱动/MMIO；只使用声明过的 Pure 系统接口。
- Gate-L 只是语言前置（当前未过）；实现须 Gate-E 后并满足 GL-08/PlatformSpec、driver 模式、目标/BSP 与评审；D500 页面级 Gate-E 不授权提前实现。
- 安全：Volatile/Mmio/Cap/unsafe 审计/IRQ/DMA 所有权；不隐式分配/阻塞/线程；驱动宿主/DriverOps 以 Pure 02 为源；不写 Pure 内核/服务。
- 产品核心用 Man；C/asm 仅 BSP/启动/底层边界；不用 Rust/TS/WebView 作产品实现。

## 文档（按需读）
- B0/B1 启动必需驱动：`docs/boot-required-drivers-spec.md`；Pure 宿主对接边界：`docs/pure-driver-host-boundary.md`；四仓总规划：`..\驱动核心库\docs\驱动库-开发规划清单.md`。
- D194/D196：Ethernet/WiFi/蓝牙 1.0 有限 HCL（Ethernet 先、WiFi/蓝牙后；服务/栈 P4；非 boot-required；不承诺所有芯片）；B0/B1 范围不变。B0/Pure 宿主随 Pure 恢复。
- 发布（规划）：D98 `.manpkg`（driver；静态链接，非 `.so`/文件夹）；D99 全量验证（含 Pure 接口/符号边界）；当前无实现/包/registry。
- 本机 `iso驱动库`；开工读 `AGENTS.md` 与 `AI-INDEX.md`。

## 许可
**MITNC-1.0（MIT+NO CLAUDE；SPDX `LicenseRef-MITNC-1.0`；全文见 [`LICENSE`](LICENSE)）**：可商用+公开源码，排除 Anthropic/Claude；source-available，非 OSI/FSF，不称 OSI 开源。D505 终稿见 `AI-INDEX.md`。
