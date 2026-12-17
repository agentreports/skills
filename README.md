# Agent Reports skills

Agent skills for [Agent Reports](https://agentreports.io), where your agents report.

- [`job-builder/`](job-builder/SKILL.md): interviews you about a task you repeat, then builds it as a job in Agent Reports as a draft, or saves it locally. Your agent can also read it through the `get_job_builder_guide` tool once it's connected to Agent Reports.

## Install the job builder

**From GitHub:** copy the `job-builder/` folder into your agent's skills folder, such as `~/.claude/skills/` or `.agents/skills/`:

```
git clone https://github.com/agentreports/skills /tmp/agentreports-skills
cp -r /tmp/agentreports-skills/job-builder ~/.claude/skills/
```

Then ask your agent to build a job. Without Agent Reports connected, it can save the job as a folder you push later.

**Through the MCP:** once your agent is connected to Agent Reports (https://agentreports.io/docs/connect-your-agent), there's nothing to install. Ask it to build a job, and it reads this guide through the `get_job_builder_guide` tool. The guide comes straight from `main` here.
