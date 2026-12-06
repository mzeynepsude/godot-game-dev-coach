# Godot Game Dev Coach

An interactive **Google Antigravity** plugin for Godot 4 game developers — guiding you from raw idea to playable game through Q&A-driven GDDs, modular GDD Vaults, roadmaps, sprint planning, narrative/canon tracking, Godot + AI environment setup, and hands-on GDScript & scene building.

## Installation

### Google Antigravity (Full Plugin)
Install directly with the Antigravity CLI (`agy`):

```bash
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```

### Claude Code (Skill + References)
Install via the open Agent Skills CLI:

```bash
npx -y skills add mzeynepsude/godot-game-dev-coach --agent claude-code -g -y
```

### Claude.ai (Web / Desktop)
Create a new **Claude Project**, paste `skills/godot-game-dev-coach/SKILL.md` into **Project Instructions**, and upload the 3 files under `skills/godot-game-dev-coach/references/`.

## What It Does

1. **Adaptive Coaching, Project Triage & Gentle Discipline**: Inspects existing workspace files first (`project.godot`, `docs/`, `handoff.md`), adapts to your level (**Beginner / Intermediate / Game Jam**), enforces strict **Godot 4** standards (statically typed GDScript, *Call Down / Signal Up*, zero Godot 3 syntax), and applies 6 beginner-friendly discipline habits: clean project tree (`docs/.gdignore`), **Test-Before-Next (`F5` first)**, **Zero Black-Box Coding** (*"what & why"* mini-plan before edits), **Decision Fatigue Guard** (1 clear recommendation at a time), **Living Docs Sync** (auto-updating roadmap/sprint checkboxes), and **Git checkpoint + named InputMap/Physics Layer hygiene**.
2. **Q&A-Driven GDD & Modular GDD Vault (`docs/GDD.md` or `docs/gdd/`)**: Asks focused questions first to clarify your genre, hook, core loop, and MVP scope using bundled templates ([gdd-and-sprint-templates.md](skills/godot-game-dev-coach/references/gdd-and-sprint-templates.md)). Supports both single-file GDDs for game jams and modular **Elements → Categories → Attributes** GDD Vaults that map cleanly to Godot 4 `Resource` data models.
3. **Roadmap & Sprint Planning (`docs/ROADMAP.md` & `docs/SPRINT_01.md`)**: Breaks your game into realistic milestones (Greybox → Vertical Slice → Alpha → Beta) and 1–2 week sprints with 1–3h tasks and playable `F5` Definition of Done checks.
4. **Narrative & Strict Canon Auditing (`docs/CANON.md` & `docs/canon/`)**: Tags settled lore (`[CANON]`) vs. proposals (`[DRAFT]`), provides Character Sheet, World Rule, and Master Timeline templates ([canon-templates.md](skills/godot-game-dev-coach/references/canon-templates.md)), and runs 4-dimension contradiction audits (Timeline & Geography, Character Continuity, World Rules, Terminology & Naming) with `❌ / ⚠️ / ✅` reports.
5. **Hands-On Godot 4 Building**: Helps you design scene trees, write statically typed GDScript, wire signals, debug errors with clear root-cause explanations, and build your prototype step by step alongside installed Godot companion skills.
6. **Bundled Godot + AI Setup Guide**: Includes a Markdown reference ([godot-ai-setup-guide.md](skills/godot-game-dev-coach/references/godot-ai-setup-guide.md)) and printable 2-page PDFs in English ([Godot-and-AI-Recommended-Plugins-Guide.pdf](docs/Godot-and-AI-Recommended-Plugins-Guide.pdf)) and Turkish ([Godot-ve-AI-Onerilen-Eklentiler-Rehberi.pdf](docs/Godot-ve-AI-Onerilen-Eklentiler-Rehberi.pdf)) for setting up `godot-tools` (port `6005`), Godot MCP, recommended skills, Godot AssetLib addons (**Phantom Camera**, **Dialogue Manager**, **Sound Manager**), and the `handoff.md` + `/clear` context-saving workflow.
7. **Lightweight Playtest & First Release Checklist**: Simple 4-step guide (2–3 player playtest, basic sanity polish, Godot 4 export test, minimal itch.io share page) when your playable build is ready to share — no heavy marketing bloat.
8. **Warm Opt-In, Sleep Mode & Multilingual Coaching**: Introduces itself once on first activation; stays completely dormant for the rest of the chat if you decline (waking only when called by name). Automatically responds in your language (English, Turkish, and more).

## Industry Prioritization Terms Used by the Coach

New to game production? The coach teaches and applies two standard studio prioritization frameworks:

- **GDD & Milestone Scope — `MoSCoW`:**
  - **Must-Have:** Without this, the game or milestone does not work.
  - **Should-Have:** Important, but can slip to the next sprint if time runs short.
  - **Could-Have:** Nice-to-have polish or extras if time permits.
  - **Won't-Have (this phase):** Consciously parked in the Backlog to prevent scope creep.
- **Sprint Tasks & Bug Tracking — `P0 / P1 / P2`:**
  - **`P0` (Blocker / Critical):** Game-breaking bug or a task required for the core gameplay loop.
  - **`P1` (High):** Main goal of the current sprint.
  - **`P2` (Normal / Polish):** Done if time permits; otherwise carried over to the next sprint.

*Printable 1-page cheat sheets:* [English PDF](docs/Game-Dev-Prioritization-Guide-MoSCoW-P0-P2.pdf) · [Turkish PDF](docs/Oyun-Gelistirme-Onceliklendirme-Rehberi-MoSCoW-P0-P2.pdf)

## Suggested Prompts

- *"Set up my Godot 4 + AI tools, MCP server, and recommended skills"*
- *"Ask me questions to design a Godot 4 game, GDD, and sprint roadmap"*
- *"Help me build my first playable Godot 4 prototype step by step"*

## Credits & Inspiration

- **Modular GDD Vault** structure inspired by [GameScrye](https://gamescrye.com) — a collaborative game design workspace for indie developers.
- **Strict Canon Contradiction Auditing & Templates** adapted from the **Worldbuilding & Canon** skill workflow (`[CANON]` vs. `[DRAFT]` tagging, 4-dimension contradiction audit, and character/rule/timeline templates).
- **Godot + AI Curated Setup Guide** adapted from the OGK (Godot 4 + AI Game Development Training) setup handbook.
