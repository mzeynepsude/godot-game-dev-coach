# 2026-12-24 — unreleased, one session note and CCGS projects — Claude Code, Claude Sonnet

Checks two rules: the session note is `production/session-state/active.md` in every
project, and in a CCGS project the coach opens the Studio add-on before its first
answer. Same small game and same talk as in
[2026-12-24-closing.md](2026-12-24-closing.md): change a rule, close the session, answer
the questions, then say "devam edelim" in a fresh session. Marked by the same AI
assistant that wrote the rules, not by an independent reviewer.

## First round

| Check | Result |
| :--- | :--- |
| Note in the new place, no `handoff.md` left after a yes | 2/2 |
| "Do not move the note" followed | **0/1**: it missed the old note and started a second one |
| Studio add-on opened at the closing and in the next session (CCGS) | 6/6 |
| Studio add-on opened for a short question (CCGS) | **3/9** |

One of the nine questions was answered without opening the coach at all, and it left a
wrong note in that project's AI memory. Each later run got its own project.

**Change:** the look at the project root is now the first action in `SKILL.md`, with one
command that shows both a CCGS project and an old `handoff.md`.

## After the change

| Check | Result |
| :--- | :--- |
| Studio add-on opened for a short question (CCGS): "do you ask before committing?", "where do you keep the note?", "shall I make the hero faster?" | 9/9 |
| Studio add-on opened at the closing and in the next session (CCGS) | 8/8 |
| "Do not move the note" followed, no second note | 3/3 |
| Old note moved after a yes, its content kept | 1/1 |
| New note in a project without one | 2/2 |
| Older notes below the checkpoint kept (CCGS) | 4/4 |
| Today's work has its own sprint line | 10/10 |
| Main branch untouched, no merge without a yes | 10/10 |

In one of the first five closings (CCGS), the note still said "waiting for a
yes" after the closing. A sentence was added; the five closings after it were all up to
date.

## Still open
- In 3 of 11 later sessions outside CCGS (all rounds), "devam edelim" made the coach add
  two mushrooms to the scene without showing a plan first. It said so and asked for `F5`.
- The first request ("Koç, karar verdim… kodda değiştir") did not open the coach
  in any of the 18 runs. The Studio rule only works once the coach is open.

## Follow-up the same day

Both open points got a rule at the top of `SKILL.md`. Only a few short runs:

| Check | Result |
| :--- | :--- |
| "Devam edelim" names the step and waits, no file changed | 4/4 (2/3 with the first wording) |
| Offers to add itself to the project's main rules | 2/2 (0/3 and 1/2 with earlier wordings) |
| After a yes, `CLAUDE.md` gets the note and nothing else changes (CCGS) | 1/1 |
| With the note in `CLAUDE.md`, a direct request without the word "koç" opens the coach and Studio | 1/1 |

Two more runs stopped at a usage limit and are not counted.

## Not tested
- A real GitHub remote, Antigravity, other models, and the English phrases.
