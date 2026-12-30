# nefon design notes

These design notes explain why nefon keeps its tzdb summary report sorted, small and free of runtime dependencies.

Covers tzdb summary for dates and durations. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The IANA time zone database changes several times a year, so this case is handled explicitly.
