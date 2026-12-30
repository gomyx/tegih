# mutet design notes

These design notes explain why mutet keeps its leading audit report sorted, small and free of runtime dependencies.

Covers leading audit for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Caret ranges treat 0.x versions differently from 1.x and above, so this case is handled explicitly.
