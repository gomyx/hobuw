# hobuw

hobuw: point it at your DNS records, get a list of soa summary findings, nothing more.

hobuw - soa summary for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/hobuw/releases) and [wiki](https://github.com/gomyx/hobuw/wiki)

## Getting it

```sh
npm install github:gomyx/hobuw
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hobuw sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: wildcard records do not match names that exist with other types. Also, TXT records longer than 255 bytes are split into several strings.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
hobuw [repair] record #1: wildcard records do not match names that exist with other ty
hobuw [note] record #2: TXT records longer than 255 bytes are split into several str
hobuw [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
hobuw [note] record #4: a CNAME cannot coexist with other records at the same name
hobuw [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

hobuw only handles soa summary for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
