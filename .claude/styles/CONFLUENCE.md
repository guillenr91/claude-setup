# Confluence Style Guide

Apply the global `# Context` brevity and formatting rules to this file.

Use this guide when converting Markdown documentation into Confluence pages or reviewing Confluence-targeted content.

## Contents

- [Rule: Use the Atlassian MCP plugin for every Confluence read and write](#rule-use-the-atlassian-mcp-plugin-for-every-confluence-read-and-write)
- [Rule: Know the degradations a reserializing write tool causes](#rule-know-the-degradations-a-reserializing-write-tool-causes)
- [Rule: Update an existing page with one full-body structured HTML write](#rule-update-an-existing-page-with-one-full-body-structured-html-write)
- [Rule: Round-trip through the structured format, not Markdown](#rule-round-trip-through-the-structured-format-not-markdown)
- [Rule: Size the page so one full-body update fits in a single response](#rule-size-the-page-so-one-full-body-update-fits-in-a-single-response)
- [Rule: Treat the Confluence title as the document H1](#rule-treat-the-confluence-title-as-the-document-h1)
- [Rule: Promote body sections one level after removing the title](#rule-promote-body-sections-one-level-after-removing-the-title)
- [Rule: Use the native Confluence table of contents](#rule-use-the-native-confluence-table-of-contents)
- [Rule: Keep Confluence pages self-contained](#rule-keep-confluence-pages-self-contained)
- [Rule: Replace local setup assumptions with reader location](#rule-replace-local-setup-assumptions-with-reader-location)
- [Rule: Preserve linear guide flow](#rule-preserve-linear-guide-flow)
- [Rule: Explain what each step does before commands](#rule-explain-what-each-step-does-before-commands)
- [Rule: Keep configuration minimal](#rule-keep-configuration-minimal)
- [Rule: Prefer concise success signals over test transcripts](#rule-prefer-concise-success-signals-over-test-transcripts)
- [Rule: Use Confluence-friendly code blocks](#rule-use-confluence-friendly-code-blocks)
- [Rule: Prefer ADF only when the structured HTML format cannot express the content](#rule-prefer-adf-only-when-the-structured-html-format-cannot-express-the-content)
- [Rule: Use tables for compact reference data](#rule-use-tables-for-compact-reference-data)
- [Rule: Use bullets for short outcomes and records](#rule-use-bullets-for-short-outcomes-and-records)
- [Rule: Use links that survive Confluence conversion](#rule-use-links-that-survive-confluence-conversion)
- [Rule: Keep Confluence page titles concise](#rule-keep-confluence-page-titles-concise)
- [Rule: Fetch after publishing](#rule-fetch-after-publishing)

### Rule: Use the Atlassian MCP plugin for every Confluence read and write

Trigger: any Confluence page read, create, or update.
Do: use the Atlassian MCP plugin. It's the only supported path — accepts a body in a declared content format and stores it without reserializing the rest of the page.
Do: when the plugin is not installed, stop and ask the user to install it. Do not fall back.
Do: when the plugin is installed but not authenticated, stop and ask the user to authenticate, then retry.
Do not: use a general-purpose assistant or other MCP server that exposes Confluence write helpers as a convenience. Those tools reserialize the whole stored body on every call and silently degrade it, and append an attribution footer per call.
Do not: treat a partial-edit or find-and-replace helper as safer than a full-body update because it touches fewer characters. Damage is proportional to the stored body, not the edit.
Exception: read-only fetches through another tool are acceptable when the Atlassian plugin is unavailable and content is only being summarized, never written back.

### Rule: Know the degradations a reserializing write tool causes

Trigger: deciding whether a non-Atlassian tool is good enough for a small Confluence fix.
Do: assume every one of these will happen to the entire page, not just the edited region.
Do: check for all of them when a page was written by any tool other than the Atlassian plugin.

| Element | Degradation |
| --- | --- |
| Fenced or `pre` code block | Collapsed to inline monospace inside a paragraph, with padding blank lines |
| Nested list | Flattened, so child items become siblings of their parent |
| Ordered list | Renumbered from one per item, or converted to bullets |
| Attribution footer | A new footer appended per call, accumulating on every edit |

Do not: publish and hope. A degraded page needs a human to repair it in the editor, which is the cost this rule exists
to avoid.

### Rule: Update an existing page with one full-body structured HTML write

Trigger: changing text on an existing Confluence page through the Atlassian plugin.
Do: load the plugin's format guide for the update tool once per task before the first write. The tool refuses to guide you otherwise, and the guide's tool name is the page-update name, not the content-update name.
Do: read the page as structured HTML and take the snapshot token from that same read. The update needs the cloud id, the content id, the snapshot token, and a body object with a format and a value. A body without a value is rejected as blank.
Do: send the whole body in one call, copying native elements through unchanged: the TOC extension div, every media figure with its file id and collection, table column widths, and the local ids already present. Single-quoted JSON in attribute values is accepted on write. Elements added without a local id get one assigned by Confluence.
Do: diff the new version against the previous one with the plugin's version-diff tool. It shows text changes only, since it renders Markdown and cannot show macros or media, so also read the HTML back.
Do: ask the user to paste the text in the editor when two attempts have not changed the stored body.
Do not: use the partial-edit input (old and new string pairs) as the first choice. In one observed case it returned success and created a new version with no change, twice, so a success status and a higher version number do not prove an edit landed.
Do not: retry after a successful-looking call before reading the page back. A retry on a stale read can duplicate the change, and each empty save adds a version to the history.
Do not: read as Markdown to check the result. The Markdown read reports a lossy conversion and drops the TOC, media figures, and attachments, so those elements look missing when they are not.

### Rule: Round-trip through the structured format, not Markdown

Trigger: editing part of an existing Confluence page rather than authoring from scratch.
Do: fetch the page in the plugin's structured content format, edit that body, and send it back in the same format. Round-trip safe — preserves inline comments, existing local element IDs, and native elements Markdown cannot express.
Do: use the structured format when the body contains code blocks, nested lists, tables, panels, statuses, expands, layouts, task or decision lists, smart cards, media, or macros.
Do: keep whatever opaque IDs the fetched body carries. Copy them through unchanged; do not invent new ones.
Do: reserve the Markdown content format for short, structurally flat bodies with no native elements.
Do not: fetch as Markdown and write back as Markdown when the page has native elements. Conversion loses them silently, showing as formatting regression rather than an error.

### Rule: Size the page so one full-body update fits in a single response

Trigger: creating a page, or planning an update to a page whose stored body is already long.
Do: estimate the full body against the response budget before starting — the Atlassian plugin update takes the whole body, so a page that cannot be emitted in one response cannot be safely updated at all.
Do: split content across a parent page and child pages when the body won't fit. Each page stays independently updatable.
Do: prefer a table or short reference list over a long run of per-row prose and links when a section pushes the page over the limit.
Do not: start a multi-call sequence that leaves the page truncated between calls. Readers see the intermediate state.
Do not: patch the remainder with a different tool. That reintroduces the degradations above.
Exception: a first-time page create can be built up across calls — no prior good version to damage.

### Rule: Treat the Confluence title as the document H1

Trigger: publishing a Markdown document to a Confluence page.
Do: put the document title in the Confluence page title field.
Do: remove the top Markdown `# <title>` heading from the body before publishing.
Do: start the body with the short intro paragraph or overview content.
Do not: duplicate the page title as the first body heading.

### Rule: Promote body sections one level after removing the title

Trigger: the source Markdown starts with `# <title>` followed by `##` body sections.
Do: convert the body section headings to top-level Confluence body headings.
Do: use `#` headings in Markdown sent to Confluence for primary body sections.
Do not: leave every body section one level lower because the title was removed.

### Rule: Use the native Confluence table of contents

Trigger: updating an existing Confluence guide that already has a table of contents, or publishing a guide that needs a
table of contents.
Do: use the native Confluence TOC macro or element.
Do: preserve the existing TOC element when updating a page in Atlassian Document Format.
Do: place the native TOC at the top of the page before the intro paragraph when that is the existing page style.
Do: represent the TOC as an ADF extension with `extensionType: com.atlassian.confluence.macro.core`,
`extensionKey: toc`, and macro parameter `style: none` when generating ADF directly.
Do: use this reusable ADF node when a native TOC is needed:
```json
{
  "type": "extension",
  "attrs": {
    "layout": "default",
    "extensionType": "com.atlassian.confluence.macro.core",
    "extensionKey": "toc",
    "parameters": {
      "macroParams": {
        "style": {
          "value": "none"
        }
      },
      "macroMetadata": {
        "schemaVersion": {
          "value": "1"
        },
        "title": "Table of Contents"
      }
    }
  }
}
```
Do not: add a handwritten Markdown `Table of contents` heading and link list to Confluence pages.
Do not: replace a native Confluence TOC with static Markdown links when updating the full page body.
Do not: use a Markdown publish path when preserving an existing native TOC is required and the tool cannot preserve it.
Exception: when the available tooling cannot create or preserve the native TOC, omit the static TOC and state that the
native TOC must be added manually in Confluence.

### Rule: Keep Confluence pages self-contained

Trigger: converting a local Markdown guide into a shared Confluence page.
Do: include the commands, values files, YAML manifests, and configuration snippets readers need directly in the page.
Do: describe external prerequisites with stable shared links or plain process names.
Do not: reference local files, local absolute paths, home-directory paths, temp files, agent-only directories, or scratch
artifacts.
Exception: link to a shared repository file only when the target audience is expected to have access and the page does
not need to stand alone.

### Rule: Replace local setup assumptions with reader location

Trigger: a Markdown guide assumes the reader is in a local repository, terminal, control host, container, or remote
machine.
Do: state where the reader must be before each location-sensitive action.
Do: write the instruction from the reader's execution context, such as "In that SSH session, create the file" or "Run
this from the host where the CLI is configured."
Do not: rely on "working directory" or "as above" when the command runs somewhere different from the previous step.

### Rule: Preserve linear guide flow

Trigger: converting a step-by-step Markdown procedure into Confluence.
Do: write steps so each step depends on the previous step unless a branch is explicitly stated.
Do: put file examples directly in the step where the reader creates or applies them.
Do not: move required YAML, JSON, or command examples into appendices when the reader needs them to complete the step.
Do not: repeat prerequisites or working directory notes in every step when the guide is intentionally linear.

### Rule: Explain what each step does before commands

Trigger: a Confluence page is meant for readers unfamiliar with the tooling.
Do: start each procedural step with one short "What this step does" paragraph.
Do: explain the purpose of commands and configuration before showing them.
Do not: make readers infer why they are creating a file, running a command, or applying a manifest.

### Rule: Keep configuration minimal

Trigger: embedding configuration in a Confluence guide.
Do: include only properties required for the described setup to work.
Do: add a short table explaining each included property and why it is needed.
Do not: paste full generated exports, default-heavy configuration, comments from test runs, or fields that only preserve
tool-generated layout noise.
Exception: include a generated field when the target tool requires it for import, stable updates, or layout.

### Rule: Prefer concise success signals over test transcripts

Trigger: documenting verification or expected results in Confluence.
Do: list success signals the reader can check.
Do: use current-state language such as "Success signal:" and "Expected result:".
Do not: include live test dates, operator names, stack names, command logs, or "verified live setup" sections.

### Rule: Use Confluence-friendly code blocks

Trigger: including commands or configuration in a Confluence-bound Markdown body.
Do: use fenced code blocks with a language tag when the language is clear.
Do: prefer `shell` or `bash` for terminal commands, and use the actual data format for files such as `yaml` or `json`.
Do: keep copy-paste blocks free of prompts, output, secrets, and machine-specific paths.
Do not: combine command output with commands unless the output is the actual thing the reader must copy.

### Rule: Prefer ADF only when the structured HTML format cannot express the content

Trigger: updating a page that contains native Confluence elements such as a TOC macro, inline smart cards, layouts,
panels, statuses, expand blocks, or other editor-created elements.
Do: reach for the structured HTML format first. It expresses native elements through data-type attributes and is
round-trip safe, so it handles most of these pages with less machinery than ADF.
Do: use ADF when a node genuinely has no HTML representation, or when the node's parameters must be set
programmatically.
Do: fetch the existing page in Atlassian Document Format before updating, when working in ADF.
Do: preserve native extension nodes from the fetched ADF when replacing or regenerating the rest of the body.
Do: validate generated ADF as JSON before publishing.
Do: inspect key generated nodes before publishing, especially the first few nodes, code blocks, tables, and smart links.
Do: fetch the page after publishing in ADF and confirm the native elements still exist.
Do not: use storage-format XML macro markup. Use the content format the tool declares.
Do not: assume Markdown round-tripping preserves Confluence-only elements.
Do not: pass very large generated ADF bodies through a tool or prompt boundary that may truncate the content.

Reusable ADF validation snippets:

```ruby
require "json"

doc = JSON.parse(File.read("<adf-file>"))
raise "not an ADF doc" unless doc["type"] == "doc"
raise "missing content" unless doc["content"].is_a?(Array)
```

```ruby
require "json"

doc = JSON.parse(File.read("<adf-file>"))
first = doc.fetch("content").first
raise "missing native TOC" unless first.dig("attrs", "extensionKey") == "toc"
```

```ruby
require "json"

doc = JSON.parse(File.read("<adf-file>"))
code_blocks = []
walk = lambda do |node|
  if node.is_a?(Hash)
    code_blocks << node if node["type"] == "codeBlock"
    node.each_value { |value| walk.call(value) }
  elsif node.is_a?(Array)
    node.each { |value| walk.call(value) }
  end
end
walk.call(doc)
```

### Rule: Use tables for compact reference data

Trigger: explaining names, variables, properties, signals, checks, or troubleshooting mappings.
Do: use Markdown tables with short column names and concise cells.
Do: keep table rows scannable, with one concept per row.
Do not: use tables for long prose or multi-step instructions.

### Rule: Use bullets for short outcomes and records

Trigger: listing success signals, things to record, prerequisites, or expected visible outcomes.
Do: use flat bullet lists.
Do: keep each bullet as one short statement.
Do not: use nested bullets unless hierarchy is required to prevent ambiguity.

### Rule: Use links that survive Confluence conversion

Trigger: linking from a Confluence page to another shared page or external shared resource.
Do: use normal Markdown links with descriptive link text.
Do: use a Confluence smart link for internal Confluence page links when the page should render as a Confluence page
card or inline smart link.
Do: keep short internal-link bullets on one physical line before publishing when line breaks would split a sentence
around the smart link.
Do: format internal Confluence page smart links as
`<custom data-type="smartlink" data-id="id-0">https://<site>/wiki/spaces/<SPACE_KEY>/pages/<PAGE_ID></custom>`.
Do: fetch or otherwise verify links in-session before publishing when the target must be cited or trusted.
Do not: include local file links, draft-only links, or URLs that require an unauthenticated check if the page should be
usable by teammates.
Exception: internal authenticated Confluence links can be used when the page was fetched successfully through the
available Confluence tooling in the current session.

### Rule: Keep Confluence page titles concise

Trigger: creating or updating a Confluence page title.
Do: use a short, searchable title.
Do: remove redundant words that only describe the artifact type when the parent page already supplies context.
Do not: copy an overly long Markdown title into Confluence when a shorter title is clearer.

### Rule: Fetch after publishing

Trigger: creating or updating a Confluence page through tooling.
Do: fetch the page after publishing.
Do: confirm the title, parent, and key content changed as intended.
Do: verify formatting, not only content. Confirm code blocks are still block-level, nested lists still nest, ordered
lists still count, and there is exactly one attribution footer.
Do: when the page has native elements, read it back as structured HTML and confirm the TOC extension, each media figure, table column widths, and list nesting are present.
Do: fix a formatting regression in the same turn it was introduced, while the intended body is still reconstructable.
Do not: assume the Markdown converted correctly without reading the stored page back.
Do not: report the page as updated based on content alone.
