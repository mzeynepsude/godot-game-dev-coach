# What Is Git? For First-Timers

The save system for your game project, on one page

**In short:** Git is a free program that keeps the history of your project. Think of it as a **save point** in a game: if something breaks, you can go back to the last save that worked.

## 1. Five words are enough

| Term | What does it mean? | In a game, it is like |
| --- | --- | --- |
| **Git** | The program that keeps the history | The save system |
| **Commit** | Saving the current state on your computer | Saving the game |
| **Push** | Sending your saves to GitHub | Uploading the save to the cloud |
| **GitHub** | The website where your saves are kept | The cloud |
| **Tag** | Giving a save a name | A save called “Before the boss” |

## 2. One day, step by step

| Step | What do you do? |
| --- | --- |
| **1. Work** | Change something in the game: the door opens now. |
| **2. Try it** | Play with `F5`. If it works, it is worth saving. |
| **3. Commit** | Write in a few words what you did: “Add door opening”. |
| **4. Push** | Send it to GitHub at the end of the day, so it is safe if your computer breaks. |

## 3. Often mixed up

- **Git and GitHub are not the same.** Git runs on your computer; GitHub is on the internet.
- **A commit alone is not a backup.** Until you push, the save is only on your computer.
- **A commit is not a version.** A version is what players get (`0.1.0`). It can hold dozens of commits; a tag marks it.
- `Ctrl+S` **is not a commit.** It saves the file but adds nothing to the history.

## 4. Know this from the start

- **Never add passwords or secret keys.** Once sent, they stay in the history even if you delete them.
- **Check who can see your repository.** **Private** is for you and people you invite; **public** is for everyone.
- **Do not send the** `.godot/` **folder.** Godot makes it again by itself; list it in the `.gitignore` file.

## 5. Learn these later: other terms

Branches and PRs protect the main project: new work stays separate until you approve it. The coach handles this.

| Term | What does it mean? | In a game, it is like |
| --- | --- | --- |
| **Repo (repository)** | The project's files and its whole history | The save folder |
| **Issue** | A note about a task or a bug on GitHub | “The door sometimes stays shut” |
| **Branch** | Work kept apart from the main project | Trying it in another save slot |
| **PR (pull request)** | A request: “Shall we add this?” | “It worked, can you look?” |
| **Merge** | Adding a branch to the main project | Adding your try to the main save |
| **Pull** | Getting new saves from GitHub | Downloading the save from the cloud |
| **Conflict** | One line changed in two different ways | “Which save do you want to keep?” |

**The order:** open a branch → commit → push → open a PR → check → merge. This way of working is called **GitHub Flow**; many teams use it.

## Godot Game Dev Coach: how to use it

You need not learn any commands. Say **“Let's wrap up”**: the coach updates your documents and, if your project is on GitHub, opens a branch, commits, pushes and opens the PR. It asks you before it merges into the main project.
