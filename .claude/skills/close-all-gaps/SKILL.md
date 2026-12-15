---
name: close-all-gaps
description: >-
  Runs a persistent, read-only investigation loop that keeps testing, verifying, and validating until every gap,
  doubt, and unconfirmed assumption is resolved, then presents the full verified picture so the operator can make an
  informed decision. Invoke when the operator runs `/close-all-gaps` or asks to keep investigating until nothing is
  left unverified, close all gaps, leave no doubts, or gather everything needed to decide the best course of action.
  Do not invoke for quick lookups, routine edits, or tasks with no pending decision.
---

# Close All Gaps Skill

Apply the global `# Context` brevity and formatting rules to this file.

Loops through investigate, verify, and record until no open gap remains, then reports everything needed for the operator's decision.

## Rules

- Do not stop, summarize early, or ask for confirmation while an open gap can be closed with available resources. Stopping is allowed only at the exit conditions below.
- Investigation is read-only. Do not write, post, comment, deploy, mutate data, change infrastructure, or push anything to shared surfaces. Reproduction and tests run locally only. Apply the global shared-surface publishing rule.
- Apply the global blocker rule, evidence rules, and terminal command logging and polling rules throughout.

## Loop

1. Build the gap list. Enumerate every open item: unverified claim, assumption, untested behavior, unknown, conflicting evidence, missing data, and unconfirmed requirement. Record each as `G<n>: <question> | status | evidence`.
2. Discover resources. List every source reachable in this environment and use all that are relevant: local code, git history, tests, builds, local apps, CLIs, documentation, MCP servers, plugins, and skills (ticketing, wiki, logs, metrics, tracing, feature flags, cloud, databases, CI, code hosting). Do not assume a source is unavailable until you have checked the tool list or tried it.
3. Pick the strongest evidence per gap. Prefer running or reproducing over reading, reading primary sources over summaries, and fresh data over recall. Cross-check load-bearing facts with a second independent source.
4. Execute in parallel. Split independent gaps into separate tasks and run them concurrently per `## Parallel execution`. Capture exact commands, inputs, outputs, and timestamps.
5. Update the list. Mark each gap `closed` (with cited evidence), `refuted`, or `open`. Add every new gap that surfaced during the work, including side effects and adjacent risks.
6. Repeat from step 2 for open gaps until an exit condition is met. Re-verify any earlier conclusion that new evidence could invalidate.

## Parallel execution

- Parallelize as much as possible. Delegate each independent verification, research item, code read, data read, test run, and lookup to its own subagent, fork, or parallel tool call, using whatever delegation mechanism the agent has. Launch all independent tasks of a round in one batch, not one at a time.
- Run sequentially only when a task needs another task's output. Do not delegate a check that is a single quick call you can run inline.
- Brief each subagent as a peer: the gap it owns, what is already known or ruled out, the sources to use, the read-only constraint, and the evidence format to return (exact command or source, output, timestamp). Give each one gap or one source so scopes do not overlap.
- Keep the gap list in the main agent only. Subagents report evidence; the main agent updates statuses and adds new gaps they surface.
- Treat subagent reports as unverified until the evidence is checked. Re-run or spot-check every load-bearing claim directly or with a second independent source before marking a gap `closed`.
- When a round returns new gaps, launch the next batch immediately.
- When no delegation mechanism exists, run the tasks inline, batching independent tool calls in parallel where possible.

## Blocked gaps

- When a gap needs access, permission, credentials, or a decision you lack, do not stop the loop. Mark the gap `blocked`, state the exact access or approval needed and the options with tradeoffs, and continue every other gap.
- Do not bypass permission boundaries or work around access controls. Do not present an unverified cause as fact.

## Exit conditions

Stop only when one of these holds:

- Every gap is `closed` or `refuted`.
- Every remaining gap is `blocked` or cannot be verified with any available resource, and each has a stated reason and the exact steps or access that would resolve it.

Before exiting, run one final pass: re-read the gap list, confirm no gap is still `open`, and confirm no cited evidence is stale.

## Final report

Present in direct chat, never on shared surfaces:

1. Decision context: what is being decided and the options.
2. Verified findings: each with its evidence (command, source, or citation).
3. Refuted assumptions.
4. Remaining unknowns and blocked items, each using the global unvalidated-information flag phrasing.
5. Options with tradeoffs and risks, and a recommendation labeled as opinion.
6. End with one question worth considering before deciding.
