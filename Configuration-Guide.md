# Configuration setup

## Create a project configuration

Save a UTF-8 file named `tift.toml` beside your main document. Include only the settings you want to change. For example, this project uses two-space indentation and excludes generated sources.

```toml
[indent]
width = 2

[files]
exclude = ["generated/", "vendor/"]
```

Run `tift --show-config chapters/introduction.tex` to see which configuration applies to a chapter. To start from a longer example, use the [annotated project configuration](https://github.com/PrimeX-06/tift/blob/main/examples/tift.toml).

For projects with several document roots, `tift init` (experimental) discovers mains for the project configuration. Declare encoding exceptions in `[project.encodings]` in the project file. Personal configurations skip `[project]`. [Document roots and source encodings](Configuration#document-roots-and-source-encodings)

## Configuration discovery and explicit files

For each input, the CLI starts in that input's directory and searches upward for the nearest `tift.toml`. It stops at a Git root or the filesystem root. A batch can therefore use different configurations for files in different subdirectories.

An additional `slides/tift.toml` takes over for files under `slides/`. Its unspecified values use built-in defaults. Use `extend = "../tift.toml"` to inherit the parent configuration explicitly.

With no project file, the CLI falls back to a personal configuration. An explicit file can have any name:

```sh
tift --config configs/journal.toml main.tex
tift --config /path/to/shared/style.toml chapters/
tift --no-config --indent-width 2 main.tex
```

`--config` selects the given file instead of automatic discovery. Its relative path is resolved from the CLI working directory. `--no-config` selects built-in defaults plus CLI flags. The two options are mutually exclusive.

For editor stdin, the virtual filename supplies the directory used for discovery and the path used for overrides:

```sh
tift - --stdin-filename /path/to/paper/chapters/introduction.tex
```

## Personal configuration locations

Personal settings provide a fallback for projects without `tift.toml`:

| Platform | Default personal file |
|---|---|
| Windows | `%APPDATA%/tift/tift.toml`; fallback `%USERPROFILE%/AppData/Roaming/tift/tift.toml` |
| Linux / Unix | `$XDG_CONFIG_HOME/tift/tift.toml`; fallback `$HOME/.config/tift/tift.toml` |
| macOS | `$XDG_CONFIG_HOME/tift/tift.toml` when set; otherwise `$HOME/Library/Application Support/tift/tift.toml` |

Set **`TIFT_CONFIG_HOME` to a directory** to select `<directory>/tift.toml`. An empty value disables personal discovery. Project configuration, `--config`, and `--no-config` take precedence over this fallback. To combine project and personal settings, point `extend` at the personal file explicitly.

Cache storage has separate locations and uses `TIFT_CACHE_HOME`; see [cache and tracing](https://github.com/PrimeX-06/tift/wiki/Cache-and-Tracing).

## TOML syntax and writing rules

Use `[section]` tables, `key = value` assignments, `#` comments, and arrays in square brackets:

```toml
# Root-level options belong before the first table.
extend = "base.toml"

[indent]
style = "spaces"              # String
width = 4                     # Integer
preamble = false              # Boolean

[files]
exclude = ["generated/", "vendor/"] # Array of strings

[alignment.rules.'tabular*']
enabled = true                # Quote names containing punctuation.
```

Field names use **kebab case**, such as `line-ending` and `spaces-before`. Values are typed: booleans use `true`/`false`, numbers use numeric literals, and strings use quotes. A key following `[wrap]` belongs to that table until another table begins; put the root key `extend` before the first table. The example above expects a `base.toml` file beside `tift.toml`; omit `extend` for a standalone configuration.

Single-quoted TOML strings retain backslashes literally and are useful for Windows paths and TeX command names.

Double-quoted strings interpret TOML escapes. Forward slashes also work in Windows path strings, for example `"C:/Projects/shared/style.toml"`. `[[overrides]]` creates an array of tables; each repeated heading starts a new entry. Ordinary tables should have one definition, with their settings grouped together.

Unknown fields, wrong types, invalid enum values or patterns, and inheritance cycles produce errors. Every override is validated, including entries that do not match the current input.



## Inheritance and per-file overrides

To share settings, put a base file beside `tift.toml`:

```text
paper/
├── base.toml
├── tift.toml
├── main.tex
├── slides/talk.tex
└── chapters/results.tex
```

**base.toml**

```toml
[indent]
width = 4

[wrap]
mode = "preserve"

[files]
exclude = ["generated/"]
```

**tift.toml**

```toml
extend = "base.toml"

[files]
exclude = ["generated/", "vendor/", "*.generated.tex"]

[[overrides]]
files = ["slides/**/*.tex"]

[overrides.indent]
width = 2

[[overrides]]
files = ["chapters/**/*.tex"]

[overrides.wrap]
mode = "wrap"
columns = 88
```

`main.tex` uses four-space indentation and preserved prose. Slides use two spaces. Chapters keep the base indentation and enable wrapping. Several matching overrides apply in declaration order.

For a separate `slides/tift.toml`, inherit the parent explicitly:

```toml
extend = "../tift.toml"

[indent]
width = 2
```

Tables merge recursively. Arrays replace inherited arrays, including exclusions, environment lists, raw protection lists, and override arrays. Include every array entry you want to retain. An inherited override array remains active when the selected configuration does not supply a replacement array. Overrides support partial normal configuration tables; nested overrides and `extend` inside an override are rejected.

## Priority and file-pattern rules

Settings apply in this order, with later settings taking precedence:

1. Built-in defaults.
2. The `extend` chain, from the oldest base to the nearest base.
3. The selected configuration's own fields.
4. Matching `[[overrides]]`, in declaration order.
5. Command-line options.

For example, `tift --indent-width 3 slides/talk.tex` selects three spaces even if an override selects two.

`extend`, exclusion patterns, override patterns, and configured cache paths are relative to the configuration file declaring them. Inherited patterns retain their original directory. Patterns address descendants of that directory; placing shared patterns in a base under `configs/` limits them to descendants of `configs/`.

File patterns use Git ignore syntax: `*`, `**`, directory patterns, leading `/` anchors, and `!` negation. Directory discovery also respects `.gitignore` and `.ignore`. Explicit file arguments bypass directory ignore rules while retaining `files.exclude`. Symlinks are skipped or rejected, and duplicate paths are processed once.

## Inspect and validate settings

```sh
tift --show-config main.tex
tift --show-config slides/talk.tex
tift --config tift.toml --show-config chapters/results.tex
tift --diff main.tex
```

`--show-config` prints merged TOML, configuration sources, matched override count, and exclusion status. It accepts a virtual path without requiring the source to exist. Root comments and source declarations are prepared during actual formatting.

Generate a complete starting configuration with the installed formatter:

```sh
tift --dump-config > tift.toml
```

The command writes TOML to stdout and does not read the current project configuration. Package-derived environment lists remain supplied by built-in rules; an explicit list in `tift.toml` replaces that list. Use `tift --show-config main.tex` to inspect the effective configuration for a file.

## Configuration in VS Code

The tift extension resolves project settings and filename overrides using the actual document path. If you format through LaTeX Workshop's adapter, project settings apply from the document directory and filename overrides match the temporary filename. [Extension configuration](VS-Code#executable-and-configuration) · [LaTeX Workshop project rules](VS-Code#project-formatting-rules)
