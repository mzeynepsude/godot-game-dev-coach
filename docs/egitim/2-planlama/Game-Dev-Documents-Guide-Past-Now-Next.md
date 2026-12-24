# Game Development Documents Guide

Past, now and next: which information goes in which document?

**Why it matters:** when each document covers one time only, you find things quickly. If the old rule, the new rule and future ideas share a page, nobody knows which one is valid.

## 1. Which document answers which question?

| Time | Document | Question it answers |
| --- | --- | --- |
| **Past** | **Development log (devlog)** | What did we do on which day? |
| **Past** | **Decision log** | What did we choose or drop, and why? |
| **Past** | **Changelog** | What changed for the player in this version? |
| **Now** | **GDD, story documents** | What are the rules of the game today? |
| **Now** | **Sprint, session note** | What are we doing now, and where did we stop? |
| **Next** | **Roadmap** | Which big stages are coming? |
| **Next** | **Backlog** | Which ideas might we do later? |

## 2. What to do when a decision changes

- **GDD: only the new rule.** “The player jumps once.” Remove the old rule; do not write “it used to be 2”.
- **Log: the old rule and the reason.** “Double jump removed (2 → 1). Why: levels were too easy.” If the idea returns in three months, the reason is here.

## 3. Folder tree

| Time | Where | What it holds |
| --- | --- | --- |
| **Now** | `production/session-state/active.md` | Where did we stop? |
| **Now** | `docs/GDD.md` | The rules of the game today |
| **Now** | `docs/SPRINT_02.md` | This week's work |
| **Next** | `docs/ROADMAP.md` | Coming stages |
| **Next** | `docs/BACKLOG.md` | Ideas parked for later |
| **Past** | `production/devlog.md` | What was done and decided, and why |
| **Past** | `docs/history/sprints/` | Finished sprints |

In a solo game the development log and the decision log can share one file: `devlog.md`. Do not create every document on day one; add each when you need it.

## 4. What does a version number say? (for information)

| Version | What it says |
| --- | --- |
| 0.1.0 | First playable try |
| 0.2.0 | A new feature, such as an inventory |
| 0.2.1 | Only a bug was fixed |
| 1.0.0 | The first full release of the game |
| 1.1.0 | A new level added after release |

**Big change . new feature . bug fix.** A common method; studios may use it differently. Do not worry about the number: you do not need one until you share the game.

## With Godot Game Dev Coach

Say **“let's wrap up”** and the coach drafts the day's entry and offers to update documents that are out of date. Say **“where did we leave off?”** and it reads the plan and the last three log entries, then names the next step.
