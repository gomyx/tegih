# wazag design notes

These design notes explain why wazag keeps its pin watch report sorted, small and free of runtime dependencies.

Covers pin watch for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A .dockerignore file controls what reaches the build context, so this case is handled explicitly.
