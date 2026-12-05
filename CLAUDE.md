# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Reckless Amphitheater is a chess GUI and UCI engine host for Windows, macOS and Linux, in C++20. This repository holds its
toolkit-free core and a command-line runner; the README is the long-form reference (the libraries, the threading
model, the command line, the tests).

**License:** free and open source under the GNU General Public License, version 3 or later (`LICENSE`). **The bundled
engines are aggregation, never linking**: the host only talks to them over UCI pipes and no engine code may come into
this tree. The notices (`THIRD-PARTY-NOTICES.txt`) are written by `tools/third_party_notices.py <build-dir>` and CTest
`notices` checks them. Detail, and the bundled engines' pins and stage rules:
[docs/ENGINES-AND-ASSETS.md](docs/ENGINES-AND-ASSETS.md).

## Parent: claude-skills

This repository inherits its working practice from the private `reckless-technology/claude-skills` repository (cloned at
`~/work/claude-skills`; its `workspace/CLAUDE.md` is the cross-repo guide and its skills are linked into
`~/.claude/skills`). Load the `reckless-working-practice` skill before committing, formatting, testing or installing
anything here. This file holds only what is specific to this repository; where it differs from the parent, it wins
here. Skills that apply here: `reckless-working-practice`, `reckless-app`, `reckless-releases`, `reckless-chess-engines`.

**The GUI is built on reckless-toolkit**, a git subtree at `external/reckless-toolkit`: **never edit it here.** A change
to the toolkit is made in the toolkit and brought in with `tools/toolkit-pull.sh` (the `reckless-app` skill has the
two-step). Only `src/app/` uses the toolkit: the libraries under `src/chess`, `src/uci`, `src/match` and `src/cli`
depend on nothing of it or of vst-plugins, so they stay testable on their own, and `-DAMPHITHEATER_GUI=OFF` builds them
without it. The toolkit's include namespace is flat (`"View.h"`), so the host's headers are included by their directory
(`"chess/Position.h"`) and never take a toolkit header's name.

**Regenerate the assets, never edit a render**: the piece sets (`convert_pieces.py`, `gen_pieces.py`; each SVG uses only
the subset the toolkit's reader draws), the app icon (`tools/make_icon.py`, `--check` holds the committed files to it)
and the bundled book (`make_book.py`). How: [docs/ENGINES-AND-ASSETS.md](docs/ENGINES-AND-ASSETS.md).

**The window and the command line never disagree on an option**: the competition dialog writes `amphitheater-cli`'s
arguments and reads them with `cli::ParseTournamentArguments`, so add an option to the command line, and to the dialog
as an argument. **Scores shown or written are White's side** (`uci::WhitesView`); the engine's own word stays in
`MoveNote::score`. The libraries and views are described in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Commands

```
cmake --preset debug && cmake --build --preset debug && ctest --preset debug     # also release, coverage, asan
cmake -S . -B build && cmake --build build      # the default target: the app alone (amphitheater_everything: all;
                                                 #   the presets, CI and ctest's build_everything fixture build it)
cmake --preset release-universal                                                 # macOS: arm64 + x86_64
powershell -ExecutionPolicy Bypass -File tools\coverage-windows.ps1              # Windows coverage, red under 90 %
ctest --preset debug -R match                                                    # one suite (CTest name)
build/debug/tests/amphitheater_match_test --gtest_filter='GameRunner.*'              # one test
AMPHITHEATER_TEST_ENGINE=/path/to/engine ctest --preset release -R integration      # against a real engine
build/release/src/cli/amphitheater-cli perft startpos 6
```

On Windows everything runs natively (never WSL) in Visual Studio's developer environment: `VsDevCmd.bat -arch=x64
-host_arch=x64 -no_logo` puts cmake, ninja, cl and clang-cl on the PATH. `tools/setup-dev.ps1` / `tools/setup-dev.sh`
set a machine up (VS Code: "setup environment"; `-Check` / `--check` only reports).

- **Style:** pawnstar's `.clang-format`, clang-format 22.1.8 (core rules). Read comments in the diff after formatting: a
  block comment past 120 columns is reflowed badly and needs re-wrapping by hand. A lambda returning a reference is
  mangled by the aligned-declaration style: return a pointer.
- **Naming:** PascalCase functions, `snake_case_` members, `kPascalCase` constants, `#pragma once`. Doxygen-style
  `/** */` comments on declarations (`///<` for members), `@param`/`@return` included. The adapted pawnstar headers keep
  pawnstar's own comment style and public members.
- **Docs** describe the code as it is (no history, no changelog voice).
- **Tests:** every new behavior gets a test; engine behaviors go into the fake engine as a scripted argument.
  Timing-based tests use generous bounds: the CI runners are shared machines.
- MSVC builds use the static runtime in every configuration (the GUI's prebuilt Skia will need it); macOS floor 13.3.
- `*.sh` and the hooks stay LF (`.gitattributes`); the piece SVGs are kept byte for byte (`-text`).

## CI and releases

Every job runs on a GitHub-hosted runner, its image pinned; `main` holds only what built and passed, and `CI` is the
aggregate check. The coverage gate is 90 % line on `src/` (Windows: `tools/coverage-windows.ps1`).
**`release.yml` leaves a draft and never publishes; `promote.yml` publishes a finished draft in place, only on Jonny's
word** (2026-11-19). The shared rules are in the `reckless-app` skill; this repository's jobs, packages and promotion are
in [docs/CI-AND-RELEASES.md](docs/CI-AND-RELEASES.md).

## Before you...

| Before you... | Read |
|---|---|
| change a library, the match runner or the window's controllers | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), and the README's threading model |
| touch the bundled engines, the notices, a piece set, the icon or the book | [docs/ENGINES-AND-ASSETS.md](docs/ENGINES-AND-ASSETS.md) |
| change CI, packaging, signing, `release.yml` or `promote.yml` | [docs/CI-AND-RELEASES.md](docs/CI-AND-RELEASES.md), and the `reckless-app` and `reckless-releases` skills |
| pull the toolkit, or add a feature, view or menu | the `reckless-app` skill |
| plan the SPRT and pentanomial statistics, or a shared book toolchain | `.claude/memory/backlog-cli-sprt-and-pentanomial.md`, `.claude/memory/plan-shared-book-toolchain.md` |
| run a match or judge an engine | the `reckless-chess-engines` skill |
| commit or format | the `reckless-working-practice` skill |
