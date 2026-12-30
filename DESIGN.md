# casis design notes

These design notes explain why casis keeps its userinfo fix report sorted, small and free of runtime dependencies.

Covers userinfo fix for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes, so this case is handled explicitly.
