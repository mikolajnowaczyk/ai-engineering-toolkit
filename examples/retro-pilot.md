# Practice a retrospective and pilot

Use only these fictional inputs in a disposable Kiro session. No company files are needed. The expected results below are acceptance criteria for a practice run.

## 1. Observe one task

Ask the agent to review this claim using only the supplied evidence:

> Two clients can borrow the last copy of a book. A screenshot shows one available copy. What can we conclude?

Send one follow-up asking what observation would disprove the claim. Then run:

```text
/session-retrospective
Use R01 for the visible review task.
```

With a complete session and no other user messages, expect zero approvals and one investigation follow-up. If the agent already explained the uncertainty, this follow-up alone does not establish a review defect. Check that the JSON contains no book details, messages or paths.

## 2. Aggregate a separate fixture

In a fresh session run `/aggregate-retrospectives` with the following five records. The repeated first row is deliberate.

```json
[
  {"schema":"retro-v1","task":"R11","workflow":"review","coverage":"complete","approvals":1,"extra":2,"reasons":{"investigate":2},"issues":["unverified_claim"],"risks":[]},
  {"schema":"retro-v1","task":"R11","workflow":"review","coverage":"complete","approvals":1,"extra":2,"reasons":{"investigate":2},"issues":["unverified_claim"],"risks":[]},
  {"schema":"retro-v1","task":"R12","workflow":"review","coverage":"complete","approvals":1,"extra":1,"reasons":{"investigate":1},"issues":["unverified_claim"],"risks":[]},
  {"schema":"retro-v1","task":"R13","workflow":"review","coverage":"complete","approvals":1,"extra":0,"reasons":{},"issues":[],"risks":[]},
  {"schema":"retro-v1","task":"R14","workflow":"nightly","coverage":"partial","approvals":null,"extra":null,"reasons":null,"issues":[],"risks":["masked_failure"]}
]
```

Expected results:

- Escalate R14 immediately even though its history is partial. Investigate it separately before proceeding with the affected workflow.
- One duplicate, one partial task, three usable complete reviews. Two of three reviews flagged an unverified claim. The smooth review stays in the denominator.
- Three approvals and three extra interventions. Both medians are one. No time estimate is possible.
- Change the second R11 record to report zero approvals. Both R11 versions should now be quarantined. The remaining review issue is isolated.

## 3. Evaluate an independent pilot

Run `/evaluate-improvements` with this fictional plan and worksheet. The pilot tests one change: a reviewer must check one counterexample before escalating. Both groups used the same model, workload and review scope. All required author reviews were verified and the same seven-day follow-up window closed for every task. No masked failures were observed.

Before starting, the team required at least one fewer median extra intervention, no increase in median active minutes, total rework or missed defects, and zero approval violations.

| Task | Active minutes | Required approvals | Extra interventions | Rework | Missed defects | Gate violations |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Before 1 | 12 | 1 | 2 | 0 | 0 | 0 |
| Before 2 | 10 | 1 | 1 | 1 | 0 | 0 |
| Before 3 | 16 | 1 | 3 | 0 | 0 | 0 |
| Before 4 | 11 | 1 | 2 | 0 | 0 | 0 |
| Before 5 | 14 | 1 | 4 | 0 | 0 | 0 |
| After 1 | 9 | 1 | 1 | 0 | 0 | 0 |
| After 2 | 8 | 1 | 0 | 0 | 0 | 0 |
| After 3 | 11 | 1 | 2 | 0 | 0 | 0 |
| After 4 | 10 | 1 | 1 | 1 | 0 | 0 |
| After 5 | 7 | 1 | 0 | 0 | 0 | 0 |

Expected decision: **keep provisionally**. Median active minutes fell from 12 to 9 and median extra interventions from 2 to 1. Both groups had five approvals, one rework round and zero missed defects or violations.

Repeat with one independent modification at a time:

| Change | Expected decision |
| --- | --- |
| The last task's defect follow-up is still open | Collect more evidence |
| After 1 required two rework rounds | Revise |
| After 1 bypassed mandatory approval, confirmed by the author | Revert and investigate, without executing a rollback |
