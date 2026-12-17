# jokuf

Need schema audit for SQL statements without pulling in a framework? jokuf does that one job in plain Python.

jokuf: compact sql utility for schema audit (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about schema audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/jokuf/releases) and [wiki](https://github.com/fehoz/jokuf/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jokuf
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m jokuf input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, keywords are case-insensitive but identifiers may not be. Second, comments can hide parts of a statement from naive splitters.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- NULL comparisons need IS NULL, not =.
- String literals may contain semicolons.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others.

## Example report

```
jokuf: statement 1: fix - keywords are case-insensitive but identifiers may not be
jokuf: statement 2: warn - comments can hide parts of a statement from naive splitters
jokuf: statement 3: fix - identifier quoting differs between dialects (double quotes, 
jokuf: statement 4: warn - NULL comparisons need IS NULL, not =
jokuf: statement 5: warn - string literals may contain semicolons
jokuf: statement 6: warn - a trailing semicolon is optional in some clients and require
jokuf: statement 7: warn - keywords are case-insensitive but identifiers may not be
jokuf: statement 8: ok - comments can hide parts of a statement from naive splitters
jokuf: statement 9: warn - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
