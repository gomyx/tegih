# kefav design notes

These design notes explain why kefav keeps its data count report sorted, small and free of runtime dependencies.

Covers data count for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized domain names are compared in punycode form, so this case is handled explicitly.
