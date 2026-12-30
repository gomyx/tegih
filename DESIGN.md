# zacus design notes

These design notes explain why zacus keeps its glue count report sorted, small and free of runtime dependencies.

Covers glue count for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A CNAME cannot coexist with other records at the same name, so this case is handled explicitly.
