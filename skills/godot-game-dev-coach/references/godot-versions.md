# Godot versions: 4.8 and older projects

Read this before the first code change in a project, when the user updates Godot, and
when something worked in an older version. Checked 2026-12-24 with Godot 4.8 stable and
the official guide:
[Upgrading from 4.7 to 4.8](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html).

## Which version is it?

1. **Project:** `config/features` in `project.godot`, for example `"4.8"`.
2. **Computer:** `godot --version`, the `godot` MCP tool, or the editor's title bar.

- **New project:** use the latest stable version. The coach is checked with 4.8.
- **Both the same:** write code for that version, and say nothing about versions.
- **Project older than the editor:** opening it in the new editor upgrades it, and going
  back is not safe. Say so, make a Git checkpoint, and ask before the upgrade. Close to
  a release, recommend staying on the old version.
- **Project newer than the editor:** do not open it. Suggest updating Godot.
- **You are not sure that a function exists in this version:** look in the official docs
  for that version, or run the checks in [debugging.md](./debugging.md). Never guess.
- A version newer than 4.8: read its official upgrade guide first.

## Upgrading a project to 4.8

1. Git checkpoint, then close the old editor.
2. Update the addons to versions that support 4.8. If one does not, tell the user.
3. Ask the user to open the project from Godot 4.8's **Project Manager** and choose
   **Convert project.godot**. Then look at `config/features`: it must say `"4.8"`. The
   automatic checks run an old project without changing that line, so a clean check does
   not mean that the project is upgraded.
4. Run the automatic checks in
   [debugging.md](./debugging.md) and compare the output with the list below.
5. Ask the user to play it once with `F5`, then commit the upgrade on its own, together
   with the new `.uid` files.

**New `.uid` files** (`player.gd.uid`) appear next to scripts and shaders when a project
comes from 4.3 or older. They are not rubbish: Godot uses them to find a file after it is
moved. Tell the user before they appear, commit them, and never put `*.uid` in
`.gitignore`. A script moved or deleted outside Godot takes its `.uid` file with it.
[Godot's explanation](https://godotengine.org/article/uid-changes-coming-to-godot-4-4/).

Coming from 4.6 or older, read every guide in between, one version at a time:
<https://docs.godotengine.org/en/4.8/tutorials/migrating/index.html>.

## What changed in 4.8

Tell the user only what touches their game.

| Topic | In 4.8 | What to do |
| :--- | :--- | :--- |
| **Fullscreen** | `Alt+Enter` (macOS also `Ctrl+Cmd+F`) switches fullscreen by itself | Do not write a script for it. For `F11`, change the `ui_toggle_fullscreen` action: Input Map → **Show Built-in Actions**. Remove an old custom toggle, or turn off `display/window/size/enable_toggle_fullscreen_shortcut` |
| **Menus with keyboard or gamepad** | New projects choose the next button in a new way ("Balloon") | Test the menu without a mouse. Setting: `gui/common/auto_focus_strategy` |
| **Gamepad** | New projects ignore the gamepad while the game window is not in front | Click the game window before testing. Setting: `input_devices/joypads/ignore_joypad_on_unfocused_application` |
| **Gyro** | Calibrates itself | Check a game that has its own calibration |
| **3D light** | New projects turn on multi-bounce ambient occlusion; seen in Forward+ with SSAO or occlusion maps | An upgraded project can look different from a new one. Setting: `rendering/lights_and_shadows/multi_bounce_occlusion/enabled` |
| **GDScript** | A script cannot extend its own inner class | Move that class to its own file and extend it by path |
| **Node3D** | `_enter_world` and `_exit_world` are gone | `NOTIFICATION_ENTER_WORLD` and `NOTIFICATION_EXIT_WORLD` in `_notification()` |
| **Image** | `compress()` and `compress_from_channels()` take `profile` instead of `astc_format` | Update the call |
| **C#** | Needs .NET 10, and Visual Studio 2026 if Visual Studio is used | Install the .NET 10 SDK before opening the project |
| **Editor plugins** | Main screens are now docks; `EditorInterface.get_editor_main_screen()` is deprecated | Update addons that add a main screen |
| **Android** | The editor can install the Android and Java SDKs: **Project → Setup Android Build...** Files under `res://android/build` moved | Use the menu. Move your own changes to the new folders |

Settings that changed "for new projects" stay as they were in an upgraded project.

**Since 4.7:** the editor's addon page is called **Asset Store** (before: AssetLib), and
new projects scale the picture with `canvas_items` and `expand`.
