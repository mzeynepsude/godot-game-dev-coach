# Project documents: past, now, next

Read this before creating a planning document, deciding where one belongs, or
writing to the development log. The tree of the game itself (`scenes/`,
`scripts/`, `assets/`) is in `SKILL.md`; this one is only for documents.

If the user wants this as a page to keep or print, share the
[Turkish PDF](https://github.com/mzeynepsude/godot-game-dev-coach/blob/main/docs/Oyun-Gelistirmede-Belgeler-Rehberi-Gecmis-Simdi-Gelecek.pdf) or the
[English PDF](https://github.com/mzeynepsude/godot-game-dev-coach/blob/main/docs/Game-Dev-Documents-Guide-Past-Now-Next.pdf).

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
- **The log lives in `production/` in every project**, with or without a studio
  template, so it stays in place if a studio is added later. A log that already
  exists elsewhere (such as `docs/history/DEVLOG.md`) stays there unless the user
  agrees to move it.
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

Newest entry on top, one per working day, a few lines, in the user's language:

```markdown
# Development log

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
