# Godot Game Dev Coach — Quick Guide

7 Coaching Modes, Example Prompts & One-Line Install • Google Antigravity & Claude Code

**How it works:** You never need to memorize mode numbers — just call **"Coach"** (or **"Koç"**) or describe what you want to do in your own language. On first activation it asks if you want coaching mode; if you say _No_, it enters Sleep Mode for the entire chat.

## The 7 Core Coaching Modes

| Mode | What It Does | Example Prompt |
| --- | --- | --- |
| **Mode 1:** GDD & Modular GDD Vault | Clarifies your idea with 2–3 focused questions; writes a single `GDD.md` or a GameScrye-inspired modular `docs/gdd/` Vault with a **MoSCoW** scope guard. | _"Ask me questions to design a 2D Godot game and write a GDD."_ |
| **Mode 2:** Roadmap & Sprint Plan | Splits your game into 4 milestones (Greybox → Vertical Slice → Alpha → Beta) and 1–2 week sprints with **P0 / P1 / P2** priorities. | _"I have 6 hours/week — create a milestone roadmap and Sprint 1 plan."_ |
| **Mode 3:** Narrative & Canon Audit | Separates `[CANON]` from `[DRAFT]`, creates character/world sheets, and runs **4-dimension contradiction audits** (❌ / ⚠️ / ✅). | _"Audit this new dialogue scene against my existing lore files."_ |
| **Mode 4:** Hands-On Godot 4 Building | Builds one slice at a time with clean folder/naming conventions (`snake_case` / `PascalCase`), typed GDScript, **F5** checks, and a **Git** safety net. | _"Let's build the player movement scene from Sprint 1 step by step."_ |
| **Mode 5:** Debugging & Session Note | Explains root causes while fixing bugs, reviews sprint progress, and writes a short session note (`active.md`) to reset long chats cleanly. | _"My jump script throws an error — explain why and help me fix it."_ |
| **Mode 6:** Godot + AI Setup & Update | Installs missing Node.js/Git, `godot-tools` (port `6005`), Godot MCP, 7 core Godot 4 skills, and Asset Store addons; updates itself on request. | _"Set up my Godot 4 + AI tools" / "Update the coach plugin."_ |
| **Mode 7:** Playtest & First Release | Lightweight 4-step checklist when your build is playable: playtest with about five people, basic sanity polish, Godot 4 export test, and minimal **itch.io** share page. | _"My prototype is playable — how do I export and share it on itch.io?"_ |

**Install and update (Antigravity):** install or pull the latest version in one command:

```
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```

**Install for Claude Code:** install via the open Agent Skills CLI:

```
npx -y skills add mzeynepsude/godot-game-dev-coach --agent claude-code -g -y
```
