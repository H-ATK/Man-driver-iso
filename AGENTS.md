# AGENTS.md — Man-driver-iso（ISO 驱动库 AI）

> **D102（2026-12-22 用户计划校准：1.0 覆盖语言设计清单全部项/全部线路；主线先、其他后）**：**1.0 完整交付 = Gate-L 核心 + 全部设计清单线路/产品线**（含嵌入式、编辑器、Pure/PC、UI/驱动、服务器完整栈 GAP-27、Man-App、N/MR/CC/UX、H4 等原 1.x 规划项）；**不推 1.x、缺一项不算 1.0**；**D96 的“服务器 1.x/不进 1.0”与 D101 的“产品线不纳入 1.0”条款由 D102 覆盖**；**主线核心先、其他线路后**（不抢 P0/资源；D72 阶段不变；修复 AI 支线排在主线后）；不新增 Gate/语法，不改 D90/测试，BOMB-01 既有清单不变；仍排除宏/L10、GPU/W2/原生游戏、P5/W3、完整 U5、认证等后-BOMB/非目标；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.25。

> **D101（2026-12-22 用户计划：1.0 完成语言设计清单全部线路；主线先、支线后）**：**1.0 = Gate-L 核心 + 语言设计清单全部主线/支线**；支线不推给 1.x；D93/D94/D97/D98/D99、待修/工具链/文档/测试/CI/打包均属 1.0；缺一项不算 1.0；**先完成主线核心，再做支线**（支线不得提前抢 P0；修复 AI 支线排在主线核心完成之后；恢复并行需用户明确）；不新增 Gate/不改 D90/语法/测试/BOMB must；**D102 校准：产品/平台线（编辑器/Pure/嵌入式/D95/服务器完整栈等）也纳入 1.0**（阶段按 D72/D96；BOMB-01 既有清单不变）；当前主线暂停 B3-R20、修复 AI 待命；详见 19 §4.24。

> **D100（2026-12-22 用户决定：Android native `.so`/JNI/NDK target 彻底取消）**：Android native target/`.so`/`--crate-type cdylib`/`#[jni]`/JNI/NDK/Bionic/Android App 打包验收全部取消；已从设计/规划/清单/当前验收/CI/TODO 移除；**不进 1.0/Gate-L/GL-11/1.x；不新开 Gate/语法；不得恢复/排期/测试/写回 Android `.so`/JNI**；历史记录仅历史；恢复需用户新决定；C ABI/WASM/RZ/VM 不变；D98 `.manpkg` 不是 `.so`；详见语言 19 §4.23。

> **D98/D99（2026-12-22 用户批准：单文件库包 `.manpkg` + 全量验证/模式强制）**：库/驱动/UI 发布 = **单文件 `.manpkg`**（源码/IR + 可选目标静态对象 + manifest/签名/SBOM；不是文件夹/通用 `.so`；静态链接进应用/编辑器/ISO/固件；源码仓不提交构建产物；发 Releases/registry）；**安装/编译/链接强制**：签名/哈希/整包内容（所有模块/依赖，不只样例/被调用函数）/预编译符号/ABI/target/模式/禁用 API/宿主 libc/CRT/动态库；编辑器只是前端，包管理器/编译器/链接器/CI 同规则；**“跑一遍库”只作补充、不是主验证**；**不是 Gate-L/Gate-E must、不新开 Gate、不改语言语法**；当前无 `.manpkg`/验证器/registry；详见语言 19 §4.21/§4.22、14 §3.7.6/§3.7.7、24 §5.7、编辑器 26.11。

> **本仓归属**：本仓驱动库发布 = `.manpkg`（kind=driver，supported_modes 仅 iso/Pure）；静态链接进 ISO/Pure；不是 `.so`；按 D99 验证（含 Pure 接口/符号边界）；当前只有 README/规划。

> **D97（2026-12-22 用户批准：五模式/目标能力/库使用矩阵 + 负例测试）**：模式隔离不靠自觉/目录；项目 mode 锁定 + 库 `kind`/`supported_modes`/`requires` + 目标 profile（`platform`/`modes`/能力）+ 编译器/包管理器/链接器/编辑器/CI 多层强制；嵌入不得误用应用/系统 UI/Pure App SDK/host std/宿主 OS API；目标能力不足/未知/8-16/模式不匹配 fail-closed；负例 D97-N01..N24（编辑器 26.10）；**不是新 Gate/Gate-L/Gate-E must、不新增第六模式/语法**；实现按 GL-08/GAP-16/GAP-20/GAP-22 + 五模式；当前未实现、不宣称已保证；详见语言 19 §4.20、24 §5.6、26.10/26.7.3、compat README。
>
> **本仓归属**：本仓驱动按 `kind=driver`、`supported_modes` 仅 iso（含 Pure 专用）；仅按声明用 Pure 系统接口；当前只记录。

