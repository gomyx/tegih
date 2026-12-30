# furam design notes

These design notes explain why furam keeps its palette report report sorted, small and free of runtime dependencies.

Covers palette report for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- SRGB values are gamma-encoded, so averaging them darkens the result, so this case is handled explicitly.
