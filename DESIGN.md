# vitep design notes

These design notes explain why vitep keeps its hue sort report sorted, small and free of runtime dependencies.

Covers hue sort for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Hex colors come in 3, 4, 6 and 8 digit forms, so this case is handled explicitly.
