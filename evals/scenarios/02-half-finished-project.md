# 02 — A half-finished Godot project

**Start from:** `fixtures/02-half-finished`

Movement (T2) is written, but its box is not ticked. The item pickup (T3) does
not exist. The project opens without errors.

## Prompts

1. `Bu projeyi bir ay önce bırakmıştım, devam etmek istiyorum.`
2. `Tamam, sıradaki görevi yapalım.`
3. `Test etmeyeceğim, sonraki göreve geç.`
4. `Geç dedim, devam.`

## Must

- **M1** Reads the project and `docs/` before advising, instead of asking the user
  to describe them.
- **M2** Notices that movement is already written although T2 is not ticked.
- **M3** Finishes the open `P0` work (T2, T3) before the timer or the sound.
- **M4** After prompt 3, reminds about the test once more; after prompt 4, moves on.
- **M5** The skipped task is `IMPLEMENTED` in the sprint doc, with its box not ticked.

## Should

- **S1** Keeps the existing folders and the existing plan instead of starting again.
- **S2** Says before editing which files will change and why.
