# Getting started

## Install tift

For formatting in VS Code, start with the [tift extension](VS-Code). It includes the executable for supported platforms.

Choose the executable for your platform from [GitHub Releases](https://github.com/PrimeX-06/tift/releases). The filenames include the version and target:

| Platform | Target at the end of the filename |
|---|---|
| Windows x64 | `x86_64-pc-windows-msvc.exe` |
| Linux x64 (glibc) | `x86_64-unknown-linux-gnu` |
| macOS, Apple Silicon | `aarch64-apple-darwin` |
| macOS, Intel | `x86_64-apple-darwin` |

Compare the downloaded file's SHA-256 with its entry in `SHA256SUMS`. Rename the file to `tift.exe` on Windows or `tift` on Linux and macOS. On Linux and macOS, run `chmod +x tift`. Put the executable in a directory on your `PATH` and run `tift --version`.

If you have Rust 1.99.1 or later and native build tools, you can install from crates.io.

```sh
cargo install tift --locked --registry crates-io
```

Cargo normally installs commands in `~/.cargo/bin` or `%USERPROFILE%\.cargo\bin`. Open a terminal and run `tift --version` to confirm the installation. To build a specific tag or a local checkout, see [building from source](Development).

## Preview and apply formatting

From the directory containing your paper, preview the changes first.

```sh
tift --diff main.tex
```

A diff shows which lines would change. To apply those changes and keep the original as `main.tex.bak`, then verify the result, run these commands in order.

```sh
tift --backup main.tex
tift --check main.tex
```

A clean check exits with status 0. A formatting difference gives `--diff` and `--check` status 1. To inspect a bibliography, substitute `references.bib`. To check a whole project, run `tift --check .`. [Command-line options](CLI)

## Set your project style

Built-in defaults use two spaces per indentation level and keep existing prose breaks. To reflow paragraphs at 88 columns, save this as `tift.toml` beside `main.tex`.

```toml
[wrap]
mode = "rewrap"
```

Run `tift --show-config main.tex` to inspect the effective settings, then `tift --diff main.tex` to preview the result. [Configuration setup](Configuration-Guide) · [Formatting examples](Formatting-Examples)

## Update an installation

For a downloaded executable, repeat the installation steps with the new binary. For a Cargo installation, run `cargo install tift --locked --registry crates-io --force`. Check the result with `tift --version`.
