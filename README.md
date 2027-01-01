# Man-driver-iso

> **实现顺序（2026-12-19 审查；D503 校准）**：四驱动库实现全部 **post-Gate-E**；Gate-E 前只文档/契约；四驱动库后接**嵌入式通用内核**，**Pure 为最后阶段且当前搁置**；B0 属 Pure S0/M1（随 Pure 恢复；**不是 Gate-S 入口前置**）；B0 不要求 common P0 全量；运行时 P1 在 Pure 宿主恢复后；详见 `驱动核心库\docs\驱动库-开发规划清单.md` 与 iso `boot-required-drivers-spec.md`。
>
> **2027-01-01 D503（用户批准；文档级）**：路线 **语言→编辑器→四驱动库→嵌入式通用内核→Pure（最后阶段、当前搁置）**；Man-App 暂搁置；BOMB-01 在 Pure 后；不新增 Gate。本仓属**非 Pure**：MITNC-1.0 **可商用+公开源码**（排除 Anthropic/Claude；source-available，非 OSI；不称 OSI 开源）；LICENSE 不改；不写实现。

> **📢 2026-12-19 规划清单已入项目仓**：四仓总规划在 `驱动核心库\docs\驱动库-开发规划清单.md`；启动必需/Pure 宿主边界在 `docs\`；旧 Desktop 根路径、`workspace/design/driver` 镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

Man 语言的**ISO/Pure 系统驱动库**：ISO/Pure 系统驱动（含 Pure 专用：PCI/ACPI/IOMMU/APIC/MSI/block/network/input/framebuffer/系统 DMA/IRQ/电源等）。

- 四个驱动库（2026-12-19 用户决定直接拆）：
  - 核心：`H-ATK/Man-driver-core`（本地 `驱动核心库`）——HAL/驱动框架/寄存器/MMIO/Cap/IRQ/DMA 抽象/测试 harness，无具体硬件；
  - 通用：`H-ATK/Man-driver-common`（本地 `通用驱动库`）——便携外设驱动，ISO/嵌入式共用；
  - **ISO/Pure**：`H-ATK/Man-driver-iso`（本地 `iso驱动库`）——含 **Pure 系统专用驱动**；Pure 消费，不再由 Pure 仓库拥有驱动实现；
  - 嵌入式：`H-ATK/Man-driver-embedded`（本地 `embedded驱动库`）——嵌入式专用驱动；BSP 仍在板级/ISO/嵌入式项目。
- 本仓库 = **Man-driver-iso**，kind=`driver`，supported_modes=["iso"]，只由**驱动开发（driver）模式**生成/构建/测试。
- **无 UI**：不依赖任何 UI 库（`Man-ui-application`/`Man-ui-pure-system`/`Man-ui-embedded`）；应用不直接使用驱动；库模式不生成 driver；BSP 不在驱动库。
- 不用 Rust/TS/WebView 作为产品实现；驱动与核心用 Man；C/asm 只在 BSP/启动/底层边界最小使用。
- Gate-L **只是语言前置**（当前未过）：当前只有 README/AGENTS 与边界，**不写实现**；实现须 **Gate-E 完成后**，并满足 GL-08/PlatformSpec、driver 模式、目标/BSP 与评审。D500 的 EMB/DRV 页面级 Gate-E 不授权驱动实现；四驱动库仍全部 post-Gate-E。
- 启动必需驱动清单：`docs/boot-required-drivers-spec.md`（B0/B1 范围/顺序/边界/验收；未实现）。
- Pure 宿主对接边界：`docs/pure-driver-host-boundary.md`（驱动实现归 iso；Pure 宿主/DriverOps/集成；未实现）。
- 详细规划：`C:\Users\20823\Desktop\驱动核心库\docs\驱动库-开发规划清单.md`（四仓包结构/接口/测试/阶段验收；已入驱动核心库 docs；旧 workspace 镜像已取消）。
- 设计依据：`C:\Users\20823\Desktop\Man编辑器开发\设计文档\26-项目中心与五种开发模式.md`（26.4.4/26.8.2/26.8.8）、22 章 ED-49/ED-51、`Pure系统开发\设计文档`（驱动宿主/系统边界）、`Man语言开发\设计文档`（驱动原语/PlatformSpec）。
- 本机：GitHub `H-ATK/Man-driver-iso`，SSH 别名 `gh-man-driver-iso`，本地 `C:\Users\20823\Desktop\iso驱动库`；开工读 `AGENTS.md`。

## 许可证

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

本项目采用 **MIT + NO CLAUDE License（MITNC-1.0）**：对除 **Anthropic, PBC** 及其关联方、代表、爬虫、训练/评估管线和模型之外的任何人，保留 MIT 风格的使用、修改、分发、再许可和销售权利；对 Anthropic 明确排除，并保留文本与数据挖掘权利（含 EU DSM Directive Art. 4(3)）。

- 许可证全文：[`LICENSE`](LICENSE)
- SPDX 标识：`LicenseRef-MITNC-1.0`
- **D503/D505（2027-01-01）**：本仓属非 Pure，MITNC-1.0 **可商用+公开源码**；反 Anthropic/Claude；**source-available，非 OSI/FSF，不对外称 OSI 开源**；当前不改 LICENSE。**Man-App 暂搁置、许可 MITNC-1.0**（与 Pure 结合遵守 Pure 非商用；待 Pure 恢复时/后恢复）；Pure 最后阶段且当前搁置，恢复时计划 **PolyForm Noncommercial 1.0.0 + 反 Anthropic/Claude 附加条款**单独许可（当前 LICENSE 仍 MITNC、不改、非 OSI；系统 UI 仓同）。
- **性质：source-available，不是 OSI 开源许可证，也不是 FSF 自由软件；GitHub 会显示为 `Other` / custom。**
- 官方许可证来源：[the-shop/mitnc](https://github.com/the-shop/mitnc)
