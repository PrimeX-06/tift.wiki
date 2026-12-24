# Rust library API

Compile a configuration once and pass it with a `DocumentInput`, file kind, and trace level to `format_input`. The returned `FormatReport` contains the formatted output and requested trace records. Check diagnostics before treating the result as a successful format.

The public configuration modules expose the policy enums `argument_layout::ArgumentsMode`, `wrap::WrapMode`, `wrap::LongWordsMode`, `bibtex::NameCase`, and `bibtex::ValueDelimiters`. TOML uses their documented string values. `wrap::WrapMode::Stable` carries overflow while retaining later prose breaks.

## Dependency and full-document formatting

```toml
[dependencies]
tift = "0.5.0"
```

```rust
use tift::{Config, DocumentInput, FileKind, TraceLevel, compile_config, format_input};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = compile_config(Config::from_toml("[indent]\nwidth = 4\n")?)?;
    let report = format_input(
        DocumentInput::Borrowed("\\begin{quote}\nHello.\n\\end{quote}\n"),
        FileKind::Tex,
        &config,
        TraceLevel::Off,
    )?;
    print!("{}", report.output.text);
    for diagnostic in report.output.diagnostics {
        eprintln!("{:?}: {} at {:?}", diagnostic.severity, diagnostic.message, diagnostic.span);
    }
    Ok(())
}
```

Rust 1.99.1 is the minimum version. `Config::default()` selects built-in settings. `Config::from_toml` parses values; `compile_config` and `CompiledConfig::new` validate and compile rules. Reuse compiled configuration across documents.

## Migrating Rust configuration to 0.5.0

Update exhaustive struct literals with `code_layout::CodeConfig::body_style` (`code_layout::CodeBodyStyle::Latex3`), `config::WhitespaceConfig::tikz` (`true`) and `config::IndentConfig::fitchproof` (`true`). Structs initialized with `..Default::default()` inherit these values. [TOML reference](Configuration)

## Public types

| Type/function | Purpose |
|---|---|
| `FileKind::{Tex, Tikz, Style, Class, Bibtex, Bst, Dtx, Ins, Ist}` | Select source kind. Use `Tikz` for `.tikz` and textual `.pgf` fragments, and `Ist` for MakeIndex styles. |
| `FileKind::from_path` | Recognize supported extensions case-insensitively |
| `Config` | Serializable typed configuration |
| `Config::default_toml()` | Generate an editable TOML file with built-in settings |
| `CompiledConfig` | Validated configuration with compiled rules |
| `DocumentInput` | Borrowed or shared-owned document text |
| `format_input` | Format a complete document and collect the requested trace level |
| `format_selection` | Format selected lines with full-document context |
| `FormatReport` | Formatted output and stage/detail trace records |
| `FormatOutput` | Formatted text and diagnostics |
| `Diagnostic` | Severity, message, and source byte span |
| `Severity::{Warning, Error}` | Diagnostic severity |
| `ConfigError` | Configuration failure |
| `FormatError` | Syntax or replacement failure |

Diagnostic spans are byte ranges; respect UTF-8 boundaries when displaying excerpts. Keep warnings visible to the caller when conservative source handling matters.

Structural errors return the original source bytes in `FormatOutput.text` with error diagnostics. A later-stage structural failure rolls the complete file back and discards its edit trace. Replacement execution failures remain `FormatError` results. An unchanged error result counts as unsuccessful formatting.

`source_model::SourceModel::analyze` exposes the immutable source, lexical partition, declarations, signatures and resolved rules used by formatting. `reconstruct()` reproduces the input bytes. `SourceModel::parse_bytes` accepts arbitrary bytes, including invalid UTF-8, and reports encoding errors through a `ByteSourceModel`. See [source analysis](Source-Analysis) for alias inference and rule precedence.

## Inspecting source

```rust
use tift::{CompiledConfig, Config, source_model::SourceModel};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = CompiledConfig::new(Config::default())?;
    let source = r"\newcommand{\swap}[2]{\frac{#2}{#1}}\swap{a}{b}";
    let model = SourceModel::analyze(source, &config);
    let tree = model.latex_tree();
    let offset = source.rfind(r"\swap").unwrap();
    println!("{:?}", tree.cst.token_at(offset));
    for node in tree.at(offset) {
        println!("{:?} {:?}", node.kind, node.span);
    }
    for call in model.invocations() {
        if let Some(expansion) = &call.expansion {
            for step in &expansion.steps {
                println!("{} {:?}", step.target, step.inputs);
            }
        }
    }
    Ok(())
}
```

Use `tree.nodes()` for the full node list and `tree.children(index)` for direct descendants. [Interpreting forwarding steps](Source-Analysis#syntax-trees-and-macro-forwarding)

## Selected lines

```rust
use tift::{CompiledConfig, Config, DocumentInput, FileKind, LineRanges, TraceLevel, format_selection};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = CompiledConfig::new(Config::default())?;
    let ranges = LineRanges::parse("2-4,!3")?;
    let report = format_selection(
        DocumentInput::Borrowed("\\begin{quote}\nFirst.\nSecond.\nThird.\n\\end{quote}\n"),
        FileKind::Tex,
        &config,
        &ranges,
        TraceLevel::Stages,
    )?;
    print!("{}", report.output.text);
    Ok(())
}
```

Use `LineRanges::changed_since(original, current)` to select added and replaced lines from two source strings. Pass the selection and current source to `format_selection`. Deletion-only edits select no current lines, and LF/CRLF differences alone are ignored.

Line selections are one-based. Formatting uses full-document structure and widths, then restricts edits. Transformations redistributing text across selected boundaries retain original source and emit warnings.

## Tracing

Choose `TraceLevel::Off` when trace data is unnecessary, `TraceLevel::Stages` for stage names, changes, byte counts and elapsed time, or `TraceLevel::Detailed` for edit text and stage-local byte/line ranges. Detailed line ranges are one-based and end-exclusive. Both `format_input` and `format_selection` return these records through `FormatReport`.

## Filesystem responsibilities

The basic library formatting path uses supplied source and configuration without reading configuration files or project imports. CLI configuration discovery, inheritance, file-pattern overrides, dependency context, persistent result files, and writes live in the command-line layer. Applications integrating the library prepare those settings explicitly.

`CompiledConfig::with_declaration_config` and `with_project_syntax` can reuse unchanged compiled formatting rules when supported declaration analysis changes syntax/protection settings. Use these advanced interfaces with a consistent project context.

Generate API documentation from a checkout:

```sh
cargo doc --no-deps --locked --open
```

The library and CLI forbid unsafe Rust code. See the [public interfaces](https://github.com/PrimeX-06/tift/blob/main/src/lib.rs) for additional functionality.
