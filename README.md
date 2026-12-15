<div align="center">
  <img src="docs/logo.jpg" alt="STSuite" width="320">
  <h1>STSuite by JURMR</h1>

An all-in-one mod for Stage Tour - your Clone Hero songs in Quickplay, Tour Mode and online lobbies, on guitar and drums, open notes like Clone Hero, Clone Hero note colors and highway images, a longer highway, a Clone Hero style camera, glowing HOPOs, a full keybind remapper, automatic updates, and an in-game menu to set it all up with your guitar.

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
| **Tour Mode** | Custom songs show up in your tour picks, with real note counts on the song cards |
| **Online** | Play custom songs online: the song list shows the ones every player in the lobby has, and everyone loads their own copy |
| **Custom Drums** | Every custom song with a drum chart plays on drums: pro cymbals, 2x kick, accents and ghosts, fills and drum rolls |
| **Open Notes** | Open chords played like Clone Hero, thicker open bars, and pink open strums vs. white open hammer-ons |
| **Note Colors** | Clone Hero color profiles for notes, frets, sustains and star power, a color editor with a live preview, and a one-click import from Clone Hero |
| **Highway Images** | Clone Hero highway images on Stage Tour's highway, imported from Clone Hero in one click |
| **Unlock All** | Every character, guitar, bass and drum kit, without touching your save |
| **Input Viewer** | Your frets and strum bar on screen, in a box that matches the game's own HUD |
| **Search** | Press **Tab** in the song list to search songs, artists, genres, albums, charters and years |
| **Keybind Remapper** | Rebind every guitar button and drum, and add a keyboard key to any of them |
| **Highway Length** | See much further down the note highway, so you have time to react |
| **Camera** | A flatter, Clone Hero style view where the highway fills the screen, with Tilt, Zoom and Height |
| **HOPO Highlight** | HOPOs glow brighter than strum notes, so you can tell them apart at a glance |
| **Note Size** | Make the notes bigger or smaller |
| **Track Speed** | Change your track speed mid-song from the STSuite menu |
| **Miss Sounds** | Turn off the miss and overstrum sound effects, and keep the song playing when you miss |
| **Auto Update** | New STSuite versions download in the background and install when you close the game |

---

## 🎛️ STSuite Menu

Press **Select** on your guitar in the menus, or **F1** anywhere (in a song too). The menu is built from Stage Tour's own panels, and while it's open nothing you press reaches the game behind it.

Settings are grouped into pages: **Highway**, **Camera**, **Notes**, **Audio**, **Customization**, **Controls** and **Custom Songs**, with **Auto Update** and the update button on the main page.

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
- **Lead** plays the chart's lead guitar, or its bass, rhythm or keys part when a song has no lead guitar, so bass-only songs play too
- **Groove** plays the chart's rhythm guitar, or else its bass
- **Drums** and **Pro Drums** play the chart's drum part, `.mid` and `.chart` alike: cymbals and toms (pro charts), the 2x kick on Expert+, accents, ghosts, flams, drum rolls and fills. Five-lane charts become four-lane the way YARG does it, and charts without fills get them, so star power can always be activated. Songs with only a drum chart show up too
- A difficulty the chart doesn't have plays the nearest one it does (easier first), so a song charted only on Expert still works on Easy

<p align="center">
  <img src="docs/drums.jpg" width="80%">
</p>

---

## 🗺️ Tour Mode

Custom songs join the tour: they show up in your song picks next to the game's songs, and their cards show the song's real Lead and Groove note counts.

<p align="center">
  <img src="docs/tour.jpg" width="80%">
</p>

- **Custom Songs in Tour** in the STSuite menu switches them on or off. Off = only the game's own songs in your tour picks
- A song with no Groove part (no rhythm or bass chart) shows 0 Groove notes
- Stage Tour's Tour Mode is for Lead/Groove and Arcade only, so custom drum charts play in Quickplay and online

---

## 🌐 Online

In an online lobby, the song list only shows the custom songs that **every** player in the lobby has, the same way Clone Hero does it. Pick any of them and everyone plays the same chart, each from their own copy.

- Every player needs **STSuite 2.1.0** or newer. A player without STSuite can't see or play custom songs
- Songs are matched by their chart, not their folder or file name, so the same song in different folders still matches
- STSuite players swap song lists when they join a lobby, and the list updates as players come and go. With a big library this takes a little while (about 25 seconds for 75,000 songs), so wait for the song list to update before picking a song
- When two players have different charts in folders with the same name, everyone plays the host's chart
- Libraries scanned with an older STSuite need one **Scan Songs** to be used online (the STSuite menu says so)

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
- **Input Viewer** shows your frets and strum bar in a box under the star meter, styled like the game's own HUD, so you can see every press on stream or in a recording. Keyboard players see the keys bound on this page light up; on drums the viewer hides itself. **Polling Rate** sets how often the game reads your guitar (Game Default, 250, 500 or 1000 Hz)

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

## 🟣 Open Notes

<p align="center">
  <img src="docs/opens.jpg" width="80%">
</p>

- **Open strums are pink, open hammer-ons and taps are white**, so you can tell them apart like fret HOPOs. Star power and missed open notes keep the game's own look, and drum kicks aren't touched
- **Open chords** (an open note with frets) are drawn as an open bar with the gems and played the Clone Hero way: hold the frets and strum
- **Open Note Thickness** makes the open bar thicker or thinner

---

## 🎨 Note Colors

