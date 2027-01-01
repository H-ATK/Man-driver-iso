# ISO/Pure 启动必需驱动清单（B0/B1）

> 仓库：`Man-driver-iso`（本地 `iso驱动库`）
> 状态：**设计草案，未实现、未冻结 ABI**；2026-12-19。Gate-L/Gate-E 未过，按 D72 **不写代码**；**实现全部 post-Gate-E**。
> 依据：`C:\Users\20823\Desktop\驱动核心库\docs\驱动库-开发规划清单.md`、`驱动核心库/docs/driver-core-contract.md`、`Pure系统开发\设计文档/02-驱动模型与ABI.md`、`03-构建、镜像与调试链.md`、`系统设计路径.md`、D57/D58、ED-51、编辑器 26.8.8。
> 本文件只定 **启动必需驱动的范围/阶段/边界/验收**；不写实现、不锁定具体寄存器/ABI；x86_64/QEMU 优先，ARM/其他目标后置（D58）。
> **顺序（2026-12-19 审查）**：**Gate-E 前不写 Pure/ISO B0 实现**；Gate-E 后、Gate-S 入口 E1–E7 之后，**B0 与 Pure 引导链同属 Pure S0/M1 交付**，在 **GS-M3 宿主/DriverOps 之前**完成；**B0 是 S0/M1/Gate-S 退出前提，不是 Gate-S 入口前置**（避免循环）；**B0 不需 common P0 全量（core/mock + BSP/镜像必要）**；B1 在 B0 后；运行时 P1 在宿主后。
>
> **2027-01-01 D503/D505（用户批准；文档级）**：路线 **语言→编辑器→四驱动库→嵌入式通用内核（Man Embedded Kernel）→Pure（最后阶段、当前搁置）**；**Man-App 暂搁置、许可 MITNC-1.0**（与 Pure 结合遵守 Pure 非商用）；BOMB-01 在 Pure 后；不新增 Gate。**Pure 最后且当前搁置；B0/Pure 宿主接入随 Pure 恢复，不写实现；Pure 恢复时计划 PolyForm Noncommercial 1.0.0 + 反 Anthropic/Claude 附加条款单独许可（当前 LICENSE 仍 MITNC、不改、非 OSI）。** 本仓属非 Pure：MITNC-1.0 可商用+公开源码（反 Anthropic/Claude；source-available，非 OSI）；LICENSE 不改。

## 1. 定义

- **启动必需驱动（boot-required）**：在 Pure 驱动宿主/通用设备服务可用**之前**，为了让系统能输出诊断、计时、收中断、完成基本启动/设备发现而必须存在的驱动实现；
- **boot-required 不等于全部 P1/P2 驱动**：block/input/framebuffer/network/USB/audio/RTC/IOMMU 等主要属于主机启动后或 P1/P2；其中若目标启动必须（如无串口时的显示），由目标/板级另行登记；
- **BSP/arch 不等于驱动**：CPU 模式、页表/地址空间、GDT/IDT 入口、内存映射、镜像加载、启动固件/UEFI/BIOS 交互属于 BSP/arch/Pure 引导链；启动必需驱动只做设备编程与驱动接口；
- **实现归属**：全部在 `Man-driver-iso`；Pure 仓库只保留驱动宿主/DriverOps/ABI 胶水/加载/系统集成/镜像打包；BSP/板级启动在 ISO/板级项目；不把驱动实现放进 Pure/语言/UI/应用仓库（ED-51）。

## 2. 启动阶段与驱动清单

> 目标顺序：x86_64 QEMU/UEFI → Cortex-M → SBC（D58）；下表以 x86_64/QEMU 先行；其他架构按同层映射（如 ARM GIC/定时器）后续补。

### B0：最小可启动/诊断（必须）

