# Phase 4: AI-Coding-Agent-Led Sprint Convergence Plan (`:gsyschatplan` / ID167)

Activate this reference when the user selects specific Idea IDs or an Execution
Wave from `ideation/ideas-backlog.md` (or asks to turn the backlog into an
executable implementation plan).

Follow this 2-step workflow strictly. Keep everything right-sized to the
project—do not over-engineer or add boilerplate.

---

## STEP 1 — One-Stop Clarification (Pause Here First)

Review `ideation/ideas-backlog.md`, the selected Idea IDs / Wave, and the codebase.

1. **Quick Risk Check:** Briefly flag any obvious blockers, tangled files, or
   architectural bottlenecks from the audit that should be cleaned up *before*
   implementing the selected ideas.
2. **Clarifying Questions:** Ask ONLY what is still unclear—in plain, simple
   terms (max 5 short questions). Skip anything already known from the repo or
   chat, and suggest a smart default for each so the user can confirm quickly:
   - **Mode & Starting Point:** Refactor/stabilize first, or implement selected
     features/polish directly on the current baseline?
   - **Platform & Hard Constraints:** Any non-negotiables (stack, offline/privacy
     rules, permissions, zero-backend, target OS/browser)?
   - **Scope Cut:** Confirm which Idea IDs are strictly *in* for this sprint vs.
     explicitly *out/later*.
   - **Coding Agent & Models:** Which coding agent will execute the sprint (e.g.,
     Antigravity, Cursor, Claude Code, Codex) and which model tiers are available?
   - **Verification Method:** How should progress be checked at each phase (e.g.,
     unit/E2E tests, typecheck/build, browser check, extension reload, mobile
     simulator/device)?

**Stop here and wait for the user's reply before generating any sprint files.**

---

## STEP 2 — Generate the Implementation Package (After User Confirms)

Once confirmed, produce a clean, drop-in set of Markdown files tailored to the
project's size and platform:

1. **Repo Rules (`AGENTS.md` — or native rules file for the user's coding agent)** *(create or update at repo root so coding agents auto-discover it)*:
   - Compact permanent instructions distilled from Section 5 of `ideation/ideas-backlog.md`:
     project layout, stack & hard constraints, sensible modularity boundaries
     (avoid monolithic god-files without over-fragmenting), platform-specific
     gotchas, and exact build/test/verify commands.
2. **Standalone Implementation Spec (`ideation/<sprint_name>_spec.md`)**:
   - Written for a coding agent with **zero prior chat history**.
   - Includes: goal, current baseline, mapped Idea IDs from `ideation/ideas-backlog.md`,
     key architectural decisions & explicit **non-goals** (so the agent won't
     drift), target structure, acceptance criteria, and non-regression rules.
   - Broken into logical, low-risk **Phases** scaled to project complexity
     (e.g., Audit/Refactor → Foundations → Core Logic → UI/Platform Polish).
3. **Multi-Phase Agent Playbook (`ideation/<agent>_prompts.md`)**:
   - One focused, copy-paste-ready prompt per phase—strictly scoped (what to
     touch and what *not* to touch) to prevent context rot and regressions.
   - Recommended model tier per phase (matching the user's setup) and explicit
     **"Start a fresh chat here"** checkpoints.
   - Platform-appropriate verification steps at the end of every phase (commands
     + manual/runtime checks) and a **"Stop, report results, and wait before
     continuing"** rule.

*(Only create an extra tracker/checklist `.md` file if this sprint genuinely
involves a batch of repeatable items—like migrating multiple screens, endpoints,
or content/media assets. Otherwise, stick strictly to the 3 files above.)*
