# Agentbox Development Guide

Docker-sandboxed AI coding agent CLI written in Go. This file defines how we work on this project.

**Scope:** agentbox is a sandbox runtime. It does not choose work, review, merge or talk to GitHub; an orchestrator (orch, in swamp-dev/dotfiles) does. Read [`docs/scope.md`](docs/scope.md) before adding a feature, and don't add one that belongs to the orchestrator. Roadmap: #30.

## Quick Reference

```bash
make build          # Build binary to bin/agentbox
make test           # go test -race -v ./...
make ci             # lint + race-test + coverage ≥ 65% (mirrors hosted CI)
make test-coverage  # Coverage report → coverage.html
make lint           # golangci-lint run ./...
make fmt            # go fmt + goimports
```

CI runs: build → lint → test (with `-race`) → coverage threshold (65% floor, target 70-80%).

## Development Workflow

**See [`docs/workflow.md`](docs/workflow.md) — source of truth for the full
ticket workflow**, including the per-PR checklist, self-merge authority,
cleanup steps, and branch/commit naming conventions.

Quick reference for local CI parity (mirrors hosted CI — all must pass):

```bash
make fmt       # format check (goimports + go fmt)
make lint      # golangci-lint
make test      # go test -race ./... + coverage ≥ 65%
make build     # binary build smoke test
```

## Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/) — see CONTRIBUTING.md for the full type table. Scope is the package name (e.g., `ralph`, `supervisor`, `agent`, `store`).

Small, atomic commits that alternate test → implementation:

```
test(ralph): add failing test for empty PRD handling
feat(ralph): handle empty PRD gracefully
test(ralph): add edge case for single-task PRD
```

## Go Conventions

### Project Structure

```
cmd/agentbox/           # CLI entrypoint
internal/
  agent/                # Agent interface + implementations
  cli/                  # Cobra commands (run, ralph, sprint, init, status, images, journal, dashboard)
  config/               # Config loading (agentbox.yaml)
  container/            # Docker lifecycle
  ralph/                # Ralph loop, PRD parsing, progress
  supervisor/           # Sprint orchestration, adaptive control
  store/                # SQLite persistence
  taskdb/               # In-memory task database
  workflow/             # Git operations
  journal/              # Session journaling
  metrics/              # Token usage, budgets
  retro/                # Sprint retrospectives
  review/               # Code review gate
```

### Test Patterns

Use **table-driven tests** — this is the established pattern across the project:

```go
func TestMyFunction(t *testing.T) {
    tests := []struct {
        name    string
        input   string
        want    string
        wantErr bool
    }{
        {"valid input", "foo", "bar", false},
        {"empty input", "", "", true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := MyFunction(tt.input)
            if (err != nil) != tt.wantErr {
                t.Errorf("MyFunction(%s) error = %v, wantErr %v", tt.input, err, tt.wantErr)
            }
            if got != tt.want {
                t.Errorf("MyFunction(%s) = %v, want %v", tt.input, got, tt.want)
            }
        })
    }
}
```

Test files live alongside their source: `mypkg/thing.go` → `mypkg/thing_test.go`.

Use `t.Helper()` in test helpers so failures report the caller's line. Use `t.TempDir()` for throwaway directories. For store tests, use in-memory SQLite:

```go
func openTestStore(t *testing.T) *store.Store {
    t.Helper()
    s, err := store.Open(":memory:")
    if err != nil {
        t.Fatal(err)
    }
    t.Cleanup(func() { s.Close() })
    return s
}
```

### Interfaces for Testability

Mock at boundaries using interfaces (see `store.Store`, `AgentRunner`, `NoopAgentRunner` for dry-run/testing). Don't mock internal functions.

### Error Handling

Always check errors. `golangci-lint` enforces `errcheck`. Wrap errors with context:

```go
if err != nil {
    return fmt.Errorf("loading PRD: %w", err)
}
```

### Naming

| Type | Convention | Example |
|------|------------|---------|
| Packages | lowercase, single word | `store`, `taskdb`, `retro` |
| Exported funcs | PascalCase | `NewCollector`, `RunSprint` |
| Unexported funcs | camelCase | `importPRD`, `runReviewGate` |
| Constants | PascalCase | `StatusPending`, `MaxRetries` |
| Test funcs | `TestXxx` | `TestNewAgent`, `TestValidateConfig` |

## Bug Fix Process

1. Write a failing test that reproduces the bug
2. Document why existing tests didn't catch it (in PR description)
3. Fix the bug (minimum change)
4. Verify the test passes, run full suite

## Architecture Notes

### Ralph vs Supervisor

The supervisor layer is deprecated and will be removed in #25. Don't extend it; fix bugs only if they block a user.

- **Ralph** (`internal/ralph/`): Single-loop execution engine. Iterates over PRD tasks, runs agent in container, checks quality, commits, updates PRD.
- **Supervisor** (`internal/supervisor/`): Multi-sprint orchestrator built on top of Ralph. Adds worktrees, budgets, retrospectives, adaptive control, review gates, and PR creation.
- `RalphAgentRunner` adapts Ralph's `Loop` to the Supervisor's `AgentRunner` interface.

### Key Interfaces

- `agent.Agent` — pluggable agent implementations (Claude, Amp, Aider, Claude CLI). To add a new agent: implement the interface in `internal/agent/`, register in `New()`, add to config validation. See CONTRIBUTING.md for the full walkthrough.
- `supervisor.AgentRunner` — abstraction for running a single task iteration (`RalphAgentRunner` for real runs, `NoopAgentRunner` for dry-run/testing)
- `store.Store` — SQLite persistence for sessions, tasks, attempts, metrics

## What NOT to Do

- Don't commit directly to `main`
- Don't skip `make lint` — CI will catch it anyway
- Don't add `//nolint` without a justifying comment
- Don't mock the database in integration tests — use real SQLite
- Don't add dependencies without checking if the stdlib covers it
- Don't write tests that depend on execution order
