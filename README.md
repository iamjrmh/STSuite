<div align="center">
  <h1>STSuite by JURMR</h1>

An all-in-one mod for Stage Tour - a longer highway, a Clone Hero style camera, glowing HOPOs, keyboard Start, and an in-game menu to set it all up with your guitar.

[![Platform](https://img.shields.io/badge/platform-Windows-green)](https://github.com/iamjrmh/STSuite)
[![Game](https://img.shields.io/badge/game-Stage%20Tour-E63B9E)](https://store.steampowered.com/app/4452700)
[![Loader](https://img.shields.io/badge/loader-BepInEx%206%20IL2CPP-6C3BFF)](https://github.com/BepInEx/BepInEx)
[![Downloads](https://img.shields.io/badge/source-closed-black)](https://github.com/iamjrmh/STSuite/releases/latest)
</div>

---

## ✨ What's Inside

| Feature | Description |
|--|--|
| **STSuite Menu** | Press **F1** in game to change every setting with your guitar or keyboard, live, without leaving the song |
| **Highway Length** | See much further down the note highway, so you have time to react |
| **Camera** | A flatter, Clone Hero style view where the highway fills the screen, with Tilt, Zoom and Height |
| **HOPO Highlight** | HOPOs glow brighter than strum notes, so you can tell them apart at a glance |
| **Track Speed** | Change your track speed mid-song from the STSuite menu |
| **Keyboard Start** | **Enter** works as your guitar's Start button, for guitars with a broken or missing one |

---

## 🎛️ STSuite Menu

Press **F1** anywhere in the game. While the menu is open it owns your guitar and keyboard, so nothing you press reaches the game behind it.

| Guitar | Keyboard | Action |
|--|--|--|
| Strum up / down | ↑ / ↓ | Pick a setting (hold to scroll) |
| Green | → | Raise it / turn it on |
| Red | ← | Lower it / turn it off |
| Star Power | F1 / Esc | Close the menu |

Every change applies instantly and is saved.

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

STSuite runs inside Stage Tour through BepInEx 6, a mod loader. Windows, Steam version.

1. **Install BepInEx 6 (IL2CPP, x64).**
   Download `BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793+dbc82f0.zip` from the [BepInEx bleeding-edge builds](https://builds.bepinex.dev/projects/bepinex_be) page and extract it into your Stage Tour folder, the one with `StageTour.exe`.
   - In Steam: right-click Stage Tour, then **Manage** > **Browse local files**
2. **Run the game once** and wait for the main menu, then quit. The first launch takes a few minutes while BepInEx sets itself up.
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
| `Controls` | `MenuKey` | `112` | Key that opens the menu ([virtual-key code](https://learn.microsoft.com/windows/win32/inputdev/virtual-key-codes), F1) |
| `Controls` | `StartKeyEnabled` / `StartKey` | `true` / `13` | A key that works as Start (Enter) |

---

## 🗑️ Uninstalling

- **STSuite only:** delete `BepInEx/plugins/STSuite/`
- **Everything:** delete `BepInEx/`, `dotnet/`, `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and `changelog.txt` from the game folder, or use Steam's **Verify integrity of game files**

---

## 🐛 Troubleshooting

**Nothing changed in game**
BepInEx loads when the game starts. Close Stage Tour completely, launch it again, and check `BepInEx/LogOutput.log` for `STSuite ... loaded`.

**The highway looks the same in the menus**
STSuite changes the highway once a song starts.

**The game misbehaves after an update**
A Stage Tour update can break mods. Delete `BepInEx/plugins/STSuite/` and check for a new STSuite release.

---

## ⚠️ Disclaimer

STSuite is an unofficial fan mod. It is not affiliated with or endorsed by RedOctane Games. *Stage Tour* and related names are the property of their respective owners.

- STSuite is visual and convenience only: note timing, hit windows and scoring are untouched
- Play online or in parties with mods installed at your own discretion
- Back up your game folder before installing. Use at your own risk

---

## 🎮 Related Projects

- [Stage Tour](https://store.steampowered.com/app/4452700) - The rhythm game STSuite is made for
- [BepInEx](https://github.com/BepInEx/BepInEx) - The mod loader STSuite runs on
- [CHSuite](https://github.com/iamjrmh/CHSuite) - The all-in-one toolkit for Clone Hero

---

Made with 🎸 by JURMR
