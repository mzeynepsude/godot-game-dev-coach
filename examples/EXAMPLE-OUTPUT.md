# Example Output

This is a shortened example of what the coach produces after two discovery
rounds. A real session writes these files into the user's `docs/` folder and
keeps refining them as the prototype grows.

> **Not a template.** The genre, mechanics, scope and wording here are a single
> illustrative case. The coach adapts its questions and output to each project;
> do not copy these specifics. This file is documentation for humans — it is not
> loaded by the skill.

Input: *"I want to make a small 2D game. I know a little Python and have about
4 hours a week."*

---

## `docs/GDD.md`

# Lumen Drift — Game Design Document

- **Genre & Perspective:** 2D top-down arcade / collect-and-survive
- **Platform:** PC (Windows), later Web
- **Target Scope & Timeline:** 4-week solo prototype, 4 hrs/week
- **One-Sentence Hook:** Steer a fragile light through a dark maze while its
  battery drains — every pickup buys a few more seconds.

## 1. Core Gameplay Loop (30-Second Loop)

1. **Observe:** Dark rooms, faint outlines, one visible battery cell.
2. **Act:** Move toward the cell; the light radius shrinks over time.
3. **Feedback:** Pickup flashes, radius expands, score ticks up.
4. **Escalate:** New cells spawn farther away; the room gets darker.

## 2. Core Mechanics & Controls

| Action | Input (Godot InputMap) | Gameplay Behavior |
| :--- | :--- | :--- |
| Move | `move_left/right/up/down` | 180 px/s, light acceleration, no dash |
| Pause | `pause` | Opens a minimal pause panel |

## 3. Progression & Win/Lose Conditions

- **Win / Goal:** Collect 10 cells without the battery hitting zero.
- **Lose / Fail State:** Battery reaches zero → light dies, run ends.
- **Progression:** Each cell adds 8 seconds; best score is kept in `user://`.

## 4. Narrative, Tone & Art/Audio Direction

- **Setting & Tone:** Abandoned lighthouse tunnels, quiet and tense.
- **Art Style:** Greybox first; flat shapes with one warm light color.
- **Audio Mood:** Low hum, soft pickup chime, no music in the first sprint.

## 5. Godot 4 Technical Architecture

- **Main Scenes:** `scenes/main.tscn`, `scenes/player.tscn`, `scenes/levels/level_01.tscn`, `scenes/ui/hud.tscn`
- **Autoloads:** `GameManager` (score, battery, scene restart)
- **Custom Resources:** `CellData` (spawn weight, battery value)
- **InputMap:** `move_left`, `move_right`, `move_up`, `move_down`, `pause`
- **Physics Layers:** `1 = World`, `2 = Player`, `3 = Pickups`

## 6. Scope Guard — MoSCoW

- **Must-Have (M1 Greybox):**
  - [ ] Player movement with a shrinking light radius
  - [ ] Cells that spawn and add battery time
  - [ ] Lose state and restart
- **Should-Have:** Minimal HUD (battery bar, score)
- **Could-Have:** Pickup flash, screen shake, ambient hum
- **Won't-Have (this milestone):** Enemies, multiple levels, menus

---

## `docs/ROADMAP.md` (excerpt)

| Milestone | Goal | Exit check |
| :--- | :--- | :--- |
| **M1 Greybox** | 30-second loop playable | Move, collect, lose, restart in `F5` |
| **M2 Vertical Slice** | Feel + one polished room | Battery bar, pickup feedback, stable 60 FPS |
| **M3 Alpha** | 3 rooms, score persistence | Full run start → win/lose → restart |
| **M4 Beta & Polish** | Audio, pause, export | Windows build runs outside the editor |

---

## `docs/SPRINT_01.md`

**Goal:** A greybox room where the player moves and the light drains.

**Definition of Done:** Press `F5`, move with WASD/arrows, watch the light
shrink, and lose the run when it reaches zero.

### P0 — required for the core loop

- [ ] Create `main.tscn` with `Player` (`CharacterBody2D`) and `Camera2D`
  — deliverable: `scenes/main.tscn`, `scripts/player.gd`
- [ ] Add `move_*` actions to InputMap and typed movement in `player.gd`
  — 180 px/s, `move_and_slide()`, no Godot 3 syntax
- [ ] Add `GameManager` autoload with `battery := 20.0` and `_process` drain
  — deliverable: `scripts/game_manager.gd`
- [ ] Emit `battery_empty` → stop input and show a restart prompt
  — signal up to `main.gd`

### P1 — main sprint goal support

- [ ] `PointLight2D` on the player with radius driven by `battery`
- [ ] 5 pickup cells that add 8 seconds, spawned in `level_01.tscn`

### P2 — polish if time permits

- [ ] Pickup flash via a short `Tween`
- [ ] Best score in `user://score.cfg`

### Next session's first step

Run `F5`, confirm the light drains and the run ends, then add the battery bar
to `hud.tscn`.

---

## What the coach does *not* do

- It does not dump a 40-page GDD before the first prototype.
- It does not write code without a short plan of what and why.
- It does not force every detail to be decided: `[TBD / Later]` is valid.
