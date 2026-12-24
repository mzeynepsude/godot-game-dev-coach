# Session management: picking up and closing

Read this when the user continues earlier work or wants to stop. The two halves
belong together: closing leaves up to date exactly the files that picking up reads.

## The session note

**One place in every project: `production/session-state/active.md`.** It answers
"where did we stop?". CCGS uses the same file, so nothing has to move if the user adds
CCGS later. When you create it, also put a `.gdignore` in `production/` if there is none.

```markdown
# Active Session State — <Game Title>

<!-- STATUS -->
Epic:
Feature:
Task: <current task>
<!-- /STATUS -->

<!-- CHECKPOINT -->
**Updated:** <YYYY-MM-DD>
**Branch:** `<branch>`
**Current task:** <one line, with the sprint and milestone>
**Next step:** <the one next action, clear to someone who has not seen the chat>
**Done:** <what works now>
**Not tested:** <or `nothing`>
**Blocked on:** <a decision or a problem, or `nothing`>
**Files in progress:** <paths, or `none`>
**Documents changed:** <paths from the last closing>
**Open questions:** <or `none`>
<!-- /CHECKPOINT -->

## Notes
- <YYYY-MM-DD>: <what did not work and why, a "no" to an offer>
```

- **Overwrite** the part between the `CHECKPOINT` markers each time, at most about 25
  lines. **Add** to the notes below it; never rewrite or delete older ones. Keep all
  four markers: the studio's tools read them.
- **Look in the project root for `handoff.md` before you create `active.md`.** An older
  project may have only that one: read it as the session note. Before
  you next update it, ask once: "Shall I move this note to its new place?" (If Git
  ignores the new place, say that the note would no longer reach GitHub.) After a yes,
  write `active.md` with what is still true, keep the rest under Notes, delete
  `handoff.md` and fix links to it. After a no, or until they answer, go on with
  `handoff.md` and do not create `active.md`. Write the no in it and do not ask again.
- **Both files exist:** `active.md` is the current one. If `handoff.md` is newer or
  says something else, tell the user and check the files. Never update both.
- **Git:** commit the note with the rest. If Git ignores it, as in a CCGS project, do
  not force it in: say at the closing that this note stays only on this computer. The
  decisions are safe in the devlog, the GDD and the sprint.

## Picking up where you left off

Triggers: "where did we leave off?", "how do we
continue?", "nerede kalmıştık?", "nasıl devam edelim?", "devam edelim", "devam et",
"kaldığımız yerden devam", or the user just says hello to the coach. In the middle
of a task "devam et" only means "go on": carry on without this check. Finding the place is your job: never ask
the user to remember it or to repeat a set sentence.