| 驱动/能力 | 用途 | 说明/边界 | 阶段 |
|---|---|---|---|
| **早期串口/console**（UART/serial） | 最早诊断输出、panic/启动日志 | 轮询模式优先；不依赖中断/堆/宿主；QEMU 常用 16550 兼容；可复用 common UART 逻辑或 iso early 变体；板级端口/时钟由 BSP/固定平台参数提供 | 最先 |
| **早期定时器/时钟**（PIT/HPET/APIC timer/ACPI PM 按平台） | 延时/校准、单调时钟、超时/看门狗基础 | 先能提供单调 tick/频率；不依赖宿主调度；不隐藏线程；超时由调用方/IRQ 驱动 | 早期 |
| **中断控制器**（APIC/IOAPIC/MSI） | 接管/路由/屏蔽/确认中断，收设备 IRQ | x86_64 平台；IRQ 分配/策略/域归 Pure host；驱动负责硬件编程/ack/屏蔽；无 APIC 的平台按 arch/BSP 另定 | 早期 |
| **早期异常/中断入口**（arch/BSP，不是驱动库） | IDT/入口/上下文/EOI 边界 | 由 BSP/arch/Pure 引导链负责；本清单只标记接口边界，不把 arch 入口塞进驱动库 | BSP/arch |

**B0 完成判据（目标）**：QEMU/x86_64 能通过早期 console 输出启动/诊断；能读单调时钟/延时；能收到并确认至少一个中断源（如定时器/串口）；无宿主/堆/动态加载依赖。

### B1：进入通用设备发现/主机启动（按平台“必须/候选”，需评审）

| 驱动/能力 | 用途 | 说明/边界 | 阶段 |
|---|---|---|---|
| **ACPI 表解析/发现**（MADT/FADT 等） | 获取中断控制器/定时器/电源/设备信息 | 作为 iso 驱动库的发现/平台适配组件或由 BSP 提供；是否 boot-required 按目标（QEMU 简单平台可先用固定平台信息）；不把 ACPI 解释器膨胀进内核；不依赖完整 AML 执行（按最小需求） | B1/候选 |
| **PCI 配置访问/枚举** | 发现 PCI 设备（后续 block/network/input/显示等） | 可作 B1 必需或 P1（按目标/是否需要 PCI 设备才启动）；只做配置空间/枚举，不做设备驱动；IOMMU/热插拔后置 | B1/P1 |
| **启动必需平台设备**（如 QEMU 必需显示/块/输入） | 某些目标没有串口/需要显示/启动盘 | 按目标登记；不能默认纳入全部；需场景/证据；一般优先串口诊断 | 按目标 |

> **待用户/路线图确认**：ACPI、PCI、显示、块/输入是否进入 B1 的“必须”集；默认先以 QEMU 串口 + 定时器 + APIC/IOAPIC 跑通 B0，再按目标扩 B1。**不预先把 P1 全塞进 boot-required。**

### P1/P2（不是 boot-required，主机启动后/后续）

- **P1**：IOMMU、block、input、framebuffer/display、network（含 Ethernet/NIC，D194/D196）、系统 DMA/IRQ/电源/热插拔；
- **P2**：USB、audio、RTC；
- **P3**：GPU/camera 等不承诺；**WiFi/蓝牙不在“不承诺”项**：按 D194/D196 纳入 1.0 有限 HCL（Ethernet 先、WiFi/蓝牙后；服务/栈 P4，非 boot-required；不承诺所有芯片）；
- 这些由 `Man-driver-iso` 的对应驱动包提供，经 Pure 驱动宿主加载/绑定；不阻塞 B0/B1 的最早启动；若某目标必须，按目标单独登记为 B1 扩展，不改通用清单。
- **D194/D196 注记**：WiFi/蓝牙与 Ethernet 的有限 HCL 属 1.0 日常 Must，不改变 B0/B1 启动必需范围（B0/B1 不含 WiFi/蓝牙）；驱动/服务/芯片/固件/许可/监管/真机验收按 Pure 26/27 与路线评审，非 boot-required、不承诺所有芯片。

## 3. 启动顺序与依赖（目标）

```text
BSP/arch/boot（CPU/内存/页表/入口；不由驱动库实现）
  → B0 早期 console
  → B0 早期 timer/clock
  → B0 中断控制器（APIC/IOAPIC/MSI；或 arch 等价）
  → B1 ACPI/PCI（按平台/候选）
  → Pure 驱动宿主/DriverOps/设备服务就绪
  → P1/P2 驱动按宿主加载/绑定
```

约束：

