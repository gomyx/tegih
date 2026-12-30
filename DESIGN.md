# mijez design notes

These design notes explain why mijez keeps its block watch report sorted, small and free of runtime dependencies.

Covers block watch for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A document can hold several streams separated by ---, so this case is handled explicitly.
