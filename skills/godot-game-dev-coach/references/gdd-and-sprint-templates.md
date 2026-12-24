# GDD, Roadmap, Sprint & Handoff Templates

Use these templates inside `docs/` (alongside an empty `docs/.gdignore` file so Godot's FileSystem panel stays uncluttered) so every game project starts organized, realistic, and easy to build in Godot 4.

---

## 1. Single-File GDD (`docs/GDD.md` — Best for Game Jams & Small Projects)

```markdown
# <Game Title> — Game Design Document (GDD)

- **Genre & Perspective:** <e.g., 2D Top-Down Action Roguelite>
- **Platform:** <PC / Web / Mobile>
- **Target Scope & Timeline:** <e.g., 4-week solo prototype, 5 hrs/week>
- **One-Sentence Hook:** <What makes this game immediately interesting?>

## 1. Core Gameplay Loop (30-Second Loop)
1. **Observe / Explore:** <What the player sees or decides>
2. **Act:** <Core verb — jump, dash, craft, negotiate, shoot>
3. **Feedback & Reward:** <Immediate juice + progression reward>
4. **Repeat / Escalate:** <How tension or variety increases>

## 2. Core Mechanics & Controls
| Action | Input (Godot InputMap) | Gameplay Behavior |
| :--- | :--- | :--- |
| Move | `move_left/right/up/down` | <Speed, acceleration, feel> |
| Primary Action | `action_primary` | <Cooldown, range, effect> |

## 3. Progression & Win/Lose Conditions
- **Win / Goal:**
- **Lose / Fail State:**
- **Progression:**

## 4. Narrative, Tone & Art/Audio Direction
- **Setting & Tone:**
- **Art Style:** <Pixel art, flat vector, low-poly 3D, greybox first>
- **Audio Mood:**

## 5. Godot 4 Technical Architecture
- **Folders:** `scenes/`, `scripts/`, `assets/`, `resources/`, `docs/` (match the project's layout if it already has one)
- **Main Scenes:** `scenes/main.tscn`, `scenes/player.tscn`, `scenes/levels/level_01.tscn`, `scenes/ui/hud.tscn`
- **Autoloads (Singletons):** `GameManager`, `EventBus` (only if truly global)
- **Custom Resources (`.tres`):** <e.g., `WeaponData`, `EnemyStats`, `DialogueNode`>

## 6. Scope Guard — MoSCoW Prioritization (Industry Standard)
- **Must-Have (MVP — required for M1 playable):**
  - [ ] <Core movement + 1 primary mechanic>
  - [ ] <1 test level + win/lose loop>
- **Should-Have (important, can slip to next sprint if needed):**
  - [ ] <Minimal HUD + basic audio feedback>
- **Could-Have (nice polish if time permits):**
  - [ ] <Extra juice, screen shake, particle effects>
- **Won't-Have (this milestone — parked in Backlog to prevent scope creep):**
  - [ ] <Extra bosses, cosmetics, skill trees, multiplayer, etc.>
```

---

## 2. Modular GDD Vault (`docs/gdd/` — Inspired by GameScrye)

For larger or story-heavy projects, replace the single GDD with a modular **Elements → Categories → Attributes** folder:

```text
docs/gdd/
├── overview.md         # Hook, pillars, core loop, MVP scope
├── mechanics/          # One card per core system (movement.md, combat.md)
├── characters/         # Character sheets (linked to canon-templates.md)
├── locations/          # Biomes, levels, hubs
├── items/              # Weapons, collectibles (maps 1:1 to Godot .tres Resources)
└── ui/                 # HUD, menus, flowcharts
```

Each Element card includes a compact **Attributes** table (name, stats, tags, status `[CANON]`/`[DRAFT]`, Godot `Resource` path).

---

## 3. Milestone Roadmap (`docs/ROADMAP.md`)

```markdown
# <Game Title> — Production Roadmap

- **Weekly Budget:** <X hours/week>
- **Target Demo Date:** <Date>

| Milestone | Goal | Playable Proof (`F5` Check) | Target |
| :--- | :--- | :--- | :--- |
| **M1 — Greybox Prototype** | Core loop with placeholder shapes | Player moves, performs core action, can win/lose | Week 1–2 |
| **M2 — Vertical Slice** | 1 complete polished level/loop | Playable start-to-finish with basic UI & SFX | Week 3–4 |
| **M3 — Alpha** | All core systems & content | Full progression, save/load, narrative wired | Week 5–6 |
| **M4 — Beta & Polish** | Juice, bug fixes, export | Clean Windows/Web export, zero blocker bugs | Week 7–8 |
```

---

## 4. Sprint Plan (`docs/SPRINT_01.md`)

```markdown
# Sprint 01 — <Short Sprint Name>

- **Milestone:** M1 — Greybox Prototype
- **Duration:** <e.g., 1 week / 6 hours>
- **Sprint Goal:** <One concrete sentence>

## Tasks (1–3 hours each — `P0` Blocker/Core, `P1` Sprint Goal, `P2` Polish/If Time)
Status: `TODO → IN PROGRESS → IMPLEMENTED (not tried yet) → TESTED → DONE`. Tick the box only at `DONE`.

- [ ] `TODO` **[P0] T1:** Create project folder structure and InputMap actions → `project.godot`
- [ ] `TODO` **[P0] T2:** Build `player.tscn` (`CharacterBody2D`) with typed movement script → `scenes/player.tscn`, `scripts/player.gd`
- [ ] `TODO` **[P1] T3:** Build greybox test arena with collisions → `scenes/levels/test_arena.tscn`
- [ ] `TODO` **[P2] T4:** Add basic placeholder sound or camera smoothing → `scenes/player.tscn`

## Definition of Done (DoD)
- Pressing `F5` launches `test_arena.tscn`, player moves smoothly without snagging, and zero errors appear in the Godot Debugger.
```

---

## 5. Long-Session Continuity (`handoff.md`)

```markdown
# Session Handoff

**Last closed:** <date> · **Sprint / milestone:** <current ones>

1. **Goal:** <What we are trying to accomplish right now>
2. **Current Status:** <What is working, what is in progress, what is not tested, what waits for a decision>
3. **Relevant Files:** <Exact paths to key `.tscn`, `.gd`, `docs/` files>
4. **Changes Made:** <Summary of completed edits, and which documents were updated (sprint, roadmap, GDD…)>
5. **What Didn't Work & Why:** <Dead ends or bugs to avoid repeating>
6. **Next Step:** <The exact single next task to resume with>
```

---

## 6. Playtest & First Release Checklist (Lightweight — Export / itch.io)

```markdown
# Playtest & Release Checklist — <Game Title>

## 1. Playtest (about 5 Players)
- [ ] Watch players try the game **without explaining the controls first**
- [ ] Note top 3 moments where players got confused or stuck
- [ ] Fix blocker issues only (park big new features in Backlog)

## 2. Basic Sanity Polish
- [ ] Clear title / start action and easy restart after game over
- [ ] Controls visible in-game or on the page description
- [ ] Master volume / mute works cleanly
- [ ] Zero crash/blocker errors in Godot Debugger

## 3. Godot 4 Export
- [ ] Install Export Templates (`Editor → Manage Export Templates`)
- [ ] Export target build (Web HTML5 and/or Windows `.exe`)
- [ ] Run and test the exported build **outside** the Godot Editor

## 4. Minimal itch.io / Share Page
- [ ] Title + one-sentence hook
- [ ] Controls list + known issues (if prototype)
- [ ] 3 clear gameplay screenshots (or 1 short GIF)
- [ ] Simple cover image (`630×500` recommended for itch.io)
```
