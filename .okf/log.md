# Update Log

## 2026-07-22
* **Creation**: Scaffolded the bundle with `okf_init.py`.
* **Creation**: Rewrote [getting started](/getting-started.md) as the crate overview.
* **Creation**: Added the [architecture](/architecture/index.md) group — Elm loop, App model, update reducer, event loop, error handling.
* **Creation**: Added the [modes](/modes/index.md) group — Play, Arena, Replay, Spectate.
* **Creation**: Added the [UI](/ui/index.md) group — render dispatch, table view, action bar, odds cache, log panel, replay view, help overlay.
* **Creation**: Added the [configuration](/config/index.md) group — CLI and user config.
* **Creation**: Added the [decisions](/decisions/index.md) group — per-street Win% display, Spectate `D` dump.
* **Update**: Rebuilt the root [index](/index.md) as a progressive-disclosure map of all groups.

## 2026-08-21
* **Update**: Bumped pkcore `0.5.0` → `0.6.0`. Recorded the new `SessionStep::Failed` / `abort_hand` path in [Play](/modes/play.md) and [Arena](/modes/arena.md).
* **Update**: Raised the stud seat cap from 6 to 8 (`Table::MAX_STUD_SEATS`) in [getting started](/getting-started.md) and the [CLI](/config/cli.md), now that pkcore deals a 7th-street community card when the stub runs short.

## 2026-08-22
* **Update**: Bumped pkcore `0.6.0` → `0.7.0`. No pktui source change: the release's breaking signatures (`next_actor`, `Deck::get`, `KuhnCfr::train`, `Terminal::receive_usize`, `HUPResult::from_sorted_heads_up`) are all on APIs pktui does not call. Dropped the pinned engine version from the stud seat-cap note in [getting started](/getting-started.md) so it stops drifting.

## 2026-08-30
* **Update**: Bumped pkcore `0.7.0` → `0.11.0`. No pktui source change; build, clippy, and all 224 tests pass unmodified.
* **Update**: Recorded the reduced `EquityOptions::max_samples` default (100,000 → 25,000) and the paths it does and does not affect in [OddsCache](/ui/odds-cache.md).
* **Change**: Win% now renders a whole percent instead of a tenth, in the [table view](/ui/table-view.md) and [replay view](/ui/replay-view.md), because a tenth is below the resolution of the new sampled multiway-preflop estimate.
* **Note**: pkcore dropped `store` and `terminal` from its default features, removing bundled SQLite, zstd, termion, and pkstate — 19 crates — from pktui's tree. `TableManager` / `TableEvent` are deprecated upstream; pktui uses neither.

## 2026-12-20
* **Update**: Bumped pkcore `0.11.0` → `0.25.1` and `rand` `0.9` → `0.10` (`Rng::random` moved to `RngExt`). `rust-version` and the CI pin go to `1.100.1`, pkcore's minimum.
* **Change**: Play and Arena move the button with `PokerSession::advance_button()`, which refuses during a hand. `PlayState::settle_between_hands` now returns `Result`.
* **Change**: A failed next hand (Enter) or arena step (→) is logged as an error instead of dropped.
* **Note**: Multiway-preflop Win% values changed (pkcore `0.16.0` sampler seed fix); see [OddsCache](/ui/odds-cache.md).
