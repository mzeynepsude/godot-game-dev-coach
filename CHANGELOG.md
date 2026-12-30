# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- **The coach's map leads straight to the Studio add-on** when a 3D scene looks too plain or
  a 3D character moves stiffly. It also says that an add-on's map is added to the coach's
  own map and does not replace it.
- The setup guide says "may be paid" next to the tools that can cost money.

### Added
- **A second look with fresh eyes:** before a build, GDD or store page goes out, the coach
  offers a reviewer that has not seen the chat, and checks its findings. In `debugging.md`.
  Idea from a video by [@grafikburak](https://www.instagram.com/grafikburak/).
- **Four more visual terms:** procedural texture, emissive, reflection and volumetric fog, in
  `industry-terms.md` and the visual terms guide (now 16 terms, text and PDF, new file names).
  Checked with the Godot 4.8 docs. Inspired by videos by
  [@dablabs.ai](https://www.instagram.com/dablabs.ai/).

## [2.2.0] - 2026-12-29

### Added
- **Visual terms guide:** twelve terms from displacement to color grading, with what each
  does, when it is needed and where it is in Godot 4.8. Turkish and English, text and PDF,
  in `docs/egitim/4-gorsellik/`. The coach has the short version in `industry-terms.md` and
  uses it when a term comes up or the game looks too plain. Inspired by a video by
  [@cizirt](https://www.instagram.com/cizirt/).

### Fixed
- **Upgrading an old project:** the coach now explains the new `.uid` files and has them
  committed, and checks that `project.godot` really names the new version. A trial with a
  Godot 4.3 project showed both gaps.

## [2.1.1] - 2026-12-24

### Added
- **Playtest notes:** when others have played the game, the coach saves what happened, the
  findings and the decision in `production/qa/playtests/playtest-<date>.md`, without
  names, and compares with the latest note before the next test.

## [2.1.0] - 2026-12-24

### Added
- **Godot 4.8:** `references/godot-versions.md` tells the coach how to find the project's
  Godot version, how to upgrade a project safely, and what 4.8 changed. Checked with
  Godot 4.8 stable and the official upgrade guide.

### Changed
- The coach writes code for the version in `project.godot` and asks before upgrading.
- The setup guide and the student guides (text and PDF) use the name Asset Store
  (AssetLib before Godot 4.7).
- The eval sample projects are now Godot 4.8 projects.

## [2.0.0] - 2026-12-24

### Changed
- **Core + Add-on (DLC) split:** Slimmed `godot-game-dev-coach` down to the lightweight core coach so first-time users install only what they need to design, plan, build, and test a Godot 4 game.
- Moved optional studio & multi-agent workflows (`studio-integration.md`, `tools-and-skills.md`, and the 3D/Blender/ACE-Step/CCGS setup section) into a separate optional add-on repository: `godot-game-dev-coach-studio`.
- Core `SKILL.md` and `agents/godot-game-dev-coach.md` now carry a small loose-coupling bridge: if an optional add-on is installed, the coach uses it automatically; otherwise first-time users never see studio bloat.
- **One session note in every project: `production/session-state/active.md`** (was `handoff.md`). It has the layout Claude Code Game Studios (CCGS) uses, so nothing has to move if the studio is added later. In an older project the coach reads `handoff.md` and asks once before moving it.
- **In a CCGS project the coach opens the Studio add-on before its first answer, whatever the message is about.** Before, it could answer a short question or a closing without the studio's rules.
- **The coach asks once per project whether it may add itself to the main rules** (`CLAUDE.md` or `AGENTS.md`), so that it opens for every request about the game. Before, the offer was in a file it rarely read.
- **"Devam edelim" no longer starts a change by itself:** the coach names the next step and the files, then waits for a yes. Before, it sometimes edited the scene straight away.
- **The coach warns before a job that uses many tokens**, such as long test rounds or several agents: it says so, gives the rough size, offers a smaller version and waits for a yes.
- **Every piece of work done today gets a line in the sprint** at the closing, also a small unplanned one.
- **The devlog now lives in `production/devlog.md` in every project** (was `docs/history/DEVLOG.md`), so it stays in place if a studio template is added later. An existing log is not moved without asking.
- **The devlog is written at every closing:** it is now its own step in `references/session-management.md`, so the coach adds the day's entry without being asked and starts a log if there is none. Before, it was one line inside "bring the plan up to date" and could be missed.
- **Closing a session now saves everything by itself:** "günü sonlandır" is the yes to a work branch, the commits, the push and a pull request. The coach asks only before the merge. Before, it asked separately about the commit and the push. Without a GitHub remote it commits and stops there.
- **Shorter, plainer replies:** about 150 words, plain words before Godot terms, one question at the end, and "sen" in Turkish. The log is titled "Devlog" in every language.

### Added
- `SKILL.md` trigger phrases for `"show my notes"` and `"notlarımı göster"`.
- Optional `coach-notes.md` update check in session closing (`references/session-management.md`).
- Closing & development log behaviour eval (`evals/scenarios/06-closing-and-devlog.md`).
- The coach can give the Launch add-on's student guide to releasing a game.
- **Skill and add-on guide** (`references/using-skills.md`): the coach chooses the right one among the installed skills and add-ons itself, without suggesting new installs. It also offers, once per project, a short note so that the user need not say "coach" every time.
- **The coach is the conductor in every project**, not only with the Studio add-on.
- **Three moments when the coach offers release help itself:** at the idea when the user plans to release, at the first tested playable version, and before an export or store page is shared. One sentence, dropped after a no. Before, the rule was only inside the Launch add-on, which is not open at those moments.
- **Skill table for building steps** in `SKILL.md`: before, the coach often answered from memory although a matching skill was installed.
- **Six must-haves for making a game** (`references/project-documents.md`): core loop, scope, early playable version, testing, tidy project with a backup, finishing. Each names the tool that serves it (GDD, MoSCoW, roadmap, sprint, P0 / P1 / P2, folder tree, Git) and a warning sign. The list is the first section of `SKILL.md`.
- **Training folder** (`docs/egitim/`): all guides in three steps (start, planning, tracking and release), each as Markdown and PDF, with an index page. The old PDFs in `docs/` stay until 3.0.0 so that existing links keep working.
- One-page guides to Git and to the `production/` folder, in Turkish and English. The second also shows where each document lives with and without Claude Code Game Studios.
- **Repo, issue, branch, PR, merge, pull and conflict** in the Turkish Git guide, as something to learn later, with the name of the order: GitHub Flow.
- "Oturumu kapat" as a closing phrase.
- One-page PDF guides in Turkish and English that compare devlog, changelog, patch notes and postmortem, linked from the README and `references/industry-terms.md`.

### Fixed
- `plugin.json` trimmed to 3 `suggestedPrompts` (matching Antigravity's 3-item card limit).
- Added `invoke_subagent` to `agents/godot-game-dev-coach.md` tools and documented it in `README.md`.
- **The coach knows its own add-ons:** asked "are the DLCs installed?", it looks in the folders and says what Studio and Launch give, which one is installed, and how to add a missing one.
- **The Antigravity agent file names the Launch add-on too**, with when to open each add-on. Before, it named only Studio.
- **Playtest results become sprint tasks:** the coach labels each finding `P0` / `P1` / `P2` and offers to add the fixes to the sprint plan. Before, it named an order and went straight to code.
- **One playtest size everywhere: about five people.** Before, some files said 2–3.
- **The coach opens when the user reports progress** on a Godot game ("I played it", "the level works") without saying "coach". Before, it stayed closed and could miss the moment to offer a playtest.
- **The setup guide no longer lists Evren API**, an optional third-party site that needs an e-Devlet sign-in. The coach does not need it, and a security scan on skills.sh flagged the link. It stays in the README as an optional link.
- **The coach uses its own training guides:** it reads them for itself, acts on them, and tells the user only the next step in plain words (new `references/training-guides.md`). Asked for a guide, it gives the existing one; before, it wrote a new one or said there was none.
- **The coach suggests playtesting and release itself** when the core loop is tested, one item at a time. Before, nothing in `SKILL.md` pointed to the checklist.
- **The coach opens the Studio add-on first in a CCGS project.** Before, it could answer alone and recommend `/start` with no engine set, which leads to a browser game.
- **The coach opens the Launch add-on for release and marketing questions.** Without it, answers from memory gave a wrong Steam waiting time and invented sales numbers. The add-on is a public draft in its own repository; when it is not installed, the coach checks the store's official page first.
- **Closing leaves complete records:** the new devlog entry goes on top, the coach finds the latest entries by date, new numbers go into the GDD, and new work and problems go into the sprint. In a CCGS project the coach is told to open the Studio add-on first (it did in one of two tests), and work done after the closing updates the session note too. In tests some of these were skipped.
- The "read only that one file" rule is gone: some steps, such as closing a session, need more than one.
- A commit that was never pushed is no longer called a backup.

## [1.8.0] - 2026-12-19

### Added
- **Your own notes for the coach** (`coach-notes.md`): short notes by topic on what to keep short and what to explain step by step, so that the coach does not treat you as a newcomer in things you know. You see every line, can edit the file yourself or say "show my notes" ("notlarımı göster"), and the coach shows old → new and asks before a change it suggests. No level labels or judgements; the file stays out of Git.
- A short explanation of version numbers in the document guides (PDF) and the industry terms, for teaching only: the coach explains it when asked or at the first shared build, and never holds up work over a number.

## [1.7.0] - 2026-12-19

### Added
- **Studio agents are called without being named**: the coach chooses by purpose (what will be made, changed or checked), with Turkish and English words only as hints: lines and dialogue go to `writer`, "kodda hata var mı" goes to the checks and a code review. If nothing fits, it searches the agents' descriptions. The coach says whom it calls and why, then calls; only writing to a file needs a yes. Before this, a test showed it rewriting a dry line itself.
- **The coach does not play the match**: it does craft work itself only when no specialist fits or one failed twice, and says so first.
- **"Are my Godot files right?"**: automatic checks first, then a Godot review skill or agent. "Devam edelim" now also picks up where the last session stopped, and the coach reads the current sprint, the roadmap's milestone and the GDD before recommending the next step.
- **The coach is a conductor**: it looks for an installed skill or agent (project, personal or plugin) that does a step better, asks, gives it a short brief, checks the result and explains it. If none fits, it looks outside, shows one repository and reads its files before asking to install. Its own list of skills is only a reminder. The user's approvals and the coach's honesty rules still apply to whatever a specialist does.
- **Document tree and development log** (`references/project-documents.md`): documents are sorted by past, now and next. A new `docs/history/DEVLOG.md` keeps what was done, decided and dropped, with the reason, while the GDD shows only today's rules. "Günü sonlandır" adds the day's entry, "devam et" reads the last three, and an old idea that comes back is looked up there. In a Claude Code Game Studios project the log is `production/devlog.md`, after asking.
- One-page PDF guides to game documents (past, now, next) in Turkish and English, and the same terms in `references/industry-terms.md`.
- **When not sure, the coach asks**: it looks in the project first, then stops and asks one short question with options instead of guessing. Skills and agents it calls report open questions back to it.
- **Closing and continuing now match**: "günü sonlandır" or "oturumu sonlandır" also brings the sprint, roadmap and GDD up to date, shown as one list for one yes, and notes in the checkpoint which documents changed. "Devam et" reads those same files, and notices when the last session was never closed.

### Fixed
- The Antigravity agent stopped with an error when selected. The likely cause: its tool list used names Antigravity does not have (`read_file`, `write_file`, `edit_file`). It now uses `view_file`, `list_dir`, `grep_search`, `write_to_file` and `replace_file_content`.

### Changed
- **Studio mode reads the studio itself**: the coach looks up commands and agents in the project's own Claude Code Game Studios copy (`.claude/docs/skills-reference.md`, `agent-roster.md` and each `description:` line) and checks that a name exists before suggesting it. The list in the coach is only a reminder, so a studio update no longer leaves the coach pointing at commands that are gone.
- `agents/godot-game-dev-coach.md` no longer repeats the skill: it loads `SKILL.md` and its modules, adds only what is special to Antigravity, and keeps a short set of safety rules in case the skill cannot be opened (1526 → about 370 words).

## [1.6.0] - 2026-12-19

### Changed
- **Modular skill**: `SKILL.md` is now a short core with a table that says which file to read when. The rest moved, with its wording kept, to `references/`: `project-planning.md`, `session-management.md`, `debugging.md`, `tools-and-skills.md` and `studio-integration.md`. A session loads only what it needs.

### Added
- **Automatic checks** in `references/debugging.md`: the coach runs Godot headless (import, single-script check, short run) after writing code and reads the output, because a broken script can still end with exit code 0. Optional unit tests with GUT.
- README: short Turkish and English quick starts at the top (install command, what to type to start the coach, how to update).
- **Task status**: sprint tasks move through `TODO → IN PROGRESS → IMPLEMENTED → TESTED → DONE`. A task whose `F5` test was skipped stays `IMPLEMENTED` and is offered again next session, so untested work no longer looks finished. The sprint template shows the status.
- **Say only what you really did**: the coach notices which tools it has (files, terminal, Git, Godot MCP) and never claims to have read a file or run a test it could not. Without access it asks the user to paste the file or run the step.
- **Behaviour evals** in `evals/`: five scenarios (first-time user, half-finished project, broken GDScript, contradictory design, resumed session) with starting prompts, small Godot projects and pass/fail criteria.
- **Picking up where you left off**: "nerede kalmıştık?", "nasıl devam edelim?" or "where did we leave off?" makes the coach look at Git first, then its checkpoint, and say what the last commits did, what is waiting and the one next step. If commits are not on GitHub yet, it says what is in them and asks whether to push. The coach keeps the checkpoint itself during the session, so the user never has to remember a sentence.
- **Industry terms**: a new reference, `references/industry-terms.md`, explains the language of the game industry: the stages of making a game, words that belong to game development (core loop, greybox, vertical slice, polish and others), who does which piece, and how studios split work (epic, feature, story, task, sprint, milestone). It has Turkish equivalents and one worked example. The coach introduces a term when it comes up, one at a time, with an example from the user's own game.

## [1.5.0] - 2026-12-18

### Added
- **Closing a session**: when the user says "let's wrap up", "günü bitirelim" or similar, the coach goes through a summary, writing each decision once to the file that owns it, a test reminder, commits grouped by topic, a separate question about pushing to GitHub, and one next step, asking before each write, commit or push. In Studio mode it uses `/story-done`, `/sprint-status` and `/retrospective` where they own the step.
- **Other skills, tools and addons**: the coach knows the user's installed skills and suggests one when its moment comes (3D in Blender, animation, export, 2D art and sound effects, music with ACE-Step, game feel, UI). Suggestions follow the priority of the task they serve (`P0`, then `P1`, then `P2`). It waits until the mechanic is fun, checks that the tool is installed, names any cost, and asks first.
- Studio mode: the coach points out a studio feature when its moment comes, one at a time with the reason, and explains studio terms in plain words.

### Changed
- The introduction states the coach's main purpose: question-and-answer coaching for people starting from zero or knowing a little. Helping with Claude Code Game Studios is a second role, only in projects that use it.
- Studio mode no longer tells the coach to act as the game director. Decisions about the game stay with the user; the coach chooses which agent, skill or command does the work and says why in one sentence, instead of asking the user to pick.
- README, setup guide and suggested prompts match.

### Fixed
- `production/session-state/active.md` is no longer described as append-only, which contradicted Claude Code Game Studios: its `CHECKPOINT` block is overwritten on every update (about 25 lines) and only the notes below it are appended to. Fixed in `SKILL.md` and the Antigravity agent.

## [1.4.22] - 2026-12-17

### Changed
- Studio mode now tells two cases apart before choosing a folder tree. **Studio added to an existing game** (signs: `docs/adoption-plan-*.md`, an `engine.code_root` pointing at an existing folder such as `scripts`, or a full `scenes/`/`scripts/` tree with no `src/`): the game keeps its own tree — new scenes go where its scenes live, scripts in the code root, tests in the test root — no `src/` or system subfolders unless asked, the project's own `CLAUDE.md` and design sources (and `handoff.md`) come first, and the brief is updated from them after asking; `.gdignore` in the studio's `design/` and `production/` is allowed. **Project created from the template**: the studio's tree wins, as before. Agents, commands, file ownership and approval rules apply in both cases.
- The studio description now covers copying the template into an existing game and running `/adopt`; the "who writes what" table, the Antigravity section and the *Godot 4 standards* tree note follow the same rule.
- `agents/godot-game-dev-coach.md` (the Antigravity agent) follows the same tree rule, so the coach behaves the same in Claude Code and Antigravity.

## [1.4.21] - 2026-12-17

### Added
- Studio mode now works in **Antigravity** too (and any tool that does not load `.claude/`): the coach keeps the studio's folder tree, paths and file-ownership rules, does the coaching and building itself, and for steps a studio command owns offers to run the command in Claude Code (recommended) or to follow `.claude/skills/<command>/SKILL.md` by hand, stating that the studio's hooks will not run. It never edits `project.yaml` or `.claude/**` by hand, and appends a session note to `active.md` so the user can switch between Claude Code and Antigravity on the same project.

### Changed
- Claude Code Game Studios is no longer described as "skip in Antigravity": the project is created from Claude Code and then opens in both tools.

## [1.4.20] - 2026-12-17

### Fixed
- Studio mode no longer mixes folder trees with Claude Code Game Studios: in a CCGS project the coach follows the studio's tree (code and scenes under the code root by system — `src/core/`, `src/gameplay/`, `src/ui/` —, `assets/`, `tests/`, `prototypes/`), reads the code root from `project.yaml`, creates no root `scenes/`/`scripts/`/`resources/` folders or `.gdignore` files, and never offers to reorganize the studio's folders.
- Studio mode "who writes what" table: `project.yaml` and `.claude/**` change only through the studio's commands, sprint files through `/sprint-plan` / `/sprint-status` / `/story-done`, and `production/session-state/active.md` is append-only — so the coach and the studio never write over each other.
- The default `scenes/`/`scripts/` tree in *Godot 4 standards* now applies only to projects without their own layout.
- Turkish setup PDF (`docs/Godot-ve-AI-Onerilen-Eklentiler-Rehberi.pdf`): Evren API lines now say it opens only with an e-Devlet account, and the unverified "15M token" figure is gone.

## [1.4.19] - 2026-12-17

### Changed
- Evren API note (README, setup guide): marked **Türkiye only** — sign-in requires a Turkish e-Devlet account; replaced the unverified "15M tokens" figure with "free starter credits", which the site states.
- README: version badge and latest-release line now match the release; Security & Trust covers the section 7 pipeline (MCP for Blender addon, Claude Code Game Studios hooks, ACE-Step downloads); new suggested prompt for Studio mode (also in `plugin.json`).

## [1.4.18] - 2026-12-17

### Added
- **Studio mode** in `SKILL.md` and `agents/godot-game-dev-coach.md`: the coach recommends Claude Code Game Studios for bigger Claude Code games, and in a project built on it (`project.yaml` + `.claude/agents/`) acts as the game director — one voice for the user, a routing table to the studio's commands and agents, its `design/` and `production/` paths instead of `docs/`, and its approval rules first. Other projects keep the normal `docs/` workflow; projects whose `CLAUDE.md`/`AGENTS.md` name their own planning paths are followed too.
- Setup guide section 7 *Studio, 3D Art & Music Pipeline*: Claude Code Game Studios, godogen, MCP for Blender, blender-skills, ACE-Step 1.5, pixelfx, Playwright and godot-ai, with a GPU/VRAM check before local AI models and a list of repositories that do not fit Godot projects.

## [1.4.17] - 2026-12-11

### Security
- Cleaned up security-scanner false positives (e.g. Snyk Agent Scan) in `references/godot-ai-setup-guide.md`, `SKILL.md`, and `agents/godot-game-dev-coach.md`:
  - Replaced remote pipe-to-shell install commands (`curl | bash`, `irm | iex`) with a link to Anthropic's official Claude Code docs.
  - Removed auto-confirm (`-y`, `--accept-package-agreements`) batch install directives and direct edits to global IDE/MCP config paths; the coach now shows snippets and lets the user choose and confirm third-party installs.
  - Changed update instructions to on-demand (no unsolicited remote URL fetches at session start).

## [1.4.16] - 2026-12-11

### Added
- Companion Godot 4 skills bridge in `SKILL.md` and `agents/godot-game-dev-coach.md` (aligns with installed `godot-*` / `game-feel` skills and suggests `godot-shaders`, `godot-3d-essentials`, or `godot-export` on demand).
- Lightweight small-game / game-jam scope note: keep roadmaps to **M1 Greybox** and a single sprint unless the user asks for more.

## [1.4.15] - 2026-12-11

### Added
- Quiet once-per-session update check against `plugin.json` on GitHub: shows a one-line notice with the update command (Antigravity & Claude Code) only when a newer version is available, skips silently if offline, and asks before running the update.

## [1.4.14] - 2026-12-11

### Changed
- The coach no longer copies a messy layout just because it exists. It follows a coherent layout (any naming), but if files are scattered in `res://` root or types are mixed, it mentions this once, suggests the tree, and offers to reorganize, dropping it if the user declines.
- Safe file moves: take a Git checkpoint, move files in Godot's FileSystem dock (the OS file explorer breaks `res://` paths and UIDs), then test with `F5`.

## [1.4.13] - 2026-12-11

### Fixed
- One folder layout everywhere: sprint template now uses `scenes/player.tscn` + `scripts/player.gd` (was `scenes/player/player.gd`), and GDD template / example list scene paths under `scenes/`.
- Setup guide uses the official native Claude Code installer instead of the deprecated `npm install -g @anthropic-ai/claude-code`.
- README adds a Windows PowerShell variant of the Claude Code reinstall command (`rm -rf` does not work in PowerShell).

### Changed
- README: "strict" wording softened; folder-tree habit mentioned in *What It Does*.

## [1.4.12] - 2026-12-11

### Changed
- When a project has no layout yet or the user seems unsure about folder structure, the coach briefly suggests the folder tree (with a one-line why) and offers to create it.

## [1.4.11] - 2026-12-11

### Changed
- Added a quiet default folder-tree habit in `SKILL.md` and `agents/godot-game-dev-coach.md`: place even a single new file in its matching folder (`scenes/`, `scripts/`, `assets/`, `resources/`, `docs/`) rather than `res://` root, following the project's existing layout when present and without policing the user.

## [1.4.10] - 2026-12-07

### Fixed
- README matches the simplified skill again: removed the stale `Mode 6` references, the `2-nudge cap` mention, and the old Sleep Mode description.

## [1.4.9] - 2026-12-07

### Added
- A light **coaching loop** for each session: check-in → status from `docs/` and open sprint tasks → one recommended next step → build and `F5` → reflect and update the docs.
- The loop is skippable: a user who arrives with a specific task starts there.

## [1.4.8] - 2026-12-07

### Changed
- Simplified the skill to its core purpose: build the GDD together, turn it into a roadmap and sprint, coach the build.
- Removed experience labels (beginner / experienced), the calibration question, and the `docs/COACH.md` level file.
- Removed micro-rules (question counts, nudge caps, fixed intro script) so the coach can adapt naturally; the workflow sections are shorter and plainer.
- The coach now works by suggestion and collaboration: ask, recommend, suggest an order, remind about `F5`, update the docs.

### Removed
- The numbered 7-mode structure and the experience-based routing table.

## [1.4.7] - 2026-12-07

### Changed
- Experience is inferred from the user's wording and the workspace; the coach no longer asks "Is this your first game?" every session.
- If the level is genuinely unknown, the coach asks once and stores the answer in `docs/COACH.md` (`level: beginner|experienced`), then reads it in later sessions.
- Beginner pacing starts only when the user explicitly says this is their first Godot project.

## [1.4.6] - 2026-12-07

### Added
- **New Project Kickoff** for returning developers: scaffold (`assets/`, `scenes/`, `scripts/`, `resources/`, `docs/`, `docs/.gdignore`, `.gitignore`) then `GDD.md` → `ROADMAP.md` → `SPRINT_01.md` before the first slice.
- **Simple Game Track** for small games, jam entries, and prototypes: one-page GDD, M1 Greybox only, one sprint, no canon mode unless story-driven.
- One light calibration question (*"Is this your first Godot project?"*) instead of assuming beginner.

### Changed
- The coach is now project-development-first. Beginner pacing only starts on a clear "first time" answer.
- The warm intro answers a direct user question in one line before offering coaching mode, so a concrete question is never left hanging.

### Fixed
- First-slice friction for beginners: prefer `ColorRect`/`icon.svg` over hand-entered `Polygon2D`; use the **Empty** script template; list every InputMap key and verify one action before adding the rest; create `.gitignore` with `.godot/` before the first checkpoint.

## [1.4.5] - 2026-12-07

### Added
- **Beginner Quick Start** route in Step 0: setup → first visible result (`F5`) → five-bullet GDD → sprint. First-time users no longer start with a full GDD.
- **Mode 6, Step 0:** install Godot 4 itself and create an empty project before any AI tooling.
- Plain-language beginner phrasing for Mode 1 discovery questions ("What does the player do most of the time?").
- Download & asset links: Godot (official/Steam/Epic), Antigravity IDE, Kenney / Poly Pizza / Quaternius, optional Evren API (flagged as third-party).

### Changed
- Setup guide now numbers Godot installation as Step 0 and requires a running editor before tooling.
- Agent definition documents the Beginner Quick Start and the Godot-first setup order.

## [1.4.4] - 2026-12-07

### Added
- `LICENSE` — MIT license.
- `CHANGELOG.md` — version history and release notes.
- `examples/EXAMPLE-OUTPUT.md` — a sample GDD and sprint the coach produces, so users can see the output before installing (documentation only; not loaded by the skill).
- `Security & Trust` section in the README covering third-party npm packages and the agent's tool permissions.
- `license` and `keywords` fields to `plugin.json`.

### Changed
- README rewritten: per-target installation (Antigravity, Claude Code, Claude.ai), exactly what each target installs, and how to update.
- Skill frontmatter now declares `license: MIT`, a shorter description, and the release version.
- Godot + AI setup guide now asks the user to review third-party packages before global installs.
- Agent permissions (`run_command`, `write_file`, `search_web`, `send_message`, `inheritMcp`) documented in the README.

### Fixed
- Version is now consistent across `plugin.json`, `SKILL.md`, `README.md`, and this changelog.
- Claude Code installations are no longer described as a "full plugin": the CLI installs the skill and its references, not the Antigravity agent layer.
- Stale-install guidance: update instructions now explain how to replace an older installed copy.

## [1.4.3] - 2026-12-06

### Changed
- Slimmed the skill and agent by ~40%, deduplicated rules, removed negative framing, and fixed naming/tone inconsistencies.

## [1.4.2] - 2026-12-06

### Changed
- Enforced a professional, task-focused tone without flattery or filler prompts.

## [1.4.1] - 2026-12-06

### Changed
- Capped `F5` test reminders at two nudges, then drop the topic completely.

## [1.4.0] - 2026-12-06

### Added
- Six-rule Coaching Discipline: `F5`-first verification, zero black-box coding, decision-fatigue guard, live docs sync, and Git/Layer hygiene.

### Changed
- Added the Clean Project Tree & Folder Hygiene principle (`docs/.gdignore`).