- **无循环依赖**：B0 驱动不得依赖“从磁盘加载驱动/主机服务/堆分配”；启动必需驱动必须能**内置/链接进镜像**或由 BSP/固定平台表绑定；
- 初始化顺序显式：console 先于其他日志；timer 先于超时；中断控制器先于依赖 IRQ 的设备；ACPI/PCI 先于 PCI 设备驱动；
- 失败回退：早期 console 失败 → BSP/固件输出/最小串口；timer/IRQ 失败不得假装成功；至少保留诊断路径；
- 不假设 SMP/热插拔/IOMMU 在 B0 可用；SMP/AP 启动、IOMMU、电源管理由 Pure 宿主/架构协作，后续定义；
- 启动必需驱动使用**早期最小接口**（轮询/同步/固定平台信息）或受限 DriverOps；不调用 Pure 私有内核符号；不依赖 UI/应用/语言仓库运行时；
- 启动必需驱动与运行时驱动可共享驱动逻辑（common/iso），但**启动变体不得依赖宿主服务/动态加载**；启动路径与运行时路径的差异显式文档化。

## 4. 与 BSP / ISO 镜像 / Pure 宿主的边界

| 责任 | 归属 | 说明 |
|---|---|---|
| CPU 模式/内存/页表/启动入口/固件/UEFI/BIOS | BSP/arch/引导链（ISO/板级/Pure 引导） | 不是驱动库；C/asm 最小边界 |
| 早期 console/timer/中断控制器/ACPI/PCI 等设备编程 | `Man-driver-iso` | B0/B1 实现；不写内核私有符号 |
| 板级端口/时钟/pinmux/平台参数 | BSP/ISO 项目 | 交给驱动/启动表；驱动不自行猜板级 |
| DriverOps/驱动宿主/加载/IRQ/DMA/IOMMU/设备管理/隔离/日志/镜像打包 | Pure 仓库 | 驱动包符合宿主契约；宿主策略/版本/集成 |
| 镜像构建/链接/内置 B0/B1 包 | ISO 构建链 | 按启动顺序链接/初始化；不依赖动态加载；镜像内容/签名/回滚按 Pure/构建策略 |
| 驱动包实现/测试/接口适配 | `Man-driver-iso` | 通过版本化接口/DeriverOps 胶水；不复制 host/私有 ABI |

- **B0/B1 驱动不走“先加载主机再加载驱动”**：它们在镜像构建时链接/内置或由 BSP 表绑定；Pure 驱动宿主在 B1 后接管/加载运行时驱动；
- **DriverOps/宿主**：由 Pure 02/宿主设计定义；iso 驱动通过声明接口适配；同一实现可同时用于内置启动与宿主加载时，必须区分早期/运行时能力； 
- **启动必需驱动不复制 Pure 源**；Pure 不实现它们（ED-51）；两边通过版本化接口/包/测试协作。

## 5. 能力与安全（启动路径）

- 启动必需驱动仍遵循能力/MMIO/IRQ/DMA 规则：优先通过平台/引导授予的能力/固定平台参数，不接收来自外部的裸物理地址；无宿主早期阶段的“固定平台参数”显式、最小、可审计；
- 无隐藏分配/线程/锁/阻塞；早期 console 可轮询；定时器/中断处理短小；不依赖调度；
- unsafe/MMIO/中断入口最小化、审计、写理由；BSP/arch 入口与驱动设备编程边界清晰；
- 错误可见：启动驱动失败写诊断/回退；不静默继续/假成功；panic=abort 只在不可恢复；
- 安全边界不因“启动早期”放宽：不暴露 MMIo/能力给应用/UI；应用永不直接使用启动驱动；
- 不把 full ACPI/PCI/IOMMU/网络/显示/电源管理塞进 B0；按阶段/能力裁剪。

## 6. 测试与验收（目标）

- **B0 QEMU 测试**：x86_64 QEMU 启动 → 早期 console 输出/诊断；timer 读/延时；APIC/IOAPIC 至少一个中断（定时器/串口）被接收/确认；失败回退用例（无串口/初始化失败）；无宿主/堆/动态加载依赖；
- **B1 测试**（按范围）：ACPI 表最小发现/错误表；PCI 配置枚举/无设备/错误；不依赖完整 AML/设备驱动；
- **驱动库测试**：mock/寄存器级 + QEMU；启动变体与运行时变体的共享/差异测试；
- **Pure 集成测试**（后续）：宿主加载/绑定/B0 内置驱动交接/失败隔离；ISO 镜像启动测试；不能由 iso mock 代替；
- **负例**：初始化失败/缺能力/无中断/超时/设备不存在/不支持平台；不静默/不伪造； 
- **证据**：版本/命令/QEMU 日志/串口输出/启动耗时/资源；不写死数字；无证据不宣称可启动/可用；
- **测试纪律**：QEMU 超时回收、清理自己进程/孤儿；不按名全局杀；不把 QEMU/驱动测试托管给外部；**Gate-E 前不写实现**（Gate-L 只是语言前置）。

