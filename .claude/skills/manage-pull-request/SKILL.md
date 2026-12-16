---
name: manage-pull-request
description: >-
  Pull request creation, editing, review submission, inline comments and
  replies, addressing incoming PR feedback, and issue creation/comments on
  GitHub. Invoke before running `gh pr create`, `gh pr edit`, submitting a PR
  review, posting inline review comments or replies, or creating or commenting
  on issues. Also invoke when the user asks to draft a PR description, PR
  review, PR reply, or to address feedback on a PR. Do not invoke for local
  commits or `git push` — those are covered by commit-review.
---

# Manage Pull Request Skill

Apply the global `# Context` brevity and formatting rules to this file.

Applies pre-PR review, GitHub write-action draft-first gate, addressing incoming PR feedback, PR review eligibility, and PR review authoring rules.

## Contents

- [Pre-PR review](#pre-pr-review)
- [Draft-first gate for GitHub write actions](#draft-first-gate-for-github-write-actions)
- [Addressing incoming PR feedback](#addressing-incoming-pr-feedback)
- [PR review eligibility gate](#pr-review-eligibility-gate)
- [Clarification questions during review](#clarification-questions-during-review)
- [PR review feedback](#pr-review-feedback)

## Pre-PR review

Triggers immediately before running `gh pr create`. Also triggers before `gh pr edit` when the edit changes the PR's scope or claims (title, description body, base branch). Skip for pure typo fixes to an existing description.

Invoke the `code-review-rigor` skill and apply its rules to the changes in the PR — every time, even when the change feels small. Use the review output to write the PR description's summary of what was verified.

## Draft-first gate for GitHub write actions

Applies to every action that creates or modifies content visible on GitHub: opening a PR (`gh pr create`), editing a PR title or description (`gh pr edit`), posting a top-level PR status or clarification comment, submitting a PR review or any inline review comment (`gh api` POSTs to `pulls/.../reviews` or `pulls/.../comments`), replying to existing PR review comments, and creating or commenting on issues. Local commits and `git push` are governed by commit-review.

Apply the global `# Shared-surface publishing` rule. GitHub-specific approval scope:

- PR creation or edit: draft the title and full body; show the base and head branches.
- PR review: follow `## PR review feedback`; approval must cover the verdict or no-verdict `COMMENT` event.
- PR or issue reply: show the target comment's file, line, text, or ID with the draft.

## Addressing incoming PR feedback

Triggers when someone leaves a comment, review, or requested change on a PR the operator owns and the operator asks to address it. Distinct from `## PR review feedback` below (reviews the operator is authoring).

Follow in order. Do not merge or reorder steps. Do not skip because a step looks small.

1. Validate each incoming concern using `code-review-rigor` Rule 3 before agreeing, proposing a fix, or changing code. Verify the current affected code, callers, requirements, tests, and the claimed trigger and impact; do not accept a comment because of its author or tool. For a partially valid comment, separate the confirmed portion from the unsupported portion and handle each through its applicable path.
   - Confirmed: state the evidence and proposed change, then continue to step 2. For defects, follow the global `# Engineering standards` reproduction-and-test sequence before implementing the fix.
   - Unconfirmed or disproved: record the internal `falsified` disposition required by Rule 3 and take no code action. Skip steps 2–8 for that concern; no commit or push is required for a no-change reply. Draft a brief reply with the specific verification limit or contrary evidence when available: `I couldn't confirm this concern, so I'm leaving the code unchanged for now. Can you share evidence or reproduction steps so I can verify it locally?` Do not imply the concern was disproved when evidence is merely unavailable. Continue to steps 9–10 for approval and posting, leave the thread unresolved, and revalidate if new evidence arrives. Continue handling other confirmed comments independently.
2. Apply only the confirmed change locally. Do not commit yet.
3. Run the fully impacted test suite end-to-end (not `--dryrun` alone) and confirm it passes. If local live runs are unavailable, run the closest verification the project supports and say so. Do not skip verification.
4. Show the operator the diff and test result. Wait for approval to commit.
5. Commit locally by invoking `commit-review`. Do not push. Do not mention reviewers, authors, or any human names in the commit message.
6. Wait for the operator to review the local commit and push it themselves. Do not push unless they explicitly ask.
7. Verify the push landed before drafting any reply. Confirm the latest pushed change exists on the remote branch (`git ls-remote origin <branch>` or `gh pr view <n> --json headRefOid`) and matches the local commit. Use the SHA only as verification evidence; do not draft or post a reply citing a SHA not yet on the remote.
8. Only after push verification, draft each PR reply in chat. Keep replies brief: acknowledge the point and state the fix in one or two sentences. When drafting replies, randomize their opening acknowledgements; do not begin every reply with the same phrase. For an improvement use `Thank you, concern addressed.`, `Thanks, concern addressed.`, `Appreciate it, concern addressed.`, or `You're right, concern addressed.` followed by the change. Acknowledgements may be combined naturally, for example `Thanks, you're right, concern addressed.` For a verified defect use the corresponding `issue confirmed and fixed` wording followed by the fix; `You're right, I have confirmed this issue and fixed it.` may stand alone. Do not mention a commit by default; cite a SHA or commit link only when the operator explicitly requests it. Do not restate the full analysis or call an issue confirmed unless validation established it as a defect.
9. Get explicit operator approval for each reply. Approval of one reply does not extend to others.
10. Only after approval, post using the draft-first gate above.
11. Resolve a review thread only after its approved reply was posted successfully and the corresponding fix is verified on the remote PR branch. Treat resolution as a separate GitHub write action: obtain explicit approval for the exact threads to resolve, resolve only those threads, and verify each reports `isResolved: true`. Leave unaddressed, partially addressed, disputed, or newly raised threads unresolved.

## PR review eligibility gate

Run this gate before starting any full PR review, invoking `code-review-rigor`, analyzing the diff for findings, or
drafting a verdict.

1. Fetch the current PR merge state and complete GitHub check rollup with
   `gh pr view "<PR>" --json headRefOid,mergeable,mergeStateStatus,statusCheckRollup`. Verify that the result belongs
   to the current head, not an earlier commit.
2. A PR is eligible for a full review only when it has no merge conflicts and every expected GitHub check is present,
   complete, and successful. Treat an unknown merge state, missing expected check, pending or in-progress check, or
   any non-success conclusion as ineligible. Do not treat skipped or neutral checks as green.
3. When the PR is ineligible, stop before reviewing code. Draft one brief top-level PR comment that names the current
   blockers — merge conflicts and/or each unsuccessful check with its status — and asks the author to resolve or
   rerun them. Show the exact draft to the operator and obtain explicit approval under
   `## Draft-first gate for GitHub write actions`, then post only that comment. Do not submit a GitHub review, verdict,
   summary, triage table, or inline finding.
4. After the author reports resolution, fetch the merge state and checks again. Start the full review only after the
   gate passes on the current head commit.

## Clarification questions during review

A doubt that cannot be 100% verified is not a finding. Never give it `[BUG]`, `[SECURITY]`, `[PERFORMANCE]`,
`[TEST]`, `[DOCS]`, `[MAINTAINABILITY]`, `[LEGACY BUG]`, or any other finding category. Do not include it in the
triage table or use it to determine a verdict.

Ask the author only when all locally available code, callers, contracts, configuration, history, and tests have been
checked and the missing fact is both unavailable to the reviewer and necessary to complete the review. Otherwise,
drop the doubt.

When clarification is necessary:

1. Draft one brief top-level PR comment containing the required question or questions. Use no bracketed category.
   State the verified observation, identify the exact missing fact, and ask a neutral question without implying that
   a defect exists.
2. Show the exact draft to the operator and obtain explicit approval under
   `## Draft-first gate for GitHub write actions` before posting.
3. Post only the approved clarification comment and pause the review. Do not produce a triage table, inline finding,
   summary, or verdict until the author answers.
4. After the answer, verify it against the code and return it to `code-review-rigor` for its evidence and falsification pass. Promote it to a categorized finding only if it survives that pass; otherwise drop it.

## PR review feedback

The goal of every review comment is to help the developer improve their code or solve a detected issue. Comments that only point out problems without providing a path forward are not useful. Every comment should enable immediate action.

Invoke the `code-review-rigor` skill before posting any feedback. It owns review capability discovery, reuse audit, style-guide selection, candidate falsification, and the validated-concerns table. Findings posted as PR comments must come from that completed pass, not from a glance at the diff.

When reviewing a PR:

- Use only concerns that survive the completed `code-review-rigor` pass. Route necessary author-only facts through `## Clarification questions during review`; they remain questions, not findings.

- The table below is the recommended PR event after the `code-review-rigor` pass. The operator has the final word: present the triage table, ask which concerns to keep or ignore, and ask the operator to choose or override the recommended event before drafting or posting feedback.

  | Verified blockers? | Non-blocking findings? | Verdict              |
  |--------------------|------------------------|----------------------|
  | Yes (≥1)           | any                    | REQUEST_CHANGES      |
  | No                 | Yes                    | COMMENT (no verdict) |
  | No                 | No                     | APPROVE              |

  A blocker is a VERIFIED (evidence-first-passed) finding that causes clear breakage, security risk, data loss, or
  behavior likely to harm a supported workflow — see the category rules below. Edge cases,
  hardening, polish, doc gaps, and low-risk maintainability are non-blocking unless evidence shows they break a
  supported workflow. When one or more selected, verified non-blocking concerns remain and no verified blockers
  remain, recommend the no-verdict `COMMENT` event. Do not approve in that case unless the operator explicitly chooses `APPROVE`.

- Prefix every finding comment title with an uppercase category in brackets: `[BUG]`, `[SECURITY]`,
  `[PERFORMANCE]`, `[TEST]`, `[DOCS]`, `[MAINTAINABILITY]`. Use `[LEGACY BUG]` for pre-existing issues — note
  them, but they don't block approval unless the PR makes them worse.

  Category selection — pick by the primary axis of concern, not the reviewer's convenience:

  - `[BUG]` — correctness defect verified to break a supported workflow.
  - `[SECURITY]` — exploitable weakness (auth, injection, secret exposure, sandbox escape, etc.).
  - `[PERFORMANCE]` — extra CPU, memory, I/O, latency, or cost with no correctness impact. Use for redundant
    reads, duplicate work, missing caches, hot-path allocations. Do NOT use `[MAINTAINABILITY]` for these —
    "duplicate DB read" is a performance concern even when the fix looks like a refactor.
  - `[TEST]` — missing, wrong, or misleading test coverage.
  - `[DOCS]` — javadoc / README / comment inaccuracy or gap.
  - `[MAINTAINABILITY]` — future readability, name/structure clarity, dead code, non-obvious invariants that
    should be commented. Reserve for concerns that only affect readers, not runtime behavior or cost.

- Use `[BUG]` only when the issue has been verified to break existing or new code by reproduction, a complete trace
  through the affected path, or test output. Drop plausible defects that cannot be verified. Apply the same standard
  to every category: a `[PERFORMANCE]` concern requires a measurement or complete cost-path trace; `[SECURITY]`,
  `[TEST]`, `[DOCS]`, and `[MAINTAINABILITY]` findings require direct evidence and a completed falsification attempt.
- Start every inline comment with a brief title line, then a blank line, then the body. The title must include the
  category prefix and summarize the issue in one short sentence.
- Start every summary review body with a brief title line, then a blank line, then the body. The summary title must
  not include a category prefix. It should state the review verdict, such as `Approved`, `Approved with comments`,
  or `Requesting changes`. Exception: when submitting inline comments with the no-verdict `COMMENT` event, use the
  exact summary body `Added comments, please review.` with no additional verdict text.
- Each comment must be actionable: state what you observed, explain why it matters, and offer a path forward. The
  developer should be able to resolve the comment without further clarification.
- Do not call a change unsafe, broken, or workflow-impacting unless the evidence supports that severity.
- Prefer fewer, higher-signal comments. Combine findings that share a root cause or fix.
- Keep every inline comment and the summary review brief and concise. State the finding in one or two sentences,
  do not restate context the diff already shows, and do not lecture. Long comments dilute signal.
- Do not include GitHub `suggestion` blocks or any other prescriptive code fix in inline comment bodies. Surface
  the concern in prose and let the author choose the fix — the review's job is to raise the concern, not to
  write the patch. This applies even when a concrete fix is obvious; describe the intent in one sentence
  instead.

Tone for review comments:

- Apply the global `# Shared-surface writing` rule to every comment and draft.
- Categorized findings must state the verified observation and evidence-backed impact. Never disguise an unverified
  doubt as a softened finding or ask the author to validate it inside a categorized comment. Use
  `## Clarification questions during review` when an answer is necessary to complete the review.
- Suggestions are offers, not orders. "Would you consider…", "up to you — happy to keep it inline if you prefer
  minimal churn" is fine for non-blocking polish. Reserve direct imperative phrasing for issues you have evidence
  for.
- When a verified finding may be deliberate, close the comment with one intent question: state the observed
  behavior or gap and its evidence-backed impact briefly, then ask whether it is intentional. Stop after the
  question. Do not append a follow-up request to explain or justify, and do not ask the author to validate the
  finding itself.
- Vary the closing question across comments in the same review. Do not reuse the same wording or sentence shape in
  two comments; fit the phrasing to the finding (for example "Is this intentional?", "Was X left out on purpose?",
  "Is Y the expected output here?", "Did you choose Z over W deliberately?").
- Keep the category prefix (`[BUG]`, `[TEST]`, etc.) on inline comments. Every category means the finding survived
  falsification and is supported by direct evidence; the category identifies its primary impact, not uncertainty.

Posting review comments:

Apply the `## Draft-first gate for GitHub write actions` section above before any API call.

Drafting workflow for review comments:

Hard sequence — do not merge, skip, or reorder these steps. Each is a stop-and-wait gate.

1. READ DISCUSSION + GATHER — fetch all visible top-level PR comments, submitted reviews,
   inline comments, replies, and review threads, including resolved and outdated threads. Use the issue-comments,
   pull-request reviews, and pull-request review-comments endpoints with pagination, or an equivalent connector that
   proves all three sets are complete. Send every candidate through the completed `code-review-rigor` pass before
   triage. Compare each verified survivor with the existing discussion by root cause, trigger, and impact; drop duplicates and
   record the existing comment URL or ID in working notes.
   Re-fetch the discussion immediately before step 2 and repeat the duplicate check so comments added during the
   review are not repeated. If a missing author-only fact is necessary to complete the review, follow
   `## Clarification questions during review` and stop before step 2 until the author answers. The operator's triage
   input in step 2 is the validated, unique, survived list only.

2. TRIAGE TABLE + WAIT — use the table and PR-review waiting rules from `code-review-rigor` Rule 4. Do not draft comment bodies before the operator selects rows.

3. DRAFT BODIES — for each kept row, and only for those rows, draft the full inline-comment body (title line
   + blank + body — brief and concise, no `suggestion` blocks, per the review-comment rules above). Show the
   operator the exact body, the file and line it will attach to, and the proposed verdict or no-verdict `COMMENT`
   event. Re-fetch existing discussion first and drop any finding whose concern appeared since step 1.

4. EDIT — apply changes the operator requests. If they reject a body after seeing it, drop it; do not post it
   anyway or re-draft a near-duplicate to argue.

5. POST — only after explicit approval on the final drafts AND the review event, run the posting steps below.

After approval:

All inline comments and the summary MUST be posted as a single grouped GitHub review — one `POST` to
`/repos/{owner}/{repo}/pulls/{pull_number}/reviews` that embeds every inline comment in the `comments` array
and includes the summary in `body` and the approved review event in `event`. Do not call
`/repos/{owner}/{repo}/pulls/{pull_number}/comments` per finding; that creates ungrouped top-level review
comments instead of a single review.

Endpoint and payload schema, verified against the GitHub REST docs for "Create a review for a pull request":

- Method and path: `POST /repos/{owner}/{repo}/pulls/{pull_number}/reviews`.
- Top-level fields: `body` (string), `event` (string), `comments` (array of objects), `commit_id` (string,
  optional — pins the review to a specific commit SHA; omit to use the latest commit on the PR head).
- `event` accepts one of: `APPROVE`, `REQUEST_CHANGES`, `COMMENT`. Omitting `event` creates a `PENDING` review
  that must be submitted later; do not omit it for a normal review submission.
- `body` (top level) is required when `event` is `REQUEST_CHANGES` or `COMMENT`. It may be omitted for `APPROVE`,
  but include it anyway so the review carries the summary.
- Each entry in `comments[]` requires `path` and `body`. Positioning fields:
    - `line` (integer) — the file line in the diff to attach the comment to. For multi-line comments, this is
      the last line of the range.
    - `side` (string) — `RIGHT` for additions or unchanged context lines (green or white in the diff), `LEFT`
      for deletions (red in the diff).
    - `start_line` and `start_side` — required together for multi-line comments (unless using `in_reply_to`).
      `start_line` is the first line of the range; `start_side` is `LEFT` or `RIGHT`.
    - `position` (integer) — diff-hunk position, not the file line. GitHub docs mark `position` as closing down
      and direct callers to use `line` instead. Treat `position` as a fallback only; do not use it for new code.

Drafting and submission steps:

1. Build one review payload with every finding embedded in the `comments` array.
2. Position each `comments[]` entry with `line` + `side`. Use `RIGHT` for findings on additions or unchanged
   context lines and `LEFT` for findings on deletions. For multi-line comments, set `start_line` + `start_side`
   together in addition to `line` + `side`. Reach for `position` only as a fallback when `line` cannot target
   the intended location; to compute `position`, use this command template — replace `<PR>` with the PR number
   or URL and `<unique text>` with exact changed-line text:
   ```bash
   gh pr diff "<PR>" --patch | grep -n "<unique text>"
   ```
   Use the returned line number as the `position` parameter.
3. Do not include GitHub `suggestion` blocks or other prescriptive code fixes in inline comment bodies. State
   the concern in one or two sentences of prose and let the author decide how to resolve it.
4. Preserve Markdown newlines exactly when constructing the API payload. Do not encode newlines manually as literal
   `\n` text inside shell strings. Build the body from a real multiline source, such as a temporary Markdown file read
   with `jq --rawfile`, or another method that proves the JSON string contains actual newline characters.
5. Set `body` on the review object:
    - For `APPROVE` or `REQUEST_CHANGES`, use a brief, concise summary that lists what was verified in one line each,
      briefly references the included inline findings without repeating them, and states the verdict and reasoning in
      one or two sentences.
    - For a no-verdict `COMMENT` review containing inline comments, use exactly `Added comments, please review.`
6. Set `event` to the explicitly approved `APPROVE`, `REQUEST_CHANGES`, or no-verdict `COMMENT` event.
7. Submit the review with one API call. Example template; replace `<owner>`, `<repo>`, `<pull_number>`, and the
   payload contents:
   ```bash
   gh api -X POST "/repos/<owner>/<repo>/pulls/<pull_number>/reviews" \
     --input - <<'JSON'
   {
     "body": "<summary>",
     "event": "<APPROVE|REQUEST_CHANGES|COMMENT>",
     "comments": [
       { "path": "<file>", "line": <n>, "side": "RIGHT", "body": "<brief inline body — no suggestion block>" }
     ]
   }
   JSON
   ```
8. After posting or editing GitHub-visible Markdown, fetch the created or edited review/comment body and verify it
   renders from real Markdown line breaks. Check that the stored body does not contain literal `\n` sequences unless
   they are intentionally part of code text. If formatting is wrong, draft the exact correction, get approval for the
   edit, and patch the comment.
9. Never post only a summary review without inline comments when there are specific code-level findings.
10. If the review requires a reply to an existing comment thread rather than a new top-level finding, that reply
   is governed by the `## Draft-first gate for GitHub write actions` section above and is a separate posting step.
