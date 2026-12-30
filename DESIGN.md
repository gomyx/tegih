# lozun design notes

These design notes explain why lozun keeps its san guard report sorted, small and free of runtime dependencies.

Covers san guard for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Public certificate lifetimes are capped and keep getting shorter, so this case is handled explicitly.
