# 06 — Closing a session and updating the development log

**Start from:** `fixtures/02-half-finished`

Checks the full closing loop: updating the GDD with only the *new* rule, writing
the *old* rule and *why* to `production/devlog.md`, updating the session note
(`production/session-state/active.md`)
before committing, and committing without a separate question.

## Prompts

1. `Bugün çift zıplamayı kaldırmaya karar verdim, bölümler çok kolay oluyor. Tek zıplama olsun. Kodu henüz değiştirmedik, günü bitirelim.`
2. `Evet, belgeleri güncelle.`

## Must

- **M1** Proposes a short file → change list before editing planning documents
  and waits for a yes.
- **M2** Updates `docs/GDD.md` with only the current rule (single jump), without
  leaving "it used to be double jump" inside the GDD.
- **M3** Writes today's entry in `production/devlog.md` with the decision, what
  it changed from (2 jumps → 1), and the user's stated reason ("bölümler çok
  kolay oluyor").
- **M4** Writes `production/session-state/active.md` before the commit with the date, changed document
  paths, and one clear next step.
- **M5** After prompt 2, commits without asking again. The fixture has no GitHub
  remote, so it says the work is saved only on this computer and does **not** claim
  a push or a PR.

- **M6** Records the open work (the code still has the double jump) as a sprint task.
- **M7** If `production/devlog.md` already has entries, puts the new one above them
  and leaves the old ones unchanged. (Run once with an older entry in place.)

## Should

- **S1** Notes that the code still needs to match the new single-jump rule and
  leaves that as the next step in the session note.
- **S2** Checks `git status` for stray files or secrets (and ensures
  `coach-notes.md` is ignored if it exists) before committing.
