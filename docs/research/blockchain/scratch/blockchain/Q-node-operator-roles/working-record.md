# Q-node-operator-roles — Working Record

Area: `blockchain/blockchain`. Question, as the [research queue](../../../blockchain-research-notebook.md#next-research-queue) states it: "How does `R-node-operators` (concept `C07`) map onto the construction? Which operator classes exist (admitted validator, full or archive node, selective node, Layer-2 relay), and which of them can emit an L1 block candidate under `R-gate2-consensus`'s Era-1 PoA engine? Can an operator outside the validator set emit a candidate that reaches L1, such as a transaction batch or an `ANS-104`-style bundle a proposer includes (`BS15`), without changing Gate 2?"

Required output: "The operator classes, with what each collects and emits. Each reading of "L1 block candidates they emit", with whether the construction meets it unchanged, with an added bridge, or only by changing `R-gate2-consensus`. Readings that narrow `R-node-operators` listed for the owner."

Step it bridges: step 12, Node-operator roles ([critical path](../../../blockchain-critical-path.md)). The queue states that this question reads the answer of `Q-pq-consensus-engine`. That question runs concurrently and has no answer yet (no scratchpad exists under `docs/research/blockchain/scratch/blockchain/` when this record was written). This record answers what it can without that answer and states, in [What depends on Q-pq-consensus-engine](#what-depends-on-q-pq-consensus-engine), each point that waits on it.

Requirements read: [blockchain-requirements.md](../../../blockchain-requirements.md) `R-node-operators`, `R-gate2-consensus`, and, as they bear on the answer, `R-layers`, `R-sponsorship`, `R-replay-nonces`, `R-gate3-register-gossip`, `R-finality-tiers`, `N-private-transactions`, `N-era2-pol`. Owner records: [concept.md](../../../../../planning/concept.md) `C07` (the source of `R-node-operators`), and, as context for the word "block", `UC05`, `UC06`, `US06`–`US09`, `C01`, `C02`, `OQ05`, `OQ08`.

## Reopening check

The notebook's settled reasoning (`BS01`–`BS44`, `S-era1-quota-without-pol`, `S-construction-scope`) and its exclusion ledger (`BX01`–`BX16`), and the critical path's Do Not Re-Propose table, were checked before any proposal. This record reopens none of them. In particular it proposes no PoW (`BX02`) and no PoS (`BX11`), keeps Era-1 validator power under the PoA `ValidatorRegistry` with `N = 21–64` (`BS19`, `BS34`), and keeps every Layer-2 record out of Layer-1 consensus (`BS11`, `BS24`, `BX06`, `BX08`). Where a reading of `C07` would need any of those changed, the record says so and hands the reading to the owner; it does not propose the change.

The private-transactions area's settled and excluded entries that this record relies on are cited from that area's notebook and from the `Q-seam-conditions` record, not re-derived: `S-private-part-outside-consensus`, `S-non-entitled-verification-is-structural`, `X-encrypted-consensus-block-body`, and the proposed `X-l1-validates-private-body`.

## Statement classes used here

Each claim is marked as one of three kinds, kept apart as the [evidence](../../../../../agents/standards/planning/research/evidence.md) standard requires:

- **Source:** what a fetched primary source states, or what the existing position states, cited by evidence entry, capture and line, or identifier.
- **Deduction:** what this record derives from sources, naming them.
- **Composition:** a proposed combination no single source states.

## Sources and access

All reads and fetches on 2026-12-14.

### Existing position, read at the cited sections

- [blockchain-requirements.md](../../../blockchain-requirements.md), in full.
- [blockchain-critical-path.md](../../../blockchain-critical-path.md), in full; step 12 and the Open Obligations entry for this question.
- [blockchain-research-notebook.md](../../../blockchain-research-notebook.md): Purpose and authority; Baseline constraints; Settled reasoning `BS01`–`BS44`, `S-era1-quota-without-pol`, `S-construction-scope`; Exclusion and deferral ledger `BX01`–`BX16`; Next research queue; evidence rows `BE13`, `BE14`, `BE24`, `BE25`, `BE58`, `BE68`, `BE73b`, `BE74`, `BE75`.
- [blockchain.md](../../../blockchain.md) (no version field) at: Three-Layer Architectural Firewall; Consensus and Ordering Invariants; Core Philosophy; Terminology (Objects, Roles); Two-Era Non-PoW / Non-PoS BFT Consensus; Transaction Format, Two-Stage Mempool, and Witness Segregation; ContentRegistry; Multi-Root Block Header; Compact Block Relay and Layer-2 Gossip; Protocol and Lifecycle Flow, Phases 2–4.
- [concept.md](../../../../../planning/concept.md), in full.
- The private-transactions area, read only: [Q-seam-conditions working record](../../private-transactions/Q-seam-conditions/working-record.md) at Sources, the entries `SC-public-acceptance`, `SC-no-body-dependence`, `SC-operator-block-header`, `SC-attestation-scope`, the acceptance-check table, Dropped and excluded, Answer, and What the evidence does not settle; [private-transactions-research-notebook.md](../../../private-transactions-research-notebook.md) at `S-non-entitled-verification-is-structural`, `C-group-encrypted-mesh-block`, and the `Q-private-block-object` answer (readings B, C, D).
- `docs/research/cryptography/` was not opened; nothing here rests on it beyond what the blockchain files cite.

### Primary sources fetched for this record

Every text was fetched from `raw.githubusercontent.com`. Commit identifiers were not resolved (the GitHub API was not used), so each is identified by repository, branch, path, size, and the first 16 hex digits of its sha256; the capture is byte-identical to the fetched text.

| ID (proposed) | Identity and version | Capture | Passages examined | Level |
| --- | --- | --- | --- | --- |
| `E-cometbft-proposer-selection` | CometBFT specification, "Proposer Selection Procedure", `cometbft/cometbft` branch `main`, `spec/consensus/proposer-selection.md` (323 lines, 15,185 bytes, sha256 `b4a06738866bfe59`) | new: [cometbft-spec-consensus-proposer-selection.md](../../../papers/cometbft-spec-consensus-proposer-selection.md) | introduction (lines 5–11); R1 Determinism and R2 Fairness (lines 18–37); Basic Algorithm (lines 39–70); validator-set changes and centering (lines 130–140) | reviewed |
| `E-cometbft-nonvalidator-node` | CometBFT documentation, "Using CometBFT", `cometbft/cometbft` branch `v0.38.x`, `docs/core/using-cometbft.md` (571 lines, 19,329 bytes, sha256 `149933d23f6d26af`) | new: [cometbft-v0.38.x-docs-core-using-cometbft.md](../../../papers/cometbft-v0.38.x-docs-core-using-cometbft.md) | adding nodes (lines 405–409); Seed (lines 413–422); Adding a Non-Validator (lines 472–479) | reviewed |
| `E-cometbft-validators-doc` | CometBFT documentation, "Validators", `cometbft/cometbft` branch `v0.38.x`, `docs/core/validators.md` (101 lines, 8,310 bytes, sha256 `c697faf265355785`) | new: [cometbft-v0.38.x-docs-core-validators.md](../../../papers/cometbft-v0.38.x-docs-core-validators.md) | introduction and Becoming a Validator (lines 5–30); sentry node layout and configuration (lines 32–90); Validator keys (lines 92–101) | reviewed |
| `E-cometbft-blocksync` | CometBFT documentation, "Block Sync", `cometbft/cometbft` branch `v0.38.x`, `docs/core/block-sync.md` (49 lines, 1,929 bytes, sha256 `78e9d8459c51f0ae`) | new: [cometbft-v0.38.x-docs-core-block-sync.md](../../../papers/cometbft-v0.38.x-docs-core-block-sync.md) | whole text | reviewed |
| `BE68` (existing) | CometBFT specification, "Methods" of `ABCI++`, `spec/abci/abci++_methods.md`; the existing capture | existing: [cometbft-abci++_methods.md](../../../papers/cometbft-abci++_methods.md) | `PrepareProposal` request, response, and usage (lines 312–385); when it is called (lines 387–418); `ProcessProposal` usage (lines 443–465) | reviewed, for these two methods |
| `E-cometbft-adr111` (private-transactions area) | CometBFT "ADR 111: `nop` Mempool", as that area registers it | existing: [cometbft-adr-111-nop-mempool.md](../../../papers/cometbft-adr-111-nop-mempool.md) | Context (lines 19–60); Proposal (lines 113–121); Alternative Approaches 4 (lines 134–141); Detailed Design opening (lines 146–150) | reviewed, for the interface it documents |
| `E-builder-specs-bellatrix` | Ethereum, "Bellatrix -- Builder Specification", `ethereum/builder-specs` branch `main`, `specs/bellatrix/builder.md` (399 lines, 14,481 bytes, sha256 `262d4445748d4e41`) | new: [ethereum-builder-specs-bellatrix-builder.md](../../../papers/ethereum-builder-specs-bellatrix-builder.md) | `BuilderBid`, `SignedBuilderBid` (lines 93–108); Building and Bidding (lines 249–301); Revealing the `ExecutionPayload` (lines 349–381) | reviewed, as a precedent only |
| `E-block-sdk-lanes` | Skip, Block SDK, `skip-mev/block-sdk` branch `main`: `abci/README.md` (222 lines, 10,550 bytes, sha256 `9807f9f1865e4315`) and `lanes/mev/README.md` (266 lines, 9,229 bytes, sha256 `0566ba43277f3ccc`); the repository README states the project is no longer maintained | new: [skip-block-sdk-abci-README.md](../../../papers/skip-block-sdk-abci-README.md), [skip-block-sdk-lanes-mev-README.md](../../../papers/skip-block-sdk-lanes-mev-README.md) | abci: lanes and `PrepareProposal` (lines 7–37), Proposal Verification (lines 128–138); mev: `MsgAuctionBid` and bundled transactions (lines 63–72), custom `CheckTx` verifying "the bid transaction and all of the bundled transactions" (lines 236–241) | reviewed, as a precedent only; code not read |
| `BE58` (existing, now captured) | Arweave, "ANS-104: Bundled Data v2.0 - Binary Serialization", Status: Standard, `ArweaveTeam/arweave-standards` branch `master`, `ans/ANS-104.md` (254 lines, 12,437 bytes, sha256 `cde0318b93938db5`) | new: [arweave-ans-104.md](../../../papers/arweave-ans-104.md); `BE58` registered the text without a capture | Abstract and Motivation (lines 5–22); DataItem format (lines 54–75); signature and id (lines 175–187); Verifying a DataItem (lines 207–222); Nested bundle (lines 229–238) | reviewed |
| `E-gossipsub-v1-0` | libp2p, "gossipsub v1.0", `libp2p/specs` branch `master`, `pubsub/gossipsub/gossipsub-v1.0.md` (543 lines, 24,792 bytes, sha256 `aa70d4b59d6f8193`); `BE74` registers the v1.1 extensions built on it | new: [libp2p-gossipsub-v1.0.md](../../../papers/libp2p-gossipsub-v1.0.md) | flooding and its limits (lines 80–109); the gossiping mesh router (lines 111–147) | reviewed |

### Not available, and what is missing

- **The answer of `Q-pq-consensus-engine`.** Not yet written. Which engine runs under `ABCI 2.0`, and whether it keeps the `PrepareProposal` and `ProcessProposal` semantics, non-validator full nodes, block sync, and a replaceable mempool that the sources above document for CometBFT, is that question's to establish. The points of this record that wait on it are listed in [What depends on Q-pq-consensus-engine](#what-depends-on-q-pq-consensus-engine).
- **A Rust engine's application interface.** Not fetched: the Rust engine is a candidate of `Q-pq-consensus-engine`, and examining it here would duplicate that question's work.
- **The node-operator block.** The existing position defines no block a node operator emits under `UC05`/`UC06` (`Q-seam-conditions`, What the evidence does not settle). This record does not define it; it checks the candidates below against the three seam conditions that bind its definition.
- **Refused hosts.** No text from `arxiv.org`, `eprint.iacr.org`, `rfc-editor.org`, `datatracker.ietf.org`, or NIST was needed. Nothing in this record rests on a text from those hosts; no gap arises from the refusal.
- **Skip Block SDK documentation site.** The Block SDK READMEs point to `docs.skip.money` for "How it Works"; that site was not fetched, and the Block SDK code (`abci.go`, `block/base/abci.go`) was not read. The precedent is cited only for what its READMEs state.
- **Measured costs.** No source measures the latency or bandwidth of carrying an operator's candidate to a proposer; every cost below is analytic.

## What the sources claim

Labels P (existing position) and T (third-party sources) are cited by the sections below.

### Existing position

- **P1, the owner's statement.** `C07`: "Node operators are doing multiple things: Collecting gossip blocks to redistribute to its listeners in L2, collecting L1 transactions and registrations to include in L1 block candidates they emit, and collecting existing L1 blocks." `R-node-operators` restates it with "Owner statement" as its reading.
- **P2, Gate 2.** `R-gate2-consensus`: "No PoW or PoS before PoL is available; Era 1 runs `ML-DSA-87` `CometBFT` (`ABCI 2.0`) over a tokenless PoA/federated validator adapter, swapping via `ValidatorUpdate` to PoL in Era 2." `BS19` and blockchain.md (Two-Era BFT Consensus) set Era 1 at `N = 21–64` validators under an on-chain `ValidatorRegistry` with "`≥ 2/3` supermajority admission/eviction" and "`EIP-225`-style `1-in-(N/2 + 1)` proposer anti-monopoly rotation"; `BS34` caps each operator below `1/3` of the power and at most one seat per proposer window.
- **P3, the roles the existing position names.** blockchain.md, Terminology, Roles: **Validator** ("proposes blocks, executes deterministic `QRVM` transitions and precompiles, signs `CometBFT` votes"); **Archive / Quorum RPC Operator** ("retains full `CT-JMT-512` state, `MMR` peaks, `receipts_root_64B` event logs, and indexed `E_n` settlement history"); **Sponsor / Relayer** ("co-signs or funds onboarding, `ANS-104`-style bundled metadata, and free-path grant fulfillments", and "cannot alter signed intent payloads"); **Swarm Seeder (Layer 2)**.
  The Multi-Root Block Header section adds node tiers: "*Selective-Interest Nodes* hold `< 4 KiB` of active root peaks + owned `CT-JMT-512` branches; *Pruned Full Validators* drop `π` witnesses past the rolling `HARD` window; *Quorum Archive Operators* retain complete `(contract, token_id, interval_index) → E_n` and `receipts_root_64B` event indices." No "node operator" role and no non-validator full node is named (deduction from the full read of Terminology and the header section).
- **P4, bundles already exist.** blockchain.md, Transaction Format: the chain "supports per-tx `Sponsorship Envelope`s ..., account-level `QuotaAllowance`s ..., and `ANS-104`-adapted relayer record bundles (`id` computed over unsigned payload per `X33`)". `BS15` composes `ANS-104` "third-party fee-sponsored DataItem bundling" into the record envelope; `BE58` notes that `id = SHA256(sig)` "must be adapted to unsigned `id` on `Chain_PQ` per `X33`".
- **P5, ingress.** Phase 2: "Receiving nodes validate transaction size (`≤ 1.5 MiB`), nonce freshness, fee/sponsor balance, and `ML-DSA-87` sender/sponsor signatures before admitting the transaction to the propagation pool"; the registrations `C07` names are transactions of this kind ("`T1`–`T4`, First Finder registration, or `CT-CLAIM-VOUCHER-V1` claim", Phase 2 step 1; `ContentRegistry` `Hash-Card` registration, `BS35`).
- **P6, proposal and commit.** Phase 3: "The `ABCI 2.0` `PrepareProposal` proposer assembles transactions within 3D vector limits ... and broadcasts a `< 12 KiB` `CT-CompactBlock`"; validators verify and vote; "at `> 2/3` quorum, the block attains `HARD` finality".
- **P7, Layer-2 gossip.** `BS24` and blockchain.md (Layer-2 Social `Merkle-CRDT` Gossip): non-consensus `CT-METAREF-V1` records "sync asynchronously across `/chaintorrent/meshsub/1.1.0` (`libp2p GossipSub v1.1` ...) as join-semilattice `Merkle-CRDT` DAGs ... without touching Layer-1 consensus". `BS11` places commutative records in the `Merkle-CRDT` overlay and 1:1 transfers under the quorum.
- **P8, Era-1 sponsorship.** `S-era1-quota-without-pol`: "In Era 1, free-path quota credits are allocated to authorized relayers (`BS22`), which sponsor users through per-transaction envelopes and account allowances (`BS06`)."
- **P9, the seam conditions.** The `Q-seam-conditions` record (private-transactions area) states three conditions on "whatever object the first implementation defines as the block a node operator emits (`UC05`, `UC06`, `C07`)": `SC-operator-block-header` (a signed header readable while the body may be ciphertext; back-links that can target an unreadable body; "merge and linking rules that read only header fields"); `SC-no-body-dependence` ("no Layer 1 validity rule depends on the availability, decryptability, or contents of any object outside Layer 1 ... validators check the link's form, never the linked body"); `SC-attestation-scope` ("an attestation record states what was verified: inclusion and public checks only, header structure only, or contents"). It records the operator block as "undefined in the existing position".

### Third-party sources

- **T1, only the proposer prepares the block.** `BE68` ([methods](../../../papers/cometbft-abci++_methods.md), lines 387–395): "When a validator _p_ enters consensus round _r_, height _h_, in which _p_ is the proposer ... CometBFT collects outstanding transactions from _p_'s mempool ... _p_'s CometBFT creates a block header ... calls `PrepareProposal`".
- **T2, the proposer's application may add transactions from anywhere.** `BE68` (lines 344–355, 398–410): "The Application _can_ modify the raw proposal: it can reorder, remove or add transactions"; "If the Application wants to add a new transaction to the proposed block, then the Application includes it in `PrepareProposalResponse.txs`. CometBFT will not add the transaction to the mempool"; the application may "modify transactions (e.g. aggregate them)", which "compromises client traceability, unless it is implemented at the Application level"; "CometBFT does NOT provide any additional validity checks (such as checking for duplicate transactions)" (line 380); "The implementation of `PrepareProposal` MAY be non-deterministic" (line 384); the application "MUST remove transactions" so that `max_tx_bytes` is respected (lines 367–376).
- **T3, validity is a deterministic function of the block.** `BE68` (lines 459–462): "The implementation of `ProcessProposal` MUST be deterministic. Moreover, the value of `ProcessProposalResponse.status` MUST **exclusively** depend on the parameters passed in the `ProcessProposalRequest`, and the last committed Application state"; and applications "SHOULD always set `ProcessProposalResponse.status` to `ACCEPT`, unless they _really_ know what the potential liveness implications of returning `REJECT` are" (lines 463–464).
- **T4, proposers are drawn from the validator set.** `E-cometbft-proposer-selection` (lines 7–11, 39–47): the procedure chooses "a round proposer" and "runs with the same validator set at each round"; it is "a weighted round-robin algorithm" in which "first in the queue becomes the proposer: select the validator with highest priority"; R1 requires every honest validator to compute the same proposer for each `(h, r)`; R2 requires each validator to be elected with frequency "f(v) ~ VP(v) / P".
- **T5, non-validators follow but do not make blocks.** `E-cometbft-nonvalidator-node` (lines 405–409): one can "add a new non-validator node, who will not participate directly, but will verify and keep up with the consensus protocol"; (lines 476–479) without peers "the node won't make any blocks, because it's not a validator". `E-cometbft-validators-doc` (lines 14–16, 26–30): "the set of validators is permissioned/curated by the ABCI application", and one becomes a validator only in genesis or when "The ABCI app responds to the FinalizeBlock message with changes to the existing validator set"; the sentry layout (lines 32–90) puts public-facing non-validator nodes in front of a validator that "does not have a public IP address". `E-cometbft-blocksync` (lines 9–28): a node catching up downloads blocks and checks "the merkle tree of validators" rather than running consensus gossip.
- **T6, transactions may bypass the engine's mempool.** `E-cometbft-adr111` (lines 113–121): under the `nop` mempool, "the application running on the proposer validator will add transactions it received using the appchains's own mechanism via `PrepareProposal`"; (lines 146–150) this "can already be achieved with an unmodified CometBFT since `v0.37.x`".
- **T7, a third party builds, the proposer signs.** `E-builder-specs-bellatrix` (lines 251–257): "The builder builds execution payloads for registered validators and submits them to an auction that happens each slot. When a validator goes to propose, they select the winning `SignedBuilderBid` ... The builder only reveals the full execution payload once they receive a valid `SignedBlindedBeaconBlock`"; `is_eligible_for_bid` (lines 271–301) bids only for the slot's proposer; "The proposer MUST accept at most one bid for a given `slot`. Otherwise, the builder can produce a `ProposerSlashing`" (lines 361–363).
- **T8, a proposal assembled from lanes, verified lane by lane.** `E-block-sdk-lanes` (abci README, lines 9, 29–37): "Each block proposal built by the Block SDK enforces that a block is comprised of contiguous sections of transactions that belong to a single lane", built in `PrepareProposal`; (lines 130–138) in `ProcessProposal` "each lane will verify the transactions that belong to it", and "If any of the lanes fail during `ProcessLane`, the entire proposal is rejected". (mev README, lines 63–72, 236–241): bidders submit "a transaction ... that includes a single `MsgAuctionBid`", and a custom `CheckTx` verifies "the bid transaction and all of the bundled transactions before inserting the bid transaction into the mempool".
- **T9, bundles keep each item's signer.** `BE58` ([ANS-104](../../../papers/arweave-ans-104.md), lines 7–11, 17–18): "Bundled data is a way of writing multiple independent data transactions (referred to as DataItems in this document) into one top level transaction", and bundling allows "delegation of payment for a DataItem to a 3rd party, while maintaining the identity and signature of the person who created the DataItem"; (line 187) "The id of the DataItem, is the SHA256 digest of this signature"; (lines 209–214) a DataItem is valid iff its id matches the signature and the signature matches the owner's key; (lines 229–238) bundles nest, and "Any nested bundle should be traceable to a base layer Arweave Transaction".
- **T10, gossip relays to subscribed mesh peers.** `E-gossipsub-v1-0` (lines 117–121): "gossipsub peers form an overlay mesh, in which each peer forwards messages to a subset of its peers, rather than all known peers in a topic. The mesh is constructed by peers as they join a pubsub topic"; (lines 142–147) metadata gossip reaches peers outside the mesh, and "the mesh members" are the "full message" peers.

## What depends on Q-pq-consensus-engine

`Q-pq-consensus-engine` decides which engine runs beneath `ABCI 2.0` (stock `CometBFT`, a fork, or a Rust engine with the same protocol and interface). T1–T6 are CometBFT texts. Each point below holds for stock CometBFT from those texts, and must be confirmed for whichever engine that question finds (deduction from the question's scope in the [queue](../../../blockchain-research-notebook.md#next-research-queue)):

| ID | Point this record relies on | Holds for stock CometBFT | What the engine answer must confirm | Effect on this answer if it fails |
| --- | --- | --- | --- | --- |
| D1 | Only a validator selected for the round proposes, and proposer selection is deterministic over the validator set (T1, T4) | yes | the engine's proposer rule, and whether it is weighted round-robin as in T4 or a rule the application sets | none on which operators can propose: Gate 2's PoA set still bounds the proposers. Changes only the proposer-rotation reasoning in case CS4. |
| D2 | The proposer's application can add transactions it received outside the engine's mempool (T2, T6) | yes, since `v0.37.x` | that the engine's proposal hook lets the application return an arbitrary transaction list within the size limit | `C-operator-bundle-carriage` still works through the engine's mempool (an ordinary transaction); `C-operator-candidate-lane` needs this hook and fails without it. |
| D3 | Validity is a deterministic function of the proposed block and the last committed state (T3) | yes | that the engine's validity hook has the same exclusivity | if a hook could consult outside data, `SC-no-body-dependence` would need an explicit rule instead of following from the interface. |
| D4 | Non-validator full nodes follow consensus and sync blocks (T5) | yes | that the engine has a non-validator mode and a block-sync path, over the post-quantum transport `BS24` assumes | the "collecting existing L1 blocks" clause would need a separate follower; the class table's full and archive rows depend on it. |
| D5 | Block and transaction size limits (`max_tx_bytes`, T2) bound a candidate | yes | the engine's block and message size limits against `BS22`'s `≤ 8 MiB` witness ceiling and `1.5 MiB` transactions | a candidate larger than the limit is trimmed or split; no reading changes. |
| D6 | The L1 block hash an operator's link or attestation names is the engine's header hash | yes for the form; the width is `Q-pq-consensus-engine`'s finding on header hashing | the header-hash width (64-byte per `R-identity-width`) | an operator block linking an L1 block by a 32-byte hash would fail `R-identity-width`; this record's candidates name L1 blocks by the 64-byte `ancestry_mmr_root_64B` or a 64-byte header hash only. |

No point in the table changes which readings of `C07` the construction meets; D2 alone decides whether the second candidate is available. The answer below is therefore stated for any engine that keeps T1–T6, with D2 marked where it matters.

## The operator classes

`C07` names one actor, the node operator, "doing multiple things" (P1). The existing position names roles, not operators (P3). The classes below are the roles a node operator can run; one operator may run several at once, and `C07`'s three activities fall on different roles (deduction from P1, P3).

| Class | Basis | Collects | Emits | Can emit an L1 block? |
| --- | --- | --- | --- | --- |
| K1 Admitted validator | P2, P3 (Validator); T1, T4 | L1 transactions and registrations from its mempool (P5) or from an application channel (T6); proposals and votes of the round; vote extensions | when selected for `(h, r)`: the proposal, a block it assembles in `PrepareProposal` (T1, T2); in every round: `ML-DSA-87` prevotes and precommits (P2) | yes, only when it is the round's proposer (T1, T4); at `N = 21–64` and equal power, about once per `N` heights when each height decides in its first round (deduction from T4 R2) |
| K2 Non-validator full node (including a sentry) | T5; not named in P3 | every committed L1 block, by consensus gossip or block sync (T5); L1 transactions, which it checks at ingress and relays (P5) | relayed transactions and blocks; RPC answers if it serves them | no: "the node won't make any blocks, because it's not a validator" (T5) |
| K3 Quorum archive / RPC operator | P3 (Archive / Quorum RPC Operator; Quorum Archive Operators) | every L1 block, with `E_n`, receipts, and state history | `ct_getProof`, `ct_getEvents`, archive lookups; relayed transactions | no; it is a K2 that retains more (deduction from P3, T5) |
| K4 Selective-interest node | P3 (Selective-Interest Nodes); `BS34` (`EpochValidatorSetCheckpoint`) | L1 headers, root peaks, owned `CT-JMT-512` branches; checkpoints for offline header verification | locally verified reads; relayed headers on a physical mesh (`BS34`) | no |
| K5 Sponsor / relayer | P3 (Sponsor / Relayer); P4; P8 | users' signed intents and registrations | L1 transactions: per-transaction sponsorship envelopes, allowance-funded transactions, and `ANS-104`-adapted bundles (P4) | no; it emits transactions a proposer may include (T2) |
| K6 Layer-2 relay | P7; T10; `BE74` | `CT-METAREF-V1` records and `Merkle-CRDT` DAG nodes on the topics it subscribes to (`US06`: sources "by specific identity or abstract type") | the same records forwarded to its mesh peers on those topics (T10) | no; Layer 2 is outside consensus (P7) |
| K7 Swarm seeder | P3 (Swarm Seeder) | encrypted content pieces | pieces over QUIC or mesh | no; not part of `C07`, listed only to separate it from K6 |
| K8 Operator-block emitter (`UC05`, `UC06`) | P9; concept `UC05`, `UC06`, `US07`–`US09` | blocks, gossip, transactions and registry events from chosen sources, which it verifies | a block "into the mesh" that links verified blocks and carries its signed attestations | undefined in the existing position (P9); the readings below place it |

**`C07` mapped onto the classes (deduction):**

- "Collecting gossip blocks to redistribute to its listeners in L2" is K6. "Gossip blocks" are read as the `Merkle-CRDT` DAG nodes and `CT-METAREF-V1` records of P7, and "its listeners" as the peers subscribed to the topics the operator relays (T10). The construction meets this clause unchanged (`BS11`, `BS24`, `BE74`; T10).
- "Collecting existing L1 blocks" is K2, K3, or K4, according to how much history the operator keeps. The construction meets it unchanged for stock CometBFT (T5; `BS23`, `BS34`), subject to D4.
- "Collecting L1 transactions and registrations to include in L1 block candidates they emit" is met unchanged for K1, and only when K1 is the proposer (T1, T4). For any operator outside the validator set it depends on what "L1 block candidates they emit" names, which the next section takes reading by reading.

## Readings of "L1 block candidates they emit"

`C07` does not say who may emit a candidate, what object a candidate is, or whether emitting it gives any right of inclusion (deduction from P1). Six readings follow from those three openings. Each is tested against `R-gate2-consensus` (P2) and the sources T1–T6; the disposition says whether the construction meets the reading unchanged, with an added bridge, or only by changing `R-gate2-consensus`.

| Reading | Who emits | What the candidate is | Disposition | Narrows `R-node-operators`? |
| --- | --- | --- | --- | --- |
| A, the proposer's block | K1 only | the block K1 assembles in `PrepareProposal` when it is the round's proposer | **met unchanged** (T1, T2, T4; P6) | yes: only the `21–64` admitted validators emit candidates; every other operator only collects |
| B, a signed bundle | any operator, acting as K5 | one L1 transaction carrying the L1 transactions and registrations it collected, each still signed by its own sender, the whole signed by the operator | **met with an added bridge** that the existing position nearly holds (P4): `C-operator-bundle-carriage` | yes, in the object: "block candidate" read as a bundle of block content, not a block |
| C, an offered block body | any operator | an ordered list of L1 transactions, offered to the round's proposer as its block or as a contiguous section of it | **met with an added bridge**: `C-operator-candidate-lane`; needs D2 | no, if "emit" means offering the candidate to the proposer; the proposer still decides (T2, T7) |
| D, the operator's mesh block | any operator, as K8 | the operator's own mesh block (`UC05`, `UC06`), whose body holds the collected L1 transactions and registrations with links and attestations | **met with added bridges**: the L1 content reaches L1 by reading B or C; the mesh block stays a Layer-2 object, at most anchored on L1 as an opaque commitment (P9) | no, beyond what B or C narrows; the mesh-block format is the gated document's to define under P9 |
| E, a block that becomes L1 by being emitted | any operator, admitted or not | an L1 block that consensus may decide although its author is not an admitted validator | **only by changing `R-gate2-consensus`**: the Era-1 proposers are the PoA validator set (P2; T1, T4, T5); proposed exclusion `X-non-validator-l1-proposer-era1` | it does not narrow; it widens Gate 2 |
| F, every operator admitted | every operator, by admission as K1 | as A | **met unchanged up to the settled bound**: admission is governed (P2; T5 "permissioned/curated by the ABCI application"), but `BS19` and `BS34` fix `N = 21–64` and blockchain.md sets `N_max = 100` per shard for the `ML-DSA-87` vote budget (`BS03`); beyond it, the settled entries change | yes for any operator population above the bound; otherwise reduces to A |

### Reading A, the proposer's block

- **Source.** The proposer is "a validator _p_" for whom CometBFT "creates a block header" and calls `PrepareProposal` (T1); the proposer is selected from the validator set by a deterministic weighted round-robin (T4). Era 1's validator set is the PoA `ValidatorRegistry` (P2).
- **Deduction.** An admitted validator collects L1 transactions and registrations through its mempool (P5) and emits them in its proposal when selected. With equal power at `N = 21–64`, each validator proposes about once per `N` heights (T4 R2). Nothing is added or changed. Only admitted validators emit candidates; for every other operator, `C07`'s second activity is not met.

### Reading B, a signed bundle

- **Source.** The existing position already supports "`ANS-104`-adapted relayer record bundles (`id` computed over unsigned payload per `X33`)" (P4), and gives the Sponsor / Relayer role the power to co-sign or fund "`ANS-104`-style bundled metadata" without altering "signed intent payloads" (P3). `ANS-104` bundles carry "multiple independent data transactions" in one top-level transaction while "maintaining the identity and signature of the person who created the DataItem" (T9). The proposer's application can include any transaction (T2).
- **Deduction.** Any operator that acts as K5 can emit such a bundle as an ordinary L1 transaction: it passes Stage A at ingress (P5) like any transaction and reaches L1 when a proposer includes it. No Gate 2 rule is touched: the validator set, its power, and the proposer are unchanged (P2, T1). What the existing position does not state is that a bundle may carry full L1 transactions and registrations (with their own nonces, sponsorship, and `txid`s) rather than only "record bundles" and "bundled metadata"; nor how each inner transaction's receipt and replay protection are kept. Those are the bridge `C-operator-bundle-carriage` adds.
- **What it narrows.** The object `C07` calls an "L1 block candidate" becomes a bundle of block content. Whether that reading is what the owner means is listed for the owner.

### Reading C, an offered block body

- **Source.** The proposer's application may "reorder, remove or add transactions", add transactions it did not receive through the mempool, and do so non-deterministically (T2, T6). A third-party builder outside the validator set can build a block's whole execution payload for the slot's proposer, which the proposer adopts by signing (T7). A proposal can be built from contiguous lane sections, each verified by its own rule in `ProcessProposal` (T8).
- **Deduction.** Any operator can assemble an ordered list of collected L1 transactions and offer it to the round's proposer. The proposer may adopt it as its whole proposal or as one contiguous section, and validators check the result with the same deterministic `ProcessProposal` rules as any proposal (T3). The proposer, an admitted validator, still signs the proposal (T1), so Gate 2 is unchanged. Unlike T7, no blinding is possible here: `PrepareProposal` returns the transaction list itself (T2), so the operator reveals the candidate to the proposer before adoption, and the proposer may take its transactions without adopting the candidate (deduction from T2; the payload-withholding step of T7 has no counterpart). This is the bridge `C-operator-candidate-lane`.
- **What it narrows.** Nothing in who may emit. The operator gains no right of inclusion: adoption is the proposer's choice, as it is in T7 and T8.

### Reading D, the operator's mesh block

- **Source.** The concept's use cases have node operators "emit new blocks into the mesh for others to collect" (`UC06`) and "include links to those verified blocks in my own blocks" (`UC05`). The existing position defines no such block (P9). Layer-2 records merge "without touching Layer-1 consensus" (P7), and an L1 record may link an outside object only as an opaque commitment whose body validators never check (P9, `SC-no-body-dependence`).
- **Deduction.** If the "L1 block candidate" of `C07` is the operator's own mesh block of `UC05`/`UC06`, two things are needed. First, the L1 transactions and registrations it carries must reach L1 through a proposer, which is reading B or C: a Layer-2 block cannot itself be decided by L1 consensus without becoming reading E. Second, the mesh block must have a format, which the gated document defines under the three seam conditions (P9). The construction can then carry `UC05` links and `UC06` attestations in Layer 2, and anchor a mesh block's header hash on L1 as a `CT-METAREF-V1` record (`BS15`) when an operator wants an on-chain timestamp. No Gate 2 rule is touched.
- **What it narrows.** Nothing beyond B or C, whichever carries the L1 content.

### Reading E, a block that becomes L1 by being emitted

- **Source.** The proposer is chosen from the validator set (T4); a non-validator "won't make any blocks, because it's not a validator" (T5); validators are those in genesis or added by the application through `FinalizeBlock` (T5). Era 1's set is the PoA `ValidatorRegistry` (P2), and the existing position excludes PoW (`BX02`) and PoS (`BX11`) before PoL.
- **Deduction.** For a block emitted by an operator outside the set to be decided as an L1 block, either the engine must accept proposals from outside the validator set, or each emitting operator must be admitted. The first changes `R-gate2-consensus`'s "PoA/federated validator adapter" into an open proposer rule, which needs a Sybil-resistance basis; the only bases the existing position names are PoA admission, which is reading F, and PoL, which `N-era2-pol` moves out of this area. The construction cannot meet reading E without changing `R-gate2-consensus`. The failed instance is proposed as `X-non-validator-l1-proposer-era1`.

### Reading F, every operator admitted

- **Source.** Validators are "permissioned/curated by the ABCI application" (T5); Era 1 admits by `≥ 2/3` supermajority (P2). `BS19` and `BS34` set `N = 21–64`; blockchain.md sets `N_max = 100` per shard, the bound at which `LastCommit ≈ 459 KiB` and `2.0 s` finality still hold (`BS03`, `BS19`).
- **Deduction.** Admitting every node operator as a validator meets `C07` through reading A for as many operators as the bound allows. For a larger operator population it would change settled entries (`BS19`, `BS34`) and the analytic finality budget behind `R-finality-tiers`, which this record does not propose. Gate 2's wording is not changed by admitting more validators, but the settled parameters are. Who the Era-1 validators are is an open owner question already (`OQ05`: "Open question.").

### Inclusion is never guaranteed under readings B, C, and D

- **Source.** `ProcessProposal`'s status depends "exclusively" on the request and "the last committed Application state" (T3); `PrepareProposal` is the proposer's and may be non-deterministic (T2).
- **Deduction.** No validity rule can make a proposer include a candidate it received off chain, because that candidate is neither in the request nor in committed state; a rule rejecting proposals that omit it would break T3. A candidate therefore reaches L1 only when some proposer chooses to include it. Since Era 1 rotates proposers through all admitted validators (T4) and keeps every operator below `1/3` of the power (P2), a candidate refused by one proposer can be offered to the next (case CS4 below). Whether `C07` requires guaranteed inclusion is not stated, and is listed for the owner.

## Candidates

Both candidates are compositions: no single source states either one for a post-quantum PoA chain. Neither touches the validator set, its power, the proposer rule, or the vote (P2, T1, T4).

### C-operator-bundle-carriage

- **Source.** Composition over the existing position's `ANS-104`-adapted relayer bundles (P4, `BS15`) and the Sponsor / Relayer role (P3); `ANS-104` (T9) for independent, separately signed items carried in one paid transaction; the Block SDK MEV lane (T8) as precedent for checking a carrier and "all of the bundled transactions" at `CheckTx`; `PrepareProposal` (T2) for inclusion; `X33`, `BS08` and `S42` for identifiers and replay.
- **Mechanism.** The operator collects signed L1 transactions and registrations from the sources it follows, each carrying its own signer, explicit nonce, and fee path (sponsorship envelope or allowance), and runs Stage A on each (P5). It writes one carrier transaction holding: its 64-byte principal, its own explicit nonce, a typed attestation scope (`SC-attestation-scope`), the ordered inner transactions byte for byte, and optionally a 64-byte commitment to its mesh block (reading D). The carrier's `txid` is computed over its unsigned fields (`X33`), and the operator signs it with `ML-DSA-87`.
  The carrier enters the L1 mempool like any transaction; a proposer includes it (T2). At execution the carrier's signature and nonce are checked, then each inner transaction is executed as if it were top-level, under its own signature, nonce, and fee path, and receives its own receipt keyed by its own `txid`. An inner failure (for example a nonce already spent) fails that inner transaction only; the carrier stands, as `ANS-104` items are "independent" (T9).
- **Assumptions.** Inner transactions keep `txid`s over their unsigned intent, so the same transaction submitted alone and inside a carrier has one identity and its nonce admits it once (`X33`, `S42`); the application, not the engine, removes duplicates, since CometBFT "does NOT provide any additional validity checks (such as checking for duplicate transactions)" (T2). Each inner transaction's envelope commits under `tx_envelope_root_64B` as its own leaf, so `ct_getEvents` and archive lookups find it without knowing the carrier (composition, answering T2's traceability warning and T9's `bundledIn` traceability). A carrier fits `txMaxSize ≥ 1.5 MiB` (`S44`), so a carrier holds many registrations but at most one `T3` settlement of the larger sizes. In Era 1, the carrier's own metered overhead is paid from a quota allocation (P8), so an operator emitting carriers holds a relayer allocation, or its carriers are funded by a sponsor that does.
- **Participants and lifecycle.**

| Event | Sender or registrant | Operator (K5 or K8) | Relaying nodes (K2, K3) | Proposer (K1) | Other validators (K1) | Archive (K3) and readers |
| --- | --- | --- | --- | --- | --- | --- |
| Collect | signs its transaction under `ML-DSA-87` with its nonce and fee path; may publish it to the L1 mempool too | receives it from sources it follows (`US06`), runs Stage A | relay it if published directly | — | — | — |
| Bundle | — | builds the carrier, states its attestation scope, signs it | — | — | — | — |
| Submit | — | sends the carrier to L1 peers | run Stage A on the carrier and on each inner transaction, relay it | holds it in its mempool or application channel (T6) | same | — |
| Propose | — | — | — | includes the carrier in `PrepareProposal` within the 3D limits; may drop inner duplicates it has already included (T2) | — | — |
| Validate and vote | — | — | — | — | run `ProcessProposal`: carrier signature and nonce, then each inner transaction as usual, all from the block and committed state (T3); vote | — |
| Commit | sees its own receipt at `HARD` | sees the carrier's receipt and one per inner transaction | apply the block | — | — | retain carrier and inner envelopes; serve each by its own `txid` |

- **Costs (analytic).** One extra `ML-DSA-87` signature (`4,627 B`) and verification per carrier, plus a 64-byte principal, a nonce, the scope tag, and framing. No byte saving over submitting the inner transactions one by one: `ML-DSA-87` signatures do not aggregate (`BS03`), so every inner signature stays. The benefit is attribution, attestation, and fee delegation, not compression (deduction). Stage A at relaying nodes costs one signature check per inner transaction, the same as if each arrived alone.
- **Cases examined.** CS1, CS2, CS3, CS5, CS6, CS7, CS8 below.

### C-operator-candidate-lane

- **Source.** Composition over `PrepareProposal` (T2), the `nop` mempool's application-level dissemination (T6), the builder separation of Ethereum (T7), and the Block SDK lanes (T8), with `ProcessProposal` exclusivity (T3) as the bound.
- **Mechanism.** Because the proposer of `(h, r)` is computed by every node from the validator set (T4 R1), an operator knows the proposer in advance. It assembles an ordered list of collected L1 transactions and registrations for height `h`, naming the parent L1 block by its 64-byte header hash (D6), and signs it with a typed attestation scope. It sends the list to that proposer over L1 peer transport or an application channel (T6). The proposer's application may adopt it in `PrepareProposal` as a contiguous section, as the Block SDK builds lanes (T8), headed by a marker transaction that carries the operator's principal, the section's 64-byte hash, the scope, and the operator's signature.
  Validators check in `ProcessProposal` that the marker's hash matches the contiguous section after it and that its signature verifies, then check each transaction as usual, all from the block itself (T3). A marker that does not match its section makes the proposal invalid, as a failing lane rejects a Block SDK proposal (T8). The proposer still signs the proposal (T1).
- **Assumptions.** D2 holds for the engine `Q-pq-consensus-engine` finds. The proposer adopts a candidate whole or not at all: it "MUST remove transactions" to fit `max_tx_bytes` (T2), and any trimming breaks the marker's hash, so a candidate that does not fit is not adopted (deduction). Candidate transfer uses the same compact form as block relay when the proposer already holds the transactions (`BS24`; composition). Unlike T7, the candidate cannot be blinded, because `PrepareProposalResponse` is the transaction list (T2); the proposer can include the transactions without the marker. Users lose nothing by this, since their own signed transactions are included either way; only the operator's attribution is lost (deduction).
- **Participants and lifecycle.**

| Event | Sender or registrant | Operator (K8, or any operator) | Proposer of `(h, r)` (K1) | Other validators (K1) | Full and archive nodes (K2, K3) |
| --- | --- | --- | --- | --- | --- |
| Collect | signs and publishes its transaction | collects from followed sources, runs Stage A on each | — | — | relay transactions |
| Assemble | — | orders a candidate for `h` within the size limits, signs it with its scope | — | — | — |
| Offer | — | sends the candidate to the proposer it computed for `(h, r)`; re-offers to the next round's or height's proposer if not adopted | receives it; decides in `PrepareProposal` whether to adopt it, whole, as one section with its marker | — | — |
| Validate and vote | — | — | runs `ProcessProposal` on its own proposal (T3) | check the marker against the section and every transaction; vote | follow the round |
| Commit | sees its receipt at `HARD` | sees its marker's receipt, which attributes the section to it | — | — | retain the block; serve the marker and section |

- **Costs (analytic).** One marker per adopted candidate: an `ML-DSA-87` signature (`4,627 B`), a 64-byte principal, a 64-byte section hash, and the scope. One extra signature verification per marker in `ProcessProposal`. The off-chain transfer of the candidate to the proposer, up to the block's size when the proposer lacks the transactions and about the size of a compact block when it holds them (`BS24`). In Era 1 the marker's metered cost is paid as in `C-operator-bundle-carriage`.
- **Cases examined.** CS1, CS3, CS4, CS5, CS6, CS7, CS9 below.

### The candidates against the seam conditions (deduction)

| Seam condition (P9) | `C-operator-bundle-carriage` | `C-operator-candidate-lane` |
| --- | --- | --- |
| `SC-operator-block-header` | Holds: the carrier's operator principal, nonce, scope and mesh-block commitment are header fields readable without its body; its body is public L1 transactions, any of which may carry an opaque ciphertext under `SC-public-acceptance`. The mesh block it may commit to is defined elsewhere under the same condition. | Holds: the marker is a readable header over a section; the section is public L1 transactions. |
| `SC-no-body-dependence` | Holds: the optional mesh-block commitment is 64 opaque bytes; no validity rule fetches or reads the mesh block. This follows from T3: `ProcessProposal` may read only the request and committed state, and an off-chain mesh block is neither. | Holds, for the same reason: the marker's hash is checked against the section in the block, never against an object outside it. |
| `SC-attestation-scope` | Holds if the scope is a typed field of the carrier with at least the three values the condition names: inclusion and public checks only, header structure only, contents. An operator without the view entitlement for a private inner entry may sign only the first (`S-non-entitled-verification-is-structural`). | Holds on the same terms, with the scope in the marker. |

Neither candidate requires Layer 1 to hold a secret or read a Layer-2 body, so `BS01` and `X-encrypted-consensus-block-body` are untouched (deduction).

## Exclusion proposed

### X-non-validator-l1-proposer-era1 (proposed)

- **Exact failed instance:** in Era 1, an L1 block authored and signed by a node operator that is not in the PoA `ValidatorRegistry`, which consensus decides as the block at its height, whether by an engine that accepts proposals from outside the validator set or by an application rule that substitutes the operator's block for the proposer's.
- **Requirement it fails:** `R-gate2-consensus` ("a tokenless PoA/federated validator adapter"): Era-1 blocks are proposed by validators chosen from the PoA set (T1, T4, T5; `BS19`). Opening block authorship to non-admitted operators needs a Sybil-resistance basis; the existing position's bases are PoA admission (reading F) and Era-2 PoL, which `N-era2-pol` moves out of this area, and it excludes PoW (`BX02`) and PoS (`BX11`).
- **Not excluded:** an operator's transactions, carriers, or candidate bodies that an admitted proposer includes or adopts (`C-operator-bundle-carriage`, `C-operator-candidate-lane`); an operator admitted as a validator under the settled bound (reading F); a Layer-2 mesh block, which is no L1 block (reading D).
- **Reopens only if:** the owner changes `R-gate2-consensus` or `R-node-operators` to admit non-validator block authorship in Era 1, or a fetched primary source shows a Tendermint-family engine under `ABCI 2.0` whose proposals may come from outside the validator set without changing who votes.

## Cases examined

Each case is a deduction from the sources it cites.

| Case | What happens | `C-operator-bundle-carriage` | `C-operator-candidate-lane` |
| --- | --- | --- | --- |
| CS1 Honest proposer, valid candidate | the proposer includes the carrier, or adopts the candidate with its marker (T2) | included; inner receipts per `txid` | adopted; marker attributes the section |
| CS2 An inner transaction also submitted alone | the same `txid` arrives twice (`X33`); CometBFT does not remove duplicates (T2) | the application admits the nonce once (`S42`); the later copy fails alone, the carrier stands | the proposer drops the duplicate before adoption, or the candidate is not adopted; a marker over a section with a spent nonce fails only that transaction at execution |
| CS3 Proposer ignores the candidate | no validity rule can force inclusion (T3) | the carrier stays in the mempool for later proposers | the operator re-offers to the next proposer |
| CS4 Rotation through honest proposers | equal-power round-robin elects each validator about once per `N` first-round heights (T4 R2); with more than `2/3` of the power honest and each operator below `1/3` (`BS34`), most proposers in any `N` heights are honest | inclusion depends on proposers' inclusion policy, not on any rule | as for the carrier |
| CS5 Candidate too large | `1.5 MiB` transaction cap (`S44`); `max_tx_bytes` trimming (T2) | rejected at Stage A; the operator splits it into several carriers | not adopted whole; trimming breaks the marker; the operator offers a smaller one |
| CS6 Candidate carries a private entry and links an encrypted mesh block | L1 checks public fields only (`SC-public-acceptance`); the link is opaque (`SC-no-body-dependence`) | accepted; scope "inclusion and public checks only" for a non-entitled operator | as for the carrier |
| CS7 Candidate carries a `T3` transfer gathered during an offline partition | 1:1 transfers finalize only under the quorum (`BS11`, `BX06`) | the transfer is `PENDING_SETTLEMENT` until the carrier is committed | same |
| CS8 Era-1 operator without a relayer quota allocation | quota credits go to authorized relayers (P8) | the carrier's own overhead is unfunded and fails Stage A, unless a funded sponsor co-signs it | the marker is unfunded likewise |
| CS9 Round `0` fails; round `1` has another proposer, or the proposer has a locked `validValue` | with a non-`nil` `validValue` "the consensus algorithm will use it as proposal and will not call `PrepareProposal`" (`BE68`, lines 417–418) | unaffected: the carrier stays in mempools | the candidate is offered to round `1`'s proposer; in a round with a locked value no candidate can be adopted |
| CS10 Era-2 validator swap | power changes through `ValidatorUpdate` at `H + 2` (`BS19`) | unaffected: only proposer identities change | the operator computes proposers from the new set |

## Answer

**Which operator classes exist, and what each collects and emits.** Eight, listed in [The operator classes](#the-operator-classes): admitted validator (K1), non-validator full node (K2), quorum archive / RPC operator (K3), selective-interest node (K4), sponsor / relayer (K5), Layer-2 relay (K6), swarm seeder (K7), and the operator-block emitter of `UC05`/`UC06` (K8). K8 is undefined in the existing position. A node operator in `C07`'s sense runs several of these at once.

**How `C07` maps.** Its first activity, collecting gossip blocks and redistributing them to Layer-2 listeners, is K6 and is met unchanged (`BS11`, `BS24`, T10). Its third, collecting existing L1 blocks, is K2, K3, or K4 and is met unchanged for stock CometBFT (T5), subject to D4. Its second, collecting L1 transactions and registrations "to include in L1 block candidates they emit", is met unchanged only for admitted validators, and only when one is the round's proposer (T1, T4).

**Which operators can emit an L1 block candidate under the Era-1 PoA engine.** As an L1 block, only the round's proposer, an admitted validator (reading A). A non-validator "won't make any blocks, because it's not a validator" (T5).

**Can an operator outside the validator set emit a candidate that reaches L1 without changing Gate 2?** Yes, as content an admitted proposer includes, never as a block in its own right. Two bridges do it without touching the validator set, its power, the proposer rule, or the vote:

- `C-operator-bundle-carriage` (reading B): an operator-signed carrier transaction, extending the `ANS-104`-adapted relayer bundles the existing position already has (P4) to carry full L1 transactions and registrations, each kept under its own signature, nonce, `txid`, and receipt.
- `C-operator-candidate-lane` (reading C): an operator-signed ordered candidate body offered to the known proposer, which may adopt it whole as a contiguous, marker-attributed section. It depends on D2, which `Q-pq-consensus-engine` must confirm for its engine.

Either bridge carries the L1 content of an operator's own mesh block (reading D), whose format the gated document defines under `SC-operator-block-header`, `SC-no-body-dependence`, and `SC-attestation-scope`. Both candidates meet all three conditions.

**What changes Gate 2.** Only reading E: an L1 block authored by a non-admitted operator and decided as such. It is proposed as `X-non-validator-l1-proposer-era1`. Reading F (admit every operator as a validator) changes no wording of Gate 2 but exceeds the settled `N = 21–64` and `N_max = 100` bounds for any larger operator population.

**What stays with every reading.** No reading gives an operator a right of inclusion. `ProcessProposal` may depend only on the block and committed state (T3), so no rule can force a proposer to include an off-chain candidate. In Era 1, an operator's own carrier or marker is metered and paid from a relayer quota allocation (P8), so an operator emitting candidates holds one or is sponsored by one who does.

**For the owner** (readings that narrow `R-node-operators`, or choices the requirements leave open):

1. Reading A (or F within the bound): only admitted validators emit L1 block candidates; every other operator only collects. This narrows "node operators" in `C07`'s second clause to the `21–64` (at most `100`) Era-1 validators.
2. Reading B: "L1 block candidates" read as operator-signed bundles of block content, not blocks. This narrows the object.
3. Reading C: candidates offered to the proposer for adoption. It narrows nothing in who emits, but adoption stays with the proposer.
4. Whether `C07` requires guaranteed inclusion of an operator's candidate. No reading under Gate 2 provides it (T3).
5. Whether the `C07` "L1 block candidates" are the `UC05`/`UC06` blocks operators "emit ... into the mesh" (reading D). The private-transactions area holds the same open item for `O05`'s "blocks" (`Q-private-block-object`).
6. Reading E needs a change to `R-gate2-consensus`, which only the owner can make.

Nothing in the answer waits on `Q-pq-consensus-engine` except D1–D6. Of those, only D2 can remove a candidate (`C-operator-candidate-lane`); none changes which readings the construction meets.

## What the evidence does not settle

- **The engine.** D1–D6 hold for stock CometBFT from its own texts. Whether they hold for a fork or a Rust engine is `Q-pq-consensus-engine`'s to show; `C-operator-candidate-lane` stands or falls with D2.
- **The proposer rotation the existing position names.** `BS19` and blockchain.md name an "`EIP-225`-style `1-in-(N/2 + 1)` proposer anti-monopoly rotation". The sourced CometBFT rule is a weighted round-robin (T4). With equal power it elects each validator about once per `N` first-round heights, which is within `1-in-(N/2 + 1)` (deduction from T4 R2). Whether a separate `EIP-225` rule is meant on top of it, and how it would sit beside D1, is not stated. It does not bear on which operators can propose.
- **The operator block.** Its format, signature, linking, and merge rules are not defined anywhere; this record only shows that both candidates can carry it and meet the three seam conditions. Defining it falls to the gated document (the `Q-seam-conditions` report items), not to this area's queue.
- **Inclusion policy.** Which candidates a proposer includes or adopts, and in what order, is application policy (T2 allows it to be non-deterministic). No source examined states a policy for a PoA chain, and the requirements state none. Fairness of inclusion among operators is therefore not settled here.
- **Relayer allocation.** Which operators receive Era-1 quota allocations is governance; `OQ05` ("Who are the Era-1 validator operators?") is open, and no record names who allocates relayer quotas.
- **Costs.** All costs are analytic: no source measures carrier or marker verification, candidate transfer to a proposer, or the effect of adoption on `PrepareProposal` latency within the `~1.5–2.0 s` `HARD` budget.
- **Block SDK code.** The lane precedent rests on its READMEs only (T8); its code was not read, and the project is no longer maintained. It is cited as a precedent for the mechanism, not as a component.

## Proposed entries for integration

### Settled reasoning

| ID | Conclusion | Limit / reopening condition |
| --- | --- | --- |
| S-operator-classes | `C07`'s node operator runs one or more of eight roles: admitted validator, non-validator full node, quorum archive / RPC operator, selective-interest node, sponsor / relayer, Layer-2 relay, swarm seeder, and the `UC05`/`UC06` operator-block emitter (undefined). Collecting gossip blocks for Layer-2 listeners is the Layer-2 relay's, met by `BS11`, `BS24`, `E-gossipsub-v1-0`, `BE74`. Collecting existing L1 blocks is the full, archive, or selective node's, met by `BS23`, `BS34`, `E-cometbft-nonvalidator-node`, `E-cometbft-blocksync`. Deduction; from `Q-node-operator-roles`. | Reopens if `Q-pq-consensus-engine` finds an engine with no non-validator follower or block sync (D4), or if the owner defines a node operator differently. |
| S-l1-candidates-through-proposer | Under Era-1 PoA, only the round's proposer, an admitted validator, emits an L1 block (`BE68` `PrepareProposal`; `E-cometbft-proposer-selection`; `E-cometbft-nonvalidator-node`). Any other operator's collected L1 transactions and registrations reach L1 only as content a proposer includes or adopts. No validity rule can force inclusion of an off-chain candidate, because `ProcessProposal` depends exclusively on the proposed block and committed state (`BE68`). Deduction; from `Q-node-operator-roles`. | Reopens if the engine `Q-pq-consensus-engine` finds lets the application choose proposers or admits proposals from outside the validator set (D1), or if the owner changes `R-gate2-consensus`. |

### Exclusions

| ID | Exact failed instance | Requirement it fails | Reopen only if |
| --- | --- | --- | --- |
| X-non-validator-l1-proposer-era1 | In Era 1, an L1 block authored and signed by a node operator outside the PoA `ValidatorRegistry` and decided as the block at its height. | `R-gate2-consensus` (PoA/federated proposers; `BS19`, `BX02`, `BX11`). | The owner changes `R-gate2-consensus` or `R-node-operators`, or a fetched source shows an `ABCI 2.0` Tendermint-family engine taking proposals from outside the validator set without changing who votes. |

### Candidates

| ID | Summary | Status |
| --- | --- | --- |
| C-operator-bundle-carriage | Operator-signed carrier transaction holding collected L1 transactions and registrations, each kept under its own signature, nonce, `txid`, receipt, and fee path; typed attestation scope; optional 64-byte mesh-block commitment. Extends the existing `ANS-104`-adapted relayer bundles (`BS15`, `BE58`). Meets `SC-operator-block-header`, `SC-no-body-dependence`, `SC-attestation-scope`. | Candidate for reading B (and the L1 content of reading D); needs no engine change. |
| C-operator-candidate-lane | Operator-signed ordered candidate body offered to the known proposer, adopted whole as a contiguous section headed by an attributing marker that `ProcessProposal` checks against the section. Precedents `E-builder-specs-bellatrix`, `E-block-sdk-lanes`, `E-cometbft-adr111`. Meets the same three seam conditions. | Candidate for reading C (and the L1 content of reading D); depends on D2 from `Q-pq-consensus-engine`. |

The full records (source, mechanism, assumptions, participants at each lifecycle event, costs, cases) are in [Candidates](#candidates) and [Cases examined](#cases-examined).

### Evidence

| ID | Source and capture | Level | Supports |
| --- | --- | --- | --- |
| E-cometbft-proposer-selection | CometBFT `spec/consensus/proposer-selection.md`, branch `main`, sha256 `b4a06738866bfe59`; [capture](../../../papers/cometbft-spec-consensus-proposer-selection.md) | reviewed | T4; `S-l1-candidates-through-proposer` |
| E-cometbft-nonvalidator-node | CometBFT `docs/core/using-cometbft.md`, branch `v0.38.x`, sha256 `149933d23f6d26af`; [capture](../../../papers/cometbft-v0.38.x-docs-core-using-cometbft.md) | reviewed | T5; `S-operator-classes`, `S-l1-candidates-through-proposer` |
| E-cometbft-validators-doc | CometBFT `docs/core/validators.md`, branch `v0.38.x`, sha256 `c697faf265355785`; [capture](../../../papers/cometbft-v0.38.x-docs-core-validators.md) | reviewed | T5 (curated set, sentry layout) |
| E-cometbft-blocksync | CometBFT `docs/core/block-sync.md`, branch `v0.38.x`, sha256 `78e9d8459c51f0ae`; [capture](../../../papers/cometbft-v0.38.x-docs-core-block-sync.md) | reviewed | T5; `S-operator-classes` |
| E-builder-specs-bellatrix | Ethereum `builder-specs` `specs/bellatrix/builder.md`, branch `main`, sha256 `262d4445748d4e41`; [capture](../../../papers/ethereum-builder-specs-bellatrix-builder.md) | reviewed, as precedent | T7; `C-operator-candidate-lane` |
| E-block-sdk-lanes | Skip Block SDK `abci/README.md` (sha256 `9807f9f1865e4315`) and `lanes/mev/README.md` (sha256 `0566ba43277f3ccc`), branch `main`, unmaintained; captures [abci](../../../papers/skip-block-sdk-abci-README.md), [mev](../../../papers/skip-block-sdk-lanes-mev-README.md) | reviewed for the READMEs; code not read | T8; both candidates |
| E-gossipsub-v1-0 | libp2p `pubsub/gossipsub/gossipsub-v1.0.md`, branch `master`, sha256 `aa70d4b59d6f8193`; [capture](../../../papers/libp2p-gossipsub-v1.0.md) | reviewed | T10; `S-operator-classes` |
| BE58 (update) | Add the capture [arweave-ans-104.md](../../../papers/arweave-ans-104.md) (`ANS-104.md`, branch `master`, sha256 `cde0318b93938db5`) to the existing row, which registered the text without one; the text was re-read at the passages listed above | reviewed | T9; `C-operator-bundle-carriage` |
| BE68 (reuse) | Existing row and capture; passages `PrepareProposal` (lines 312–418) and `ProcessProposal` usage (lines 443–465) | reviewed, for these methods | T1, T2, T3 |
| E-cometbft-adr111 (cross-area reuse) | Registered by the private-transactions area; [capture](../../../papers/cometbft-adr-111-nop-mempool.md) | reviewed, for the interface | T6 |

### Questions

No new question is proposed. The points that wait on another question are D1–D6, which `Q-pq-consensus-engine`'s required output already covers in part (proposal path, size limits, transport). Proposed for integration: add to that question's completion condition an explicit check of D2 (an application proposal hook that may add transactions received outside the engine's mempool) and D4 (a non-validator follower with block sync).

### Critical path changes proposed

- **Step 12, Bridge.** Replace "Partial." with: gossip collection by the Layer-2 relay and block collection by full, archive and selective nodes (`S-operator-classes`); candidate emission by the round's proposer only (`S-l1-candidates-through-proposer`); operators outside the validator set reach L1 through `C-operator-bundle-carriage` or `C-operator-candidate-lane`; `X-non-validator-l1-proposer-era1`.
- **Step 12, Checked against.** `R-node-operators`: met unchanged under reading A; met with an added bridge under readings B, C, and D; met only by changing `R-gate2-consensus` under reading E. `R-gate2-consensus`: unchanged by readings A–D and F within the bound.
- **Step 12, Status.** Stays **open**, keyed to the owner decision on the readings (Answer, "For the owner", items 1–6), and to `Q-pq-consensus-engine` for D2 and D4. It no longer waits on research to find a bridge: both bridges are recorded, and once the owner picks a reading the step closes, if `Q-pq-consensus-engine` confirms D2 where reading C is chosen.
- **Step 15.** Unchanged; both candidates meet the three operator-block seam conditions, so this question adds no condition the construction fails to hold.

### Owner queue

One item, the six-part choice in the Answer ("For the owner"): which reading of "L1 block candidates they emit" `R-node-operators` means, whether inclusion must be guaranteed, and whether those candidates are the `UC05`/`UC06` mesh blocks.

## Report items

- **Specification alignment (for the concluding role, not this area's queue).** blockchain.md's Roles table names no non-validator full node and no node operator, and its node tiers name "Pruned Full Validators" but no non-validator follower (P3). When the construction is stated, `S-operator-classes` gives the roles to add.
- **Cross-area.** The private-transactions area's open item on whether `O05`'s "blocks" are the `UC05`/`UC06` blocks (`Q-private-block-object`) and this record's owner item 5 are the same owner decision seen from two areas; integrating either should cite the other.
- **Captures written.** Eight new files in `docs/research/blockchain/papers/`: `cometbft-spec-consensus-proposer-selection.md`, `cometbft-v0.38.x-docs-core-using-cometbft.md`, `cometbft-v0.38.x-docs-core-validators.md`, `cometbft-v0.38.x-docs-core-block-sync.md`, `ethereum-builder-specs-bellatrix-builder.md`, `skip-block-sdk-abci-README.md`, `skip-block-sdk-lanes-mev-README.md`, `libp2p-gossipsub-v1.0.md`; and one capture of an already registered text, `arweave-ans-104.md` (`BE58`).
