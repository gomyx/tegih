# wugor design notes

These design notes explain why wugor keeps its dist count report sorted, small and free of runtime dependencies.

Covers dist count for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Pre-release versions sort before the release with the same core version, so this case is handled explicitly.
