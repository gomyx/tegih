# lacoq design notes

These design notes explain why lacoq keeps its soa diff report sorted, small and free of runtime dependencies.

Covers soa diff for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Trailing dots make a name absolute; without one it may be completed with a search domain, so this case is handled explicitly.