## 7. 阶段与验收（不写工期）

| 阶段 | 交付 | 门/依赖 |
|---|---|---|
| **B0 规格**（现在） | 本清单 + Pure 宿主边界；驱动接口/启动顺序/测试计划 | 仅文档；**Gate-L/Gate-E 未过不写实现** |
| **B0 最小实现** | 早期 console + timer + 中断控制器（x86_64/QEMU）；mock/QEMU 证据 | **Pure 最后阶段**（Gate-E/四驱动/内核之后；Gate-S 入口后、GS-M3 前；当前搁置）；**Pure S0/M1 交付**；core/mock + GL-08 + driver 模式；镜像/BSP 入口；**不是 Gate-S 入口前置** |
| **B1 按平台** | ACPI/PCI/目标必需设备（范围评审后；QEMU/目标） | **B0 后**；范围确认；Pure 宿主/引导链配合 |
| **Pure 宿主集成** | DriverOps/加载/交接/失败隔离；运行时驱动加载 | **Gate-S/GS-M3**（B0 后）；Pure 驱动宿主/ABI；P1 运行时在宿主后；Pure 测试 |
| **P1/P2** | IOMMU/block/input/framebuffer/network/USB/audio/RTC | 按 Pure/P1–P2；不是 boot-required 默认 |

**验收原则**：B0 通过 = QEMU 实跑证据（console/timer/IRQ）+ 失败回退；B1 按确认范围；**Gate-E 前不写实现；B0 是 S0/M1/Gate-S 退出前提，不是 Gate-S 入口前置**；未过 Gate-L/Gate-E/目标未定不宣称。

## 8. 开放问题

| ID | 问题 | 当前口径 |
|---|---|---|
| `BOOT-OQ-01` | ACPI/PCI 是否进 B1 必须集 | QEMU 简单平台可先用固定平台参数；B1 范围需用户/路线图确认 |
| `BOOT-OQ-02` | 早期 console 用 common UART 还是 iso early 变体 | 允许共享逻辑；启动变体不依赖宿主/堆；细节实现前定 |
| `BOOT-OQ-03` | 定时器选择：PIT/HPET/APIC timer/ACPI PM | 按平台/目标；B0 至少单调时钟/延时；不假设单一设备 |
| `BOOT-OQ-04` | 中断控制器 arm/其他架构 | x86_64 APIC/IOAPIC 先；ARM GIC/定时器后续；不铺全硬件 |
| `BOOT-OQ-05` | 启动必需驱动内置/链接/初始化顺序 | ISO 镜像构建时内置/链接；BSP 表绑定；无循环依赖；细节与构建链定 |
| `BOOT-OQ-06` | B0 与 Pure 宿主交接/运行时驱动加载 | B0 B1 内置；宿主就绪后交接/加载；DriverOps/ABI 由 Pure 02 定 |
| `BOOT-OQ-07` | SMP/IOMMU/电源在启动路径的范围 | 不在 B0；IOMMU/电源 P1/host；SMP arch/Pure 后续 |
| `BOOT-OQ-08` | 真实硬件/固件（UEFI/BIOS）差异 | QEMU 先；真机按目标；ACPI/固件差异按 BSP/平台适配 |
| `BOOT-OQ-09` | 启动失败/回退/诊断最低保证 | 早期 console + 回退；timer/IRQ 失败不得假成功；无串口目标另定 |
| `BOOT-OQ-10` | 与 common/embedded 驱动共享边界 | 启动必需在 iso；便携 common；嵌入式 embedded；不复制；共享逻辑通过 core/包 |

> 本文件是启动必需驱动清单草案，不改变 D72，不构成实现/ABI 承诺；B1 范围未确认前不扩表。
