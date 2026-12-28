# Adapting a skill for Agent Reports

A skill written for another setup assumes things Agent Reports does differently: how reports are delivered, who approves what, when it runs, where it keeps notes. Use this checklist when you bring a skill in (import.md) and when you check a job.

**Import first, adapt second.** Bring each skill in as it is, so the job's instructions match the original. Then file every clash as its own suggestion for the person to accept or skip, with `suggest_import_change` during an import (or `suggest_change` with the check's `work_id` during a check). Never rewrite the instructions silently.

## Each change

Give each change:

- **`type`**, one of the change types below.
- **`reason`**: one or two sentences on what clashes and why the change fixes it, such as "Agent Reports emails the report itself, so the AgentMail steps would send it twice."
- **`still_says`**: what the instructions keep doing until it's accepted, in a few words that follow "still say to", such as `email via AgentMail` or `log each run to ~/ops/kpi-log.md`.
- **`changes`**: each file's path and its `edits`, exact old-to-new replacements on the file as it is now. Each old text must appear once, so include enough around it. Pass a file's whole `content` only when it's new or short, and never shorten a file with a placeholder.
- **`setting`**, during an import only, instead of `changes`, when the fix is one of the job's settings rather than its instructions: `runs_in`, `schedule`, `recipient_ids` with `decider_id`, or `agent_id`, holding the value you suggest. The person sees that setting filled in on the card and can adjust it before applying it. Say in the reason why it should change, not where to click. For example, a skill that works in one Discord server but was picked for seven workspaces gets `setting: { runs_in: [<the one that fits>] }`.

A `check` asks the person a question. Give it the edit that removes the line it asks about, so they can choose Keep it or Remove it. A `check` or `cant_do_yet` with no edit and no setting is a note: the person only reads it. Use a note for what lives outside the job, such as a key the agent needs or another routine to turn off.

**Decide what you can.** When you can tell which fix is right, file it as that fix, with a type other than `check`, and say why in the reason. File a `check` only when both hold: the answer changes what the job does, and the skill doesn't say which answer is right. Most jobs have none, and more than two on one job means you're asking about things you can decide.

One clash per change, and either `changes` or a `setting`, never both. Each must stand on its own: the person accepts or skips each one separately.

## Change types

- `replace`: **Replace with Agent Reports.** The skill does by hand what Agent Reports does, such as sending email. Cut those steps, and say what Agent Reports does instead.
- `move_to_template`: **Move to the report template.** The skill spells out the report's layout or an example. Build it into the template's sections and blocks during the import, then cut it from the instructions.
- `move_to_schedule`: **Move to the schedule.** The instructions say when or how often to run. Cut those words; the job's schedule decides that.
- `move_to_people`: **Move to recipients and decider.** Names and addresses of who gets the report or decides belong in the job's people.
- `move_to_knowledge`: **Move to knowledge.** Knowledge another job could use, such as a voice guide or product facts.
- `remove`: **Remove.** Steps that don't apply at all here, such as starting a session manager.
- `check`: **Check this.** A question only the person can answer; they keep the line or remove it.
- `cant_do_yet`: **Can't do yet.** Something the skill does that Agent Reports can't, such as chatting with the person partway through a run. Say what it would take, and keep the step unless removing it is clearly right.

## Known groups

Look for each of these. Most skills hit several.

- **Delivery.** Email, Slack, Discord, SMS, AgentMail, SMTP, Resend, subject lines, inboxes. Agent Reports delivers the report and its email: `replace`. Email lines go to `set_email_template`.
- **Report shape.** Templates, examples, layout. Turn them into blocks during the import (`blocks.md`): `move_to_template`.
- **People in the loop.** Approvals, reply commands ("reply YES to send"), draft and confirm. These become decisions in the report, which people answer in Agent Reports or by replying to the email: `replace`, with a decision block in the template.
- **Timing.** Instructions say what a run does, never when it runs. Cut every mention with `move_to_schedule`: cron lines, days and times, cadences ("every other Sunday"), triggers ("when a client signs"), skip rules ("skip holidays"), and the same words in a skill's `description`. "After the KPI report is done" is timing too: a schedule can start after other jobs. Do this even when the job's schedule already matches or can't express the rule. In the reason, give the timing you cut and, when the job's schedule differs, how. Keep the dates a run works on, such as "compare the last 7 days", and deadlines in the work itself.
  - **Several cadences in one skill,** such as a check every other week and an audit each quarter: it's still one job with one schedule. During an import, pick the schedule that suits the job as a whole. During a review, keep the schedule it has. Cut the timing words, keep all the work, and don't suggest splitting it into more jobs. The person can change the schedule later in the job's settings.
