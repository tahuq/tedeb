# tedeb

Use tedeb when you want brace report on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Brace report checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/tedeb/releases) and [wiki](https://github.com/tahuq/tedeb/wiki)

## Setup

```sh
npm install github:tahuq/tedeb
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx tedeb sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N identifiers |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: byte order of UUIDs differs in some Microsoft formats; and separately, some systems store UUIDs with braces or without hyphens.

## Checks

- UUID version 7 is time-ordered, version 4 is random.
- ULIDs use Crockford base32 and sort lexically by time.
- The nil UUID (all zeros) often slips through validation.
- Uppercase and lowercase hex forms denote the same UUID.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Byte order of UUIDs differs in some Microsoft formats. Some systems store UUIDs with braces or without hyphens. UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[WARN] tedeb identifier=1 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] tedeb identifier=2 some systems store UUIDs with braces or without hyphens
[OK] tedeb identifier=3 UUID version 7 is time-ordered, version 4 is random
[OK] tedeb identifier=4 ULIDs use Crockford base32 and sort lexically by time
[WARN] tedeb identifier=5 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tedeb only handles brace report for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
