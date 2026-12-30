# pizuv design notes

These design notes explain why pizuv keeps its area guard report sorted, small and free of runtime dependencies.

Covers area guard for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Floating-point rounding makes repeated unit conversion drift, so this case is handled explicitly.
