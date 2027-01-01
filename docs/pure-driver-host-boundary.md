# Pure 驱动宿主与 ISO 驱动库边界（精简版）

> **状态**：设计草案，未实现/未冻结 ABI。**Gate-L 只是语言前置；实现须 Gate-E 后**；全部驱动 post-Gate-E；Pure 最后/搁置，B0/DriverOps 宿主随 Pure 恢复；不写实现。**本仓已公开（D507）；MITNC-1.0 可商用+公开源码（非 OSI）；LICENSE 不改。** 旧版见备份 `Man大文件\token-slim-2027-01-01\iso驱动库\`。依据：Pure 02/03/系统路径、driver-core、本仓 boot 清单、四仓总规划、ED-51、D57/D58。
> **路线/许可（D503/D505）**：语言→编辑器→四驱动库→Man 嵌入式通用内核→Pure（最后/搁置）；Man-App 暂搁置、MITNC-1.0；BOMB 在 Pure 后；不新增 Gate。Pure 恢复时计划 PolyForm Noncommercial 1.0.0 + 反 Anthropic/Claude 附加条款（当前 LICENSE 仍 MITNC、不改、非 OSI）；内核计划仓 `Man-embedded-kernel`（K0 才建，不早于四驱动库）；K1=QEMU riscv32 virt + STM32F407G-DISC1，K2=ESP32-C6-DevKitC-1 + I2C/SPI；K1 后公开源码，二进制/Release 不发布。
## 1. 一句话边界/职责
- **`Man-driver-iso` 拥有 ISO/Pure 驱动实现（含 Pure 专用、启动必需）；Pure 仓拥有驱动宿主/DriverOps/ABI胶水/加载/系统集成/镜像打包；BSP/板级启动在 ISO/板级；应用永不直接使用驱动。** 驱动实现不写进 Pure；Pure 不复制/内嵌 iso 源码；iso 不调用 Pure 私有内核符号/不把 host 内部布局当 API；双方经版本化 DriverOps/驱动包协作，接口版本协商；boot-required 可镜像内置/链接、宿主就绪前运行，宿主加载运行时驱动走 DriverOps；共用实现时区分早期/运行时能力。
## 2. 职责矩阵
| 项 | ISO 驱动库 | Pure 仓 | ISO/BSP/构建 |
|---|---|---|---|
| 驱动实现 | 所有 ISO/Pure 驱动（含 Pure 专用、启动必需） | 不拥有 | BSP/板级启动不由驱动库 |
| DriverOps/宿主 ABI/布局 | 只按声明适配；不定义/冻结 | 定义/版本化/宿主实现 | — |
| 发现/加载/绑定/热插拔 | 元数据/接口；不自行注册内核 | 设备管理/加载/绑定/热插拔 | BSP/平台表可提供启动静态信息 |
| IRQ 域/分配/路由/策略 | 硬件编程/ack/屏蔽/状态 | IRQ 域/分配/路由/策略/上半部调度 | BSP/arch 入口/平台信息 |
| DMA/IOMMU 策略/域 | IOMMU 硬件驱动（能力）；设备 DMA | 地址空间/DMA/IOMMU 域/权限/回收 | 板级/平台信息 |
| 内存/页表/能力授予 | 接收能力/固定平台参数；不扩权 | 地址空间/内核对象/能力授权/回收 | BSP/引导内存映射 |
| 时钟/超时/事件/调度/下半部 | timer 硬件/中断源；不隐藏线程/调度 | 时钟/事件/调度/任务/等待/超时策略 | BSP/arch |
| 电源/挂起/恢复/热插拔策略 | 设备内实现；不定义全局策略 | 策略/设备生命周期/热插拔 | 平台/固件 |
| 驱动崩溃隔离/重启/回收 | 不自行恢复宿主全局；提供重置/清理 | 宿主进程隔离/重启/资源回收 | — |
| 镜像打包/链接/签名/回滚 | 提供驱动包/启动必需包 | 镜像/打包/签名/回滚策略 | ISO 镜像构建/链接/启动介质 |
| 驱动级测试 | mock/QEMU/规格 | — | — |
| 宿主集成/端到端 | 配合 | DriverOps/加载/失败隔离/系统集成 | 镜像启动/QEMU/真机 |
| 启动必需范围/顺序 | 实现/清单 | 宿主/交接/镜像启动策略 | BSP/启动链/镜像构建 |
- 不越界：Pure 不写/不复制驱动、不把 drivers 放回 Pure（ED-51）；iso 不写内核/进程/权限/AppReg/调度/签名/宿主 ABI；BSP 不塞驱动库；应用/UI/语言仓不写驱动；common/embedded 不依赖 Pure；可共用 core/common，但 Pure 专属接口/策略不泄 common/embedded。
## 3. 启动必需（B0/B1）与运行时
- B0/B1 见 boot 清单：early console/timer/中断控制器；ACPI/PCI/按平台；镜像内置/链接或 BSP 表绑定，不依赖宿主加载/堆/动态加载；早期最小接口/固定平台参数/能力；不调 Pure 私有符号、不依赖完整 DriverOps；宿主就绪后启动→运行时服务交接由 Pure/镜像定，B0 不假装完整宿主生命周期；实现不写 Pure，Pure 只启动链/宿主/打包/交接。
- 运行时 P1/P2：经 Pure DriverOps/宿主加载/绑定；设备发现/枚举/匹配由宿主/设备管理（ACPI/PCI 供信息）；驱动包声明设备匹配/能力/IRQ/DMA/IOMMU/版本/阶段/依赖，宿主校验/授权/绑定；能力由宿主授予（MMIO/IRQ/DMA/IOMMU/时钟/电源），驱动不收裸物理地址、不自行申请特权；IRQ/DMA/IOMMU/电源/热插拔/挂起恢复/移除/崩溃：设备侧归驱动，策略/生命周期/隔离/回收归宿主；驱动不访问进程/文件/网络/UI/应用；可复 core/common，iso 专属接口/策略不泄 common/embedded。
## 4. DriverOps/版本/ABI
- ABI 源：Pure 02 为 DriverOps/host 规范源；本文件不重定义字段/调用约定/布局；接口/包版本化，驱动声明兼容范围，宿主校验，不匹配显式拒绝；D1/D2 草案不冻结 ABI；Gate-L/GL-08/Pure 驱动宿主稳定前不承诺第三方二进制兼容；破坏变更走版本/迁移。
- 不泄漏：内核内部结构/容器/调度器/进程模型/Pure 私有符号不可作驱动接口；不因能链接进镜像就依赖私有符号；启动必需可用受限早期接口/构建期绑定但须明确契约/边界，与运行时差异/转换显式，不把 B0 临时接口变长期 ABI；能力/安全：Cap/句柄由宿主/平台提供，驱动不伪造/扩权，unsafe/MMIO/IRQ/DMA 按 core 契约/语言规则审计；错误/恢复：可恢复返回；宿主隔离/重启/回收；驱动不假设宿主替其修状态；启动失败有回退诊断。
## 5. 归属/代码/仓库规则
- `Man-driver-iso`：驱动包（boot/Pure/系统设备）、接口适配、驱动级测试，不写宿主；`Pure系统开发`：驱动宿主/DriverOps/ABI胶水/设备管理/IRQ/DMA/IOMMU/系统服务/镜像打包/系统集成测试，不写驱动；ISO/BSP/板级：启动链/固件/UEFI/BIOS/pinmux/时钟/内存/平台表，C/asm 最小边界；共享 `Man-driver-core`（HAL/能力/IRQ/DMA/测试）、`Man-driver-common`（便携外设）、`Man-driver-embedded`（嵌入），不复制；跨仓只版本化包/接口，不 submodule/junction/`../` 源码依赖，不把纯/私有 ABI 打公共接口；文档：本文件+boot 清单+Pure 02/03/路径+26.8.8/ED-51；变更同步两边，不私改对方仓。
## 6. 测试/证据/协作
驱动级：mock/寄存器/QEMU（B0 console/timer/IRQ；B1 按范围；错误/回退/移除）；Pure 宿主级：DriverOps 版本/加载/绑定/能力/IRQ/DMA/IOMMU/失败隔离/重启/热插拔，不复制驱动，用 iso 发布包；ISO 镜像/端到端：B0/B1 内置/链接/顺序/回退；QEMU/真机；镜像内容/签名/回滚；联合验收：iso mock 不代替 Pure 宿主测试，宿主测试不代替驱动硬件测试；证据绑版本/命令/环境；失败注入：缺能力/错版本/设备不存在/IRQ 风暴/DMA 超时/宿主崩溃/驱动崩溃/移除中，不伪造/不静默；测试纪律：QEMU/驱动超时回收/清自己进程/不全局按名杀/无 UI/应用参与/不受理 UI；协作：PR/接口评审/契约测试/集成测试；共享锁/提交按各自 AGENTS，不互替提交/回滚，只改自己部分。
## 7. 阶段（不写工期）
| 阶段 | 交付 | 依赖 |
|---|---|---|
| H-0 边界/契约（现在） | 本文件+boot 清单+DriverOps 引用+测试计划 | 仅文档；Gate-L/Gate-E 未过不写实现 |
| H-1 启动必需（B0） | early console/timer/中断控制器+QEMU 证据 | **Pure 最后阶段**（Gate-E/四驱动/内核之后；Gate-S 入口后、GS-M3 前；当前搁置）；Pure S0/M1 交付；GL-08/driver 模式；BSP/镜像；不是 Gate-S 入口前置 |
| H-2 Pure 宿主接口/DriverOps 对接 | 驱动包适配/加载/绑定/交接/失败隔离 | Gate-S/GS-M3（B0 后）；Pure 02/宿主实现；DriverOps 版本 |
| H-3 运行时（P1） | IOMMU/block/input/framebuffer/network 等+宿主集成 | 宿主/DriverOps 后；Pure P1；iso 驱动包；测试 |
| H-4 P2 | USB/audio/RTC | 后置/按需 |
**验收**：边界/职责清晰；驱动实现只在 iso；Pure 只宿主/集成；boot-required 内置/链接无循环依赖；DriverOps 版本化/拒错配；启动/宿主/端到端证据齐全；无越界/复制/私有符号；未过门不宣称。Gate-E 前不写实现；B0 属 S0/M1（不是 Gate-S 入口前置）；H-2 在 B0 后（GS-M3）；H-3 在宿主后。
## 8. 开放问题
HOST-OQ-01 DriverOps 结构/调用/热插拔/版本细节（Pure 02 为源）；02 boot-required 内置/链接/BSP 绑定/交接（镜像/启动链定；无循环；B0 无宿主）；03 IRQ 域/路由/MSI/共享中断归属（host 策略；iso 硬件编程）；04 IOMMU/DMA 域/权限/回收与 iso IOMMU（host 域/策略；随 Pure 06/IOMMU）；05 崩溃/重启/资源回收/热插拔责任（宿主隔离/重启；驱动可重置/清理）；06 启动/运行时复用/差异（可共享 core/common；启动变体不依赖宿主；差异文档化）；07 包签名/分发/镜像内置清单（按 Pure/构建/发布策略）；08 ACPI/PCI 发现/匹配归属；09 SMP/电源/挂起/热插拔/真机范围；10 第三方驱动/ABI 稳定时间（Gate-L/GL-08/Pure 宿主稳定后另定）。
> 本文件不改变 D72/D503/D505；DriverOps/宿主细节以 Pure 02/后续评审版为准；不写实现/不改 LICENSE。
