# stop-that

A watchdog for [Claude Code](https://claude.com/claude-code) on macOS. It notices when
a process that a Claude session started is running away, burning CPU for ten minutes
or growing past 8 GB of memory. Then it **tells that session**, even if the session
is idle, so the agent that made the mess can clean it up. It also tells you.

It never kills anything itself. The agent knows whether it meant to leave that
process running; stop-that doesn't.

Every minute it also sends OpenTelemetry traces: how many sessions are running Bash
processes, and the CPU and memory of each process. Send them to Honeycomb (or any
OTLP backend) to see everything your agents have left running.

## Install

You need macOS, [uv](https://docs.astral.sh/uv/), and Claude Code at `~/.local/bin/claude`.

```sh
git clone https://github.com/jessitron/stop-that.git
cd stop-that
./install
```

`./install` creates `~/.config/stop-that/env` from [env.example](env.example), runs one
dry pass, and installs a launchd agent that runs `./run --quiet` every minute.
Re-run `./install` after you move the repo. `./uninstall` removes the agent.

### Settings

Edit `~/.config/stop-that/env`. It's read on every pass, so changes need no reinstall.

- **Telemetry** uses the standard OpenTelemetry variables, OTLP over HTTP. Point
  `OTEL_EXPORTER_OTLP_ENDPOINT` at a local collector's HTTP port, or at
  `https://api.honeycomb.io` with `OTEL_EXPORTER_OTLP_HEADERS=x-honeycomb-team=<ingest key>`.
  If no endpoint is set, no telemetry is sent. `OTEL_SERVICE_NAME` (default `stop-that`)
  becomes the Honeycomb dataset.
- **Thresholds**: `STOP_THAT_CPU_PCT` (80), `STOP_THAT_CPU_MINUTES` (10),
  `STOP_THAT_MEM_GB` (8), `STOP_THAT_RENOTIFY_MINUTES` (15).
- **Claude config dirs**: `STOP_THAT_CONFIG_DIRS`, if you run Claude with more than one
  `CLAUDE_CONFIG_DIR`. The default is `~/.claude ~/.claude-work ~/.claude-personal`;
  missing ones are skipped.

### Try it

```sh
./run --dry-run            # one pass: find runaways, but don't notify or message
./run --dry-run --console  # ...and print the spans
STOP_THAT_CPU_MINUTES=0 STOP_THAT_ONLY_SESSION=<session name> ./run   # message one session now
```

`claude agents --json` lists session names. To test end to end, ask a session to start a
background CPU burner (`while :; do :; done`), then run the last line.

## How it works

Each pass:

1. **Finds the sessions.** `claude agents --json` lists live sessions with their
   pids, once per config dir.
2. **Walks each session's process tree.** It uses `ps` for CPU and age, and `top` for
   the memory footprint. A process is a *Bash process* if a Claude Bash-tool shell
   (`zsh -c source …/shell-snapshots/…`) is between it and the session. Other
   descendants are MCP servers, hooks, and so on.
3. **Flags runaways.** A process counts as running away when it has been at or above
   the CPU threshold for the whole CPU window, or when its footprint passes the memory
   limit. Memory counts at once, because a leak can outgrow RAM in under two minutes.
   If the CPU drops below the threshold, its clock resets.
4. **Tells the session.** It logs the runaway, posts a macOS notification, and runs a
   short headless `claude -p --model haiku` in the session's config dir. That
   session uses `SendMessage`, which delivers into the target session's inbox and
   wakes it. The message names each process and asks the agent to stop it, unless it
   is meant to run, and to tell you in one line either way. A process gets this
   message at most once per renotify window.
5. **Sends one trace.** It has a `scan` span with totals, a `session` span per
   session, and a `process` span per process (pid, command line, CPU, footprint, age,
   kind, hot, runaway). If the messenger runs, its span is there too.

State, meaning when each hot process was first seen and last reported, lives in
`~/.local/state/stop-that/state.json`. Runaway reports go to `stop-that.log` beside it.

## Gotchas we learned building it

- **`ps` RSS misses compressed memory.** A leaking `node` test grew to 312 GB of
  footprint, 308 GB of it compressed. `ps` showed it small. `top -stats mem` shows
  the real footprint.
- **macOS's out-of-memory popup charges a process to the app it runs inside.** That
  leak showed up as "iTerm2: 226 GB".
- **Only a Claude session can call `SendMessage`.** There's no shell command for it,
  which is why stop-that starts a headless one. Sessions only see sessions in their
  own `CLAUDE_CONFIG_DIR`.
- **`--allowedTools` is variadic.** It eats the prompt unless `--` ends the list.
- **An agent may not be allowed to kill another session's process.** In auto mode,
  the classifier blocked one session from killing a process another session started.
  So stop-that messages the session that owns the process.
- **The Bash-process check depends on Claude Code internals.** It relies on the
  shell-snapshots path in the command line. If a grandchild's shell exits, the
  grandchild gets re-parented to launchd and drops out of view.

## Not yet

- Orphans: runaway processes whose session has exited aren't caught.
- An optional hard kill above some memory limit, for when nobody answers.
- Linux.
