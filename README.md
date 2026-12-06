# Godot Game Dev Coach

An interactive **Google Antigravity** plugin for Godot 4 game developers — guiding you from raw idea to playable game through Q&A-driven GDDs, modular GDD Vaults, roadmaps, sprint planning, narrative/canon tracking, Godot + AI environment setup, and hands-on GDScript & scene building.

## Installation

Install directly with the Antigravity CLI (`agy`):

```bash
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```

## What It Does

1. **Q&A-Driven GDD & Modular GDD Vault (`docs/GDD.md` or `docs/gdd/`)**: Asks focused questions first to clarify your genre, hook, core loop, and MVP scope. Supports both single-file GDDs for game jams and modular **Elements → Categories → Attributes** GDD Vaults that map cleanly to Godot 4 `Resource` data models.
2. **Roadmap & Sprint Planning (`docs/ROADMAP.md`)**: Breaks your game into realistic milestones (Greybox → Vertical Slice → Alpha → Beta) and 1–2 week sprints with concrete Godot deliverables.
3. **Narrative & Strict Canon Auditing (`docs/CANON.md` & `docs/canon/`)**: Tags settled lore (`[CANON]`) vs. proposals (`[DRAFT]`), provides Character Sheet, World Rule, and Master Timeline templates ([canon-templates.md](skills/godot-game-dev-coach/references/canon-templates.md)), and runs 4-dimension contradiction audits (Timeline & Geography, Character Continuity, World Rules, Terminology & Naming) with `❌ / ⚠️ / ✅` reports.
4. **Hands-On Godot 4 Building**: Helps you design scene trees, write statically typed GDScript, wire signals, debug errors, and build your prototype step by step.
5. **Bundled Godot + AI Setup Guide**: Includes a Markdown reference ([godot-ai-setup-guide.md](skills/godot-game-dev-coach/references/godot-ai-setup-guide.md)) and printable 2-page PDFs in English ([Godot-and-AI-Recommended-Plugins-Guide.pdf](docs/Godot-and-AI-Recommended-Plugins-Guide.pdf)) and Turkish ([Godot-ve-AI-Onerilen-Eklentiler-Rehberi.pdf](docs/Godot-ve-AI-Onerilen-Eklentiler-Rehberi.pdf)) for setting up `godot-tools`, Godot MCP, recommended skills, Godot AssetLib addons (**Phantom Camera**, **Dialogue Manager**, **Sound Manager**), and the `handoff.md` + `/clear` context-saving workflow.
6. **Multilingual Coaching**: Automatically responds in your language (English, Turkish, and more).

## Suggested Prompts

- *"Ask me questions to design a new Godot 4 game and write a GDD"*
- *"Create a milestone roadmap and weekly sprint plan for my game idea"*
- *"Help me build my first playable Godot 4 prototype step by step"*
- *"Help me set up my Godot 4 + AI tools and MCP connection"*

## Credits & Inspiration

- **Modular GDD Vault** structure inspired by [GameScrye](https://gamescrye.com) — a collaborative game design workspace for indie developers.
- **Strict Canon Contradiction Auditing & Templates** adapted from the **Worldbuilding & Canon** skill workflow (`[CANON]` vs. `[DRAFT]` tagging, 4-dimension contradiction audit, and character/rule/timeline templates).
- **Godot + AI Curated Setup Guide** adapted from the OGK (Godot 4 + AI Game Development Training) setup handbook.
