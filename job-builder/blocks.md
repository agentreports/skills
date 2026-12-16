# Report blocks

A report template is a list of sections. Each section is a titled group of blocks with a layout, and the agent fills each block by its `key` every run. Read the template with `get_template` and save it whole with `update_template`.

## Pick a block

| What the person wants | Block type | Notes |
| --- | --- | --- |
| A one-line verdict | `summary` | Put it first. One or two sentences. |
| Numbers against last time or a goal | `kpi_numbers` | One entry per metric in `settings.values`, each with a source and which direction is good (see KPI numbers). |
| A trend over time | `chart` | Use when the shape matters more than the number. |
| Rows of things, such as leads or pages | `table` | Keep columns few; wide tables are hard on phones and in email. |
| Progress toward a goal | `progress_meter` | A goal and how far along it is. Use it only for a goal. |
| Things done or to do | `checklist_item` | Marks show done or not. Set it to repeat for one item per thing. |
| What it made, with links | `links_and_files` | Drafts, files, pull requests. |
| A call only the person can make | `decision` | The agent writes the options and its recommendation every run. The block sets what happens if nobody answers. |
| Context that never changes | `static_text` | Written once in the template; the agent doesn't fill it. |
| Anything else in prose | `notes` | Short paragraphs. |

## Sections

- `kind: "section"` is a group of blocks with a layout: one column, or `columns: 2` to put its blocks side by side on wide screens. Any block can sit in a two-column section, including a repeating decision block.
- Sections don't nest. To group them, use a section header.
- **Section header:** `kind: "heading"`. It has a `name` (the title), an `intro` (the description) and optional `settings.border_top` and `settings.border_bottom`. It holds no blocks and is always full width. The sections after a header group under it in the report's side nav.
- **Side-by-side rows:** `beside_previous: true` puts a section in a row beside the one above it. A section in a side-by-side row is always one column. Only a full-width section can use `columns: 2`.

## Titles and descriptions

Sections and blocks both have an optional title and description.
- **Section and section header:** `name` (the title), `show_name` (on by default), `intro` (the description) and `nav_label`, which names it in the report's nav instead of its title.
- **Block:** `name`, `show_name` (off by default) and `description`. A new block shows neither until you turn them on.
- Descriptions are Markdown: bold, italics, links and lists.

## Titles and descriptions the AI writes

A section, section header or block can have its title, its description or both written by the AI each run:

```json
"writing": {
  "title": { "ai": true, "instructions": "Name the biggest change, such as \"Revenue up 4%\"." },
  "description": { "ai": true, "instructions": "One sentence on why it moved." }
}
```

- Leave a part out to keep it fixed.
- The fixed text (`name`, `intro` or `description`) is the fallback when the AI sends nothing, so still fill it in.
- Give every AI-written part `instructions`: what to base it on and how long it is.
- Each run, `get_job` lists these parts as `you_write`, and the AI sends them in `submit_report`'s `titles`, keyed by block key or section key (`section_<position>`), such as `{"section_2": {"title": "…", "description": "…"}}`.

## KPI numbers

A `kpi_numbers` block lists its metrics in `settings.values`, one entry per metric, in order. Each entry has:
- `label`: the metric's name.
- `format`: `number`, `currency`, `percentage` or `duration`.
- `source`: `{ name, url }`, where the number comes from.
- `good`: `up`, `down` or `neither`, which direction is good.
- `context`: at most one label, for a second comparison, such as "vs. goal".
- `instructions`: how the AI fills that metric, including its timeframe.

## Repeating blocks

- Only `decision` and `checklist_item` blocks can repeat. Set `settings.repeats: true` and the agent files a list for that block each run, as many as it needs. `update_template` rejects `repeats` on any other block type.
- **Tally bar:** a repeating `checklist_item` block can set `settings.tally: true` to show a bar counting how its items are marked. A tally counts only that block's own items.

## Decisions

The agent writes each decision's options and recommendation every run. A template never fixes them; there is no options setting. The agent also picks each decision's type when it files.

Every decision is numbered in reading order, so people can answer by number by email. There's no setting for this.

A `decision` block's settings:
- `repeats: true` lets the agent file as many decisions as it needs. Use it for a "Needs you" block, so each decision gets its own card.
- `kinds` limits which types the agent may pick: `choice`, `approve`, `final_look`, `you_do_it`, `now_after`, `fyi`. Leave it off to allow any type.
- `later: true` shows a Later button, so the person can push it to a later report. It's on by default.
- `goes_ahead: true` with `goes_ahead_after: N` and `goes_ahead_unit: "days"` or `"hours"` (days by default) means the decision goes ahead if nobody answers in that time.
- `goes_with` says what happens then: `"recommended"` (the default) takes the recommendation, `"runner_up"` takes the next option, `"approve"` approves it, and `"skip"` closes it as Skipped so the agent drops it.
- `goes_ahead_rule` tells the agent, in plain words, which of the block's decisions may go ahead. The app's default is "Only for small, reversible changes: copy edits, ordering, layout fixes. Never for anything that costs money, publishes, or emails people." When filing, the agent sends `"goes_ahead": false` on any decision the rule rules out. `you_do_it` decisions never go ahead.
- Leave goes ahead off for anything risky, such as emailing customers, publishing or spending money; those wait.

## Writing each block's instructions

Each block has `instructions`: how the agent writes it each run. Keep them to one or two sentences, name the source, and say what to write when there's nothing new.
