# qoqoz design notes

These design notes explain why qoqoz keeps its byte score report sorted, small and free of runtime dependencies.

Covers byte score for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The abbreviation m can mean metre or minute depending on context, so this case is handled explicitly.
