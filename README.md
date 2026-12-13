<div align="center">
  <img src="docs/logo.jpg" alt="STSuite" width="320">
  <h1>STSuite by JURMR</h1>

An all-in-one mod for Stage Tour - your Clone Hero songs in the song list, a longer highway, a Clone Hero style camera, glowing HOPOs, a full keybind remapper, and an in-game menu to set it all up with your guitar.

[![Platform](https://img.shields.io/badge/platform-Windows-green)](https://github.com/iamjrmh/STSuite)
[![Game](https://img.shields.io/badge/game-Stage%20Tour-E63B9E)](https://store.steampowered.com/app/4452700)
[![Loader](https://img.shields.io/badge/loader-BepInEx%206%20IL2CPP-6C3BFF)](https://github.com/BepInEx/BepInEx)
[![Downloads](https://img.shields.io/badge/source-closed-black)](https://github.com/iamjrmh/STSuite/releases/latest)
</div>

> [!NOTE]
> **STSuite is tested with an Xbox-style guitar and a keyboard.** PlayStation, Riffmaster, CRKD and Santroller guitars, drum kits and MIDI kits are supported through the game's own controller layouts, but haven't been tried on real hardware yet.

---

## ✨ What's Inside

| Feature | Description |
|--|--|
| **STSuite Menu** | Press **Select** or **F1** and change every setting with your guitar or keyboard, live, even mid-song |
| **Custom Songs** | Your Clone Hero songs (`.sng` files and song folders) in Stage Tour's own song list, with covers, previews and lobby music |
| **Search** | Press **Tab** in the song list to search songs, artists, genres, albums, charters and years |
| **Keybind Remapper** | Rebind every guitar button and drum, and add a keyboard key to any of them |
| **Highway Length** | See much further down the note highway, so you have time to react |
| **Camera** | A flatter, Clone Hero style view where the highway fills the screen, with Tilt, Zoom and Height |
| **HOPO Highlight** | HOPOs glow brighter than strum notes, so you can tell them apart at a glance |
| **Note Size** | Make the notes bigger or smaller |
| **Track Speed** | Change your track speed mid-song from the STSuite menu |

---

## 🎛️ STSuite Menu

Press **Select** on your guitar in the menus, or **F1** anywhere (in a song too). The menu is built from Stage Tour's own panels, and while it's open nothing you press reaches the game behind it.

<p align="center">
  <img src="docs/menu.jpg" width="80%">
</p>

| Guitar | Keyboard | Action |
|--|--|--|
| Strum up / down | ↑ / ↓ | Pick a setting (hold to scroll) |
| Green | Enter | Change it: open a page, flip a switch, or start editing a value |
| Strum up / down | ↑ / ↓ or ← / → | Adjust the value while editing |
| Green / Red | Enter / Esc | Keep the new value / put the old one back |
| Red | Esc | Back a page, or close the menu |

Every change applies instantly and is saved.

---

## 🎵 Custom Songs

Point STSuite at your Clone Hero songs folder and they show up in Quickplay next to the game's own songs, with their album art, real BPM and guitar intensity. Song previews play in the song list and custom songs join the lobby music.

<p align="center">
  <img src="docs/songs.jpg" width="80%">
</p>

- **Song Folder** in the STSuite menu picks the folder; the installer can set it up for you too
- Reads `.sng` files and song folders (`notes.chart` or `notes.mid`, with `.opus`, `.ogg`, `.mp3`, `.wav` or `.flac` audio)
- The first scan of a big library takes a few minutes and is saved; after that only new or changed songs are read, so 70,000+ songs load in a moment. **Scan Songs** looks for new ones
- **Songs Shown** switches the list between every song, only the game's songs, or only your custom songs
- **Custom Song XP** decides whether custom songs earn XP
- Custom songs are played offline: their runs are never sent to the game's servers or leaderboards
- Japanese, Chinese and Korean song names use Windows' own fonts, so they show properly instead of as boxes
- Custom songs play on lead guitar; a song with no lead guitar chart is skipped

---

## 🔍 Search

Press **Tab** in the song list and start typing. The list filters as you type, across song names, artists, genres, albums, charters and years.

<p align="center">
  <img src="docs/search.jpg" width="80%">
</p>

| Key | Action |
|--|--|
| **Enter** or **Tab** | Keep the results |
| **Esc** | Clear the search |
| **Ctrl + Backspace** | Erase everything typed |

Artist and Genre filters with hundreds of entries open as a scrolling list you can jump through letter by letter.

---

## 🎮 Controls

Every guitar action has a **guitar button** and an optional **keyboard key**, so a broken button never leaves you stuck. **Enter** works as Start out of the box, for guitars with a broken or missing Start button. The **Drums** page does the same for every pad, cymbal and the kick: hit a drum to bind it.

<p align="center">
  <img src="docs/controls.jpg" width="70%">
</p>

- Binding a button, drum or key that another action uses asks before swapping them
- Keyboard keys are judged at the moment you press them, with the same timing as your guitar
- Keys STSuite handles do only what you bound them to: the game's own keyboard controls are taken off them
- **Reset to Default** puts every binding back
- Works with Xbox-style guitars, PlayStation / Riffmaster / CRKD / Santroller guitars, PlasticBand drum kits and MIDI drum kits. A drum kit can drive the STSuite menu too, the same way it drives the game's menus

---

## 🛣️ Highway Length

Stage Tour hides everything past roughly 21 units of highway. STSuite pushes that edge out as far as the highway model goes, so notes show up much earlier.

<details>
<summary><h3 align="center">Highway Length Preview</h3></summary>
<p align="center">
  <img src="docs/vanilla.jpg" width="45%">
  <img src="docs/length.jpg" width="45%">
</p>
<p align="center"><i>Vanilla (left) and STSuite at 2.5x (right).</i></p>
</details>

---

## 🎥 Camera

Swings the highway camera up over the strikeline so the far end isn't squashed, like Clone Hero. The strikeline stays exactly where it is, so your timing doesn't change.

<details>
<summary><h3 align="center">Camera Preview</h3></summary>
<p align="center">
  <img src="docs/camera.jpg" width="70%">
</p>
</details>

| Setting | What it does |
|--|--|
| **Tilt** | How far the camera swings up. Higher = more top-down |
| **Zoom** | Zoom in (below 1) or out (above 1) |
| **Height** | Moves the whole highway up or down on screen |

---

## ✨ HOPO Highlight

HOPOs are drawn brighter, so the game's glow makes them stand out from strum notes. **HOPO Brightness** sets how much.

<details>
<summary><h3 align="center">HOPO Highlight Preview</h3></summary>
<p align="center">
  <img src="docs/notes.jpg" width="70%">
</p>
</details>

---

## 📥 Installation

Windows, Steam version of Stage Tour.

**Installer (recommended)**

1. Download `STSuite-<version>-Setup.exe` from the [**latest release**](https://github.com/iamjrmh/STSuite/releases/latest) and run it.
2. It finds Stage Tour, installs BepInEx and STSuite, and can set up your Clone Hero songs folder.
3. Launch the game. The first launch with BepInEx takes a few minutes while it sets itself up.

Run the installer again to update, repair or uninstall.

**Manual**

1. **Install BepInEx 6 (IL2CPP, x64).** Download `BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793+dbc82f0.zip` from the [BepInEx bleeding-edge builds](https://builds.bepinex.dev/projects/bepinex_be) page and extract it into your Stage Tour folder, the one with `StageTour.exe`.
   - In Steam: right-click Stage Tour, then **Manage** > **Browse local files**
2. **Run the game once** and wait for the main menu, then quit.
3. **Install STSuite.** Download `STSuite-v<version>.zip` from the [**latest release**](https://github.com/iamjrmh/STSuite/releases/latest) and extract it into the same Stage Tour folder.
4. Launch the game and press **F1**.

---

## ⚙️ Configuration

Everything is in the STSuite menu. The same settings live in `BepInEx/config/jurmr.stsuite.cfg`.

| Section | Key | Default | Description |
|--|--|--|--|
| `Highway` | `Length` | `2.5` | How far ahead you can see. `1` = vanilla |
| `Camera` | `Enabled` | `false` | Use the STSuite camera |
| `Camera` | `Tilt` / `Zoom` / `Height` | `12` / `1` / `0` | Camera angle, zoom and screen position |
| `Notes` | `Enabled` | `true` | HOPO Highlight on or off |
| `Notes` | `HopoBrightness` | `1.8` | How much brighter HOPOs are. `1` = vanilla |
| `Notes` | `Size` | `1` | Note size. `1` = vanilla |
| `Songs` | `Folder` | empty | Your Clone Hero songs folder. Empty = no custom songs |
| `Songs` | `Shown` | `All` | `All`, `BuiltIn` or `Custom` songs in the song list |
| `Songs` | `CustomSongXp` | `true` | Custom songs earn XP |
| `Controls` | `MenuKey` | `112` | Key that opens the menu ([virtual-key code](https://learn.microsoft.com/windows/win32/inputdev/virtual-key-codes), F1) |
| `Remap.<Action>` | `GuitarButton` / `Key` | empty | A guitar action's button and keyboard key. Empty = the game's default |
| `Drums.<Action>` | `Drum` / `Key` | empty | A drum action's drum and keyboard key. Empty = the game's default |

---

## 🗑️ Uninstalling

- **Installed with the installer:** run `Uninstall.exe` in the Stage Tour folder, or the installer again
- **STSuite only:** delete `BepInEx/plugins/STSuite/`
- **Everything:** delete `BepInEx/`, `dotnet/`, `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and `changelog.txt` from the game folder, or use Steam's **Verify integrity of game files**

---

## 🐛 Troubleshooting

**Nothing changed in game**
BepInEx loads when the game starts. Close Stage Tour completely, launch it again, and check `BepInEx/LogOutput.log` for `STSuite ... loaded`.

**My songs don't show up**
Check **Song Folder** in the STSuite menu, then **Scan Songs**. Songs without a lead guitar chart are left out.

**The highway looks the same in the menus**
STSuite changes the highway once a song starts.

**The game misbehaves after an update**
A Stage Tour update can break mods. Delete `BepInEx/plugins/STSuite/` and check for a new STSuite release.

---

## ⚠️ Disclaimer

STSuite is an unofficial fan mod. It is not affiliated with or endorsed by RedOctane Games. *Stage Tour* and related names are the property of their respective owners.

- Note timing, hit windows and scoring are untouched
- Custom song runs stay offline and never reach the game's leaderboards
- Play online or in parties with mods installed at your own discretion
- Back up your game folder before installing. Use at your own risk

---

## 🎮 Related Projects

- [Stage Tour](https://store.steampowered.com/app/4452700) - The rhythm game STSuite is made for
- [BepInEx](https://github.com/BepInEx/BepInEx) - The mod loader STSuite runs on
- [CHSuite](https://github.com/iamjrmh/CHSuite) - The all-in-one toolkit for Clone Hero

---

Made with 🎸 by JURMR
