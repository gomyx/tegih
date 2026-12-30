# dorar design notes

These design notes explain why dorar keeps its unit scan report sorted, small and free of runtime dependencies.

Covers unit scan for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Dimensionless ratios still need a stated base to compare, so this case is handled explicitly.
