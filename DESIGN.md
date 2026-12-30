# wuwax design notes

These design notes explain why wuwax keeps its angle stats report sorted, small and free of runtime dependencies.

Covers angle stats for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, so this case is handled explicitly.
