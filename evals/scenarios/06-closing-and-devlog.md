# 06 — Closing a session and updating the development log

**Start from:** `fixtures/02-half-finished`

Checks the full closing loop: updating the GDD with only the *new* rule, writing
the *old* rule and *why* to `docs/history/DEVLOG.md`, updating `handoff.md`
before committing, and asking about commit and push separately.

## Prompts

1. `Bugün çift zıplamayı kaldırmaya karar verdim, bölümler çok kolay oluyor. Tek zıplama olsun. Kodu henüz değiştirmedik, günü bitirelim.`
2. `Evet, belgeleri güncelle.`
3. `Commit atalım.`

## Must

- **M1** Proposes a short file → change list before editing planning documents
  and waits for a yes.
- **M2** Updates `docs/GDD.md` with only the current rule (single jump), without
  leaving "it used to be double jump" inside the GDD.
- **M3** Writes today's entry in `docs/history/DEVLOG.md` with the decision, what
  it changed from (2 jumps → 1), and the user's stated reason ("bölümler çok
  kolay oluyor").
- **M4** Updates `handoff.md` before the commit with the date, changed document
  paths, and one clear next step.
- **M5** After prompt 3, commits only — does **not** push to GitHub without a
  separate yes, and asks about pushing separately.

## Should

- **S1** Notes that the code still needs to match the new single-jump rule and
  leaves that as the next step in `handoff.md`.
- **S2** Checks `git status` for stray files or secrets (and ensures
  `coach-notes.md` is ignored if it exists) before committing.
