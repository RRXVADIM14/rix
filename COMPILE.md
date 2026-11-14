**English** · [Русский](COMPILE.ru.md)

# Compile settings and USE flags (Gentoo-style)

rix borrows Gentoo's configuration model: global settings like `make.conf`, plus per-package overrides like `package.use` and `package.env`. Every setting is optional; without a config file rix uses its built-in defaults. The install prefix is part of the same configuration file and is described first, because it decides where everything is built for.

## Where settings live

- Config file: `$RIX_CONFIG`, otherwise `$XDG_CONFIG_HOME/rix/config.toml` (default `~/.config/rix/config.toml`). Start from [`config.example.toml`](config.example.toml); it is the reference for every key.
- Precedence of the configuration sources: **command line > environment > config file > default**.
- The file is validated on every run. Invalid values (`use` not a list, an unknown flag name, non-string `cflags`, non-positive `jobs`, non-string values in `env`) stop rix with an `error:` message.

## The prefix

The prefix is not a compiler flag, but compile settings and binary packages are bound to it.

```toml
prefix = "/opt/rix"
```

- Resolution order: `--prefix DIR` > `$RIX_PREFIX` > `prefix` in the config > `/opt/rix`.
- It must be an absolute path, cannot be `/`, and cannot contain `..`.
- `/usr` is **system mode**: configs go to `/etc`, state to `/var/db/rix`, and `ldconfig` runs when libraries change. Any other prefix is a self-contained installation that uses rpath instead of `ldconfig`.
- `--root DIR` (or `$RIX_ROOT`) is where the target system is mounted when preparing an image. With a root other than `/`, the on-disk prefix directory is created automatically when needed, and the build sees paths under that root. The rpath still records the real prefix, so the image works after it is booted.
- Binary packages are stored per prefix (`packages/<prefix-slug>/`). An archive built for `/opt/rix` cannot be installed into another prefix; it is simply rebuilt for the new one.

The prefix must be writable by your user. rix never runs `sudo`; create the default prefix once with:

```sh
sudo mkdir -p /opt/rix && sudo chown $USER: /opt/rix
```

## Global settings (`make.conf`)

```toml
cflags   = "-O2 -pipe -march=x86-64-v2"
# cxxflags = "..."            # defaults to cflags
# ldflags  = "-Wl,-O1"
# jobs     = 8                # defaults to the number of CPUs
use      = ["-doc"]
```

| Key | Exported as | Default | Notes |
|---|---|---|---|
| `cflags` | `CFLAGS` | `-O2 -pipe -march=x86-64-v2` | Never use `-march=native` if packages may run on another machine. |
| `cxxflags` | `CXXFLAGS` | the value of `cflags` | |
| `ldflags` | `LDFLAGS` | empty | rix appends `-L<prefix>/lib` and the rpath itself. |
| `jobs` | `MAKEFLAGS=-jN` | number of CPUs | An existing `MAKEFLAGS` environment variable wins. |
| `use` | `USE` | empty | `"flag"` enables, `"-flag"` disables. |

## USE flags

A recipe declares its flags in `package.toml`. A flag may be a plain boolean or a table with a default and a description:

```toml
[use]
nls    = { default = true, description = "Translated messages" }
static = false

[use_depends]          # extra runtime deps when a flag is enabled
# ssl = ["openssl"]
[use_makedepends]      # extra build-only deps
# doc = ["doxygen"]
```

Resolution order for a single flag:

1. the recipe default (`true`/`false`, or `default` in the table);
2. the global `use` list;
3. the `[package.<name>] use` list.

`"-flag"` disables a flag in either list. Behaviour differs by source:

- A global flag that a recipe does not declare is **silently ignored** — this is how you enable `-doc` everywhere.
- An unknown flag in `[package.<name>]` prints a **warning once**, because it is most likely a typo.

The enabled flags are exported to the build script as `USE="a b"`, stored in the package's `.PKGINFO.json`, and recorded in the installed database. `rix use <pkg>` shows each flag with `+`/`-`, its source (`default`, `global`, `package`) and its description.

