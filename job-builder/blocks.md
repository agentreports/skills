# Report blocks

A report template is a list of sections. Each section holds blocks, and the agent fills each block by its `key` every run. Read the template with `get_template` and save it whole with `update_template`.

## Pick a block

| What the person wants | Block type | Notes |
| --- | --- | --- |
| A one-line verdict | `summary` | Put it first. One or two sentences. |
| Numbers against last time or a goal | `kpi_numbers` | Each number gets a source, a timeframe and which direction is good. |
| A trend over time | `chart` | Use when the shape matters more than the number. |
| Rows of things, such as leads or pages | `table` | Keep columns few; wide tables are hard on phones and in email. |
| Progress toward a target | `progress_meter` | A goal and how far along it is. |
| Things done or to do | `checklist_item` | One item per thing; marks show done or not. |
| What it made, with links | `links_and_files` | Drafts, files, pull requests. |
| A call only the person can make | `decision` | The agent writes the options and its recommendation every run. The block sets what happens if nobody answers. |
| Context that never changes | `static_text` | Written once in the template; the agent doesn't fill it. |
| Anything else in prose | `notes` | Short paragraphs. |

## Sections

- `kind: "fixed"` holds the same blocks every run. `kind: "repeating"` repeats its blocks once per thing, such as one card per decision or per page checked.
- Sections don't nest. To group them, use a section header.
- **Section header:** `kind: "heading"`. It has a `name` (the title), an `intro` (the description) and optional `settings.border_top` and `settings.border_bottom`. It holds no blocks and is always full width. The sections after a header group under it in the report's side nav.
- **Tally bar:** a repeating section can set `settings.tally: true` to show a bar counting how its checklist items are marked. A tally counts only its own section's items.
- **Side-by-side rows:** `beside_previous: true` puts a section in a row beside the one above it. A section in a side-by-side row is always one column. Only a full-width section can use `columns: 2`, which puts its blocks side by side on wide screens.

## Decisions

The agent writes each decision's options and recommendation every run. A template never fixes them; there is no options setting. The agent also picks each decision's type when it files.

A `decision` block's settings:
- `kinds` limits which types the agent may pick: `choice`, `approve`, `final_look`, `you_do_it`, `now_after`, `fyi`. Leave it off to allow any type.
- `later: true` shows a Later button, so the person can push it to a later report. It's on by default.
- `goes_ahead: true` with `goes_ahead_after: N` and `goes_ahead_unit: "days"` or `"hours"` (days by default) means the decision goes ahead if nobody answers in that time.
- `goes_with` says what happens then: `"recommended"` (the default) takes the recommendation, `"runner_up"` takes the next option, `"approve"` approves it, and `"skip"` closes it as Skipped so the agent drops it.
- `goes_ahead_rule` tells the agent, in plain words, which of the block's decisions may go ahead. The app's default is "Only for small, reversible changes: copy edits, ordering, layout fixes. Never for anything that costs money, publishes, or emails people." When filing, the agent sends `"goes_ahead": false` on any decision the rule rules out. `you_do_it` decisions never go ahead.
- Leave goes ahead off for anything risky, such as emailing customers, publishing or spending money; those wait.
- Put decisions in a repeating section named for what they're about, such as "Needs you", so each gets its own card.

## Writing each block's instructions

Each block has `instructions`: how the agent writes it each run. Keep them to one or two sentences, name the source, and say what to write when there's nothing new.
