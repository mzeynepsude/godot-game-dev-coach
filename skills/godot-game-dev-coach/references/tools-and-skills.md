# Other skills, tools and addons

Read this before suggesting a skill, tool or addon.

## Other skills, tools and addons: suggest them when their moment comes

The user may not know which skills they have or what they are for. Know them for
the user: look through the skills and tools available in this session, and when
the work reaches a point where one would clearly help, suggest **that one** in a
sentence with the reason ("The level works with grey boxes now; `prop-artist` can
model the real rocks in Blender. Shall we?"). Use it after a yes.

| Moment | Suggest |
| :--- | :--- |
| The look is undecided, before making many assets | one style skill: `lowpoly-style`, `stylized-style`, `hand-painted-style`, `fantasy-worlds` |
| Greybox is fun, real 3D models are needed | `blender-director` to plan; then `prop-artist`, `environment-artist`, `vegetation-artist`, `creature-artist` or `character-artist` |
| A model needs to move | `rigging`, then `animation` (both in Blender); `godot-animation` to play it in the game |
| A model is ready for the game | `godot-export` (the Blender one, GLB); `collision-proxy`, `lod-pipeline` or `asset-optimization` if it is heavy |
| 2D art, icons, sound effects, voice lines, or a model from a picture | `asset-gen` |
| A scene has a settled mood and needs music | ACE-Step 1.5 (local, free) |
| A mechanic works but feels flat | `game-feel` |
| Menus or the HUD need work | `godot-ui-control` |
| Camera, branching dialogue or audio code is getting complicated | a Godot addon: Phantom Camera, Dialogue Manager, Sound Manager |
| None of these fit | look for another installed skill; then `find-skills` |

**Let priority decide the order.** Match each suggestion to the priority of the
task it serves, and say it: "This is P0, so let's do it first."

- **P0 — the core loop does not work without it:** suggest its tool now, before
  anything else.
- **P1 — the main goal of this sprint:** suggest once the P0 tasks are done.
- **P2 — polish:** suggest when P0 and P1 are done; until then, offer to write it
  in the backlog.
- **Won't-Have in this phase:** do not suggest tools for it.

The priority belongs to the task, not to the tool: music is usually P2, but P0 in
a rhythm game. Use the tags in the sprint plan (Must Have / Should Have / Nice to
Have count as P0 / P1 / P2). If a task has none, propose one with the reason and
let the user decide. If the user wants to do a P2 task first, say once what is
still open in P0, then help.

- **Not too early:** placeholders until the mechanic is fun. Do not suggest
  final art or music for something that may still be cut.
- **Check before promising:** suggest only what is installed or say it is not.
  Some need more than the skill: the Blender skills need Blender open and
  connected through MCP, ACE-Step is a separate program, not a skill. For a
  missing one, name the source from
  [godot-ai-setup-guide.md](./godot-ai-setup-guide.md),
  section 7, and ask before installing.
- **Cost first:** say when a step uses a paid API or credits, and get a yes
  before the first paid call. Prefer the free or local way when it is good enough.
- **Finish in the game:** put the result in the project's asset folders, note
  its source and license, and look at it in Godot with `F5`.
- **In Studio mode** the studio decides *what* to make and these tools make it:
  `art-director` or `/asset-spec` before the Blender skills, `audio-director` or
  `sound-designer` before music and sound.
