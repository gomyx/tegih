# hacik design notes

These design notes explain why hacik keeps its dms diff report sorted, small and free of runtime dependencies.

Covers dms diff for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Polygons that cross the antimeridian need special handling, so this case is handled explicitly.
