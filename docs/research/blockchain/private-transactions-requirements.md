# Private Transactions Requirements

## Gated Document

`technical_approach` (`docs/planning/technical-approach.md`). The owner holds this area as a seam to research early, not a blocker to the planning line: "When I say it's a seam, I just mean we leave that space open for introduction of private transactions and blocks later, so we make no planning or implementation decisions that preclude it. We should probably add it to the research open questions, the sooner we look into it the sooner we have an answer."

## Objective

Concept outcome O05, the part without a known method: a public registry that accepts "encrypted private transactions and blocks". From the transactor use case (UC07): "encrypting private ledger entries where applicable, for example bank transactions or corporate financial records, so that they can be securely distributed between parties with the access entitlement to view them". From the publisher and observer use cases (UC01, UC08): private content "only to a chosen group".

## Requirements
| ID | Requirement | Reading | Source |
| --- | --- | --- | --- |
| R01 | Encrypted private transactions and blocks can be introduced later. | No planning or implementation decision precludes them. | Owner: "we leave that space open for introduction of private transactions and blocks later, so we make no planning or implementation decisions that preclude it." |
| R02 | Private ledger entries are readable only by parties with the access entitlement to view them. | Access to a private entry is resolved by an entitlement. | Concept UC07. |
| R03 | Post-quantum security. | The construction meets concept outcome O01. | Concept O01. |
| R04 | Chain, network and UI stay distinct. | The construction places each mechanism in one layer. | Concept C01. |
| R05 | Private blocks never block consensus on chain state. | Any combination of private-block readings (private entries in a public block, group-encrypted mesh block, anchored private sub-ledger) is acceptable if consensus on chain state can still be reached. | Owner, 2026-12-14: "In any combination that does not block a consensus on chain state being reached." |

## Preferences, Concessions and Non-Goals
| ID | Topic | Disposition | Source |
| --- | --- | --- | --- |
| N01 | Building private transactions in the first implementation | Not required; held as a seam | Owner statement under R01. |
| P01 | Hidden-value transfers (hidden amounts or parties) | Preference, not a requirement; may be left out if the objective cannot otherwise be reached | Owner, 2026-12-14: "Preferentially, yes. As an obligation or requirement, no. We can add this as a desired condition that can be left out if we are otherwise unable to reach the objective." |

## Open Interpretations
| ID | Interpretation | What is undecided | Question that settles it |
| --- | --- | --- | --- |
| I01 | Blocker or seam | Whether private transactions and blocks block the planning line or are a seam held for future implementation | Owner: "we should evaluate whether this is a blocker to the planning line, or a seam that we maintain for future implementation." |

# References

- [concept.md](../../planning/concept.md)
- [cryptography.md](../cryptography/cryptography.md)
- [blockchain.md](blockchain.md), `BS09`
