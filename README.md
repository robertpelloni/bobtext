# bobtext

**bobtext — the text processing — regex, Unicode strings, encoding detection category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/pcre2 | PCRE2Project/pcre2 | 28acdc0e620cb5eed62ffa32160a303a8e734695 |
| libs/libunistring | https://https.git.savannah.gnu.org/git/libunistring.git | b86caa3ca027b52aa90b45db724404ed363c221c |
| libs/uchardet | https://gitlab.freedesktop.org/uchardet/uchardet.git | 06029ec3340cdf6bf9a6a537dafb3f39eda0560e |

Boundary (registry §8.6): ICU — the big Unicode/character-services library — is already pinned in bobdoc (libs/icu) and is cross-referenced, not duplicated here. Text SHAPING (HarfBuzz) sits in bobgfx and touches bobfont; bobtext is processing: PCRE2 (regex), libunistring (GNU Unicode strings, pinned at its canonical Savannah git — the https.git.savannah.gnu.org host, the plain host 500s), uchardet (encoding detection, canonical freedesktop GitLab).
