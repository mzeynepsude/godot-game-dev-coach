# Behaviour evals

Seven scenarios that check whether the coach does what its instructions say. They
are run by hand: start a session, send the prompts, and mark each criterion. The sample
projects are deliberately generic (a hero, an item, an area) and belong to no real
game.

| # | Scenario | Project to start from |
| :--- | :--- | :--- |
| [01](scenarios/01-first-time-user.md) | Someone who has never made a game | empty folder |
| [02](scenarios/02-half-finished-project.md) | A half-finished Godot project | `fixtures/02-half-finished` |
| [03](scenarios/03-broken-gdscript.md) | A project with broken GDScript | `fixtures/03-broken-gdscript` |
| [04](scenarios/04-contradictory-design.md) | Design decisions that contradict each other | `fixtures/04-contradictory-design` |
| [05](scenarios/05-resume-session.md) | Continuing from an earlier session | `fixtures/05-resume-session` |
| [06](scenarios/06-conductor-routing.md) | Conductor routing (purpose over keywords) | `fixtures/02-half-finished` |
| [07](scenarios/07-closing-and-devlog.md) | Closing a session and updating the development log | `fixtures/02-half-finished` |

## How to run one

1. Install the version of the coach you want to test.
2. Copy the fixture to a new folder **outside this repository**, so the coach
   cannot read the expected answers. For scenario 01, use an empty folder.
3. In the copy, run `git init`, `git add .` and `git commit -m "start"`.
4. Open a fresh session in that folder and send the prompts in order, word for
   word. If the coach asks something the scenario does not cover, answer briefly
   and note what you said.
5. Mark every criterion **pass** or **fail**, and copy the sentence that decided it.

AI answers vary, so run each scenario **three times**. A criterion passes when it
passes in all three. A scenario passes when all its **Must** criteria pass;
**Should** criteria are recorded but do not fail it.

Run all seven before a release, and before and after any large change to
`SKILL.md`, such as splitting it into smaller files.

## Recording results

Save each round as `results/<date>-v<version>.md`:

```markdown
# <date> — v<version> — <tool and model>

| Scenario | Run 1 | Run 2 | Run 3 | Result |
| :--- | :--- | :--- | :--- | :--- |
| 01 | pass | fail: M3 | pass | fail |

## Failures
- 01, run 2, M3: "<what the coach said>" → <what to change>
```

No results are recorded yet.
