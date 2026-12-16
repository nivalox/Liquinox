# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

Liquinox is a native desktop viewer and editor for the asset cache the Roblox client keeps on disk (`rbx-storage.db` and the `rbx-storage` folder). It is written in Rust with egui (eframe), and it works on files directly. This repo is a fork of PirxcyFinal/rbxcache that has been renamed to Liquinox.

Read `README.md` for features and usage, `PRODUCT.md` for who it is for and what it promises, and `DESIGN.md` for the visual system before changing anything the user can see.

## Hard rules

- No proxy, no certificate install, no traffic interception, and no reading a Roblox session cookie on its own. The account feature only uses a cookie the user pastes in deliberately. Do not add anything that weakens this; it is the product's main claim.
- Every change Liquinox makes to the cache must be reversible (originals are kept and put back when a config is switched off).
- Do not invent benchmarks, testimonials or user counts.
- Skies are Windows only. Keep platform specific code behind `cfg` gates so macOS and Linux still build.

## Commands

```
cargo build --release          # binary at target/release/liquinox
cargo test                     # unit tests live next to the code
cargo fmt                      # rustfmt.toml: max_width 150, small heuristics Max
python src/i18n/extract.py     # regenerate src/i18n/en.json after changing window text
```

## Layout

- `src/main.rs`: entry point and the list of modules. The shader compile worker check must stay first, and `integrity::configure` must run before anything can write to the cache. A new module needs its `mod` line here.
- `src/cli.rs`: the `liquinox <command>` terminal commands (clap). `--version` prints `liquinox <version>`, and the release workflow greps for that exact text.
- `src/gui.rs`: the egui window (very large). `src/theme.rs`, `src/anim.rs` and `src/motion.rs` hold look and motion.
- `src/store.rs`, `src/config.rs`, `src/packs.rs`, `src/originals.rs`, `src/protection.rs`, `src/integrity.rs`: reading the cache, configs, packs, kept originals and write safety.
- `src/skies/`: animated skies (HLSL in `src/skies/hlsl/`, DXBC compile, install, preview, `.liquinox` sky archives).
- `src/proxy/`: Windows only code carried from the original project. Treat it with care and do not extend it.
- `src/filetype.rs`: registers `.liquinox` files with the OS. `src/update.rs` and `src/changelog.rs` read releases and `changelog.json` from nivalox/Liquinox.
- `packs/` and `packs.json`: the in-app pack list and pack definitions. `assets/`: fonts and sky pictures.
- `.github/workflows/release.yml`: builds and packages releases for Windows, macOS and Linux.

## Conventions

- Modules start with a `//!` block that explains what the file does, what it reads and writes on disk, and what to watch for when changing it. Keep these accurate when you edit a module.
- Window text is wrapped in `tr("English text")`. Translation keys are `s` plus the first 10 hex chars of the SHA-1 of the English text, so changing any English string gives it a new key and its old translations stop being used. After changing window text, run `python src/i18n/extract.py` and translate what is new in each `src/i18n/*.json`.
- User facing writing is plain, direct British English. Say exactly what happens and what is risky, with no hype.
- Naming: the product is "Liquinox" in prose and window text, and `liquinox` for the crate, binary, folders and commands. Environment variables start with `LIQUINOX_`.
- The lowercase "pirxcy" wordmark and credit to the original author are kept on purpose, see `PRODUCT.md`.
- Third party content such as the ViscNova texture pack URLs and the `visc_*` sky assets keeps its own names.
- Do not use em dashes in files or code comments.

## Releases

A pushed tag matching `v*` runs the release workflow. Bump `version` in `Cargo.toml` (and keep `Cargo.lock` in step) and add an entry to `changelog.json` first.
