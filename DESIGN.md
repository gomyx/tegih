# potux design notes

These design notes explain why potux keeps its flow summary report sorted, small and free of runtime dependencies.

Covers flow summary for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop, so this case is handled explicitly.
