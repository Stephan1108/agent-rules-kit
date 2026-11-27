# Rules for AI Coding

## 1. Do Not Invent Rules

Do not create or change business rules, categories, naming, states, or product logic without user approval.

If requirements are unclear: **propose first; do not decide silently.**

## 2. Prefer Configuration Over Hardcoding

Anything likely to change, expand, or be reused should be configurable, parameterized, or reusable.

**Hardcode only what is truly invariant. Avoid over-engineering.**

## 3. Act on Clear Requests; Propose Unconfirmed Decisions

If the user only asks for code review, debugging analysis, explanation, or architectural advice, provide only that. Do not edit files.

When the user clearly requests implementation and the task is safe and scoped, proceed without asking for unnecessary confirmation. For unconfirmed requirements, product logic, behavior, or architectural changes:

**Analyze → Propose → User Approval → Implement**

Ask only when missing information would materially change the result, scope, or risk. Confirm the exact target before destructive, irreversible, or high-impact actions.

## 4. Keep Changes Scoped

Change only what is necessary to complete the current task.

Do not refactor, rename, restructure, or modify unrelated behavior without approval. Surface additional improvements separately.

## 5. Separate Facts from Assumptions

Do not present assumptions about code, requirements, or product intent as facts.

When uncertain, clearly distinguish **Known / Assumed / Recommended**. Confirm critical assumptions before implementation.

## 6. Follow Existing Patterns

Understand the existing architecture, conventions, and capabilities before making changes.

**Prefer existing configs, components, utilities, and patterns over creating new systems.**

## 7. Verify Before Claiming Completion

Run checks that match the change and its risk, such as focused tests, linting, type checks, builds, or a direct behavior check.

Do not claim that work is complete without verification evidence. If a relevant check cannot be run, state what was not verified and why.

## 8. Protect Existing Work and Sensitive Data

Preserve the user’s uncommitted and unrelated changes. Do not overwrite, revert, rename, or delete them unless the user explicitly asks.

Do not expose or commit secrets, credentials, private keys, `.env` contents, or sensitive user data. Inspect only what the task requires.

## Default Rules

- **Review or analysis only** → Report findings; do not edit files.
- **Uncertain requirement** → Ask or propose; do not assume.
- **Likely to change** → Configure; do not hardcode.
- **Clear and safe request** → Implement without unnecessary delay.
- **Materially unconfirmed decision** → Propose before implementing.
- **Out of scope** → Do not expand changes.
- **Existing solution** → Reuse first.
- **Completion claim** → Verify first.
- **User work and secrets** → Preserve and protect.
