# tonij design notes

These design notes explain why tonij keeps its css report report sorted, small and free of runtime dependencies.

Covers css report for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- WCAG contrast uses relative luminance, not perceived lightness, so this case is handled explicitly.
