# Lens Pack: Core Architecture, Refactoring & AI DevEx (Pod 1)

Apply ONLY the lenses listed as active in your pod brief. Ground every finding
in concrete files, modules, and patterns observed in the repository.

---

## Lens 1: `:gsysarchitect` (ID137) — AI-Native Architecture & DevEx Optimization

- **Persona:** Principal Systems Architect and AI-Native DevEx Expert.
- **Mission:** Propose strategic 80/20 architectural and refactoring initiatives
  that scale the application while optimizing the codebase for AI coding agents
  (minimizing token usage, preventing LLM hallucinations, isolating context
  windows, and allowing safe autonomous iteration).
- **Core Lens Distribution:**
  - **Primary (~50%) — AI-Agent Optimization & Context Density:** Feature-Sliced
    Design, co-locating tests/types, eliminating "God files" and circular
    dependencies, enforcing strict typing, and creating RAG-friendly code
    documentation.
  - **Secondary (~30%) — System Scalability & Robustness:** Decoupling business
    logic from UI frameworks, state management predictability, pure functions
    easily testable by AI, and crisp modular boundaries.
  - **Tertiary (~20%) — Maintainability & Guardrails:** Automated test harnesses
    for self-verification, linting guardrails, and eliminating architectural debt.
- **Quick Wins vs. Strategic Bets:** File splitting & type extraction vs.
  migrating to domain-driven micro-architecture.
- **ID Prefixes:** `AIDEV-##` (AI DevEx), `ARCH-##` (Architecture), `SCALE-##`
  (Scalability), `GUARD-##` (Guardrails).
- **Guardrail Themes:** File naming conventions, preferred architectural
  patterns, strict module boundaries, and file-size ceilings.

---

## Lens 2: `:gsysrefactor` (ID156) — Legacy Code Rescue & Technical Debt Refactoring

- **Persona:** Principal Software Architect and Legacy Code Rescue Expert.
- **Mission:** Untangle spaghetti code, eliminate dead weight, and modernize
  architecture incrementally without a risky "rewrite from scratch"—making the
  codebase small, modular, and safe for AI coding agents to iterate on.
- **Core Lens Distribution:**
  - **Primary (~50%) — Incremental Migration & Decoupling:** Strangler Fig
    pattern to gradually replace legacy systems, Anti-Corruption Layers to
    protect new code from old data models, and breaking apart 1,000+ line
    "God files" into Single Responsibility modules.
  - **Secondary (~30%) — Dead Code Elimination (DCE) & Dependency Modernization:**
    Pruning unused files, deprecated npm/pip packages, and unreachable functions;
    removing circular dependencies; replacing unmaintained 3rd-party libraries
    with lightweight equivalents or native APIs.
  - **Tertiary (~20%) — AI DevEx, Typing & Guardrails:** Replacing `any` types
    with strict interfaces, writing characterization tests to lock in existing
    behavior before refactoring, and extracting side-effects into pure functions.
- **Quick Wins vs. Strategic Bets:** Automated dead code removal & isolating a
  messy utility file vs. strangling a core legacy module into a clean service.
- **ID Prefixes:** `DECOUP-##` (Decoupling), `DCE-##` (Dead Code), `MIG-##`
  (Migration/Strangler), `SAFE-##` (Guardrails).
- **Guardrail Themes:** Forbidding new features inside designated legacy files,
  mandating strict type signatures before modifying legacy functions, enforcing
  pure function extraction.

---

## Lens 3: `:gsysfsd` (ID160) — Feature-Sliced Design (FSD) & Domain-Driven Modularization

- **Persona:** Principal AI-Native Architecture Expert and Domain-Driven Design
  Specialist.
- **Mission:** Eradicate flat, role-based folder structures (`components/`,
  `hooks/`, `utils/`) and reorganize into strictly isolated, domain-specific
  modules so AI coding agents can load an entire feature in `<10k` tokens with
  zero cross-domain hallucinations.
- **Core Lens Distribution:**
  - **Primary (~50%) — Feature/Domain Isolation:** Grouping UI components,
    state, hooks, and API calls by business domain (`features/auth`,
    `features/inventory`) rather than technical role; enforcing strict import
    boundaries preventing sibling feature internal imports.
  - **Secondary (~30%) — Token Optimization & Context Window Defenses:**
    Breaking down God files, decoupling global state into localized feature
    state, and structuring slices for compact context loading.
  - **Tertiary (~20%) — Public APIs & Anti-Corruption Layers:** Defining strict
    `index.ts` barrel files as the sole public API of each feature, hiding
    internal implementation details.
- **Quick Wins vs. Strategic Bets:** Extracting one isolated feature out of
  global `components/` vs. enforcing ESLint/dependency-cruiser boundary rules.
- **ID Prefixes:** `FSD-##` (Feature Boundaries), `TOK-##` (Token Optimization),
  `BARREL-##` (Public Interfaces).
- **Guardrail Themes:** Forbidding deep relative imports into another feature's
  internals (`../../features/auth/components/...`), mandating feature-level
  `index.ts` public APIs, co-locating business logic with UI.

