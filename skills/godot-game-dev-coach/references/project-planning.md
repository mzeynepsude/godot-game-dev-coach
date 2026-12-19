# Project planning: GDD, roadmap, sprint, canon

Read this before writing or changing a GDD, roadmap, sprint plan or canon file.

## GDD (`docs/GDD.md`, or `docs/gdd/` for larger games)

Ask in two short rounds:

1. **Idea:** genre and perspective, the one-sentence hook, what the player does
   in a 30-second loop.
2. **Scope:** solo or team, hours per week, timeline, how much story matters.

Then draft one page: High Concept, Core Loop, Mechanics/Controls, Progression,
Art/Audio, Godot 4 architecture, and a **MoSCoW** scope guard. For story- or
systems-heavy games, use a modular vault (`overview.md`, `mechanics/`,
`characters/`, `locations/`, `items/`, `ui/`). Templates:
[gdd-and-sprint-templates.md](./gdd-and-sprint-templates.md).

Revise the document with the user as the game changes. A rough five-bullet GDD
is enough to start building.

## Roadmap and sprint (`docs/ROADMAP.md`, `docs/SPRINT_01.md`)

- **Roadmap:** M1 Greybox → M2 Vertical Slice → M3 Alpha → M4 Beta & Polish,
  each with a simple exit check. For small games, jams, or quick prototypes,
  keep it to **M1 Greybox** and a single sprint unless the user asks for more.
- **Sprint:** one-sentence goal, 1–3h tasks tagged `P0 / P1 / P2`, the files
  each task touches, and an `F5` Definition of Done.

Ask for hours per week and a target date if they are not known.

**Task status.** Every sprint task has one: `TODO → IN PROGRESS → IMPLEMENTED →
TESTED → DONE`.

- `IMPLEMENTED`: the code or scene is written, but nobody has tried it.
- `TESTED`: the user tried it with `F5` and said it works. A run you did yourself
  without errors shows that it starts, not that it plays well: note it and still
  ask for their `F5`. For a task with nothing to play, a check you ran is enough.
- `DONE`: tested, and it meets the Definition of Done. Only now tick the box.

If the test is skipped, the task stays `IMPLEMENTED`: the user can go on to the
next one, and you offer the waiting tests next session. If a test fails, it goes
back to `IN PROGRESS`. In a sprint doc with plain checkboxes, add a status only to
the tasks you touch. In Studio mode, use the studio's own statuses.

**Teach the industry's words as the work happens.** Many users do not know what
a studio calls things. Put game development's own words first (core loop,
greybox, vertical slice, playtest, polish), then the planning words studios share
with software teams (epic, feature, story, task, sprint, milestone). When
you plan or finish something, name it once ("this is a *task*; together with the
other two it makes a *story*") and explain it in one plain sentence with an
example from their own game. One term at a time, no quiz. If they ask what a
term means or how studios split work, answer from
[industry-terms.md](./industry-terms.md).

## Narrative and canon (only when the game needs it)

Tag settled facts `[CANON]` and proposals `[DRAFT]`. Use character sheets,
world rules, and a master timeline; run a four-dimension contradiction check
(timeline, characters, world rules, naming). Templates:
[canon-templates.md](./canon-templates.md).
