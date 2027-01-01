# AI-INDEX — Man-driver-iso（ISO/Pure 系统驱动）

> 给 AI 的默认入口；先读本文件，按需再读。**本仓已公开（D507）；MITNC-1.0（可商用+公开源码；反 Anthropic/Claude；非 OSI）；LICENSE 不改。**

## 当前口径（2027-01-01）
- **Gate-E 前只文档/契约；HOLD 对实现仍有效；不写实现。** 四驱动库全部 **post-Gate-E**；随后 Man 嵌入式通用内核（K0–K3，非 Gate），Pure 最后/搁置；B0/Pure 宿主与运行时 P1 属 Pure S0/M1 及后续，随 Pure 恢复；B0 不是 Gate-S 入口前置；Man-App 暂搁置（MITNC-1.0）；BOMB 在 Pure 后。
- 内核（D505）：计划仓 `Man-embedded-kernel`（K0 才建，不早于四驱动库）；K1=QEMU riscv32 virt + STM32F407G-DISC1，K2=ESP32-C6-DevKitC-1 + I2C/SPI；Xtensa Tier3 后置；K1 后公开源码，二进制/Release 不发布；复用 common/embedded、PlatformSpec、C ABI、可选嵌入式 UI。
- 许可：本仓非 Pure，MITNC-1.0；Pure 恢复时计划 PolyForm Noncommercial 1.0.0 + 反 Anthropic/Claude 附加条款（当前 LICENSE 仍 MITNC、不改、非 OSI）；Man-App 许可 MITNC-1.0。**不改 LICENSE、不单独外发 Pure、不写 Pure 实现。**
- 归属：本仓=ISO/Pure 系统驱动（含 Pure 专用/启动必需 B0）：PCI/ACPI/IOMMU/APIC/MSI/block/network/input/framebuffer/系统 DMA/IRQ/电源等；Pure 仓只留宿主/DriverOps/集成/打包；BSP 留板级；无 UI。
- D194/D196：Ethernet/WiFi/蓝牙 1.0 有限 HCL（Ethernet 先、WiFi/蓝牙后；服务/栈 P4；非 boot-required；不承诺所有芯片）；B0/B1 启动必需范围不变。

## 默认最小读集
1. `AGENTS.md`
2. `README.md`
3. 当前 B0/Pure 对接：`docs/boot-required-drivers-spec.md` 或 `docs/pure-driver-host-boundary.md`（按任务二选一；不要默认全读）
4. 四仓总规划在 `..\驱动核心库\docs\驱动库-开发规划清单.md`。

## 不要默认整读
- 两份规格各约 10KB，按节号/关键词 grep；旧版见 `C:\Users\20823\Desktop\Man大文件\token-slim-2027-01-01\iso驱动库\`。
- 不读 `compat/`；不读纯系统仓全文；不做 Pure 内核/宿主/系统服务。
- 不重读 D503/D505 长 history；以本文件和 README/AGENTS 为准。

## 常用检索词
`post-Gate-E|D505|B0|B1|GS-M3|S0/M1|ACPI|PCI|IOMMU|boot-required|D194|D196|MITNC`
