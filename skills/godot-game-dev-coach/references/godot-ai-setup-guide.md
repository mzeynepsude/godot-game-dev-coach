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
- Evren API (Türkiye only — sign-in requires a Turkish e-Devlet account; free starter credits): <https://evren.ssyz.org.tr> — not affiliated with this project; review its terms and limits before use. Mention it only to users who can use e-Devlet.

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
- Check whether `node -v`, `npm -v`, and `git --version` are available (Git is needed for version control and cloning skills).
- If missing, direct the user to the official installers — Node.js LTS (<https://nodejs.org>) and Git (<https://git-scm.com>) — or let them run `winget install OpenJS.NodeJS.LTS` / `winget install Git.Git` (Windows) or `brew install node git` (macOS) themselves.

### 2. IDE Extensions & Port 6005 Fix
The user can install these from the Extensions panel (`Ctrl+Shift+X`):
- **`godot-tools`** (`geequlim.godot-tools`) — GDScript syntax highlighting, autocompletion, and Godot Editor Language Server connection.
  - **Important Godot 4 Fix:** `godot-tools` defaults to port `6008`, whereas Godot 4's Language Server runs on port **`6005`**. Show the user this setting to add to their IDE `settings.json` (and ask before editing it):
    ```json
    "godotTools.lsp.serverPort": 6005
    ```
- **`vscode-pdf`** (`tomoki1207.pdf`) — View GDDs, course PDFs, and guides inside the IDE.
- **Claude Code (Optional — only if requested):** Install the `anthropic.claude-code` IDE extension and follow Anthropic's official installation docs (<https://claude.ai/code>) to install the native CLI. (Avoid the deprecated global npm package.)

### 3. Godot MCP (`@coding-solo/godot-mcp` — Optional Live AI ↔ Godot Bridge)
- Third-party package; let the user review `@coding-solo/godot-mcp` on npm before installing (`npm install -g @coding-solo/godot-mcp`).
- Help the user locate their Godot 4 executable (`GODOT_PATH`) and show the MCP configuration entry to register under the name `godot` in their IDE's MCP settings (ask before editing config files).
- Verify by asking the assistant to check the Godot version via the `godot` MCP server.

### 4. Curated Godot 4 & Productivity Skill Pack (Optional)
Name each third-party repository so the user can review and choose which skills to install (skip any already installed):
- **Godot 4 core skills** (`gamedev-skills/awesome-gamedev-agent-skills`): `godot-nodes-scenes`, `godot-signals-groups`, `godot-physics`, `godot-animation`, `godot-resources`, `godot-ui-control`, `game-feel` *(optional on demand: `godot-shaders`, `godot-3d-essentials`, `godot-export`)*
- **GDScript patterns** (`wshobson/agents`): `godot-gdscript-patterns`
- **General productivity (optional):** `find-skills` (`vercel-labs/skills`), `ponytail` (`DietrichGebert/ponytail`), `caveman` (`JuliusBrussee/caveman`)

The user can install any chosen skill interactively with `npx skills add <owner/repo> --skill <name> -g` (and add `--agent claude-code` if syncing to Claude Code).

### 5. GodotPrompter (Optional — Claude Code CLI only)
If the user uses Claude Code and wants the `jame581/skillsmith` plugin (`godot-prompter`), let them review the repository first and install it from Claude Code's plugin marketplace.

### 6. Project-Specific Godot Addons & Optional Tools
- If the workspace contains a `project.godot` file, offer to help install recommended AssetLib addons into `addons/` (then enable via `Project → Project Settings → Plugins → Enable`):
  - **Phantom Camera** — Smooth character follow, zoom, camera transitions, and screen shake.
  - **Dialogue Manager** — NPC conversations and branching dialogue systems.
  - **Sound Manager** — Manage music and SFX cleanly with one-line GDScript calls.
- For larger codebases, optionally install `DeusData/codebase-memory-mcp` (local SQLite knowledge graph for 150+ languages including GDScript; reduces token usage on large projects).
- Finish with a concise summary of what was installed and remind the user to restart the IDE.

### 7. Studio, 3D Art & Music Pipeline (Optional — mostly Claude Code)

Offer these only when the game needs them. Name each repository, say what it
does, and confirm before installing; all are third-party and not audited by
this project.

**Check the hardware first.** Run `nvidia-smi` to see the GPU and its VRAM
before suggesting a local AI model. `microsoft/TRELLIS.2` (image → 3D) needs a
24 GB NVIDIA GPU; `htdt/godogen_assets` targets 12 GB on Linux. On smaller GPUs,
use free asset libraries or cloud generation instead.

| Need | Repository | How, and notes |
| :--- | :--- | :--- |
| Studio workflow | `Donchitos/Claude-Code-Game-Studios` | A project template, not a plugin: `git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git <game-folder>`, open Claude Code **in that folder**, run `/setup-engine godot <version>`, then `/start`. Needs Python 3, and Git Bash on Windows for its hooks. For multi-month or team games; overkill for jams. The coach then runs in **Studio mode** (see `SKILL.md`). |
| Engine traps & asset generation | `htdt/godogen` | Skills `engine-guide` and `asset-gen`: `npx skills add htdt/godogen`. Paid generation uses the user's own API keys as environment variables. |
| 3D modeling in Blender | `ahujasid/blender-mcp` (MCP for Blender) | Needs Blender installed (the Steam copy works; do not install a second one). Claude Code: `claude mcp add blender uvx mcp-for-blender`, then `uvx mcp-for-blender install-addon`; in Blender press `N` → **MCP for Blender** → **Start MCP Server**. Free models from Poly Haven, Sketchfab and Poly Pizza; AI-generated models through Meshy, Tripo or Hyper3D (API key or credits). |
| Blender pipeline skills | `arjun988/blender-skills` | 95 skills under `.claude/skills/`; copy only what the game needs (e.g. `references`, `blender-director`, `fantasy-worlds`, `prop-artist`, `godot-export`). Export to Godot as GLB. |
| Music | `ACE-Music/ACE-Step-1.5` | Local and free. Clone, `uv sync`, `uv run acestep` (web UI). With ≤6 GB VRAM it runs the 2B turbo model only (LM off, INT8 + CPU offload). Downloads several GB. No GPU: the free web version at acemusic.ai. |
| Pixel effects | `patch-gg/pixelfx` | 244 pixel-art effects plus a skill — 2D pixel-art games only. |
| Automated play-testing | `microsoft/playwright` | Lets the assistant open and test a game in the browser; mainly for web exports. |
| Alternative Godot MCP | `hi-godot/godot-ai` | Use one Godot MCP server, not two (step 3 already sets one up). |

**Not for Godot projects** (mention only if the user asks): `CoplayDev/unity-mcp`
(Unity), `EpicGames/unreal-engine-skills-for-claude-code-plugin` (Unreal),
`mrdoob/three.js` + `majidmanzarpour/threejs-game-skills` and `phaserjs/phaser`
(browser games), `dimforge/rapier` (Rust/JS physics; Godot has its own).
`WhiteTowerAI/ohmygame` and `ZSeven-W/dsh-game-studio` are standalone AI game
studio apps; `rehan-remade/universal-modder` modifies existing PC games.
`gamedev-skills/awesome-gamedev-agent-skills` is the source of the core skill
pack in step 4.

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
| **Claude Code Game Studios** *(Claude Code)* | Project template with 49 studio agents and 70+ workflow commands; you are the game director and the coach runs the studio for you as assistant director. |
| **MCP for Blender + blender-skills** | AI builds, downloads or generates 3D models in Blender and exports GLB for Godot. |
| **godogen** | Engine traps, headless screenshots/video capture, and image/3D/audio asset generation. |
| **ACE-Step 1.5** | Free local music generation (≤6 GB VRAM: light mode). |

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
