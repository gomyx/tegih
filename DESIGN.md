# varaf design notes

These design notes explain why varaf keeps its business lint report sorted, small and free of runtime dependencies.

Covers business lint for dates and durations. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The IANA time zone database changes several times a year, so this case is handled explicitly.
