# AI Engineering Toolkit

Reusable skills for improving how engineers work with AI agents.

## Audit Kiro workflows

[audit-kiro-workflows](skills/audit-kiro-workflows/SKILL.md) maps your Kiro setup and shows where a human has to carry context between tasks. It prioritizes nightly test failures and merge request reviews. The audit preserves two decisions for the author: approving the Jira ticket text and reviewing the diff before opening a merge request.

## Analyze audit results

[analyze-audit-results](skills/analyze-audit-results/SKILL.md) checks an existing audit against its evidence and recommends one change to try first. It drafts the rule or pseudocode, synthetic test cases, a rollback plan and a pilot. If evidence is insufficient, it identifies what to measure next. It does not apply changes.

## Implement one improvement

[implement-audit-improvements](skills/implement-audit-improvements/SKILL.md) previews one local workflow change from the analysis. It waits for approval of the exact patch, applies it locally and checks the result. It leaves commits, publication and the pilot to you.

## Install

1. Review the skills and follow your organization's software and data policies.
2. Copy the folders inside `skills/` into either `.kiro/skills/` in a workspace or `~/.kiro/skills/` for personal use across workspaces. Keep each folder name and its `SKILL.md` together.
3. Open the target workspace in an approved Kiro session. Type `/` to select a skill. See [Kiro's skill documentation](https://kiro.dev/docs/skills/) for discovery details.

### First run

```text
/audit-kiro-workflows
Audit the current workspace and permitted global Kiro configuration.
Prioritize unnecessary handoffs during nightly failure resolution.
Keep the report in this session.
```

Expect an inventory, workflow maps, up to five evidence-backed findings and a small experiment. If a location is inaccessible, the report marks the gap. Without an approved conversation sample, the skill provides a measurement sheet instead of estimating time saved.

### Turn the report into a plan

In the same session, run:

```text
/analyze-audit-results
Use the audit above. Which change should I try first to reduce manual
review without missing regressions? Draft the change and a pilot.
```

In a new approved session, point the skill to an approved local report file instead. No external upload is needed.

### Preview and approve a change

After reviewing the analysis, run:

```text
/implement-audit-improvements
Preview the first recommendation from the plan above.
Show the exact diff, checks and rollback plan. Wait for my approval.
```

Inspect the scope, especially any global files. Reply in the same session with the displayed revision, for example `Approve P1-v1`, only if you accept the patch. You can also request a revision or cancel. A changed target or revised proposal requires fresh approval. If you already installed the first two skills, copy only the new folder.

## Data handling

This repository contains Markdown instructions only. Audit and analysis default to read-only inspection. Implementation requests approval before local edits. These instructions cannot enforce isolation, guarantee approval handling or change how Kiro processes prompts. Keep tool permission controls enabled and use an approved model and environment. Keep workplace reports, configuration, transcripts and other internal material out of this repository.
