# Saving a job locally

Use this when Agent Reports isn't connected and the person chose to save the job as files.

While interviewing, skip the steps that need the account (`get_billing`, `search_library`, `list_starter_templates`, `list_people`, `list_ais`, `list_reference_material` and `list_repos`), and ask for people's emails instead.

Ask where to save it, then write one folder named after the job. Keep it self-contained, so it can be moved and pushed later without rework:

```
weekly-kpi-report/
  INSTRUCTIONS.md       the instructions, written as in SKILL.md › Writing the instructions
  style-guide.md        any other instruction file the instructions read along the way
  reference/            one Markdown file per reference item, starting with its name and a "When to read it:" line
  report-template.json  the report layout, in the shape update_template takes (see blocks.md)
  job.json              the title, description, schedule and people
```

`report-template.json` holds the whole template: the title pattern, `header` and `needs_you`, the email subject, preheader and `email_instructions`, then the sections in order with their blocks.

`job.json` holds the `title` and `description`; a suggested `schedule`, the object `create_job` takes without `starts_on` and `ends_on` (see SKILL.md › Timing and people), such as `{ "repeat": "weekly", "every": 1, "weekdays": ["mon", "thu"], "time": "08:00" }`; `improvements_mode` (`ask_first` or `apply`); and `recipients`, `decider` and `improvement_watchers` by email, since there's no account to look people up in yet.

End with: "This job is saved in [folder]. To run it on a schedule and get reports, connect Agent Reports (https://agentreports.io/docs/connect-your-agent) and ask me to push this job."

## Pushing a saved job later

When the person connects Agent Reports and asks you to push it:

1. Read the whole folder first.
2. `list_workspaces`, and ask which workspace if there are several.
3. `create_job` with the title, description, schedule and `improvements_mode` from `job.json`. Ask whether the schedule should start later than today or stop on an end date, and add `starts_on` or `ends_on` if so. If it fails at the job limit, follow SKILL.md › Job limit.
4. `write_file` for `INSTRUCTIONS.md` and any other instruction files. They go live when the person publishes the job.
5. `list_reference_material`; reuse matching items with `attach_reference_item`, and add the rest from `reference/` with `create_reference_item`.
6. `update_template` with `report-template.json`. It saves the draft template only. Then `set_email_template` for its email lines.
7. `list_people` to match the emails in `job.json`, then `update_job_setup` for `recipient_ids`, `decider_id` and `improvement_watcher_ids`. If someone isn't in the workspace, say who and leave them out.
8. Give them the job's link: "Review it in Agent Reports and press Publish." The job stays a draft. Don't publish or run it, even when asked.
