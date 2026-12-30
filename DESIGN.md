# lidag design notes

These design notes explain why lidag keeps its centroid trace report sorted, small and free of runtime dependencies.

Covers centroid trace for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Polygons that cross the antimeridian need special handling, so this case is handled explicitly.
