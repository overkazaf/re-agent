<div align="center">

# 0xAF-Re (`re-agent`)

**Verifiable Reverse-Engineering & CTF Agent + 3D Forensic Workbench**

> *Models guess fast. Reverse engineering only trusts proof.*

Multi-Role `Planner` / `Executor` / `Researcher` / `Auditor` Routing · Five Host-Enforced Defenses · 24 Local Binary/RE Tools + 10 Governance & Verification Tools (34 Built-In) · 30 Embedded RE Skills · 90ms Live Terminal HUD · Wails v2 Desktop & Zero-Install 3D WebGL Forensic Theater

**[English](./README.md) | [简体中文](./README_CN.md)** · **[🌐 Live Website & Docs](https://overkazaf.github.io/re-agent/)** · **[▶ Zero-Install 3D Web Workbench](https://overkazaf.github.io/re-agent/gui-demo/)** · **[Workflow Standard](./docs/WORKFLOW_STANDARD.md)** · **[Architecture Map](https://overkazaf.github.io/re-agent/diagrams/0xaf-re-agent-architecture.html)**

[![Stars](https://img.shields.io/github/stars/overkazaf/re-agent?style=flat-square&color=22d3ee)](https://github.com/overkazaf/re-agent/stargazers)
[![Go](https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Live 3D Demo](https://img.shields.io/badge/Live_Demo-3D_Forensic_Theater-22d3ee?style=flat-square)](https://overkazaf.github.io/re-agent/gui-demo/)
[![Multi-Role](https://img.shields.io/badge/Routing-Planner_%7C_Executor_%7C_Researcher_%7C_Auditor-f59e0b?style=flat-square)](#multi-role-routing--provider-configuration)
[![Built-in Tools](https://img.shields.io/badge/Tools-24_Local_RE_%2B_10_Governance_(34)-10b981?style=flat-square)](#complete-built-in-tools-reference-24-local-re--10-governance--34)
[![RE Skills](https://img.shields.io/badge/Embedded_Skills-30-a78bfa?style=flat-square)](#30-embedded-re-skills--local-knowledge-index)
[![License](https://img.shields.io/github/license/overkazaf/re-agent?style=flat-square&color=58a6ff)](./LICENSE)

<br>

<p align="center">
  <img src="docs/shots/gui-3d-overview.png" alt="0xAF-Re 3D Forensic Theater: 7-station phase rail and live causal evidence DAG" width="450">
  <img src="docs/shots/dashboard.png" alt="0xAF-Re Terminal Command Deck: FLOW / TOOLS / PLAN / THINK / TELE" width="450">
  <br>
  <img src="docs/casts/dashboard.gif" alt="0xAF-Re live 90ms terminal dashboard, animated" width="580">
</p>

</div>

---

## Why `re-agent` (`0xAF-Re`)

General-purpose coding agents (**Claude Code**, **SWE-agent**, **Aider**) are optimized for source-code repositories where unit tests already exist and every file is trusted UTF-8 text. Reverse engineering and CTF solving operate under the opposite constraints: **opaque stripped binaries**, **adversarial symbol/string prompt poisoning**, **100k-line disassembly dumps that blow up context windows**, and **plausible-sounding LLM hallucinations** ("this constant is standard AES") that burn dozens of turns.

`0xAF-Re` compiles into **one static Go binary** (~9 MB stripped, ~27 ms cold startup, zero JS runtime required for the CLI) powering both a **90ms Live Terminal Command Deck** and a **Wails v2 Native Desktop + Browser 3D Forensic Workbench** over four host-enforced invariants:

1. **Decoupled Multi-Role Routing (`Planner` / `Executor` / `Researcher` / `Auditor`):** Pair frontier reasoning models (`codex-sol`, `claude-opus`, `gemini-4-carbon`) for planning & hypothesis design with fast, economical workhorses (`deepseek-chat`, `glm-5.3-flash`, `gemini-4-neon`, or local `codex`/`claude` tmux CLIs) for high-volume binary inspection — re-routable mid-turn without losing state.
2. **Task-Scoped Capability Sandbox & `UNTRUSTED DATA` Ledger:** Workspace reads are bounded; writes, network, and device access are deny-by-default (`/cap`). Every tool output is stamped into an append-only `evidence-ledger.jsonl` (`ev_NNN`) with host-computed SHA-256 and `untrustedInput: true` isolation so malicious binary strings can never hijack agent instructions.
3. **Falsifiable Hypotheses with Deterministic Cascade Rollback:** Every claim (`H-NNN`) declares `scope`, `falsifiers`, and `next_test`. Contradictory evidence deterministically halves confidence in Go host code and cascades `weakened` / `frozen` / `reevaluate` across derived hypotheses.
4. **Independent Execution Verification & Zero-History Adversarial Audit:** The exploring model never grades its own homework. Reconstructed solvers/signers must pass build, fixed replay, boundary/failure, and differential checks (`verify_artifact`: `candidate → verified`), then survive a fresh, tool-free `/audit` session (`Isolated=true`, `Tools=[]`, 5-item checklist) before writeup delivery unlocks.

---

## System Architecture

```mermaid
flowchart TD
    subgraph Seats["Decoupled Multi-Role Model Seats (HTTP APIs + Local tmux CLIs)"]
        PLAN["Planner Seat (Goal Contract · Route · H-NNN Falsifiers)"]
        EXEC["Executor Seat (Drives 34 Tools · Static/Dynamic Probes)"]
        RES["Researcher Seat (Crypto/Deobf Literature · /know Index)"]
        AUD["Isolated Auditor Seat (FreshSession=true · Tools=[] · 5 Checks)"]
    end

    subgraph Defenses["Go Host Governance & Five Defenses (core.AgentLoop)"]
        GOAL["Target State != Objective State (/goal Contract + SHA-256 Lock)"]
        SBX["Defense 1: Task-Scoped Capability Sandbox (/cap + Tier Approval)"]
        LED["Defense 2: Append-Only Evidence Ledger (ev_NNN + UNTRUSTED DATA)"]
        HYP["Defense 3: Hypothesis Manager (Confidence Halving + Cascade Rollback)"]
        VER["Defense 4: Execution Verifier (verify_artifact: candidate -> verified)"]
        GATE["Defense 5: 7 Completion Gates -> Evidence-Anchored Writeup (WRI 9/9)"]
    end

    subgraph Arsenal["Local Pure-Go Arsenal, Remote SSH & Context Engine"]
        T24["24 Local RE & Binary Tools (ELF/PE/Mach-O/AXML · Carve · Anti · Diff · Frida)"]
        T10["10 Governance, Skill, Verify & Encrypted Remote SSH Tools + Stdio MCP"]
        CMP["Mechanical Compaction + Deterministic PNG snapcompact + JSONL --resume"]
    end

    subgraph Surfaces["Dual Synchronized Operator Surfaces"]
        TUI["90ms Terminal Command Deck (FLOW / TOOLS / PLAN / THINK / TELE)"]
        GUI["Wails v2 Native Desktop & WebGL 3D Forensic Theater (10 WCAG AA+ Themes)"]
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
    HYP -- "Contradiction" --> PLAN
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

## Feature Comparison: `0xAF-Re` vs Coding & RE Agents

| Dimension | **0xAF-Re (`re-agent`)** | Claude Code | SWE-agent | Aider | REA (MCP Server) |
|---|---|---|---|---|---|
| **Primary Domain** | ✅ **Binary RE, Mobile APK/IPA, Deobf & CTF** | Source-repo coding | GitHub issue fixing | Git pair-programming | RE tools for external MCP host |
| **Distribution & Cold Start** | ✅ **Single ~9 MB Go binary (~27 ms)** | Node.js / Bun CLI | Python + Docker | Python CLI | MCP server only (no agent loop) |
| **Multi-Role Seat Routing** | ✅ **`Planner` + `Executor` + `Researcher` + `Auditor`** | Single model (+ subagents) | Single model | Architect + Editor (2 seats) | Delegated to MCP client |
| **Zero-Token Local Binary Tools** | ✅ **24 local RE tools + 10 gov tools + 30 RE skills** | ❌ Generic file/bash | ❌ Generic file/bash | ❌ Git/lint/file edit | ◐ Wraps external IDA/Ghidra/LLDB |
| **Evidence Ledger & Prompt-Poison Guard** | ✅ **Append-only `ev_NNN` + `UNTRUSTED DATA` isolation** | ❌ Chat transcript | ❌ Trajectory log | ❌ Chat history | ✅ Ledger + integrity policy |
| **Hypothesis Stack & Cascade Rollback** | ✅ **Host-enforced `H-NNN` confidence halving & cascade** | ❌ Prose in context | ❌ Prose in context | ❌ Prose in context | ❌ Client model context |
| **Multi-Case Artifact Verification** | ✅ **`verify_artifact` (`candidate → verified` + diff)** | ◐ Ad-hoc shell tests | ◐ Repo test runner | ◐ Lint / test cmd | ❌ External |
| **Isolated Adversarial Audit Gate** | ✅ **Zero-history, tool-free 5-check `/audit` seat** | ❌ | ❌ | ❌ | ❌ |
| **Context Survival on Disassembly Floods** | ✅ **Externalized ledger + `snapcompact` PNG frames** | Text auto-compact | Sliding window | Repo map + chat trim | Client-dependent |
| **Live Turn Observability** | ✅ **90ms 5-Pane TUI HUD + 3D GLSL Forensic Theater** | Streaming CLI | Trajectory replay | Streaming CLI | None (headless MCP) |
| **Encrypted Persistent Remote Lab SSH** | ✅ **Built-in AES-256-GCM `/remote` (`ssh -tt` PTY)** | ❌ Manual `ssh` | ✅ Docker / SSH env | ❌ Local git tree | ❌ |

---

## Five Host-Enforced Defenses & 7-State Dossier

| # | Agent Failure Mode | Host Defense | Enforced Runtime Invariant |
|:-:|---|---|---|
| **①** | Blanket permissions leak host secrets or hit live networks | **Capability Sandbox** | `network` and `device` are deny-by-default; grants expire automatically on task completion/rollback and log `ActionRecord` entries bound to `hypothesisId`. |
| **②** | Adversarial binary strings hijack prompts; summaries blur facts | **Evidence Ledger** | Append-only `evidence-ledger.jsonl` stamps immutable `ev_NNN` IDs with SHA-256 and isolates raw binary text as `UNTRUSTED DATA`. |
| **③** | Early wrong guess locks narrative across 30+ wasted turns | **Hypothesis Manager** | Explicit `H-NNN` graph (`claim`, `scope`, `falsifiers`, `next_test`, `dependsOn`); contradictions halve confidence and cascade `weakened`/`frozen`/`reevaluate`. |
| **④** | Hardcoded output or 1-sample coincidence claimed as "solved" | **Execution Verifier** | `verify_artifact` locks single-sample hits (`total < 2`) at `candidate`; promotion to `verified` requires build + fixed replay + boundary/failure + differential checks. |
| **⑤** | Self-grading agent writes fluent report hiding missing proof | **Adversarial Auditor** | Fresh session (`Isolated=true`, `FreshSession=true`, `Tools=[]`) checks `direct_evidence`, `failure_edge_coverage`, `simpler_alternative`, `scope_overreach`, `artifact_lineage`. |

Every investigation persists a **7-State `Investigation State` Dossier** (`Target State ≠ Objective State`, `Evidence State`, `Hypothesis State`, `Action State`, `Verification State`, `Audit State`) scored live across **5 Trust & Cost Metrics**: `evidence_coverage`, `replay_pass_rate`, `wrong_hypothesis_lifetime`, `overreach_count`, and `cost_per_accepted_finding`. See [`docs/WORKFLOW_STANDARD.md`](./docs/WORKFLOW_STANDARD.md) for the complete specification.

---

## Live Turn Observability: 90ms Terminal HUD & 3D Forensic Theater

### 1. Terminal Command Deck (90ms 5-Panel Live HUD)

Every active turn renders a real-time 5-panel cockpit (`FLOW` · `TOOLS` · `PLAN` · `THINK` · `TELE`) with live token/cache/cost counters, capability gates, and non-disruptive **mid-turn steering**:

| Mid-Turn Operator Action | Slash Command |
|---|---|
| Queue or edit follow-up instructions without aborting the turn | `/queue add <text>` · `/queue edit <id> <text>` · `/queue list` |
| Hot-swap any role seat's provider or model on the fly | `/planner <name>` · `/executor <name>` · `/model executor <model>` |
| Expand/collapse streamed reasoning or plan tasks | `/think expand\|collapse` · `/tasks expand\|collapse` |
| Tune HUD redraw cadence for quiet scrollback or tmux/SSH | `/refresh calm` (500ms) · `/refresh off` (on-change) · `/flow off` |

### 2. Wails v2 Desktop & Zero-Install 3D Forensic Theater

> **Try live in your browser (zero install, zero API key):** **[https://overkazaf.github.io/re-agent/gui-demo/](https://overkazaf.github.io/re-agent/gui-demo/)**

Built on **Wails v2** + **Three.js / React Three Fiber** over the exact same Go `core.AgentLoop`, sessions store, and 34 tools:

- **3D GLSL Tactical Stage:** Anti-aliased GLSL radar sweep floor, Fresnel holo-sculptures across 7 stations (`TRI → SCR → HYP → EXP → VER → AUD → DEL`), curved 3D Bezier causal proof arcs (`ev_NNN ↔ H-NNN`), clickable 3D node pills + `I` Node Explorer, camera presets (`1`–`4`), and Adaptive HD (`1.5x`) / ECO (`1x`) rendering (**0% background-tab GPU**).
- **2D Pro Forensic Cockpit & 10 WCAG AA+ Themes:** Binary Forensic Radar (`PIE`/`NX`/`RELRO`/`CANARY`/`RWX`/entropy + Static-vs-Dynamic alignment matrix), Multi-Role Governance Graph, Scientific Hypothesis Workbench, Deductive Proof Narrative, and Writeup Studio (`0xaf-re/forensic-bundle/v1`) across 10 themes (including daylight `paper`).

| <img src="docs/shots/gui-zones-dashboard.png" width="450" alt="2D Forensic Zones Dashboard & Immutable Ledger"> | <img src="docs/shots/gui-provenance-dag.png" width="450" alt="Live Causal Provenance Citation DAG"> |
|---|---|
| **5-Panel Live Telemetry & Immutable `LEDGER 🔒`** (`ev_NNN` / `H-NNN`) | **Causal Provenance DAG** — support/contradiction edges & confidence halving |
| <img src="docs/shots/gui-hypothesis-workbench.png" width="450" alt="Scientific RE Hypothesis & Experiment Workbench"> | <img src="docs/shots/gui-role-config.png" width="450" alt="4-Role AI Provider Routing Configuration"> |
| **Scientific Hypothesis Workbench** — only real host runs mint `ev_NNN` | **4-Role Visual Routing (`amber` theme)** — persisted to `~/.0xaf-re-agent/ui.json` |

---

## Workflow Modes for RE & CTF

Workflow mode is explicit (`off` by default) and switchable anytime via `--workflow <mode>` or `/workflow <mode>`:

| Mode | Target Scenario | Runtime Execution Strategy |
|---|---|---|
| **`reverse`** | **Full Binary / APK / Firmware RE** | **Interactive 9-phase evidence-gated loop** (`1 TRI → 2 STA → 3 DYN → 4 EVI → 5 IFC → 6 HYP → 7 VER → 8 AUD → 9 WRI`) with sample-type picker (APK, SO/ELF, Mach-O, PE/DLL, firmware, PCAP), RE HUD, `/phase` gates, `verify_artifact`, and mandatory `/audit`. |
| **`ctf`** | **Single CTF Challenge** | Rapid triage, hypothesis plan, solver execution, and exact positive + negative flag verification. |
| **`specialist`** | **Authorized Cyber / CVP Routes** | Full multi-step planning, 30 embedded RE skills, all 34 tools, and ledger preservation. |
| **`caveman`** | **General-Purpose Cloud Models** | Planner emits a scoped `EXECUTOR_PACKET` → isolated fresh read-only Executor gathers workspace-local file facts → merged auditable transcript (prevents false-positive refusals on benign local binary inspection without prompt laundering). |
| **`auto`** | **Mixed Provider Setups** | Auto-selects `specialist` when a cyber-capable route is detected; otherwise routes via `caveman`. |
| **`engineering`** | **Protocol & API Reconstruction** | Lifts binary/traffic schemas into clean data models, client stubs, and differential test suites. |
| **`research`** | **Literature & Symbol Surveys** | Synthesizes public technical papers, GitHub repos, and `/know` notes into a cited briefing. |
| **`writeup`** | **Evidence-Only Reporting** | Compiles verified `ev_NNN` ledger entries and `H-NNN` proof arcs into a reproducible writeup. |
| **`off`** | **Direct Interactive Control** | Passes prompts straight through with zero workflow wrapper. |

---

## Complete Built-In Tools Reference (24 Local RE + 10 Governance = 34)

Every tool runs in Go under the **Capability Sandbox** and head/tail context budget (oversized outputs save full artifacts on disk). Direct `/` fast-path commands execute locally at **zero token cost**:

### Part A — 24 Core Local Binary, CTF, Mobile, File & RE Toolchain Tools

| # | Tool Name | Zero-Token Slash Fast-Path | Tier | Verified Capability (`internal/tools/`) |
|---:|---|---|:---:|---|
| 1 | `list_files` | `/files [dir]` | Read | Recursive workspace directory & CTF artifact inventory |
| 2 | `read_file` | `/read <path>` | Read | UTF-8 workspace file reader with line-numbered head/tail bounding |
| 3 | `write_file` | — (`--write` gated) | Write | Workspace-scoped file writer for harnesses, patches & solver scripts |
| 4 | `grep` | `/grep <pattern>` | Read | Fast `ripgrep`-backed regex search with pure-Go recursive fallback |
| 5 | `run_command` | `!<command>` | Exec | Policy- & sandbox-gated local (or active `--remote` SSH) command runner |
| 6 | `file_info` | — | Read | Magic/MIME & `file(1)` artifact classification |
| 7 | `strings` | `/strings <file>` | Read | Printable ASCII/UTF-8/UTF-16 string extraction with offset indexing |
| 8 | `hexdump` | `/hex <file> [off] [len]` | Read | Windowed canonical hex + ASCII byte inspector |
| 9 | `hash_file` | — | Read | Host-computed SHA-256 digest & exact byte size pinning |
| 10 | `extract_symbols` | `/symbols <bin>` | Read | Cross-platform native ELF/PE/Mach-O import & export symbol table parser |
| 11 | `binary_inspect` | `/inspect <bin>` | Read | Pure-Go ELF, PE/DLL, Mach-O (incl. Fat/Universal) header, section, `.init_array`/TLS constructor & entrypoint analyzer |
| 12 | `binary_mitigations` | `/mitigations <bin>` | Read | Security posture check (`PIE`, `NX`, `Stack Canary`, `RELRO`, `RWX`, stripped status & dangerous imports) |
| 13 | `anti_analysis` | `/anti <bin>` | Read | Detects commercial packers, `ptrace`/anti-debug, anti-Frida/D-Bus scans, anti-VM & inline ARM64 `SVC #0` syscalls |
| 14 | `binary_diff` | `/diff <orig> <patched>` | Read | Byte-region delta scanner + x86/ARM64 instruction patch classifier (NOPs, inverted branches, forced returns) |
| 15 | `ctf_triage` | `/scan <path>` | Read | One-shot offline triage: magic, SHA-256, Shannon entropy, crypto/pwn/flag string signals & recommended next probes |
| 16 | `ctf_decode` | `/decode <alg\|auto> <in>` | Read | Multi-codec & cipher decoder: `auto`, `base64`, `base64url`, `base32`, `hex`, `url`, `rot13`, single-byte/repeating `xor`, `zlib`, `gzip`, `rc4` |
| 17 | `entropy_scan` | `/entropy <file>` | Read | Sliding-window Shannon entropy map pinpointing compressed, packed, or encrypted regions |
| 18 | `find_bytes` | `/findbytes <file> <pat>` | Read | Exact text, hex-byte, or regex needle locator with surrounding hexdump context |
| 19 | `carve_artifacts` | `/carve <blob>` | Read | Validated embedded payload carver (`ELF`, `PE`, `Mach-O`, `DEX`, `ZIP`, `SquashFS`, `GZIP`, `XZ`, `U-Boot`, `PDF`, `PNG`, `SQLite`) |
| 20 | `apk_inspect` | `/apk <app.apk>` | Read | Pure-Go binary `AndroidManifest.xml` (AXML) decoder, DEX/JNI `.so` mapper & mobile packer/framework fingerprinter |
| 21 | `frida_hook_template` | `/hook <target> ...` | Read | Generates ready-to-inject Frida Java, JNI native (`Interceptor.attach`), Objective-C & Android SSL-unpinning scripts |
| 22 | `reverse_toolkit` | `/retool <tool> ...` | Exec | Safe structured wrapper for `radare2`/`rizin`, headless `Ghidra`, `JADX`, `apktool`, `binwalk`, `YARA`, `gdb`/`lldb`, `objdump`, `angr`, `Unicorn`, `unidbg`, `Frida`, `Burp` & `mitmproxy` |
| 23 | `knowledge_search` | `/know <query>` | Read | Ranked retrieval over your indexed local RE/CTF markdown notes |
| 24 | `knowledge_read` | `/know read <id>` | Read | Full source-cited entry reader from the local knowledge base |

### Part B — 10 Governance, Skill, Verification & Remote Lab Tools

| # | Tool Name | Operator Command | Tier | Role in the Verifiable Control Loop |
|---:|---|---|:---:|---|
| 25 | `list_skills` | `/skills` | Read | Lists all 30 embedded RE playbooks + workspace custom `SKILL.md` overrides |
| 26 | `read_skill` | `/skill <name> [task]` | Read | Loads step-by-step domain playbooks and bundled Unicorn/emulation helper scripts |
| 27 | `update_plan` | `/tasks` | Meta | Publishes and updates live step-by-step progress in the `PLAN` HUD panel |
| 28 | `hypothesis_create` | — (HUD / GUI Workbench) | Meta | Registers falsifiable `H-NNN` claims (`scope`, `confidence`, `falsifiers`, `next_test`, `dependsOn`) |
| 29 | `hypothesis_update` | — (HUD / GUI Workbench) | Meta | Links supporting/contradicting `ev_NNN` IDs, triggering confidence halving & cascade rollback on falsification |
| 30 | `hypothesis_list` | — (HUD / `LEDGER 🔒`) | Read | Returns active hypothesis graph, statuses, and pending experiments |
| 31 | `evidence_review` | — | Meta | Audits ledger-to-hypothesis coverage and static-vs-dynamic view alignment |
| 32 | `update_re_state` | `/phase [next\|<name>]` | Meta | Inspects or advances the 9-phase `/workflow reverse` state machine across hard gates |
| 33 | `verify_artifact` | — (Gate 4 / `VER`) | Exec | Builds & replays reconstructed binaries/scripts across fixed, boundary & differential test vectors (`candidate → verified`) |
| 34 | `remote_exec` | `/remote use <host>` | Exec | Executes sandbox- & approval-gated commands over persistent AES-256-GCM encrypted background SSH (`ssh -tt`) |

> **Stdio MCP Federation (`mcpServers`):** Connect `ida-pro-mcp`, `ghidra-mcp`, or any stdio MCP server in `agent.config.json` — federated tools (`mcp__<server>__<tool>`) inherit the exact same Capability Sandbox, approval gate, and `ev_NNN` ledger stamping.

---

## 30 Embedded RE Skills & Local Knowledge Index

30 battle-tested reverse-engineering playbooks ship compiled inside the binary (`skills/*/SKILL.md`):

- **Binary Triage & Native RE (9):** `ctf-first-pass` · `native-pwn-re` · `binary-patching` · `capstone-disassembler` · `keystone-assembler` · `radare2-reverse` · `ghidra` · `gdb` · `re-writeup`
- **Deobfuscation & Applied Crypto (7):** `ollvm-deobfuscation` · `vmp-restore` · `deobfuscate` · `so-string-deobfuscation` · `crypto-identification` · `whitebox-dfa` · `drm-protocol-analysis`
- **Android, JNI & Emulation (9):** `android-apk-frida` · `analyze-so` · `analyze-sign` · `frida-hook-workflow` · `jadx` · `unicorn-emulator` · `unidbg` · `qiling-emulator` · `qemu-emulator`
- **Web, WASM & Protocol Capture (5):** `wasm-reverser` · `web-crypto-analyzer` · `jsvmp-analysis` · `browser-hook` · `proxy-capture`

Index your private writeups for cited offline retrieval: `go run ./cmd/import-knowledge ~/notes/re ~/notes/ctf`, then query via `/know <query>` or `--context "know:ollvm"`.

---

## Multi-Role Routing & Provider Configuration

Copy [`config.example.json`](./config.example.json) to `./agent.config.json` (workspace) or `~/.0xaf-re-agent/config.json` (global), or configure visually via `⚙` in the Desktop GUI:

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

- **Supported Provider Drivers:** `openai-responses`, `openai-chat` (OpenAI, DeepSeek, Gemini OpenAI-compat, GLM/Z.AI, Ollama/vLLM), `anthropic`, `cli-tmux` (reuses local `codex`, `claude`, or `grok` logins with zero extra API billing), and offline `mock`.
- **Visual Context Compaction (`snapcompact`):** Renders dropped disassembly/hex history into deterministic local PNG frames so vision-capable models retain exact hex offsets across 50+ turn investigations without overflowing context budgets.

---

## Quickstart & Installation

### 1. Install CLI or Build Desktop 3D Workbench

```bash
# Option A: Go install (static CLI binary)
go install github.com/overkazaf/re-agent/cmd/0xaf@v0.1.20

# Option B: Prebuilt static release binary (macOS / Linux, amd64 & arm64)
curl -sL https://github.com/overkazaf/re-agent/releases/download/v0.1.20/0xaf-darwin-arm64 -o 0xaf
chmod +x 0xaf && ./0xaf --version

# Option C: Build CLI + Wails v2 3D Desktop Workbench from source (Go 1.26+)
git clone https://github.com/overkazaf/re-agent.git
cd re-agent
make build          # -> ./bin/0xaf
make gui            # -> ./gui/build/bin/0xAF-Re GUI.app
```

### 2. Verify Wiring & Solve Your First Target in 60 Seconds

```bash
# Offline self-test (zero API keys, zero network)
0xaf --smoke

# Check detected local CLI logins (codex / claude) and API keys
0xaf auth status

# Launch on the bundled CTF lab workspace
0xaf --workspace ./demos/reverse-lab
```

Inside the interactive Command Deck:

```text
/scan artifact.txt                 # Zero-token SHA-256, entropy & signal triage
/inspect ./chall                   # Pure-Go ELF/PE/Mach-O headers, sections & constructors
/anti ./chall                      # Detect packers, ptrace/Frida checks & inline SVC #0
/workflow reverse                  # Enter 9-phase governed RE loop (TRI -> ... -> AUD -> WRI)
/goal Recover and verify flag      # Lock Target != Objective contract & arm Capability Sandbox
/audit                             # Run isolated zero-history, tool-free 5-check adversarial audit
```

### 3. Automated Test Suites

```bash
go vet ./... && go test -count=1 ./...               # 21 Go core & headless GUI packages
cd gui/frontend && npm run test:unit                 # 14 Vitest suites (129 unit tests)
cd gui/frontend && npm run test:e2e-demo             # Playwright 3D Theater & Web Workbench E2E
```

---

## Related Ecosystem

Explore sibling reverse-engineering workbenches and developer tools by [@overkazaf](https://github.com/overkazaf):

| Project | Description |
|---|---|
| [**`cap`**](https://github.com/overkazaf/cap) | **Capture · Analyze · Publish** — Go + Wails/Svelte HTTP(S) MITM proxy & autonomous 4-specialist mobile/API reverse-engineering workbench with LLM-ready JSONL export, sign inference, 5-language codegen, and Service Gateway Pro. |
| [**`rift`**](https://github.com/overkazaf/rift) | **GPU-First AI Cyberpunk Terminal Workbench** — Built in Rust (`wgpu`), featuring 14 coding-agent Mission Control, pure-Rust `russh` SSH, 16 MiB structural-sharing TimeWarp, and 32 non-blocking developer tools. |
| [**`VulnHunter4Ghidra`**](https://github.com/overkazaf/VulnHunter4Ghidra) | Hybrid Ghidra Decompiler High P-Code SSA & `angr` VEX/Z3 vulnerability detection and taint analysis workbench + headless SARIF scanner. |
| [**`D810G`**](https://github.com/overkazaf/D810G) | Ghidra MBA & OLLVM deobfuscation optimizer backed by 96 Mixed Boolean-Arithmetic rules and Z3 equivalence proofs. |

---

## Documentation & Scope Notice

- [**Standardized `re-agent` Workflow Spec (`docs/WORKFLOW_STANDARD.md`)**](./docs/WORKFLOW_STANDARD.md) — Five Defenses, 7-State Investigation Dossier, 5 Trust Metrics, and 7 Completion Gates.
- [**Interactive Architecture Map**](./docs/diagrams/0xaf-re-agent-architecture.html) · [**9-Phase Walkthrough**](./docs/re-workflow-demo.md) · [**Design Rationale Blog**](https://overkazaf.github.io/blogs/posts/llm-deobfuscation-quarkslab-framework/).

> **Authorized Use Only:** `0xAF-Re` (`re-agent`) is scoped strictly for authorized CTF competitions, academic security-research labs, and local reverse-engineering of software/devices you own or have explicit permission to analyze.

## License

Released under the [MIT License](./LICENSE) © [0xaf (@overkazaf)](https://github.com/overkazaf).
