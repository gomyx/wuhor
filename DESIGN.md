# wuhor design notes

These design notes explain why wuhor keeps its css scan report sorted, small and free of runtime dependencies.

Covers css scan for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Hex colors come in 3, 4, 6 and 8 digit forms, so this case is handled explicitly.
