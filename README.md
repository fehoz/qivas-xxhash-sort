# qivas-xxhash-sort

Need xxhash sort for checksums and digests without pulling in a framework? qivas-xxhash-sort does that one job in plain TypeScript.

qivas-xxhash-sort: compact hash utility for xxhash sort (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about xxhash sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/qivas-xxhash-sort/releases) and [wiki](https://github.com/fehoz/qivas-xxhash-sort/wiki)

## Install

```sh
npm install github:fehoz/qivas-xxhash-sort
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qivas-xxhash-sort input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N digests |

## Why

The tool exists because SRI strings prefix the algorithm name, which plain digests lack. A related trap is that hex digests may be upper or lower case for the same value.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file.

## Example report

```
qivas-xxhash-sort: digest 1: ok - SRI strings prefix the algorithm name, which plain digests l
qivas-xxhash-sort: digest 2: ok - hex digests may be upper or lower case for the same value
qivas-xxhash-sort: digest 3: fix - the same file hashed in text mode on Windows can differ
qivas-xxhash-sort: digest 4: fix - base64 and base64url encodings differ in two characters and 
qivas-xxhash-sort: digest 5: warn - truncated digests are common in UIs but weaker
qivas-xxhash-sort: digest 6: ok - line-ending conversion changes the hash of a text file
qivas-xxhash-sort: digest 7: ok - SRI strings prefix the algorithm name, which plain digests l
qivas-xxhash-sort: digest 8: fix - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
