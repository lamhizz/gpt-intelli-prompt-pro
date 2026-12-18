# Sys Ideation Machine — AI Agent Skill

Turns all **52 `gsys..` Espanso prompt expansions** (`ID136`–`ID167`, `ID169`–`ID188`) from `gpt-intelli-prompt-pro.yml` into a single, coordinated, multi-agent **AI coding agent skill**.

Instead of firing 10–15 separate prompts and juggling overlapping `*-ideas-backlog.md` files in your repo root, the skill automatically fingerprints your repository, shows you an **interactive numbered lens menu** (with an **AI-Suggested Set `[0]`** marked `★`), dispatches **parallel read-only sub-agent pods** for only your chosen lenses, deduplicates and resolves cross-domain trade-offs, and outputs **one unified, Pareto-prioritized `ideation/ideas-backlog.md`**—complete with a unified `AGENTS.md`/`.cursorrules` starter pack and an optional **Sprint Convergence handoff** (`:gsyschatplan`).

---

## Folder Contents

```text
Sys Skill/
├── README.md                              # You are here
└── sys-ideation-machine/                  # Drop-in AI Agent Skill directory
    ├── SKILL.md                           # Main orchestrator skill (5-phase workflow)
    └── references/
        ├── lens-routing.md                # Repo signal auto-detection & pod routing
        ├── subagent-protocol.md           # Sub-agent prompt contract & single-agent fallback
        ├── output-template.md             # Master ideas-backlog.md format & ASCII Pareto 2x2 matrix
        ├── convergence-plan.md            # Optional Phase 4 handoff (:gsyschatplan / ID167)
        └── lenses/
            ├── core-architecture.md       # :gsysarchitect, :gsysrefactor, :gsysfsd, :gsyscontext, :gsyscompat, :gsystools
            ├── security-quality.md        # :gsyssecurity, :gsysqa, :gsysaitest
            ├── ux-product-design.md       # :gsysuxui, :gsysvisual, :gsysuxflows, :gsysonboarding, :gsysfriction, :gsysaccess, :gsysmotion, :gsysucd
            ├── web-performance-growth.md  # :gsysperformance, :gsysseo, :gsysanalytics, :gsysoffline
            ├── backend-data-cloud.md      # :gsysbackend, :gsysdata, :gsysdevops
            ├── specialized-stacks.md      # :gsysredux, :gsysfastapi, :gsysmonorepo, :gsysagent, :gsyscapacitor, :gsysapple, :gsysandroid, :gsysextension, :gsyswasm, :gsyswebgl, :gsys-apple-sensors, :gsys-apple-intelligence, :gsys-apple-surfaces
            ├── growth-monetization-retention.md # :gsysgamify, :gsysmonetize, :gsysretain, :gsysfeedback, :gsysvip, :gsysshare
            └── craft-personalization-delight.md # :gsyssettings, :gsyspersonalize, :gsyssound, :gsyspolish, :gsysdelight, :gsyswild, :gsysodd, :gsysattention
```

---

## How It Works

```text
Phase 0: Recon & Fingerprinting (Orchestrator)
   │  Scans manifests, folders, configs, tests, and existing rules
   │  Computes the AI-Suggested Set ★ matched to this repo
   ▼
Phase 0.5: Interactive Numbered Menu (Pause & Confirm)
   │  [0] AI-Suggested Set ★ | [Q] Quick | [A] All Applicable
   │  Or pick numbers (e.g. `1, 8, 15`) / modifiers (`0 + 16 - 14`)
   ▼
Phase 1: Parallel Specialist Sub-Agent Pods (Read-Only)
   ├── Pod 1: Architecture, Refactor, FSD, Agent Context, Release-Proofing & Tooling
   ├── Pod 2: Security, QA & AI-Native TDD Harness
   ├── Pod 3: UX, UCD, Flows, Onboarding, Friction, Visual, A11y & Motion
   ├── Pod 4: Core Web Vitals, SEO, Telemetry & Offline-First
   ├── Pod 5: Backend API, Database & Cloud DevSecOps
   ├── Pod 6: Stack & AI Specialists (Redux, FastAPI, Monorepo, LLM/RAG)
   ├── Pod 7: Platform & Compute Specialists (Capacitor, iOS, Apple Sensors/AI/Surfaces, Android, MV3, WASM, WebGL)
   ├── Pod 8: Growth, Monetization & Retention (Gamify, Monetize/GTM, Lifecycle, Feedback, VIP, Share/Referral)
   └── Pod 9: Craft, Personalization, Sound & Creative Edge (Settings, Personalize, Sound, Polish, Delight, Wild, Odd, Attention)
   │  (Falls back cleanly to sequential pod passes if sub-agents aren't available)
   ▼
Phase 2: Cross-Lens Synthesis, Deduplication & Conflict Resolution
   │  Merges overlapping findings, resolves trade-offs, calibrates global 80/20 rank
   ▼
Phase 3: Unified Output → `ideation/ideas-backlog.md`
   │  Executive Dashboard + ASCII Pareto 2x2 Matrix + Master Index
   │  + Code-Grounded Ideas + Unified AGENTS.md/.cursorrules + Execution Waves
   ▼
Phase 4: Optional Sprint Convergence (`:gsyschatplan`)
      Pick any Idea IDs or Wave → generates AGENTS.md (root) + ideation/<sprint>_spec.md + ideation/<agent>_prompts.md
```

