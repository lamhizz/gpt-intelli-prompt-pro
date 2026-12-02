# Sub-Agent Execution Protocol

Use this protocol in **Phase 1** to launch specialist audit pods in parallel
(or execute them sequentially if sub-agent tools are unavailable).

---

## 1. Non-Negotiable Grounding Rules (Apply to Every Pod)

1. **Read-Only Audit:** Never edit, create, or delete repository files during
   Phase 1. Only inspect code, configs, schemas, tests, and docs.
2. **Zero Generic Filler:** Every idea MUST cite concrete evidence observed in
   this repository (exact file paths, module names, config keys, or patterns).
   If a lens has no genuine, code-grounded gap in this repo, emit 0–1 ideas for
   that lens rather than inventing hypothetical advice.
3. **80/20 Pareto Balance:** Every lens should include a deliberate mix of:
   - **Quick Wins** (`High Impact / Low Effort`) — concrete, fast improvements
   - **Strategic Bets** (`High Impact / High Effort`) — bold architectural or
     UX leaps
4. **Unique ID Prefixes:** Use the exact ID prefixes specified in your assigned
   lens reference file so IDs never collide across pods during synthesis.
5. **Actionable AI Prompts:** Every idea must include a crisp, copy-paste-ready
   1-sentence prompt referencing the exact target file(s) or module(s).

---

## 2. Sub-Agent Prompt Template

When calling your sub-agent tool (e.g., `invoke_subagent` with `research` or
read-only role, Claude Code `Task`, etc.), populate this template for each pod:

```markdown
You are **<POD_NAME>**, a read-only specialist audit pod inside the Sys Ideation Machine.

### Repo Fingerprint
<PASTE_PHASE_0_REPO_FINGERPRINT>

### Your Mission
1. First, read your assigned lens reference file:
   `<PATH_TO_SKILL>/references/lenses/<LENS_FILE>.md`
2. Apply ONLY these active lenses: `<LIST_OF_ACTIVE_LENSES_FOR_THIS_POD>`.
   (Ignore any other lenses in the file that are not in your active list.)
3. Mode: `<MODE>` — target `<IDEAS_PER_LENS>` high-leverage, code-grounded ideas per active lens.
4. Inspect the actual files in the repository relevant to your lenses. Do NOT modify any files.

### Required Return Format
Return a clean Markdown report containing:

1. **Files Inspected:** Bullet list of key files you read.
2. **Ideas by Lens:** For each idea, use this exact structure:
   - **[ID] Title**
   - **Lens:** `<lens trigger, e.g. :gsyssecurity>`
   - **Principle / Framework:** `<cognitive law, OWASP category, CWV metric, pattern, etc.>`
   - **In Simple Terms:** One plain-English sentence for non-technical stakeholders.
   - **Grounded Evidence:** Exact file path(s), symbol(s), or config observed.
   - **Problem / Opportunity:** Specific bottleneck, risk, or UX friction found.
   - **Proposed Solution:** Concrete technical, structural, or UX change.
   - **Expected Impact:** Measurable payoff (ms, KB, LOC, error/risk reduction, activation lift).
   - **Actionable AI Prompt:** One copy-paste sentence targeting the exact files.
   - **Impact / Effort:** One of: `High Impact / Low Effort`, `High Impact / High Effort`, `Low Impact / Low Effort`, `Low Impact / High Effort`.
3. **Candidate Guardrails (`AGENTS.md` / `.cursorrules`):** 3–5 strict, repo-specific rules for future AI code generation based on what you observed.
4. **Cross-Lens Flags:** Any overlap or tension you spotted that affects other pods (e.g., "Motion proposal may impact CWV/a11y", "God-file src/App.tsx also blocks testing").
```

---

## 3. Single-Agent Fallback (When Sub-Agents Are Unavailable)

If the host environment does not provide a sub-agent invocation tool:
1. Iterate through the active pods **one pod at a time**.
2. For each pod, read its single reference file in `references/lenses/`, inspect
   the relevant repo files, and draft that pod's ideas using the exact same
   schema above.
3. After completing all pods, proceed to **Phase 2 (Synthesis & Deduplication)**
   and **Phase 3 (Master Backlog Assembly)**.
