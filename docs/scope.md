# Scope

What agentbox does, what it does not do, and how it works with an
orchestrator. Direction and roadmap: [#30](https://github.com/swamp-dev/agentbox/issues/30).

agentbox is a **sandbox runtime** for coding agents. It runs an agent inside
a Docker container, controls what the container can reach, and runs the
Ralph loop over a `prd.json`. Deciding what to work on, reviewing the
result and merging it belong to an orchestrator outside the container. For
the author's setup that orchestrator is **orch** (`.claude/tools/orch` and
the `/orchestrate` skill in [swamp-dev/dotfiles](https://github.com/swamp-dev/dotfiles)).

## What agentbox does

| Job | Where |
|---|---|
| Run an agent in a container, one container per iteration | `internal/container`, `agentbox run` |
| Restrict network egress to an allowlist | `internal/proxy`, `network: restricted` |
| Pass the agent's credentials into the container | `internal/agent`, `internal/container` |
| Run the Ralph loop: pick the next PRD task, run the agent, run quality checks, commit, record progress | `internal/ralph`, `agentbox ralph` |
| Report run status to a caller | `agentbox status`, `agentbox wait`, the MCP server |
| Provide base images per language | `images/` |

Planned under the M1 milestone (see #30): hardened container defaults, a
root setup phase, cache volumes, per-iteration timeouts, retries, token auth
and cost limits.

## What agentbox does not do

| Job | Who does it instead |
|---|---|
| Choose, order and split tickets | The orchestrator (orch: `/orchestrate` triage) |
| Answer an agent's design questions | The orchestrator's decider, or the user |
| Run parallel workers and avoid file overlap | The orchestrator (`orch spawn`) |
| Code review | Host-side reviewers (`code-reviewer`, recorded by `review-record`) |
| QA evidence that a merge relies on | Host-side `qa-run` on the exact commit |
| Open, merge or close pull requests and issues | The orchestrator and the user (`/finish-ticket`, `ship-guard`) |
| Talk to GitHub | The orchestrator; agentbox reads local files only |
| Deploy, restart services, touch the host outside the project | The user |

The checks a merge relies on run on the host, outside the container, so the
agent that writes the code never approves its own work. agentbox's own
quality checks are a fast inner loop for the agent, not merge evidence.

### Deprecated: the supervisor layer

`agentbox sprint`, `dashboard`, `journal` and `retro`, and the MCP tools
`agentbox_sprint_start`, `agentbox_sprint_status` and `agentbox_journal`,
belong to a supervisor that duplicated the orchestrator's job (sprints,
adaptive agent switching, review gate, retrospectives, PR creation). They
still exist but are deprecated and will be removed in
[#25](https://github.com/swamp-dev/agentbox/issues/25). Don't build on
them.

## Run modes

**Worker in a container (live repositories).** The orchestrator starts an
interactive agent session inside agentbox, one per ticket. The agent works
the ticket as it would on the host; the orchestrator reviews, gates and
merges from outside. Planned: [#29](https://github.com/swamp-dev/agentbox/issues/29)
(run profile) and swamp-dev/dotfiles#266 (`orch spawn --box`), after the
spike swamp-dev/dotfiles#265.

**Ralph loop (greenfield).** agentbox works through a `prd.json`
unattended, one task per iteration, and leaves a branch of commits. The
orchestrator starts the run, answers questions, and takes the branch through
its normal review and merge path. Planned: [#27](https://github.com/swamp-dev/agentbox/issues/27)
(status contract and questions), [#28](https://github.com/swamp-dev/agentbox/issues/28)
(`prd.json` from issue acceptance criteria) and swamp-dev/dotfiles#267.

## Integration contract

The interface between agentbox and an orchestrator. Items marked *planned*
don't exist yet.

- **Input:** a project directory (or worktree), `agentbox.yaml`, and for
  Ralph runs a `prd.json` ([PRD guide](prd-guide.md)).
- **Output:** git commits on the checked-out branch, `prd.json` task
  statuses, and `progress.txt`. agentbox never pushes.
- **Status:** `agentbox status --json` today; a versioned schema with
  per-task attempts and blocked questions is *planned* in #27.
- **Questions:** *planned* in #27. The agent writes `QUESTION: <text>`, the
  task is blocked, and `agentbox answer` feeds the reply into the next
  attempt.
- **Completion:** `agentbox wait` blocks until a session ends.
