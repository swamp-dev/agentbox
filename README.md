# Agentbox

Docker-sandboxed AI coding agent CLI with Ralph loop support.

## Features

- **Isolated Execution**: Run AI coding agents (Claude Code, Amp, Aider) in Docker containers
- **Ralph Pattern**: Iterative task completion with persistent state across iterations
- **Multi-Agent Support**: Plugin architecture for different AI agents
- **Egress control**: No network by default; `restricted` mode allows only listed endpoints

## Scope

agentbox is a sandbox runtime: it runs a coding agent in a container and runs the Ralph loop over a `prd.json`. It does not choose work, review it, open or merge pull requests, or talk to GitHub; an orchestrator outside the container does that. See [docs/scope.md](docs/scope.md) for what agentbox does and does not do, and [#30](https://github.com/swamp-dev/agentbox/issues/30) for the roadmap.

> **Status:** unattended overnight runs are not reliable yet. The fixes are tracked in the M1 milestone of [#30](https://github.com/swamp-dev/agentbox/issues/30).

## Prerequisites

- **Docker** — must be installed and running
- **Go 1.24.0+** — required to build from source
- **API keys** — see [Environment Variables](#environment-variables) for your agent

## Installation

```bash
# From source
go install github.com/swamp-dev/agentbox/cmd/agentbox@latest

# Or build locally
git clone https://github.com/swamp-dev/agentbox.git
cd agentbox
make build
```

## Quick Start

```bash
# Build Docker images (first time only)
make docker-build-full

# Initialize a project
agentbox init

# Run a single agent session
agentbox run --agent claude-cli --project . --prompt "Fix the bug in auth.ts"

# Run Ralph loop until PRD complete
agentbox ralph --agent claude-cli --max-iterations 10 --prd prd.json

# Check progress
agentbox status
agentbox status --tasks          # show individual task list
```

### MCP Integration (Claude Code)

Add to your Claude Code MCP config to use agentbox as tools:

```bash
agentbox mcp start
```

Then Claude Code can call `agentbox_ralph_start`, `agentbox_run`, etc. Use the returned `wait_command` with `Bash run_in_background` to get notified on completion without polling.

## Commands

| Command | Description |
|---------|-------------|
| `run` | Single agent session in container |
| `ralph` | Run Ralph loop until PRD complete |
| `sprint` | Deprecated ([#25](https://github.com/swamp-dev/agentbox/issues/25)): multi-sprint supervisor |
| `init` | Initialize project with templates |
| `status` | Show Ralph loop progress (`--tasks` for task list) |
| `dashboard` | Deprecated ([#25](https://github.com/swamp-dev/agentbox/issues/25)): sprint progress and metrics |
| `wait` | Block until async session completes (for automation) |
| `journal` | Deprecated ([#25](https://github.com/swamp-dev/agentbox/issues/25)): dev diary entries |
| `retro` | Deprecated ([#25](https://github.com/swamp-dev/agentbox/issues/25)): sprint retrospectives |
| `images` | Manage base Docker images |
| `mcp` | Start MCP server for Claude Code integration |
| `version` | Print version information |

See [docs/cli-reference.md](docs/cli-reference.md) for complete flag reference.

## Configuration

Create `agentbox.yaml` in your project root:

```yaml
version: "1.0"
project:
  name: "my-project"

agent:
  name: claude  # claude, claude-cli, amp, aider

docker:
  image: full   # node, python, go, rust, full
  resources:
    memory: "4g"
    cpus: "2"
  network: none  # isolated by default

ralph:
  max_iterations: 10
  prd_file: prd.json
  progress_file: progress.txt
  auto_commit: true
  quality_checks:
    - name: typecheck
      command: npm run typecheck
    - name: test
      command: npm test
  stop_signal: "<promise>COMPLETE</promise>"
```

## Ralph Pattern

> See [docs/prd-guide.md](docs/prd-guide.md) for the PRD schema reference and guide for writing effective PRDs.

The Ralph pattern enables iterative AI agent execution with memory persistence:

1. Spawn fresh container with agent
2. Load PRD, find next incomplete task
3. Run agent with task-specific prompt
4. Check for completion signal
5. Run quality checks
6. Commit changes to git
7. Update prd.json
8. Append learnings to progress.txt
9. Repeat until complete

**State persists via:**
- Git history (code changes)
- prd.json (task status)
- progress.txt (learnings)
- AGENTS.md (patterns discovered)

## Docker Images

| Image | Contents |
|-------|----------|
| `agentbox/node:20` | Node.js 20, npm, pnpm, Claude Code |
| `agentbox/python:3.12` | Python 3.12, pip, poetry, uv |
| `agentbox/go:1.24` | Go 1.24, common tools |
| `agentbox/rust:1.77` | Rust, cargo |
| `agentbox/full:latest` | All languages + all agents |

Build images locally:

```bash
make docker-build
```

## Security

The container is the security boundary: agents run with all tool permissions inside it (`claude --dangerously-skip-permissions`). What it isolates today:

- **Filesystem:** the project is mounted at `/workspace`. The host's `~/.ssh` and `~/.gitconfig` are also mounted read-only into every container; removing them is [#20](https://github.com/swamp-dev/agentbox/issues/20).
- **Network:** `none` by default. `claude-cli` switches to `restricted`, which allows only the agent's API endpoint through an egress proxy. `bridge` and `host` give full access.
- **Docker:** no access to the host's `docker.sock`.

Known gap: quality checks from `agentbox.yaml` run **on the host**, not in the container, so they execute project code the agent wrote with your user's permissions ([#14](https://github.com/swamp-dev/agentbox/issues/14)). Only run agentbox on trusted projects until it is fixed. Details: [SECURITY.md](SECURITY.md).

## Environment Variables

| Variable | Agent | Required |
|----------|-------|----------|
| `ANTHROPIC_API_KEY` | claude, aider | Yes for claude |
| `OPENAI_API_KEY` | aider | Alternative for aider |
| `AMP_API_KEY` | amp | Yes for amp |
| *(none)* | claude-cli | Uses Claude subscription auth (`~/.claude/`). Run `claude login` first. |

## Development

```bash
# Run tests
make test

# Build binary
make build

# Format code
make fmt

# Run linters
make lint
```

## Documentation

- [Scope](docs/scope.md) — What agentbox does and does not do; integration contract
- [CLI Reference](docs/cli-reference.md) — Complete flag reference for all commands
- [PRD Guide](docs/prd-guide.md) — PRD schema and guide for writing effective task definitions
- [Troubleshooting](docs/troubleshooting.md) — Solutions for common issues
- [Contributing](CONTRIBUTING.md) — Development setup and contributor guide
- [Security](SECURITY.md) — Security model and policies

## License

MIT
