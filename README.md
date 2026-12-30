# bobtext

**BDK category library — text processing.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Text processing only: regex, Unicode strings, and encoding detection.

Boundaries: ICU stays in bobdoc and is cross-referenced from here; shaping (HarfBuzz) is in bobgfx.

## Reference submodules (3)

| Path | Source | Pin |
|---|---|---|
| libs/libunistring | https://https.git.savannah.gnu.org/git/libunistring.git | b86caa3ca027b52aa90b45db724404ed363c221c |
| libs/pcre2 | https://github.com/PCRE2Project/pcre2.git | 28acdc0e620cb5eed62ffa32160a303a8e734695 |
| libs/uchardet | https://gitlab.freedesktop.org/uchardet/uchardet.git | 06029ec3340cdf6bf9a6a537dafb3f39eda0560e |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
