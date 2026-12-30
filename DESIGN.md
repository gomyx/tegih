# namib design notes

These design notes explain why namib keeps its expiry report report sorted, small and free of runtime dependencies.

Covers expiry report for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Public certificate lifetimes are capped and keep getting shorter, so this case is handled explicitly.