Changing USE flags **does trigger a rebuild**: install/upgrade compare the archive's USE with the current resolution and rebuild (and reinstall) when they differ. Changing `cflags`, `cxxflags` or `ldflags` does **not** trigger a rebuild — same as Gentoo. Disabled flags can leave now-unneeded dependencies installed; `rix autoremove` removes them.

## Per-package settings (`package.use` + `package.env`)

```toml
[package.zlib]
use    = ["static"]
cflags = "-O3 -pipe -march=x86-64-v2"
jobs   = 4
env    = { ZLIB_DEBUG = "1" }   # extra variables for the build script
```

A `[package.<name>]` table accepts `use`, `cflags`, `cxxflags`, `ldflags`, `jobs` and `env`. The `<name>` must be the recipe name.

Compile flags are resolved per package in this order:

- `cflags`: environment `CFLAGS` > `[package.<name>].cflags` > global `cflags` > default.
- `cxxflags`: environment `CXXFLAGS` > `[package.<name>].cxxflags` > `[package.<name>].cflags` > global `cxxflags` (which itself defaults to global `cflags`).
- `ldflags`: environment `LDFLAGS` > `[package.<name>].ldflags` > global `ldflags`.
- `jobs`: `[package.<name>].jobs` > global `jobs` > CPU count.

A one-off override therefore needs no config edit:

```sh
CFLAGS="-O0 -g" ./rix build zlib
```

The `env` table is applied last, so it can override any variable above in the build environment.

## Environment seen by build scripts

Besides `USE`, `CFLAGS`, `CXXFLAGS`, `LDFLAGS` and `MAKEFLAGS`, every `build` script receives `PKG`, `SRC`, `NAME`, `VERSION`, `PREFIX`, `SYSCONFDIR` and `LOCALSTATEDIR`.

Outside system mode rix also prepends the prefix to `PATH`, `PKG_CONFIG_PATH`, `CMAKE_PREFIX_PATH`, `ACLOCAL_PATH` and `CPPFLAGS`, and adds `-L<prefix>/lib -Wl,-rpath,<prefix>/lib` to `LDFLAGS`. Host directories are still searched after the prefix — rix does not hide host libraries the way pkgsrc's buildlink does. With `--root`, the `-I`/`-L`/`PATH` entries point to the on-disk location, the rpath keeps the real prefix, and `PKG_CONFIG_SYSROOT_DIR` is set to the root.

In system mode (prefix `/usr`) no prefix paths are injected — the normal system paths are already correct.

## Helpers in build scripts

The build script gets bash helpers so the same recipe works with autotools, meson and cmake:

```sh
./configure --prefix="$PREFIX" $(use_enable nls) $(use_with ssl)
meson setup build $(meson_use static)
cmake -S . -B build $(cmake_use static ZLIB_BUILD_STATIC)
```

| Helper | Enabled | Disabled |
|---|---|---|
| `use <flag>` | returns success | returns failure |
| `use_enable <flag> [name] [value]` | `--enable-name[=value]` | `--disable-name` |
| `use_with <flag> [name] [value]` | `--with-name[=value]` | `--without-name` |
| `meson_use <flag> [name]` | `-Dname=true` | `-Dname=false` |
| `meson_feature <flag> [name]` | `-Dname=enabled` | `-Dname=disabled` |
| `cmake_use <flag> <VAR>` | `-DVAR=ON` | `-DVAR=OFF` |

Scripts run as `bash -e`, so never end a script with a bare `use foo && command` — when the flag is off, that line fails and aborts the build. Use `if use foo; then ...; fi`.

## Full example

`~/.config/rix/config.toml`:

```toml
prefix   = "/opt/rix"
cflags   = "-O2 -pipe -march=x86-64-v2"
jobs     = 8
use      = ["-doc"]

[package.zlib]
use    = ["static"]
cflags = "-O3 -pipe -march=x86-64-v2"

[package.hello]
use = ["-nls"]
env = { HELLO_EXAMPLE = "1" }
```

```sh
./rix use zlib hello   # show the resolved flags and their sources
```
