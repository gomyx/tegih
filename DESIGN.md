# veraj design notes

These design notes explain why veraj keeps its display count report sorted, small and free of runtime dependencies.

Covers display count for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Plus addressing (user+tag) is supported by many providers but not all, so this case is handled explicitly.
