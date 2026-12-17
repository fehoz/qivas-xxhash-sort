# qivas-xxhash-sort design notes

These design notes explain why qivas-xxhash-sort keeps its xxhash sort report sorted, small and free of runtime dependencies.

Goals: xxhash sort for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Line-ending conversion changes the hash of a text file, so the parser treats that case explicitly.
