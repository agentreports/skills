# Saving a job locally

Use this when Agent Reports isn't connected and the person chose to save the job as files.

While interviewing, skip the steps that need the account (`get_billing`, `search_library`, `list_starter_templates`, `list_people`, `list_agents`, `list_knowledge` and `list_repos`), and ask for people's emails instead.

Ask where to save it, then write one folder named after the job. Keep it self-contained, so it can be moved and pushed later without rework:

```
weekly-kpi-report/
  INSTRUCTIONS.md       the instructions, written as in SKILL.md › Writing the instructions
  style-guide.md        any other instruction file the instructions read along the way
  knowledge/            one Markdown file per knowledge item, starting with its name and a "When to read it:" line
  report-template.json  the report layout, in the shape update_template takes (see blocks.md)
  job.json              the title, description, schedule and people
```

`report-template.json` holds the whole template: the title pattern, `header` and `needs_you`, the email subject, preheader and `email_instructions`, then the sections in order with their blocks.

`job.json` holds the `title` and `description`; a suggested `schedule`, the object `create_job` takes without `time_zone`, `starts_on`, `ends_on` and `after_jobs` (see SKILL.md › Timing and people), such as `{ "repeat": "weekly", "every": 1, "weekdays": ["mon", "thu"], "time": "08:00" }`; `suggestions_mode` (`ask_first` or `apply`); and `recipients`, `decider` and `suggestion_watchers` by email, since there's no account to look people up in yet.

End with: "This job is saved in [folder]. To run it on a schedule and get reports, connect Agent Reports (https://agentreports.io/docs/connect-your-agent) and ask me to push this job."

## Pushing a saved job later

When the person connects Agent Reports and asks you to push it:

1. Read the whole folder first.
2. `list_workspaces`, and ask which workspace if there are several.
3. `create_job` with the title, description, schedule and `suggestions_mode` from `job.json`. Ask whether the schedule should start later than today or stop on an end date, and add `starts_on` or `ends_on` if so.
4. `write_file` for `INSTRUCTIONS.md` and any other instruction files. Each save counts from the job's next run, and the job doesn't run until the person activates it.
5. `list_knowledge`; reuse matching items with `attach_knowledge_item`, and add the rest from `knowledge/` with `create_knowledge_item`.
6. `update_template` with `report-template.json`. Then `set_email_template` for its email lines.
7. `list_people` to match the emails in `job.json`, then `update_job_setup` for `recipient_ids`, `decider_id` and `suggestion_watcher_ids`. If someone isn't in the workspace, say who and leave them out.
8. Give them the job's link: "Review it in Agent Reports and turn it on." The job stays inactive until then. Don't activate or run it on your own. When they ask you to, tell them when it will run and who gets its reports, then call `activate_job`.
