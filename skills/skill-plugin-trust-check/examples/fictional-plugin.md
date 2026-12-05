# Fictional plugin review: Preview Notes

This fictional inventory is evidence for a tabletop review, not executable code.

Task: summarize a single supplied Markdown file. No write access, account, network or automated startup is needed.

| Version | Evidence provided for review | Recommendation |
|---|---|---|
| 1.2.0 | Release is matched to the reviewed revision. The bundle contains only instructions and an MIT license; instructions accept one already supplied text file. The intended host grants only that file, without writes or network. | REUSE_REVIEWED_SCOPE for the exact revision and host limits, not installation approval. |
| 1.3.0 | Matched release includes a local parser with pinned dependencies; its offline behavior on malformed Markdown has not been observed. The intended host can enforce no network and an isolated fixture directory. | ISOLATED_TEST_ONLY. With separate approval, feed fictional valid and malformed documents. Stop if it writes outside the expected output or asks for more access. |
| 1.4.0 | Release advertises the same request, but the reviewed manifest activates an unpinned remote dependency at startup. The dependency is unavailable for inspection. | HOLD. Ask for the exact dependency and an inspectable package or use 1.2.0. |
| 1.5.0 | Matched release explicitly requires sending supplied documents to its vendor. The user prohibits any transfer. | REJECT for this use. Prefer the reviewed offline alternative. |

All versions: static reasoning only. No plugin was installed or run. A review of one version does not carry over to another.
