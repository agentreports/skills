# Bringing in skills they already have

Use this when the person wants to turn agent skills or prompts they already use into jobs, instead of building one new job. You find their skills, they pick which to bring in, and you create one draft job per pick in a single import. They review the drafts together on the Imported jobs page and publish there. You never publish or run them.

Keep it fast: they already wrote the process once. Infer everything you can from each skill, and ask only what you can't work out.

## 1 · Start the import

If the prompt they pasted gives an `import_id`, use it and the review link it ends with. Otherwise call `start_import` with the workspace, which returns both (`import_id` and `url`). Keep the `import_id` for every `create_job` below, and the link for the end.

## 2 · Find their skills

Look where you can actually reach, then say in one line where you looked and ask: "Anywhere else I should look?"

- **Coding agent** (Claude Code, Codex, Amp and similar, with a file system): read `~/.claude/skills/`, `~/.agents/skills/`, `~/.config/agents/skills/`, the open repo's `.agents/skills/` and `.claude/skills/`, and installed plugins' skill folders (such as `~/.claude/plugins/`). A skill is a folder with a `SKILL.md` or `INSTRUCTIONS.md`; also note prompt files they point you to.
- **Chat app** (Claude, ChatGPT and similar): call `list_repos` and browse connected GitHub repos for `SKILL.md` or `INSTRUCTIONS.md` folders, such as under `skills/` or `.agents/skills/`. Also ask them to paste a prompt or upload skill files.

## 3 · Let them pick

Show one numbered list of everything you found. For each, give its name, one line on what it does, and whether it looks like a **recurring job** (something that runs on a schedule and reports, such as a weekly SEO check) or **just a tool** (something used inside other work, such as a formatting helper). Put the recurring ones first. Ask them to pick several at once, by number.

Skip this job builder skill and Agent Reports' own skills; they aren't jobs. When a tool holds knowledge jobs need, such as a tone-of-voice guide, offer to bring it in as reference material instead (SKILL.md › Reference material).

## 4 · Check their plan

Call `get_billing` before you create anything. Drafts in an import don't count toward the plan, but each one counts once published, so compare the picks with the room left (`limits.jobs` minus `usage.jobs`; an `unlimited` account has no cap). When the picks don't all fit, tell them how many fit and offer:

- **Bring in only what fits** now, and the rest later.
- **Upgrade.** An Owner upgrades at the `billing_url` from `get_billing`. An Editor can't change the plan; offer to ask the Owner with `ask_owner_to_upgrade` (`limit: "jobs"`), and call it only after they say yes.
- **A custom job:** the Agent Reports team builds the jobs with them. Call `get_custom_job_link` with a `description` that lists the picked skills and what each is for, and the `size` that covers them, and share the link. Only the Owner can buy one.

You can still create drafts beyond the room left; the review page marks them "Won't fit".

## 5 · Fill the gaps, one skill at a time

For each pick, read the whole skill first, then work out:

- **Title** and a one-line description.
- **Instructions.** When the skill lives in a GitHub repo, `link_repo` the job to its folder so it stays in sync. Otherwise write its files with `write_file`, naming the core file `INSTRUCTIONS.md` as in SKILL.md › Writing the instructions. Copy every other file in the skill's folder too, such as `templates/` and `examples/`, however long: the instructions read them at run time, so a job without them runs wrong.
- **Schedule,** from what the skill says or implies, such as "every Monday". Jobs run on a schedule, not on events, so for a skill started by an event ("when a new client signs") pick a schedule that checks for new events often enough, such as weekdays at 9:00, or `on_demand` when it only runs when asked. See SKILL.md › Timing and people for the `schedule` object.
- **Agent:** call `list_ais` once. With one agent, use it. With several, ask once which runs these jobs. With none, leave it out; the review page asks them to connect one before publishing.
- **Where it runs:** with more than one workspace, ask once which workspaces these jobs run in, and pass `runs_in` to `create_job`. Ask about a single pick only when the skill clearly belongs to one product or client.
- **People:** call `list_people` once. With one person in the account, the report goes to them and there's no decider; don't ask. With two or more, ask who gets each report and who decides, in each workspace it runs in.
- **Report template:** what the skill produces maps to sections and blocks. Start from `list_starter_templates` when one fits, and see `blocks.md`. A template you designed from the skill's output, rather than one it spells out, counts as guessed.

When the skill states or clearly implies an answer, use it. When it implies one only loosely, make the pick yourself and flag it. When it gives no hint at all, ask one short question, such as "How often should the SEO audit run?" Flag what you inferred in `guessed` on `create_job` or `update_job_setup`: `instructions`, `agent`, `schedule`, `recipients`, `decider` or `report_template`. The review page flags those in amber so they check them. A choice with only one option, such as the account's only agent or only person, isn't a guess.

When a skill is messy, very large, or needs tools you can't reach, or they say they have no time, offer a custom job for it with `get_custom_job_link` instead of guessing.

## 6 · Create the drafts in one batch

Create all the picks one after another, each with `create_job` and the same `import_id`, then its instructions, template, email lines (`set_email_template`) and setup, as in SKILL.md › Draft and hand back. Write the instructions as the skill has them; don't adapt them yet. Don't stop to show each one or ask for a round of changes; the review page is where they check them. Leave improvements and reference material at their defaults unless a skill clearly needs reference material.

## 7 · Adapt each draft for Agent Reports

Go through `adapt.md` for each draft: its change types, known groups, catch-all and the rubric. File every clash with `suggest_import_change` on that draft, one clash per change, each with a type, a reason, `still_says` and the file's edits. The person reviews them on the Imported jobs page, approves or rejects each, approves them all, or keeps the skill as is.

## 8 · Hand back

End with a short summary: each draft's name, its schedule, what you guessed, and how many changes you suggested for it. Then the Imported jobs page link: "Review them there. Publish the ones you're happy with, or edit any first." Don't publish or run them, even when asked; publishing is theirs to do in the app.
