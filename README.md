# jipam

Lint-style quote trim checks for INI and config files, implemented in Python with zero dependencies.

Quote trim checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/jipam/releases)
- [Wiki](https://github.com/tahuq/jipam/wiki)

## The problem

What goes wrong in practice: section names may or may not be case-sensitive; and separately, there is no INI standard; every parser picks its own comment and escape rules.

## Setup

```sh
pip install git+https://github.com/tahuq/jipam
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jipam sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Checks

- Inline comments after a value are part of the value for some parsers.
- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.
- Keys outside any section are accepted by some parsers and rejected by others.

## Common questions

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Section names may or may not be case-sensitive. There is no INI standard; every parser picks its own comment and escape rules. Inline comments after a value are part of the value for some parsers. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others.

## Example run

```
[FIXABLE] jipam setting=1 section names may or may not be case-sensitive
[WARN] jipam setting=2 there is no INI standard; every parser picks its own comment
[OK] jipam setting=3 inline comments after a value are part of the value for some
[OK] jipam setting=4 repeated keys either override, append or raise, depending on
[FIXABLE] jipam setting=5 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- No release yet.
