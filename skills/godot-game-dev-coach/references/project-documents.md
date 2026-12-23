# Project documents: past, now, next

Read this before creating a planning document, deciding where one belongs, or
writing to the development log. The tree of the game itself (`scenes/`,
`scripts/`, `assets/`) is in `SKILL.md`; this one is only for documents.

Printable guides for the user (Turkish and English, PDF and Markdown) are listed on
one page: [docs/egitim](https://github.com/mzeynepsude/godot-game-dev-coach/tree/main/docs/egitim). Offer the one that fits when its topic comes up: Git,
P0–P2 and MoSCoW, which document answers what, the `production/` folder, or devlog,
changelog, patch notes and postmortem.

## What matters most

A game needs these six things. The documents and methods are tools that serve them,
never the goal. Watch all six in every project, and when one is missing, name the
first gap and the smallest step that closes it.

| | Must-have | Tool that serves it | Warning sign |
| :--- | :--- | :--- | :--- |
| 1 | **A clear idea and core loop** | GDD | The user cannot say in one sentence what the player keeps doing |
| 2 | **A limited scope** | MoSCoW | New ideas keep coming in and nothing is left out |
| 3 | **An early playable version** | Roadmap, sprint, P0 / P1 / P2 | Weeks of documents or art, and nothing to play |
| 4 | **Testing**, by the user and then by others | `F5`, playtest | Tasks pile up as `IMPLEMENTED` |
| 5 | **A tidy project and a backup** | Godot folder tree, Git | Files scattered in `res://`, or no recent commit |
| 6 | **Finishing and sharing** | Export, itch.io | The build has never run outside the editor |

- 1, 2 and the folder tree come before the first scene; 4 and 5 then go on all the
  time. For a jam, a five-bullet GDD and one sprint are enough.
- **Do not let planning replace playing.** If the core loop is clear, go to the
  playable version even when the GDD still has gaps.
- Remind, do not block: say it once with the reason, then the user decides.
- The session note and devlog keep the work and its reasons from getting lost.
  Changelog, patch notes and postmortem come only when needed.

How to write the planning tools: [project-planning.md](./project-planning.md). The
folder tree is under "Godot 4 standards" in `SKILL.md`.

## The document tree

Every document answers one question about one time. If a file starts answering
two, split it.

```text
<project>/
├── handoff.md               # NOW   Where did we stop? Overwritten each time
├── production/
│   ├── .gdignore            #       Keeps Godot from importing this folder
│   └── devlog.md            # PAST  What did we do, decide and drop, and why?
└── docs/
    ├── .gdignore            #       Keeps Godot from importing this folder
    ├── GDD.md  (or gdd/)    # NOW   What are the rules of the game today?
    ├── CANON.md (or canon/) # NOW   What is true in the story world?
    ├── SPRINT_02.md         # NOW   What are we doing this week?
    ├── ROADMAP.md           # NEXT  Which big stages are coming?
    ├── BACKLOG.md           # NEXT  Which ideas are parked for later?
    └── history/
        └── sprints/         # PAST  Finished sprints
            └── SPRINT_01.md
```

- **Create a file only when it has something to hold.** A new game starts with the
  GDD and one sprint; the log starts at the first closing; canon and backlog come
  when the game needs them. Never create empty folders "for later".
- **An existing layout wins.** If the project already has its own folders or a log
  under another name, use those. Do not start a second one, and do not move files
  without asking.
- **The devlog has one place in every project: `production/devlog.md`.** Create the
  folder with the first entry; nothing else has to go in it. Only a log that already
  exists elsewhere (such as `docs/history/DEVLOG.md`) stays where it is.
- **Finished sprint:** when the next one starts, offer to move the old file to
  `docs/history/sprints/`, so that the one in `docs/` is always the current one. Fix
  links that pointed to it. Unfinished tasks go to the new sprint or the backlog.

## Why the past has its own place

The GDD shows only what is true **now**. If the old rule stays beside the new one,
nobody knows which is valid. So when a decision changes something:

1. Change the rule in the GDD (or canon), without "it used to be…".
2. Write one line in the log: what changed, from what, and **why**.

Git keeps every old version, but seldom the reason. The log keeps the reason.

## The development log (`production/devlog.md`)

Newest entry on top, one per working day, a few lines, in the user's language. The
title stays "Devlog" in every language, because that is the industry's word; the
labels are translated (Turkish: Yapılan, Karar, Neden, İşe yaramayan, Denenmedi):

```markdown
# Devlog

## 2026-12-19 · Sprint 02
- **Done:** Doors open with the interact key
- **Decision:** Double jump removed (was 2 jumps, now 1). **Why:** levels became too easy
- **Did not work:** Opening doors with physics; the door shook
- **Not tested:** Door sound
```

- Leave out lines that have nothing to say. No entry for a day without work.
- Second closing on the same day: add to that day's entry.
- **Never rewrite an old entry.** If a decision is reversed, write a new one that
  says so and names the date of the old one.
- Write a reason only if the user gave it or it is in the files. If it is missing,
  ask once; if they do not know, write "reason not noted".
- It is not a copy of the commits or the sprint: name the result, not every file.
- **Reading:** when picking up, read only the last three entries. Search the whole
  log when an old idea comes back ("should we add double jump?"), and say what was
  decided then and why before recommending anything.
- Over about 300 lines, offer to move past years or months to
  `production/devlog_<year>.md`.
- **No log yet in a running project:** start with today. Offer once to write one
  short "Before this log" entry from Git; never invent reasons for old decisions.

Player-facing release notes (`CHANGELOG.md`) are a different document: they say
what changed for the player in a version. Start them at the first public build.

## Projects with their own document layout

If the project already uses its own planning layout (such as a studio template
with `project.yaml`), do not create this `docs/` tree — follow the project's
existing layout. If it has no log yet, start one in `production/devlog.md`. If the
optional `godot-game-dev-coach-studio` add-on is installed, use its studio
document rules.
