# renah

renah is a small Python tool for entropy sort on text strings: it reads input, reports what it finds, and exits with a clear status code.

renah: compact text utility for entropy sort (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about entropy sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/renah/releases) and [wiki](https://github.com/fehoz/renah/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/renah
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m renah input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, the longest common subsequence is quadratic in time without pruning.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Grapheme clusters, not code points, are what users see as characters.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
renah: string 1: ok - a similarity ratio needs a stated denominator to be comparab
renah: string 2: warn - the longest common subsequence is quadratic in time without 
renah: string 3: ok - case folding is not the same as lowercasing for some scripts
renah: string 4: warn - whitespace includes more than space and tab in Unicode
renah: string 5: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
renah: string 6: fix - grapheme clusters, not code points, are what users see as ch
renah: string 7: fix - a similarity ratio needs a stated denominator to be comparab
renah: string 8: ok - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
