# mewir design notes

These design notes explain why mewir keeps its signal scan report sorted, small and free of runtime dependencies.

Covers signal scan for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly, so this case is handled explicitly.
