# poqin design notes

These design notes explain why poqin keeps its leading scan report sorted, small and free of runtime dependencies.

Covers leading scan for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.
