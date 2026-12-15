# Jira Style Guide

Apply the global `# Context` brevity and formatting rules to this file.

Read before creating or editing Jira issue descriptions, Jira comments (new or updated), or drafts intended to be
posted to Jira via API or MCP tools. Applies to Jira Cloud (`*.atlassian.net`).

## Contents

- [Rule: Use the Atlassian MCP plugin for every Jira read and write](#rule-use-the-atlassian-mcp-plugin-for-every-jira-read-and-write)
- [Rule: Pass issue-edit fields as a list of key-value pairs](#rule-pass-issue-edit-fields-as-a-list-of-key-value-pairs)
- [Rule: Match the markup to the write path's content format](#rule-match-the-markup-to-the-write-paths-content-format)
- [Rule: Map every formatting need to a wiki-markup token](#rule-map-every-formatting-need-to-a-wiki-markup-token)
- [Rule: Verify the stored body after any API post or edit](#rule-verify-the-stored-body-after-any-api-post-or-edit)
- [Rule: Keep comments scoped to what the audience can act on](#rule-keep-comments-scoped-to-what-the-audience-can-act-on)
- [Rule: Use the project's QE handoff template when one exists](#rule-use-the-projects-qe-handoff-template-when-one-exists)
- [Rule: Prefer editing one canonical comment over stacking new comments](#rule-prefer-editing-one-canonical-comment-over-stacking-new-comments)
- [Rule: Never restate the requester in the comment body](#rule-never-restate-the-requester-in-the-comment-body)

### Rule: Use the Atlassian MCP plugin for every Jira read and write

Trigger: reading an issue, creating an issue, posting/editing a comment, or transitioning an issue.
Do: use the Atlassian MCP plugin.
Do: when the plugin is not installed, stop and ask the user to install it. Do not fall back.
Do: when the plugin is installed but not authenticated, stop and ask the user to authenticate, then retry.
Do not: use a general-purpose assistant or other MCP server that exposes Jira write helpers. Those tools reformat submitted markup and append an attribution footer per call.
Exception: read-only fetches through another tool are acceptable when the Atlassian plugin is unavailable and the content is only being summarized, never written back.

### Rule: Pass issue-edit fields as a list of key-value pairs

Trigger: changing an issue's description, summary, labels or any other field through the Atlassian MCP edit-issue tool (`editJiraIssue`).
Do: pass `fields` as a JSON array of `{"key": "<fieldName>", "value": <value>}` objects, for example `[{"key": "description", "value": "<full Markdown body>"}]`, and set `contentFormat: markdown` for a Markdown description.
Do: read the issue first and send the whole description with your changes merged in. The value replaces the full field; there is no append.
Do: compare the `description` in the tool's response with what you sent. The response holds the stored body after the write. Hard line breaks (two trailing spaces) may come back with four spaces; that is not a defect.
Do: when you are unsure whether a new field shape works, test it with a no-op edit first (for example `summary` set to its current value).
Do not: pass `fields` as a JSON object (`{"description": "..."}`) or as a JSON string. Both fail validation with `fields: Invalid input`.
Do not: pass a field as a top-level argument (`description`, `labels`). The tool ignores it and answers "Provide at least one field to edit".
Do not: fall back to a comment when a description edit fails. Fix the call shape, or save the draft locally and hand it to the user for a paste in the web editor.

### Rule: Match the markup to the write path's content format

Trigger: writing any text posted to a Jira Cloud comment or issue field.

Do: check whether the write tool takes a content-format parameter and match markup to it. Three paths, not interchangeable:

- Tool declares `contentFormat: markdown` — write Markdown. Suitable for ordinary comments: headings, bullets, inline code, fenced code blocks, links, bold.
- Tool declares `contentFormat: adf` — write Atlassian Document Format JSON. Use when comment needs fidelity Markdown cannot express (panels, statuses, expand blocks, language-set code blocks).
- Tool takes a raw body string with no content-format parameter — write Jira wiki markup using the token map below. Legacy REST v2 path.

Do: state the chosen format when handing a draft to a human, so the next agent doesn't send it through the wrong path.

Do not: mix two of the three in one body. Markdown on the wiki-markup path renders as a wall of raw symbols; wiki-markup on the Markdown path renders as literal `h2.` and `{{…}}` text.

Exception: if a human will paste into the Jira web editor manually, Markdown is fine regardless of path — the web editor converts paste-time Markdown locally. Label the draft "for manual paste".

### Rule: Map every formatting need to a wiki-markup token

Trigger: writing a body for the raw-body path described above, where no content format can be declared.

Do: use the exact wiki-markup tokens below. These are the tokens that render correctly through the ADF conversion the
legacy API applies.

- Heading level 2: `h2. <text>` on its own line, followed by a blank line.
- Heading level 3: `h3. <text>` on its own line, followed by a blank line.
- Inline monospace / inline code: `{{<text>}}`. Use for identifiers, field names, endpoints, HTTP headers,
  file paths, values, IDs, commit SHAs.
- Preformatted block (no syntax highlighting, preserves whitespace): open with `{noformat}` on its own line, close
  with `{noformat}` on its own line. Content goes between. Use for shell commands, curl invocations, multi-line
  request/response payloads when a language tag is not needed.
- Code block with language: `{code:<lang>}` … `{code}` (e.g. `{code:java}`, `{code:json}`, `{code:bash}`).
- Bulleted list: `* <item>` (one item per line, no blank line between items in the same list).
- Numbered list: `# <item>`.
- Bold: `*<text>*`. Do not use for whole paragraphs; reserve for short emphasis inside a line.
- Italic: `_<text>_`.
- Link with label: `[<label>|<url>]`.
- Bare link: `<url>` on its own or inline. Jira will auto-link.
- Table row: `| cell | cell |`; header row uses `|| header || header ||`.
- Horizontal rule: `----` on its own line.

Do not: mix Markdown and wiki markup in the same block. Do not wrap code in single backticks — write `{{value}}`.
Do not wrap code in triple-backtick fences — write `{noformat}` … `{noformat}`.

### Rule: Verify the stored body after any API post or edit

Trigger: after any comment or issue-field write.
Do: re-read the stored body and confirm:

- The markup rendered as structure, not as literal tokens. No leading backslashes, no literal `\{code}` or `\*`, no
  visible `h2.` or `##`.
- Section headings render as headings.
- Code blocks contain the intended lines with preserved newlines.

Do: if any token was escaped or mangled, fix it in a follow-up edit before ending the turn. Do not leave a broken
render in the ticket.

### Rule: Keep comments scoped to what the audience can act on

Trigger: writing a QE handoff, PR-status update, or any comment aimed at another team member.

Do not: reference files, paths, or artifacts only the author can access (local repo paths, private branches, personal machine paths). If a spec or design doc lives only locally, publish it first (Confluence, shared drive) and link the published version, or omit the reference.

Do: link Jira keys, PR URLs, published Confluence pages, and shared tickets by full URL or key. Prefer `[<label>|<url>]` over bare URLs when the label adds meaning.

### Rule: Use the project's QE handoff template when one exists

Trigger: writing the first "ready for QA" comment on a ticket in a project that documents a handoff template.

Do: follow the template section-for-section. If it lives in project context (`.agents/context/` or a linked runbook), read it and reproduce the required sections in wiki markup. Include:

- A short description of what changed and why.
- Risk assessment.
- Test coverage summary (unit / integration / manual).
- Recommendations to QE (segments, edge cases, reproduction hints).
- Components affected.
- Manual verification results, own section with expected vs. actual per usecase.

Do not: invent template sections not in the documented template. If no template exists, ask before improvising.

### Rule: Prefer editing one canonical comment over stacking new comments

Trigger: iterating on a status update, QE handoff, or progress note on the same ticket.

Do: update the existing comment in place when the content is the canonical version. Preserves a single source of truth per ticket and avoids scroll-fatigue for reviewers.

Do not: post a new comment for every small revision. New comments are appropriate for distinct events (PR merged, deploy started, QA blocker found), not typo fixes or formatting corrections.

### Rule: Never restate the requester in the comment body

Trigger: posting a comment through any tool that appends an attribution footer.

Do not: repeat "Requested by …" or "Posting on behalf of …" in the comment body. The tool footer identifies the requester; duplicating it clutters the comment.
