# CLAUDE.md

Guidance for working in this repo (Vircon32 "Computer software" — a fork of
`joyrider3774/ComputerSoftware`, itself downstream of the upstream Vircon32 project).

## Repository layout

Software that runs on a PC (not on the console itself):

- `DesktopEmulator/` — the desktop emulator (`Vircon32.exe`) + the input-controls
  editor (`EditControls.exe`). CMake project. **This is what we usually build.**
- `SimplifiedEmulator/` — a stripped-down emulator variant.
- `DevelopmentTools/` — assembler, C compiler, file importers.
- `TextureRegionEditor/`, `VirconDefinitions/` — supporting tools/definitions.

Most projects are C++11, using SDL2 + OpenGL + CMake for portability.

## Git remotes

- `origin` → `https://github.com/glebasos/ComputerSoftware_X.git` (this fork; push here)
- `upstream` → `https://github.com/joyrider3774/ComputerSoftware.git` (pull upstream changes)

## Building DesktopEmulator on Windows

The project is designed for **MinGW**, not MSVC (the readme calls MSVC "untested",
and the DLLs shipped in `DesktopEmulator/Runtime/` are MinGW-built:
`libgcc_s_seh`, `libstdc++`, `libwinpthread`). Build with MinGW so the output is
ABI-compatible with those shipped DLLs.

### Toolchain (nothing is on PATH — use full paths)

- Compiler: **w64devkit** GCC 14.2.0 — `E:\Soft\w64devkit\bin\gcc.exe` / `g++.exe`
- CMake + Ninja bundled with **Visual Studio 2026** at `E:\Soft\VS26`:
  - `E:\Soft\VS26\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe`
  - `E:\Soft\VS26\Common7\IDE\CommonExtensions\Microsoft\CMake\Ninja\ninja.exe`
- Use the **Ninja** generator (avoids the `MinGW Makefiles` + `sh.exe` conflict).

### Dependencies (not installed system-wide; staged under `C:\v32`)

