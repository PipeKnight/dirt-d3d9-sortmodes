# dirt-d3d9-sortmodes

> **Built with an AI model.** A large language model diagnosed the problems and wrote this code. I directed the work, ran every test on my own PC and decided which approaches to try.
>
> - **Tool:** [Claude Code](https://claude.com/claude-code) by Anthropic, in the Claude desktop app.
> - **Models:** Claude Opus 5.5 (`claude-opus-5-5`) did the WinDbg crash-dump analysis, found the root causes and wrote the proxy, Makefile and documentation. Claude Fable 5.1 (`claude-fable-5-1`) did the first look at the crash logs.
> - **What it found:** DiRT and GRID both break on a TV that reports a long, unsorted list of display modes. DiRT crashes when modes arrive out of order. In both games, a long list overflows a small hardware-settings memory pool and the game crashes at startup. DiRT also crashes when a race loads on a CPU with 8 or more logical processors; the DLL fixes that too. GRID needs one edit to its own files, for an unrelated bug. See [Which fixes each game needs](#which-fixes-each-game-needs).
>
> Review the code before you use it, as you would any third-party DLL.

A minimal Direct3D 9 proxy DLL that returns display modes sorted by width, height and refresh rate, optionally filtered to a shorter list. Every other call goes straight to the real `d3d9.dll` in the Windows system folder.

It makes these Codemasters games run on modern PCs with large displays:

- **Colin McRae: DiRT** (2007)
- **Race Driver: GRID** (2008)

Both are tested with the Steam versions on a Ryzen 7 5700X (8 cores, 16 threads), an RTX 3080 and an LG 4K TV that reports 217 display modes. DiRT is also tested with the retail (non-Steam) version 1.2.0.0 on an i7-12700 (12 cores, 20 threads) and an RTX 4070 that reports 232 display modes, with Windows set to the UTF-8 code page. See [DiRT: retail version test](#dirt-retail-version-test).

## Which fixes each game needs

| | DiRT (2007) | GRID (2008) |
|---|---|---|
| This DLL | Yes | Yes |
| `d3d9_sortmodes.ini` | `refresh=` your in-game refresh rate | `only_aspect=16:9` and `refresh=` your in-game refresh rate |
| CPU core count | Fixed by this DLL with `cpu_cores=4`, set in DiRT's default settings file. See [CPU core-count fix](#dirt-cpu-core-count-fix), for crashes when a race loads | Not needed |
| Edit to the game's files | None. The manual core-count edit stays as a fallback | [Resolution cap fix](#grid-resolution-cap-fix), for resolutions stuck at 1280 wide |
| Windows set to the UTF-8 code page | No effect. DiRT doesn't use `StrStrIA`, so `empty_search_fix` changes nothing there | Fixed by this DLL, on by default. See [GRID: UTF-8 code page crash](#grid-utf-8-code-page-crash) |

## Files

- `d3d9_sortmodes.cpp` — the proxy, about 350 lines.
- `d3d9.def` — the exported functions.
- `d3d9_sortmodes.ini` — default settings for DiRT.
- `d3d9_sortmodes.grid.ini` — default settings for GRID. Install it as `d3d9_sortmodes.ini`.
- `Makefile` — build, install and clean. The build produces `d3d9.dll`, which is not checked in.

## Download

Prebuilt DLLs are on the [Releases](https://github.com/PipeKnight/dirt-d3d9-sortmodes/releases) page. GitHub Actions builds them from this repository's source. Each release lists the SHA-256 checksums. To confirm a DLL was built here, run:

```bash
gh attestation verify d3d9.dll -R PipeKnight/dirt-d3d9-sortmodes
```

## Install

Run `mingw32-make install-dirt` or `mingw32-make install-grid` (see [Build](#build)). Or copy these files next to the game's exe by hand:

- `d3d9.dll`.
- The game's settings file, saved as `d3d9_sortmodes.ini`. That's `d3d9_sortmodes.ini` for DiRT, or `d3d9_sortmodes.grid.ini` renamed for GRID.

Then check the settings file. These are the available options:

```ini
[modes]
only_aspect=16:9   ; keep only modes with this exact aspect ratio
refresh=60         ; list each resolution once, at the rate closest to this
log=1              ; write the mode list to d3d9_sortmodes.log

[compat]
empty_search_fix=1 ; default 1, fixes GRID's crash under the UTF-8 code page
cpu_cores=4        ; default 0 (off), report at most 4 processors; fixes DiRT's race-load crash
```

- **`refresh`** keeps the mode list short. Both games store detected modes in a small, fixed memory pool: 100 KB in DiRT and 16 KB in GRID. A display reporting hundreds of modes overflows it, the settings stored after it are lost, and the game crashes at startup.
- **Set `refresh` to the rate saved in the game's settings.** If the game's saved mode, such as 3840x2160 at 120 Hz, isn't in the list, it falls back to a lower resolution on every launch.
- **`only_aspect`** shortens the list further. GRID's 16 KB pool needs it on displays with many modes.
- **`log=1`** is useful for the first launch. Turn it off once everything works.
- **`empty_search_fix`** is on unless you set it to 0. See [GRID: UTF-8 code page crash](#grid-utf-8-code-page-crash).
- **`cpu_cores`** is off unless you set it. DiRT's settings file sets it to 4. See [DiRT: CPU core-count fix](#dirt-cpu-core-count-fix).

To uninstall, delete `d3d9.dll`, plus the `.ini` and `.log` files if present.

## DiRT (2007)

Recommended `d3d9_sortmodes.ini`, with `refresh` matching your in-game rate:

```ini
[modes]
refresh=60
log=0
[compat]
cpu_cores=4
```

### DiRT: CPU core-count fix

On a modern CPU, DiRT can crash as soon as a race loads. That's a separate bug from the display modes, and the DLL fixes it too when `cpu_cores=4` is set, as it is in DiRT's default settings file.

**Cause:** DiRT picks a thread layout from the number of logical processors it detects. With 8 or more, it uses its 8-core layout. On a Ryzen 7 5700X (8 cores, 16 threads), that layout makes a background task request entry 2 of a table that holds only one entry, and the game crashes during race loading. The game's 4-core layout avoids it. The rules have layouts only for exactly 2, exactly 4, and 8 or more processors.

**Fix:** with `cpu_cores=4`, the DLL replaces DiRT's `GetSystemInfo` import with a wrapper that reports at most 4 processors. DiRT then picks its 4-core layout and writes it to its saved settings file, `hardware_settings_config.xml`. No game file needs editing. The log shows `cpu_cores: wrapped 1 GetSystemInfo and 0 GetNativeSystemInfo import(s), 20 processors reported as 4` when `log=1`. The DLL never reports more processors than the PC has.

If you're updating from an older version of this DLL, `install` keeps your settings file, so add these lines to it:

```ini
[compat]
cpu_cores=4
```

**Manual fallback:** without the DLL option, you can edit the game's files instead. Back up the files first. Then, in the DiRT folder, open `system\hardware_settings_restrictions.xml` and find the rule for 8 or more cores:

```xml
<restrict_if name="cores" op="int_ge" value="8">
```

Replace the `threadStrategy` line under it with the 4-core line from the same file. Change this line:

```xml
<threadStrategy parallelUpdateRender="true" workerMapFile="system/workerMap8Core.xml" forceFeedbackProcessor="3" dvdStorageProcessor="4" dataSetMonitorProcessor="5" renderProcessor="0" updateProcessor="2" fileStreamProcessor="7" />
```

to this:

```xml
<threadStrategy parallelUpdateRender="true" workerMapFile="system/workerMap4Core.xml" forceFeedbackProcessor="3" dvdStorageProcessor="3" dataSetMonitorProcessor="3" renderProcessor="0" updateProcessor="2" fileStreamProcessor="3" />
```

Make the same change to the `threadStrategy` line in DiRT's saved settings file, `hardware_settings_config.xml`. In the Steam version it's in the `hardwaresettings` folder inside the game folder. In the retail version it's in `C:\Users\Public\Documents\Codemasters\DiRT\hardwaresettings`. Changing the rule alone isn't enough, because the game keeps using the layout in the saved settings until it rewrites them.

Steam's "Verify integrity of game files" restores the original rules file. If races crash again after a verify, redo the edit.

### DiRT: retail version test

Tested with the retail version 1.2.0.0 on Windows 11, an i7-12700 (12 cores, 20 threads), an RTX 4070 at 2560x1440 that reports 232 display modes, and the UTF-8 code page (65001). The settings file was the repository's `d3d9_sortmodes.ini` with `log=1`.

| DLL | CPU core-count fix | Saved settings at start | Result |
|---|---|---|---|
| No | Either | 8-core layout | Crashes during the intro video, before any menu |
| Yes | None | 8-core layout | Menus work. The game crashes when a race loads |
| Yes | Manual edit | 4-core layout (edited) | The race loads and runs. No crash in 3.5 minutes of driving |
| Yes | `cpu_cores=4` | 8-core layout | The game rewrites the saved settings with the 4-core layout. The race loads and runs, no crash |
| Yes | `cpu_cores=4` | None (first start) | The game writes new saved settings with the 4-core layout. The race loads and runs, no crash |

With 12 cores the game picks its 8-core layout, so the core-count fix is needed on this version too. The `cpu_cores=4` runs used the unedited rules file. The race runs used the MinGW build from the Makefile.

## GRID (2008)

Recommended `d3d9_sortmodes.ini`, with `refresh` matching your in-game rate. It's the same as `d3d9_sortmodes.grid.ini` in this repository, except that file defaults to `refresh=60`:

```ini
[modes]
only_aspect=16:9
refresh=120
log=0
```

GRID doesn't need the CPU core-count fix. Its rules give every CPU with 4 or more cores the 4-core layout. `cpu_cores` is off in `d3d9_sortmodes.grid.ini`. Turning it on does no harm. It was tested with `cpu_cores=0` and `cpu_cores=4` under the UTF-8 code page: in both runs the menus worked and a race ran for more than 3 minutes without a crash.

### GRID: resolution cap fix

Without this edit, GRID offers no resolution wider than 1280 pixels, even with this DLL installed.

**Cause:** GRID reads the graphics card's memory through DirectDraw and stores it as a signed 32-bit number. On a card with 2 GB or more, the value overflows and turns negative. GRID then treats the card as having 270 MB or less, and hides every resolution wider than 1280 pixels.

**Fix:** back up the file first. Then, in the GRID folder, open `system\hardware_settings_restrictions.xml` and change this line:

```xml
<res mem="270" maxWidth="1280" />
```

to this:

```xml
<res mem="270" maxWidth="4096" />
```

GRID re-detects your hardware on the next launch, and the full list appears in its options. As with DiRT, Steam's "Verify integrity of game files" restores the original file.

### GRID: UTF-8 code page crash

Windows can use UTF-8 as the system code page: Settings > Time & language > Language & region > Administrative language settings > Change system locale > "Beta: Use Unicode UTF-8 for worldwide language support". With it on, GRID closes a few seconds after start and Windows logs a crash in `grid.exe` at fault offset `0x00801796`. The DLL fixes this by itself; `empty_search_fix` is on by default.

**Cause:** while it runs, GRID checks every open window's title and class, and every process name, against a list of names using `StrStrIA` from `shlwapi.dll`. One name in that list is an empty string.

- On the usual code pages, such as 1252 or 932, `StrStrIA(text, "")` returns NULL, so the empty name never matches.
- Under the UTF-8 code page (65001), `StrStrIA` reports the empty string as found in any text that contains a non-ASCII character. One such window title is "Intel® Graphics Software".
- GRID then takes the match as a hit and quits. Its shutdown path crashes, which is the fault Windows logs.

**Fix:** the DLL replaces GRID's `StrStrIA` import with a wrapper that returns NULL for an empty search string and passes every other call to the real function. That is the result GRID gets under code pages such as 1252 and 932. The log shows `empty_search_fix: wrapped 1 StrStrIA import(s)` when `log=1`.

Tested on Windows 11 with code page 65001. Without the fix, GRID crashed at `0x00801796` in every run. With the fix, it stayed in the menus. Under code pages 1251 and 1252, GRID runs the same with the fix as without it.

### GRID: GOG version

The GOG version's `GRID.exe` is packed with UPX. Its headers list only a short loader import table, and the unpacker looks up the game's real imports with `GetProcAddress` after the DLL has loaded. Up to version 0.3.0 the DLL patched only the import table in the headers, so the `StrStrIA` fix never reached the game: under the UTF-8 code page the GOG version crashed at `0x0080173f`, 10 seconds after start.

In later versions the DLL also wraps the game's `GetProcAddress` import. When a lookup returns a function that one of the fixes replaces (`StrStrIA`, `GetSystemInfo` or `GetNativeSystemInfo`), the game gets the wrapper instead. This works for any packed executable, not only GRID's. With `log=1` the log shows:

```
run-time lookups: wrapped 1 GetProcAddress import(s)
run-time lookup of StrStrIA: handed out the wrapper
```

The display-mode sorting works on the GOG version without this change, because the game calls `Direct3DCreate9` through the DLL in both versions.

Tested on Windows 11 with code page 65001 and `d3d9_sortmodes.grid.ini`. GOG version: with version 0.3.0, GRID crashed at `0x0080173f` 5 seconds after start. With the new DLL, the menus worked and a race ran for about 3.5 minutes without a crash; with `empty_search_fix=0` it crashed at the same address. Steam version, new DLL: the menus worked and a race ran for about 4 minutes without a crash.

## Build

Use 32-bit MinGW-w64, for example WinLibs i686, unpacked to `C:\mingw32`. It includes GNU Make as `mingw32-make`. Run these from the project folder in PowerShell, Command Prompt or Git Bash:

```bash
C:\mingw32\bin\mingw32-make.exe                  # build d3d9.dll
C:\mingw32\bin\mingw32-make.exe install-dirt     # install into DiRT's Steam folder
C:\mingw32\bin\mingw32-make.exe install-grid     # install into GRID's Steam folder
C:\mingw32\bin\mingw32-make.exe clean            # delete the build
```

`install-dirt` and `install-grid` are shortcuts for `install GAME=dirt` and `install GAME=grid`. For a game outside the default Steam library, pass `GAME_DIR`:

```bash
C:\mingw32\bin\mingw32-make.exe install GAME=grid GAME_DIR="D:\SteamLibrary\steamapps\common\Grid"
```

- **Settings are never overwritten.** `install` copies the game's default settings file as `d3d9_sortmodes.ini`, but only when the game folder has none yet. Afterwards, set `refresh` to your in-game refresh rate.
- **Wrong folders are caught.** `install` stops with an error unless the game's exe, `DiRT.exe` or `grid.exe`, is in the target folder.
- **Other Steam libraries:** set `STEAM_COMMON` if all your games are in another library, for example `STEAM_COMMON="D:\SteamLibrary\steamapps\common"`.
- **Other compiler locations:** set `MINGW` if your compiler isn't in `C:\mingw32`, for example `MINGW=D:/tools/mingw32`.
- **64-bit compilers are rejected.** The build stops with an error if `MINGW` points at one, because both games are 32-bit.

The result depends only on `KERNEL32.dll` and `msvcrt.dll`, which ship with Windows.

## License

MIT. See [LICENSE](LICENSE).
