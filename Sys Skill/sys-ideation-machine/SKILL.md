---
name: sys-ideation-machine
description: >-
  Coordinated multi-agent repository ideation and audit machine unifying all 52
  gsys.. specialist engineering, UX, security, performance, architecture, and
  stack lenses into a single prioritized, code-grounded implementation backlog
  inside `ideation/` with an interactive lens-selection menu and optional sprint
  convergence handoff. Use when the user asks to audit, brainstorm, or generate
  a comprehensive improvement backlog for a repository or codebase from multiple
  angles.
---

# Sys Ideation Machine

A coordinated, multi-agent repository analysis engine that evaluates a codebase
from every relevant engineering, product, UX, security, performance, and
stack-specific angle—then synthesizes all findings into **one unified,
deduplicated, Pareto-prioritized backlog inside `ideation/`**.

## Execution Modes

Infer the mode from the user's request (or let the user pick in the Phase 0.5
menu):

| Mode | Trigger Examples | Behavior |
| :--- | :--- | :--- |
| **`interactive`** *(default)* | "Run ideation machine", "Audit this repo" | Fingerprint repo, present the numbered lens menu with an **AI-Suggested Set `[0]`**, wait for user selection, then dispatch pods. |
| **`ai-suggested`** *(auto)* | "Run AI-suggested audit", "Auto-pick relevant lenses" | Skip the menu pause; immediately run the auto-detected relevant lenses across 4–6 parallel specialist pods. |
| **`quick`** | "Quick audit", "Fast 80/20 scan" | Skip menu if explicitly requested; run 3 core pods (Architecture/Tech Debt, Security/QA, Product/UX or Backend) capped at 4 ideas per lens. |
| **`deep`** | "Deep audit", "Exhaustive ideation", "Run all" | Activate every applicable (or all) lenses with deep file inspection (up to 6–8 ideas per lens) + full cross-lens dependency mapping. |
| **`focused`** | "Audit UX + security + performance", "Run lenses 1, 8, 15" | Run only the requested lenses/numbers while still outputting the unified `ideation/` backlog and Pareto matrix. |

---

## 5-Phase Workflow

### Phase 0: Repository Reconnaissance & Lens Selection (Orchestrator)

Before launching any sub-agents, perform a fast, read-only recon pass:

1. Inspect top-level directory layout, dependency manifests (`package.json`,
   `pyproject.toml`, `Cargo.toml`, `go.mod`, `manifest.json`, etc.), build/workspace
   configs (`turbo.json`, `nx.json`, `pnpm-workspace.yaml`, `capacitor.config.*`,
   `Dockerfile`, CI workflows), database schemas, test setup, and existing agent
   rules (`AGENTS.md`, `.cursorrules`, `CLAUDE.md`, `GEMINI.md`).
2. Build a concise **Repo Fingerprint** (≤ 25 lines):
   - Project purpose & app type (web SPA/SSR, mobile/Capacitor, Chrome extension,
     API/backend, full-stack, monorepo, CLI, 3D/WebGL, AI/LLM app, etc.)
   - Primary languages, frameworks, state/data layers, and styling/motion libs
   - Key directories & hotspot files (largest files, core entrypoints, routes)
   - Existing test harness, CI/CD, and AI rules posture
3. Consult [lens-routing.md](./references/lens-routing.md) to compute the
   **AI-Suggested Set** (every lens matched by concrete repo signals) and the
   **Skipped Lenses** (with 1-line rationale per skipped lens).

### Phase 0.5: Interactive Scope Selection Menu (Pause & Confirm)

