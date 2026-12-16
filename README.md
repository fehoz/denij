# denij

Need dedup sort for log files without pulling in a framework? denij does that one job in plain Python.

denij: compact log utility for dedup sort (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about dedup sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/denij/releases) and [wiki](https://github.com/fehoz/denij/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/denij
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m denij input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |

## Why

The tool exists because ANSI colour codes end up in files when a TTY is detected wrongly. A related trap is that multi-line stack traces break line-oriented tools.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Timestamps come in several formats in the same file once services are mixed.
- Time zones are often implied rather than written.
- Log rotation can split one event across two files.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. Log rotation can split one event across two files.

## Example report

```
denij: line 1: fix - ANSI colour codes end up in files when a TTY is detected wro
denij: line 2: ok - multi-line stack traces break line-oriented tools
denij: line 3: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
denij: line 4: ok - timestamps come in several formats in the same file once ser
denij: line 5: warn - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
