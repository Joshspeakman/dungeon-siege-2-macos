# Dungeon Siege II for Apple Silicon Macs

![Dungeon Siege II, native on Apple Silicon](media/hero.jpg)

[![Buy me a Continue on Ko-fi](https://img.shields.io/badge/Buy_me_a_Continue_%7C_%245-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/speakerjosh)

Dungeon Siege II (GOG release 2.3), statically recompiled from your own copy into native arm64 code and run on Metal,
as [dungeon-siege-macos](https://github.com/Joshspeakman/dungeon-siege-macos) does for Dungeon Siege 1. No Wine, no
Rosetta, no emulator. Nothing from the game is in this repository or in the download: the app is built locally from
your copy, and your game folder is only read. There are two ways to install:

- **Download the app** ([Releases](https://github.com/Joshspeakman/dungeon-siege-2-macos/releases)): drag it to
  Applications, open it and drop your Dungeon Siege II folder on it. It checks your copy, builds the game on your Mac
  in about six minutes and starts it. No developer tools, no Terminal. See [Install the app](#install-the-app).
- **Build from source** with `./install.sh` (below): also installs straight from the GOG offline installer, and
  installs the Nightly app.

**Status: beta.** [Beta 3](https://github.com/Joshspeakman/dungeon-siege-2-macos/releases/tag/beta-3) is the first
drag-and-drop download: a ready-made app with a setup window in the game's look that builds the game from the folder
you drop on it, and updates itself from the [releases page](https://github.com/Joshspeakman/dungeon-siege-2-macos/releases).
It also adds native EAX environmental audio (the launch window's Audio row) and runtime fixes for multiplayer
(connections and sockets). Single player is playable:

- the main menu, hero creation, the intro movie and opening cutscene;
- gameplay: the world, characters, the HUD, dialogue, combat, spells and powers; saving and loading;
- the display's own resolution, up to 120 fps, in real macOS full screen with Game Mode, with a larger interface on
  high-resolution displays if wanted;
- the game's shader effects (Options → Video → Shaders), translated from its HLSL to Metal;
- a View Distance setting that pushes out each area's fog, like the SeeFar mods;
- sound (Miles) and movies (Bink), recompiled from the DLLs in your game folder;
- multiplayer switched back on (the GOG release disables it): LAN games (host, join, play together) with no CD key and
  no online service; the internet lobby signs in to OpenSpy with an original retail CD key.

From source:

```sh
xcode-select --install                     # once: clang, git and python3
git clone https://github.com/Joshspeakman/dungeon-siege-2-macos.git && cd dungeon-siege-2-macos
./install.sh --gog-installer ~/Downloads/setup_dungeon_siege_2_*.exe   # needs: brew install innoextract
#   or: ./install.sh --game-dir "/path/to/Dungeon Siege 2"
open ~/Applications/"Dungeon Siege II Native.app"
```

## Screenshots

| | |
|---|---|
| ![The launch window](media/screenshots/screenshot-launcher.png) | ![Treetop walkway](media/screenshots/screenshot-01-treetop-walkway.jpg) |
| ![Treetop bridges](media/screenshots/screenshot-02-treetop-bridges.jpg) | ![Character select](media/screenshots/screenshot-04-character-select.jpg) |

## Requirements

- A Mac with **Apple Silicon** (M1 or later). The installer stops on an Intel Mac. The downloaded app needs **macOS 14** or
  newer.
- About 7 GB free for the downloaded app's copy of the game and the built game code (from the same disk the copy is an
  APFS clone, which takes almost no space).
- Only to build from source: the **Xcode Command Line Tools**: `xcode-select --install` (installs `clang`, `git` and `python3`). The full Xcode
  isn't needed.
- On the first build the recompiler makes a Python environment in `recomp/.venv` and installs `capstone` and `unicorn`
  into it with pip, so the first install needs an internet connection.
- Build time and peak disk use have not been verified for a clean install. Allow room for your game files,
  generated source and object files, the app, and additional update worktrees; time varies with the Mac. The game
  is recompiled on every update.
- Optional: [Homebrew](https://brew.sh) and `brew install innoextract`, for installing from the GOG offline installer.
- **Dungeon Siege II, GOG release 2.3** (offline installer build 37617). The installer checks the SHA-256 of
  `DungeonSiege2.exe` and refuses anything else:

  | Edition | `DungeonSiege2.exe` SHA-256 |
  |---|---|
  | GOG 2.3 | `c17e1cc9e01b5d2439a92e06b905040379ad4bb8618b822582c46f5fa29db4e2` |

  The Steam release, retail discs, other patch levels, modified executables and the Broken World expansion (a separate
  executable) are not supported.

## Install the app

1. Download `Dungeon-Siege-II.dmg` from the newest
   [release](https://github.com/Joshspeakman/dungeon-siege-2-macos/releases), open it and drag **Dungeon Siege II** to
   Applications.
2. Open it. The first time, macOS stops it, because the app isn't signed with a paid Apple developer certificate:
   click Done, open System Settings → Privacy & Security, scroll down and click **Open Anyway** next to Dungeon Siege
   II. This is needed once.
3. A setup window in the game's look asks for your game. Give it your Dungeon Siege II folder (GOG 2.3, the one that
   holds `DungeonSiege2.exe`) any of three ways:
   - drop the folder onto the window;
   - drop it onto the app's icon (in the Dock or in Applications);
   - or put it in `~/Games/Dungeon Siege II/Put Game Files Here` (the window shows that folder) and open the app again.

   It takes an installed or unpacked game folder, not GOG's offline installer (`setup_dungeon_siege_2_*.exe`): unpack
   that first (`innoextract` does it on a Mac), or build from source with `--gog-installer`.
4. The app checks `DungeonSiege2.exe` and the game's files and says what's wrong if anything is. Then it copies the
   game into `~/Games/Dungeon Siege II/game-files`, builds the game's code for your Mac with the compiler it carries
   (about 6 minutes on an M1 Pro) and opens the launch window. It offers to move the folder you dropped to the Trash;
   it no longer needs it.

That happens once. Later launches go straight to the launch window; if an update changes the game code, the next
launch rebuilds it by itself.

| What | Where (downloaded app) |
|---|---|
| The app | `/Applications/Dungeon Siege II.app` (or wherever you dragged it) |
| Your game, copied | `~/Games/Dungeon Siege II/game-files` |
| The built game code | `~/Games/Dungeon Siege II/recomp` |
| Saves and the game's settings | `~/Games/Dungeon Siege II/drive_c/Users/player/Documents/My Games/Dungeon Siege 2` |
| Launch window settings, CD-key hash, log, crash reports | `~/Games/Dungeon Siege II` |

Saves from an app built from source can be copied into the saves folder above.

## Getting the game files onto the Mac

For a source build:

| You have | Command |
|---|---|
| The GOG offline installer (`setup_dungeon_siege_2_*.exe`, from your GOG library's "offline backup game installers") | `./install.sh --gog-installer ~/Downloads/setup_dungeon_siege_2_*.exe`: unpacked with `innoextract` into the data folder (`gog-extract`), and the app reads the game from there |
| The game installed or unpacked somewhere (for example copied from a Windows PC) | `./install.sh --game-dir "/path/to/Dungeon Siege 2"` (the folder that holds `DungeonSiege2.exe`) |

The game is copied into the data folder (`game-files`; from the same disk an APFS clone, which takes almost no space),
so the folder you named can be deleted afterwards; `--in-place` reads it there instead, and then it has to stay. It
is never changed.

## Build from source

```sh
git clone https://github.com/Joshspeakman/dungeon-siege-2-macos.git
cd dungeon-siege-2-macos
./install.sh --gog-installer ~/Downloads/setup_dungeon_siege_2_*.exe
```

This recompiles the game and installs **`~/Applications/Dungeon Siege II Native.app`** (shown as *Dungeon Siege II*).
Keep the cloned folder: the app's Updates row rebuilds from it.
Keep the clone in a path without spaces: the current compile scripts split source paths on whitespace.

On an interactive stable install without a stored key, the script ends by
offering to store a CD key for online play; press Return to skip (LAN games don't need one).

Every `install.sh` option:

| Option | What it does |
|---|---|
| `--game-dir DIR` | Build from a game folder holding `DungeonSiege2.exe`. |
| `--gog-installer FILE` | Unpack the GOG offline installer into `<data>/gog-extract` and build from that. |
| `--cd-key` | Ask for the 25-character product key of your own original retail copy and store only its hash, for the internet lobby (`DS2_CDKEY=<key>` gives it without the prompt). Works on its own or with a game option. |
| `--cd-key --reg-file FILE` | Write that hash as a `.reg` file for a Windows (or Wine/Proton) player to import instead. Nothing on this Mac changes. |
| `--nightly` | Install **Dungeon Siege II Nightly.app** next to the stable app, built from the `nightly` branch (see *Updating*). |
| `--app-dir DIR` | Where the app goes (default `~/Applications`). See the updater limitation below. |
| `--data-dir DIR` | Where saves, settings, logs and the copy of the game go (default `~/Games/DungeonSiege2Native`). See the updater limitation below. |
| `--in-place` | Read the game from `--game-dir` instead of copying it into the data folder (that folder then has to stay). |

With no game option, `install.sh` rebuilds from the game folder the installed app already uses. The install downloads
the launch window's banner (Dungeon Siege II's key art from Steam's store) for your Mac; `DS_NO_DOWNLOADS=1` skips it,
and the window then shows the game's own logo.

### What goes where

| Location | Contents |
|---|---|
| Your game folder | Only read, never changed; copied into `<data>/game-files` (unless `--in-place`), so it can be deleted. |
| `~/Applications/Dungeon Siege II Native.app` | The recompiled game, built on your Mac from your copy. |
| `~/Games/DungeonSiege2Native` | The data folder: saves and the game's settings (`drive_c/Users/player/Documents/My Games/Dungeon Siege 2`; multiplayer parties in `Save/MultiPlayer`), the launch window's choices, the stored CD-key hash (`cdkey-hash.txt`), the log (`DungeonSiege2Native.log`), update output (`update.log`), crash reports (`CrashReports/`), the Test Lab's own copy of your saves (`test-lab/`), and the unpacked game for `--gog-installer`. |
| The cloned repository | The recompiler, its Python environment (`recomp/.venv`), the generated code (`recomp/work`, never committed) and the update builds (`build/stable`, `build/nightly`). |

## The launch window

Opening the app shows the launch window first: the game's key art, the Game row, then Display, Graphics, Audio, Online and
Updates as buttons that show what's chosen. Press **Play** (or Return); display choices are remembered. The Game row starts on Dungeon Siege II each time;
choose Test Lab again when you want it.

| Setting | Choices |
|---|---|
| Game | **Dungeon Siege II** (the campaign, and multiplayer from the main menu) · **Test Lab** (below) |
| Display → Resolution | the display's own resolution (recommended), its full Retina size, and standard sizes that fit |
| Display → Interface Size | 100% to 300%: the game runs at the resolution divided by it (a larger interface), and the screen is drawn at the full resolution, so the world stays sharp; only sizes leaving at least 800×600 are offered |
| Display → Frame Rate | **Automatic** (120 fps on a 120 Hz display, 60 in the heaviest scenes) · 120 (only on displays reporting at least 120 Hz) · 60 · 30 · Unlimited |
| Display → View Distance | **Original** · Far (125%) · Farther (150%, like SeeFar) · Very Far (200%) · Horizon (250%) · Maximum (300%) |
| Display → Gamma, Notch | the game's brightness; on a Mac with a notch, **Hide the Notch** (the picture below the camera) or **Around the Notch** (the whole display) |
| Graphics | the game's own Shaders (Game's Choice until one is picked, Off, Standard, Advanced), Shadows, Texture Filtering and Object Detail, written to its settings (`prefs.gas`), so its Video page needn't be used |
| Audio → Environmental Audio | **Standard** · EAX (the game's environmental settings through native Core Audio) |
| Online | the CD key for the internet lobby (only a hash of it is stored; **Remove Key** deletes it); LAN games need none |
| Updates | the downloaded app: whether a newer release is out (press to install it); built from source: the newest commit of the app's branch on GitHub (press to rebuild). See below |

**Test Lab** (the Game row): the game in a window beside a panel that travels anywhere in the map, spawns enemies,
gives gear and casts every spell and power, with a record of each test, on copies of your saves (yours are never
changed). See [docs/TEST-LAB.md](docs/TEST-LAB.md).

The first time you host or look for a multiplayer game, macOS asks whether Dungeon Siege II may find devices on your
local network, and the firewall (if it is on) whether it may accept incoming connections. Allow both. **Cmd+Q** quits
the game.

EAX is implemented in software on the Mac: the original Miles provider feeds DirectSound3D and EAX 1.0/2.0 properties into the native mixer. Room decay, early reflections, high-frequency damping, source positioning, distance, cones, Doppler, obstruction and occlusion are processed before Core Audio output. The game controls which sounds enter the room effect, so dry areas and sounds remain dry. This reproduces the environmental behavior, not the exact sound of a particular Creative card. The setting is shared with the game's `eax_enabled` preference.

## Updating

**The downloaded app** updates from the releases page: the launch window's **Updates** row shows when a newer release
(betas included) is out, and pressing it downloads that release and swaps it in. Your game copy, saves, settings and
CD key stay; if the new release changes the game code, the next launch rebuilds it from your copy. If the app sits
somewhere it can't write to, download the new release and drag it in instead.

**An app built from source:** the launch window's **Updates** row asks GitHub for the newest commit of the app's branch: `main` for
*Dungeon Siege II*, `nightly` for *Dungeon Siege II Nightly*. When it says **Update available**, press it. The new
version is checked out into `build/stable` (or `build/nightly`) inside your clone, the app is rebuilt from your copy of
the game (with a progress window), and offers a Restart button when it finishes.
Your own checkout, game folder, saves, settings
and CD key are left as they are. The output goes to `update.log` in the data folder.

Keep the clone in the same place. *Not available* means the app has no usable updater script; *Couldn't check*
means the script failed to read the remote branch, for example because the clone moved, GitHub was unreachable or
git needed a sign-in. Press the row to retry.

**Known limitation:** the updater runs the new `install.sh` without the options you first installed with. If you used
`--app-dir` or `--data-dir`, update by hand with the same options. The updater searches the default app folder,
so it may fail to find your app or use another installed copy, and it rebuilds with the default data folder.

**By hand:** `git pull`, then run `./install.sh` again (with the same `--app-dir`/`--data-dir`, if any; the game
folder is remembered). Use `./install.sh --nightly` for the Nightly app.

**Stable and Nightly.** New work lands on the `nightly` branch first and reaches `main` once it has proven itself.
`./install.sh --nightly` builds the newest `nightly` in `build/nightly` (your checkout stays as it is) and installs
**Dungeon Siege II Nightly.app** next to the stable app, with its own icon. Both share the data folder (saves and
settings); each keeps its own log. Run it again, or use its Updates row, to update it.

## Uninstalling

The downloaded app: move `Dungeon Siege II.app` to the Trash, and `~/Games/Dungeon Siege II` too if you no longer want
your saves and the game copy.

Built from source: delete `~/Applications/Dungeon Siege II Native.app` (and `Dungeon Siege II Nightly.app`), the cloned folder, and
`~/Games/DungeonSiege2Native` if you no longer want your saves. Your game folder was never changed.

## Multiplayer

The GOG release ships with the Multiplayer button switched off, and GameSpy, the service the game was built on, closed
in 2014. This port switches it back on and points the game at [OpenSpy](https://openspy.net), the community-run
replacement. Dungeon Siege II goes through a lobby for every kind of game.

- **LAN:** Local Network → the LAN lobby → host or join, Ready, Start, and everyone plays in the same world. No CD key
  and no internet connection needed (the lobby runs on the players' own machines). Multiplayer parties are kept apart
  from single-player saves. Tested with two copies on one Mac; not yet between two Macs or with a PC.
- **Internet:** signs in to OpenSpy and shows the game list, parties and chat rooms. It needs the CD key of an
  original retail copy: the Steam and GOG releases come without one, and this port doesn't work around the key check.
  Hosting and joining over the internet are not tested.

Details, the CD key, PC players and settings: [docs/MULTIPLAYER.md](docs/MULTIPLAYER.md).

## Known issues

- Multiplayer: see the testing limits above. After leaving the lobby for a single-player game, the lobby's Party
  Selection window stays drawn over the top left of the screen. The intro movie plays on every machine when a game
  starts (Esc skips it). Two copies on one Mac show red connection bars in the staging area.
- Of the shader effects, the water and the glow are seen in play; heat shimmer, shadow blur, ice, specular and Dot3
  lighting are checked by render tests only. Distant water looks hazy with shaders on; that comes from the game's own
  water shader, which fogs by distance.
- Around the Notch uses a borderless window without Game Mode. [Game Mode](https://support.apple.com/en-us/105118) requires macOS 14 or later and macOS full screen.
- C++ exception catch continuations aren't implemented (the game hasn't needed them).
- Not supported: the Broken World expansion and the Steam and retail releases.
- Input is implemented for keyboard, mouse and trackpad. There is no built-in controller support; external
  controller-to-keyboard/mouse remapping has not been tested.

Open issues: [github.com/Joshspeakman/dungeon-siege-2-macos/issues](https://github.com/Joshspeakman/dungeon-siege-2-macos/issues).

## Troubleshooting

- **macOS says the downloaded app "can't be opened" or "is damaged":** it's unsigned, so use System Settings → Privacy &
  Security → Open Anyway (see [Install the app](#install-the-app)). "Damaged" means the download was cut short:
  download it again.
- **The setup window says the folder isn't Dungeon Siege II 2.3, or names a missing file:** drop the installed (or
  unpacked) GOG 2.3 folder that holds `DungeonSiege2.exe`.
- **"... is not the GOG Dungeon Siege II 2.3 release"** (or "not the original GOG 2.3 DungeonSiege2.exe"): the folder
  holds another version of the game (Steam, disc, another patch level, or a modified executable).
- **"no DungeonSiege2.exe in ..."**: give `--game-dir` the folder that holds `DungeonSiege2.exe`.
- **"clang is missing" or "python3 is missing":** run `xcode-select --install`.
- **"innoextract is needed for --gog-installer":** `brew install innoextract`.
- **"the native build is for Apple Silicon Macs":** the build needs an M-series Mac.
- **"Could not find a valid CDKey"** in the internet lobby: store your retail key in the launch window's Online row, or
  with `./install.sh --cd-key`. LAN games don't need one.
- **A crash or freeze:** the app writes a report to `~/Games/DungeonSiege2Native/CrashReports` and offers it on the
  next launch. Attach it, and the log (`~/Games/DungeonSiege2Native/DungeonSiege2Native.log`), when reporting a
  problem.
- **An update fails:** read `update.log` in the data folder; retry by hand with `git pull` and the same install options (including
  `--nightly` for Nightly). Build errors still need to be resolved.

## Tests

The game itself has been checked by playing (menus, hero creation, movies, the opening of the campaign, save/load,
spells and powers in the Test Lab, LAN games) and a 6-minute random-input soak. Tools in `recomp/tests`:

- `fx_render_test.m`: renders each of the game's pixel shaders, as the port compiles them, with known inputs and
  checks what they compute (156 checks; needs the `.fx` files extracted from your copy); `hlsl_check.m` compiles
  every effect pass to Metal;
- `dp8test.c` and `dp8fuzz.c`: the DirectPlay 8 transport against Microsoft's protocol examples, a loopback session
  with packet loss, and hostile input;
- `test_lab_test.py`: the Test Lab's archive, parser and protocol code, without game files;
- `renderer_init_test.m`, `frame_trace_test.c`: Metal buffer source bounds and safe frame-trace shutdown, with
  memory/thread sanitizers; `frame_wait_test.c` measures the capped-frame wait's CPU cost and deadline lateness;
- `runtime_regressions.sh`: no-game macOS sanitizer checks for critical-section collision/deletion/reuse and
  oversized Metal uploads, draw reservations, GPU copies and buffer wrapping;
- `harness.py`, `fuzz_insn.py`, `test_slice.py`, `startup.py`: the recompiler checked instruction by instruction
  against the original x86 in Unicorn (from the Dungeon Siege 1 port);
- `audiocheck.c`, `undname_test.c`, `tracediff.py`: recorded audio against a reference, symbol demangling, traces.

## Crash log

The launch window's **Crash Log** setting ("Keep a crash log") is on unless you turn it off. When the game stops
unexpectedly, a short log is saved in the data folder's `crash-logs` folder (the newest 20 are kept) and shown to you,
with Copy, Show the file and **Send report…**. It holds the game and its build, how it ended, where it stopped, your
macOS version and Mac model, the display options and the end of the session log. Nothing personal is collected: the
home folder, account and computer names, drive names and network addresses are removed, and no files or game media are
included. Nothing is sent on its own: Send report opens a GitHub issue page with the text filled in, which you read and
submit yourself (it needs a GitHub account). With the setting off, crashes are handled as before.

## How it works

`recomp/` holds the recompiler (x86 → C, then clang) and the runtime: a macOS implementation of the Windows APIs the
game uses, Direct3D 9 and D3DX (with an HLSL-to-Metal compiler for the effects) on the Metal renderer in `src/`,
DirectPlay 8 and Winsock, and Miles audio and Bink video (both recompiled from the DLLs in your game folder). Everything
generated from the game stays in `recomp/work/` and is never committed. Details in [recomp/README.md](recomp/README.md).

## Documentation

| Document | Contents |
|---|---|
| [docs/MULTIPLAYER.md](docs/MULTIPLAYER.md) | LAN and internet games, the CD key, PC players, settings, privacy |
| [docs/TEST-LAB.md](docs/TEST-LAB.md) | The Test Lab |
| [recomp/README.md](recomp/README.md) | How the recompiler works, verification, developer switches |
| [docs/PLAN.md](docs/PLAN.md) | Open work and the original bring-up plan |

## A note from the author

These projects are roughly 90% built with AI, with human testing along the way. I started them because some of my
favorite games either ran badly on macOS or wouldn’t run at all, and Wine and CrossOver didn’t always get me where I
wanted.

I’m a 40-year-old dad with a full-time job. I don’t have the time or desire to write all of this from scratch, and AI
made it possible to get somewhere with it.

If that puts you off, no hard feelings. Use them, skip them, fork them. It’s all good. I would have happily used an
existing, human-written native port, but I couldn’t find one that did what I wanted. Mostly, I just want to play my
games.

The aim is straightforward native builds without unwanted extras or a stack of translation layers. Forks and
improvements are welcome.

## Legal

This project contains no game code, data or assets. The game's executable is recompiled on your own Mac from your own
legally obtained copy, and the app reads the game's data from that copy at run time. It does not remove copy
protection or work around the CD-key check. Dungeon Siege II is a trademark of its respective owners; this project is
not affiliated with them. The project's own code is MIT-licensed ([LICENSE](LICENSE)); credits are in
[NOTICE.md](NOTICE.md). The downloaded app carries the license of everything in it: Dungeon Siege II menu >
**Licenses...** opens the folder.

## Insert Coin

If this got an old favorite running again, you can buy me a Continue on Ko-fi. It's $5 and it keeps me bringing more of them back.

[![Buy me a Continue on Ko-fi](https://img.shields.io/badge/Buy_me_a_Continue_%7C_%245-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/speakerjosh)