Your Clone Hero colors in Stage Tour. Profiles use Clone Hero's own `.ini` format, so any Clone Hero color profile works as it is.

<p align="center">
  <img src="docs/colors.jpg" width="80%">
</p>

- **Note Colors** (Customization page) picks a profile from `BepInEx/config/STSuite/Colors`. It recolors the notes, open notes, fret rings, sustains and star power notes
- **Import Clone Hero Colors** copies every profile from your Clone Hero install in one go; **Open Colors Folder** opens the folder for your own
- **Color Editor**: pick a fret (or Open / Star Power), then set its hue, saturation and brightness with the strum bar, or paste a hex code. One color sets that fret's note, sustain and fret ring together. The live preview beside the menu shows the strikeline and a row of notes as you go. **New Profile** starts a copy, **Use Game Color** puts a fret back to Stage Tour's color

---

## 🖼️ Highway Images

Clone Hero highway images on Stage Tour's highway, scrolling with the notes.

<p align="center">
  <img src="docs/highways.jpg" width="80%">
</p>

- **Highway Image** (Highway page) picks an image from `BepInEx/config/STSuite/Highways`, with a live preview beside the menu. `Stage Tour` = the game's own highway
- **Import Clone Hero Highways** copies every highway image from your Clone Hero install; **Open Highways Folder** opens the folder for your own `.png` and `.jpg` images
- Transparent PNGs blend over the game's highway, like they do in Clone Hero

---

## 🔓 Unlock All

**Unlock All** (Customization page) unlocks every character, guitar, bass and drum kit, or pick just **Characters**, **Guitars**, **Basses** or **Drums**. The unlocks only exist while STSuite runs and are never written to your save, so turning it off brings back exactly what you had earned.

---

## 🔄 Updates

STSuite checks for a new version each time the game starts.

- With **Auto Update** on (the default), a new version downloads in the background and installs by itself when you close the game. Your settings and song library are kept
- The **Update** row in the STSuite menu installs it right away: the game closes, STSuite updates and the game starts again
- A notice on the main menu tells you when a new version is out

**Game updates:** every STSuite feature loads on its own. When Stage Tour updates, BepInEx rebuilds its view of the game and STSuite checks every hook against it before using it: a hook whose game code changed shape is never switched on, and one that fails while you play turns itself off and hands that moment back to the game instead of crashing it. Only the affected feature stops, the rest keeps working, and a notice on the main menu says which one. A fixed STSuite then arrives through Auto Update.

---

## 🔊 Audio

| Setting | What it does |
|--|--|
| **Miss Sound Effect** | Off = no sound when you miss a note or overstrum |
| **Mute on Miss** | Off = your part of the song keeps playing when you miss, like Clone Hero's option |

---

## 📥 Installation

Windows, Steam version of Stage Tour.

**Installer (recommended)**

1. Download `STSuite-<version>-Setup.exe` from the [**latest release**](https://github.com/iamjrmh/STSuite/releases/latest) and run it.
2. It finds Stage Tour, installs BepInEx and STSuite, and can set up your Clone Hero songs folder.
3. Launch the game. The first launch with BepInEx takes a few minutes while it sets itself up.

STSuite keeps itself up to date after that (see [Updates](#-updates)). Run the installer again to repair or uninstall.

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
| `Notes` | `OpenThickness` | `2` | Open note thickness. `1` = vanilla |
| `Highway` | `Image` | `Stage Tour` | Highway image file name from `BepInEx/config/STSuite/Highways`. `Stage Tour` = the game's own |
| `Customization` | `ColorProfile` | `Stage Tour` | Color profile name from `BepInEx/config/STSuite/Colors`. `Stage Tour` = the game's colors |
| `Customization` | `UnlockAllCharacters` / `Guitars` / `Basses` / `Drums` | `false` | Unlock All, per collection |
| `Input` | `InputViewer` | `false` | Show the input viewer in songs |
| `Input` | `PollingRate` | `0` | How often the game reads guitars, in Hz. `0` = the game's own rate |
| `Songs` | `Folder` | empty | Your Clone Hero songs folder. Empty = no custom songs |
| `Songs` | `Shown` | `All` | `All`, `BuiltIn` or `Custom` songs in the song list |
| `Songs` | `CustomSongXp` | `true` | Custom songs earn XP |
| `Songs` | `TourCustomSongs` | `true` | Custom songs in your tour picks |
| `Gameplay` | `MissSound` | `true` | Miss and overstrum sound effects |
| `Gameplay` | `MuteOnMiss` | `true` | Mute your part of the song when you miss |
| `General` | `CheckUpdates` | `true` | Look for a new STSuite when the game starts |
| `General` | `AutoUpdate` | `true` | Download new versions in the background and install them when the game closes |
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
Check **Song Folder** in the STSuite menu, then **Scan Songs**. Songs without any guitar, bass, keys or drum chart are left out.

**The highway looks the same in the menus**
STSuite changes the highway once a song starts.

**Online, a friend gets sent back to the menu when a custom song starts**
Every player in the lobby needs STSuite 2.1.0 or newer: update with the **Update** row in the STSuite menu. Wait for the song list to update after someone joins before picking a song.

**A feature stopped working after a Stage Tour update**
STSuite turns off just the feature the update broke and tells you which on the main menu. Keep **Auto Update** on and the fix installs by itself; until then the rest of STSuite keeps working. If the game itself misbehaves, delete `BepInEx/plugins/STSuite/` and check for a new STSuite release.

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
