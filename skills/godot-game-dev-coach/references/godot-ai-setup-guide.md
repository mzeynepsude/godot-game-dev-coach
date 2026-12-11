# Godot + AI: Recommended Plugins & Skill Pack

*Curated setup guide for Godot 4 + AI-assisted game development with Antigravity (and optionally Claude Code) and Godot 4.*

---

## Quick Setup (For Developers & Students)

With **Godot Game Dev Coach** installed, simply ask your AI assistant:

> *"Set up my Godot 4 + AI tools, MCP server, and recommended skills."*

## Download & Asset Links

**Engine & IDE**
- Godot 4 (Official — Standard): <https://godotengine.org/download/>
- Godot (Steam): <https://store.steampowered.com/app/404790/Godot_Engine/>
- Godot (Epic Games): <https://store.epicgames.com/p/godot-engine>
- Antigravity IDE: <https://antigravity.google/>

**Free 2D / 3D assets**
- Kenney (2D/3D, CC0): <https://kenney.nl/assets>
- Poly Pizza (3D): <https://poly.pizza>
- Quaternius (low-poly 3D): <https://quaternius.com>

**Optional third-party API**
- Evren API (free tier, 15M tokens): <https://evren.ssyz.org.tr> — not affiliated with this project; review its terms and limits before use.

---

## Step-by-Step Setup Instructions (For AI Assistants)

Install **only** the curated Godot + AI stack below. Do not install unrelated plugins (Canva, Vercel, SEO, marketing, Google Workspace, etc.) during initial setup. **Do not install Claude Code unless the user explicitly asks for it** — Antigravity alone is sufficient.

> **Safety check before installing.** Everything below except the coach itself is a
> third-party package or extension (`@coding-solo/godot-mcp`, `godot-tools`,
> `vscode-pdf`, external skill repositories). None of them are audited or endorsed
> by this project, and global npm installs may run package scripts. Name each tool,
> say what it does, and get explicit confirmation before running an install command
> or editing `settings.json` / MCP configuration. This repository itself ships no
> executable code.

### 0. Install Godot 4 and Create a Project

Do this **before** any AI tooling:

- Confirm Godot 4 (Standard) is installed: run `godot --version`, or try opening the editor.
- If missing, download the Standard edition from <https://godotengine.org/download/> (Steam: <https://store.steampowered.com/app/404790/Godot_Engine/>, Epic: <https://store.epicgames.com/p/godot-engine>). On Windows, `winget install Godot.Godot` also works.
- Launch Godot → **New Project** → name it (e.g. `MyFirstGame`) → **Create & Edit**.
- Open the same project folder in the IDE (`File → Open Folder`).
- **Verify:** the editor opens with an empty scene and `F5` is available. Only then continue.

### 1. Check Node.js and Git
- Run `node -v`, `npm -v`, and `git --version` (Git is required for cloning skills and plugins).
- If missing, ask the user for confirmation and install:
  - **Windows (Node.js):** `winget install OpenJS.NodeJS.LTS --accept-package-agreements --accept-source-agreements`
  - **Windows (Git):** `winget install Git.Git --accept-package-agreements --accept-source-agreements`
  - **macOS:** `brew install node git` (or `xcode-select --install` for Git)
- Refresh `PATH` after installation and verify versions. On Windows PowerShell, use `npm.cmd` / `npx.cmd` if execution policy blocks `.ps1` scripts. If `winget` / `brew` is unavailable, share `https://nodejs.org` and `https://git-scm.com`.

### 2. IDE Extensions & Port 6005 Fix
Install via CLI (on Windows, Antigravity CLI is typically at `%LOCALAPPDATA%\Programs\Antigravity IDE\bin\antigravity-ide.cmd`; for VS Code use `code`) or Extensions panel (`Ctrl+Shift+X`):
- **`godot-tools`** (`geequlim.godot-tools`) — GDScript syntax highlighting, autocompletion, and Godot Editor Language Server connection.
  - **Important Godot 4 Fix:** `godot-tools` defaults to port `6008`, whereas Godot 4's Language Server runs on port **`6005`**. Add `"godotTools.lsp.serverPort": 6005` to the IDE's user `settings.json` (e.g. `%APPDATA%\Antigravity IDE\User\settings.json` on Windows) so it connects cleanly without port errors.
- **`vscode-pdf`** (`tomoki1207.pdf`) — Open and read GDDs, course PDFs, and guides directly inside the IDE.
- **Claude Code (Optional — only if requested):** Install `anthropic.claude-code`; if `claude --version` is missing, use the official native installer — Windows PowerShell: `irm https://claude.ai/install.ps1 | iex`; macOS/Linux/WSL: `curl -fsSL https://claude.ai/install.sh | bash`. (The old `npm install -g @anthropic-ai/claude-code` method is deprecated; if it is present, remove it with `npm uninstall -g @anthropic-ai/claude-code` to avoid conflicts.)

### 3. Godot MCP (`@coding-solo/godot-mcp` — Live AI ↔ Godot Bridge)
- Install globally: `npm install -g @coding-solo/godot-mcp`
- Locate the user's Godot 4 executable (Steam / Epic / local folder) and configure `GODOT_PATH`.
- Register it under the name `godot` in Antigravity (`~/.gemini/config/mcp_config.json`) — and in Claude Code (`user` scope pointing to `node .../build/index.js`) if installed.
- Verify by running a quick Godot version check via the `godot` MCP server.

