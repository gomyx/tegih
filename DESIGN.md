# wixuk design notes

These design notes explain why wixuk keeps its alpha audit report sorted, small and free of runtime dependencies.

Covers alpha audit for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- WCAG contrast uses relative luminance, not perceived lightness, so this case is handled explicitly.
