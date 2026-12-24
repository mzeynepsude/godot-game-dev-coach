# Godot + AI: Recommended Plugins & Skill Pack

Godot 4 + AI-Assisted Game Development • Curated Setup Guide for Antigravity, Claude Code & Godot 4

## Quick Setup (For Students & Developers)

Upload this PDF into your **Antigravity** (or **Claude Code**) chat and paste the prompt below (the AI will automatically install missing tools too):

```
Read this PDF and install the recommended Godot + AI extensions, MCP server, and skill pack step by step according to the instructions inside.
```

## Setup Instructions for AI Assistants (Antigravity / Claude Code)

When the user uploads this PDF and asks for setup, install **only** the curated stack below. Do not install unrelated plugins (Canva, Vercel, SEO, marketing, Google Workspace, etc.) during initial setup.

1. **Node.js & Git Check (Auto-Install):** Run `node -v`, `npm -v`, and `git --version` (Git is required for cloning skills and running Claude Code on Windows). If missing, ask for confirmation and install:

```
Windows (Node.js): winget install OpenJS.NodeJS.LTS --accept-package-agreements --accept-source-agreements
Windows (Git):     winget install Git.Git --accept-package-agreements --accept-source-agreements
macOS:             brew install node git   (or xcode-select --install for Git)
```

- Refresh `PATH` and verify versions. On Windows PowerShell, use `npm.cmd` / `npx.cmd` if script policy blocks `.ps1`. If `winget` / `brew` is unavailable, provide `nodejs.org` and `git-scm.com`.

2. **IDE Extensions & Optional Claude Code CLI:** Install via CLI (Windows Antigravity CLI: `%LOCALAPPDATA%\Programs\Antigravity IDE\bin\antigravity-ide.cmd`; VS Code: `code`) or `Ctrl+Shift+X`:

   - **godot-tools** (`geequlim.godot-tools`) — GDScript highlighting, IntelliSense, and Godot LSP connection (set `"godotTools.lsp.serverPort": 6005` for Godot 4).

   - **vscode-pdf** (`tomoki1207.pdf`) — Open GDDs and training PDFs directly inside the IDE.

   - **Claude Code (Optional IDE + CLI):** `anthropic.claude-code`; if `claude --version` is missing, run `npm install -g @anthropic-ai/claude-code`.

3. **Godot MCP (`@coding-solo/godot-mcp` — Live AI ↔ Godot Bridge):** Run `npm install -g @coding-solo/godot-mcp`, locate the Godot 4 executable (Steam/Epic/local folder), and set `GODOT_PATH`. Register it as `godot` in Antigravity (`~/.gemini/config/mcp_config.json`) and Claude Code (if installed), then verify connectivity.

4. **Shared Skill Pack (Antigravity & Claude Code):** Skip already installed skills; if Claude Code is installed, run a second pass with `--agent claude-code`:

```
npx -y skills add vercel-labs/skills --skill find-skills -g -y
npx -y skills add DietrichGebert/ponytail --skill ponytail -g -y
npx -y skills add JuliusBrussee/caveman --skill caveman -g -y
npx -y skills add wshobson/agents --skill godot-gdscript-patterns -g -y
npx -y skills add gamedev-skills/awesome-gamedev-agent-skills --skill game-feel --skill godot-ui-control --skill godot-nodes-scenes --skill godot-signals-groups --skill godot-physics --skill godot-animation --skill godot-resources -g -y
```

5. **Godot Game Dev Coach (Antigravity Plugin):** Install the interactive GDD, roadmap, sprint, canon, and Godot 4 coaching plugin:

```
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```

6. **GodotPrompter (Only if Claude Code CLI is installed):** `claude plugin marketplace add jame581/skillsmith` and `claude plugin install godot-prompter@skillsmith`.

7. **Project-Specific Addons & Summary:** If `project.godot` exists, offer to install **Phantom Camera**, **Dialogue Manager**, and **Sound Manager** into `addons/` (`Project → Project Settings → Plugins → Enable`). Optionally offer `DeusData/codebase-memory-mcp` for large projects. Summarize what was installed and remind the user to restart the IDE.

## Prerequisites & Connection Test

**Prerequisites:** Only **Godot 4 (Standard edition)** and **Antigravity IDE** are needed beforehand.

