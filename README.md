<h1 align="center">cnc-jukebox</h1>

<p align="center">
  <img src="docs/logo.svg" width="128" alt="cnc-jukebox logo">
</p>

***English** · [Deutsch](README.de.md)*

The music of the **Command & Conquer Remastered Collection**, outside the game.

The game's music jukebox, rebuilt as a standalone Linux window: same layout,
same skin, same typefaces, same captions in your system's language — all of it
read from your own installation at runtime.

> **You need your own copy of the game.** This repository ships no audio, no
> artwork, no extracted data and no game code — only a program that reads the
> files already on your disk. Linux only.

---

## Why a standalone jukebox

- **The soundtrack without the game.** Twelve hours of it, playing while you do
  something else, without a 26 GB game running to hear it.
- **The jukebox the game keeps to itself.** In the game it is reachable only
  from a menu, and only while the game runs. Here it is a window like any
  other, and its playlist survives independently.
- **Every track, not only the unlocked ones.** Classic recordings and Bonus
  arrangements sit in the same list as the Remastered ones, filtered however
  you like.
- **The tracks as files, too.** A separate program,
  [the exporter](https://github.com/SoulInfernoDE/cnc-remastered-jukebox-trackexport),
  writes all 203 of them out for a phone, a car, or anywhere the game will
  never run.
- **Nothing is modified.** No patched binaries, no replaced files, no injected
  code. The jukebox reads the installation and writes only its own settings, so
  there is nothing to undo and nothing for an update to break.

## Requirements

- Command & Conquer Remastered Collection, installed (Steam, Origin/EA, GOG)
- Linux, `python3` 3.6 or newer
- `PyQt5`, `ffmpeg`, and one of `paplay`, `aplay` or `ffplay` for output

```bash
sudo apt install python3-pyqt5 ffmpeg      # Debian / Ubuntu
sudo dnf install python3-qt5 ffmpeg        # Fedora (ffmpeg via RPM Fusion)
sudo pacman -S python-pyqt5 ffmpeg         # Arch
```

**If PyQt5 is installed and the jukebox still says it is missing**, it belongs
to a different interpreter than the one `python3` points at — which is the
normal state of a machine that uses uv, pyenv or a packaged virtual
environment. Nothing needs doing: the jukebox looks for an interpreter that
has Qt, hands over to it, and remembers the answer. Where no interpreter on
the machine has one, it sets up a private environment in
`~/.cache/cnc-jukebox/venv` and installs PyQt5 from PyPI into that instead —
a download, and therefore the last resort rather than the first move.

To decide yourself: `CNC_JUKEBOX_PYTHON=/usr/bin/python3 ./cnc-jukebox` names
an interpreter, and `CNC_JUKEBOX_NO_VENV=1` forbids the private environment.
See [`docs/PYTHON.md`](docs/PYTHON.md).

## Install

```bash
git clone https://github.com/SoulInfernoDE/cnc-remastered-jukebox-gui.git
cd cnc-remastered-jukebox-gui
```

There is nothing to build. The game directory is found automatically —
standard Steam, Flatpak, Snap, and any extra library listed in
`libraryfolders.vdf`. `CNC_REMASTERED_DIR` overrides the search if that fails.

To put the jukebox in your application menu, or as a row on the bottom of the
game's own launcher when you press Play in Steam, see
[`docs/STEAM.md`](docs/STEAM.md).

## The jukebox

```bash
./cnc-jukebox                 # last skin used, system language
./cnc-jukebox -s td           # Tiberian Dawn
./cnc-jukebox -s allied       # Red Alert, Allied
./cnc-jukebox -l EN-US        # override the language
```

The window is frameless, so only the jukebox itself is on screen. Drag it by
any empty part of the panel; Escape or **Exit** closes it, F11 toggles
fullscreen, Space toggles playback.

Left-click a track to select it, right-click to move it between the two lists,
double-click to play. The filters, shuffle, the gap and volume sliders and the
progress bar all behave as they do in the game. The emblem of the playing
track turns while it plays.

Three controls in the header, each with a hover hint:

| | |
| --- | --- |
| **Left fastener** | opens this project on GitHub |
| **Folder** | opens the soundtrack folder, where the exporter writes its files |
| **Right fastener** | changes the skin, the way the game puts up a building |

Two more at the bottom: **Exit**, and a button that switches between the
jukebox and the **Soundbox** — a second screen listing all 1286 sound effects
in the game beside 409 animated units and structures.

Every button has a voice from the matching game. **Button sounds**, beside
shuffle, turns that off; the music and the sound previews are unaffected.
Settings live in `~/.config/cnc-jukebox/playlist.json`.

## Exporting the soundtrack

That is a separate program in a repository of its own:
[**cnc-remastered-jukebox-trackexport**](https://github.com/SoulInfernoDE/cnc-remastered-jukebox-trackexport).
It writes all 203 tracks as tagged files, named exactly the way this jukebox
names them — 12 hours 6 minutes, about 1.6 GiB. It needs neither PyQt5 nor a
sound server: one script on top of `python3` and `ffmpeg`.

The **Folder** button above opens the directory it writes to.

## How it works

The interesting parts are written down rather than left in the code:

| | |
| --- | --- |
| [`docs/FILE-FORMATS.md`](docs/FILE-FORMATS.md) | the MEG container, the `.LOC` string table, the track list |
| [`docs/JUKEBOX-UI.md`](docs/JUKEBOX-UI.md) | the game's `.BUI` layouts, textures, fonts and sprite atlas |
| [`docs/REBUILD.md`](docs/REBUILD.md) | what the rebuild does with all that, and where the game's data surprises |
| [`docs/STEAM.md`](docs/STEAM.md) | the launcher companion, and why this is not a Workshop item |
| [`docs/PYTHON.md`](docs/PYTHON.md) | how an interpreter with Qt is found, and what to do when none has it |

Each of them is also available in German; the link sits at the top of each.

## No screenshots

Any picture of the running window would be a picture of EA's artwork, so there
are none here.

## Legal

This is an unofficial fan project. It is **not affiliated with, endorsed by, or
sponsored by** Electronic Arts, Petroglyph Games or Valve. "Command & Conquer",
"Red Alert" and "Tiberian Dawn" are trademarks of Electronic Arts Inc.

The repository ships no game content whatsoever — no audio, no artwork, no
extracted data, and no code from the game. It reads only files that a licensed
installation already put on your own machine, and is intended for personal use
with a copy you own. Do not redistribute what it produces.

The music is by Frank Klepacki, and for the Bonus arrangements by Frank
Klepacki & The Tiberian Sons.

## License

[MIT](LICENSE) — applies to this project's own code only, not to anything it
reads or produces.
