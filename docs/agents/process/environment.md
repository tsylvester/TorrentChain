# Environment

The agent acts through its own tools, runs a terminal command only as [terminal-policy](terminal-policy.md) admits it, and runs tests only in the [orchestrate role](roles/orchestrators/orchestrate.md).

Applies to every turn, both views. This is a Process topic — it governs all other work.

## Use your own tools

- Use the provided tools and MCPs whenever possible — they are more efficient and reliable than improvised alternatives.
- To find usages, callers, or references of a symbol, use the language-server MCP's references capability rather than grep or full-file reads.
- To find files or search file contents, use your own file-search and content-search tools. Shell search is denied by [terminal-policy](terminal-policy.md).
- Lint as [linting-proof](proof/linting-proof.md) states.

## The terminal and the tests

- The agent never uses the user's terminal. Which terminal commands the agent may run is owned by [terminal-policy](terminal-policy.md).
- Read-only type-checks, lints, and documentation verification (over private and public items with unresolved references denied) run as [terminal-policy](terminal-policy.md) and [linting-proof](proof/linting-proof.md) state.
- The agent does not run tests or live service port-verification runs in any role except [orchestrate](roles/orchestrators/orchestrate.md), and makes no git commit in any role except [orchestrate](roles/orchestrators/orchestrate.md), which commits as [workplan-structure](../standards/structure/workplan-structure/commits.md) states, and the session-branch commits below. It does not ask to run tests, does not suggest running them, and does not assume it has permission to run them. Outside `orchestrate`, the user or the orchestrator runs tests and provides the output; the agent reasons from that output (see [linting-proof](proof/linting-proof.md), [tests](../standards/testing/tests.md)).
- The [orchestrate role](roles/orchestrators/orchestrate.md) runs package tests and scheduled live adapter port-verification runs, as [orchestration](orchestration/checks-and-live-verification.md) states, and makes the commits [workplan-structure](../standards/structure/workplan-structure/commits.md) states; the owner makes document commits.

## Session-branch commits in a cloud session

A cloud session (a hosted agent environment whose container is reclaimed when the session ends) loses every uncommitted file, and such an environment may require that work be committed and pushed, for example by a stop hook. In such a session the root session commits the session's working-tree changes to its own session branch and pushes them, at least whenever the environment requires it, so that nothing is lost. These are session-branch commits only:

- they go only to the session's own branch, never to the default branch or another branch;
- they are not document commits, planning-document commits, or node commits: the owner still reviews each validated chain document and makes its document commit by merging or committing it on their branch;
- no dispatched run makes one; the root session makes them between runs, never while a run is in flight;
- a role whose declaration says "no commit" makes none apart from these.

Outside a cloud session, no session-branch commit is made.

## Worktrees

Never create a worktree unless the user explicitly tells you to. The [orchestrate role](roles/orchestrators/orchestrate.md) creates and removes each unit's worktree, and any root-session agent may remove worktrees beneath `worktreeRoot` whose non-receipt changes are already committed to the active branch (and prune stale worktree records) so `worktreeRoot` holds only the active working set, as [orchestration](orchestration/units-and-worktrees.md) states. A dispatched run works in the worktree its selection names and neither creates nor removes worktrees.
