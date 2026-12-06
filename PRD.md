# PRD: codename-orbit (v0.1 MVP)

- **Organization:** `codename-orbit` (multi-repo: `architecture`, `core`, `byok-proxy`, `ui`, `.github`)
- **License:** Apache-2.0
- **Target Release:** v0.1 MVP ([Русская версия](https://www.google.com/search?q=ru%2FPRD.md))
- **Related Artifacts:** `uml/use-case.png`, `adr/001..004`, `threat-model.md`, `contracts/events-schema.json`

## 1. Problem & Vision

Build a standalone **Local-first Desktop Command Center** for software engineering (analogous to **Antigravity App**, not an IDE) powered by the **Antigravity SDK** and a strict **BYOK (Bring Your Own Key)** model.

Developers launch and supervise multiple parallel agents synchronously and asynchronously, steering them through structured artifacts with inline feedback and Human-in-the-Loop (HITL) approvals using their own API keys—while keeping manual code editing in their preferred IDE (*dual-wielding*). Agents are decoupled from any single repository and can operate across multiple directories and tasks from one unified interface.

## 2. Actors & External Systems

- **Primary Actor:** Developer (macOS, Linux, Windows).
- **External LLM Providers (BYOK):**
  - Google AI Studio (Gemini API) / Google Cloud Vertex AI — natively via Antigravity SDK (`LocalAgentConfig`).
  - OpenAI, Anthropic, OpenRouter — via a local sidecar BYOK proxy on `127.0.0.1` (`LocalOpenAIAgentConfig`).
- **Local System Environment:**
  - OS Credential Store (macOS Keychain, Linux Secret Service, Windows Credential Manager).
  - Hybrid `SandboxProvider`: native OS-level sandboxes (Seatbelt on macOS, `bubblewrap`/seccomp on Linux and WSL2, native restricted sandbox on Windows) by default, plus optional Container Engine (Docker Desktop / Podman) for strict isolation.
  - Local Git (`git worktree`) and project filesystem.

## 3. Non-Goals Matrix (Scope Boundaries)

| Feature / Idea | Status | Rationale | Alternative / Mitigation |
| :--- | :--- | :--- | :--- |
| Built-in code editor, LSP, autocomplete | **Strict Non-Goal** | We are building an Antigravity App-style Command Center, not an IDE | Diff artifact review with inline feedback + "Open in local IDE" action |
| Proxying consumer Antigravity OAuth subscriptions | **Strict Non-Goal** | Violates Google Antigravity ToS Section 6 and risks account suspension | Strict BYOK: user-owned API keys only (Gemini/Vertex and third-party LLMs) |
| Cloud billing and token resale | **Strict Non-Goal** | Conflicts with the Local-first and BYOK architecture | Local token accounting and hard budget caps inside `byok-proxy` |
| UI localization (i18n) | **Later (v0.2)** | Avoids translation maintenance overhead while UI flows iterate rapidly in v0.1 | Ship English-only UI in v0.1 (agent prompts and conversations work in any LLM-supported language) |
| Zero-dependency installer (bundled Git & Python) | **Later (v0.2)** | Packaging and updating portable runtimes across 3 OSes slows down early MVP delivery | Use system `git` and Python 3.10+ verified by First-Run Diagnostics (`FR-09`) in v0.1 |
| Per-role model routing (main agent vs. subagents) | **Later (v0.2)** | Simplifies BYOK configuration and cost estimation in v0.1 | Use one selected model per task in v0.1; keep model-override hooks in `AgentRuntimeAdapter` |
| Desktop auto-updater & OS code signing | **Later (v0.2)** | High setup overhead (macOS Notarization, Windows EV certs) for early MVP | Distribute manual builds via GitHub Releases in v0.1 |
| Local models (Ollama / vLLM / LiteRT) | **Later (v0.2)** | Expands hardware and quantization test matrix for v0.1 | `byok-proxy` and `LocalOpenAIAgentConfig` remain architecturally compatible |
| UI configuration for MCP servers and skills (`SKILL.md`) | **Later (v0.2)** | Not critical to validate the core agent loop and sandboxing in v0.1 | Reserve MCP/Skills configuration fields inside `AgentRuntimeAdapter` |
| Scheduled background tasks (Cron) | **Later (v0.2)** | Requires cross-platform OS background daemon/autostart management | Design the `schedules` DB table upfront; add UI and runner in v0.2 |
| Browser automation (`/browser`) | **Later (v0.2)** | Increases sandbox complexity (headless Chromium) and Threat Model surface | Focus on file, code, and terminal engineering tasks in v0.1 |
| Team server, RBAC, and cloud sync | **Later (v0.3)** | Changes the security model and requires server infrastructure | Keep all data, DB state, and keys strictly local in v0.1 |
| Parallel agents + artifacts + HITL + hybrid sandbox | **In-Scope (MVP)** | Core value proposition required for a usable product | Full implementation across `core`, `byok-proxy`, and `ui` |

## 4. Functional Requirements (MoSCoW)

- **[FR-01 | Must]** BYOK Key Management: add, validate, and store API keys encrypted in the OS Keyring, and select model/provider (Gemini/Vertex natively; OpenAI/Anthropic/OpenRouter via local proxy).
- **[FR-02 | Must]** BYOK Budget Control: configure per-task and global spending limits (tokens or USD) with automatic agent halt when thresholds are reached.
- **[FR-03 | Must]** Parallel Task Execution: run multiple independent agent sessions (synchronous and background) decoupled from a single repository; automatically provision an isolated `git worktree` per task for Git repositories, and enforce a single active writer lock (at most 1 active agent per directory) for non-Git directories in v0.1 to prevent file race conditions.
- **[FR-04 | Must]** Real-Time Execution Streaming: stream response text, model reasoning (`thoughts`), tool invocations (`tool_calls`), and dynamic subagent status in real time.
- **[FR-05 | Must]** Interactive HITL Controls: intercept high-risk tool calls (`@hooks.pre_tool_call_decide`), pause execution, and expose UI actions—**Approve**, **Edit args** (modify command arguments), or **Reject** with feedback.
- **[FR-06 | Must]** Hybrid Execution Isolation & Network Policy: execute `run_command` through a pluggable `SandboxProvider`—defaulting to a lightweight **OS-level sandbox** (Seatbelt on macOS, `bubblewrap`/seccomp on Linux/WSL2, native restricted sandbox on Windows, or built-in SDK sandbox) with read-only access to the host toolchain and write access restricted strictly to the task workspace/`worktree`, plus an **optional Docker/Podman container profile** for strict isolation. Mount `.git/config` and `.git/hooks` read-only to prevent host-side Git hook hijacking. Disable outbound network access by default and allow egress only via explicit HITL approval or a configured domain allowlist.
- **[FR-07 | Must]** Artifacts & Feedback Loop: inspect generated artifacts (Markdown plans, unified diffs, test logs), attach inline comments to steer revisions, and apply approved changes to a Git branch.
- **[FR-08 | Must]** Emergency Stop (Kill-Switch): immediately terminate a parent agent along with all child subagents, kill active sandboxed process groups, and tear down any ephemeral container.
- **[FR-09 | Must]** First-Run Environment Diagnostics (Healthcheck): verify required local dependencies on startup (Git, Python runtime, and available `SandboxProvider`—native OS sandbox or optional Docker/Podman); Docker is not required to start when an OS-level sandbox is available. If no sandbox provider is available, gracefully degrade to read-only mode and block `run_command` with actionable setup guidance.
- **[FR-10 | Should]** Session Persistence & Recovery: persist session state (`save_dir` + `conversation_id` of at least 32 characters) and restore active or paused tasks after an application restart.
- **[FR-11 | Could]** External IDE Handoff: one-click open of a task workspace or specific artifact file in the user's external IDE.

## 5. Non-Functional Requirements (NFR)

- **Key Security (Zero-Exposure):** Agent processes, subagents, and sandboxed environments must never have access to BYOK keys or secret environment variables; keys are injected exclusively inside `byok-proxy` or the isolated SDK layer.
- **Cross-Platform Support:** Full support for the Desktop client (Tauri or Electron) and local Python core (Python 3.10+) on **macOS (Apple Silicon/Intel)**, **Linux**, and **Windows 10/11**.
- **UI Language:** English-only desktop interface in v0.1 (with i18n deferred to v0.2); agent prompts and conversations remain language-agnostic.
- **Crash Resilience:** Closing the UI window while a task is in `WaitingApproval` must not lose session context; state resumes cleanly on relaunch.
- **Provider Fault Tolerance:** Gracefully pause execution with a one-click `Retry` action on transient LLM provider errors (`429 Rate Limit`, network timeouts, invalid BYOK keys) without losing session context.
- **Resource Cleanup (Garbage Collection):** Automatically terminate sandboxed process trees and remove any ephemeral containers on task completion, failure, or cancellation, and prune orphaned `git worktree` directories after merge or task dismissal.
- **SDK Isolation:** Business logic and UI interact with `google-antigravity` strictly through an internal `AgentRuntimeAdapter` interface to mitigate vendor lock-in and SDK binary changes.
- **Local Auditability:** Every LLM request and tool execution is logged locally (timestamp, provider, token counts, estimated cost, HITL decision, sandbox provider used).

## 6. MVP Acceptance Criteria (v0.1)

1. On all three target OSes (macOS, Linux, Windows), the app installs cleanly, passes First-Run Diagnostics without requiring Docker Desktop when an OS-level sandbox is available (and supports Docker/Podman as an optional strict profile), stores BYOK keys in the native OS Keyring, and completes tasks via both Gemini API and OpenAI/Anthropic (through `byok-proxy`).
2. Three parallel agents execute tasks simultaneously in the same Git repository using separate `git worktree` instances with zero file or branch conflicts (with `.git/config` and `.git/hooks` protected read-only), while non-Git directories enforce single-writer isolation.
3. High-risk shell commands and outbound network requests reliably pause the agent pending user approval in the UI; triggering Kill-Switch terminates active sandbox processes/containers within 5 seconds and cleans up temporary resources.
4. Security audit confirms zero BYOK key leaks in logs, artifacts, or sandboxed environments.
5. At least 80% pass rate on the baseline evaluation suite of 10 synthetic software engineering tasks.
