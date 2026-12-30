# niluh design notes

These design notes explain why niluh keeps its expose guard report sorted, small and free of runtime dependencies.

Covers expose guard for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Build arguments declared before FROM are only visible to FROM lines, so this case is handled explicitly.
