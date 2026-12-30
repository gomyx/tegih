# jemat design notes

These design notes explain why jemat keeps its palette scan report sorted, small and free of runtime dependencies.

Covers palette scan for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- SRGB values are gamma-encoded, so averaging them darkens the result, so this case is handled explicitly.
