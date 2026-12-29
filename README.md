# rator

rator validates file paths for dotdot sort and reports problems in a stable, sortable format.

Dotdot sort checks for file paths (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/rator/releases) and [wiki](https://github.com/tahuq/rator/wiki)

## The problem

What goes wrong in practice: Unicode file names may be stored in NFC or NFD depending on the OS; and separately, case-insensitive file systems make Readme.md and README.md collide.

## Quick start

```sh
python -m rator sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Path length limits differ between systems and APIs.
- Reserved names like CON and NUL cannot be files on Windows.
- Symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/tahuq/rator
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide. Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one.

## Example run

```
[FIXABLE] rator path=1 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] rator path=2 case-insensitive file systems make Readme.md and README.md c
[OK] rator path=3 path length limits differ between systems and APIs
[OK] rator path=4 reserved names like CON and NUL cannot be files on Windows
[OK] rator path=5 symlinks can make two different paths point to one file
[FIXABLE] rator path=6 Windows accepts both slashes but some APIs only one
[WARN] rator path=7 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] rator path=8 case-insensitive file systems make Readme.md and README.md c
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

rator only handles dotdot sort for file paths. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
