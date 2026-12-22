---
name: local-scenario-testing
description: >-
  Sets up a local environment with the services needed, enumerates every scenario impacted by the code changes, tests each one locally, and documents which scenarios were covered, which were not, and the specific blocker for each. Invoke when the operator runs `/local-scenario-testing` or asks to test all impacted scenarios locally, validate changes end to end locally, or confirm no defect was introduced. Do not invoke for quick single-check runs or for changes with no behavioral impact.
---

# Local Scenario Testing Skill

Apply the global `# Context` brevity and formatting rules to this file.

Loops through scenario enumeration, local setup, testing, and recording until every impacted scenario is tested locally or has a documented blocker.

## Rules

- Do not stop while any impacted scenario can still be tested locally. Stopping is allowed only at the exit conditions below.
- Not every scenario must be covered locally. Constraints (local setup limits, missing credentials, unavailable services) are acceptable only when documented per scenario with the specific reason.
- When a scenario needs the operator's input, decision, or permission, ask for it and continue every other scenario. Do not stop while waiting.
- Do not bypass permission boundaries or run against shared or production systems without explicit approval. Apply the global shared-surface publishing rule.
- Apply the global test-planning, defect (reproduce, test, fix), terminal command logging and polling, and evidence rules throughout.

## Steps

1. Read `.claude/context/CLAUDE.md`, then `SETUP.md` and `TECHNICAL.md` for existing local run and test recipes. Reuse them. If a ticket is active, read its `ANALYSIS.md`, `PLAN.md`, and `TESTING.md`.
2. Enumerate impacted scenarios. Derive them from the diff, affected callers, integrations, configs, data paths, and flag states. Cover happy paths, failure paths, edge cases, and regressions in neighboring behavior. Record each as `S<n>: <scenario> | expected result | status | evidence`.
3. Identify the services and dependencies each scenario needs (databases, queues, downstream APIs, caches, feature flags, credentials). Set up the local environment: start real services locally when possible; use containers, local emulators, or stubs only when the real service is unavailable, and record that substitution.
4. Run the tests in parallel per `## Parallel execution`. Capture exact commands, inputs, outputs, and exit codes.
5. Update statuses: `passed`, `failed`, `not-tested`, or `blocked`. Any `failed` is a suspected defect: investigate the root cause, then follow the global defect rule.
6. Record the new gaps and findings that surfaced. Return to step 3 for every scenario still `not-tested` until an exit condition is met.
7. Persist findings per `## Record keeping`.

## Parallel execution

- Delegate each independent setup task, scenario run, and investigation to its own subagent, fork, or parallel tool call. Launch all independent tasks of a round in one batch.
- Run sequentially only when a task needs another's output, such as a service that must be up first.
- Brief each subagent as a peer: the scenarios it owns, the setup already known to work, the commands to use, and the evidence format to return (command, output, exit code). Give each one scenario or one service so scopes do not overlap.
- Keep the scenario list in the main agent only. Subagents report evidence; the main agent updates statuses.
- Treat subagent reports as unverified until spot-checked. Re-run or inspect every load-bearing result before marking a scenario `passed`.
- Avoid port, data, and resource collisions between concurrent runs.

## Record keeping

- Ticket work: write the scenario table, results, and limitations to the ticket's `TESTING.md`. Update it as checks run, including failures and blockers.
- Reusable findings (local startup steps, working commands, stubs, credentials guidance, error and fix) go to `SETUP.md` or `TECHNICAL.md` per the rules in `.claude/context/CLAUDE.md`. Refresh `last-verified` only for content re-verified.
- Do not duplicate across files; cross-link.

## Exit conditions

Stop only when both hold:

- Every impacted scenario is `passed`, or `blocked` with a specific documented reason and the exact access or step that would unblock it.
- No `failed` scenario remains unresolved.

Before exiting, ask: have I tested all impacted scenarios, and is every untested one blocked with a documented reason? If either answer is no, continue working.

## Final report

Present in direct chat:

1. Scenario table: each scenario, status, and evidence or blocker.
2. Local environment used and substitutions made.
3. Defects found and their resolution.
4. Files updated with findings.
5. Blocked scenarios with the exact input, access, or decision needed from the operator.
