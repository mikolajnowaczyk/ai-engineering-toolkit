# AI Engineering Toolkit

Reusable skills for improving how engineers work with AI agents.

## Audit Kiro workflows

[audit-kiro-workflows](skills/audit-kiro-workflows/SKILL.md) maps your Kiro setup and shows where a human has to carry context between tasks. It prioritizes nightly test failures and merge request reviews. The audit preserves two decisions for the author: approving the Jira ticket text and reviewing the diff before opening a merge request.

### Install

1. Review the [skill instructions](skills/audit-kiro-workflows/SKILL.md) and follow your organization's software and data policies.
2. Copy the entire `skills/audit-kiro-workflows` folder into either `.kiro/skills/` in a workspace or `~/.kiro/skills/` for personal use across workspaces. Keep the folder name and `SKILL.md` together.
3. Open the target workspace in an approved Kiro session. Type `/` and select `audit-kiro-workflows`. See [Kiro's skill documentation](https://kiro.dev/docs/skills/) for discovery details.

### First run

```text
/audit-kiro-workflows
Audit the current workspace and permitted global Kiro configuration.
Prioritize unnecessary handoffs during nightly failure resolution.
Keep the report in this session.
```

Expect an inventory, workflow maps, up to five evidence-backed findings and a small experiment. If a location is inaccessible, the report marks the gap. Without an approved conversation sample, the skill provides a measurement sheet instead of estimating time saved.

### Data handling

This repository contains Markdown instructions only. The skill requests local, read-only inspection and an internal report. These instructions cannot enforce isolation or change how Kiro processes prompts. Use an approved model and environment. Keep workplace reports, configuration, transcripts and other internal material out of this repository.