Unless the user already specified an explicit scope or mode in their initial
prompt (e.g., *"run quick audit"*, *"only UX and security"*, *"run AI-suggested
without asking"*), **pause here and present the numbered menu** defined in
[lens-routing.md](./references/lens-routing.md):

1. Show a 3-line summary of the detected **Repo Fingerprint**.
2. Present the quick presets at the top:
   - **`[0]` AI-Suggested Set *(Recommended)*** — explicitly list the matched
     lens numbers & names for this repo (e.g., `[1, 2, 4, 5, 8, 9, 15, 19]`)
   - **`[Q]` Quick 80/20 Scan** — 3 core pods only (fastest)
   - **`[A]` All Applicable Lenses (Deep)** — every relevant lens at max depth
3. Display the full numbered lens menu (`[1]`–`[51]`) grouped by category,
   marking AI-suggested lenses with `★`.
4. Tell the user they can reply with:
   - `0` (AI-Suggested), `Q` (Quick), `A` (All applicable), or `ALL` (literally all 51)
   - Specific numbers (e.g., `1, 8, 15`) or lens names (`ux, seo, performance`)
   - Modifier syntax from the AI-Suggested set (e.g., `0 + 16 - 14` to add `#16` and drop `#14`)
5. Wait for the user's reply, then lock the **Active Lenses** and group them into
   only the needed specialist pods (0-lens pods are not spawned).

> **Rule:** Never force irrelevant lenses. Only run what the user confirms
> (or what matches concrete repo signals when running in auto mode).

---

### Phase 1: Parallel Multi-Angle Audits (Specialist Sub-Agent Pods)

Read [subagent-protocol.md](./references/subagent-protocol.md) for the exact pod
prompt template and grounding rules.

- **If sub-agent delegation is available** (e.g., `invoke_subagent`, Claude Code
  `Task`, Codex sub-agents):
  - Launch **all active pods in parallel** in a single turn.
  - Give each pod:
    1. The **Repo Fingerprint** from Phase 0
    2. Its **exact assigned lens list** and the path to **only its lens reference file** in `./references/lenses/`
    3. The **grounding & output contract** from `subagent-protocol.md`
  - Every pod operates **read-only**—it inspects real codebase files and returns
    structured Markdown/JSON findings without modifying any project files.
- **If sub-agent delegation is NOT available** (single-agent environment):
  - Execute each pod sequentially using the exact same lens reference files and
    output contract, holding intermediate pod findings in working notes before
    moving to Phase 2.

---

### Phase 2: Cross-Lens Synthesis, Deduplication & Conflict Resolution

Once all pods report back, act as **Chief Architect & Synthesis Editor**:

1. **Ground-Truth Verification:** Drop or rewrite any vague/generic idea that
   lacks concrete file paths, symbol names, or observable evidence from the repo.
2. **Merge & Deduplicate:** When multiple pods flag the same root cause (e.g.,
   `gsysarchitect`, `gsysfsd`, and `gsysrefactor` all flag the same 1,200-line
   God-file; or `gsysuxui`, `gsysuxflows`, and `gsysfriction` flag the same empty
   state), merge them into **one stronger compound idea**, list all contributing
   lenses, and elevate its priority score.
3. **Resolve Cross-Lens Tensions:** Explicitly identify and reconcile competing
   recommendations (e.g., rich WebGL/motion polish vs. Core Web Vitals &
   `prefers-reduced-motion`; offline local caching vs. PII encryption/security).
4. **Global Pareto 80/20 Calibration:** Rank *all* surviving ideas against a
   single unified Impact vs. Effort bar across the entire repository—not just
   within each lens.
5. **Deduplicate Guardrails:** Merge all pod `.cursorrules` / `AGENTS.md`
   candidates into one crisp, non-contradictory set of permanent repo rules.

---

### Phase 3: Master Backlog Assembly (`ideation/ideas-backlog.md`)

Follow [output-template.md](./references/output-template.md) strictly to write
the complete output inside the **`ideation/`** folder (create `ideation/` if it
does not exist — never clutter the repository root):

- Default path: `ideation/ideas-backlog.md`
- Focused single-topic or custom runs (optional, if user runs multiple separate
  passes): `ideation/<topic>-ideas-backlog.md` (e.g., `ideation/ux-security-ideas-backlog.md`)

Ensure the output includes all 6 mandatory sections:
1. **Executive Dashboard & Repo Fingerprint** (stack summary, active vs. skipped lenses, cross-lens tensions, top immediate wins)
2. **Master Pareto 80/20 Prioritization Matrix** (visual ASCII 2x2 quadrant graph plotting every idea ID + Top Standout Quick Wins)
3. **Quick-Reference Master Index** (compact scannable table of all ideas)
4. **Domain-Grouped Idea Backlog** (every idea formatted with ID, Lenses, In Simple Terms, Grounded Evidence, Problem/Opportunity, Proposed Solution, Expected Impact, Actionable AI Prompt, Impact/Effort)
5. **Unified AI Agent Guardrails (`AGENTS.md` / `.cursorrules` Starter Pack)**
6. **Recommended Execution Waves (Wave 1 → Wave 2 → Wave 3)**

---

### Phase 4: Optional Sprint Convergence Handoff (`:gsyschatplan`)

After writing `ideation/ideas-backlog.md`, summarize the top quick wins and
total idea count to the user, then offer the optional execution handoff:

> *"Reply with any Idea IDs (e.g., `VULN-01, ARCH-02, COG-01`) or an Execution
> Wave (e.g., `Wave 1`) and I will run the Sprint Convergence workflow to
> generate a tailored `AGENTS.md` (repo root) plus `ideation/<sprint>_spec.md`
> and `ideation/<agent>_prompts.md`."*

When the user accepts, read and follow
[convergence-plan.md](./references/convergence-plan.md).

---

## Reference Map

- [Lens Routing & Pod Matrix](./references/lens-routing.md) — Repo signal detection and pod grouping for all 51 audit lenses
- [Sub-Agent Protocol](./references/subagent-protocol.md) — Prompt template, grounding rules, and single-agent fallback
- [Output Template & Synthesis Rules](./references/output-template.md) — Exact `ideas-backlog.md` schema, ASCII matrix, and deduplication rules
- [Sprint Convergence Plan](./references/convergence-plan.md) — Phase 4 `:gsyschatplan` workflow
- **Lens Reference Packs** (loaded selectively per pod):
  - [Core Architecture & DevEx](./references/lenses/core-architecture.md)
  - [Security, QA & AI-Native Testing](./references/lenses/security-quality.md)
  - [UX, Product Flows, Design Systems & Motion](./references/lenses/ux-product-design.md)
  - [Web Performance, SEO, Telemetry & Offline-First](./references/lenses/web-performance-growth.md)
  - [Backend, Database & Cloud DevSecOps](./references/lenses/backend-data-cloud.md)
  - [Specialized Stacks & Platforms](./references/lenses/specialized-stacks.md)
  - [Growth, Monetization, Retention & Community](./references/lenses/growth-monetization-retention.md)
  - [Craft, Personalization, Sound, Attention & Creative Edge](./references/lenses/craft-personalization-delight.md)
