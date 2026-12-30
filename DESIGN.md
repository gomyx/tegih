# zitor design notes

These design notes explain why zitor keeps its tile report report sorted, small and free of runtime dependencies.

Covers tile report for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Polygons that cross the antimeridian need special handling, so this case is handled explicitly.
