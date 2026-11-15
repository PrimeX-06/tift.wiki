# Project processing

tift prepares local dependencies and declaration context before formatting project files. Source files, dependency lookups, and effective declaration configurations are shared within each invocation.

## Worker threads

Independent files can use configurable worker threads:

```sh
tift --threads 4 .
tift --threads 1 --check .
```

Project declarations are resolved before file formatting so local command and environment definitions are available to each file.

## Repeated runs

Persistent result caching stores results for exact source bytes, effective settings, file kind, and executable content. Dependency changes participate in the effective project context.

```sh
tift --check .
tift --no-cache --check .
```

The [cache and tracing guide](Cache-and-Tracing) describes storage, invalidation, and diagnostics. The [project context guide](Project-Context) covers roots, local imports, and declaration inference.
