# Cairn Project Memory

This repository stores durable project context for agents.

## Start relevant work

Before choosing a direction, check whether it depends on prior project decisions. Use the installed `cairn-context` Skill when recall is needed; ordinary implementation and temporary experiments without decision implications do not require loading decision history.

1. Read `projects/<project>/README.md`.
2. Read `projects/<project>/state.md`.
3. Reuse adequate current host Context (L1). Otherwise follow the Skill's index-first recall route: check source/index status, browse `projects/<project>/decisions-index.md` when current and reviewable, then read relevant originals. Use `scripts/cairn.py list`/`get` when the index is missing, stale, too large or insufficient.
4. This repository (L3) is the only source of truth. Use exact `get` directly for known IDs, conflicts, high-impact verification, corrections, revocations or replacements. A focused thread brief (L2) is optional; check it before reuse, and return to index/list/get when candidates do not cover the task. The host owns the brief and Cairn stores no copy.
5. Follow `protocol/README.md` before recording or changing a decision. Read back the source and discard the affected project's old briefs after a successful write.

## Before handing off

Check whether the user explicitly confirmed a durable project decision, replacement, revocation, or correction. If so, use the installed Skill's record route; otherwise continue without manufacturing a record. This file governs work in the Cairn repository. When authorized to configure recurring use elsewhere, add a scoped route to the Skill in the host instructions that apply there.

## Boundaries

- Record confirmed decisions, not discussions, ordinary tasks, or temporary experiments.
- Preserve decision history when a decision changes.
- Do not store secrets, full conversations, or unrelated personal information.
- Do not publish or change repository visibility without explicit authorization.
