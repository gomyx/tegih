# qiquw design notes

These design notes explain why qiquw keeps its ratio summary report sorted, small and free of runtime dependencies.

Covers ratio summary for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Floating-point rounding makes repeated unit conversion drift, so this case is handled explicitly.
