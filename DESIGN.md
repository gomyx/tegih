# hobub design notes

These design notes explain why hobub keeps its dot fix report sorted, small and free of runtime dependencies.

Covers dot fix for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Query parameter order is not significant to most servers but breaks naive caching, so this case is handled explicitly.