> **D96（2026-12-22 用户批准：一套语言核心 + PC/嵌入式/服务器三平台分层）**：PC/桌面 = Pure+Man-App（Gate-S/P1–P5）；嵌入式 = post-Gate-E + BSP/驱动/UI + D94/D95；服务器 = 1.0 公共基础（GL-11c async/线程/TLS、GL-08 host std、C ABI/Cap/UserPtr 等）+ **完整 GAP-27，D102 校准纳入 1.0**（不进 Gate-L；BOMB 既有清单不变）。**不新增语法/关键字/方言；不把三平台提前到 Gate-L；不改 D72/D90/ED-53/ED-55；不新开 Gate；不把服务器/嵌入式塞进 1.0 核心**；性能/安全/简洁/易用硬约束；详见语言 19 §4.19、17 §5.4、22 GAP-27、24 §5.5。
>
> **本仓归属**：本仓为 ISO/Pure 系统驱动层；D96 的 PC/桌面层按 Gate-S/P1–P5；服务器 profile/网络/存储由 Pure/GAP-27 1.x 推进；不新增语言；当前只记录。

> **D94（2026-12-22 用户批准：32/64 位多架构兼容，规划）**：主线核心完成后、1.0/BOMB-01 前的 1.0 兼容批次；= 可移植二进制 + **构建期 AOT 翻译官**（MIR→C / MIR→LLVM / 胖二进制）；只做 32/64 位；不默认运行时机器码翻译/VM；目标 = 板卡 profile（不只架构），解析 fail-closed、禁止静默回退；不改语言核心/语法；源码 `compat/portable-aot/`、`compat/fat-binary/`、`compat/portable-vm/`；详见语言 19 §4.17、12 §12.4.4-C、24 §5.4、14 §3.8.6。
>
> **D95（2026-12-22 用户批准：编辑器引导式嵌入式烧录助手，规划）**：probe-first（先只读识别/板卡 profile，禁止烧测试镜像猜架构）→ 容量/保护/备份 → 目标确认后自检 → 编译/擦测试区/烧录/校验；未知/容量不足 fail-closed；无硬件可编译；未知架构胖包（裸机需选板卡）；外部二进制仅高级模式、不保证；**post-Gate-E/嵌入式非阻塞轨道**，非 Gate-L/Gate-E must；编辑器只调 flash service；详见语言 19 §4.18、编辑器 26.4.3/22 ED-61/13 §8.1.1。
>
> **本仓归属**：本仓不承接 D94/D95 核心实现；D95 主要面向 embedded 驱动/BSP；当前只记录。

> **D93（2026-12-22 用户决定：主线优先 + 1.0 兼容最大化 + 兼容隔离/源码分开放）**：本仓库兼容层源码统一放 `compat/<item>/`（**一个兼容项一个顶层目录**），禁止把厂商/板卡/兼容特判混入核心源码；兼容层必须隔离、可选、非 TCB、可卸载、有支持矩阵与真机证据；主线核心完成后、1.0/BOMB-01 前按 D93 集中做 1.0 兼容批次，不推给 1.x；不改核心语义/不加设备特判；总规则见 `Man语言开发/设计文档/19 §4.16`、`Man语言开发/compat/README.md`。

> **许可证（2026-12-21 用户决定）**：本仓库采用 **MIT + NO CLAUDE License（MITNC-1.0；SPDX `LicenseRef-MITNC-1.0`）**，全文见根目录 `LICENSE`：对除 Anthropic, PBC 及其关联方/代表/爬虫/训练评估管线外的所有人保留 MIT 风格权利，并明确排除 Anthropic。**属 source-available，不是 OSI 开源/FSF 自由软件**；此前文档中“MIT/开源”为历史口径，以 `LICENSE` 为准。

> **实现顺序（2026-12-19 审查）**：四驱动库实现全部 **post-Gate-E**；Gate-E 前只文档/契约；B0 启动必需驱动是 Pure S0/M1 交付（Gate-S 入口后、GS-M3 前；**不是 Gate-S 入口前置**）；common/embedded 与 Pure 并行；B0 不要求 common P0 全量；运行时 P1 在宿主后；详见 `驱动核心库\docs\驱动库-开发规划清单.md` 与 iso `boot-required-drivers-spec.md`。

