# Culprit

Culprit is a Codex plugin implemented as an MCP server for investigating regressions in a local Git repository. Its deterministic workflow is designed to reproduce a failing command, use `git bisect` to identify the first bad commit, explain the change, and propose a small fix without applying it automatically.

## Current implementation status

The deterministic core and MCP wiring are present. `reproduce_failure` runs a supplied command, and `find_regression` uses a good ref, a bad ref, and a test predicate to bisect history. The MCP server exposes the planned `explain_commit` and `propose_fix` tools, but the implementation in `src/llm.ts` is currently a stub and throws `not implemented` errors. The GPT-backed explanation and fix proposal workflow is therefore not usable in this repository snapshot.

Check [`PLAN.md`](PLAN.md) for the current milestone status. Do not treat the full LLM-assisted workflow described below as implemented until the M3 work is complete.

## How the workflow is intended to work

1. Reproduce a failure with the same command that demonstrates the bug.
2. Run the command as a predicate across the commits between a known-good ref and a known-bad ref.
3. Inspect the first bad commit and its patch alongside the failure output.
4. Generate a minimal unified diff and validate it with `git apply --check`.
5. Review and apply any proposed change yourself. Culprit does not apply fixes, commit, or push them.

The bisect step is deterministic when the predicate is reliable: it exits successfully for a good revision and nonzero for a failing revision. A flaky or environment-dependent predicate can produce an incorrect result.

## Requirements

- Bun 1.3 or later. The implementation uses Bun APIs, so Node.js alone is not a supported runtime.
- Git 2.30 or later for `git bisect`.
- An OpenAI API key with access to the configured model will be needed when the LLM tools are implemented. In this snapshot, `explain_commit` and `propose_fix` are not yet available even when a key is set.

## Install and start the MCP server

```bash
bun install
bun run src/server.ts
```

The server uses the MCP stdio transport. To register it in `~/.codex/config.toml`, use an absolute path to the checked-out repository:

```toml
[mcp_servers.culprit]
command = "bun"
args = ["run", "/absolute/path/to/openai-hackerton/src/server.ts"]
```

Start a Codex session after registering the server. For the currently implemented deterministic tools, ask Codex to reproduce a failing command or bisect between a known-good and known-bad ref. The LLM-backed explanation and fix steps will fail until M3 is implemented.

Run the project tests with:

```bash
bun test
```

## Tools

| Tool | Purpose | Status |
| --- | --- | --- |
| `reproduce_failure` | Run a command in a repository and return its exit status and output. | Implemented |
| `find_regression` | Run a test predicate with `git bisect` to find the first bad commit. | Implemented |
| `explain_commit` | Use a commit patch and failure log to generate a root-cause report. | Registered, LLM implementation pending |
| `propose_fix` | Generate a unified diff and check it with `git apply --check`. | Registered, LLM implementation pending |

## Architecture

- `src/server.ts` starts the MCP stdio server, publishes the tool schemas, validates arguments, and dispatches calls.
- `src/tools/index.ts` defines the tool contracts and handlers.
- `src/exec.ts` runs subprocesses with a timeout and captures output.
- `src/git.ts` wraps Git operations, regression bisection, commit inspection, and patch validation.
- `src/llm.ts` defines the planned structured root-cause and fix-proposal interfaces. The current implementations are unfinished stubs.

## Safety and limitations

Culprit runs commands against the repository path supplied to a tool. The reproduction command is executed through a shell, so only run commands you trust and inspect the target repository before use.

By default, bisection refuses a dirty working tree. The implementation brackets bisect with cleanup and attempts to restore the original ref in a `finally` block. Bisection has a step limit and subprocesses have timeouts. These safeguards do not replace backups or careful selection of the repository and refs.

A proposed patch is checked with `git apply --check`; this validates whether it applies, not whether it is correct or safe. The fix remains a proposal for human review. Culprit does not rewrite history, commit, or push.

## License

MIT