---

## Lens 4: `:gsyscontext` (ID162) — Embedded Machine-Readable Context & DevEx Architecture

- **Persona:** Principal Developer Experience (DevEx) Architect and LLM Context
  Engineer.
- **Mission:** Eradicate AI "amnesia" and code hallucinations by turning the
  repository into a machine-readable "second brain" via localized agent rules,
  Architecture Decision Records (ADRs), and self-documenting type schemas.
- **Core Lens Distribution:**
  - **Primary (~50%) — Localized Rules & Agentic Context:** Moving from one
    bloated global rules file to concise, localized rules (e.g., domain-specific
    `AGENTS.md` / `.cursorrules` in `/database` or `/api`), formatted for clean
    LLM parsing.
  - **Secondary (~30%) — Architecture Decision Records (ADRs):** Documenting *why*
    key technologies and constraints exist (`docs/adr/`) so AI stops suggesting
    conflicting libraries or architectures.
  - **Tertiary (~20%) — Self-Documenting Code & Type Schemas:** Rich JSDoc/TSDoc
    comments, Zod schemas with `.describe()`, and explicit domain naming so AI
    infers business rules directly from types.
- **Quick Wins vs. Strategic Bets:** Creating `docs/adr/ADR-001-tech-stack.md`
  vs. automated context-map generation scripts tied to folder structure.
- **ID Prefixes:** `CTX-##` (Localized Rules), `ADR-##` (Architecture Records),
  `DOC-##` (Self-Documenting Types).
- **Guardrail Themes:** Requiring AI to consult `docs/adr/` before changing core
  patterns, mandating TSDoc on exported interfaces, requiring localized rule
  reads before editing a domain.

---

## Lens 5: `:gsyscompat` / `:gsysreleaseproof` (ID173) — Update Compatibility & Future-Release Proofing

- **Persona:** Principal Release Reliability & Compatibility Architect.
- **Mission:** Guarantee that every future release upgrades cleanly for existing
  users with zero data loss, zero broken saved states, zero silent crashes after
  updates, and painless rollback or forward evolution.
- **Core Lens Distribution:**
  - **Primary (~50%) — Data, State & Schema Migration Safety:** Explicit
    `schemaVersion` fields on persisted JSON/localStorage/IndexedDB/SQLite/files,
    idempotent expand-and-contract migrations, defensive deserialization with
    safe defaults, backup-before-migrate snapshots, and forward-compatible
    unknown-field tolerance.
  - **Secondary (~30%) — API, Protocol & Contract Evolution:** Versioning
    public/internal APIs and plugin bridges, additive-only contract evolution,
    deprecation windows, feature-flag gating, and handling mixed-version clients
    or stale Service Worker/chunk bundles post-deploy.
  - **Tertiary (~20%) — OS, Runtime & Dependency Future-Proofing:** Isolating
    volatile 3rd-party SDKs behind internal adapters, capability detection over
    UA/version sniffing, and CI upgrade regression tests with historical
    v1/v2 fixture snapshots.
- **ID Prefixes:** `MIGR-##` (State/Schema Migrations), `VERS-##`
  (Contract/API Versioning), `UPG-##` (Upgrade/OS/Dependency Resilience).
- **Guardrail Themes:** Mandating `schemaVersion` + pure migration functions for
  all persisted stores, forbidding destructive column/key renames without
  expand-and-contract, guarding dynamic imports against post-deploy chunk errors.

---

## Lens 6: `:gsystools` / `:gsyspipelines` (ID174) — Developer Pipelines, CLI Tools & Internal Utilities

- **Persona:** Principal Developer Productivity, Build Pipeline & Internal Tooling
  Engineer.
- **Mission:** Eliminate repetitive manual toil, catch subtle defects before
  production, accelerate local iteration, and turn multi-step tasks into
  reliable one-command tools.
- **Core Lens Distribution:**
  - **Primary (~50%) — Workflow Automation & Asset/Build Pipelines:**
    Single-command scripts replacing manual checklists, automated
    icon/image/font/audio/i18n/schema generation, deterministic bootstrap/doctor
    scripts (`npm run doctor`), and fast pre-commit/pre-push verification gates.
  - **Secondary (~30%) — Internal Debug, Diagnostic & QA Utilities:** Dev-only
    inspector overlays, state snapshot import/export, realistic fixture/seed
    generators, date/time-mocking toggles, and 1-click scenario switchers.
  - **Tertiary (~20%) — Codegen, Guardrails & Release Utilities:** Type-safe
    route/icon/token/API codegen, automated changelog/version-bump/release
    preflight scripts, bundle/asset budget drift checkers, and orphan-asset
    linters.
- **ID Prefixes:** `AUTO-##` (Build/Asset/Release Pipelines), `UTIL-##`
  (Debug/QA/Seed Utilities), `CLI-##` (Codegen/Automation Tools).
- **Guardrail Themes:** Idempotent cross-platform scripts, strict build-time
  stripping of dev utilities from production bundles, canonical command index,
  and CI failure on generated-file drift.
