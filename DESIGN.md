# rucij design notes

These design notes explain why rucij keeps its scheme audit report sorted, small and free of runtime dependencies.

Covers scheme audit for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The WHATWG URL standard and RFC 3986 parse some inputs differently, so this case is handled explicitly.