---

## Installation

Copy `Sys Skill/sys-ideation-machine` into your coding agent's skills directory:

### Antigravity (Global — available in all projects)
```bash
cp -R "Sys Skill/sys-ideation-machine" ~/.gemini/config/skills/sys-ideation-machine
```

### Antigravity / Project-Local (checked into any target repo)
```bash
mkdir -p /path/to/your-project/.agents/skills
cp -R "Sys Skill/sys-ideation-machine" /path/to/your-project/.agents/skills/sys-ideation-machine
```

### Claude Code / Codex / Open Agent Skills Standard
```bash
# Global Claude Code
cp -R "Sys Skill/sys-ideation-machine" ~/.claude/skills/sys-ideation-machine

# Or project-local .agents/skills (shared standard)
cp -R "Sys Skill/sys-ideation-machine" /path/to/your-project/.agents/skills/sys-ideation-machine
```

---

## Usage Examples

Once installed, open any repository in your AI coding agent and prompt:

- **Interactive menu (default — shows AI-Suggested Set `[0]` + numbered list `[1]`–`[51]`):**
  > *"Run the sys-ideation-machine skill on this repo."*
  *(Then reply `0` for AI-Suggested, `1, 8, 15` for specific lenses, or `0 + 16 - 14` to tweak the suggestion.)*
- **Skip menu and run AI-Suggested immediately:**
  > *"Run sys-ideation-machine with the AI-suggested set and output to `ideation/ideas-backlog.md`."*
- **Quick 80/20 scan (faster, 3 core pods):**
  > *"Run a quick sys-ideation-machine audit on this codebase."*
- **Deep exhaustive audit (splits large UI pod, max depth):**
  > *"Run a deep sys-ideation-machine ideation pass across the whole project."*
- **Focused lenses only:**
  > *"Use sys-ideation-machine for UX, onboarding, security, and performance."*
- **Turn chosen ideas into an implementation sprint (Phase 4):**
  > *"Converge Wave 1 (or `VULN-01, ARCH-02, COG-01`) into an implementation spec and agent playbook."*

---

## Complete 52-Lens Coverage (`ID136`–`ID167`, `ID169`–`ID188`)

| Pod / Role | Included Expansions |
| :--- | :--- |
| **Pod 1 — Architecture, Release-Proofing & Tooling** | `:gsysarchitect` (ID137), `:gsysrefactor` (ID156), `:gsysfsd` (ID160), `:gsyscontext` (ID162), `:gsyscompat`/`:gsysreleaseproof` (ID173), `:gsystools`/`:gsyspipelines` (ID174) |
| **Pod 2 — Security & Quality** | `:gsyssecurity` (ID138), `:gsysqa` (ID141), `:gsysaitest` (ID161) |
| **Pod 3 — Product, UX & Visual** | `:gsysuxui` (ID136), `:gsysvisual` (ID148), `:gsysuxflows`/`:gsysjourneys` (ID163), `:gsysonboarding`/`:gsysftue` (ID164), `:gsysfriction` (ID153), `:gsysaccess` (ID140), `:gsysmotion` (ID165), `:gsysucd`/`:gsysusercentric` (ID172) |
| **Pod 4 — Web Perf, Growth & Offline** | `:gsysperformance` (ID139), `:gsysseo` (ID142), `:gsysanalytics` (ID146), `:gsysoffline` (ID152) |
| **Pod 5 — Backend, Data & Cloud** | `:gsysbackend` (ID144), `:gsysdata` (ID143), `:gsysdevops` (ID145) |
| **Pod 6 — Stack & AI Specialists** | `:gsysredux` (ID154), `:gsysfastapi` (ID158), `:gsysmonorepo` (ID159), `:gsysagent` (ID147) |
| **Pod 7 — Platform & Compute** | `:gsyscapacitor` (ID149), `:gsysapple` (ID150), `:gsysandroid` (ID151), `:gsysextension` (ID157), `:gsyswasm` (ID155), `:gsyswebgl`/`:gsysfx` (ID166), `:gsys-apple-sensors`/`:gsysapplesensors` (ID169), `:gsys-apple-intelligence`/`:gsysappleai` (ID170), `:gsys-apple-surfaces`/`:gsysapplesurfaces` (ID171) |
| **Pod 8 — Growth, Monetization & Retention** | `:gsysgamify`/`:gsysgame` (ID175), `:gsysmonetize`/`:gsysgtm` (ID176), `:gsysretain`/`:gsyslifecycle` (ID177), `:gsysfeedback`/`:gsysreviews` (ID178), `:gsysvip`/`:gsysluxury` (ID179), `:gsysshare`/`:gsysreferral` (ID180) |
| **Pod 9 — Craft, Personalization, Sound & Creative Edge** | `:gsyssettings` (ID181), `:gsyspersonalize`/`:gsyscustomize` (ID182), `:gsyssound`/`:gsysaudio` (ID183), `:gsyspolish`/`:gsysdetail` (ID184), `:gsysdelight`/`:gsyseaster` (ID185), `:gsyswild`/`:gsyscreative` (ID186), `:gsysodd`/`:gsysinconsistent` (ID187), `:gsysattention`/`:gsysfocus` (ID188) |
| **Phase 4 — Sprint Convergence** | `:gsyschatplan` (ID167) |
