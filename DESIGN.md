# betac design notes

These design notes explain why betac keeps its byte prefix scan report sorted, small and free of runtime dependencies.

Covers byte prefix scan for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely, so this case is handled explicitly.
