# vuqup-prerelease-sort design notes

These design notes explain why vuqup-prerelease-sort keeps its prerelease sort report sorted, small and free of runtime dependencies.

Covers prerelease sort for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Leading zeros in numeric fields are invalid, so this case is handled explicitly.
