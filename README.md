# AI Engineering Toolkit

**Find where your AI workflow hands work back to you.** Six Markdown skills for Kiro help QA engineers identify recurring interruptions, review one proposed change and measure whether it helped.

A reviewer flags a possible race condition. You ask it to check the logs, look for a counterexample and explain the impact. If you type those same follow-ups every morning, which part of the review should change?

[Try the synthetic walkthrough](examples/review-handoff.md) · [Practice a retrospective](examples/retro-pilot.md) · [Measure a pilot](docs/pilot.md) · [Roadmap](ROADMAP.md)

## How the skills work together

```mermaid
flowchart TD
    A[Permitted local instructions] --> B[Audit workflows]
    B --> C[Internal report with evidence]
    C --> D[Analyze findings]
    L[Review one session] --> M[Aggregate selected records]
    M --> D
    D -->|Evidence missing| E[Measure or verify first]
    D -->|One supported change| F[Preview exact patch]
    F --> G{Author decision}
    G -->|Revise| F
    G -->|Cancel| H[No edits]
    G -->|Approve revision| I{Files unchanged?}
    I -->|No| F
    I -->|Yes| J[Apply locally and verify]
    J --> K[Human-led pilot]
    K --> N[Evaluate effort and quality]
```

| Skill | Input | Result |
| --- | --- | --- |
| [Audit](skills/audit-kiro-workflows/SKILL.md) | Permitted Kiro configuration and optional approved sample | Workflow map, evidence gaps and up to five findings |
| [Analyze](skills/analyze-audit-results/SKILL.md) | Audit report | Ranked options, suggested wording, test cases and rollback plan |
| [Implement](skills/implement-audit-improvements/SKILL.md) | Selected recommendation | A proposed diff, followed by local edits only after approval |
| [Retrospective](skills/session-retrospective/SKILL.md) | One visible task | A short internal observation and a structured retro-v1 record |
| [Aggregate](skills/aggregate-retrospectives/SKILL.md) | Selected retro-v1 records | Recurring issues, urgent risks and an audit supplement |
| [Evaluate](skills/evaluate-improvements/SKILL.md) | Pilot plan and before/after observations | A recommendation to keep, revise, revert or collect more evidence |

The default workflow preserves human approval of Jira ticket text and author review of a merge request (MR) diff. The toolkit itself never needs Jira or GitLab credentials.

## Quick start

1. [Download the ZIP](https://github.com/mikolajnowaczyk/ai-engineering-toolkit/archive/refs/heads/main.zip) or clone this repository. Read the instructions before installing.
2. Copy the folders **inside** `skills/` into `.kiro/skills/` in a disposable workspace. For example, the first file should be `.kiro/skills/audit-kiro-workflows/SKILL.md`. For global discovery use `~/.kiro/skills/`. See [Kiro's skill documentation](https://kiro.dev/docs/skills/).
3. Open the workspace in Kiro. Type `/` and select a skill. Run the following prompts **one at a time** in the same session. For a first run with fictional inputs, use the [walkthrough](examples/review-handoff.md).

```text
/audit-kiro-workflows
Inspect only this workspace. Map where MR review needs manual follow-up.
Keep the report in this session.
```

```text
/analyze-audit-results
Use the report above. Pick one change that preserves review quality.
If the evidence is weak, tell me what to measure first.
```

```text
/implement-audit-improvements
Preview the recommended change. Show the diff, checks and rollback.
Wait for my approval.
```

Check the proposed paths and diff. Reply with the **actual** revision ID, for example `Approve P1-v1`, or request changes or cancel. Changes to the target or proposal require a new preview. Review the local result before committing it yourself.

## Learn from repeated work

**After a task**, run the first prompt in its original session. Assign each task a unique study label such as R01, R02 or R03. Include routine successes as well as difficult sessions.

```text
/session-retrospective
Review the visible task as R01. Separate mandatory approvals from follow-ups.
```

**At the end of a batch**, select only the JSON records in an approved internal session. If permitted, use an explicitly named internal file outside any repository, one JSON object per line. The skills never need a transcript archive.

```text
/aggregate-retrospectives
Use the selected records above. Flag urgent risks and recurring review issues.
```

Use the supplement alongside the audit inventory with `/analyze-audit-results`. Verify the target rule before requesting a patch. Agree on success criteria and collect a baseline **before** applying the change.

**After the pilot**, provide the plan and completed [worksheet](docs/pilot.md) in the approved environment.

```text
/evaluate-improvements
Compare the two groups against the original thresholds. Check quality first.
Explain the decision and leave the workflow unchanged.
```

The [synthetic exercise](examples/retro-pilot.md) includes sample records, expected counts and a case where faster work must still trigger a rollback recommendation.

## Limits and privacy

These skills are instructions for a model. They cannot enforce permissions, guarantee approval handling or control how a provider processes prompts. Use an approved environment, keep tool permissions enabled and start with synthetic data. No scripts or external integrations are bundled.

Keep real reports, transcripts, credentials and internal configuration out of this repository, including issues and pull requests. Share reproducible examples with fictional inputs only.

Treat every record and summary as confidential, even when it contains only labels and counts. Use an organization-approved model, storage location and retention policy. If your NDA or company policy forbids processing or retaining these observations, skip that step. The three retrospective and evaluation skills never save files themselves.

The examples illustrate expected behavior. No measured productivity gain is claimed.

## Inspiration

The session review approach draws inspiration from [Matt Pocock's /retro](https://www.aihero.dev/skills-retro) and its [source](https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md). The Kiro instructions here use a separate record format and pilot evaluation process.

## License

[MIT](LICENSE) · Mikolaj Nowaczyk
