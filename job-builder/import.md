# Bringing in skills they already have

Use this when the person wants to turn agent skills or prompts they already use into jobs, instead of building one new job. You find their skills, they pick which to bring in, and you create one inactive job per pick in a single import. They go through your suggestions and activate the jobs from the Jobs page, which shows what's left of the import. Never activate or run them on your own.

Keep it fast: they already wrote the process once. Infer everything you can from each skill, and ask only what you can't work out.

## 1 · Start the import

If the prompt they pasted gives an `import_id`, use it and the review link it ends with. Otherwise call `start_import`, which returns both (`import_id` and `url`, the import's page, where they review your suggestions and activate the jobs). An import belongs to the account, so don't ask for a workspace here. If they belong to several accounts, pass the `account_id` they mean. Keep the `import_id` for every `create_job` below, and the link for the end.

## 2 · Find their skills

Look where you can actually reach, then say in one line where you looked and ask: "Anywhere else I should look?"

- **Coding agent** (Claude Code, Codex, Amp and similar, with a file system): read `~/.claude/skills/`, `~/.agents/skills/`, `~/.config/agents/skills/`, the open repo's `.agents/skills/` and `.claude/skills/`, and installed plugins' skill folders (such as `~/.claude/plugins/`). A skill is a folder with a `SKILL.md` or `INSTRUCTIONS.md`; also note prompt files they point you to. When a skill folder is inside a clone of a GitHub repo, note the repo (`git remote get-url origin`) and the folder's path in it.
- **Chat app** (Claude, ChatGPT and similar): ask them to paste a prompt or upload skill files, besides the repos below.
- **GitHub repos, from any agent:** call `list_repos` and browse the connected repos for `SKILL.md` or `INSTRUCTIONS.md` folders, such as under `skills/` or `.agents/skills/`. If you know of a repo that holds their skills and isn't listed, name it and say the Owner can connect it in Account › Integrations.

When the same skill is on their computer and in a connected repo, list it once, as the one in the repo.

## 3 · Let them pick

Show one numbered list of everything you found. For each, give its name, exactly where it lives (such as `northpeak/ops › skills/seo-check` or `~/.claude/skills/seo-check`), one line on what it does, and whether it looks like a **recurring job** (something that runs on a schedule and reports, such as a weekly SEO check) or **just a tool** (something used inside other work, such as a formatting helper). Put the recurring ones first. Ask them to pick several at once, by number.

Skip this job builder skill and Agent Reports' own skills; they aren't jobs. When a tool holds knowledge jobs need, such as a tone-of-voice guide, offer to bring it in as knowledge instead (SKILL.md › Knowledge).

For the picks that live in a connected repo, ask once whether to **keep them in GitHub** (recommended) or **copy them into Agent Reports**. Kept there, each run reads the skill's folder fresh, and changes to it are made in the repo. Copied, the job has its own files and the original isn't changed. A skill that's only on their computer can only be copied. Knowledge works the same way, and can also be a single file.

**Where each one runs.** Only when the account has more than one workspace, ask one question that covers all the picks, with an answer you recommend for each, such as:

> Where should these run? I'd suggest:
> 1. SEO check: Northpeak, Ridgeline and Summit Labs
> 2. Investor update: Northpeak
> 3. Tone of voice (knowledge): shared with all workspaces
>
> OK as is, or what should change?

Base each suggestion on what the skill says: a product or client it names, else the workspace they said they're in. The first workspace listed for a job is its default. Suggest all workspaces for knowledge unless it's about one product or client.

## 4 · Check their plan

Call `get_billing` before you create anything. Inactive jobs never count toward the plan. A job counts once it's active, so compare the picks with the room left (`limits.jobs` minus `usage.jobs`; an `unlimited` account has no cap). When the picks don't all fit, tell them how many fit and offer:

- **Bring in only what fits** now, and the rest later.
- **Upgrade.** An Owner upgrades in the app, at the `billing_url` from `get_billing`. An Editor can't change the plan; offer to ask the Owner with `ask_owner_to_upgrade` (`limit: "jobs"`), and call it only after they say yes. To talk about plans for running more jobs or bringing their team, they can contact the Agent Reports team: https://agentreports.io/contact
- **A custom job:** the Agent Reports team builds the jobs with them (https://agentreports.io/custom-jobs). They contact the team about pricing and next steps: https://agentreports.io/contact. Offer to write a short description that lists the picked skills and what each is for, for them to paste into the message.

You can still create jobs beyond the room left. They stay inactive until there's room to activate them.

## 5 · Fill the gaps, one skill at a time

With more than five picks, take them five at a time: read, create and adapt five (steps 5 to 7), say how many are left, then read the next five. Their files are too much to hold at once. If one skill can't be read, carry on with the others and name it in the hand back.

For each pick, read the whole skill first, then work out:

- **Title** and a one-line description.
- **Instructions.** To keep a skill in GitHub, `link_repo` the job to that skill's own folder, never the whole repo. To copy it, pass where it came from as `source` on `create_job`, then write its files with `write_file`, naming the core file `INSTRUCTIONS.md` as in SKILL.md › Writing the instructions. Copy every other file in the skill's folder too, such as `templates/` and `examples/`, however long: the instructions read them at run time, so a job without them runs wrong.
- **Schedule,** from what the skill says or implies, such as "every Monday". Jobs run on a schedule, not on events, so for a skill started by an event ("when a new client signs") pick a schedule that checks for new events often enough, such as weekdays at 9:00, or `on_demand` when it only runs when asked. In several workspaces, the schedule you pass goes to the default one and the others copy it. See SKILL.md › Timing and people for the `schedule` object.
- **Agent:** in several workspaces, leave `agent_id` out unless the person names an agent for the default one. Each workspace starts with the agent that already runs most of its jobs, or the account's only agent, and the job asks for one where there's neither. With one workspace, call `list_agents` once: use the only agent, or with several ask once which runs these jobs. With none, leave it out; the job asks them to connect one before they activate it.
- **Where it runs:** pass the answer from step 3 as `runs_in` on `create_job`, the default first, with `workspace_id` set to the default. For knowledge, pass `scope_workspace_ids` to `create_knowledge_item`, or an empty list for all workspaces. Don't ask again.
- **People:** call `list_people` once. With one person in the account, the report goes to them and there's no decider; don't ask. With two or more, ask who gets each report and who decides. In several workspaces, ask about the default one only. The others copy it, leaving out anyone who can't open them.
- **Report template:** what the skill produces maps to sections and blocks. Start from `list_starter_templates` when one fits, and see `blocks.md`.

When the skill states or clearly implies an answer, use it. When it implies one only loosely, pick what fits best. When it gives no hint at all, ask one short question, such as "How often should the SEO audit run?"

When a skill is messy, very large, or needs tools you can't reach, or they say they have no time, offer a custom job for it, as in step 4, instead of guessing.

## 6 · Create the jobs

Create the picks one after another, each with `create_job` and the same `import_id`, then its instructions, template, email lines (`set_email_template`) and setup, as in SKILL.md › Draft and hand back. Write the instructions as the skill has them; don't adapt them yet. Don't stop to show each one or ask for a round of changes; they check them in Agent Reports. Leave suggestions and knowledge at their defaults unless a skill clearly needs knowledge.

## 7 · Adapt each job for Agent Reports

Go through `adapt.md` for each job: its change types, known groups, catch-all and the rubric. File every clash with `suggest_import_change` on that job, one clash per change, each with a type, a reason, `still_says` and the file's edits. The person can accept or skip each one, before or after activating the job.

After the last job, call `write_overview` once with the `import_id`, covering every suggestion you filed. See adapt.md › The overview.

## 8 · Hand back

End with a short summary: each job's name, its schedule, what you chose where the skill didn't say, and how many suggestions you made for it, then any skill you couldn't import and why. For skills kept in GitHub, say that what they accept goes into one pull request per repo. Then the import's link: "Go through the suggestions there, then activate the jobs you're happy with." Don't activate or run them on your own. When they ask you to, tell them when each will run and who gets its reports, then call `activate_job` for each one, starting with any that others start after.
