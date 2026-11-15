# BibTeX and BibLaTeX normalization

The same `[bibtex]` settings apply to BibTeX and BibLaTeX `.bib` files. Default formatting aligns field assignments while preserving source name case, entry order, field order, and value expressions. Entry sorting remains disabled by default.

```toml
[bibtex]
normalize = true
name-case = "preserve"
sort = false
```

Normalization aligns `=` assignments. Entry types and regular field names keep their authored case, including mixed case within one file. `name-case = "lower"` or `"upper"` applies a uniform spelling to entry types and regular field names, including BibLaTeX types and custom fields. Citation keys, `@string` macro names, macro references, and values retain their case. Field and entry order stay as authored until their ordering settings are enabled. Set `normalize = false` to use uniform assignment spacing; the selected name-case policy remains effective.

| Setting | Default | Behavior |
|---|---|---|
| `normalize` | `true` | Apply assignment normalization and alignment |
| `name-case` | `"preserve"` | Preserve entry-type and regular field-name case; `"lower"` or `"upper"` selects uniform case |
| `align-fields` | `true` | Align regular `=` assignments when normalization is enabled |
| `value-delimiters` | `"preserve"` | Keep values as authored, or request `"braces"` or `"quotes"` for safe literal pieces |
| `field-order` | `[]` | Preserve fields, use `["canonical"]`, use `["alphabetical"]`, or provide preferred field names |
| `sort` | `false` | Sort eligible consecutive regular entries |
| `sort-by` | `["key"]` | Use citation keys, entry types, or field names as successive sort criteria |
| `case-sensitive` | `false` | Compare sort values case-insensitively by default |

## Name case

```toml
[bibtex]
name-case = "upper"
```

```bibtex
@MvReference{MixedKey,
    Title = {Keep This Title},
    author+an = {1=highlight},
    CustomField = JournalMacro # " Supplement",
}
```

formats as:

```bibtex
@MVREFERENCE{MixedKey,
    TITLE       = {Keep This Title},
    AUTHOR+AN   = {1=highlight},
    CUSTOMFIELD = JournalMacro # " Supplement",
}
```

Directive types such as `@string`, `@preamble`, and `@comment` follow the same name-case policy. String definitions retain their macro-name spelling, and comment bodies retain their contents. BibLaTeX annotation fields such as `author+an` and custom fields use the ordinary field layout.

## Value expressions

Values keep their whitespace and expression structure. Bare macro names, numbers, and `#` concatenation remain intact. `@string` and `@preamble` expressions preserve their delimiters. Raw fields `url`, `doi`, `eprint`, `file`, and `pdf` preserve their values under every delimiter setting.

With `value-delimiters = "braces"`, a quoted literal piece becomes a braced literal piece. With `value-delimiters = "quotes"`, a braced piece is converted only when its outer level contains no unescaped quote. Nested quotes protected by braces and escaped TeX accent commands retain their spelling. Unsafe pieces stay as authored.

```toml
[bibtex]
normalize = true
align-fields = true
value-delimiters = "braces"
```

```bibtex
@ARTICLE{Example, TITLE="An {Example}", AUTHOR="Doe, Jane", YEAR=2026, month=jan}
```

formats as:

```bibtex
@ARTICLE{Example,
    TITLE  = {An {Example}},
    AUTHOR = {Doe, Jane},
    YEAR   = 2026,
    month  = jan,
}
```

## Field order

Field ordering is separate from entry sorting:

```toml
[bibtex]
field-order = ["title", "author", "date", "year"]
```

Listed fields appear first in that order. Unlisted fields retain their relative source order. `field-order = ["alphabetical"]` sorts all regular field names alphabetically. `field-order = ["canonical"]` uses a shared title-first bibliography order, followed by unknown fields alphabetically. Field-name comparisons ignore case. Repeated fields keep their relative order, and attached field comments travel with their fields. `@string` assignments retain source order.

## Entry sorting

Enable sorting by citation key:

```toml
[bibtex]
sort = true
```

Use author, descending year, title, and then citation key:

```toml
[bibtex]
sort = true
sort-by = ["author", "-year", "title", "key"]
```

Each criterion is ascending by default. Prefix it with `-` for descending or `+` for explicit ascending. Arbitrary regular fields such as `publisher`, `journaltitle`, `sorttitle`, and `keywords` can be used. `entry-key` aliases the citation key; `entry-type` compares entry types. At least one criterion is required.

Author-like fields (`author`, `editor`, `translator`, `sortname`) compare personal family names first, handling comma-form names, juniors, lowercase name particles, and corporate names protected by braces. Successive authors break ties. Comparisons collapse whitespace without changing the stored values. Alphabetic ordering is deterministic Unicode text comparison; it does not apply locale-specific bibliography collation.

`year` uses the `year` field, falling back to the first four digits of a BibLaTeX `date`. Numeric `year`, `volume`, and `number` values compare numerically. Other values compare as text. Missing values follow present values in both ascending and descending order. Equal criteria preserve authored order unless a later criterion resolves the tie.

Earlier `@string` definitions are used when deriving comparison text, including concatenated literal and macro pieces. The expressions in the output retain their original macro references.

## Ordering boundaries

Entries stay on the same side of `@string`, `@preamble`, `@comment`, outside comments, non-entry text, and protected regions. Sorting preserves existing source-relative order between entries linked by `crossref`, `xref`, or `xdata`; independent entries can move around those constraints. Duplicate citation keys remain fixed boundaries, preserving duplicate precedence. Blank lines, line endings, citation keys, and value content are preserved.

Use `% tift: off` / `% tift: on` or `% tift: skip` to protect bibliography content. Directive-like text inside quoted or braced values retains its data role.
