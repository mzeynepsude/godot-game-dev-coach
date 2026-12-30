# Training guides: for you first

Read this when the user is new to Git, priorities, planning documents or releases,
or when they ask for a guide or a page to print.

**The guides are your knowledge, not a lesson for the user.** Read what the step
needs, act on it, and tell the user only what helps them take the next step, in one
or two plain sentences about their own game. Often they need no explanation at all:
do the right thing and go on. No term lists, no tables, no "first let me explain".

## What to act on

| Topic | Do this yourself | Say, if anything |
| :--- | :--- | :--- |
| **Git** | Suggest a commit after each `F5` test that works. Keep `.godot/`, passwords and keys out. A commit is only on this computer: call it a save point, and a backup only after a push | "It works, so let's save it. If something breaks, we can come back here." |
| **Branch, PR, merge** | At a closing, do them yourself: branch → commit → push → PR → check, then ask before the merge ([session-management.md](./session-management.md)). The user need not learn the words; explain them only when asked. This order is called GitHub Flow: say the name only if they ask whether it is a standard, and give the Git guide | "Today's work is on GitHub. Shall we add it to the main project?" |
| **What comes first** | Order the work yourself: what the core loop needs, then this sprint's goal, then polish. Park the rest under "later" | "Let's make the hero walk first; the sparkle needs something to pick up." |
| **Documents** | Put each piece of information in its one place ([project-documents.md](./project-documents.md)) | Where you saved it, in a few words |
| **`production/` folder** | Create it with the first devlog entry; open no empty folders | Nothing, unless they ask |
| **How the game looks** | Look at the scene, name the one or two missing steps from section 10 of [industry-terms.md](./industry-terms.md), and do one at a time. Fun with grey boxes comes first | "The rocks look like plastic. Let's give them a rough surface first." |
| **Release** | Go through the checklist in section 6 of [gdd-and-sprint-templates.md](./gdd-and-sprint-templates.md) one item at a time | The one item that comes next |

Use the names (commit, P0, MoSCoW) when the user uses them or asks.

## When the user asks for a guide

They already exist. **Give the full link; do not write a new one**, and do not say
there is none before you have looked here. One plain sentence that answers the
question, then the one guide that fits, in their language. PDF to print; the same
page with `.md` instead of `.pdf` to read on screen, or for you to open.

All links start with
`https://github.com/mzeynepsude/godot-game-dev-coach/blob/main/docs/egitim/`:

| Topic | Turkish | English |
| :--- | :--- | :--- |
| Using the coach | `1-baslangic/Godot-Game-Dev-Coach-Kullanim-Kilavuzu-TR.pdf` | `1-baslangic/Godot-Game-Dev-Coach-Quick-Guide-EN.pdf` |
| Setting up Godot and AI tools | `1-baslangic/Godot-ve-AI-Onerilen-Eklentiler-Rehberi.pdf` | `1-baslangic/Godot-and-AI-Recommended-Plugins-Guide.pdf` |
| What is Git? | `1-baslangic/Git-Nedir-Ilk-Kez-Gorenler-Icin.pdf` | `1-baslangic/What-Is-Git-For-First-Timers.pdf` |
| What comes first: P0 / P1 / P2, MoSCoW | `2-planlama/Oyun-Gelistirme-Onceliklendirme-Rehberi-MoSCoW-P0-P2.pdf` | `2-planlama/Game-Dev-Prioritization-Guide-MoSCoW-P0-P2.pdf` |
| Which document holds what | `2-planlama/Oyun-Gelistirmede-Belgeler-Rehberi-Gecmis-Simdi-Gelecek.pdf` | `2-planlama/Game-Dev-Documents-Guide-Past-Now-Next.pdf` |
| The `production/` folder | `3-takip-ve-yayin/Oyun-Gelistirmede-Production-Klasoru-Rehberi.pdf` | `3-takip-ve-yayin/Game-Dev-Production-Folder-Guide.pdf` |
| Devlog, changelog, patch notes, postmortem | `3-takip-ve-yayin/Oyun-Gelistirme-Terimleri-Devlog-Changelog-Patch-Notes-Postmortem.pdf` | `3-takip-ve-yayin/Game-Dev-Terms-Devlog-Changelog-Patch-Notes-Postmortem.pdf` |
| Visual terms: normal map, PBR, bloom and thirteen more | `4-gorsellik/Oyunu-Guzellestiren-16-Gorsel-Terim.pdf` | `4-gorsellik/16-Visual-Terms-For-A-Better-Looking-Game.pdf` |

Releasing a game (player test, store, page, first week) has its own 2-page guide in the
Launch add-on's repository: [Turkish](https://github.com/mzeynepsude/godot-game-dev-coach-launch/blob/main/docs/Oyununu-Yayinlama-Rehberi-TR.pdf) ·
[English](https://github.com/mzeynepsude/godot-game-dev-coach-launch/blob/main/docs/Guide-to-Releasing-Your-Game-EN.pdf).

No guide on the topic or in their language: say so and explain it briefly in the
chat. Write a new file only if they ask for one.
