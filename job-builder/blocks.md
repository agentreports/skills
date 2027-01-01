# Report blocks

A report template is a list of sections. Each section is a titled group of blocks with a layout, and the agent fills each block by its `key` every run. Above the sections, every report opens with its title, an Overview and a Needs you list, which the template sets through `header` and `needs_you` (see The report's opening). Read the template with `get_template` and save it whole with `update_template`.

## The report's opening

**Title and Overview** (`header`):
- The report title is fixed by default, from `title_pattern` (such as `{{job_name}} {{period}}`). It heads the report page, with the period in a lighter style. For a title the agent writes each run, set `header.writing.title` with instructions; `title_pattern` stays its fallback. A title the agent writes also shows in the Inbox, in search, in the browser tab and as `{{report_title}}` in the email.
- `name` heads the Overview card (Overview by default) and names it in the nav. `nav_label` names it in the nav instead, and `nav_hidden: true` leaves it out of the nav.
- `intro` is the overview, in Markdown. The agent writes it each run by default (`writing.description`); give it instructions, or leave `description` out of `writing` to keep `intro` fixed. Send `writing` back as `get_template` gave it, or the overview turns fixed.
- `web.overview: false` hides the overview on the report page; the title always shows there. `email.title` and `email.overview` set to `false` leave either out of the email.
- The headline is always written by the agent; there's no setting for it.

**Needs you** (`needs_you`): the decisions waiting on the reader, gathered from every decision block.
- `name` (Needs you by default), `intro` (its description), `nav_label` and `nav_hidden` work as on the header.
- `writing` takes a description only, for an intro the agent writes each run. The name stays fixed.
- `web: { list, status }` and `email: { list, status }` show or hide the list and the status, such as "2 need you". The status is the banner in the report's header on the web, and a line over the overview in email. All four show by default.

## The report email

Set the email's subject and preheader with `set_email_template`. They mix text and tags, such as `{{report_title}}`, `{{job_name}}`, `{{period}}`, `{{date}}`, `{{headline}}` and `{{your_status}}`; the tool's description lists them all. The subject can't use the headline or status tags (`{{headline}}`, `{{your_status}}`, `{{needs_you_count}}`, `{{status_emoji}}`, `{{item_count}}`); put those in the preheader.

- `{{ai_writes}}` marks a part the agent writes each run, such as `{{job_name}} · {{ai_writes}}`. Tell it how with `subject_instructions` or `preheader_instructions` (in the template, `email_instructions: { subject, preheader }`).
- When the agent sends nothing for it, the tag drops out with its separator (" · ", " - " or " | ").
- An empty string resets a field to its default.

## Pick a block

Before you lay out a report, read the published list of block types: https://agentreports.io/docs/build-a-report-template.md. Go through all of them for each part of the report, and pick the one whose shape fits what that part holds. The table below says when each fits.

Ask what one row of the list is. If people open it, use `links_and_files`. If it's a count toward a goal, use `progress_meter`. If it's done or not done, use `checklist_item`. Use a `table` when each row has several facts to compare.

| What the person wants | Block type | Notes |
| --- | --- | --- |
| Numbers against last time or a goal | `kpi_numbers` | One entry per metric in `settings.values`, each with a source and which direction is good (see KPI numbers). |
| A trend over time | `chart` | Use when the shape matters more than the number. |
| Rows with several facts to compare, such as leads with a source, a value and an owner | `table` | Keep columns few: a phone shows each row as a card, and email shows the first four columns. See Email and phone. |
| Progress toward one or more goals | `progress_meter` | One row per goal: `label`, `value`, `goal` and a `note`. Use it only where there's a goal to count toward. See Lists of links and goals. |
| Things done or to do | `checklist_item` | Marks show done or not. Set it to repeat for one item per thing. |
| Things to open | `links_and_files` | Pages, drafts, files, previews, pull requests. One item per link: `kind`, `label`, `url`, `title` and `note`. The kinds `preview`, `live`, `pr` and `file` have their own icons. See Lists of links and goals. |
| A call only the person can make | `decision` | The agent writes the options and its recommendation every run. The block sets what happens if nobody answers. |
| Prose: a one-line verdict, what moved and why, or context that never changes | `text` | The agent writes it each run, or it's static text you write once. Put a verdict first, in one or two sentences. Keep the rest to short paragraphs. See Text. |

## Sections

- `kind: "section"` is a group of blocks with a layout: one column, or `columns: 2` to put its blocks side by side on wide screens. Any block can sit in a two-column section, including a repeating decision block.
- Sections don't nest. To group them, use a section header.
- **Section header:** `kind: "heading"`. It has a `name` (the title), an `intro` (the description) and optional `settings.border_top` and `settings.border_bottom`. It holds no blocks and is always full width. The sections after a header group under it in the report's side nav.
- **Side-by-side rows:** `beside_previous: true` puts a section in a row beside the one above it. A section in a side-by-side row is always one column. Only a full-width section can use `columns: 2`.

## Comments on the template

People leave comments on a section or block in the report builder, often to say what they want changed. `get_template` returns them as `comments`, each with its `id`, `text`, writer (`by`), `at`, `via_agent`, which is true when an agent wrote it, and `resolved`, which says who settled it and when. They never show in a report or its email, and the agent that runs the job never gets them. They aren't the comments readers leave on a report.

- **Read every open comment before you change a template.** Skip the ones with `resolved` set. When the person asks you to "do the comments", go through them all, and ask about any that isn't clear.
- **Resolve a comment once you've done what it asks,** with `resolve_template_comments` and its id in `comment_ids`. Use `all: true` only when every one is done; `block` or `section` narrows it. `resolved: false` reopens. Leave a comment open when it still holds, such as "Leave churn out of this block."
- **Leave a comment** with `save_template_comment` and a `block` or `section` key when you need an answer from the person about that part, or did something they should know about. Keep it to a sentence or two.
- `update_template` keeps the comments you leave out of a section or block. Send `comments` only to replace its whole list, resolved ones too.
- What a run should do goes in the block's instructions, not in a comment.

## Email and phone

A block's `layout` can leave it out of the report email with `email: { hidden: true }`, or off the report page on a phone with `phone: { hidden: true }`. A section with nothing left to show there goes too, title included. Decisions always show. Set `hidden` to `false` to bring a block back.

A table fits phones and email on its own. On a phone it shows as a list: one card per row, titled by its first column, with the other filled columns as labeled values. In the report email it shows its first four columns, with a link to the full table when there are more. Put what names the row in the first column and the facts that matter most in the next three. To change either, set `table_fit` in `layout.phone` or `layout.email`:
- `list`: one card per row, with every filled column. The default on a phone.
- `columns`: only the columns named in `table_columns`, such as `email: { table_fit: "columns", table_columns: ["Page", "Visits", "Next step"] }`, with a way to open the full table. Names must match the table's column headings exactly. Without `table_columns`, the first four show. The default in email.
- `scroll`: the whole table, scrolled sideways. Phone only.

## Titles and descriptions

Sections and blocks both have an optional title and description.
- **Section and section header:** `name` (the title), `show_name` (on by default), `intro` (the description) and `nav_label`, which names it in the report's nav instead of its title. `settings.hide_from_nav: true` leaves it out of the nav.
- **Block:** `name`, `show_name` (off by default) and `description`. A new block shows neither until you turn them on.
- Descriptions are Markdown: bold, italics, links and lists.

## Titles and descriptions the agent writes

A section, section header or block can have its title, its description or both written by the agent each run. The header and Needs you take `writing` the same way (see The report's opening):

```json
"writing": {
  "title": { "ai": true, "instructions": "Name the biggest change, such as \"Revenue up 4%\"." },
  "description": { "ai": true, "instructions": "One sentence on why it moved." }
}
```

- Leave a part out to keep it fixed.
- The fixed text (`name`, `intro` or `description`) is the fallback when the agent sends nothing, so still fill it in.
- Give every part the agent writes `instructions`: what to base it on and how long it is.
- Each run, `get_job` lists these parts as `you_write`, and the agent sends them in `submit_report`'s `titles`, keyed by block key or section key (`section_<position>`), such as `{"section_2": {"title": "…", "description": "…"}}`.

## Text

The agent writes a `text` block each run, following its `instructions`, unless it's static text. Its settings, all optional:
- `static: true` makes it static text: the block shows the Markdown in `text`, the same every run. The agent doesn't fill it, so it needs no `instructions`, and the agent leaves it out of `submit_report`. Anything sent for it is ignored.
- `container`: `white` or `gray` puts the text in a box of that color. Leave it out for none.
- `collapsible: true` lets readers open and close the text. It starts open; `collapsed: true` starts it closed. `toggle_text` is the label they click, "Details…" by default. The email shows the text in full.

## KPI numbers

A `kpi_numbers` block lists its metrics in `settings.values`, one entry per metric, in order. Each entry has:
- `label`: the metric's name.
- `format`: `number`, `currency`, `percentage` or `duration`.
- `source`: `{ name, url }`, where the number comes from.
- `good`: `up`, `down` or `neither`, which direction is good.
- `context`: at most one label, for a second comparison, such as "vs. goal".
- `instructions`: how the agent fills that metric, including its timeframe.

`settings.columns` sets how many metrics sit across: 1, 2 or 3. By default it's as many as the block has, up to 3.

## Lists of links and goals

`links_and_files` and `progress_meter` blocks share two settings:
- `item_layout`: `above` (the default) shows each item's title and note over its link or bar. `beside` puts the note next to it, for short lists where a few words are enough. A link's `title` shows only with `above`.
- `item_comments`: people can comment on one link or one goal. On by default; set `false` to turn it off.

With `above`, have the block's instructions ask for a note on every item: one or two sentences on what it is and what the reader should look at. Notes take Markdown.

A comment on one item reaches the agent with its `list_item`, the item's place in the list from 1. The agent answers with `post_message`, passing the same `block` and `list_item`.

## Details

A block can carry Details: more under it that readers open, such as the rows behind a number or the steps the agent took. Set `settings.details: true` and say what goes there in `settings.details_instructions`. Decision blocks and static text don't take Details.

In the email, `layout.email.details` is `link` (the default: a link to the report) or `full` (the Details in the email itself).

## Repeating blocks

- Only `decision` and `checklist_item` blocks can repeat. Set `settings.repeats: true` and the agent files a list for that block each run, as many as it needs. `update_template` rejects `repeats` on any other block type.
- **Tally bar:** a repeating `checklist_item` block can set `settings.tally: true` to show a bar counting how its items are marked. A tally counts only that block's own items.

## Decisions

The agent writes each decision's options and recommendation every run. A template never fixes them; there is no options setting. The agent also picks each decision's type when it files.

Every decision is numbered in reading order, so people can answer by number by email. There's no setting for this.

When a decision is about something to look at, such as a page or a draft, have the block's instructions say to send it in the decision's `links`, each with a `kind`, `label` and `url`. Readers see them as link buttons, without opening the decision.

A `decision` block's settings:
- `repeats: true` lets the agent file as many decisions as it needs. Use it for a "Needs you" block, so each decision gets its own card.
- `kinds` limits which types the agent may pick: `choice`, `approve`, `final_look`, `you_do_it`, `now_after`, `fyi`. Leave it off to allow any type.
- `later` is Allow pushing: readers can push a decision to a later month. It's on by default; `false` turns it off.
- `goes_ahead: true` with `goes_ahead_after: N` and `goes_ahead_unit: "days"` or `"hours"` (days by default) means the decision goes ahead if nobody answers in that time.
- `goes_with` says what happens then: `"recommended"` (the default) takes the recommendation, `"runner_up"` takes the next option, `"approve"` approves it, and `"skip"` closes it as Skipped so the agent drops it.
- `goes_ahead_rule` tells the agent, in plain words, which of the block's decisions may go ahead. The app's default is "Only for small, reversible changes: copy edits, ordering, layout fixes. Never for anything that costs money, publishes, or emails people." When filing, the agent sends `"goes_ahead": false` on any decision the rule rules out. `you_do_it` decisions never go ahead.
- Leave goes ahead off for anything risky, such as emailing customers, publishing or spending money; those wait.
- `web_statuses`, on a repeating block, picks which statuses its list shows by default on the report page: `needs_you`, `with_agent`, `fyi`, `done`, `closed`. All by default, and Needs you always shows. Readers can still change the filter.
- `email_statuses` picks which of the block's decisions the report email lists, from the same statuses. All but `closed` by default. Needs you decisions are always emailed, and the answers email lists every answered decision whatever this says.

## Writing each block's instructions

Each block has `instructions`: how the agent writes it each run. Keep them to one or two sentences, name the source, and say what to write when there's nothing new.
