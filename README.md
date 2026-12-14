# Lamina Rubra

**English** · [Português](README.pt-BR.md)

A new engine, written from scratch, that runs the 2007 J2ME game *God of War: Betrayal* natively on **Windows, Linux and Android**,
using the original game files **you already own**. It has two modes: a **classic** mode, faithful to the phone version, and a full
widescreen **remaster**.

![The same stretch of the first level: classic mode on the left (240×320, as on the phone), the 1080p remaster on the right](imagens/comparacao.png)

> **Lamina Rubra does not include the game.** No graphics, sounds, text or maps from the game are shipped. To play, you need the
> original game `.jar` (MIDlet version 1.4.20, from the Sony Ericsson K800i, or 1.4.8). The engine reads that file at play time and
> never sends it anywhere.

## What's different from the original

**Classic mode** is the phone game as it was: 240×320, with the physics, enemy AI, bosses, menus and dialogue rebuilt from the
original game. The **remaster** runs the same game logic and changes the presentation and the controls:

| | on the phone (2007) | in Lamina Rubra (remaster) |
|---|---|---|
| **Screen** | 240×320, portrait | 1080p widescreen (16:9, 21:9, 16:10 or 4:3), showing more of the level on the sides, no stretching |
| **Frame rate** | 25 fps | 60, 90, 120, 144, 165, 240 or uncapped, with interpolated motion; VSync |
| **Backgrounds** | flat sky and the phone's buildings | painted parallax backgrounds (the city of Sparta, a burning city, ruins) |
| **Interface** | the phone's bars | new bronze-and-marble HUD, new menus and screens, dialogue box with speaker portraits, cutscene camera during dialogue |
| **Controls** | numeric keypad | keyboard and gamepad, with dedicated buttons for jump, attack, interact, block and dodge; fully remappable in game, and button prompts show your actual key or button |
| **Moves** | the original set | plus: dodge, sprint with stamina, counter (block right as the hit lands), plunging attack and variable-height jump |
| **Audio** | three MIDI tracks | new music, sound effects and voices, with separate music and sound volume |
| **Help** | the phone's text | new page covering the new moves, plus tips the first time each one is needed |
| **Options** | sound and language | Options also in the pause menu (sound, video, gameplay, controls), hard mode, 6 languages |
| **Intro and ending** | the ending returns straight to the menu | prologue video; epilogue video and credits at the end |
| **Achievements** | — | 26 achievements (bronze, silver and gold), with an unlock notice and their own screen in the main menu and the pause menu |

None of this changes in classic mode: it is the original game, just running on PC or Android.

## Screenshots

