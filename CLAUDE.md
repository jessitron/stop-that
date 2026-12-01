# stop-that: agent notes

Read README.md first; it holds the design and the gotchas.

- `stop-that` is the whole program: one Python file, run by `uv` from its inline
  dependencies (PEP 723). Keep it one file.
- `./run` is the entry point for people and launchd. It sources `~/.config/stop-that/env`.
- Test with `./run --dry-run --console`. To test messaging for real, have another
  session start a CPU burner, then
  `STOP_THAT_CPU_MINUTES=0 STOP_THAT_ONLY_SESSION=<name> ./run`.
- Never kill a process from here. Telling the owning session is the design.
- Each new gotcha goes in README's Gotchas, the moment it's learned.
