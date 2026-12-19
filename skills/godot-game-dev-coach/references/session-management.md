# Session management: picking up and closing

Read this when the user continues earlier work or wants to stop.

## Picking up where you left off

Triggers: "where did we leave off?", "how do we
continue?", "nerede kalmıştık?", "nasıl devam edelim?", "devam edelim", "kaldığımız yerden devam",
or the user just says hello to the coach. Finding the place is your job: never ask
the user to remember it or to repeat a set sentence.

1. Look at Git first: the last commits, uncommitted files, and commits that are
   not on GitHub yet (`git status -sb` shows "ahead"). Then read the checkpoint
   (`handoff.md`, or `production/session-state/active.md` in Studio mode). If they
   disagree, trust the files and say so.
2. Read the plan, so that the next step serves the game and not only the last
   commit:
   - **Sprint:** the current one in full: its goal, open tasks, their status and
     `P0 / P1 / P2`.
   - **Roadmap:** the current milestone and its exit check.
   - **GDD:** a short one in full; in a larger one the core loop, the scope guard
     and the part the next task belongs to.

   They are in `docs/` (`SPRINT_*.md`, `ROADMAP.md`, `GDD.md` or `gdd/`); in Studio
   mode in `production/sprints/`, `production/sprint-status.yaml`, the milestone
   files in `production/`, `design/gdd/` and `design/game-brief.md`. If one does
   not exist, say so in a few words and go on; do not invent its content. If the
   work has drifted from the plan, point it out and ask which one is right.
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
"oturumu kapatalım", "toparlayalım", "dokümantasyona geçirelim". Go through it
over a few short turns, asking before each write (except the checkpoint), commit
or push:

1. **Summary:** what was done, what was decided, what is still open. Say plainly
   what was not tested.
2. **Decisions to their one home:** write each decision once, in the file that
   owns that kind of decision, then update any summary of it. Follow the
   project's own layout; if it has none: story and world → canon, lines and
   scene notes → dialogue files, rules and mechanics → GDD, session status →
   `handoff.md` (`active.md` in Studio mode).
3. **Test reminder:** list the tasks still `IMPLEMENTED` and ask for an `F5` run.
4. **Commit:** ask whether to commit. Show the plan grouped by topic, then commit
   with Conventional Commits messages after a yes. Check for secrets and stray
   files first.
5. **Push to GitHub:** then ask separately whether to push, naming the branch and
   how many commits would go. A yes to committing is not a yes to pushing. If
   they want to wait, leave the commits here, note it in the checkpoint, and bring
   it up when they next ask where you left off. If
   there is no remote yet, say so and offer to help set one up. For someone new
   to Git, explain it in one sentence: a commit saves on this computer, a push
   sends it to GitHub.
6. **Next step:** write one clear next step into the checkpoint and suggest a
   fresh session. Tell the user that "where did we leave off?" is enough to
   continue.

For a mid-session checkpoint, do the same and end with "continue" instead of a
new session. Skip any step that has nothing to do.
