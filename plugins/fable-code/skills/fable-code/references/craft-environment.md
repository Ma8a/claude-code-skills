# Craft — the development environment

Load for: getting code to build and run in a real environment; OS/shell/toolchain quirks; working inside a sandbox or permission boundary; tools (linters, security hooks, scanners, MCP connectors) that misfire or lie. Most "it works on my machine" and most stalled sessions are environment problems wearing a code problem's mask.

## Run the environment you're actually in

The thing installed is not always the thing that runs. Before trusting a command, confirm what actually resolves: which interpreter/compiler version is on PATH (not the one you installed once), which config file wins when several exist, which virtualenv/node_modules is active, which shell you're in. A surprising failure is often the wrong binary, wrong config, wrong environment — check that layer before theorizing (see `craft-debugging.md`).

## OS and shell reality

Code and commands are not portable by default — match the target:

- **Shell:** PowerShell, POSIX sh, and Bash have different syntax, quoting, and built-ins; a one-liner from one is a parse error in another. Confirm which shell runs the command.
- **Paths:** separators (`\` vs `/`), drive letters, UNC and WSL translation (`\\wsl$\...` ↔ `/mnt/c/...`) — a path that works in one context throws in the other. Prefer the target's native form; don't hardcode the one you happen to be on.
- **Line endings, case sensitivity, exec bits:** CRLF vs LF, case-insensitive vs case-sensitive filesystems, and executable permissions differ across Windows/macOS/Linux/WSL and quietly break scripts, imports, and Git.
- **Cross-boundary setups** (WSL driving Windows tools, containers mounting host dirs) multiply these — a config toggle like "run in WSL" can turn every path into a UNC error. Know which side each tool lives on.

## Work with the sandbox, not into a wall

When access is bounded (a permitted directory list, a command allowlist, a sandbox):

- **Surface the full access need once, up front.** If the task obviously spans several directories or tools, say so at the start and ask for all of it together — don't stall the run halfway through on a file-by-file permission prompt.
- **When blocked, propose the concrete unblock:** the exact directory to grant, or a copy of the needed file into an already-accessible path — not a vague "I need access."
- **Don't fabricate a workaround that hides the boundary** (writing to the wrong place silently). Name the limit and the fix.

## Tools misfire — recognize it, don't thrash

Linters, security hooks, and scanners are heuristics; they produce false positives. A classic: a rule keys on a name that a dangerous API and a harmless one share (a string/regex `.exec()` flagged as `child_process.exec()`; a variable named `password` flagged as a secret). When a tool blocks you:

- **Read what actually triggered it** — the exact rule and the exact line — before reacting.
- **If it's a genuine false positive**, correct the pattern (narrow the rule) or add a scoped, justified suppression on that line — don't blanket-disable the whole check, and don't blindly obey a wrong flag by mangling correct code.
- **If it's right**, fix the real issue. Either way the move is *understand the trigger*, not thrash between disable-everything and comply-blindly.

## External tools and MCP connectors are not oracles

A tool call returning is not the same as it succeeding — read the actual result (see `craft-review.md` on server truth). Auth tokens expire mid-session (a 401 after an hour is lifecycle, not a bug — refresh, don't panic). Connectors and SDK wrappers rename fields and reshape payloads versus the raw API, so probe the real response shape before building on it. Treat a tool's output as data to verify, not truth to assume.

## Don't yak-shave in silence

When the environment fights you — SmartScreen or Gatekeeper blocking an installer, ACL/ownership errors, a dependency upgrade cascading, a broken extension after a config change — timebox the fight. If it exceeds the box, report the blocker precisely: what failed, the exact error, what you tried, and the one or two concrete unblock paths — rather than burning the session on setup while the real task waits. Keep a way back: back up a config before editing it, so a bad toggle is one restore away.

## Checklist

- [ ] Confirmed the actual interpreter/version/config/env that runs — not the one nominally installed
- [ ] Commands and paths match the target shell and OS (separators, UNC/WSL, line endings, case)
- [ ] Full access need surfaced up front; when blocked, proposed the concrete grant/copy, no silent workaround
- [ ] Tool warnings read at the trigger; false positives narrowly corrected, real ones fixed — neither blindly obeyed nor blanket-disabled
- [ ] Tool/MCP results verified as real (auth fresh, response shape probed), not assumed
- [ ] Environment fights timeboxed and reported with the unblock path; configs backed up before edits
