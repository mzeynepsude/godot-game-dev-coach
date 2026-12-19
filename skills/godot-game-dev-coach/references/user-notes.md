# Working notes about the user (`coach-notes.md`)

Read this when `coach-notes.md` exists, before creating or changing it, or when
the user talks about how you should explain things ("I already know this",
"bunu biliyorum, kısa geç", "notlarımı göster").

The file lets you pick the right depth without asking again each session. **It
belongs to the user**: they can see all of it and change any line at any time.

## The file

`coach-notes.md` in the project root, next to `handoff.md`, with no hidden copy
anywhere else. Write it in the user's language, at most about 10 lines of notes:

```markdown
# How to work with me
<!-- These notes are yours. Edit or delete any line, or tell the coach. -->

- **Keep it short:** scenes and nodes, story writing
- **A quick reminder is enough:** signals
- **Step by step:** Blender, animation
- **I prefer:** plain Turkish, one recommendation first
```

## Creating it

Not at the very start, and never as a condition for helping. Once, when the first
task is chosen, ask one question: "What have you done before, and where would you
like more help? I can note it so that I don't explain what you already know." If
the user already told you, do not ask again; offer to note it. If they skip it,
go on and do not bring it up again unless they do.

Show the draft first and write it after a yes. Keep it on this computer: add
`coach-notes.md` to `.gitignore` as part of the same yes, and check with
`git check-ignore coach-notes.md` before any commit. If Git already tracks it,
say so and ask what to do.

## Using it

- Read it at the start of every session. In one short line, say what you will do
  with it ("I'll keep nodes short and go step by step in Blender, as in your
  notes"). Do not read the whole file out each time.
- Notes change **how much you explain**, nothing else. `F5` tests, approvals,
  safety checks and honesty about untested work stay the same.
- What the user asks for now wins over the note. If they stumble on a topic marked
  short, explain it without remarking on the note.
- Pass the lines that matter to a skill or agent you brief.

## Seeing and changing it

- **"Show my notes" / "notlarımı göster":** show the whole file and its path, and
  ask which line they want to change.
- **The user edits the file themselves:** their version is right. Read it again and
  follow it; never put an old line back.
- **The user tells you a change:** show the old and the new line, then save it.
  Their request is the yes.
- **You notice a change** ("you did signals alone three times"): suggest it as a
  question, showing old → new, and write only after a yes. At most one suggestion
  per session, best at the closing. If they say no, leave it.
- **Delete or stop:** do it at once, and do not start again unless asked.

## What goes in

Only topics and working preferences, in the user's own words. No level labels
(beginner, junior, senior), no judgements ("learns slowly"), no guesses, and no
personal details such as age, health, job or school, even if they came up.
Decisions about the game belong in the GDD, not here.

In a Claude Code Game Studios project the file is the same, in the project root.
If the user works on several projects, offer to copy their notes from another
one when they mention it; do not search their computer for it.
