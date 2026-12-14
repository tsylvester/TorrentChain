# A research area

Part of [Research](../research.md).

A research area holds one outcome the owner seeks and cannot say how to reach. The [interview](../../../process/roles/document/interview.md) role opens it; the [research roles](../../../process/roles.md#role-files) work it; its conclusion gates the one planning document its requirements file names, and every later document reads it.

## Groups

Research areas are organized in **groups**. A group is a kebab-case `<group>` with its own folder, `docs/research/<group>/`, holding its areas' files, the scratchpads of their questions, their re-derivations, and the captured texts they cite. An area belongs to exactly one group and is identified by `<group>/<area>`; every selection, dispatch, and report that names an area names both.

A group is either **owned** by this project or **external**. An external group holds research another project owns, brought in as a source. Its files are read, cited, and never written: no role is dispatched on an area in an external group, and the [document walk](../planning-documents/document-walk.md) reports no research role for it. The [concept record](../planning-documents/owner-records.md) names each area's group and each external group, as the owner states them.

## Files

An area is named by a kebab-case `<area>` and holds these files in its group's folder, each written from its template in `docs/templates/research/`:

| File | Template | Holds |
| --- | --- | --- |
| `docs/research/<group>/<area>-requirements.md` | `research_requirements.md` | the gated document, the objective, the requirements, the preferences, concessions and non-goals, and the open interpretations |
| `docs/research/<group>/<area>-research-notebook.md` | `research_notebook.md` | the area's working memory: settled reasoning, the backward chain, candidates, answered questions, exclusions, the research queue, and the evidence register |
| `docs/research/<group>/<area>-critical-path.md` | `research_critical_path.md` | the current best statement of the chain walk and the construction |
| `docs/research/<group>/<area>-conclusion.md` | `research_conclusion.md` | the construction the gated document adopts, with every requirement's disposition |
| `docs/research/<group>/<area>-deferred-requirements.md` | `research_deferred_requirements.md` | the requirements the conclusion defers, each with the seam that protects it |
| `docs/research/<group>/rederivation/<area>.md` | `research_rederivation.md` | the area derived again from its requirements alone, blind to its working record |
| `docs/research/<group>/scratch/<area>/<question>/` | none | one question's full working record |
| `docs/research/<group>/papers/` | none | captured primary-source texts, shared by every area of the group |

The requirements file changes only by the owner's statement, through [interview](../../../process/roles/document/interview.md). The critical path states current belief; the notebook states how each belief is supported. Where they disagree, the critical path is authoritative for belief and the notebook for its support.

## The conclusion stays aligned

The conclusion is the area's specification: the construction its gated document and every later document adopt. Keeping it aligned with the notebook and critical path that back it is an obligation of the area, not a later clean-up.

- A conclusion is **current** when its construction is the construction the critical path states, its requirement dispositions match the requirements file entry for entry, and no settled, excluded, candidate, or evidence entry in the notebook, and no step status in the critical path, contradicts or is absent from what it states.
- A conclusion that is not current is **stale**. Any change to the notebook or critical path after the conclusion is written makes it stale until a [research-walk](../../../process/roles/document/research/research-walk.md) shows the change alters nothing the conclusion states, or a [research-conclude](../../../process/roles/document/research/research-conclude.md) run rewrites it.
- An area is **concluded** only while its conclusion exists and is current. A stale conclusion gates its document as if the area were open: the area returns to the walk, is concluded again from a stable, reconciled walk, and the rewritten conclusion is an upstream change.
- A specification that holds an area's adopted construction outside the conclusion file is held to the same rule against the notebook and critical path that back it.

## A seam area

An area is a **seam area** when its requirements file holds its outcome as a seam: the owner does not require the outcome built in the first implementation, only that no planning or implementation decision preclude introducing it later. A seam area's target is that the seam can be preserved, not that the outcome is built. Its research goes only as deep as that target needs, because research to the full extent of the outcome belongs to the later project that builds it.

- **Depth.** The research states the conditions every launch decision must meet so the outcome can be introduced later, and for each condition shows at least one sourced construction that introduces the outcome under it. Once those conditions are stated and each is shown, the seam is shown preserved.
- **The queue test.** A question is in scope in a seam area only when its answer bears on what a seam condition is or whether it holds. A question that carries the outcome further fails the test. That includes choosing among constructions that each preserve the seam, sizing or costing one, and completing its design. A failing question is not added to the research queue.
- **Beyond the seam.** A question that fails the test is recorded as a settled entry that names it as beyond the seam and the requirement it would serve. A question already queued that fails the test is answered with that entry alone, and nothing more is researched for it. The conclusion carries each beyond-the-seam entry into the area's deferred requirements, under the seam that protects it.
