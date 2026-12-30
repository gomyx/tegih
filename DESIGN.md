# nipiq design notes

These design notes explain why nipiq keeps its base audit report sorted, small and free of runtime dependencies.

Covers base audit for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized domain names are compared in punycode form, so this case is handled explicitly.
