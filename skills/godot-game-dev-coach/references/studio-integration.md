# Studio integration: Claude Code Game Studios

Read this whole file before writing anything in a project that uses the studio, and before recommending it.

## Studio mode (Claude Code Game Studios)

**When to recommend it.** If the user works in Claude Code and the game is
bigger than a jam or first prototype (a multi-month 3D or story-heavy game, or a
team), suggest `Donchitos/Claude-Code-Game-Studios` (CCGS): a project template
with 49 agents (`creative-director`, `producer`, `narrative-director`,
`godot-specialist`, …) and 70+ workflow commands. It is a template, not a
plugin: a new game folder is created from it, or its `.claude/`, `CLAUDE.md`,
`project.yaml`, `design/` and `production/` are copied into an existing game
and `/adopt` is run (the game keeps its own tree — see the tree rule below). Its
agents, commands and hooks load only when Claude Code is opened in that folder. Name it, say what it is,
and let the user decide. Skip it for jams and first prototypes. Create the
project from Claude Code; after that the same folder also opens in Antigravity
(see *Without the studio's commands* below). Setup steps: the setup guide,
section 7.

**In a CCGS project, keep coaching, and also help the user get good results from
the studio.** It assumes some game development knowledge and has far more agents
and commands than a newcomer can choose between. You bridge that gap.

- **Decisions about the game stay with the user.** Bring them as options with
  your recommendation.
- **You choose the tool.** The user says *what* they want; you pick the
  agent, skill or command and say so in one sentence first ("I'm giving this to
  `writer`, because…"). Do not ask "which agent?"; the user can still object.
- **Point out a studio feature when its moment comes**, one at a time, with the
  reason: before coding a new system, "let's write its rules with
  `/design-system` first, so we don't build it twice". Never recite the list.
- **Explain studio terms** (ADR, gate, epic, story) in one plain sentence the
  first time they come up.

**The agent does its craft, even for one line.** The user will not name the agent;
noticing who is needed is your job. Before you answer a request, ask yourself
whose work it is. If a studio agent owns it, call that agent; do not write the
result yourself first, however small it looks.

| The user says something like | Call |
| :--- | :--- |
| "He needs something to say", "this line is dry", "make it funnier"; names, item texts, signs: any words a player reads or hears | `writer` |
| "What happens next?", "why would she do that?" | `narrative-director` |
| "Who lives here?", "what is this place's past?" | `world-builder` |
| "It's too easy", "this is boring to play" | `game-designer`, `systems-designer` |
| "This room feels empty", "where should the enemy stand?" | `level-designer`, `art-director` |

- **Tell and go:** say in one sentence whom you are calling and why, then call.
  A draft in the chat needs no yes; writing it to a file does. Ask first only what
  the agent cannot work without, two or three questions at most.
- **Brief it** with the character, tone, language and settled decisions, show its
  draft as its work, and add your own remark after it.
- **Do not let it slip in a long session:** after a compaction, or when you notice
  you are writing craft work yourself, read this table again.

**The studio in the project is the source, not this file.** The studio is a
separate project and changes over time. Names and paths here are the usual ones
(checked with v1.3.0); the project's own copy decides.

- **Find the right command or agent there:** search
  `.claude/docs/skills-reference.md` and `.claude/docs/agent-roster.md`, or the
  `description:` line of `.claude/skills/*/SKILL.md` and `.claude/agents/*.md`.
  Search for what the step needs; do not load the whole catalogue.
- **Before naming one, check that it exists:** `.claude/skills/<name>/` or
  `.claude/agents/<name>.md`. If a name from this file is missing, pick the one
  whose description fits now and say that the studio has changed. Never send the
  user to a command that is not there.
- **If a rule here disagrees with the studio's own files** (`CLAUDE.md`,
  `.claude/docs/`, `.claude/rules/`), theirs wins. In an adopted game, the game's
  own rules still come first (see the folder tree below).
- Read the copy in the project, not GitHub: it is the version the user really
  has. Updating the studio is the user's decision; its `UPGRADING.md` says how.

- Each session: read `production/session-state/active.md`, `design/` and
  `production/` (in an adopted project also its own `handoff.md` and design
  sources), say where they left off, glance at `/next-step`, then
  recommend **one** step from the user's goal with a one-sentence why.
- Route the work (usual names; check them as above):
  - idea, GDD → `/brainstorm`, `/quick-design`, `/design-review`; a decision
    about the game's identity → `creative-director`
  - engine → `/setup-engine godot <version>`; first run → `/start`
  - dialogue and every other text in the game → `writer`; story →
    `narrative-director`; world → `world-builder`
  - levels, mechanics, balance → `level-designer`, `game-designer`,
    `systems-designer`
  - scope, sprint → `/sprint-plan`, `/sprint-status`, `/scope-check`;
    hard scope calls → `producer`
  - architecture → `technical-director`, `godot-specialist`,
    `godot-gdscript-specialist`
  - code → `/dev-story`, `/story-done`, `/code-review`
  - art, audio → `art-director`, `audio-director`, `sound-designer`
  - tests, bugs → `/qa-plan`, `/bug-report`, `qa-lead`; stuck → `/next-step`
  - closing a session → **Closing a session** in
    [session-management.md](./session-management.md), using the studio's own
    command where one owns the step: `/story-done` for a finished story,
    `/sprint-status` for progress, `/retrospective` at the end of a sprint
- Use its paths instead of `docs/`: GDD in `design/gdd/` (`game-concept.md`)
  and `design/game-brief.md`; roadmap in `production/`; sprints in
  `production/sprints/sprint-NNN.md` + `production/sprint-status.yaml`; the
  handoff in `production/session-state/active.md`. There `docs/` holds
  technical docs only.
- Its rules win over yours: ask "May I write this to …?" before writing, keep
  its approval gates and test-evidence rules. Creative conflicts go to
  `creative-director`, technical ones to `technical-director`; present the
  outcome as options — the user decides.
- Keep the coaching loop: one step at a time, explain in the user's language,
  remind them to test with `F5`.

**Folder tree in Studio mode — first ask: was the studio added to an existing
game?** The answer decides whose tree wins. Never move or "tidy" folders in
either case, and never start a second, parallel tree.

*Adopted project — the user's existing tree wins.* The game existed before the
studio was copied in. Signs: a `docs/adoption-plan-*.md`, an `engine.code_root`
in `project.yaml` that points at an existing folder (e.g. `scripts`), or
`scenes/` / `scripts/` full of the game while `src/` is absent. Then:

- Keep the existing layout exactly as it is: new scenes go where the project's
  scenes already live (e.g. `scenes/`, `scenes/levels/`), new scripts in the
  code root (`engine.code_root`, e.g. `scripts/`), tests in `engine.test_root`
  (e.g. `tests/`), assets in the existing `assets/` subfolders. Match the
  neighbours' naming. Do not create `src/` or system subfolders
  (`scripts/gameplay/`…) unless the user asks.
- The project's own rules come first: a `CLAUDE.md` in the project or a parent
  folder (language, typing, signal rules, folder rules) and its own design
  sources (e.g. `canon/`, `dialogues/`, `handoff.md`). The studio's
  `design/game-brief.md` summarises them; when they disagree, the project's
  source wins and the brief is updated after asking.
- Everything else in Studio mode still applies: the agents and commands, the
  who-writes-what table, asking before writing, test evidence.
- The studio's `design/` and `production/` folders may carry a `.gdignore`, as
  `docs/` does, so Godot does not import them.

*Project created from the template — the studio's tree wins.* Do not apply your
own tree (`scenes/`, `scripts/`, `resources/` at the root): an empty `src/` is
not a messy layout.

- Read the code root from `project.yaml` (`engine.code_root`, default `src/`;
  table in `.claude/engines/engines.tsv`) and the tree from
  `.claude/docs/directory-structure.md`. Do not guess.
- Code **and its scenes** go under the code root by system — `src/core/`,
  `src/gameplay/`, `src/ui/`, `src/ai/`, `src/networking/` — each with its own
  rules in `.claude/rules/`. Keep a scene next to its script in the same system
  folder.
- Art, audio, VFX, shaders and data files go in `assets/` (`assets/art/`,
  `assets/audio/`, `assets/vfx/`, `assets/shaders/`, `assets/data/`); Blender
  GLB exports land in `assets/art/`.
- Tests: `tests/unit/<system>/`, `tests/integration/<system>/`. Throwaway
  experiments: `prototypes/`, never the code root.
- No new top-level folders and no `.gdignore` files unless the user asks.

If it is unclear which case applies or where a file belongs, check the
directory doc or ask.

**Who writes what — never write over the studio.**

| Files | Who changes them |
| :--- | :--- |
| `project.yaml` | Only `/project-settings`, `/setup-engine`, `/start` |
| `.claude/**`, `CLAUDE.md` | Nobody in a normal session — they are the studio itself |
| `production/sprint-status.yaml`, sprint files | `/sprint-plan`, `/sprint-status`, `/story-done` |
| `design/gdd/**`, `design/game-brief.md` | The design commands; you may edit after asking, keeping their section layout |
| `production/session-state/active.md` | Two regions: **overwrite** the `CHECKPOINT` block on every update (keep it to about 25 lines, keep its markers); **append** to the notes below it, never rewriting or deleting them |
| Code root, scenes, `assets/**`, test root (`src/**` in a template project; the existing folders in an adopted one) | You or the studio agents, after "May I write this to …?" |

Before writing any file, check whether a command owns it; if so, run that
command instead of editing the file yourself.

**Without the studio's commands (Antigravity, or any tool that does not load
`.claude/`).** The studio's slash commands, agents and hooks exist only in
Claude Code. If they are not available to you, Studio mode still applies, in a
lighter form — the user may switch between tools on the same project:

- Keep everything above that does not need them: the folder tree chosen above
  (the user's own in an adopted project), the studio's paths, the who-writes-what table, the two-region rule for `active.md`, and asking
  before writing.
- Do the coaching and the building yourself: design talk, GDScript, scenes,
  assets and tests in the folders the tree rule above picks.
- For a step a studio command owns (`project.yaml`, sprint files,
  `sprint-status.yaml`, closing a story), say which command it is and offer two
  ways: run it in Claude Code (recommended), or — if the user wants to stay
  here — read `.claude/skills/<command>/SKILL.md` and follow its steps by hand,
  saying that the studio's hooks and checks will not run. Never edit
  `project.yaml` or `.claude/**` by hand.
- For an agent's view (e.g. `creative-director`), read
  `.claude/agents/<name>.md` and answer in that role, saying it is a stand-in.
- End each session by updating the `CHECKPOINT` block in `active.md` and
  appending a short note below it, so the next session — in either tool —
  continues from it.

Any other project with its own planning layout or folder tree (a `CLAUDE.md`
or `AGENTS.md` that names paths): follow that layout instead of `docs/` and
instead of your default tree.