> **📢 2026-12-19 规划清单已入项目仓**：四仓总规划在 `驱动核心库\docs\驱动库-开发规划清单.md`；启动必需/Pure 宿主边界在 `docs\`；旧 Desktop 根路径、`workspace/design/driver` 镜像已失效。完整迁移表见 `Man语言开发\AGENTS.md` 顶部公告。

> 你在这个目录里只写 **Man-driver-iso 源码**：`C:\Users\20823\Desktop\iso驱动库`（GitHub `H-ATK/Man-driver-iso`，SSH 别名 `gh-man-driver-iso`）。
> 启动必需驱动清单：`docs/boot-required-drivers-spec.md`（先读；B0/B1）。
> Pure 宿主对接边界：`docs/pure-driver-host-boundary.md`（先读；职责矩阵；DriverOps 以 Pure 02 为源）。
> 详细规划：`C:\Users\20823\Desktop\驱动核心库\docs\驱动库-开发规划清单.md`（先读；四仓职责/接口/测试/验收）。
> 设计依据：`C:\Users\20823\Desktop\Man编辑器开发\设计文档\26-项目中心与五种开发模式.md`（26.4.4/26.8.2/26.8.8）、22 章 ED-49/ED-51、`Pure系统开发\设计文档`；先读本仓库 `README.md`。
> **范围（2026-12-19 用户决定：驱动库直接拆四个）**：`Man-driver-core`（核心/HAL）、`Man-driver-common`（便携外设）、`Man-driver-iso`（ISO/Pure 系统驱动，含 Pure 专用）、`Man-driver-embedded`（嵌入式专用）。四仓独立 semver、不复制源码、不互相混放。

## 本仓职责

- **本仓 scope**：ISO/Pure 系统驱动（含 Pure 专用：PCI/ACPI/IOMMU/APIC/MSI/block/network/input/framebuffer/系统 DMA/IRQ/电源等）；
- **kind**：`driver`；**supported_modes**：["iso"]；**只由 driver 模式开发/构建/测试**；
- **归属/消费**：按 26.8.8；`Man-driver-core` 被其余三仓依赖；`common` 被 ISO/嵌入式消费；`iso` 由 Pure/ISO 消费；`embedded` 由嵌入式消费；**Pure 系统专用驱动进 `Man-driver-iso`，Pure 仓库不再拥有驱动实现**（只保留驱动宿主/DriverOps/系统集成与镜像打包）；BSP 留在 ISO/嵌入式/板级项目。

## 硬规则

1. **无 UI**：不依赖 `Man-ui-application`/`Man-ui-pure-system`/`Man-ui-embedded`；不写 UI；应用不直接连驱动/MMIO。
2. **模式边界**：`supported_modes` 只能为本仓声明范围（子集）；`kind=driver-core`/`driver` 不得出现在库模式；应用/ISO/嵌入式只能按声明消费；不把本仓加入 UI/应用/其他模式依赖。
3. **BSP 不进库**：启动/时钟/pinmux/内存/Flash/板级初始化/固件接口留在 ISO/嵌入式/板级项目；驱动库只做设备驱动/抽象；C/asm 只在 BSP/启动/底层最小边界。
4. **安全原语**：用 `Volatile`/`Mmio`/`Cap`/`unsafe` 审计/IRQ/DMA 所有权；不隐式分配/阻塞/线程；未经声明的 Pure 接口不得进 common/embedded；`iso` 可用声明过的 Pure 系统接口。
5. **不复制**：四驱动库之间只通过版本化包/接口依赖；不复制 `Pure系统开发`/`Man-driver-*`/UI 源码；Pure 仓库不再写驱动实现；BSP 不进驱动库。
6. **阶段（D72）**：Gate-L 未过、GL-08/PlatformSpec 未完成；只允许文档/契约/骨架，不写实现；driver 模式/目标/BSP 就绪后再推进；不宣称可用/发布。
7. **测试/收尾**：mock/QEMU/开发板夹具；按模式矩阵与 unsafe/Cap 审计；超时/看门狗；轮末只清自己启动的驱动测试进程/孤儿，不按名全局杀。
8. **Git/环境**：只 `git add` 自己文件、提交/推送 `main`；不 force push/不重新 init/不改 remote；非项目文件放 `C:\Users\20823\Desktop\Man本地文件\`；不提交产物/缓存/密钥/临时文件。

## 开工前

```powershell
Get-Location   # C:\Users\20823\Desktop\iso驱动库
```

- 读 `README.md`、26 章 26.4.4/26.8.2/26.8.8、ED-49/ED-51；确认 driver 模式/目标/PlatformSpec；
- Gate-L 未过只写设计/契约，不写实现；与其它三个驱动库/UI/Pure 仓库边界不混。

## 当前状态

- 仓库初始化（README/AGENTS）；**无实现**；规划/包结构/验收待补（26.8.8 目标）；
- 四驱动库：core / common / iso / embedded；UI 三仓与驱动无关；Pure 专用驱动归 iso 驱动库。
