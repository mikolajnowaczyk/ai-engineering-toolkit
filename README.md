# AI Engineering Toolkit

**Find where your AI workflow hands work back to you.** Three Markdown skills for Kiro help QA engineers trace unnecessary interruptions, propose a small change and review the exact patch before applying it.

A reviewer flags a possible race condition. You ask it to check the logs, look for a counterexample and explain the impact. If you type those same follow-ups every morning, which part of the review should change?

[Try the synthetic walkthrough](examples/review-handoff.md) · [Measure a pilot](docs/pilot.md) · [Roadmap](ROADMAP.md)

## How the skills work together

```mermaid
flowchart TD
    A[Permitted local instructions] --> B[Audit workflows]
    B --> C[Internal report with evidence]
    C --> D[Analyze findings]
    D -->|Evidence missing| E[Measure or verify first]
    D -->|One supported change| F[Preview exact patch]
    F --> G{Author decision}
    G -->|Revise| F
    G -->|Cancel| H[No edits]
    G -->|Approve revision| I{Files unchanged?}
    I -->|No| F
    I -->|Yes| J[Apply locally and verify]
    J --> K[Human-led pilot]
```

| Skill | Input | Result |
| --- | --- | --- |
| [Audit](skills/audit-kiro-workflows/SKILL.md) | Permitted Kiro configuration and optional approved sample | Workflow map, evidence gaps and up to five findings |
| [Analyze](skills/analyze-audit-results/SKILL.md) | Audit report | Ranked options, suggested wording, test cases and rollback plan |
| [Implement](skills/implement-audit-improvements/SKILL.md) | Selected recommendation | A proposed diff, followed by local edits only after approval |

The default workflow preserves human approval of Jira ticket text and author review of a merge request (MR) diff. The toolkit itself never needs Jira or GitLab credentials.

## Quick start

1. [Download the ZIP](https://github.com/mikolajnowaczyk/ai-engineering-toolkit/archive/refs/heads/main.zip) or clone this repository. Read the instructions before installing.
2. Copy the three folders **inside** `skills/` into `.kiro/skills/` in a disposable workspace. For example, the first file should be `.kiro/skills/audit-kiro-workflows/SKILL.md`. For global discovery use `~/.kiro/skills/`. See [Kiro's skill documentation](https://kiro.dev/docs/skills/).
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

## Limits and privacy

These skills are instructions for a model. They cannot enforce permissions, guarantee approval handling or control how a provider processes prompts. Use an approved environment, keep tool permissions enabled and start with synthetic data. No scripts or external integrations are bundled.

Keep real reports, transcripts, credentials and internal configuration out of this repository, including issues and pull requests. Share reproducible examples with fictional inputs only.

The examples illustrate expected behavior. No measured productivity gain is claimed.

## License

[MIT](LICENSE) · Mikolaj Nowaczyk
