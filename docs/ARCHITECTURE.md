# Architecture

The layout of the code, library by library, moved here from `CLAUDE.md` (issue 82). The README is the long-form reference for the libraries, the threading model, the command line and the tests.

## The toolkit subtree

The GUI is built on reckless-toolkit, a git subtree at `external/reckless-toolkit` (public and GPLv3 since 2026-10-24). Its files are committed here, so a clone has them, CI fetches nothing of its own and a fork's pull request builds like any other. It is built with the toolkit's GUI on, its suites off and no audio device layer. Only `src/app/` uses it.

The GUI's needs shape the APIs: an `Engine` is polled from one thread (the frame callback drains
`PollEvent`); a tournament reports through a thread-safe event queue; `CallbackPlayer` is the
human side (its callback blocks on the game's thread until the GUI hands it a move); `EngineConfig` is plain data the
GUI will save with the toolkit's JSON.

- `src/chess/` (`amphitheater_chess`): the rules. `Position.h`, `Move.h`, `Bitboard.h`, `Square.h`, `AttackTables.h`,
  `Attacks.h`, `CastlingRights.h`, `Pins.h`, `StackList.h`, `ChessTypes.h` are **adapted from pawnstar** (commit
  `c41099798db594ae2c379cba94d917c9c28d9c04`, each header says so): the board, the legal move generator, copy-make,
  magic attacks and Zobrist keys. pawnstar is GPLv3 with Jonny its sole copyright holder, so its code may go out under
  either license this product chooses; nothing from any other engine is copied. The departures are listed in
  `Position.h`: a validating FEN reader (strict and tolerant, `Result` errors), int counters, castling advancing the
  halfmove clock, `RepetitionKey` (en passant only when the capture is legal), no null move. Classical chess only. On
  top, the host's own: `Notation` (SAN and UCI), `Game` (rules outcomes: mate, stalemate, insufficient material,
  threefold, fifty), `Pgn` (reader with variations, NAGs, comments, error recovery per game; writer with the Seven Tag
  Roster and 80 columns), `PolyglotBook` (Polyglot .bin books: the format's 781-key table in `PolyglotRandom.cpp`,
  generated from its description; keys checked against its published test keys), `TimeControl` and `Clock`, `Perft`,
  `BoardSetup` (a position set up square by square, read back strictly), `PgnBook` (a PGN's openings as a Polyglot
  book, each move weighted by the games that play it), `GameTree` (a game with its variations,
  read from and written to `PgnGame`), `Result`/`Status`.
- `src/uci/` (`amphitheater_uci`): `ChildProcess` (`ProcessWindows.cpp`: CreateProcessW, a handle list, a kill-on-close
  job object; `ProcessPosix.cpp`: posix_spawn, a process group, SIGPIPE ignored), `ThreadSafeQueue`, `UciProtocol`
  (every info field, every option type, `go`/`position`/`setoption` formatting), `Engine` (the session: handshake,
  options, isready, searches, ponder, quit-then-kill), `EngineConfig`, `Utf8Arguments`.
- `src/match/` (`amphitheater_match`): `Player`/`CallbackPlayer`/`EnginePlayer`, `GameRunner` (clocks with a margin,
  flag falls - a draw when the opponent cannot mate - illegal moves, crashes, stalls, `Adjudicator`, each side's own
  Polyglot book (`BookSettings`), `GameRecord` with its PGN and per-move comments `{+0.35/18 1.2s}` - the score from
  White's side, `MoveNote::WhiteScore` - and `{book}`), `Openings` (EPD, PGN, a Polyglot book walked to a depth), `GameAnalysis` (an engine over every
  position of a game on its own thread; each move judged by the winning chances it cost), `TestSuite` (an EPD suite's
  `bm`/`am` positions, run against an engine on its own thread), `BookMaker` (a Polyglot book from a library of games:
  a PGN, a folder, a zip archive read by its own `ZipArchive` and `Inflate`), `BookScreener` (`amphitheater-cli
  screenbook`: each book move scored by an engine over UCI, a move far below the engine's own choice marked with a
  trailing `?` in a `chess::TextBook`, replayed by the loaders and never played),
  `Schedule` (circle method), `Statistics` (Elo with a 95 % margin from the trinomial variance, LOS, standings with
  Sonneborn-Berger, crosstable), `Tournament` (worker threads, each with its own engines; events in a queue).
