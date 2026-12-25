<div align="center">

# 0xAF-Re (`re-agent`)

**可验证的逆向工程与 CTF 智能体 + 3D 取证指挥台**

> *模型很会猜，但逆向工程只相信可复现的证据。*

`Planner` / `Executor` / `Researcher` / `Auditor` 四角色解耦路由 · 五道宿主强制防线 · 24 个本地纯 Go 二进制/逆向工具 + 10 个证据与验证治理工具（共 34 个内置工具） · 30 项嵌入式逆向技能 · 90ms 实时终端 HUD · Wails v2 原生桌面端与免安装 3D WebGL 取证剧场

**[English](./README.md) | [简体中文](./README_CN.md)** · **[🌐 在线官网与文档](https://overkazaf.github.io/re-agent/index.zh-CN.html)** · **[▶ 免安装在线体验 3D 取证工作台](https://overkazaf.github.io/re-agent/gui-demo/)** · **[工作流标准规范](./docs/WORKFLOW_STANDARD.md)** · **[交互式架构图](https://overkazaf.github.io/re-agent/diagrams/0xaf-re-agent-architecture.zh-CN.html)**

[![Stars](https://img.shields.io/github/stars/overkazaf/re-agent?style=flat-square&color=22d3ee)](https://github.com/overkazaf/re-agent/stargazers)
[![Go](https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Live 3D Demo](https://img.shields.io/badge/在线体验-3D_取证剧场-22d3ee?style=flat-square)](https://overkazaf.github.io/re-agent/gui-demo/)
[![Multi-Role](https://img.shields.io/badge/角色路由-Planner_%7C_Executor_%7C_Researcher_%7C_Auditor-f59e0b?style=flat-square)](#多角色路由与模型配置)
[![Built-in Tools](https://img.shields.io/badge/内置工具-24_本地逆向_%2B_10_取证治理_(34)-10b981?style=flat-square)](#完整内置工具速查手册24-本地逆向--10-取证治理--34)
[![RE Skills](https://img.shields.io/badge/嵌入式技能-30-a78bfa?style=flat-square)](#30-项嵌入式逆向技能与本地知识库)
[![License](https://img.shields.io/github/license/overkazaf/re-agent?style=flat-square&color=58a6ff)](./LICENSE)

<br>

<p align="center">
  <img src="docs/shots/gui-3d-overview.png" alt="0xAF-Re 3D 取证剧场：7 站点空间阶段轨道与实时因果证据 DAG" width="450">
  <img src="docs/shots/dashboard.png" alt="0xAF-Re 终端指挥台：FLOW / TOOLS / PLAN / THINK / TELE" width="450">
  <br>
  <img src="docs/casts/dashboard.gif" alt="0xAF-Re 90ms 实时终端仪表盘动态演示" width="580">
</p>

</div>

---

## 为什么选择 `re-agent`（`0xAF-Re`）

主流通用编程智能体（**Claude Code**、**SWE-agent**、**Aider**）面向拥有现成单元测试与可信源码的软件仓库设计；而二进制逆向与 CTF 解题面临截然相反的工程约束：**剥离符号的不透明二进制**、**样本内恶意字符串/符号名诱导的提示词投毒**、**单次反汇编输出瞬间撑爆上下文窗口**，以及**大模型流利却错误的先入为主猜测**（例如误将自定义魔改算法当作标准 AES 而空转数十轮）。

`0xAF-Re` 编译为**单个静态 Go 可执行文件**（剥离符号后约 9 MB，冷启动约 27 ms，CLI 零 JS 运行时依赖），在同一内核上同时驱动 **90ms 实时终端指挥台** 与 **Wails v2 原生桌面端 + WebGL 3D 取证剧场**，并在 Go 宿主层硬性执行四大不变量：

1. **多角色解耦模型路由（`Planner` / `Executor` / `Researcher` / `Auditor`）：** 用高推理模型（`codex-sol`、`claude-opus`、`gemini-4-carbon`）负责顶层规划与可证伪假设设计，搭配高性价比高速模型（`deepseek-chat`、`glm-5.3-flash`、`gemini-4-neon` 或本地 `codex`/`claude` tmux 会话）高频驱动逆向工具——支持回合中实时热切换。
2. **任务级能力沙盒与 `UNTRUSTED DATA` 只追加证据账本：** 读取严格限制在工作区内，写文件、网络与设备访问默认关闭（`/cap` 授权随任务结束自动失效）。所有工具观测自动写入只追加 `evidence-ledger.jsonl`（分配不可篡改 `ev_NNN` 编号与宿主计算的 SHA-256），样本原始字符串强制隔离为 `UNTRUSTED DATA`，彻底阻断提示词注入。
3. **带级联回滚的可证伪假设栈（`H-NNN`）：** 每条假设必须显式声明 `scope`、`falsifiers`（证伪条件）与 `next_test`。一旦出现反证，Go 宿主确定性将其置信度折半，并对下游派生假设级联触发 `weakened` / `frozen` / `reevaluate`。
4. **独立执行校验器与零历史对抗性审计门禁：** 探索模型绝不能自己给自己打分。还原出的脚本或二进制必须通过编译、固定向量重放、边界/异常用例与差分比对（`verify_artifact`：`candidate → verified`），再通过零历史、零工具的独立 `/audit` 对抗审计（5 项强制清单），方可解锁最终报告交付。

---

## 系统架构全景

```mermaid
flowchart TD
    subgraph Seats["四角色解耦模型席位 (HTTP API + 本地 tmux CLI)"]
        PLAN["Planner 规划席 (目标契约 · 路线拆解 · H-NNN 证伪设计)"]
        EXEC["Executor 执行席 (调度 34 个内置工具 · 动静态探测)"]
        RES["Researcher 研究席 (混淆/密码特征 · /know 本地知识检索)"]
        AUD["Auditor 独立审计席 (FreshSession=true · Tools=[] · 5 项核查)"]
    end

    subgraph Defenses["Go 宿主治理核心与五道防线 (core.AgentLoop)"]
        GOAL["Target State != Objective State (/goal 契约 + SHA-256 锁定)"]
        SBX["防线 1：任务级能力沙盒 (/cap 最小权限 + 分级审批门禁)"]
        LED["防线 2：只追加证据账本 (ev_NNN + UNTRUSTED DATA 隔离)"]
        HYP["防线 3：假设管理器 (反证置信度折半 + 依赖图级联回滚)"]
        VER["防线 4：执行校验器 (verify_artifact: candidate -> verified)"]
        GATE["防线 5：7 道完工门禁 -> 证据锚定报告交付 (WRI 9/9)"]
    end

    subgraph Arsenal["纯 Go 本地武器库、加密远程 SSH 与上下文引擎"]
        T24["24 个本地逆向与二进制工具 (ELF/PE/Mach-O/AXML · 雕取 · 反调试 · Diff · Frida)"]
        T10["10 个取证治理、技能、校验与加密 SSH 工具 + Stdio MCP 联邦"]
        CMP["双遍机械压缩 + 确定性 PNG 视觉归档 (snapcompact) + JSONL 断点续跑"]
    end

    subgraph Surfaces["双端同源实时观测界面"]
        TUI["90ms 终端五面板指挥台 (FLOW / TOOLS / PLAN / THINK / TELE)"]
        GUI["Wails v2 原生桌面与 WebGL 3D 取证剧场 (10 套 WCAG AA+ 主题)"]
    end

    PLAN --> GOAL
    RES --> PLAN
    GOAL --> SBX
    EXEC --> SBX
    SBX --> T24
    SBX --> T10
    T24 --> LED
    T10 --> LED
    LED --> HYP
    LED --> CMP
    HYP -- "反证推翻" --> PLAN
    HYP --> VER
    VER --> AUD
    AUD -- "accepted" --> GATE
    AUD -- "rejected / needs_more_evidence" --> HYP
    LED --> TUI
    LED --> GUI
    GATE --> TUI
    GATE --> GUI
```

---

## 横向对比：`0xAF-Re` vs 通用编程与逆向 Agent

| 对比维度 | **0xAF-Re (`re-agent`)** | Claude Code | SWE-agent | Aider | REA (MCP Server) |
|---|---|---|---|---|---|
| **核心专注领域** | ✅ **二进制逆向、APK/IPA、反混淆与 CTF** | 源码仓库开发 | GitHub Issue 修复 | Git 结对编程 | 面向外部宿主的 RE 工具服务 |
| **分发形态与冷启动** | ✅ **单一 ~9 MB 静态 Go 二进制 (~27 ms)** | Node.js / Bun CLI | Python + Docker | Python CLI | 仅 MCP 服务端（无主循环） |
| **多角色模型路由** | ✅ **`Planner` + `Executor` + `Researcher` + `Auditor`** | 单模型 (+ 子代理) | 单模型 | Architect + Editor 双席 | 依赖外部 MCP 客户端 |
| **零 Token 纯本地二进制工具** | ✅ **24 本地逆向工具 + 10 治理工具 + 30 RE 技能** | ❌ 通用文件/Shell | ❌ 通用文件/Shell | ❌ Git/Lint/改代码 | ◐ 包装外部 IDA/Ghidra/LLDB |
| **证据账本与防提示词投毒** | ✅ **只追加 `ev_NNN` + `UNTRUSTED DATA` 隔离** | ❌ 对话上下文 | ❌ 轨迹日志 | ❌ 聊天记录 | ✅ 证据账本 + 完整性策略 |
| **显式假设栈与级联回滚** | ✅ **宿主强制 `H-NNN` 置信度折半与依赖回滚** | ❌ 散落于对话文本 | ❌ 散落于对话文本 | ❌ 散落于对话文本 | ❌ 由客户端模型维护 |
| **多维产物重放校验门禁** | ✅ **`verify_artifact`（`candidate → verified` + 差分）** | ◐ 临时跑命令 | ◐ 仓库现有单测 | ◐ Lint / 测试命令 | ❌ 外部自行校验 |
| **零历史独立对抗性审计** | ✅ **无工具、无历史 5 项清单 `/audit` 独立席位** | ❌ | ❌ | ❌ | ❌ |
| **长反汇编输出抗上下文爆炸** | ✅ **外部化账本 + `snapcompact` 视觉 PNG 帧归档** | 文本摘要压缩 | 滑动窗口截断 | Repo Map + 裁剪 | 取决于客户端 |
| **回合实时可观测性** | ✅ **90ms 五面板终端 HUD + 3D GLSL 取证剧场** | 流式命令行 | 离线轨迹回放 | 流式命令行 | 无界面 |
| **持久化加密远程靶机 SSH** | ✅ **内置 AES-256-GCM `/remote`（`ssh -tt` PTY）** | ❌ 手动执行 `ssh` | ✅ Docker / SSH 环境 | ❌ 仅限本地仓库 | ❌ |

---

## 五道宿主强制防线与七态取证档案

| # | 智能体典型失效模式 | 宿主防线 | Go 运行时硬约束 |
|:-:|---|---|---|
| **①** | 大一统权限误读宿主机凭据或静默访问外网 | **能力沙盒（Capability Sandbox）** | `network` 与 `device` 默认拒绝，按任务最小授权并随任务结束/回滚立即失效；每次高危调用写入绑定 `hypothesisId` 的 `ActionRecord`。 |
| **②** | 恶意样本字符串诱导提示词注入；模型总结篡改事实 | **证据账本（Evidence Ledger）** | 只追加 `evidence-ledger.jsonl` 自动分配 `ev_NNN` 与 SHA-256，并将样本原始字符串标记为 `UNTRUSTED DATA`（仅作数据引用，绝不当指令执行）。 |
| **③** | 早期错误猜测锁定叙事，白白空转数十个回合 | **假设管理器（Hypothesis Manager）** | 结构化维护 `H-NNN`（`claim`、`scope`、`falsifiers`、`next_test`、`dependsOn`）；遇到反证自动将置信度折半并向派生假设级联传播回滚。 |
| **④** | 硬编码输出或单样本巧合被包装成“算法已完美还原” | **执行校验器（Execution Verifier）** | `verify_artifact` 将单样本命中（`total < 2`）锁定为 `candidate`；必须通过编译、固定重放、边界/失败输入与差分校验方可晋升 `verified`。 |
| **⑤** | 探索者既当运动员又当裁判员，漂亮报告掩盖证据缺口 | **对抗审计员（Adversarial Auditor）** | 在零历史、零工具隔离会话（`Isolated=true`, `Tools=[]`）中核查 5 项清单（直接证据、边界覆盖、更简替代解释、越权检查、产物血缘）。 |

每次分析持久化完整的 **七态 `Investigation State` 档案**（严格分离 `Target State ≠ Objective State`，外加 `Evidence`、`Hypothesis`、`Action`、`Verification`、`Audit`），并在遥测栏实时追踪 **5 项可信度与成本指标**：`evidence_coverage`（证据覆盖率）、`replay_pass_rate`（重放通过率）、`wrong_hypothesis_lifetime`（错误假设存活周期）、`overreach_count`（越权拦截计数）与 `cost_per_accepted_finding`（单条采信结论成本）。详见 [`docs/WORKFLOW_STANDARD.md`](./docs/WORKFLOW_STANDARD.md)。

---

## 实时回合可观测性：90ms 终端 HUD 与 3D 取证剧场

### 1. 终端五面板实时指挥台（90ms 刷新 + 回合中无损控盘）

终端默认以 90ms 帧率同步渲染 `FLOW` · `TOOLS` · `PLAN` · `THINK` · `TELE` 五大面板，支持在不中断当前推理回合的前提下实时控盘：

| 回合中实时干预需求 | 斜杠指令 |
|---|---|
| 不打断当前回合，追加或修改后续排队指令 | `/queue add <内容>` · `/queue edit <id> <内容>` · `/queue list` |
| 实时热切换任意角色席位的模型或通道 | `/planner <名称>` · `/executor <名称>` · `/model executor <模型名>` |
| 展开或折叠推理思考流 / 待办计划列表 | `/think expand\|collapse` · `/tasks expand\|collapse` |
| 调节终端重绘频率（适合 tmux / SSH 静默回滚） | `/refresh calm`（500ms） · `/refresh off`（仅变更重绘） · `/flow off` |

### 2. Wails v2 原生桌面端与免安装 3D 取证剧场

> **无需安装、无需 API Key，浏览器一键在线体验：** **[https://overkazaf.github.io/re-agent/gui-demo/](https://overkazaf.github.io/re-agent/gui-demo/)**

基于 **Wails v2** + **Three.js / React Three Fiber** 构建，与终端 CLI 共享同一个 Go `core.AgentLoop`、会话存储与 34 个工具：

- **3D GLSL 赛博取证剧场：** 自定义抗锯齿 GLSL 雷达扫描地板、7 大工作流站点菲涅尔全息雕塑（`TRI → SCR → HYP → EXP → VER → AUD → DEL`）、三维贝塞尔因果证明弧线（`ev_NNN ↔ H-NNN`）、可点击 3D 胶囊 + `I` 节点浏览器、`1`–`4` 战术机位切换，以及后台标签页 **0% GPU 占用** 的自适应 HD（`1.5x`）/ ECO（`1x`）守卫。
- **2D 专业取证驾驶舱与 10 套 WCAG AA+ 主题：** 内置二进制地形雷达（`PIE`/`NX`/`RELRO`/`CANARY`/`RWX`/熵峰值 + 动静态视角对齐矩阵）、多角色治理拓扑图、科学假设实验台、演绎证明叙事面板与报告工坊（导出 Markdown 与 `0xaf-re/forensic-bundle/v1` JSON），涵盖琥珀荧光屏到日光实验室 `paper` 等 10 套主题。

| <img src="docs/shots/gui-zones-dashboard.png" width="450" alt="2D 取证分区驾驶舱与不可篡改证据账本"> | <img src="docs/shots/gui-provenance-dag.png" width="450" alt="实时因果证据血缘 DAG"> |
|---|---|
| **五面板实时遥测与不可篡改 `LEDGER 🔒`（`ev_NNN` / `H-NNN`）** | **因果证据血缘 DAG** —— 支持/反证边高亮与置信度折半回滚 |
| <img src="docs/shots/gui-hypothesis-workbench.png" width="450" alt="科学逆向假设与实验工作台"> | <img src="docs/shots/gui-role-config.png" width="450" alt="四角色 AI 路由可视化配置"> |
| **科学假设实验台** —— 仅真实宿主探测可铸造 `ev_NNN` | **四角色可视化路由配置（`amber` 主题）** |

---

## 面向逆向与 CTF 的 9 种工作流模式

工作流模式默认显式关闭（`off`），可通过 `--workflow <模式>` 或 `/workflow <模式>` 随时切换：

| 模式 | 适用场景 | 执行策略与门禁机制 |
|---|---|---|
| **`reverse`** | **完整二进制 / APK / 固件逆向** | **交互式 9 阶段证据门禁闭环**（`1 TRI → 2 STA → 3 DYN → 4 EVI → 5 IFC → 6 HYP → 7 VER → 8 AUD → 9 WRI`），含样本类型选择器（APK、SO/ELF、Mach-O、PE/DLL、固件、PCAP）、RE HUD、`/phase` 推进门禁、`verify_artifact` 与强制 `/audit`。 |
| **`ctf`** | **单道 CTF 赛题攻坚** | 快速初筛、假设建模、求解脚本编写与正反双向 Flag 实机验证。 |
| **`specialist`** | **具备安全专精路由环境** | 完整规划、30 项嵌入式逆向技能、34 个内置工具与全量账本留痕。 |
| **`caveman`** | **普通通用云端大模型** | Planner 生成最小化 `EXECUTOR_PACKET` → 隔离的全新只读 Executor 采集本地文件客观事实 → 合并可审计记录（在不做任何提示词伪装的前提下避免通用模型对合法本地二进制分析误触发拒答）。 |
| **`auto`** | **多模型混合环境** | 自动检测安全专精路由；命中则启用 `specialist`，否则采用 `caveman`。 |
| **`engineering`** | **协议与接口重构** | 将二进制或流量结构还原为清晰的数据模型、客户端桩代码与差分测试集。 |
| **`research`** | **文献与混淆特征调研** | 检索公开论文、GitHub 代码与本地 `/know` 笔记，输出带引用编号的调研简报。 |
| **`writeup`** | **纯证据链报告合成** | 仅基于账本已核实的 `ev_NNN` 与 `H-NNN` 证明链生成可复现 Writeup。 |
| **`off`** | **自由交互模式** | 原样透传提示词，不叠加工作流包装。 |

---

## 完整内置工具速查手册（24 本地逆向 + 10 取证治理 = 34）

所有工具均在 Go 宿主 **能力沙盒** 与头尾上下文预算下执行（超长输出自动落盘保存完整文件）。带 `/` 前缀的直通指令可在 **零大模型 Token 消耗** 下毫秒级本地执行：

### A 部分 —— 24 个核心本地二进制、CTF、移动端、文件与逆向工具链工具

| # | 工具名称 | 零 Token 斜杠直通指令 | 权限层级 | 源码核实能力说明（`internal/tools/`） |
|---:|---|---|:---:|---|
| 1 | `list_files` | `/files [目录]` | Read | 递归枚举工作区目录与赛题样本清单 |
| 2 | `read_file` | `/read <路径>` | Read | 带行号与头尾预算保护的 UTF-8 文本文件读取器 |
| 3 | `write_file` | —（需 `--write` 解锁） | Write | 工作区限定文件写入（用于生成仿真桩、补丁与求解脚本） |
| 4 | `grep` | `/grep <正则>` | Read | 优先调用 `ripgrep` 的高速文本/代码正则检索（内置纯 Go 回退） |
| 5 | `run_command` | `!<命令>` | Exec | 受策略与沙盒门禁保护的本地（或当前 `--remote` SSH 靶机）命令执行 |
| 6 | `file_info` | — | Read | 文件魔数、MIME 与 `file(1)` 格式识别 |
| 7 | `strings` | `/strings <文件>` | Read | 提取带偏移索引的 ASCII / UTF-8 / UTF-16LE 可打印字符串 |
| 8 | `hexdump` | `/hex <文件> [偏移] [长度]` | Read | 窗口化标准十六进制 + ASCII 字节检视器 |
| 9 | `hash_file` | — | Read | 宿主侧精确计算文件 SHA-256 哈希与字节大小 |
| 10 | `extract_symbols` | `/symbols <二进制>` | Read | 跨平台纯 Go 原生解析 ELF / PE / Mach-O 导入与导出符号表 |
| 11 | `binary_inspect` | `/inspect <二进制>` | Read | 纯 Go 解析 ELF、PE/DLL、Mach-O（含 Universal 胖二进制）头部、节区、`.init_array`/TLS 构造函数与入口点 |
| 12 | `binary_mitigations` | `/mitigations <二进制>` | Read | 二进制安全缓解检查（`PIE`、`NX`、`Canary`、`RELRO`、`RWX`、符号剥离与高危导入函数） |
| 13 | `anti_analysis` | `/anti <二进制>` | Read | 识别商业壳指纹、`ptrace`/反调试、反 Frida/Hook、反虚拟机及 ARM64 内联 `SVC #0` 系统调用 |
| 14 | `binary_diff` | `/diff <原文件> <补丁后>` | Read | 字节差异区间扫描 + x86/ARM64 指令级补丁分类（NOP 填充、条件跳转反转、强制返回等） |
| 15 | `ctf_triage` | `/scan <路径>` | Read | 一键离线初筛：魔数、SHA-256、香农熵、密码/Pwn/Flag 字符串特征及下一步探测建议 |
| 16 | `ctf_decode` | `/decode <算法\|auto> <输入>` | Read | 多算法自动解码与流密码试解：`auto`、`base64`、`base64url`、`base32`、`hex`、`url`、`rot13`、`xor`、`zlib`、`gzip`、`rc4` |
| 17 | `entropy_scan` | `/entropy <文件>` | Read | 滑动窗口香农熵分布扫描，精准定位加壳、压缩或高熵加密区段 |
| 18 | `find_bytes` | `/findbytes <文件> <模式>` | Read | 文本、十六进制字节序列或正则针脚定位，附带上下文 Hexdump |
| 19 | `carve_artifacts` | `/carve <二进制块>` | Read | 内嵌载荷签名校验与提取（`ELF`、`PE`、`Mach-O`、`DEX`、`ZIP`、`SquashFS`、`GZIP`、`XZ`、`U-Boot`、`PDF`、`PNG`、`SQLite`） |
| 20 | `apk_inspect` | `/apk <app.apk>` | Read | 纯 Go 解析二进制 `AndroidManifest.xml`（AXML）、DEX / JNI `.so` 架构清单及主流加固/框架指纹 |
| 21 | `frida_hook_template` | `/hook <目标> ...` | Read | 一键生成 Android Java、JNI Native `Interceptor.attach`、iOS ObjC 及通用 SSL Unpinning Frida 脚本 |
| 22 | `reverse_toolkit` | `/retool <工具> ...` | Exec | 结构化安全调用外部逆向工具链：`radare2`/`rizin`、无头 `Ghidra`、`JADX`、`apktool`、`binwalk`、`YARA`、`gdb`/`lldb`、`objdump`、`angr`、`Unicorn`、`unidbg`、`Frida`、`Burp` 与 `mitmproxy` |
| 23 | `knowledge_search` | `/know <关键词>` | Read | 在本地已索引的个人逆向/CTF 笔记库中执行相关性检索 |
| 24 | `knowledge_read` | `/know read <条目ID>` | Read | 按 ID 读取本地知识库完整原文与来源引用 |

### B 部分 —— 10 个取证治理、嵌入式技能、执行校验与远程靶机工具

| # | 工具名称 | 操作员指令 | 权限层级 | 在可验证控制回路中的职责 |
|---:|---|---|:---:|---|
| 25 | `list_skills` | `/skills` | Read | 列出全部 30 项内置逆向技能手册及项目级自定义 `SKILL.md` |
| 26 | `read_skill` | `/skill <名称> [任务]` | Read | 按需加载特定逆向战法手册及随附的 Unicorn/仿真辅助脚本 |
| 27 | `update_plan` | `/tasks` | Meta | 更新终端与桌面端 `PLAN` 面板中的结构化步骤进度 |
| 28 | `hypothesis_create` | —（HUD / 科学实验台） | Meta | 注册可证伪假设 `H-NNN`（含 `scope`、`confidence`、`falsifiers`、`next_test`、`dependsOn`） |
| 29 | `hypothesis_update` | —（HUD / 科学实验台） | Meta | 绑定支持或反驳的 `ev_NNN` 证据，反证时自动触发置信度折半与依赖回滚 |
| 30 | `hypothesis_list` | —（HUD / `LEDGER 🔒`） | Read | 查看当前活跃假设图谱、状态与待执行实验 |
| 31 | `evidence_review` | — | Meta | 交叉核查证据账本对假设栈的覆盖度以及动静态双视角一致性 |
| 32 | `update_re_state` | `/phase [next\|<阶段>]` | Meta | 查询或推进 `/workflow reverse` 9 阶段状态机（强制校验前置门禁） |
| 33 | `verify_artifact` | —（门禁 4 / `VER`） | Exec | 编译并重放还原产物，核验固定输入、边界异常与差分用例（控制 `candidate → verified` 晋升） |
| 34 | `remote_exec` | `/remote use <主机>` | Exec | 通过 AES-256-GCM 加密持久化的后台 SSH 连接（`ssh -tt` PTY）在远程实验靶机上执行受控命令 |

> **Stdio MCP 工具联邦（`mcpServers`）：** 在 `agent.config.json` 中配置 `ida-pro-mcp`、`ghidra-mcp` 等任意 MCP 服务，其导出的 `mcp__<服务>__<工具>` 会自动纳入同一套能力沙盒、审批门禁与 `ev_NNN` 账本留痕。

---

## 30 项嵌入式逆向技能与本地知识库

30 套实战逆向工程战法直接编译内嵌于二进制中（支持在工作区 `skills/<name>/SKILL.md` 就地覆盖扩展）：

- **二进制初筛与原生逆向（9）：** `ctf-first-pass` · `native-pwn-re` · `binary-patching` · `capstone-disassembler` · `keystone-assembler` · `radare2-reverse` · `ghidra` · `gdb` · `re-writeup`
- **反混淆与密码学分析（7）：** `ollvm-deobfuscation` · `vmp-restore` · `deobfuscate` · `so-string-deobfuscation` · `crypto-identification` · `whitebox-dfa` · `drm-protocol-analysis`
- **Android、JNI 与指令仿真（9）：** `android-apk-frida` · `analyze-so` · `analyze-sign` · `frida-hook-workflow` · `jadx` · `unicorn-emulator` · `unidbg` · `qiling-emulator` · `qemu-emulator`
- **Web、WASM 与协议抓包（5）：** `wasm-reverser` · `web-crypto-analyzer` · `jsvmp-analysis` · `browser-hook` · `proxy-capture`

一键导入个人 Markdown 逆向笔记构建离线引用索引：`go run ./cmd/import-knowledge ~/notes/re ~/notes/ctf`，随后通过 `/know <关键词>` 或 `--context "know:ollvm"` 精准召回。

---

## 多角色路由与模型配置

复制 [`config.example.json`](./config.example.json) 为工作区 `./agent.config.json` 或全局 `~/.0xaf-re-agent/config.json`，亦可在桌面端左侧栏点击 `⚙` 可视化绑定四个角色席位：

```json
{
  "name": "0xAF-Re",
  "plannerProvider": "codex-sol",
  "executorProvider": "ds",
  "researcherProvider": "gemini-4-carbon",
  "auditProvider": "glm-5.3",
  "defaultRole": "auto",
  "maxTurns": 8,
  "compactionStrategy": "snapcompact",
  "providers": {
    "codex-sol": {
      "type": "openai-responses",
      "model": "codex-sol",
      "baseUrl": "https://api.openai.com/v1",
      "apiKeyEnv": ["OPENAI_API_KEY"],
      "reasoningEffort": "high"
    },
    "ds": {
      "type": "openai-chat",
      "model": "deepseek-chat",
      "baseUrl": "https://api.deepseek.com/v1",
      "apiKeyEnv": ["DEEPSEEK_API_KEY"],
      "maxTokens": 8192
    },
    "gemini-4-carbon": {
      "type": "openai-chat",
      "model": "gemini-4-carbon",
      "baseUrl": "https://generativelanguage.googleapis.com/v1beta/openai",
      "apiKeyEnv": ["GEMINI_API_KEY"],
      "maxTokens": 8192
    },
    "glm-5.3": {
      "type": "openai-chat",
      "model": "glm-5.3",
      "baseUrl": "https://open.bigmodel.cn/api/paas/v4",
      "apiKeyEnv": ["ZAI_API_KEY", "GLM_API_KEY"],
      "maxTokens": 8192
    },
    "codex": {
      "type": "cli-tmux",
      "model": "codex-cli",
      "cliCommand": "codex"
    },
    "claude": {
      "type": "cli-tmux",
      "model": "claude-code-cli",
      "cliCommand": "claude",
      "cliResumeSession": true
    }
  },
  "mcpServers": {
    "ida": {
      "command": "python3",
      "args": ["-m", "ida_pro_mcp.server"],
      "timeoutMs": 120000,
      "disabled": true
    }
  }
}
```

- **全通道驱动支持：** 原生支持 `openai-responses`、`openai-chat`（OpenAI、DeepSeek、Gemini 兼容接口、智谱 GLM、本地 Ollama/vLLM）、`anthropic`、`cli-tmux`（直接复用本机已登录的 `codex`、`claude` 或 `grok` CLI 会话，无需额外配置 API Key）及离线测试 `mock`。
- **视觉帧上下文压缩（`snapcompact`）：** 开启后将滑出窗口的旧反汇编与十六进制历史确定性渲染为本地 PNG 快照帧，让多模态模型在超长会话中依然保留精确地址与字节上下文。

---

## 快速上手与安装

### 1. 安装静态 CLI 或构建 3D 桌面工作台

```bash
# 方式 A：通过 go install 一键安装静态 CLI
go install github.com/overkazaf/re-agent/cmd/0xaf@v0.1.20

# 方式 B：下载 GitHub Releases 预编译静态二进制（支持 macOS / Linux，amd64 与 arm64）
curl -sL https://github.com/overkazaf/re-agent/releases/download/v0.1.20/0xaf-darwin-arm64 -o 0xaf
chmod +x 0xaf && ./0xaf --version

# 方式 C：从 main 源码编译 CLI 与 Wails v2 3D 原生桌面端（需 Go 1.26+）
git clone https://github.com/overkazaf/re-agent.git
cd re-agent
make build          # 输出 ./bin/0xaf
make gui            # 输出 ./gui/build/bin/0xAF-Re GUI.app
```

### 2. 60 秒离线自检与靶场实战

```bash
# 离线全链路自检（无需 API Key、无需联网）
0xaf --smoke

# 检查本机已登录的 CLI（codex / claude）及环境变量 API 凭据
0xaf auth status

# 在内置逆向实验靶场启动交互式指挥台
0xaf --workspace ./demos/reverse-lab
```

进入 REPL 指挥台后：

```text
/scan artifact.txt                 # 零 Token 离线初筛：SHA-256、熵分布与特征信号
/inspect ./chall                   # 纯 Go 解析 ELF/PE/Mach-O 头部、节区与构造函数
/anti ./chall                      # 扫描加壳、ptrace/Frida 反分析及内联 SVC #0
/workflow reverse                  # 启动 9 阶段证据门禁逆向闭环（TRI -> ... -> AUD -> WRI）
/goal 还原校验算法并验证 Flag      # 锁定 Target != Objective 契约并挂载能力沙盒
/audit                             # 启动零历史、零工具的 5 项独立对抗性审计
```

### 3. 工程质量与自动化测试

```bash
go vet ./... && go test -count=1 ./...               # 21 个 Go 核心与无头 GUI 测试包
cd gui/frontend && npm run test:unit                 # 14 个 Vitest 套件（129 项前端单测）
cd gui/frontend && npm run test:e2e-demo             # Playwright 3D 取证剧场与在线沙盒端到端测试
```

---

## 相关生态项目（Related Ecosystem）

探索 [@overkazaf](https://github.com/overkazaf) 打造的逆向工程工作台与开发者工具生态：

| 项目 | 简介 |
|---|---|
| [**`cap`**](https://github.com/overkazaf/cap) | **Capture · Analyze · Publish** —— 基于 Go + Wails/Svelte 的全平台 HTTP(S) MITM 抓包与 4 专家多智能体逆向工程工作台，支持 LLM 就绪紧凑 JSONL 导出、签名算法自动推断、5 语言代码生成与 Gateway Pro 服务网关。 |
| [**`rift`**](https://github.com/overkazaf/rift) | **GPU 优先 AI 赛博朋克终端工作台** —— 基于 Rust 与 `wgpu` 构建，内置 14 款编程智能体总控台、纯 Rust `russh` SSH、16 MiB 结构共享 TimeWarp 与 32 项非阻塞开发者工具。 |
| [**`VulnHunter4Ghidra`**](https://github.com/overkazaf/VulnHunter4Ghidra) | 融合 Ghidra High P-Code SSA 与 `angr` VEX/Z3 的原生二进制漏洞挖掘与污点分析工作台（支持 GUI 与无头 SARIF 扫描）。 |
| [**`D810G`**](https://github.com/overkazaf/D810G) | 基于 96 条混合布尔算术（MBA）化简规则与 Z3 等价性证明的 Ghidra OLLVM 反混淆优化引擎。 |

---

## 深入文档与合规声明

- [**`re-agent` 标准化工作流规范（`docs/WORKFLOW_STANDARD.md`）**](./docs/WORKFLOW_STANDARD.md) —— 五道防线、七态取证档案、五项可信指标与七道完工门禁完整定义。
- [**交互式架构全景图**](./docs/diagrams/0xaf-re-agent-architecture.zh-CN.html) · [**9 阶段逆向实战全记录**](./docs/re-workflow-demo.md) · [**元认知架构设计解析（博客）**](https://overkazaf.github.io/blogs/posts/llm-deobfuscation-quarkslab-framework/)。

> **合规与授权声明：** `0xAF-Re`（`re-agent`）严格限定于经合法授权的 CTF 竞赛、安全研究实验室以及你拥有所有权或明确许可的本地软件互操作性与逆向分析场景。

## 开源协议

基于 [MIT License](./LICENSE) 开源 © [0xaf (@overkazaf)](https://github.com/overkazaf)。
