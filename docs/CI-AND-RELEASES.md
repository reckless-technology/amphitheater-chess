# CI and releases, specific to this repository

The shared rules are in the `reckless-app` skill, sections "CI" and "Packaging and releasing" (`~/.claude/skills/reckless-app/SKILL.md`). Moved here from `CLAUDE.md` (issue 82).

## CI jobs

Every job runs on a GitHub-hosted runner, free for a public repository, its image pinned by version: `ubuntu-24.04`,
`windows-2025` (Visual Studio 2026's MSVC) and `macos-15` (Apple silicon). Each job starts on a fresh machine:
`.github/actions/cpp` installs what the image lacks (apt's Ninja, X11, FreeType, fontconfig and Xvfb on Linux) and
Python 3.13 with `tools/requirements.txt`, and FetchContent fetches every pin afresh into each build tree. `build.yml`: Linux gcc, Linux sanitizers, Linux coverage
(gcovr 8.3, `--fail-under-line 90` on `src/`), Windows MSVC, macOS universal (lipo and minos checks), clang-format,
and `CI`, the aggregate to require. Documentation-only changes build nothing. The organization allows GitHub's own
actions, verified creators' and a short list of others; any other third-party action fails the run.

## Release, promotion and the packages

`build.yml` also makes every package unsigned and holds it to its stage; `release.yml` (a pushed `vMAJOR.MINOR`, or
  by hand on `main`, `-f dry_run=true` to release nothing) builds from nothing, signs (eSigner on Windows whenever its
  secrets are set; Developer ID, notarization and stapling on macOS), uploads the four packages to a draft release and
  pushes the tag, and never publishes it: the repository is public, so a published release would be public at once,
  while a draft is seen only by collaborators. A draft with its four packages and its tag pushed is finished and never
  replaced; one short of either is replaced by the next run for that version. `promote.yml` publishes a finished
  draft here in place - the four packages again under fixed names, `SHA256SUMS`, `release-notes.md` as its notes,
  marked latest unless a newer release is already published - then wakes the website; only on Jonny's word, and the
  one way a release reaches the public. Releases up to 1.2.7 were copied to `reckless-technology/amphitheater-releases`
  instead, which is archived, not deleted, so its links still work. The signing secrets and `PUBLIC_RELEASES_TOKEN`
  (the website's wake alone) are the organization's.
