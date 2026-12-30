# gutik design notes

These design notes explain why gutik keeps its speed guard report sorted, small and free of runtime dependencies.

Covers speed guard for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Dimensionless ratios still need a stated base to compare, so this case is handled explicitly.
