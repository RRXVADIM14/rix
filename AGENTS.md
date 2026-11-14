# AGENTS.md

## What this repo is

**rix** — a portable, source-based package manager and builder (pkgsrc-style prefix, Gentoo-style USE flags, recipes copied from BLFS). All logic lives in the single file `main.py`: pure Python standard library, **requires Python 3.11+** (`tomllib`). There is **no build step, no test suite, and no linter** — do not invent any or treat their absence as a bug.

## Documentation is bilingual

- Docs are maintained in **English and Russian**: update `README.md` + `README.ru.md` and `COMPILE.md` + `COMPILE.ru.md` together so the pairs stay in sync.
- The **prefix** and Gentoo-style compile settings are covered in full by **`COMPILE.md` / `COMPILE.ru.md`**; **`config.example.toml`** is the reference for every key (`prefix`, `cflags`/`cxxflags`/`ldflags`, `jobs`, `use`, per-package `[package.<name>]` tables). Update both when config options change.

## Running and verifying

```sh
./rix <command>            # wrapper; resolves main.py through symlinks. Or: python3 main.py <command>
```

- Global options go **before** the subcommand: `--prefix DIR` (`$RIX_PREFIX`), `--root DIR` (`$RIX_ROOT`).
- There are no automated tests. Smoke-test in a scratch prefix — **never touch `/opt/rix` or `/`**:
  ```sh
  RIX_PREFIX=$(mktemp -d) ./rix install hello   # downloads from the network, builds into isolation
  rm -rf build sources packages                 # created next to main.py, gitignored — clean up
  ```
- `build/`, `sources/`, `packages/` are created next to `main.py` (working dirs live at BASE_DIR, not inside the prefix).
- The default prefix `/opt/rix` must be user-writable before anything works (`sudo mkdir -p /opt/rix && sudo chown $USER: /opt/rix`); rix itself never runs sudo.
- To exercise code paths offline, hand-write a throwaway recipe using a `source` without `://` (a local file in the recipe dir) — no download needed. See CLAUDE.md's testing note.

## Conventions that would be missed

- New subcommands are registered via argparse `subparsers.add_parser` in `main()` — its `help=` strings are the only CLI documentation.
- Expected failures raise `RixError` → printed as `error: ...`, exit 1, no traceback.
- Path resolution split: tool-side paths (`recipes/`, `sources/`, `build/`, `packages/`) resolve from BASE_DIR (directory of `main.py`); anything on the target system goes through `Context` (`ctx.path()`, `ctx.prefix`, `ctx.db_file`).
- Bump `VERSION` at the top of `main.py` when changing behavior.
- `recipes/<name>/` is `package.toml` + bash `build` script: configure with `--prefix="$PREFIX"`, install with `DESTDIR="$PKG"`; name must match the directory; deps are plain names, no version constraints. USE flags are usable in the script via `use`, `use_enable`, `use_with`, `meson_use`, `meson_feature`, `cmake_use`.
- Only `hello` and `zlib` recipes exist, and both are **test/example recipes**, not real packages.
- System mode = prefix `/usr`: configs go to `/etc`, DB to `/var/db/rix`, `ldconfig` runs on install/remove. Regular prefixes use rpath instead of ldconfig.
- Archives are built per-prefix (`packages/<prefix-slug>/name-version.tar.xz`) and only install into the prefix they were built for.

## Deeper detail

`CLAUDE.md` holds in-depth walkthroughs (build pipeline, `ensure_deps`, install/remove internals, USE-flag resolution) — consult it for nontrivial changes, and verify claims against `main.py` if they look stale.
