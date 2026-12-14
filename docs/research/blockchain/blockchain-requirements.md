# Blockchain Requirements

Confirmed by the owner, 2026-12-14: "PoL is the native token, so it moves. Otherwise, accepted."

## Gated Document

`technical_approach` (`docs/planning/technical-approach.md`). Owner, 2026-12-14: "Yes, presumably."

## Objective

Concept C06: "TorrentChain is an embodiment of Chain_PQ in blockchain.md. Chain_PQ was written to derive the requirements for a PQ blockchain adapter for ChainTorrent. We are now taking that exercise and seeing if we can describe an implementation path for the idealized embodiment." Owner, 2026-12-14: "This repo assumes it is going to try to build the Chain_PQ to enable ChainTorrent's 2nd stage."

## Requirements
| ID | Requirement | Reading | Source |
| --- | --- | --- | --- |
| R-pq-tx-auth | Native PQ transaction authentication, with no classical-key authorization bypass window, and affordable in-contract PQ signature verification (`ML-DSA-65`/`87` or equivalent). | Inherited launch-chain requirement. | `LC01`, cryptography-research-notebook.md |
| R-delivery-proof-verify | Affordable in-settlement contract verification of the PQ credential delivery proof, with envelope and proof bytes accessible to contract execution. | Inherited; sizes per `X25`/`S44`. | `LC02`, `X25`, `S44` |
| R-programmable-entitlements | Programmable contract state supporting delivery-gated entitlement tokens, payment locks, First Finder escrow, claims, live/retired parameter sets, aliases, grant queues, sidecar rules, and paginated views. | Inherited. | `LC03` |
| R-identity-width | Collision-resistant account and identity width meeting the target category; 64-byte non-scalar digests for commitments, content roots and addresses. | Inherited. | `LC04`, `S41`, `X32` |
| R-finality-tiers | Deterministic or bounded finality mapping onto `INCLUDED`, `SOFT`, `HARD`, `SETTLED` within interactive UX tolerances. | Inherited. | `LC05` |
| R-rpc-quorum-archive | Multiple independent RPC operators for quorum state reads, plus archive history access for calldata and event envelopes. | Inherited. | `LC06` |
| R-sponsorship | Contract accounts or native transaction sponsorship with per-settlement fees viable across a first-install dependency closure. | Inherited. | `LC07` |
| R-ingest-attestation | In-contract verification of upstream ingest attestations, or a non-deniable PQ-verifiable attestation bridge. | Inherited. | `LC08` |
| R-open-implementation | Open-source node and VM verifier implementation, public repository, public testnet. | Inherited, without `LC09`'s cross-chain migration clause (see N-base-migration). | `LC09` |
| R-replay-nonces | Replay protection keys only on explicit signed nonces and interval counters, never signature bytes. | Inherited. | `S42` |
| R-qrvm-substrate | `theQRL/go-qrl` (`QRVM`) is the presumptive VM and account reference substrate; no surveyed PQ chain is adopted turnkey. | Inherited. | `S43`, `S45`, `X27` |
| R-gate1-topology | Launch as a single logical shard with 64-byte `MMR` header ancestry and 512-bit Jellyfish/Sparse Merkle state proofs, prefix-keyed state and Layer-2 `Merkle-CRDT` DAG sync; shard split/merge and PQ-STARK `IVC` checkpoints held as V2 seams. | Owner decision. | Notebook `Log 12`, Gate 1 |
| R-gate2-consensus | No PoW or PoS before PoL is available; Era 1 runs `ML-DSA-87` `CometBFT` (`ABCI 2.0`) over a tokenless PoA/federated validator adapter, swapping via `ValidatorUpdate` to PoL in Era 2. | Owner decision. | Notebook `Log 12`, Gate 2 |
| R-gate3-register-gossip | `Hash-Card`s carry magnet-equivalent discovery, so no on-chain seeder maps; Layer 1 holds only consensus-requiring scarcity and anchor records; seeders and high-volume social threads run over Layer-2 DHT and `GossipSub` `Merkle-CRDT`. | Owner decision. | Notebook `Log 12`, Gate 3 |
| R-gate4-geo | No geo logic in Layer-1 consensus; Layer-2 geo-tags use subgroup-indecipherable PQ `MLS` encryption with PQ spatial ZKPs; geo UX stays Layer 3. | Owner decision. | Notebook `Log 12`, Gate 4 |
| R-phase-d-precompiles | Retain `0x02` `sha256hash`; disable `go-qrl` `0x01`, `0x04`, `0x05`, `0x07` on native `QRVM`. | Owner ratification. | Notebook `Log 21`, `BQ15`, `BS40` |
| R-phase-d-forex | Forex translator specified as `CT-FOREX-7683-V1`, held as a seam (concept R03). | Owner ratification; build deferred. | Notebook `Log 21`, `BQ16`, `BS41`; concept R03 |
| R-phase-d-mls | Layer-2 subgroup-private `MLS` standardizes on IETF `0x0022`. | Owner ratification. | Notebook `Log 21`, `BQ17`, `BS42` |
| R-phase-d-calibration | `Q15` analytic pre-calibration model and benchmark harness. | Owner ratification. | Notebook `Log 21`, `BQ19`, `BS44` |
| R-node-operators | Node operators collect gossip blocks to redistribute to their L2 listeners, collect L1 transactions and registrations to include in L1 block candidates they emit, and collect existing L1 blocks. | Owner statement. | Concept C07 |
| R-layers | Chain, network and UI stay distinct; social experience is UI-level but places requirements on earlier layers. | Owner statement. | Concept C01 |
| R-rust | Implementation in Rust. | Owner statement. | Concept C04 |

## Preferences, Concessions and Non-Goals
| ID | Topic | Disposition | Source |
| --- | --- | --- | --- |
| N-base-migration | Classical Stage 1 on `Base` and the `B_freeze` migration to `Chain_PQ` | Out of scope: ChainTorrent's | Owner, 2026-12-14: "This repo assumes it is going to try to build the Chain_PQ to enable ChainTorrent's 2nd stage. So that migration is in ChainTorrent, not TorrentChain." |
| N-native-token | Era-2 native token | Separate planning line | Concept P05 |
| N-era2-pol | Era-2 PoL "Envelope" launch set and governance pinning (`BQ18`, `BS43`) | Moves to the native-token planning line; Era 1 keeps only the `ValidatorUpdate` swap seam in R-gate2-consensus | Owner, 2026-12-14: "PoL is the native token, so it moves." |
| N-private-transactions | Private transactions and blocks | Seam; researched in `private-transactions` | Concept R02 |

## Open Interpretations
| ID | Interpretation | What is undecided | Question that settles it |
| --- | --- | --- | --- |

# References

- [concept.md](../../planning/concept.md)
- [blockchain-research-notebook.md](blockchain-research-notebook.md), `Log 12`, `Log 21`
- [cryptography-research-notebook.md](../cryptography/cryptography-research-notebook.md), `LC01`–`LC09`
- [cryptography-critical-path.md](../cryptography/cryptography-critical-path.md)
