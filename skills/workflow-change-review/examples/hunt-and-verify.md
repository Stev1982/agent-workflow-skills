# Hunt & Verify: keep what already works

Fictional project: a community repair cafe publishes a weekly volunteer rota. A proposed release assistant can generate a second checklist, assemble a summary and record who can restore the previous rota.

**Hunt.** Inspect the current release checklist and two completed rota records. The checklist already requires a summary and a named rollback owner. Both completed records contain those fields. Ignore the candidate's optional integrations because the task needs neither new access nor a new tool.

**Verify.** Use the same fictional inputs for the existing checklist and any smallest candidate. Judge whether each gives the next volunteer a clear action, without changing unrelated work.

| Case | Fixture | Expected existing behavior |
|---|---|---|
| Normal | Rota approved; summary present; rollback owner named. | Ready for the next authorized step. |
| Counterexample | Rota approved, but rollback owner blank. | Hold; request a named owner. |
| Regression | Correct a typo in a separate volunteer guide. | No rota release review. |

**Worked decision: NO_CHANGE.** In this walkthrough the existing checklist already covers all three cases. Another skill would duplicate it. Keep the existing checklist; no rollback is needed. If a future run shows the missing-owner case passes incorrectly, fix that single check and rerun the same cases before considering a new tool.

This is an illustrative decision with expected outcomes, not a claim about a real project or test run.
