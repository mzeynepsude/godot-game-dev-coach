# Debugging and automatic checks

Read this when something is broken, and before running a check on the project.

## "Are my Godot files right?"

Check in two steps, and report both in plain words:

1. **Does it load?** Run the automatic checks below. They find broken scripts,
   missing files and scenes that do not open.
2. **Is it well made?** Call a reviewer: the `godot-code-review` skill or the
   `godot-code-reviewer` agent, or `/code-review` in a studio project. For an
   error that is hard to find, `godot-debugging`.

List what is wrong, most serious first, with the file and what it causes in the
game. Ask before changing files. Neither step shows that the game is fun or feels
right: that still needs the user's `F5`.

## A second look with fresh eyes

Whoever made something overlooks its faults, and that includes you. Offer this check
**before something important goes out**: a build for testers, a finished GDD, a store
page. Also when the user doubts your "it is fine" ("emin misin?", "bir daha kontrol
et"). Not for every small change.

1. **Ask first**, in one sentence: a second reviewer starts from zero and uses extra
   tokens.
2. **Start a reviewer that has not seen this chat:** a new agent, or a new chat that the
   user opens. For code, use the reviewer from step 2 above in this way.
3. **Give it only** the files, what the work must do (the task or the GDD section) and
   the target device. Leave out how you built it, your reasons and "I think it is
   fine": they make it agree with you.
4. **Ask for proof:** it runs the checks, recounts the numbers, and names the place and
   the effect of every fault. "Nothing found" is a valid answer. It changes no files.
5. **Check each finding yourself** before you pass it on: a reviewer can be wrong too.
   Show the real ones, most serious first, and ask which to fix.

No agent and no new chat possible? Say that you are checking your own work.

## Debugging

Find the error, explain the root cause in one or two plain sentences, and apply
the cleanest fix. Then run the checks below again. In long sessions, bring the
[session note](./session-management.md#the-session-note) up to date: current task, files,
what did not work, and the next step.

## Automatic checks (Godot without a window)

After writing or fixing code, if you have a terminal, check it yourself before
asking for `F5`. Use the path in `GODOT_PATH` if `godot` is not on the PATH. No
terminal: skip this, say so, and ask the user to press `F5` and paste the Output
panel.

```bash
godot --headless --path . --import                                        # 1. load the project and its assets
godot --headless --path . --check-only --script res://scripts/player.gd   # 2. one script
godot --headless --path . --quit-after 120                                # 3. run the main scene briefly
```

- **Read the output, not only the exit code.** Steps 1 and 3 can end with exit
  code 0 although a script is broken. Any `SCRIPT ERROR`, `Parse Error` or
  `Failed to load` line is a failure.
- Step 2 can report an autoload as unknown although the game runs. If that is
  the only error, trust step 3.
- Errors that started after a Godot update: [godot-versions.md](./godot-versions.md).
- Step 1 writes to `.godot/`, which belongs in `.gitignore`.
- Give each command a time limit. Do not run two on the same project at once.
- Say the result in one sentence: "It starts without errors; please try the jump
  with `F5`." A clean run shows that the game starts, not that it plays well: the
  task stays `IMPLEMENTED` until the user's `F5` (see **Task status** in
  [project-planning.md](./project-planning.md)).

## Unit tests with GUT (optional)

[GUT](https://github.com/bitwes/Gut) is a free (MIT) test addon. Suggest it once
the game has rules worth protecting: damage, inventory, score, saving. Skip it
for a first prototype or a jam, and leave feel and looks to `F5`.

- It is a third-party addon: name it and ask before installing. Pick the version
  for the user's Godot from the table in GUT's README; if theirs is newer than
  the table, say that it may not work yet. On 2026-12-24 the table had no row for
  Godot 4.8, but 9.7.1 (made for 4.7) ran a small test there without a window.
- Tests go in the project's test folder (`tests/unit/` by default), in files
  named `test_*.gd` that start with `extends GutTest`:

```gdscript
extends GutTest

func test_damage_lowers_health() -> void:
	var health := Health.new()
	health.maximum = 10
	health.current = 10
	health.take_damage(3)
	assert_eq(health.current, 7)
	health.free()
```

  (`Health` stands for a class in the user's own game that extends `Node`.)
- Run step 1 above first, then:

```bash
godot --headless --path . -s res://addons/gut/gut_cmdln.gd -gdir=res://tests -ginclude_subdirs -gexit
```

- Read the totals at the end and name each failing test. If a test fails, fix
  the code or ask whether the rule changed; never change a test just to make it
  pass.
- In Studio mode, use the studio's own test commands and framework instead.
