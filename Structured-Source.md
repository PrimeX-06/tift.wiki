# Structured source layout

Key/value alignment, table preamble layout, literal foreach lists, and bracket tree layout each have their own setting. Their defaults retain the previous layout. The examples below use four-space indentation.

## Key/value assignments

Enable vertical equals alignment for selected multiline argument lists:

```toml
[arguments]
align-equals = true
```

Input:

```tex
\tikzset{
a=1,
long key={x=y,z}
}
```

Output:

```tex
\tikzset{
    a        = 1,
    long key = {x=y,z}
}
```

Nested braced values retain their contents. Single-line lists stay compact unless the active argument expansion rules require a break. A named command rule can override `align-equals`. See [argument settings](Configuration#command-argument-layout) for selection and width rules.

## Table column specifications

```toml
[alignment]
column-spec = "expand"
```

The header `\begin{tabular}{@{}lcr@{}}` becomes:

```tex
\begin{tabular}{%
    @{}l%
    c%
    r@{}%
}
```

`"preserve"` is the default. `"auto"` expands a recognized preamble when its source exceeds `wrap.columns`. Modifiers remain attached to their logical columns, and dynamic or unsupported specifications retain their layout. Named `alignment.rules.<environment>.column-spec` settings can override the global mode. Cell alignment continues to follow [table settings](Table-Alignment).

## Literal foreach lists

```toml
[arguments]
foreach-lists = "expand"
```

Input:

```tex
\foreach \point in {(0,1),(2,3),(4,5)} {\draw \point circle (1pt);}
```

Output:

```tex
\foreach \point in {%
    (0,1),%
    (2,3),%
    (4,5)%
} {%
    \draw \point circle (1pt);%
}
```

Tuple contents and braced values remain together. Compact ranges such as `{1,...,100}` and macro-supplied lists retain their layout. `"auto"` uses `arguments.columns`, falling back to `wrap.columns`. The default is `"preserve"`.

## Forest and qtree trees

```toml
[trees]
mode = "expand"
forest = true
qtree = true
# columns = 88
```

Input:

```tex
\begin{forest}
[root [left [leaf]] [right]]
\end{forest}
```

Output:

```tex
\begin{forest}
    [root
        [left
            [leaf]%
        ]
        [right]%
    ]
\end{forest}
```

The same layout applies to literal qtree `\Tree` bracket syntax. Labels, options, and braced contents remain literal. Ambiguous syntax, source redefinitions, and deferred `\node` or `\edge` declarations retain their source layout.

`"preserve"` is the default; `"auto"` expands a tree only when it exceeds `trees.columns` or the inherited `wrap.columns`. Set `forest = false` or `qtree = false` to disable one dialect. Formatting directives and protected regions keep their contents.