**Connection Test:** In a new chat, ask: _"Check my Godot version with Godot MCP."_ Seeing your version confirms everything is ready.

| STEP 1 | STEP 2 | STEP 3 |
| --- | --- | --- |
| **Create a Godot Project** | **Open Folder in IDE** | **Build Together** |
| Create a new project in Godot 4 (e.g., `MyFirstGame`). | In Antigravity IDE, open the same folder via `File → Open Folder`. | Write `.gd` scripts with AI, inspect scenes in Godot, and test with **F5**. |

## 1. Godot + Code Connection Pack (Game Development)

| Tool / Skill | What It Does for Godot |
| --- | --- |
| **godot-tools** (IDE Extension) | Syntax highlighting, autocompletion, and Language Server connection for `.gd` (GDScript) files. Set port to `6005` for Godot 4. |
| **Godot MCP** (Antigravity + Claude) | Allows AI to launch the Godot editor, create scenes/nodes, run your game, and read live debug output. |
| **Godot Game Dev Coach** (Antigravity Plugin) | Interactive Q&A coach for GDDs (including modular GDD Vaults), roadmaps, sprints, canon/lore, and step-by-step Godot 4 building. |
| **godot-gdscript-patterns** (Antigravity + Claude) | Ensures AI writes clean Godot 4 GDScript (typed variables, signals, resources, state machines) instead of outdated Godot 3 syntax. |
| **Godot 4 Core Skills (7)** (Antigravity + Claude) | `game-feel`, `godot-ui-control`, `godot-nodes-scenes`, `godot-signals-groups`, `godot-physics`, `godot-animation`, and `godot-resources` — complete Godot 4 architecture, physics, UI, animation, and juice. |
| **GodotPrompter** (Claude Code) | 50+ Godot 4.x skills and 9 specialist agents (`game-architect`, `game-dev`, `code-reviewer`, `ui-designer`, `shader-author`...). |

## 2. General AI Superpowers (Useful in Every Project)

| Skill / MCP | Why You Should Install It |
| --- | --- |
| **find-skills** (Antigravity + Claude) | Finds and installs community skills from `skills.sh` with a single command whenever you need a new capability. |
| **ponytail** (Antigravity + Claude) | Prevents over-engineered, bloated code; keeps solutions minimal, readable, and easy to maintain. |
| **caveman** (Antigravity + Claude) | Trims conversational filler to save 65–75% tokens without degrading code quality (`/caveman lite` recommended). |
| **vscode-pdf** (IDE Extension) | `tomoki1207.pdf` — Read GDDs, course PDFs, and reference guides inside Antigravity IDE / VS Code. |
| **codebase-memory-mcp** (Optional • Advanced) | Indexes large codebases (150+ languages including GDScript) into a local SQLite knowledge graph, dramatically reducing token usage. |

## 3. Essential In-Godot Addons (Asset Store — Per Project)

Install these inside each Godot project via the **Asset Store** tab (AssetLib before Godot 4.7) into `addons/`, then enable them under `Project → Project Settings → Plugins`:

| Addon | What it does |
| --- | --- |
| **Phantom Camera** | Smooth character follow, zoom, camera transitions, and screen shake. |
| **Dialogue Manager** | NPC conversations and branching dialogue systems. |
| **Sound Manager** | Manage music and SFX cleanly with one-line GDScript calls. |
| Smooth character follow, zoom, camera transitions, and screen shake. | NPC conversations and branching dialogue systems. | Manage music and SFX cleanly with one- line GDScript calls. |

## 4. Golden Tip: Preserving Context & Tokens in Long Sessions (No Plugin Needed)

**The session note + `/clear` Technique**

When a chat gets very long and AI starts losing context (or to save tokens), ask AI to write these 6 items into `production/session-state/active.md`: **1. Goal • 2. Current status • 3. Relevant files • 4. Changes made • 5. What didn't work & why • 6. Next step.** Then run `/clear` (or open a new chat) and send: _"Read `production/session-state/active.md`, inspect the current files, and continue from the next step."_

## 5. Godot Game Dev Coach Plugin (GitHub & One-Command Install)

**Godot Game Dev Coach — Official GitHub Repository GitHub Link: https://github.com/mzeynepsude/godot-game-dev-coach**

```
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```
