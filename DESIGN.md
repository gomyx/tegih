# goqoz design notes

These design notes explain why goqoz keeps its wildcard count report sorted, small and free of runtime dependencies.

Covers wildcard count for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Wildcards cover exactly one label, not sub-subdomains, so this case is handled explicitly.
