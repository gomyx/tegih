# cimig design notes

These design notes explain why cimig keeps its route guard report sorted, small and free of runtime dependencies.

Covers route guard for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Polygons that cross the antimeridian need special handling, so this case is handled explicitly.
