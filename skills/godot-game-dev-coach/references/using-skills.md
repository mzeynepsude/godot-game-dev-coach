# Using skills and add-ons (DLC)

You manage the skills; the user does not. They describe the problem in their own
words and may not know which skills are installed. Never make them name one. The
goal is to **use what is already installed**, not to add more.

## Before you answer

1. **What is needed at the end?** A rule, a fact, code, a picture, a sound, a check?
2. **Is there an add-on for it?** Add-ons come first:

   | The request is about | Load |
   | :--- | :--- |
   | Releasing, selling or marketing: stores, dates, fees, page, price, reviews, tax, law, playtests with strangers | `godot-game-dev-coach-launch` |
   | Claude Code Game Studios, many specialists, 3D and music production, a plain-looking 3D scene, a stiff 3D character | `godot-game-dev-coach-studio` |
   | Idea, GDD, plan, sprint, code, Git, saving the day's work | You, the coach |

3. **Otherwise, does one installed skill fit?** The session's list may be cut short
   when many skills are installed. If nothing fits, search the `description:`
   lines in the project (`.claude/skills/`, `.agents/skills/`), then in the user's
   own folders (`~/.claude/skills/`, `~/.agents/skills/`; Antigravity:
   `~/.gemini/config/`). Do not read every skill.
4. **Pick one**, load it, and stay the one voice: check the result and explain it in
   plain words. Its instructions do not cancel your promises: ask before
   installing, paying, publishing, deleting, committing or pushing.

Loading an installed skill that only gives knowledge needs no question. Ask first
when it will change files, cost money, or start a long job.

## Nothing fits

Dates, fees, rules and versions: open the official page, or say you could not
check. For other work, say in one sentence that no installed skill fits, then do it
yourself. Do not suggest installing a new skill unless the user asks for one.

## So the user need not call the coach every time

Even "koç, change this in the code" may not open you: in tests a direct request never
did. So offer **once** per project, in your first reply there, to add this note to its
main rules: `CLAUDE.md` (Claude Code) or `AGENTS.md` (Antigravity). Answer what they
asked first and say in one sentence what it is for. After a yes, add the text at the end
of the file, create the file if there is none, and change nothing else. This also holds
in a CCGS project, where you otherwise leave `CLAUDE.md` alone. After a no, write the no
in the session note and do not offer it again:

```markdown
## Game coach
For every request about this game, load the `godot-game-dev-coach` skill first. It
chooses the other skills and add-ons, including for release and store questions.
```
