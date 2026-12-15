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
| A call only the person can make | `decision` | Options, a recommendation, and what happens if nobody answers. |
| Context that never changes | `static_text` | Written once in the template; the agent doesn't fill it. |
| Anything else in prose | `notes` | Short paragraphs. |

## Sections

- `kind: "fixed"` holds the same blocks every run. `kind: "repeating"` repeats its blocks once per thing, such as one card per decision or per page checked.
- `columns: 2` puts blocks side by side on wide screens. `beside_previous: true` places a section in the right column beside the one above it.
- Sub-sections go one level deep.

## Decisions

A `decision` block's settings:
- `later: true` lets the person push it to a later report.
- `goes_ahead: true` with `goes_ahead_after_days: N` means the agent takes its recommendation if nobody answers in N days. Leave it off for anything risky, such as emailing customers, publishing or spending money; those wait.
- Put decisions in a repeating section named for what they're about, such as "Needs you", so each gets its own card.

## Writing each block's instructions

Each block has `instructions`: how the agent writes it each run. Keep them to one or two sentences, name the source, and say what to write when there's nothing new.
