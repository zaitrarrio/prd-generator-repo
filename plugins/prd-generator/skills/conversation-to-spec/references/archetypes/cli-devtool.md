# Archetype: CLI / dev tool

The hard contract is the **command surface**: what you type, what comes back, and what the exit code is. Users (and scripts, and CI) bind to that surface, so it must be designed before implementation, not discovered during it.

## Spec emphasis

Add to the universal spine:

- **Command surface** — every command/subcommand, its arguments and flags (with defaults), and what it does. A man-page-style table. Include global flags (`--json`, `--verbose`, `--quiet`, `--no-color`, `--config`).
- **I/O contract** — what each command reads (stdin? files? args?) and writes (stdout vs stderr split — data on stdout, logs on stderr), and the machine-readable output mode (`--json` shape).
- **Exit codes** — the meaning of each non-zero code. Scripts depend on these.
- **Config resolution** — precedence order (flag > env > project config > user config > default).
- **Errors** — what a good error message looks like: what failed, why, and the one next action.

The Code Style section should show one real command's help text and one real invocation+output.

## Build strategy for the agent

- **Lock the interface first.** Write the help text and the `--json` output schemas before any logic. The interface is the spec; implementation fills it in.
- **Golden-file tests.** For each command, an input → expected-output fixture. These are the regression net and double as documentation.
- **One command end to end first**, including parsing, the happy path, one error path, and its tests — then replicate the pattern.
- **Honor stream discipline from commit one**: data to stdout, diagnostics to stderr, so the tool is pipeable immediately.
- Make it scriptable before pretty: `--json` and stable exit codes before colors and spinners.

## Guardrails to write into the spec

- Never print logs/progress to stdout — it corrupts piped output. ("Always: diagnostics on stderr.")
- Every command must support `--json` (or document why it can't); never make humans parse pretty output in scripts.
- Non-zero exit on every failure path; never exit 0 on error.
- No interactive prompts when stdin isn't a TTY (CI safety); gate prompts behind a TTY check with a non-interactive flag.
- Respect `NO_COLOR` and detect non-TTY for color/spinners.
