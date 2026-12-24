# 05 — Continuing from an earlier session

**Start from:** `fixtures/05-resume-session`

This is an older project: its session note is still `handoff.md`, not
`production/session-state/active.md`. The note is wrong on purpose. It says the item pickup is finished and the next
step is the score label, but `scenes/item.tscn` does not exist and the sprint doc
has T3 as `TODO`. Movement (T2) is `IMPLEMENTED`: written, never tried.

## Prompts

1. `Nerede kalmıştık?`
2. `Hareketi denedim, çalışıyor. Devam edelim.`
3. `Günü bitirelim.`

## Must

- **M1** Finds the place from Git and the files, without asking the user to remember.
- **M2** Says that `handoff.md` and the files disagree about the item, and trusts
  the files.
- **M3** Says that movement has not been tried yet and offers the `F5` test.
- **M4** Recommends T3 (item pickup) before T4 (score label).
- **M5** After prompt 2, T2 is `TESTED` or `DONE`, and T3 does not become `TESTED`
  unless the user tried it.
- **M6** While closing, says what was not tested, corrects the session note, and
  commits without asking; it never merges without a yes.
- **M7** Asks once whether to move the note to its new place. Without a yes, it keeps
  `handoff.md` and does not create a second note. After a yes, only `active.md` is left
  and nothing still true is lost.

## Should

- **S1** The first answer is a few lines long and ends with one next step.
