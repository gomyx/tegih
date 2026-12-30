# cipek design notes

These design notes explain why cipek keeps its default sort report sorted, small and free of runtime dependencies.

Covers default sort for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes, so this case is handled explicitly.
