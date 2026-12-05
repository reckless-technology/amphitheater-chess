# Bundled engines, licensing and assets

Moved here from `CLAUDE.md` (issue 82).

## Licensing

**License:** free and open source under the GNU General Public License, version 3 or later (`LICENSE`, the FSF's own
text; every release carries it as `LICENSE.txt`). The five engines it installs are separate programs under their own GPL
licenses, named in the About card. The window links the toolkit, free software under the GPL too; its third-party parts
are in `THIRD-PARTY-NOTICES.txt`, written by `tools/third_party_notices.py <build-dir>` (CTest `notices` checks it). The
installers carry Jonny's five GPLv3 chess engines as separate programs - aggregation, never linking: the host only talks
to them over UCI pipes and no engine code may come into this tree - and the notices give each one's version, copyright,
the GPL's text once and its corresponding source (the public repository at the tag, and the release's source archive
where it has one).

## The bundled engines

**The bundled engines** (README, "The bundled engines" and "Packages and releases"): pinned in
`packaging/engines.json` (tag, asset, SHA-256 per platform; `tools/update-engines.sh`/`.ps1` moves them to the latest
releases, then the notices are written again), laid out by `packaging/stage.py` with the manifest `bundled.json`, and
seeded into a person's engine list at every start by `src/app/BundledEngines.h`, whose rules the README spells out and
`tests/app/BundledEnginesTest.cpp` holds. On macOS the bundled engines are arm64 only (the host is universal). No
engine may ship that needs more than the system: the stage refuses a Windows engine importing a DLL Windows lacks (a
compiler's runtime) unless a pinned companion lies beside it (none is needed: every pinned release links its runtime
statically), and starts every engine with only the system on its PATH.

## The pieces and the icon

**The pieces** come in two sets, each `assets/pieces/<set>/{w,b}{K,Q,R,B,N,P}.svg`, chosen under View > Pieces:
Colin M.L. Burnett's (`cburnett`, the default), written by `convert_pieces.py` beside them from the Wikimedia Commons
originals in `source/` (BSD, `source/LICENSE.txt`, credited in the notices; svgelements and skia-pathops in
`tools/requirements.txt`; CTest `pieces_cburnett` checks them), and Jonny's own Staunton set (`staunton`), written by
`gen_pieces.py` beside it (`preview.png` shows it). Regenerate rather than edit by hand. Each is a 100 x 100
viewBox using only `<path>` with the commands M, L, Q, C and Z (absolute), `<circle>`, one `<linearGradient>` in
`<defs>` (x1/y1/x2/y2 in the object's bounding box, two `<stop>`s with `stop-color`), and the presentation attributes
`fill` (a color, `none` or `url(#id)`), `stroke`, `stroke-width`, `stroke-linejoin`, `stroke-linecap` and
`stroke-opacity`: the subset the toolkit's SVG reader must draw for the GUI.

**The app's icon** is Jonny's pencil sketch of the Colosseum (`assets/art/amphitheater-colosseum.jpg`), unaltered, on a
rounded square, rendered at every size from the full-resolution artwork by `tools/make_icon.py` (resvg-py and Pillow,
pinned in `tools/requirements.txt`, in the `.venv`) into `assets/icon/` and committed: the build needs no Python and
never scales one bitmap. The app's CMake takes `Icon.ico` and `Icon.icns` from there rather than
the toolkit's `reckless_bundle_icon`; the installers, the macOS uninstaller, the Debian package's hicolor icons and
the Linux window's 256 take the same files. Change the composition in the script and run it again (`--check` holds the
committed files to it); never edit a render.
