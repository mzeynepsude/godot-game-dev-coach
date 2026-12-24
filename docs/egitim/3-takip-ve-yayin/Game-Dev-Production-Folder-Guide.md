# The Production Folder Guide

Not the game itself, but keeping track of making it

**What does production mean?** The work of managing how and when the game gets made. The person in charge is the **producer**. In a team of one, that is you too.

**Is the folder required?** No. It is created with the first devlog entry or session note. But if you keep a devlog, its place is the same in every project: `production/devlog.md`

## 1. What does a producer keep track of?

| What? | Where is it? | Question it answers |
| --- | --- | --- |
| **Tasks and their priorities** | `todo.md` | What is next, and what comes first? |
| **Big pieces of work (epics)** | `epics/` | Which big part are we building? |
| **Test results and proof** | `qa/` | How do we know that it works? |
| **Work done and decisions** | `devlog.md` | What did we do, and why? |
| **Session note** | `session-state/` | Where did we stop? |

## 2. Which folder is for what?

| Folder | Question it answers |
| --- | --- |
| `design/` | What will the game be like? |
| `scripts/` `scenes/` `assets/` | The game itself |
| `production/` | How do we run this work? |
| `archive/` | What did older versions look like? |

## 3. Which document goes where?

**Claude Code Game Studios (CCGS)** is a ready-made studio layout for big games. If you use it, some documents move; the devlog and the session note stay where they are.

| Document | Without CCGS | With CCGS |
| --- | --- | --- |
| **Devlog** | `production/devlog.md` | `production/devlog.md` |
| **Session note (where we stopped)** | `production/session-state/active.md` | `production/session-state/active.md` |
| **Rules of the game (GDD)** | `docs/GDD.md` | `design/gdd/` |
| **This week's work (sprint)** | `docs/SPRINT_02.md` | `production/sprints/` |
| **Roadmap** | `docs/ROADMAP.md` | `production/milestones/`, `production/epics/` |

## 4. Rules that keep it tidy

- **Each file answers one question.** If it starts to answer two, split it.
- **Sort tasks by task and the devlog by date.** In a long project, split the devlog by month: `devlog/2026-12.md`
- **Do not create empty folders.** A small game only needs `devlog.md`; the rest comes as the work grows.
- **Add a** `.gdignore` **file.** Then Godot does not try to import this folder.

## 5. Is this an industry standard?

No. Every team keeps track of its work, but the folder name is not a shared rule. Many teams use Jira, Trello or Notion for this. The layout here is a suggestion for people who want to keep it in Git together with the game.

**What else does “production” mean?** In games, the **stage of making the game** that follows pre-production; on the web, the **live version** that users see.

## Godot Game Dev Coach: how to use it

Say **“Let's wrap up”** and the coach adds the day's entry to the devlog.

Say **“Where did we leave off?”** and it reads the plan and the latest entries, then names the next step.
