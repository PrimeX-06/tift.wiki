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

Use `tift --check .` for routine checks. The CLI reuses eligible results across runs after resolving the project's declarations. If you're timing the formatter, pass `--no-cache` so every file is processed. [Cache storage and invalidation](Cache-and-Tracing) · [Project declarations](Project-Context)

## Measuring formatting work

Use `--trace` to see how much time goes to project preparation and individual formatting stages.

```sh
tift --no-cache --trace --check main.tex
tift --no-cache --threads 1 --check chapters/
```

Measure several repeated runs and report a median. Small single-file CLI jobs include process loading, configuration discovery and dependency preparation, so their total latency can be dominated by startup. A library benchmark can reuse `CompiledConfig` and measure `format_input` calls with file reads outside the timed interval. Record the compiler, release options, CPU, input sizes and whether cache or worker threads were enabled.

## Formal benchmark

See the [README performance table](https://github.com/PrimeX-06/tift#performance) for published results and the version measured. Run the [authored-works benchmark](https://github.com/PrimeX-06/tift/blob/main/performance/authored_works.py) from the current checkout to measure the current formatter.

```sh
python performance/authored_works.py --mode formal --tift /path/to/tift
```

Formal mode verifies 49 files across 14 workloads from 13 pinned repositories. Each workload runs in its project directory as one `tift --check --no-cache --no-config --threads 1` process. The measurement includes CLI startup and excludes downloading and unpacking sources.

After one warm-up per workload, the script measures **10 rounds** in varying order. For each workload, report the median and range across those rounds. For the overall median, sum the 14 CLI durations within each round, then take the median of the 10 sums.

Use `--report` with a new path outside the checkout to save the individual samples.

English and CJK documents use the same pipeline. Display-column calculation matters for mixed-width text, tables and wrapping; use `alignment.width = "display"` when terminal display width is the desired measure. A benchmark should keep settings and source files identical across versions, include both language groups, and report any retained or failed inputs separately from successful formatting throughput.

Source reconstruction, formatting idempotence and error recovery are separate checks. A file returned unchanged with an error has not completed formatting. Compare repeated outputs, inspect diagnostics and compile representative documents to validate more than timing alone.
