# Changelog

## 1.0.11 (2026-12-06)

### Changed

* The published distribution leaves out files that are not needed to install or play: `t/`, `test.raku`, the screenshots, `Jenkinsfile`, and project notes.
* CI runs in Jenkins first, then the GitHub workflow on success.
* CI installs BDD::Behave from GitHub with `--force-install`.

### Fixed

* Spelling error in the dealer hand spec.

## 1.0.10 (2026-06-24)

### Added

* BDD::Behave specs under `specs/` and matching tests under `t/` for the card, shoe, hand, dealer hand, player hand, and game classes.
* `Console::Blackjack::Terminal`, which handles reading a key, prompting, and clearing the screen.
* CI workflow can be run by hand.

### Changed

* The screen is cleared with an ANSI escape sequence instead of running `clear` in a shell.
* `test.raku` runs both `t/` and `specs/`.
* `test-depends` lists `Test::META` and `BDD::Behave:auth<zef:gdonald>`.

### Fixed

* Specs failing when run in parallel in CI.
* Status badge URL in the README.

## 1.0.9 (2026-05-12)

### Added

* `t/002-provides.rakutest` checks that every module under `lib/` is listed in `provides`.
* `test.raku` test runner.
* `support` section in `META6.json`.

### Changed

* `auth` is `zef:gdonald`, for release on raku.land.
* `api` is set to `1`.
* The LICENSE file holds the full Artistic License 2.0 text.
* CI workflow moved to `.github/workflows/ci.yml`.

## 1.0.8 (2023-12-26)

### Fixed

* Choosing a deck type stored the menu choice as a string instead of an integer.
* Player hand `payed` attribute renamed to `paid`.

## 1.0.7 (2022-05-25)

### Added

* Face Type option: cards draw as text (`A♠`) or as Unicode playing card characters (`🂡`).
* Deck type and face type are saved with the game.
* GitHub workflow that runs the tests.
* Screenshots of both face types in the README.

### Changed

* `bin/console-blackjack` calls `Game.new.run`.

### Removed

* `ConsoleBlackjack.iml` IDE project file.

## 1.0.6 (2021-01-23)

### Changed

* Source files use the `.rakumod` and `.rakutest` extensions.
* `auth` and `source-url` point to `github:gdonald`.

### Fixed

* `provides` entry for `Console::Blackjack::Card`.

## 1.0.4 (2019-10-03)

### Added

* `Console::Blackjack::DealerHand` in `provides`.

### Changed

* `auth` and `source-url` point to `github:rakuist`.

## 1.0.3 (2019-08-10)

### Changed

* Version bump with no code changes.

## 1.0.2 (2019-08-09)

### Added

* `bin/console-blackjack` command.
* Options menu with Number of Decks and Deck Type.
* Deck types: Regular, Aces, Jacks, Aces & Jacks, Sevens, and Eights.

## 1.0.1 (2019-08-07)

### Added

* First release as the `Console::Blackjack` module.
* `Console::Blackjack::Card` and `Console::Blackjack::Hand` in `provides`.
