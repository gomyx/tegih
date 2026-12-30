# ridom design notes

These design notes explain why ridom keeps its nan map report sorted, small and free of runtime dependencies.

Covers nan map for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Inline tables cannot span multiple lines in TOML 1.0, so this case is handled explicitly.
