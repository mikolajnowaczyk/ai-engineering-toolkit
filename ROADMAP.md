# Roadmap

The first question is whether a reviewer can reduce interruptions while keeping uncertain findings visible.

| Stage | Deliverable | How to check it |
| --- | --- | --- |
| Available | Three Kiro skills, a [synthetic exercise](examples/review-handoff.md) and a [pilot worksheet](docs/pilot.md) | Inspect the instructions and compare a practice run with the expected decisions |
| Next | Reproducible approval tests | Record observed results for cancellation, ambiguous consent, changed targets and approved edits in a disposable workspace |
| Planned | Synthetic nightly failure scenarios | Distinguish a test defect, slow environment, product regression and insufficient evidence without weakening assertions |
| Planned | Version comparison | Run two instruction versions against identical fictional tasks and report missed defects alongside intervention counts |

Future work depends on observed failures. Propose scenarios using synthetic data and include the expected decision and a clear failure condition.