- **Scores:** an engine's UCI score is from the side to move in the position it searches; everything the host shows
  or writes turns it to White's side first (`uci::WhitesView`; `EvalPointOf`, `WhiteScoreText` in the window), the
  sign and the bounds flipped with Black to move. `MoveNote::score` keeps the engine's own word, which `Adjudicator`
  judges; the engine log is never rewritten.
- **Pondering** lives in `EnginePlayer`, driven by `Player::MoveMade`, which the runner calls on both players after
  every move with the clocks charged: the engine that has just moved starts "go ponder" on its own ponder move, and
  its next `RequestMove` sends "ponderhit" (its clock from then) or "stop" (the answer thrown away, the wait charged).
  Nothing waits on the pondering engine, so it ponders through a person's move as through an engine's; `EndGame` stops
  a ponder search left running, and an engine that will not stop is written off (`is_healthy_`) and started afresh.
- `src/cli/`: `RunCli` (in a library the tests call in-process), `main.cpp`. `src/version/Version.cpp` is the one file
  that reads the generated version header; the command line and the window both link it.
- `src/app/` (`amphitheater_gui`, `Amphitheater`, `amphitheater_render_main`): the window on the toolkit's app shell. Views
  (`MainView` lays them out as the mockup does; `BoardView`, `PlayerStrip`, `MovesList`, `GameCard`, `AnalysisPanel`,
  `EvalGraph`, `EngineLog`, `StatusBar`) show what they are given and tell what a person does; the
  controllers (`MainController`) hold the game and the engines and set the views each frame, and the menu bar
  (`Menus.h`, the toolkit's `MenuBar` with its shortcuts, handed to the platform's `SetMenuBar`) whenever what it can
  do changes. A game on the board is a
  `PlaySession`: `GameRunner` on its own thread, the person a `CallbackPlayer` waiting on a condition variable for the
  board's move (or the deadline, or the stop - `GameRunner` abandons a canceled game whose side answers with no move),
  its progress and the engines' lines polled by the controller once a frame; a stopped session finishes its thread in
  the background (`retiring_`) so the window never waits on an engine's move. `SearchTracker` follows an engine's
  search from the lines it exchanges. `AnalysisSession` owns the analyzing engines: started on worker threads
  (`std::async`), handed to the window's thread, polled with `PollEvent` once a frame, quit by `EngineReaper` on worker
  threads; a new position is a "stop" and, once "bestmove" comes, "position" and "go infinite". A match or a
  tournament is a `CompetitionSession` over `match::Tournament` with `does_report_moves` on; its dialog
  (`CompetitionDialog`) writes amphitheater-cli's arguments and reads them with `cli::ParseTournamentArguments`, so the
  window and the command line never disagree on an option - add an option to the command line, and to the dialog as an
  argument. `PositionEditor` is Edit > Set up position over `chess::BoardSetup`; `GameAnalysisDialog` is Game >
  Analyze the game, which writes `[%eval]` comments, NAGs and the engine's lines into the tree; `TestSuiteDialog` is
  Engines > Test suite (`amphitheater-cli epd` on the command line); `BookPanel` is File > Open book's list of a
  Polyglot or PGN book's moves under the card, drawn faintly on the board too, Trebuchet's own book built in with 1.d4
  added (`assets/books`, `make_book.py` writes it; regenerate rather than edit); `MakeBookDialog` is File > Make book from games (`amphitheater-cli makebook` on the command
  line). `EngineCatalog` is the engine list
  (`reckless-technology/amphitheater/engines.json` in the user's settings folder); `WindowSizes` the View menu's window
  sizes - the toolkit's (`AppWindowSizes.h`), held by `AppRoot::SetFixedZoom` - kept in `window.json` beside it;
  `LayoutSettings` the engine log's height
  and whether it shows (its header, `LogHeader`, folds it and drags it), the pieces and the book open, kept in
  `layout.json`. `Theme.h` holds the
  mockup's colors and the fonts; `Commands.h` the menu and plate commands; `Showcase.cpp` the mockup's state, which
  the render tool and the suite draw. Files here never take a toolkit header's name (`View.h`, `Menu.h`, `Window.h`):
  they are included as `"app/BoardView.h"` from outside the directory.
- `tests/`: one GoogleTest binary per library, the fake engine (`tests/fake_engine/FakeEngine.cpp`, its behaviors
  scripted by arguments), `tests/data/` (pawnstar's perft EPD, assorted PGN), the integration suite (a real engine via
  `AMPHITHEATER_TEST_ENGINE`, skipped otherwise; CI's Linux job sets it to a pinned Pawnstar release and fails if either test is skipped).
