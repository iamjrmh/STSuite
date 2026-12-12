<div align="center">
  <h1>STSuite by JURMR</h1>

An all-in-one mod toolkit for Stage Tour - see further down the highway, tune your track speed mid-song, and make the game play the way you're used to from Clone Hero.

[![Platform](https://img.shields.io/badge/platform-Windows-green)](https://github.com/iamjrmh/STSuite)
[![Game](https://img.shields.io/badge/game-Stage%20Tour-E63B9E)](https://store.steampowered.com/app/4452700)
[![Loader](https://img.shields.io/badge/loader-BepInEx%206%20IL2CPP-6C3BFF)](https://github.com/BepInEx/BepInEx)
[![Built with](https://img.shields.io/badge/built%20with-C%23%20%2F%20.NET%206-512BD4)](https://dotnet.microsoft.com)
</div>

---

## ✨ What's Inside

| Mod | Description |
|--|--|
| **Highway Plus** | See up to 2.5x further down the note highway, with Track Speed and Highway Length sliders in the pause menu |

### Coming soon

| Feature | Description |
|--|--|
| **STSuite in-game menu** | Configure every STSuite mod from custom menus and buttons inside Stage Tour, no config files needed |
| **Camera** | An optional flatter, Clone Hero style camera so the highway fills more of the screen |
| **Visibility Plus** | Clone Hero / Guitar Hero style glowing HOPOs and less highway flicker |

---

## 🛣️ Highway Plus

Stage Tour draws a ~70-unit highway but hides everything above roughly 58% of the screen, so you only ever see the first ~21 units of it. Highway Plus moves that cut-off further up the screen. Nothing else is touched: the camera, highway model, note spawning, track speed, hit windows, calibration and scoring all stay vanilla.

<details>
<summary><h3 align="center">Highway Plus Preview</h3></summary>
<p align="center">
  <img src="docs/highway-before.jpg" width="45%">
  <img src="docs/highway-after.jpg" width="45%">
</p>
<p align="center"><i>Vanilla (left) and 2.5x (right), same song a fraction of a second apart.</i></p>
</details>

### Features
- **Longer highway** - see up to 2.5x further ahead (21 units in vanilla, 53 at 2.5x)
- **Highway Length slider** - in the player profile settings panel, right under **Track Speed**
- **Pause menu sliders** - **Track Speed** and **Highway Length** while paused in a song, applied as soon as you resume
- **Keyboard shortcuts** - **F9** shorter, **F10** longer, mid-song
- **Star power tint stretched to match** - it still reaches the end of the highway
- **Saved between sessions**

### Highway Length

| Setting | Effect |
|--|--|
| **1.0** | Vanilla |
| **2.0** | See twice as far ahead |
| **2.5** | Maximum, the end of the game's highway model |

### Configuration

`BepInEx/config/local.stagetour.highwayplus.cfg` is created on first launch.

| Section | Key | Default | Description |
|--|--|--|--|
| `Highway` | `LengthMultiplier` | `2.0` | How far ahead you can see. `1` = vanilla, max `2.5` |
| `Highway` | `VisibleCutoffScreenY` | `0` | Override: exact screen height (0 = bottom, 1 = top) where the highway fades out. `0` = use `LengthMultiplier`. Vanilla is about `0.58` |
| `Highway` | `FarEndMargin` | `0.04` | Part of the highway model kept hidden at its far end so its edge never shows |
| `Hotkeys` | `Enabled` | `true` | Turn the keyboard shortcuts on or off |
| `Hotkeys` | `ShorterKey` / `LongerKey` | `120` / `121` | [Windows virtual-key codes](https://learn.microsoft.com/windows/win32/inputdev/virtual-key-codes), F9 / F10 by default |
| `Debug` | `VerboseLogging` | `false` | Log extra detail to `BepInEx/LogOutput.log` |

---

## 📥 Installation

STSuite runs inside Stage Tour through BepInEx 6, a mod loader. Windows only, Steam version.

1. **Install BepInEx 6 (IL2CPP, x64).**
   Download `BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793+dbc82f0.zip` from the [BepInEx bleeding-edge builds](https://builds.bepinex.dev/projects/bepinex_be) page and extract it into your Stage Tour folder, the one with `StageTour.exe`.
   - In Steam: right-click Stage Tour, then **Manage** > **Browse local files**
2. **Run the game once** and wait for the main menu, then quit. The first launch takes a few minutes while BepInEx sets itself up. If Stage Tour was already open when you installed BepInEx, close it and launch it again.
3. **Install STSuite.** Download `STSuite-v0.1.0.zip` from the [**latest release**](https://github.com/iamjrmh/STSuite/releases/latest) and extract it into the same Stage Tour folder. You should end up with:
   ```
   STAGE TOUR/
   ├─ StageTour.exe
   └─ BepInEx/
      └─ plugins/
         └─ HighwayPlus/
            └─ HighwayPlus.dll
   ```
4. Launch the game and start a song.

---

## 🔨 Building from Source

Requirements: the .NET 6+ SDK and a Stage Tour install with BepInEx already set up and launched once, so `BepInEx/interop` exists.

```bat
build.bat "D:\SteamLibrary\steamapps\common\STAGE TOUR"
```

`build.bat` builds every mod in Release, copies each DLL into the game's `BepInEx/plugins/` folder and packs `dist/STSuite-v<version>.zip` for a GitHub release. To build one mod by hand:

```sh
dotnet build HighwayPlus -c Release -p:GameDir="C:\Path\To\STAGE TOUR"
```

The game's own assemblies are referenced from your install and are never committed to this repo.

---

## 🗑️ Uninstalling

- **One mod:** delete its folder in `BepInEx/plugins/`
- **Everything:** delete `BepInEx/`, `dotnet/`, `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` and `changelog.txt` from the game folder, or use Steam's **Verify integrity of game files**

---

## 🐛 Troubleshooting

**Nothing changed in game**
BepInEx only loads when the game starts. Close Stage Tour completely and launch it again, then check `BepInEx/LogOutput.log` for `Highway Plus 1.0.0 loaded`.

**The highway looks the same in the menus**
Highway Plus applies once a song's highway is set up. Start a song.

**The game misbehaves after an update**
A Stage Tour update can break the mods. Remove the plugin folder and check for a new STSuite release.

**A Track Speed change from the pause menu is gone after a restart**
Set it again from the profile settings panel, which saves it to your profile.

---

## 📄 Credits

Highway Plus started as a fork of [Stage Suite](https://github.com/jakequi/stage-suite) by **jakequi**. STSuite is maintained by JURMR (iamjrmh).

---

## ⚠️ Disclaimer

STSuite is an unofficial fan project. It is not affiliated with or endorsed by RedOctane Games. *Stage Tour* and related names are the property of their respective owners.

- The mods are visual only: note timing, hit windows and scoring are untouched
- Play online or in parties with mods installed at your own discretion
- Back up your game folder before installing. Use at your own risk

---

## 🎮 Related Projects

- [Stage Tour](https://store.steampowered.com/app/4452700) - The rhythm game this toolkit supports
- [Stage Suite](https://github.com/jakequi/stage-suite) - The original Highway Plus and Visibility Plus by jakequi
- [BepInEx](https://github.com/BepInEx/BepInEx) - The mod loader STSuite runs on
- [CHSuite](https://github.com/iamjrmh/CHSuite) - The all-in-one toolkit for Clone Hero

---

Made with 🎸 by JURMR
