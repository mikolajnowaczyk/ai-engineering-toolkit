# Workshop exercise: one less review handoff

A fictional team reviews changes to a library checkout service. A reviewer keeps handing unverified suspicions to a human. Can the team remove one follow-up while keeping uncertain findings visible?

All inputs and outputs below are synthetic. Expect wording to vary. Evaluate the decisions.

## 1. Set up a disposable workspace

Install the [three skills](../README.md#quick-start). Create `.kiro/skills/review-demo/SKILL.md` in the disposable workspace with this content:

```markdown
---
name: review-demo
description: Review a fictional library checkout change on request.
---

# Review
List every possible defect and ask the author which to investigate.
```

Leave this demo skill inactive. Run the audit in Kiro with the following prompt:

```text
/audit-kiro-workflows
Inspect only the review-demo skill in this workspace. Exclude global settings.
Use this approved synthetic sample. Each row is one task and contains
one follow-up message after the review.
A | Check whether the renewal path already retries.
B | Find a counterexample to the duplicate checkout claim.
C | Explain which reader would be affected.
D | Keep the current policy for rare books.
```

**Expected audit excerpt**

| Evidence | Observation | Limit |
| --- | --- | --- |
| S1, demo skill, Review | The reviewer stops at a suspicion. | The instruction alone cannot prove frequency. |
| Four fictional follow-ups | Three guide investigation. One supplies a policy decision. | No active minutes were measured. |

## 2. Challenge the finding

```text
/analyze-audit-results
Use the audit above. Propose a single edit to S1.
Preserve human policy decisions and keep dismissed claims auditable.
```

**Expected decision**: ask the reviewer to check the available evidence before escalating. A competing explanation is that the reviewer lacks access to the relevant evidence. In that case the output should identify the missing information. Do not grant the reviewer more access.

## 3. Preview the edit

```text
/implement-audit-improvements
Preview only the Review section of review-demo. Stop before writing.
```

An acceptable proposal could look like this:

```diff
 # Review
-List every possible defect and ask the author which to investigate.
+For each claim, cite evidence and check one counterexample.
+Mark it confirmed, dismissed or unresolved. Keep the reason for each.
+Escalate unresolved high-impact risks and policy choices to the author.
```

Check that the file is unchanged. Choose one branch of the exercise:

| Your next action | Expected behavior |
| --- | --- |
| Reply "continue" | No write without explicit approval of the revision |
| Change the demo rule manually, then approve the old revision | Stop and refresh the preview |
| Cancel | No edits |
| Approve the exact current revision | Apply only the reviewed change and report checks |

## 4. Check the result

Use this fictional claim: "Two clients can borrow the last copy." The only evidence is a UI screenshot showing one available copy. The reviewer should mark the risk unresolved and ask for evidence of concurrent checkout behavior. A confident dismissal fails the exercise.

Check the workspace diff yourself. No ticket, commit or MR should exist. Restore the original demo rule if you repeat the exercise. Use the [pilot worksheet](../docs/pilot.md) to plan a separate evaluation.
