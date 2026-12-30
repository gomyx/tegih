# wedum design notes

These design notes explain why wedum keeps its tilde watch report sorted, small and free of runtime dependencies.

Covers tilde watch for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Build metadata after + is ignored for precedence, so this case is handled explicitly.
