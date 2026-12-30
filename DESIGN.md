# likez design notes

These design notes explain why likez keeps its octal report report sorted, small and free of runtime dependencies.

Covers octal report for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Tabs are not allowed for indentation, only spaces, so this case is handled explicitly.
