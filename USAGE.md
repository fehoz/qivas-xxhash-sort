# Using qivas-xxhash-sort

This usage guide shows how to run qivas-xxhash-sort on checksums and digests, from a one-off xxhash sort check to a step in a CI job.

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
