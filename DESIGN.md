# tuvut design notes

These design notes explain why tuvut keeps its keysize lint report sorted, small and free of runtime dependencies.

Covers keysize lint for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Wildcards cover exactly one label, not sub-subdomains, so this case is handled explicitly.