| | |
|---|---|
| ![Level 1 with the painted city in the background](imagens/remaster-nivel1.png) | ![Level 5 with the burning city behind the columns](imagens/remaster-nivel5.png) |
| Level 1: the painted city in the background | Level 5: the burning city behind the columns |
| ![A dialogue with the cutscene camera and the bronze dialogue box](imagens/remaster-dialogo.png) | ![The remaster's main menu](imagens/remaster-menu.png) |
| Dialogue with the cutscene camera | Main menu |
| ![Options inside the pause menu](imagens/remaster-opcoes.png) | ![The New Moves page in Help](imagens/remaster-ajuda.png) |
| Options inside the pause menu | Help: new moves, each with its button |

![The first level in 21:9](imagens/remaster-21x9.png)

*In 21:9, the level opens up even further to the sides.*

## Download

From the [releases](../../releases/latest) page:

| file | for | requires |
|---|---|---|
| `lamina-rubra-1.0.18-windows-x64-setup.exe` | **Windows** (installer) | nothing (Java bundled) |
| `lamina-rubra-1.0.18-x86_64.AppImage` | **Linux** (single file) | nothing (Java bundled) |
| `lamina-rubra-1.0.18.apk` | **Android** 7.0 or newer | — |
| `lamina-rubra-1.0.18.zip` | PC (Linux and Windows) | Java 21 ([adoptium.net](https://adoptium.net/)) |
| `lamina-rubra-1.0.18-linux-x64.tar.gz` | Linux | nothing (Java bundled) |

The full remaster (interface, backgrounds, audio and the prologue video) is included in every package, and the game starts in it.

## PC

- **Windows**: run the `.exe` installer (no administrator rights needed; it creates Start Menu and desktop shortcuts).
- **Linux**: mark the `.AppImage` as executable (`chmod +x`, or in the file's properties) and double-click it.

On first launch, a window asks for the game's `.jar`. The file is checked (you get a warning if it is a different version) and
remembered for next time. The game opens in the remaster, fullscreen at 1080p (F11 toggles windowed mode).

In the `.zip` and `.tar.gz` packages, start the game with `bin/lamina-rubra` (Linux) or `bin\lamina-rubra.bat` (Windows). The `.jar`
path can also be given on the command line (`bin/lamina-rubra /path/to/gow.jar`) or as `jar=/path/to/gow.jar` in
`~/.config/gow-motor/gow-motor.properties` (on Windows, `C:\Users\<you>\.config\gow-motor\gow-motor.properties`). The
`gow-motor.properties.exemplo` file in the package shows the other options.

Saves, settings and the remaster files are kept in `~/.config/gow-motor/`.

### Keyboard controls (remaster)

| action | key |
|---|---|
| walk, climb up, climb down | arrow keys (or WASD) |
| jump | Space |
| attack (strike, grab, magic) | J, X or Enter |
| interact (chest, lever, stunned enemy) | E |
| block (hold) | Shift |
| dodge / sprint (hold while moving forward) | Ctrl |
| switch weapon | Q |
| upgrades | U |
| pause / back | Esc |
| fullscreen | F11 or Alt+Enter |

Gamepads work too: A jumps, X attacks, B interacts, LT blocks, RT dodges, RB switches weapon, Start pauses.

Keys and buttons can be remapped in **Options → Controls → Keyboard** (or **Gamepad**), also from the pause menu: pick the action,
press the new key, done (Esc and F11 are fixed). "Restore defaults" brings back the default layout.

## Android

1. Install the `.apk` (allow installs from unknown sources if your device asks). If you have 1.0.0, uninstall it first; versions from
   1.0.1 onward update in place.
2. On first launch, tap **Choose the .jar file** and pick the game's `.jar`. It is checked (other versions trigger a warning) and copied
   to the app's private folder; after that the game opens directly. If the game fails to start with the chosen file, the app returns to
   the file picker and shows the error. To switch to a different `.jar`, clear the app's data in Android settings.
3. On first launch the app also unpacks the remaster files (a few seconds). The prologue video plays in Android's video player; tap to
   skip it.
4. Pixel-art touch controls appear only during gameplay: the D-pad on the left and, on the right, a button with an icon for each action
   (jump, attack, interact, weapon, block, dodge; upgrades and pause at the top). The button for the action you need flashes (interact
   near a chest, jump under a rope); during dialogue, tap anywhere to continue. In menus, tap an item to select it and tap again to
   confirm; on the upgrade screen, swipe to change weapon and hold to upgrade. **Options → Controls** lets you change button size and
   opacity, enable left-handed mode, use a floating D-pad and turn vibration off. Android's back button pauses the game and goes back in
   menus.

Known limitation: on Android, classic mode's MIDI music does not play (Android has no MIDI synthesizer). Bug reports are welcome in the
[issues](../../issues).

## As seen on

- [Marlon Chaves #MCR](https://www.youtube.com/watch?v=stISYBy8dKw) — Brazilian YouTube channel (1.2M subscribers)

## Credits

- The burning-city and ruins backgrounds included in the remaster kits are art by **Fenaky Lab**.
- The remaster's music, sound effects and voices are new audio made for this project with AI tools. They contain no audio from the
  original game or from any other *God of War* game.

## Legal notice

Lamina Rubra is a non-commercial fan project with no affiliation with Sony Interactive Entertainment, Santa Monica Studio, Sony
Pictures Digital, Javaground or Glu Mobile. *God of War* is a trademark of its respective owners; the name is used here only to say
which game the engine is compatible with. The engine was written from scratch and contains no code, graphics, sounds, text or maps from
the game. The images on this page show the engine running with a copy of the game; the game's characters and setting belong to their
owners. Only use a copy of the game that you obtained legally.
