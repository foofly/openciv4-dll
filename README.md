# openciv4-dll (Linux fork)

The game DLL of *Civilization IV: Beyond the Sword* (`CvGameCoreDLL`, the 3.19 SDK Firaxis
released for modding) ported to **64-bit** for openciv4. This is
[foofly/openciv4-dll](https://github.com/foofly/openciv4-dll), the Linux compatibility fork
used by [foofly/openciv4](https://github.com/foofly/openciv4). Its default branch is `linux-port`.

It builds on [bssth/openciv4-dll](https://github.com/bssth/openciv4-dll), including upstream's
MSVC/Clang support, Python 2.7 bindings and POSIX compatibility layer. On Windows the core
is a DLL; on Linux it is a native shared library linked by the engine.

It is also the base for porting a mod's own DLL: the compatibility layer here lets a mod's
sources build for x64 with a small set of changes, and the documents below explain those
changes step by step.

> **Upstream issues go to the main repository:** <https://github.com/bssth/openciv4/issues>.
> Upstream problems with the core, porting a mod, or the engine are tracked there
> (mention `openciv4-dll` in the title). Issues are not tracked in this repository.

## Changes in this fork

The Linux compatibility changes were introduced in
[8b94754](https://github.com/foofly/openciv4-dll/commit/8b94754), based on upstream commit
`03b745c`. They address case-sensitive filesystems and C variadic formatting on Linux
x86-64. The inherited game rules, AI, Python bindings and save serialization are unchanged.

The playable branch also includes upstream `7eb1d6b`: array-deletion fixes, a guard
against uninitialized terrain, safe repeated formatting in `CvString`, defaulted Python
binding overloads, additional POSIX APIs and compiler settings for signed characters and
mod loop scope. The fork retains its include annotations, formatting wrapper and map-log
fix below. PitBoss uses this same native core; no PitBoss-specific game rules are added.

### SDK include paths

These includes now match their actual filenames. The two Windows backslash include paths
were also replaced with ordinary header names. Every changed SDK line retains an `openciv4`
comment, following the upstream contribution rules.

| Source file under `CvGameCoreDLL/` | Corrected include |
|---|---|
| `CvGameCoreDLL.h` | `CvDLLEntity.h` |
| `CvPlayerAI.h` | `AI_Defines.h` |
| `CvPopupInfo.cpp` | `CvPopupInfo.h`, replacing `.\cvpopupinfo.h` |
| `CvReplayMessage.cpp` | `CvReplayMessage.h`, replacing `.\cvreplaymessage.h` |
| `CvSelectionGroupAI.cpp` | `CvInfos.h` |
| `CyEnumsInterface.cpp` | `CvGameCoreDLLUndefNew.h` |
| `CyMap.cpp` | `CyMap.h` |
| `FAssert.cpp`, `FDialogTemplate.cpp` | `CvGameCoreDLL.h` |

### Formatting and startup fixes

* **`compat/posix/windows.h`:** `_vsnprintf` is now a wrapper using `va_copy` and `va_end`.
  On the SysV x86-64 ABI, calling `vsnprintf` consumes the passed argument list. The SDK
  retries formatting with the same list when its first buffer is too small, so each attempt
  needs its own copy. The wrapper returns `-1` on truncation or failure, allowing the SDK
  to retry with a larger buffer without consuming the caller's arguments.
* **`CvGameCoreDLL/CvMap.cpp`:** the map-initialization log now formats the custom-option
  count with `%d`, replacing the invalid `%6` conversion. This removes a formatting failure
  encountered while starting a new game on Linux.
* **`tests/posix_compat_test.cpp`:** a regression test first formats into a buffer that is
  too small, then retries and repeats the call using the original argument list. Both
  successful calls must produce `Rome:42:ok`.

Rendering, asset lookup, OpenSSL save checksums, networking fixes, dependency setup and
Linux CI live in the [engine fork](https://github.com/foofly/openciv4#changes-from-upstream).
This repository supplies the vanilla native game core. Loading custom mod cores on Linux
is still unsupported by the engine, including Windows `.dll` files from installed mods.

## Linux validation

The core was built with the engine on Fedora 44, x86-64, Clang 22.1.8 and a private shared
Python 2.7.18, using Beyond the Sword 3.19 assets:

* All **16 engine CTest cases** pass, including this repository's POSIX formatting test.
* **100-turn Fractal/Standard/seed-7** runs repeat exactly. Loading the turn-50 save
  reproduces every checksum through turn 100; the final checksum is `D7D43800`.
* **Next War**, which uses the vanilla core, runs, saves and reloads in the Linux engine.

Windows checksum parity, a save produced by the original game, and fresh native Windows
and macOS builds have not been checked for this fork. The engine's
[validation report](https://github.com/foofly/openciv4/blob/linux-port/docs/linux-validation.md)
records the complete test scope and remaining checks. The existing SDK-port differences
from the original 32-bit game are described below.

## What is here

| Path | What it is |
|---|---|
| `CvGameCoreDLL/` | The SDK sources, imported unmodified in the first commit, then ported (each change is marked `openciv4`) |
| `compat/` | What replaces the SDK's bundled third-party code: the Boost.Python 1.32 subset the SDK uses, implemented on pybind11; Boost.Bind/Function/SmartPtr/Thread on the standard library; a `stdext::hash_map` that iterates in the VC7.1 order |
| `GameCore.cmake` | `oc4_add_game_core()`: builds the SDK core or a mod's derivative as a native shared library (`CvGameCoreDLL-x64.dll` on Windows; `libCvGameCoreDLL-x64.so` on Linux) |
| `CMakeLists.txt` | The vanilla core, and optionally a mod's core (`OC4_MOD_SOURCE_DIR`) when built on its own |
| `tools/check-exports.ps1` | Checks that a DLL exports everything the engine imports from it |
| `docs/` | The documentation (below) |

## Documentation

* [Porting a mod's DLL to openciv4](docs/PORTING.md): the full walkthrough, from the mod's
  sources to a game that plays and saves, with the typical changes and examples.
* [What the engine expects of a DLL](docs/ENGINE-CONTRACT.md): exports, data layouts, the
  process the DLL runs in, the Python side.
* [Troubleshooting](docs/TROUBLESHOOTING.md): symptoms and their usual causes.
* [Porting with an AI assistant](docs/AI-PROMPT.md): a prompt to give a coding agent, and how
  to check its work.
* [Notes on the SDK port](docs/SDK-PORT.md): what was changed in the SDK and why, the compat
  layer's details, the speed changes.

## Building on Linux

The recommended Linux build is through the engine fork, which pins this repository as
its `gamecore` submodule. Install the prerequisites in the engine's
[Linux build instructions](https://github.com/foofly/openciv4#building-linux-x86-64), then:

```sh
git clone --recurse-submodules --branch linux-port https://github.com/foofly/openciv4.git
cd openciv4
python3 tools/setup_linux.py
cmake --preset linux-release
cmake --build --preset linux-release --parallel 4
ctest --test-dir build/linux-release --output-on-failure
./build/linux-release/bin/oc4core --civ4 "/path/to/Civ4" --menu
```

The engine setup script verifies pinned dependency downloads and builds a private shared
Python 2.7.18 under `external/python27`; system Python is unchanged. The game-core fixes
are already committed in the pinned submodule, so setup applies no source patches.
The native core is built at `build/linux-release/gamecore/libCvGameCoreDLL-x64.so`.
To build only that target after configuring the engine, use
`cmake --build build/linux-release --target CvGameCoreDLL --parallel 4`.

To reproduce the display-free gameplay and save/resume checks:

```sh
python3 tools/validate_linux.py --civ4 "/path/to/Civ4"
```

Logs and saves go under the engine's `build/linux-validation`, with isolated settings.
The standalone Windows build instructions below are retained from upstream.

## Building on Windows

Requirements: Windows x64, Visual Studio 2022 or newer with **Desktop development with C++**
(CMake and Ninja come with it), and two third-party packages:

* Python 2.7.18 x64 from python.org, extracted without installing:
  `msiexec /a python-2.7.18.amd64.msi /qn TARGETDIR=%CD%\external\python27`
* pybind11 2.9.2 (the last series that supports Python 2.7), its release source archive
  unpacked to `external\pybind11-2.9.2`

From an **x64 Native Tools Command Prompt**:

```bat
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

The DLL is `build\bin\CvGameCoreDLL-x64.dll` (with its `.pdb`). Other locations of the packages:
`-DOC4_PYTHON27_DIR=...` and `-DOC4_PYBIND11_DIR=...`. Link-time code generation is on by
default (`-DOC4_LTO=OFF` to turn it off, for faster links while porting).

A mod's DLL is built the same way, next to the vanilla one, into `build\mod\CvGameCoreDLL-x64.dll`,
which goes into the mod's `Assets` folder beside its 32-bit `CvGameCoreDLL.dll`:

```bat
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release ^
    -DOC4_MOD_SOURCE_DIR=D:/MyMod/CvGameCoreDLL ^
    "-DOC4_MOD_DEFINITIONS=MY_FLAG;OTHER_FLAG" ^
    -DOC4_MOD_DEF_FILE=D:/MyMod/CvGameCoreDLL/CvGameCoreDLL64.def
cmake --build build
```

See [docs/PORTING.md](docs/PORTING.md) for what the options mean and what to change in the
mod's sources first.

Inside openciv4 this repository is the `gamecore` submodule; the engine's build includes it
and compiles itself against these headers.

## Downloads

This fork currently provides source builds for Linux, with no packaged Linux release.
The inherited workflow builds Windows DLL/PDB artifacts for pushes to `main`, pull requests
and manual dispatch; it does not run automatically for pushes to `linux-port`. Linux build
and test automation is defined in the engine fork's workflow.

For the original project's published binaries, see
[upstream releases](https://github.com/bssth/openciv4-dll/releases). Tags named `v*` trigger
the inherited Windows release packaging; those artifacts are not Linux shared libraries.

## Status and differences from the original DLL

The vanilla core loads all of the game's XML, starts and plays games (AI autoplay is
deterministic per seed), and saves and loads `.CivBeyondSwordSave` files in the original
format, including saves made by the original game. Differences that matter to modders:

* Floating point is SSE2 instead of x87: float-based AI evaluations can round differently, so
  a game does not replay exactly as it would in the 32-bit DLL.
* A few bugs the 32-bit DLL survived by luck are fixed (pointers into temporaries, a wrong
  Python binding); see [docs/SDK-PORT.md](docs/SDK-PORT.md).
* A few hot paths are faster with identical game results.

## License

This fork intentionally retains Firaxis SDK source under the SDK's separate terms.
The MIT license applies to the compatibility layer and other files as described below.
The engine fork's
[distribution audit](https://github.com/foofly/openciv4/blob/linux-port/docs/distribution-audit.md)
found no commercial game media, installers or saves in the published history.
Its game-file exclusion checks allow the SDK source and preserve its licensing notices.

`CvGameCoreDLL/` is Firaxis' SDK source and remains under the SDK's terms (see the game's SDK
documentation); a mod built from it is under the same terms plus the mod's own. `compat/`, the
build files, the tools and the documentation are under the MIT License ([LICENSE](LICENSE)).
