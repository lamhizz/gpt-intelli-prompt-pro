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
