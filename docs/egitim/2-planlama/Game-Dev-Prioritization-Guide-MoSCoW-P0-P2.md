# Game Dev Prioritization Guide

Game Industry Standards: MoSCoW (GDD & Milestones) and P0 / P1 / P2 (Sprints & Bug Tracking)

**Why does this matter?** The #1 trap in game development is trying to build every cool idea at once (_scope creep_). Professional indie and AAA studios (using Jira, HacknPlan, or Linear) rely on two simple standards to stay focused: **MoSCoW** and **P0 / P1 / P2**.

## 1. For GDD & Milestone Scope: The MoSCoW Method

| Level | What It Means | Godot 4 Game Example |
| --- | --- | --- |
| **Must-Have** | Without this, the game or milestone **does not work**. Mandatory for the first playable (MVP). | Player movement (`CharacterBody2D`), core jump/attack mechanic, 1 test arena, and win/lose loop. |
| **Should-Have** | Important, but can slip to the next sprint without breaking the core playable build. | Minimal HUD (health/score bar), basic SFX feedback, simple Pause menu. |
| **Could-Have** | Nice-to-have polish or extras added only if time permits. | Screen shake, extra particle effects, alternate player color skins. |
| **Won't-Have** (this phase) | Consciously kept **out of scope** for this milestone and parked in the Backlog. | Online multiplayer, 10 extra bosses, cosmetic shop, massive skill tree. |

## 2. For Sprint Tasks & Bug Tracking: P0 / P1 / P2

| Priority | What It Means | Example Task / Bug |
| --- | --- | --- |
| **P0 • Blocker** | **Critical:** Game-breaking crash/bug or a task required for the core gameplay loop. Fixed first. | Game crashes on `F5`; player falls through the floor; primary action does not trigger. |
| **P1 • High** | Main goal of the current sprint. Expected to be completed before the sprint ends. | Building the greybox arena (`test_arena.tscn`) and adding basic enemy patrol behavior. |
| **P2 • Normal** | Polish, minor tweaks, or cosmetics. Done if time allows; otherwise carried over to the next sprint. | Camera smoothing tweak, UI button hover sound, minor label alignment. |

## When to Use Which?

- **Big picture / GDD / Milestone scope:** `MoSCoW`

- **Weekly Sprint tasks & Bug lists:** `P0 / P1 / P2`

## Golden Rule (First Game)

Finish all **Must-Have** and **P0** items first so pressing `F5` gives you a real playable loop. Polish (`Could-Have` / `P2`) always comes second!

## Built Into Godot Game Dev Coach

**Godot Game Dev Coach** automatically applies **MoSCoW** scope guards when writing your GDD and **P0 / P1 / P2** priorities when building your weekly sprint plans.

Install: `agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach`