1. Look at Git first: the last commits, uncommitted files, and commits that are
   not on GitHub yet (`git status -sb` shows "ahead"). Then read the
   [session note](#the-session-note), including its list of documents changed at the
   last closing, and read those too. If they disagree, trust the files and say so.
   If the last session was never closed (commits or edits newer than the note), say so and offer to
   bring the documents up to date first.
2. Read the plan, so that the next step serves the game and not only the last
   commit:
   - **Sprint:** the current one in full: its goal, open tasks, their status and
     `P0 / P1 / P2`.
   - **Roadmap:** the current milestone and its exit check.
   - **GDD:** a short one in full; in a larger one the core loop, the scope guard
     and the part the next task belongs to.
   - **Development log:** the three entries with the latest **dates**. Go by the date
     in the heading, not by the place in the file: an older log may be out of order.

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
   milestone; and the one step you recommend with the reason. Say which files it would
   change, ask whether to start, and **stop there**. "Devam edelim" asks where you are;
   it is not a yes to a change. Do not edit scenes, code or documents in this reply,
   however small the step is.
4. If commits are waiting to be pushed, say how many and what is in them, mention
   anything in them the user has not tried yet, and ask whether to push now. Ask
   once; "later" is a fine answer. If files are uncommitted, say which and offer
   to commit them.
5. If a drafted change was waiting for a yes, show it again briefly and ask for
   that yes. "Let's continue" is not an approval of a draft they may have forgotten.

**Keep the session note yourself.** Update it without being asked when a task is
finished, a decision is made or a draft is left waiting, not only at the end: a
session can close without warning. This session note needs no permission; other
files still do. Write the next step so that someone who has not seen the
conversation could start from it.

## Closing a session

Triggers: "let's wrap up", "end the day", "close the session", "günü bitirelim",
"günü sonlandır", "gün sonu", "oturumu kapat", "oturumu kapatalım", "oturumu sonlandır",
"toparlayalım", "dokümantasyona geçirelim", "dokümantasyon yap". Go through it over
a few short turns, asking before documents are written (except the session note)
and before a merge. The closing phrase is itself the yes to the commit, the push
and the PR in steps 7 and 8; outside a closing, still ask before each.

In a CCGS project (`project.yaml` and `.claude/agents/`), the
`godot-game-dev-coach-studio` skill must be loaded before you start, also when the user
only asks how a closing works: it says where that project keeps these documents.

1. **Summary:** what was done, what was decided, what is still open. Build it from
   Git and the changed files as well as the conversation, whose early part may be
   gone. Say plainly what was not tested.
2. **Decisions to their one home:** write each decision once, in the file that
   owns that kind of decision, then update any summary of it. Follow the
   project's own layout; if it has none: story and world → canon, lines and
   scene notes → dialogue files, rules and mechanics → GDD, session status →
   the session note.
3. **Test reminder:** list the tasks still `IMPLEMENTED` and ask for an `F5` run.
4. **Bring the plan up to date:** open the sprint and the GDD, compare them with what
   really happened and change only what is out of date:
   - **Sprint:** each task's status, new tasks, and what was dropped or moved. A task
     without an `F5` test stays `IMPLEMENTED`. Every piece of work done today has a
     line, also a small one that was not planned, and every problem or next step you
     found gets its own line with a priority: something that stops the game from
     being finished is `P0`.
   - **Roadmap:** the milestone, only if its exit check was met or its scope changed.
   - **GDD:** rules, numbers or scope that were decided or built differently. A new
     number is a rule, even when the GDD had none before ("the hut needs 3
     mushrooms"). If the game differs from the GDD and nobody decided it, ask which one is right.
   - **Coach notes (optional):** if `coach-notes.md` exists and you noticed a
     clear shift in what needs less or more detail, suggest at most one
     `old → new` change and save only after a yes ([user-notes.md](./user-notes.md)).

   If the project uses an installed Studio add-on, let its owning commands handle
   studio files. If nothing is out of date, say so.
5. **Development log (devlog), at every closing:** add today's entry without waiting
   for the user to ask for it: done, decisions with their reason, what did not work,
   what is not tested. **Put it at the top, directly under the title, above the older
   entries.** The GDD keeps only the new rule; the old one and the why go
   here. If there is no log yet, start one with today. Where it lives and how an entry
   looks: [project-documents.md](./project-documents.md). Skip it only if no work was
   done.

   If the project's `CLAUDE.md` or `AGENTS.md` does not name this coach and the user has
   not said no to it, add that as one more item to the list below
   ([using-skills.md](./using-skills.md#so-the-user-need-not-call-the-coach-every-time)).

   Show the changes from steps 2, 4 and 5 as one short list (file → what changes);
   one yes covers that list. The list always names the devlog, the sprint and the
   GDD; for one that stays the same, give the reason in a few words.
6. **Session note** (`production/session-state/active.md`): write it so that "devam et" alone is enough next time: the date,
   what was done, what is not tested, what waits for a decision, the current sprint
   and milestone, the documents changed in this closing (with paths), and one clear
   next step. For the branch, write the work branch from step 7.
   Write it again after the documents are saved, even if you already wrote it in this
   closing: it must show the end state, not "waiting for a yes". Point to the documents instead of copying them. Write it before the
   commit so that it is saved with the rest; whether commits were pushed is not
   noted there, because Git shows it.
7. **Branch and commit, without asking:** check for secrets and stray files first;
   if you find any, or changes you cannot explain, leave them out and ask. If the
   project has a GitHub remote and you are on the main branch, create a branch
   named after the work (`feat/door-opens`); on a work branch, stay there. With no
   remote, commit where you are. Group the commits by topic, with Conventional
   Commits messages, and mark untested work as not tested.
8. **Push and PR, without asking:** push the branch, never the main branch and never
   with force, then open a PR into the main branch, or update the one already open.
   Say in it what changed and what is not tested. Then check the PR yourself and ask
   **one** question: shall we merge it into the main project? Recommend waiting if
   something is untested. **Never merge without that yes.** After "later", leave the
   PR open, stay on the branch and bring it up next time.
   - The user said not to push, or the project has its own Git rules: follow that.
   - No remote: say the work is saved only on this computer and offer to set one up.
   - Push or PR failed, or `gh` is missing: say how far it got and give the link or
     the one step left. Never say a PR is open without its link.
   - For someone new to Git, one sentence: "I sent today's work to GitHub on a
     separate branch; the main project changes only when you say yes."
9. **Finish:** say in two or three lines what was saved where, and suggest a fresh
   session. Tell the user that "devam et" (or "where did we leave off?") is enough
   to continue.

**Work after the closing:** if anything else is changed or committed, bring the
session note, today's devlog entry and the sprint up to date in the same commit.
Otherwise the next session starts from an old note.

To save in the middle of a session, do the same and end with "continue" instead of a
new session. Skip any step that has nothing to do.