- **SDL2** — official `SDL2-devel-2.32.10-mingw` (matches the shipped `SDL2.dll`
  2.32.10 and provides `libSDL2main.a`, which can't be derived from a DLL).
  Pass to CMake via env `SDL2DIR=<prefix>\x86_64-w64-mingw32`; the bundled
  `DesktopEmulator/CMakeModules/FindSDL2.cmake` picks it up.
- **libpng + zlib** — headers taken from an existing conda env on disk; MinGW
  import libs (`libpng.dll.a`, `libz.dll.a`) generated from the shipped
  `Runtime\libpng16-16.dll` / `zlib1.dll` with w64devkit's `gendef` + `dlltool`
  (run `dlltool` with a SHORT relative `-l` output name in the cwd, then copy —
  long output paths make it fail). png headers dir → env `CPLUS_INCLUDE_PATH` /
  `C_INCLUDE_PATH`; import-lib dir → `-DCMAKE_LIBRARY_PATH` (the CMakeLists only
  does `find_library(NAMES png)` with no include dir of its own).
- **OpenGL** resolves from the Windows SDK automatically.

Staged deps live in `C:\v32\deps` and `C:\v32\SDL2`. The working build script is
`C:\v32\build.ps1` (sets the native PATH + env, configures with Ninja, builds).
Install with `cmake --install C:\v32\build` → runnable output at
`C:\v32\install\Emulator`.

### Two gotchas that will block the build

1. **Run the build from PowerShell, NOT the git-bash Bash tool.** Under git-bash's
   PATH translation, w64devkit gcc fails with
   `cannot execute 'as': CreateProcess: No such file or directory`. A native
   PowerShell PATH works.
2. **Windows Defender quarantines freshly-linked unsigned MinGW exes** (both the
   CMake compiler-id probe `a.exe` and the final `Vircon32.exe`), which makes
   configure fail with `file failed to open for reading (Invalid argument)`.
   Fix: add a Defender exclusion for the build root as admin —
   `Add-MpPreference -ExclusionPath 'C:\v32'`. Keep all build output under that
   excluded folder. (Adding exclusions needs the user; the agent can't do it.)

### rcedit (icon / version metadata)

`ExternalPrograms\rcedit.exe` sets the exe icon + version strings as a POST_BUILD
step; under Ninja it may not apply, so re-run it manually on the built exe if the
icon/metadata is missing. Note: PowerShell's `(Get-Item exe).VersionInfo` does not
surface the StringFileInfo fields rcedit writes — verify with
`rcedit <exe> --get-version-string ProductName` instead.

### Smoke-testing a build

- The emulator powers on when given a cartridge on the command line:
  `Vircon32.exe path\to\game.v32` (this loads the cart AND calls `SetPower(true)`),
  so `IsPowerOn()` becomes true and the in-game GUI/graph paths run.
- A BIOS (`StandardBios.v32`) and sample cartridges are available under
  `E:\Soft\Vircon32\`.
- Closing the window cleanly (WM_CLOSE / `CloseMainWindow()`) triggers a normal
  shutdown, which runs `SaveSettings()` — use this to verify settings persistence.
  A hard kill (`Stop-Process`) skips the save.

## Feature notes

### Branch `max_cpu_gpu_graph_nopause`

Adds an on-screen CPU/GPU performance graph, tracks peak (high-water) CPU/GPU load,
and removes the "pause emulator while GUI is open" behavior.

### Effective "game speed" overlay

A raw host-FPS readout is useless here: the emulator presents a steady ~60 FPS
whenever the PC can emulate in real time (vsync + the 60 Hz catch-up loop), so it
just sits at 60 and never reflects the slowdown you feel. (An earlier version also
showed host FPS / 1% low / frametime; those were removed for exactly this reason —
they pinned at 60 / ~60 / 16.6 ms and were misleading.)

The overlay instead shows the **effective game speed** (`Game 20.0 fps (33%)`) —
how fast the emulated console actually advances its *game logic*:

- The console hard-caps guest execution at `Constants::CyclesPerFrame` per frame
  ([V32Console.cpp](DesktopEmulator/ConsoleLogic/V32Console.cpp), `RunNextFrame`).
  A game that wants more (e.g. a Doom port) gets cut off each frame and resumes
  next frame, so the console still outputs 60 FPS while the game logic runs in
  slow motion — faithful to real hardware. Host FPS stays ~60; CPU load pegs 100%.
- `V32Console::LastFrameCompleted` (set in `RunNextFrame`, getter
  `GetLastFrameCompleted()`) is `false` when the cycle cap is hit without the CPU
  reaching its vsync-wait — i.e. the guest was cut off / over budget.
- `RecordEmulatedFrame(bool)` in `GUI.cpp` (called from `Main.cpp` after each
  `Emulator.RunNextFrame()`) timestamps every *completed* frame and counts how
  many fall in the last real second → completed-frames-per-second = effective
  FPS; `% = EffectiveFPS/60`. Captures BOTH console CPU overload and a host too
  slow to emulate 60/s. Reads ~60/100% when healthy, drops on overload.
- Rendered inside the existing `ShowGraph` corner overlay in `RenderGUI` (one
  colored text line above the CPU/GPU plots) — reuses the existing graph gating,
  no new toggle. Note: the window fills over ~1 s, so `Game` ramps from 0% at
  power-on and dips to 0% for ~1 s after any pause/dialog (expected).

### Performance-display options (Options menu)

Two persisted toggles under the Options menu, both default off:

- **Always show graph** — pins the CPU/GPU line plots as a fixed top-left overlay,
  visible at all times while a game runs.
- **Always show overlay** — keeps the whole GUI (menu bar) rendered always, not
  only on mouse-hover.

Implementation:
- Globals `AlwaysShowGraph` / `AlwaysShowOverlay` in `Emulator/Globals.{hpp,cpp}`.
- Persistence in `Emulator/Settings.cpp` via an optional `<performance-display
  graph="yes|no" overlay="yes|no"/>` element. **Config-Settings.xml version was
  bumped 6 → 7**; loading is backward-compatible (element is optional, older files
  still load).
- UI + render gating in `Emulator/GUI.cpp` (`ProcessMenuOptions`, `RenderGUI`).
  The CPU/GPU graph is drawn as a fixed ImGui corner overlay window (this replaced
  the original cursor-following tooltip in ALL cases, including the plain hover
  case). ImGui renders all-or-nothing per frame, so `RenderGUI` computes
  `ShowFullGUI` / `ShowGraph` and only calls `ImGui::Render()` when something
  should be on screen (otherwise `ImGui::EndFrame()`).