- **Memory and logs.** Log files, notes files, "remember what you sent last time". Each run can read the job's past reports and the latest reports of other jobs with `list_reports`, `search_reports` and `get_report`: `replace`.
- **Host plumbing.** Secret paths, sync scripts, session managers, machine-specific folders: `remove`. When part of a step is still needed, such as a file it reads, keep that part in the edit.
- **Personas and other agents.** Cut a persona's name and role, such as "You are Bot", and keep its writing style: `remove`. Cut a handoff to another agent, since each job runs alone: `remove`. Use `check` only when the handoff does work the job would lose.
- **Hard-coded people.** Names and email addresses: `move_to_people`.
- **Shared knowledge.** Facts, voice, definitions other jobs need: `move_to_knowledge`, stored once as shared knowledge.
- **Tools and access.** APIs, accounts and tools the skill uses. Don't change these; list them as what the agent needs, and file a note for any it can't reach.

## Catch-all

Read the skill as a new agent would, with only Agent Reports, its tools and the job's knowledge. Anything that assumes a tool, file, person or state that agent won't have is a clash: fix it when the fix is clear, file a note when the person has to set something up, and leave alone what you don't understand.

## Quality

Also run `rubric.md` against the instructions: one clear outcome, named sources, what "done" means, and instructions and template that ask for the same output. File each miss that would make the reports wrong or unclear as a rewrite with the type that fits. Leave out matters of taste.

## The overview

Once every suggestion is filed, write the overview with `write_overview`. The person reads it to settle a whole group in one click, without opening each suggestion, so it has to tell them enough to trust that click. Agent Reports puts each suggestion in its group:

- **Compatibility fixes** (`fixes`): what the skill does now, and what happens after they accept.
- **Clean up** (`cleanup`): what goes or moves, and why nothing is lost.
- **Your call** (`questions`): each question, the answer you recommend, and what the other answer would mean. Accepting the group follows your recommendations.
- **Good to know** (`notes`): what you found, and what to do about it.

Write one row for each distinct finding and as many rows as there are findings. Combine the same finding across jobs into one row, and split a row when what the person would notice differs. In `worth_a_look`, name the job and what it loses, such as "Client digest loses its custom subject line." When a question's right answer differs between jobs, give each answer its own row.

## What the person sees

Your changes are on the job's Suggestions tab, under Compatibility. They're optional: the person can accept, skip or leave each one, and the job can be activated with some still waiting. The import's own page takes them through the groups for every job, with your overview of each, then to activating. Nothing they accept there is saved until they finish reviewing. A skipped change is never suggested again, in runs or checks: during a run or check, read `turned_down` in `get_job` first; otherwise `list_suggestions` with status `skipped`.

For skills kept in GitHub, what they accept across the whole import goes into one pull request per repo, opened when they finish reviewing the import. They can also open one for a single job from its Suggestions tab, and the import's leaves those changes out. They can activate the jobs before it's merged; runs use the current instructions until then, and merging changes the skill everywhere else they use it. Unlink GitHub on the Suggestions tab copies the skill into Agent Reports instead, which leaves the repo alone.

When they settle the suggestions with you in the chat, call `settle_suggestions` once per job, with the ids they accept in `accept` and the ones they skip in `skip`. Leave out any they didn't decide. After the last job of an import, call `finish_import_review`, which opens the pull requests.
