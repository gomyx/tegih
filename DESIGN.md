# jexeb design notes

These design notes explain why jexeb keeps its scale score report sorted, small and free of runtime dependencies.

Covers scale score for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The abbreviation m can mean metre or minute depending on context, so this case is handled explicitly.
