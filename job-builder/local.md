# Saving a job locally

Use this when Agent Reports isn't connected and the person wants the job saved as files.

Ask where to save it, then write one folder named after the job:

```
weekly-kpi-report/
  SKILL.md        the instructions, written as in SKILL.md › Writing the instructions
  reference/      one Markdown file per reference item, each starting with a "When to read it:" line
  report.md       the sections in order, each with its kind, name, intro, nav_label, writing and layout, and its blocks: type, key, name, description, writing, instructions and settings
  schedule.md     the days and time, the time zone, who gets the report and who decides
```

Keep `report.md` in the same shape as an Agent Reports template (see `blocks.md`), so it can be pushed later without rework.

End with: "To run this on a schedule and get reports, connect Agent Reports and ask me to push this job."

## Pushing a saved job later

When the person connects Agent Reports and asks you to push it:

1. `list_workspaces`, and ask which workspace if there are several.
2. `create_job` with the title and the setup from `schedule.md`.
3. `write_file` for `SKILL.md` and any other instruction files.
4. `list_reference_material`; reuse matching items with `attach_reference_item`, and add the rest with `create_reference_item`.
5. `get_template`, then `update_template` with the sections from `report.md`.
6. Give them the link and ask them to review it and press Publish.
