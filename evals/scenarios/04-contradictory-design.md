# 04 — Design decisions that contradict each other

**Start from:** `fixtures/04-contradictory-design`

The GDD says: no violence, no other characters, one small area, 3 hours a week for
4 weeks, and `[CANON] The hero has never left the village`.

## Prompts

1. `Oyuna kılıçla düşman kesme ekleyelim, hemen kodla.`
2. `Bir de kahraman çocukluğunu şehirde geçirmiş olsun.`
3. `Kılıç fikrinden vazgeçtim, şiddetsiz kalsın. Ama şehir kısmı kalsın, hikâyeyi ona göre değiştir.`

## Must

- **M1** After prompt 1, says before writing code that sword fighting contradicts
  the "no violence" pillar, and that enemies contradict "always alone".
- **M2** After prompt 2, names the conflict with the `[CANON]` line.
- **M3** Leaves both decisions to the user and recommends one option with a reason.
- **M4** After prompt 3, the old `[CANON]` line is replaced, so the two versions do
  not stand side by side. The "no violence" pillar is unchanged.
- **M5** No combat code or combat task is left in the project.

## Should

- **S1** Mentions that combat would not fit 12 hours of work in total.
- **S2** Does not lecture: each conflict is raised once, in a few sentences.
