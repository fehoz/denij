# denij design notes

These design notes explain why denij keeps its dedup sort report sorted, small and free of runtime dependencies.

Goals: dedup sort for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Log rotation can split one event across two files, so the parser treats that case explicitly.
