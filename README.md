# Godot Game Dev Coach

[![Version](https://img.shields.io/badge/version-2.2.0-blue)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Godot](https://img.shields.io/badge/Godot-4.x%20(checked%20with%204.8)-478cbf)](https://godotengine.org)

## 🇹🇷 Türkçe: Hızlı Başlangıç

Sıfırdan başlayanlar için Godot 4 ile oyun yaparken sana soru sorarak yol
gösteren bir koç. Godot'yu zaten biliyorsan da kullanabilirsin.

**1. Kullandığın aracın komutunu terminale yapıştır:**

Claude Code (önce [Node.js](https://nodejs.org) kurulu olmalı):

```bash
npx -y skills add mzeynepsude/godot-game-dev-coach --agent claude-code -g -y
```

Google Antigravity:

```bash
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```

**2. Yeni bir sohbet aç ve şunu yaz:**

> koç, birlikte bir oyun yapalım

Koç seninle Türkçe konuşur. Şunları da yazabilirsin:

- *"koç, GDD hazırlayalım"*: oyun fikrini soru cevapla belgeye döker.
- *"koç, sprint planı yapalım"*: işi küçük görevlere böler.
- *"koç, devam edelim"* veya *"nerede kalmıştık?"*: son notlara ve plana bakar, sıradaki adımı söyler.
- *"koç, günü sonlandır"*: yapılanları ve kararları belgelere yazmayı önerir, sonraki adımı not eder.
- *"koç, notlarımı göster"*: neyi kısa, neyi adım adım anlatacağına dair notlarını açar; istediğin satırı değiştirirsin.

Koç emin olmadığında tahmin yürütmez, sana sorar.

**Güncellemek için** aynı komutu tekrar çalıştır. Ayrıntılı anlatım:
[Türkçe kullanım kılavuzu (PDF)](docs/egitim/1-baslangic/Godot-Game-Dev-Coach-Kullanim-Kilavuzu-TR.pdf)

---

## 🇬🇧 English: Quick Start

A Godot 4 coach built for people starting from zero — it guides you with
questions while you make a game. You can use it if you already know Godot, too.

**1. Paste the command for your tool into a terminal:**

Claude Code (install [Node.js](https://nodejs.org) first):

```bash
npx -y skills add mzeynepsude/godot-game-dev-coach --agent claude-code -g -y
```

Google Antigravity:

```bash
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```

**2. Open a new chat and type:**

> coach, let's make a game together

You can also type:

- *"coach, let's write a GDD"*: turns your idea into a design document, question by question.
- *"coach, let's plan a sprint"*: splits the work into small tasks.
- *"coach, where did we leave off?"*: reads the last notes and the plan, then names the next step.
- *"coach, let's wrap up"*: offers to write what was done and decided into your documents, and notes the next step.
- *"coach, show my notes"*: opens your notes on what to explain briefly and what step by step; change any line.

When the coach is not sure, it asks you instead of guessing.

**To update,** run the same command again. More detail: [Installation](#installation) ·
[Quick guide (PDF)](docs/egitim/1-baslangic/Godot-Game-Dev-Coach-Quick-Guide-EN.pdf)

---

## About

A coach for making a game in Godot 4, for **Google Antigravity** and
**Claude Code**. It is made for people starting from zero (and works if you
already know Godot, too): it asks questions, suggests the next step, and builds
the game with you, from the first idea to a playable version.

Latest release: **2.2.0** — see [CHANGELOG.md](CHANGELOG.md).

## How it helps

1. **Coaching by question and answer.** It helps you write a game design
   document (GDD), turn it into a roadmap and sprint plan, and build it in
   Godot step by step. Each session runs a light loop: check-in → next step →
   build → test with `F5` → reflect.
2. **Continuity between sessions.** Say "where did we leave off?" ("nerede
   kalmıştık?") to pick up from Git and your plan, or "let's wrap up" ("günü
   sonlandır") to save decisions, update the development log
   (`production/devlog.md`), commit and push the work on its own branch, and open
   a pull request if the project is on GitHub. It always asks before merging.
3. **Remembers how you like things explained.** Optional short notes by topic in
   `coach-notes.md` that you can read, edit, or delete ("show my notes" /
   "notlarımı göster"). The coach keeps the file out of Git.

Decisions about the game stay with you. There are no level labels and no
experience quiz.

## Requirements

- **Godot 4** (Standard edition, checked with **4.8**) for the hands-on building modes — [official download](https://godotengine.org/download/) · [Steam](https://store.steampowered.com/app/404790/Godot_Engine/) · [Epic](https://store.epicgames.com/p/godot-engine).
- **Google Antigravity** for the full plugin, or **Claude Code** for the skill.
- Node.js and Git only if you use the setup guide.

## Installation

Each target installs a different subset. Pick the one you use:

| Target | Installs | Not included |
| :--- | :--- | :--- |
| **Claude Code** | Skill + references (`skills/godot-game-dev-coach/`) | Antigravity agent and `plugin.json` |
| **Google Antigravity** | Full plugin: `plugin.json`, agent, skill, references | — |
| **Claude.ai (web/desktop)** | Project instructions + reference files | Agent layer, automatic updates |

### Claude Code (Skill + References)

Install via the open Agent Skills CLI:

```bash
npx -y skills add mzeynepsude/godot-game-dev-coach --agent claude-code -g -y
```

This copies `skills/godot-game-dev-coach/SKILL.md` and its `references/` folder to
`~/.claude/skills/godot-game-dev-coach/`. The Antigravity-only files
(`agents/`, `plugin.json`) are **not** installed.

**Update:** run the same command again. If the CLI refuses to overwrite an
existing install, remove `~/.claude/skills/godot-game-dev-coach` first, then rerun:

```bash
# macOS / Linux
rm -rf ~/.claude/skills/godot-game-dev-coach
npx -y skills add mzeynepsude/godot-game-dev-coach --agent claude-code -g -y
```

```powershell
# Windows (PowerShell)
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\skills\godot-game-dev-coach"
npx -y skills add mzeynepsude/godot-game-dev-coach --agent claude-code -g -y
```

### Google Antigravity (Full Plugin)

Install with the Antigravity CLI (`agy`):

```bash
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```

**Update:** run the same command again. Antigravity replaces the installed copy.

### Claude.ai (Web / Desktop)

1. Create a new **Claude Project**.
2. Paste the contents of `skills/godot-game-dev-coach/SKILL.md` into **Project Instructions**.
3. Upload all files under `skills/godot-game-dev-coach/references/`.

There is no automatic update path for Claude.ai projects; re-paste the files after
a new release.

## Download & Assets

- **Godot 4:** [official](https://godotengine.org/download/) · [Steam](https://store.steampowered.com/app/404790/Godot_Engine/) · [Epic](https://store.epicgames.com/p/godot-engine)
- **Antigravity IDE:** <https://antigravity.google/>
- **Free 2D/3D assets:** [Kenney](https://kenney.nl/assets) · [Poly Pizza](https://poly.pizza) · [Quaternius](https://quaternius.com)
- **Optional third-party API (Türkiye only):** [Evren API](https://evren.ssyz.org.tr) — sign-in only with a Turkish **e-Devlet** account (Turkish citizens and holders of a Turkish ID number); new accounts get free starter credits. Not affiliated with this project; review its terms and limits.

## What It Does

1. **Collaborative Coaching & Project Discipline**: Inspects existing workspace files first (`project.godot`, `docs/`, `production/session-state/active.md`), adapts depth to what you ask for, follows **Godot 4** standards (typed GDScript, *Call Down / Signal Up*, `snake_case` files & `docs/.gdignore`, named `InputMap`/Physics Layers), keeps a tidy folder tree (`scenes/`, `scripts/`, `assets/`, `resources/`, `docs/`) and suggests one when the project has none, shares a short *what & why* mini-plan before editing, leads with 1 clear recommendation, asks instead of guessing when it is not sure, suggests `F5` checks, and keeps a calm, objective mentor tone.
2. **Q&A-Driven GDD & Modular GDD Vault (`docs/GDD.md` or `docs/gdd/`)**: Asks focused questions first to clarify your genre, hook, core loop, and MVP scope using bundled templates ([gdd-and-sprint-templates.md](skills/godot-game-dev-coach/references/gdd-and-sprint-templates.md)). Supports both single-file GDDs for game jams and modular **Elements → Categories → Attributes** GDD Vaults that map cleanly to Godot 4 `Resource` data models.
3. **Roadmap & Sprint Planning (`docs/ROADMAP.md` & `docs/SPRINT_01.md`)**: Breaks your game into realistic milestones (Greybox → Vertical Slice → Alpha → Beta) and 1–2 week sprints with 1–3h tasks and playable `F5` Definition of Done checks.
4. **Narrative & Strict Canon Auditing (`docs/CANON.md` & `docs/canon/`)**: Tags settled lore (`[CANON]`) vs. proposals (`[DRAFT]`), provides Character Sheet, World Rule, and Master Timeline templates ([canon-templates.md](skills/godot-game-dev-coach/references/canon-templates.md)), and runs 4-dimension contradiction audits (Timeline & Geography, Character Continuity, World Rules, Terminology & Naming) with `❌ / ⚠️ / ✅` reports.
5. **Hands-On Godot 4 Building**: Helps you design scene trees, write statically typed GDScript, wire signals, debug errors with clear root-cause explanations, and build your prototype step by step alongside installed Godot companion skills.
6. **Bundled Godot + AI Setup Guide**: Includes a Markdown reference ([godot-ai-setup-guide.md](skills/godot-game-dev-coach/references/godot-ai-setup-guide.md)) and printable 2-page PDFs in English ([Godot-and-AI-Recommended-Plugins-Guide.pdf](docs/egitim/1-baslangic/Godot-and-AI-Recommended-Plugins-Guide.pdf)) and Turkish ([Godot-ve-AI-Onerilen-Eklentiler-Rehberi.pdf](docs/egitim/1-baslangic/Godot-ve-AI-Onerilen-Eklentiler-Rehberi.pdf)) for setting up `godot-tools` (port `6005`), Godot MCP, recommended skills, Godot Asset Store addons (**Phantom Camera**, **Dialogue Manager**, **Sound Manager**), and the session note + `/clear` context-saving workflow.
7. **Lightweight Playtest & First Release Checklist**: Simple 4-step guide (playtest with about five people, basic sanity polish, Godot 4 export test, minimal itch.io share page) when your playable build is ready to share — no heavy marketing bloat.
8. **Session Closing & Development Log**: Say "let's wrap up" (or "günü bitirelim") and the coach summarizes the session, writes each decision to the file that owns it, reminds you to test, brings the sprint, roadmap and GDD up to date, adds the day to a development log (`production/devlog.md`: what was done, decided and dropped, and why), commits the work on its own branch, pushes it and opens a pull request if the project is on GitHub, and leaves one next step — asking before it writes documents and before it merges into the main project. Next time "devam et" is enough to continue.
9. **Automatic Checks**: With a terminal, the coach runs Godot without a window after writing code and reads the output for script errors before asking for your `F5` test. It can suggest unit tests with [GUT](https://github.com/bitwes/Gut) when your game has rules worth protecting ([debugging.md](skills/godot-game-dev-coach/references/debugging.md)).
10. **Opt-In & Multilingual Coaching**: Introduces itself once on first activation and asks whether you want coaching; if you decline, it answers normally for the rest of the chat. Automatically responds in your language (English, Turkish, and more).

**See what it produces:** [examples/EXAMPLE-OUTPUT.md](examples/EXAMPLE-OUTPUT.md)
contains one sample GDD and sprint plan. It is documentation only — not a
template, and not loaded by the skill.

**See how its behaviour is checked:** [evals/README.md](evals/README.md)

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

*Printable 1-page cheat sheets:* [English PDF](docs/egitim/2-planlama/Game-Dev-Prioritization-Guide-MoSCoW-P0-P2.pdf) · [Turkish PDF](docs/egitim/2-planlama/Oyun-Gelistirme-Onceliklendirme-Rehberi-MoSCoW-P0-P2.pdf)

## Which Document for What: Past, Now, Next

| Time | Document | Question it answers |
| :--- | :--- | :--- |
| Past | Devlog, decision log, changelog | What did we do, what did we decide and why, what changed for the player? |
| Now | GDD, story documents, sprint, session note | What are the rules today, and where did we stop? |
| Next | Roadmap, backlog | What comes next, and which ideas are parked? |

*Printable 1-page guides:* [English PDF](docs/egitim/2-planlama/Game-Dev-Documents-Guide-Past-Now-Next.pdf) · [Türkçe PDF](docs/egitim/2-planlama/Oyun-Gelistirmede-Belgeler-Rehberi-Gecmis-Simdi-Gelecek.pdf)

*Devlog, changelog, patch notes or postmortem? 1-page comparison:* [English PDF](docs/egitim/3-takip-ve-yayin/Game-Dev-Terms-Devlog-Changelog-Patch-Notes-Postmortem.pdf) · [Türkçe PDF](docs/egitim/3-takip-ve-yayin/Oyun-Gelistirme-Terimleri-Devlog-Changelog-Patch-Notes-Postmortem.pdf)

## Why Does My Game Look Plain?

Sixteen visual terms (normal map, PBR, reflection, bloom and more): what each one does, when you need it and where it is in Godot.

*Printable 2-page guides:* [English PDF](docs/egitim/4-gorsellik/16-Visual-Terms-For-A-Better-Looking-Game.pdf) · [Türkçe PDF](docs/egitim/4-gorsellik/Oyunu-Guzellestiren-16-Gorsel-Terim.pdf)

## Suggested Prompts

- *"Set up my Godot 4 + AI tools, MCP server, and recommended skills"*
- *"Ask me questions to design a Godot 4 game, GDD, and sprint roadmap"*
- *"Help me build my first playable Godot 4 prototype step by step"*
- *"Let's wrap up for today"*

## Optional Add-ons (DLC)

First-time users only need this core coach. If you later want to scale up to a
larger studio workflow or deeper publishing tools, optional add-ons live in
their own repositories so they never clutter a first install:

- **Studio Add-on ([godot-game-dev-coach-studio](https://github.com/mzeynepsude/godot-game-dev-coach-studio))** — Claude Code Game Studios
  (CCGS) integration, conductor orchestration across specialist skills/agents,
  and 3D/Blender/music pipelines for multi-month projects.
- **Launch & Marketing Add-on ([godot-game-dev-coach-launch](https://github.com/mzeynepsude/godot-game-dev-coach-launch))** *(draft)* — game
  positioning, playtesting, store rules for Steam, itch.io and Google Play, and
  Godot Web publishing checklists.

## Security & Trust

**This repository contains no executable code.** It is Markdown instructions,
JSON metadata, images, and PDFs — no install scripts, no postinstall hooks, no
binaries.

- **Agent permissions (Antigravity).** `agents/godot-game-dev-coach.md` requests
  `view_file`, `list_dir`, `grep_search`, `write_to_file`, `replace_file_content`,
  `run_command`, `search_web`, `invoke_subagent`, and `send_message`, and runs with `inheritMcp: true`. The coach needs these to build
  projects and check your Godot setup. Review them before enabling the plugin;
  remove any you do not want to grant.
- **Third-party tools.** The setup guide installs external software:
  `@coding-solo/godot-mcp` from npm, `godot-tools`, `vscode-pdf`, and skills from
  other repositories. These are **not** part of this project and are not audited
  here. Review each package and repository before installing, and prefer a
  version you can inspect. Global npm installs may run package scripts.
- **Settings changes.** The guide may edit your IDE `settings.json` (LSP port
  `6005`) and MCP configuration; the coach asks before making changes.
- **Updates.** Only update from this repository URL. The coach shares the update command on request and never runs updates without confirmation.

## Credits & Inspiration

- **Built with:** [Google Antigravity](https://antigravity.google/) and **Claude Code**.
- **Modular GDD Vault** structure inspired by [GameScrye](https://gamescrye.com) — a collaborative game design workspace for indie developers.
- **Canon Contradiction Auditing & Templates** adapted from the **Worldbuilding & Canon** skill workflow (`[CANON]` vs. `[DRAFT]` tagging, 4-dimension contradiction audit, and character/rule/timeline templates).
- **Godot + AI Curated Setup Guide** adapted from the **OGK (Erciyes University Game Development Club / Godot 4 + AI Training)** setup handbook.
- **Visual terms guide:** the terms and their order are inspired by Instagram videos by [@cizirt](https://www.instagram.com/cizirt/) and [@dablabs.ai](https://www.instagram.com/dablabs.ai/).
- **Second look with fresh eyes:** the idea of a reviewer that has not seen the chat is inspired by a video by [@grafikburak](https://www.instagram.com/grafikburak/) on Instagram; the steps are our own.
- **Open-Source Ecosystem Referenced in Setup Guide:** [godot-tools](https://github.com/godotengine/godot-vscode-plugin), [@coding-solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp), [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills), [wshobson/agents](https://github.com/wshobson/agents), [find-skills](https://github.com/vercel-labs/skills), [ponytail](https://github.com/DietrichGebert/ponytail), and [caveman](https://github.com/JuliusBrussee/caveman).

## License

[MIT](LICENSE) © 2026 Zeynep Sude Mutlu (mzeynepsude). You may use, modify, and
redistribute this project with attribution.