### 4. Curated Godot 4 & Productivity Skill Pack
Skip any skill already installed. If Claude Code is also installed and the user wants it synced, run a second pass with `--agent claude-code`:

```bash
npx -y skills add vercel-labs/skills --skill find-skills -g -y
npx -y skills add DietrichGebert/ponytail --skill ponytail -g -y
npx -y skills add JuliusBrussee/caveman --skill caveman -g -y
npx -y skills add wshobson/agents --skill godot-gdscript-patterns -g -y
npx -y skills add gamedev-skills/awesome-gamedev-agent-skills --skill game-feel --skill godot-ui-control --skill godot-nodes-scenes --skill godot-signals-groups --skill godot-physics --skill godot-animation --skill godot-resources -g -y
```
*(Optional on-demand skills from the same repo when needed: `--skill godot-shaders`, `--skill godot-3d-essentials`, `--skill godot-export`.)*

### 5. GodotPrompter (Only if Claude Code CLI is installed)
```bash
claude plugin marketplace add jame581/skillsmith
claude plugin install godot-prompter@skillsmith
```
*(Skip if Claude Code CLI is not installed.)*

### 6. Project-Specific Godot Addons & Optional Tools
- If the workspace contains a `project.godot` file, offer to help install recommended AssetLib addons into `addons/` (then enable via `Project → Project Settings → Plugins → Enable`):
  - **Phantom Camera** — Smooth character follow, zoom, camera transitions, and screen shake.
  - **Dialogue Manager** — NPC conversations and branching dialogue systems.
  - **Sound Manager** — Manage music and SFX cleanly with one-line GDScript calls.
- For larger codebases, optionally install `DeusData/codebase-memory-mcp` (local SQLite knowledge graph for 150+ languages including GDScript; reduces token usage on large projects).
- Finish with a concise summary of what was installed and remind the user to restart the IDE.

---

## Prerequisites & Connection Test
- **Prerequisites:** **Godot 4 (Standard edition)** and **Antigravity IDE**. If Godot is not installed, do **Step 0** above first.
- **Connection Test:** Open a new chat and ask: *"Check my Godot version with Godot MCP."* Seeing your Godot version confirms everything is wired up.

### 3-Step Workflow
1. **Create a Project in Godot 4** (e.g., `MyFirstGame`).
2. **Open the Same Folder in Antigravity IDE** (`File → Open Folder`).
3. **Build Together:** Write `.gd` scripts and scenes with AI, preview in Godot, and test with `F5`.

---

## Tool Reference Summary

### Game Dev Stack
| Tool / Skill | What It Does for Godot |
| :--- | :--- |
| **godot-tools** *(IDE Extension)* | GDScript syntax highlighting, IntelliSense, and Godot Editor LSP connection (set port to `6005` for Godot 4). |
| **Godot MCP** *(Antigravity + Claude)* | Lets AI launch the Godot editor, create scenes/nodes, run the project, and read live debug output. |
| **godot-gdscript-patterns** | Keeps AI writing modern Godot 4 GDScript (typed variables, signals, resources, state machines) instead of outdated Godot 3 syntax. |
| **godot-nodes-scenes & godot-signals-groups** | Clean scene-tree composition, reusable `.tscn` architecture, typed signals, and decoupled node communication. |
| **godot-physics, godot-animation & godot-resources** | Godot 4 2D/3D physics & layers, `AnimationPlayer`/`AnimationTree`/Tweens, and custom `Resource` (`.tres`) data design. |
| **game-feel & godot-ui-control** | `game-feel` adds hit-stop, screen shake, squash-and-stretch, and juice; `godot-ui-control` streamlines Godot `Control` menus and HUDs. |
| **GodotPrompter** *(Claude Code)* | 50+ Godot 4.x skills and 9 specialized agents (`game-architect`, `game-dev`, `code-reviewer`, `ui-designer`, `shader-author`, etc.). |

### General AI Productivity Stack
| Skill / MCP | Why It Helps |
| :--- | :--- |
| **find-skills** | Discovers and installs community skills from `skills.sh` on demand. |
| **ponytail** | Prevents over-engineered code; keeps solutions minimal, clean, and readable. |
| **caveman** | Cuts filler prose to save 65–75% tokens without degrading code quality (`/caveman lite` recommended). |
| **vscode-pdf** | View GDDs, course PDFs, and reference docs directly inside the IDE. |
| **codebase-memory-mcp** *(Optional)* | Indexes large codebases (including GDScript) into a local SQLite graph to cut token usage. |

---

## Golden Tip: Preserving Context in Long Sessions (`handoff.md` + `/clear`)

When a conversation gets long and AI starts losing context (or to save tokens):
1. Ask the AI to write these 6 items into `handoff.md`:
   1. **Goal**
   2. **Current status**
   3. **Relevant files**
   4. **Changes made**
   5. **What didn't work and why**
   6. **Next step**
2. Run `/clear` (or open a new chat) and send:
   > *"Read `handoff.md`, inspect the current files, and continue from the next step."*
