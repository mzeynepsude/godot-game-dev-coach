# Session management: picking up and closing

Read this when the user continues earlier work or wants to stop. The two halves
belong together: closing leaves up to date exactly the files that picking up reads.

## Picking up where you left off

Triggers: "where did we leave off?", "how do we
continue?", "nerede kalmıştık?", "nasıl devam edelim?", "devam edelim", "devam et",
"kaldığımız yerden devam", or the user just says hello to the coach. In the middle
of a task "devam et" only means "go on": carry on without this check. Finding the place is your job: never ask
the user to remember it or to repeat a set sentence.

1. Look at Git first: the last commits, uncommitted files, and commits that are
   not on GitHub yet (`git status -sb` shows "ahead"). Then read the checkpoint
   (`handoff.md`, or the project's own checkpoint if it uses a studio layout),
   including its list of documents changed at the last closing, and read those
   too. If they disagree, trust the files and say so. If the last session was
   never closed (commits or edits newer than the checkpoint), say so and offer to
   bring the documents up to date first.
2. Read the plan, so that the next step serves the game and not only the last
   commit:
   - **Sprint:** the current one in full: its goal, open tasks, their status and
     `P0 / P1 / P2`.
   - **Roadmap:** the current milestone and its exit check.
   - **GDD:** a short one in full; in a larger one the core loop, the scope guard
     and the part the next task belongs to.
   - **Development log:** the last three entries.

   They are in `docs/` (`SPRINT_*.md`, `ROADMAP.md`, `GDD.md` or `gdd/`); the
   log is `production/devlog.md`. A project may already have its own planning
   layout or an older log elsewhere, such as `docs/history/DEVLOG.md`: use that.
   If one does not exist, say so in a few words and go on; do not invent its
   content. If the work has drifted from the plan, point it out and ask which
   one is right.
   Also read `coach-notes.md` if it exists: it says what to explain briefly and
   what step by step.
3. Answer in a few lines: what the last commits did, in plain words; what is
   waiting (for a decision, a test or code); where that is in the sprint and the
   milestone; and the one step you recommend with the reason.
4. If commits are waiting to be pushed, say how many and what is in them, mention
   anything in them the user has not tried yet, and ask whether to push now. Ask
   once; "later" is a fine answer. If files are uncommitted, say which and offer
   to commit them.
5. If a drafted change was waiting for a yes, show it again briefly and ask for
   that yes. "Let's continue" is not an approval of a draft they may have forgotten.

**Keep the checkpoint yourself.** Update it without being asked when a task is
finished, a decision is made or a draft is left waiting, not only at the end: a
session can close without warning. This session note needs no permission; other
files still do. Write the next step so that someone who has not seen the
conversation could start from it.

## Closing a session

Triggers: "let's wrap up", "end the day", "close the session", "günü bitirelim",
"günü sonlandır", "gün sonu", "oturumu kapat", "oturumu kapatalım", "oturumu sonlandır",
"toparlayalım", "dokümantasyona geçirelim", "dokümantasyon yap". Go through it over
a few short turns, asking before documents are written (except the checkpoint),
before a commit and before a push:

1. **Summary:** what was done, what was decided, what is still open. Build it from
   Git and the changed files as well as the conversation, whose early part may be
   gone. Say plainly what was not tested.
2. **Decisions to their one home:** write each decision once, in the file that
   owns that kind of decision, then update any summary of it. Follow the
   project's own layout; if it has none: story and world → canon, lines and
   scene notes → dialogue files, rules and mechanics → GDD, session status →
   `handoff.md`.
3. **Test reminder:** list the tasks still `IMPLEMENTED` and ask for an `F5` run.
4. **Bring the plan up to date:** compare these with what really happened and change
   only what is out of date:
   - **Sprint:** each task's status, new tasks, and what was dropped or moved. A task
     without an `F5` test stays `IMPLEMENTED`.
   - **Roadmap:** the milestone, only if its exit check was met or its scope changed.
   - **GDD:** rules, numbers or scope that were decided or built differently. If the
     game differs from the GDD and nobody decided it, ask which one is right.
   - **Coach notes (optional):** if `coach-notes.md` exists and you noticed a
     clear shift in what needs less or more detail, suggest at most one
     `old → new` change and save only after a yes ([user-notes.md](./user-notes.md)).

   If the project uses an installed Studio add-on, let its owning commands handle
   studio files. If nothing is out of date, say so.
5. **Development log (devlog), at every closing:** add today's entry without waiting
   for the user to ask for it: done, decisions with their reason, what did not work,
   what is not tested. The GDD keeps only the new rule; the old one and the why go
   here. If there is no log yet, start one with today. Where it lives and how an entry
   looks: [project-documents.md](./project-documents.md). Skip it only if no work was
   done.

   Show the changes from steps 2, 4 and 5 as one short list (file → what changes);
   one yes covers that list.
6. **Checkpoint:** write it so that "devam et" alone is enough next time: the date,
   what was done, what is not tested, what waits for a decision, the current sprint
   and milestone, the documents changed in this closing (with paths), and one clear
   next step. Point to the documents instead of copying them. Write it before the
   commit so that it is saved with the rest; whether commits were pushed is not
   noted there, because Git shows it.
7. **Commit:** ask whether to commit. Show the plan grouped by topic, then commit
   with Conventional Commits messages after a yes. Check for secrets and stray
   files first.
8. **Push to GitHub:** then ask separately whether to push, naming the branch and
   how many commits would go. A yes to committing is not a yes to pushing. If
   they want to wait, leave the commits here and bring it up when they next ask
   where you left off. If there is no remote yet, say so and offer to help set one
   up. For someone new to Git, explain it in one sentence: a commit saves on this
   computer, a push sends it to GitHub.
9. **Finish:** say in two or three lines what was saved where, and suggest a fresh
   session. Tell the user that "devam et" (or "where did we leave off?") is enough
   to continue.

For a mid-session checkpoint, do the same and end with "continue" instead of a
new session. Skip any step that has nothing to do.
