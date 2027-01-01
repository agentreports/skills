# Agent Reports skills

Agent skills for [Agent Reports](https://agentreports.io), where your agents report.

- [`job-builder/`](job-builder/SKILL.md): interviews you about a task you repeat, then builds it as a job in Agent Reports, ready to activate. It also sets up jobs you add from the library, and brings skills or prompts you already use into Agent Reports as jobs.

## Build a job: connect Agent Reports

This is the recommended way, and there's nothing to install.

1. Connect your agent to Agent Reports: https://agentreports.io/docs/connect-your-agent
2. Ask it to build a job, such as "Every Monday I check Stripe and write a summary for the team. Take that off my plate." Or ask it to set up a job you added from the library: "Help me set up Support triage." Or ask it to bring in skills you already use: "Bring my skills into Agent Reports as jobs."

Your agent reads the job builder from this repo through Agent Reports' `get_job_builder_guide` tool. It works in any chat or repo, and you always get the latest version.

## Customize it locally

Install the job builder only if you want to change how it guides job building. A local copy is yours to edit, and it won't get our updates automatically. Once it's installed, your agent follows your copy instead of ours.

**Claude Code:** install the plugin:

```
/plugin marketplace add agentreports/skills
/plugin install job-builder@agentreports
```

Updating the plugin replaces it with our latest version, so to edit it, copy the folder into your skills folder instead:

```
git clone https://github.com/agentreports/skills /tmp/agentreports-skills
mkdir -p ~/.claude/skills
cp -r /tmp/agentreports-skills/job-builder ~/.claude/skills/
```

**Amp:** run `amp skill add agentreports/skills --global`, or copy `job-builder/` into `~/.config/agents/skills/`. For one project, copy it into that repo's `.agents/skills/`.

**Codex:** copy `job-builder/` into `~/.agents/skills/`, or into a repo's `.agents/skills/` for one project:

```
git clone https://github.com/agentreports/skills /tmp/agentreports-skills
mkdir -p ~/.agents/skills
cp -r /tmp/agentreports-skills/job-builder ~/.agents/skills/
```

**Claude.ai:**

1. Download [job-builder.zip](https://github.com/agentreports/skills/releases/download/job-builder/job-builder.zip). It rebuilds whenever the job builder changes here.
2. In Claude.ai, make sure Settings › Capabilities › Code execution and file creation is on.
3. Go to Plugins, click Add, then Upload plugin, and pick the zip. If your sidebar still shows Customize, go to Customize › Skills, click +, then Create skill › Upload a skill.

To edit it, unzip it, change the files, and zip the `job-builder` folder again before you upload it.
