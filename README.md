# codename-orbit / architecture

Single source of truth for product boundaries, architectural decisions (ADRs), UML 2.x diagrams, threat modeling, and shared event contracts for **codename-orbit** — a standalone, Local-first Desktop agent command center (analogous to Antigravity App, not an IDE) built on the **Antigravity SDK** and strict **BYOK**.

> **Roadmap & Progress:** Tracked across all repositories in [codename-orbit Projects](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Forgs%2Fcodename-orbit%2Fprojects).

## Repository Map

| Path | Description | Russian Mirror |
| :--- | :--- | :--- |
| [`PRD.md`](PRD.md) | Product Requirements Document, Non-Goals Matrix, `FR-01`..`FR-11`, NFRs & MVP Acceptance Criteria | [ru/PRD.md](https://www.google.com/search?q=ru%2FPRD.md) |
| `adr/` | Architecture Decision Records (`001-deployment.md` .. `004-hitl-policy.md`) | `ru/adr/` |
| `threat-model.md` | STRIDE threat model for BYOK keys, sandboxing, and HITL tool policies | `ru/threat-model.md` |
| `contracts/` | Shared machine-readable schemas (WebSocket/SSE event protocol, runtime adapter interfaces) | *(language-agnostic)* |
| `uml/` | UML 2.x diagrams exported from Cacoo as `.png` (`use-case`, `component`, `deployment`, `class`, `state-machine`, `seq-*`, `activity-*`) | *(English, shared)* |

## Documentation Conventions

- **Canonical Language:** English files at the repository root are canonical; Russian translations live in `ru/` with matching paths.
- **Diagrams:** Designed in UML 2.x (Cacoo) and exported to `uml/*.png` on every milestone so diffs remain reviewable in Git.
- **Change Control:** Architectural changes to `core`, `byok-proxy`, or `ui` must reference an updated ADR and corresponding UML diagram in this repository.

## License

Licensed under the **Apache License 2.0**. See [LICENSE](https://www.google.com/search?q=LICENSE) and [NOTICE](https://www.google.com/search?q=NOTICE) for details.
