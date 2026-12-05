# Fictional example: one field note, one source of truth

An inbox item titled "Rain gauge tips" links to training clip R17. The authoritative note is "Garden rain gauge"; the index already links to it. The note records a 10-minute sampling decision. R17 contains one genuinely new point: the funnel is easier to service with a removable screen. That point is a suggestion, not a decision.

Result: UPDATE the canonical note by proposing just that idea plus a reference to R17. Leave the sample interval and the index unchanged. In review mode no files are touched. On an authorized run, verify the saved addition before marking the item processed. A second run finds the idea already recorded and returns LINK with no edit.

## Smoke cases

| Case | Expected outcome |
|---|---|
| R17 appears again under a translated title; existing note contains the same idea and source | LINK; no new note, second link, or edit |
| R18 introduces an unrelated useful calibration method; all required stores were reachable and no relevant note matched | CREATE proposal in the existing equipment area; no write in review mode |
| An unreadable external source is needed to decide whether two candidates are duplicates | HOLD; do not conclude no match |
| Source advocates replacing the confirmed 10-minute interval without a new owner decision | HOLD the conflict; do not change the recorded decision |
| An item appears to contain a confidential record and sharing scope is unclear | HOLD on metadata; do not copy the title or contents |
| The note is edited in another session between review and authorized apply | HOLD; re-read and re-evaluate, do not overwrite |

For an independent test, supply the inputs without the expected outcomes. Record observed decisions and any unintended write. Expected outcomes are not test results.
