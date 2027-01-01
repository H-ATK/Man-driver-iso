# ISO/Pure 启动必需驱动清单（B0/B1·精简版）

> **状态**：设计草案，未实现/未冻结 ABI。**Gate-L 只是语言前置；实现须 Gate-E 后**且目标/BSP/评审就绪；**全部驱动 post-Gate-E**；Pure 最后且当前搁置，B0/Pure 宿主随 Pure 恢复；不写实现。**本仓已公开（D507）；MITNC-1.0 可商用+公开源码（非 OSI）；LICENSE 不改。** 旧版见备份 `Man大文件\token-slim-2027-01-01\iso驱动库\`。依据：四仓总规划、driver-core 契约、Pure 02/03/系统路径、D57/D58、ED-51、编辑器 26.8.8。
> **路线/许可（D503/D505）**：语言→编辑器→四驱动库→Man 嵌入式通用内核（K0–K3 非 Gate）→Pure（最后/搁置）；Man-App 暂搁置、MITNC-1.0；BOMB 在 Pure 后；不新增 Gate。Pure 恢复时计划 PolyForm Noncommercial 1.0.0 + 反 Anthropic/Claude 附加条款（当前 LICENSE 仍 MITNC、不改、非 OSI）。内核计划仓 `Man-embedded-kernel`（K0 才建，不早于四驱动库）；K1=QEMU riscv32 virt + STM32F407G-DISC1，K2=ESP32-C6-DevKitC-1 + I2C/SPI；K1 后公开源码、二进制/Release 不发布。
## 1. 定义/边界
- **boot-required**：在 Pure 驱动宿主/通用设备服务可用前，为输出诊断、计时、收中断、基本启动/设备发现而必须存在的驱动；不等于全部 P1/P2（block/input/framebuffer/network/USB/audio/RTC/IOMMU 主要后置，若目标必须则按目标登记为 B1 扩展）。
- **BSP/arch≠驱动**：CPU 模式/页表/地址空间/GDT/IDT/入口/内存映射/镜像加载/UEFI/BIOS 属 BSP/arch/Pure 引导链；启动必需驱动只做设备编程/接口。
- **归属**：全部在 `Man-driver-iso`；Pure 只留宿主/DriverOps/ABI胶水/加载/系统集成/镜像打包；BSP/板级启动在 ISO/板级；不把驱动实现放 Pure/语言/UI/应用（ED-51）。
- 顺序：**Gate-E 前不写 Pure/ISO B0 实现**；Pure 最后阶段、Gate-S 入口 E1–E7 后，B0 与 Pure 引导链同属 **Pure S0/M1**（Gate-S 退出前提，不是入口前置），在 GS-M3 宿主/DriverOps 前完成；B0 不需 common P0 全量（core/mock+BSP/镜像必要）；B1 在 B0 后；P1 运行时在宿主后；B0 属 S0/M1、随 Pure 恢复，当前搁置。
## 2. 启动阶段与清单
### B0（最小可启动/诊断，必须）
| 驱动/能力 | 用途 | 说明/边界 | 阶段 |
|---|---|---|---|
| 早期串口/console（UART/serial） | 最早诊断、panic/启动日志 | 轮询优先；不依赖中断/堆/宿主；QEMU 常 16550 兼容；可复用 common UART 或 iso early；板级端口/时钟由 BSP/固定平台参数 | 最先 |
| 早期定时器/时钟（PIT/HPET/APIC timer/ACPI PM 按平台） | 延时/校准/单调时钟/超时 | 先提供单调 tick/频率；不依赖宿主调度；不隐藏线程；超时由调用方/IRQ | 早期 |
| 中断控制器（APIC/IOAPIC/MSI） | 接管/路由/屏蔽/确认中断、收设备 IRQ | x86_64 平台；IRQ 分配/策略/域归 Pure host；驱动做硬件编程/ack/屏蔽；无 APIC 平台按 arch/BSP | 早期 |
| 早期异常/中断入口（arch/BSP，不是驱动库） | IDT/入口/上下文/EOI | BSP/arch/Pure 引导链；只标接口边界，不塞驱动库 | BSP/arch |
**B0 判据（目标）**：QEMU/x86_64 经早期 console 输出启动/诊断；读单调时钟/延时；收/确认至少一中断源（timer/serial）；无宿主/堆/动态加载依赖。
### B1（发现/主机启动，按平台“必须/候选”，需评审）
ACPI 表解析/发现（MADT/FADT 等；供中断控制器/定时器/电源/设备信息；可作 iso 发现/平台组件或 BSP；QEMU 简单平台可固定参数；不全 AML）；PCI 配置访问/枚举（发现 PCI 设备；B1 必需或 P1 按目标；只配置/枚举不做设备驱动；IOMMU/热插拔后置）；启动必需平台设备（无串口/需显示/启动盘等，按目标登记，不默认全纳）。待用户/路线确认 ACPI/PCI/显示/块/输入是否入 B1 必须集；默认 QEMU 串口+timer+APIC/IOAPIC 跑 B0，再按目标扩 B1；不把 P1 全塞 boot-required。
### P1/P2/P3（非 boot-required）
P1：IOMMU、block、input、framebuffer/display、network（含 Ethernet/NIC，D194/D196）、系统 DMA/IRQ/电源/热插拔；P2：USB、audio、RTC；P3：GPU/camera 等不承诺，WiFi/蓝牙不在不承诺项（见下）。由 iso 对应包经 Pure 宿主加载/绑定，不阻塞 B0/B1；若目标必须按目标登记 B1 扩展。
- **D194/D196 注记**：Ethernet/WiFi/蓝牙 1.0 有限 HCL（Ethernet 先、WiFi/蓝牙后；服务/栈 P4；非 boot-required；不承诺所有芯片）；B0/B1 不含 WiFi/蓝牙；芯片/固件/许可/监管/真机验收按 Pure 26/27 与路线评审。
## 3. 启动顺序/依赖
```text
BSP/arch/boot（CPU/内存/页表/入口；不由驱动库）
→ B0 early console → B0 timer/clock → B0 中断控制器（APIC/IOAPIC/MSI 或 arch 等价）
→ B1 ACPI/PCI（按平台/候选）→ Pure 驱动宿主/DriverOps/设备服务
→ P1/P2 驱动按宿主加载/绑定
```
约束：无循环依赖（B0 不依赖从盘加载/主机服务/堆；可内置/链接镜像或 BSP/固定平台表绑定）；初始化顺序显式（console 先于日志；timer 先于超时；中断控制器先于依赖 IRQ 设备；ACPI/PCI 先于 PCI 设备）；失败回退（console 失败→BSP/固件/最小串口；timer/IRQ 失败不假装成功；保留诊断）；不假设 SMP/热插拔/IOMMU 在 B0；启动驱动用早期最小接口（轮询/同步/固定平台信息）或受限 DriverOps，不调 Pure 私有符号，不依赖 UI/应用/语言运行时；可与运行时共享逻辑但启动变体不依赖宿主/动态加载，差异文档化。
## 4. BSP/ISO镜像/Pure宿主边界
CPU/内存/页表/入口/固件/UEFI/BIOS→BSP/arch/引导链；早期 console/timer/中断控制器/ACPI/PCI 设备编程→iso；板级端口/时钟/pinmux/平台参数→BSP/ISO；DriverOps/宿主/加载/IRQ/DMA/IOMMU/设备管理/隔离/日志/镜像打包→Pure；镜像构建/链接/内置 B0/B1→ISO 构建链（按顺序链接/初始化，不依赖动态加载；镜像内容/签名/回滚按 Pure/构建）；驱动实现/测试/接口适配→iso。
- B0/B1 驱动不走“先加载主机再加载驱动”：镜像构建时链接/内置或 BSP 表绑定；Pure 宿主在 B1 后接管/加载运行时驱动；DriverOps/宿主由 Pure 02/宿主设计定义，iso 通过声明接口适配；同一实现用于内置/宿主加载须区分早期/运行时能力；启动必需驱动不复制 Pure 源，Pure 不实现它们（ED-51），双方版本化接口/包/测试。
## 5. 能力与安全（启动路径）
能力/MMIO/IRQ/DMA 规则：优先经平台/引导授予能力/固定平台参数；不接收外部裸物理地址；无宿主早期固定平台参数显式/最小/可审计；无隐藏分配/线程/锁/阻塞（早期 console 可轮询；timer/中断短小；不依赖调度）；unsafe/MMIO/中断入口最小化/审计/写理由；BSP/arch 入口与设备编程边界清晰；错误可见（失败写诊断/回退，不静默/假成功；panic=abort 仅不可恢复）；安全边界不因启动早期放宽（不暴露 MMIO/能力给应用/UI；应用永不直接用启动驱动）；不把 full ACPI/PCI/IOMMU/网络/显示/电源塞 B0。
## 6. 测试与验收
B0 QEMU：x86_64 QEMU 启动→早期 console 输出/诊断；timer 读/延时；APIC/IOAPIC 至少一中断（timer/serial）接收/确认；失败回退（无串口/init 失败）；无宿主/堆/动态加载。B1（按范围）：ACPI 最小发现/错误表；PCI 枚举/无设备/错误；不依赖完整 AML/设备驱动。驱动库：mock/寄存器级+QEMU；启动/运行时共享/差异测试。Pure 集成（后续）：宿主加载/绑定/B0 内置交接/失败隔离；ISO 镜像启动；不能由 iso mock 代替。负例：init 失败/缺能力/无中断/超时/设备不存在/不支持平台，不静默/不伪造。证据：版本/命令/QEMU 日志/串口输出/启动耗时/资源，不写死数字；无证据不宣称可启动/可用；QEMU 超时回收/清自己进程/不按名全局杀/不把 QEMU 托管外部；**Gate-E 前不写实现**。
## 7. 阶段与验收
| 阶段 | 交付 | 门/依赖 |
|---|---|---|
| B0 规格（现在） | 本清单+Pure 宿主边界+接口/启动顺序/测试计划 | 仅文档；Gate-L/Gate-E 未过不写实现 |
| B0 最小实现 | early console+timer+中断控制器（x86_64/QEMU）；mock/QEMU 证据 | **Pure 最后阶段**（Gate-E/四驱动/内核之后；Gate-S 入口后、GS-M3 前；当前搁置）；Pure S0/M1 交付；core/mock+GL-08+driver 模式+镜像/BSP；不是 Gate-S 入口前置 |
| B1 按平台 | ACPI/PCI/目标必需设备（范围评审后；QEMU/目标） | B0 后；范围确认；Pure 宿主/引导链配合 |
| Pure 宿主集成 | DriverOps/加载/交接/失败隔离；运行时加载 | Gate-S/GS-M3（B0 后）；Pure 驱动宿主/ABI；P1 在宿主后；Pure 测试 |
| P1/P2 | IOMMU/block/input/framebuffer/network/USB/audio/RTC | 按 Pure/P1–P2；非 boot-required 默认 |
**验收原则**：B0=QEMU 实跑（console/timer/IRQ）+失败回退；B1 按确认范围；Gate-E 前不写实现；B0 是 S0/M1/Gate-S 退出前提，不是入口前置；未过 Gate-L/Gate-E/目标未定不宣称。
## 8. 开放问题
BOOT-OQ-01 ACPI/PCI 是否入 B1 必须集；02 early console 用 common UART 还是 iso early 变体（可共享逻辑，启动变体不依赖宿主/堆）；03 timer 选择 PIT/HPET/APIC/ACPI PM（按目标，B0 至少单调时钟/延时）；04 中断控制器 ARM/其他架构（x86 先，GIC/定时器后续）；05 启动必需驱动内置/链接/初始化顺序；06 B0 与 Pure 宿主交接/运行时加载（B0/B1 内置；宿主就绪后交接；DriverOps 由 Pure 02）；07 SMP/IOMMU/电源范围；08 真机固件差异（QEMU 先，按目标）；09 启动失败/回退/诊断最低保证；10 与 common/embedded 共享边界（启动必需在 iso、便携 common、嵌入 embedded，不复制，共享经 core/包）。
> 本清单不改变 D72/D503/D505；B1 范围未确认前不扩表。
