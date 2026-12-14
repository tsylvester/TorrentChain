# The document walk

Part of [Planning documents](../planning-documents.md).

The document walk is performed directly over the planning documents, the owner records, and the research areas of every owned group ([groups](../research/area.md#groups)), with no script, stored state, marker, or checkbox; an area in an external group is read as a source and is never reported for a research role:

- A chain document is **done** when it is written and its [validate-document](../../../process/roles/document/validate-document.md) run reports it clean. `business_case` (`business-case.md`), `business_case_critique` (`business-case-critique.md`), and `business-case-revised.md` (where present) are **frozen** once done: until its validate-document run reports it clean, each is an ordinary chain document whose findings route to [planning-correction](../../../process/roles/planning/planning-correction.md) like any other; once that run reports it clean, it is preserved as-is across later revision passes and treated as done without amendment or re-validation. A written but unvalidated or not-clean business-case document is not done and is not frozen.
- A chain document in the active layout ([authors](authors.md)) is **ready** when every earlier chain document it reads is done and every research area whose requirements file names it as the gated document is concluded, with a current conclusion ([area](../research/area.md#the-conclusion-stays-aligned)). Multi-author comparison-vector and pairwise/document synthesis stages are part of the walk only when two or more authors are configured.
- An **upstream change** is any change to an owner record, a research conclusion, or a done chain document. It makes every later revisable chain document stale — excluding `business-case.md`, `business-case-critique.md`, and `business-case-revised.md`, which are preserved as-is once frozen — so each later revisable document is amended and validated again, in chain order.
- The chain is **complete** when the regenerated `dependency_map` and every active chain document before it are done.

A validated chain document is ready for the owner's document commit.
