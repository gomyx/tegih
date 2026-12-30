# mufeh design notes

These design notes explain why mufeh keeps its contrast report report sorted, small and free of runtime dependencies.

Covers contrast report for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Alpha may be written as 0-1 or as a percentage, so this case is handled explicitly.
