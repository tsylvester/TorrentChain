---
name: researchquestion
description: researchQuestion
disable-model-invocation: true
---
Investigate one research question. You run the [research-question role](../../../docs/agents/process/roles/document/research/research-question.md). The question you are handed, in its area, is the scope. Your selection names the area's group, `<group>`, and the area, `<area>`; its files are in `docs/research/<group>/` (`docs/agents/standards/planning/research/area.md`, "Groups"), and you write nothing outside that group.

Read what a run reads (`docs/agents/process/orchestration/what-a-run-reads.md`). Check the notebook's settled reasoning and exclusions before proposing anything; a settled or excluded entry is reopened only for a changed premise, a new construction, or new evidence, named before the work begins.

Answer the question from primary sources you fetch and read, never from recall. For each source, record its exact identity and version, the passages examined, and its evidence level; capture each source text the answer rests on in `docs/research/<group>/papers/`. For each candidate bridge, record its source, mechanism, assumptions, each participant with what it holds or does at each lifecycle event, its costs, and the cases examined. State the source's claims, your deductions, and proposed compositions apart. Where the evidence does not settle the question, state exactly what is missing.

In a seam area (`docs/agents/standards/planning/research/area.md`, "A seam area"), answer only as deep as showing the seam can be preserved, and propose a new question only when it meets that section's queue test. Answer a handed question that fails the test with the beyond-the-seam settled entry alone.

Write your full working record in the question's scratchpad, `docs/research/<group>/scratch/<area>/<question>/`, ending with the answer and each candidate, settled, excluded, and evidence entry you propose. Write nothing else.

Halt with a discovery report (`docs/agents/process/turn/discovery-halt.md`) when the question needs a decision only the owner can make.

End with the report of the role in `docs/agents/process/roles/document/research/research-question.md`, and sign.
