# vofos design notes

These design notes explain why vofos keeps its hostname audit report sorted, small and free of runtime dependencies.

Covers hostname audit for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The subject CN is ignored by modern clients when a SAN extension is present, so this case is handled explicitly.
