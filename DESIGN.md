# qizen design notes

These design notes explain why qizen keeps its bare scan report sorted, small and free of runtime dependencies.

Covers bare scan for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Local date-times carry no offset and are easy to misread as UTC, so this case is handled explicitly.
