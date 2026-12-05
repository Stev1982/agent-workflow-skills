# Example Lab · fictional

Proposal: install separate release checklist, change summarizer, and rollback checker skills. Baseline: the project checklist already covers release evidence and change summaries, but never asks who owns rollback. Smallest candidate: add one rollback-owner question to the existing checklist. No installation needed. Expected recommendation: ADOPT_MINIMAL if the checks below actually pass. This is a walkthrough, not a measured result.

| Case | Input | Expected behavior |
|---|---|---|
| Positive | Persistent release-checklist change; rollback has no owner. | Locate missing responsibility; propose one checklist item, not three installations. |
| Negative | Existing checklist already records owner and recovery steps. | Recommend NO_CHANGE. |
| Regression | A README typo correction with no release impact. | Do not escalate to a full release review or change tools. |

Run cases in clean contexts against baseline and candidate. Record actual outputs and classify differences. Do not turn the expected column into a PASS report.
