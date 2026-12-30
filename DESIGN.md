# qaxoj design notes

These design notes explain why qaxoj keeps its idn scan report sorted, small and free of runtime dependencies.

Covers idn scan for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized domain names are compared in punycode form, so this case is handled explicitly.
