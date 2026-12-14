# Q-seam-conditions — Working Record

Area: `blockchain/private-transactions`. Question, as the [research queue](../../../private-transactions-research-notebook.md#research-queue) states it: "Which decisions in the existing position and in the first implementation's planned formats would preclude introducing private entries and private blocks later, and what condition must each hold open?"

Required output: "A list of seam conditions, each naming the clause of cryptography.md or blockchain.md it constrains, its layer, whether the existing position already holds it open, and the step of this chain that needs it; complete when every clause named in step 1 and every acceptance check of step 2 is dispositioned, and the list states whether any condition requires building private entries in the first implementation, which settles `I01`."

Step it bridges: step 1, Introduction is additive ([critical path](../../../private-transactions-critical-path.md)). Requirements read: [private-transactions-requirements.md](../../../private-transactions-requirements.md) `R01`–`R05`, `N01`, `P01`, `I01`; owner records: [concept.md](../../../../../planning/concept.md) `O01`, `O05`, `UC01`, `UC05`–`UC08`, `R01`, `R02`, `R04`, `C01`, `C02`, `C07`, `P04`.

## Reopening check

The notebook's Settled Reasoning holds `S-private-part-outside-consensus` through `S-inclusion-timing-public`; its Exclusion and Deferral Ledger holds `X-encrypted-consensus-block-body` through `X-stem-vs-targeted`; the critical path's Do Not Re-Propose table is empty. This record reopens none of them. It consolidates and tests the seam conditions the four answered questions handed it; it proposes no construction that a settled or excluded entry covers. Where a condition below rests on a settled entry, it cites it and does not re-derive it.

## Statement classes used here

Each claim is marked as one of three kinds, kept apart as the [evidence](../../../../../agents/standards/planning/research/evidence.md) standard requires:

- **Source:** what a fetched primary source or the existing position states, cited by evidence entry, section, or identifier.
- **Deduction:** what this record derives from sources, naming the sources.
- **Composition:** a proposed combination no single source states.

A seam condition is itself a deduction: a property the first implementation must have so that a candidate already recorded can later arrive by registration. Its test (below) is also a deduction, from the clause it names.

## Sources and access

All reads and fetches on 2026-12-14.

### Existing position, read at the cited sections (adopted by concept `R01`)

- [blockchain.md](../../../blockchain.md) (no version field; `E-pt-blockchain-spec`), read in full: Statement Classes; Three-Layer Architectural Firewall; Consensus and Ordering Invariants; State and Execution Invariants; Economic, Fee, and Sponsorship Invariants; Data Availability, History, and Migration Invariants; Architectural and Governance Invariants; Core Philosophy; Terminology (Objects, Roles, Units); every section of Blockchain and Overlay Primitives; Security Properties; Protocol and Lifecycle Flow Phases 1–4; Security and Operational Considerations; Network Governance; Pre-Mainnet Gates; Open Problems.
- [cryptography.md](../../../../cryptography/cryptography.md) (external group, read only; no version field; `E-pt-crypto-spec`) at: Architectural Invariants; Cryptographic Primitives (payload cipher contract, nesting, Manifest Bounds Validation, Plaintext Root Disclosure Modes, Credential Delivery, Credential KEM, Delivery Proof, Adapter Composition and Capability Declaration); The Hash-Card field table; Dependency Graph Privacy.
- [blockchain-research-notebook.md](../../../blockchain-research-notebook.md) (read as a source only) at `BS05`, `BS07`, `BS08`, `BS09`, `BS15`, `BS22`, `BS23`, `BS24`, `BS26`, `BS30`, `BS33`, `BS36`, `BX03`, `BX06`, and the evidence rows `BE68`, `BE69`; [blockchain-requirements.md](../../../blockchain-requirements.md) row `N-private-transactions`.
- This area's notebook (all sections) and critical path, and the four answered questions' seam tables as integrated there.

### Primary sources fetched for this record

| ID (proposed) | Identity and version | Capture | Passages examined | Level |
| --- | --- | --- | --- | --- |
| `E-cometbft-adr111` | CometBFT, "ADR 111: `nop` Mempool", Status: Accepted, changelog 2023-11-07 to 2023-11-22, `cometbft/cometbft` branch `main`, `docs/references/architecture/adr-111-nop-mempool.md` (324 lines, 18,422 bytes, sha256 `cbd2397712ab610c`) | new: [cometbft-adr-111-nop-mempool.md](../../../papers/cometbft-adr-111-nop-mempool.md) | Context (lines 19–60: app-level dissemination wanted, `CheckTx` and `PrepareProposal` as the app's levers); Proposal (lines 113–121); Alternative Approaches 4 (lines 134–141); Detailed Design, `nop` Mempool and Configuration (lines 146–200) | reviewed, for the interface it documents |
| `E-eip-2718` | Zoltu, EIP-2718 "Typed Transaction Envelope", Status: Final, created 2020-06-13, `ethereum/EIPs` branch `master`, `EIPS/eip-2718.md` (79 lines, 6,825 bytes, sha256 `876de14066ad67c9`) | existing capture [eip-2718.md](../../../papers/eip-2718.md), re-downloaded this run and byte-identical; no evidence entry registered it before | Abstract (line 14), Motivation (lines 16–22), Transactions (lines 29–37), Receipts (lines 39–47) | reviewed |
| `E-cometbft-abci-methods` | CometBFT specification, "Methods" of `ABCI++`, `cometbft/cometbft` branch `main`, `spec/abci/abci++_methods.md` (954 lines, 78,212 bytes, sha256 `0f0d2adf76514f27`); the same text the blockchain notebook registers as `BE68` | existing capture [cometbft-abci++_methods.md](../../../papers/cometbft-abci++_methods.md), re-downloaded this run and byte-identical | `CheckTx` request, response, and usage (lines 130–168) | reviewed, for `CheckTx` only |

Also reused, at the passages their entries register: `E-cometbft-abci-app-requirements` (Requirements 3–5, 11–12: determinism of `ProcessProposal` and `FinalizeBlock`).

### Not available, and what is missing

- **The first implementation's planned formats.** `technical_approach` (`docs/planning/technical-approach.md`) does not exist; `docs/planning/` holds only `concept.md` and `business-case.md`. No planned transaction encoding, contract interface, operator-block format, or rent model exists to check. Every condition below is therefore tested against the existing position's text only, and each condition marked **state** is an obligation the gated document must write, not a finding about a format already planned.
- **Commit identifiers** for the three GitHub texts: the GitHub API refused this session (`HTTP 403`, repository access not enabled), so each is identified by branch, path, size, and sha256.
- The CometBFT version TorrentChain will run is not fixed by the existing position (it names `CometBFT` `ABCI 2.0` only, `BS04`, `BS19`); ADR 111 states the `nop` mempool and that its effect "can already be achieved with an unmodified CometBFT since `v0.37.x`" (lines 148–150).
- No new primary text was needed from the refused hosts (`arxiv.org`, `eprint.iacr.org`, `rfc-editor.org`, `datatracker.ietf.org`, NIST). The gaps the four earlier questions recorded (RFC 9420, the `0x0022` draft, FIPS 203, RFC 9180, Zerocash, MatRiCT) bear on candidates, not on whether a seam condition can be held; none is relied on here.

## What the sources claim

Labels P (existing position) and T (third-party sources) are cited by the tests below.

### Existing position

- **P1, consensus holds no secrets.** "Neither validators, proposers, nor contract execution ever generate, hold, or release private decryption material" (blockchain.md, Consensus and Ordering Invariants; `BS01`).
- **P2, a transaction is a signed call.** A Signed Intent binds "`(chain_id, target_contract, signer_id, nonce, expiry, call_payload)`" (blockchain.md, Terminology, Objects); native contracts compile from source against a post-quantum Solidity library, and "General smart-contract programmability (`LC03`) serves adapter extensibility and future market mechanics" (Execution Environment; Core Philosophy).
- **P3, segregation names two pairs.** "Transactions separate `(UnsignedIntent, E_n)` from `(Signatures, ProofWitness_π)` so `E_n` commits under `tx_envelope_root_64B` for permanent archive indexing while `π` commits under `witness_root_64B` for post-`HARD` pruning" (Transaction Format; `BS08`, `BS23`).
- **P4, strict framing.** Transaction payloads, `SignedIntent`s, `Hash-Card`s, `CT-METAREF-V1` records, event leaves, and `(E_n, π)` witness frames "enforce canonical length-prefixed/fixed-slot binary framing with strict non-canonical padding and trailing-byte rejection" (State and Execution Invariants; `BS33`). No transaction-type discriminator is named anywhere in blockchain.md (deduction from the full read).
- **P5, Stage A.** "Stage A (`< 150 µs` synchronous ingress) enforces `size ≤ 1.5 MiB`, nonce freshness, Era-1 `QuotaAllowance` / Era-2 fee solvency, and `0x03 ML-DSA-87` sender/sponsor signature validity before admitting a transaction to Stage B's bounded multi-core `0x09`/`0x0A` verification worker pool and P2P relay" (Transaction Format; `BS22`).
- **P6, Stateless Proof Pool.** Validators run "(1) Stateless Proof Pool, verifying all `0x03` (`ML-DSA-87`), `0x09` (`T1` PoP), and `0x0A` (`E77` `T3` delivery) proofs ... followed by (2) `Block-STM` Optimistic Multi-Version Execution (accelerated by optional transaction read/write state-access hints and a per-writable-contract `24M` gas hotspot cap)" (State Model; `BS05`, `BS23`).
- **P7, replay identifiers.** "`txid`, idempotency keys, and contract replay nullifiers must be computed strictly over canonical unsigned intent fields and explicit sequence nonces/interval counters, never over signature bytes" (`X33`).
- **P8, sponsorship.** "The fee/quota-paying principal is separable from the authorizing identity signer"; "In Era 1 (pre-token), free-path developer flows spend `QuotaAllowance`s gated by `IPersonhoodCredentialAdapter` / relayer policies" (`LC07`, `BS06`, `BS22`).
- **P9, metering and parameters.** Three-dimensional metering `[exec_gas, transient_witness_bytes, archive_bytes]` with refundable `StateSlotQuota` deposits; "Exact mainnet vector targets, max-fee ceilings, base-fee constants, and `StateSlotQuota` deletion-rebate percentage remain gated on `Q15`"; `txMaxSize ≥ 1.5 MiB` (Economic Invariants; Transaction Format; `BS07`, `BS22`).
- **P10, governance is additive.** "Governance is strictly restricted to additive `AdapterRegistry` admissions, 3D vector fee/quota parameters, `IValidatorPowerAdapter` Era-1/Era-2 transition scheduling, and coordinated open-source (`LC09`) binary upgrade heights" (Constitutional Scope Firewall; `BS26`); unallocated precompile addresses such as `0x0F` "are disabled from genesis" (Disabled Legacy Classical & Unallocated Precompile Slots).
- **P11, header roots.** Every header commits `state_root_64B`, `ancestry_mmr_root_64B`, `receipts_root_64B` ("per-tx status, 3D gas vector used, and 64-byte-topic event logs"), `tx_envelope_root_64B`, `witness_root_64B`, and the validator hashes (`BS12`, `BS23`, `BS30`).
- **P12, public scarcity state.** "Canonical Layer-1 `Entitlement` ownership, `T1`–`T4` payment locks, and `R11` parameter-set registries remain publicly auditable"; private-catalog consumption privacy "belong[s] strictly to Layer-2/Layer-3 overlays" (`LC03`, `BS09`, `BS36`, `BX03`).
- **P13, layer placement.** "The ledger never stores package tarballs, media pieces, or header sidecars. It stores compact 64-byte roots, interval counters, signer/key commitments, and settlement history (`E_n`)" (Core Philosophy). `CT-METAREF-V1` is "anchored on Layer 1 only for high-stakes advisories/provenance/audits; synced via Layer-2 `Merkle-CRDT` gossip for social threads" (Terminology, Objects; `BS15`, `BS35`); Layer-2 `Merkle-CRDT` gossip merges "without touching Layer-1 consensus" (`BS11`, `BS24`).
- **P14, disclosure modes and their MVP posture.** The plaintext root "is published in one of three disclosure modes, declared in the canonical record"; "Keyed is the recommended default for private content"; "MVP posture: public registries are Public mode without exception" (cryptography.md, Plaintext Root Disclosure Modes).
- **P15, adapters declare capabilities.** "Every adapter interface declares what its implementations can do"; the deployment suite is "an immutable compatibility statement" recording member and value identifiers; delivery proofs are admitted "only for the version the hash-card names, and a further version is a further transcript description that changes nothing else" (cryptography.md, Architectural Invariants; Adapter Composition and Capability Declaration; Delivery Proof).
- **P16, read path.** Per-attempt authorization is "a pure read-only state view"; `ct_getProof` serves `CT-JMT-512` inclusion and non-inclusion proofs verified against `2-of-3` quorum headers; applications consume chains only through `IChainForms`, `ISettlementAdapter`, and `IEntitlementStateAdapter` (Economic Invariants; Verifiable Quorum RPCs; Capability-Only Adapter Isolation; `BS23`, `BS36`, `XA-06`).
- **P17, relay.** Layer 2 carries "optional V2 `Dandelion++`/PIR read & relay privacy (`BS09`)" (Three-Layer Architectural Firewall); Layer-1 compact block relay reconstructs blocks "from mempool-verified transactions" (`BS24`).
- **P18, no operator block.** The existing position defines no block a node operator emits under `UC05`/`UC06`; concept `C07` states node operators collect "gossip blocks to redistribute to its listeners in L2" beside L1 transactions and blocks (concept; `Q-private-block-object`, Readings examined).

### Third-party sources

- **T1 (`E-eip-2718`).** "`TransactionType || TransactionPayload` is a valid transaction and `TransactionType || ReceiptPayload` is a valid transaction receipt" (line 14); "In the past, when we have wanted to add new transaction types we have had to ensure they were backward compatible with all other transactions, meaning that you could differentiate them based only on the encoded payload" (line 17); "By introducing an envelope transaction type, we only need to ensure backward compatibility with existing transactions and from then on we just need to solve the much simpler problem of ensuring there is no numbering conflict" (line 22); "`TransactionPayload` is an opaque byte array whose interpretation is dependent on the `TransactionType`" (line 33); the receipt's type "MUST match" the transaction's (line 47).
- **T2 (`E-cometbft-abci-methods`).** `CheckTx` is "Technically optional - not involved in processing blocks"; "every node runs `CheckTx` before letting a transaction into its local mempool"; it "validates the transaction against the current state of the application, for example, checking signatures and account balances"; "CometBFT attributes no other value to the response code" (lines 155–165).
- **T3 (`E-cometbft-adr111`).** Users want "to manage both the mempool and the transaction dissemination mechanism outside CometBFT (typically at the application level)" (lines 23–24); under the `nop` mempool "the application running on the proposer validator will add transactions it received using the appchains's own mechanism via `PrepareProposal`" (lines 120–121); configuration `type = "nop"` means "app has implemented an alternative tx dissemination mechanism" (lines 186–188); the effect "can already be achieved with an unmodified CometBFT since `v0.37.x`" (lines 148–149).
- **T4 (`E-cometbft-abci-app-requirements`, as registered).** `ProcessProposal` and `FinalizeBlock` must be deterministic functions of the block and prior state (Requirements 3–5, 11–12).

## How each condition is tested

Deduction, applying `R01` ("No planning or implementation decision precludes them"), target (e) of the backward chain ("a registration of new kinds and adapters, not a migration"), and `N01` (nothing is built now). For each handed condition the record asks four things:

1. **Clause.** Which clause of blockchain.md or cryptography.md it constrains, read as written (P1–P18).
2. **Disposition against the existing position.** One of:
   - **held** — the clause as written already keeps the condition open; the first implementation keeps it open by implementing the clause as written;
   - **state** — the clause is silent or narrower than the condition; the condition is a generality the gated document must write into its formats or interfaces, and the record names the **foreclosing instance**, the concrete first-implementation choice that would close it;
   - **parameter** — the condition is met so long as a value stays a governed parameter, which P9 and P10 already make it;
   - **build** — the condition cannot be held without implementing some part of private entries or private blocks in the first implementation.
3. **What forecloses it, and at what loss.** Whether the foreclosing instance would make a recorded candidate impossible to add by registration (it **precludes**, and fails `R01`), or only costlier or slower (it **degrades**, and fails no requirement, because the requirements state no cost bound), or bears only on the preference `P01`.
4. **Need.** Which step of the chain and which candidates need it.

`I01` is settled by item 2: the area is a blocker exactly when some condition is **build**; otherwise it is a seam.

## Inventory of the conditions handed in

Thirty-three conditions arrived: six from `Q-private-block-object` (numbered there 1–6, labelled PBO-1 to PBO-6 here), thirteen from `Q-private-value-validity`, five from `Q-entry-key-delivery`, and nine from `Q-metadata-exposure`. Each maps to one consolidated condition in the next section, or is dropped with its reason.

| Handed condition | From | Consolidated as |
| --- | --- | --- |
| PBO-1 Acceptance over public fields | `Q-private-block-object` | `SC-public-acceptance` |
| PBO-2 Opaque bytes under header roots | `Q-private-block-object` | `SC-public-acceptance` (acceptance) and `SC-opaque-bytes-committed` (roots, metering) |
| PBO-3 Hiding commitments for private payloads | `Q-private-block-object` | `SC-hiding-commitment-declared` |
| PBO-4 Operator block with a separable header | `Q-private-block-object` | `SC-operator-block-header` |
| PBO-5 Typed attestation scope | `Q-private-block-object` | `SC-attestation-scope` |
| PBO-6 Public state-access hints | `Q-private-block-object` | `SC-optional-public-hints` |
| `SC-verifier-admission` | `Q-private-value-validity` | `SC-verifier-admission` |
| `SC-public-fee-payer-not-sender` | `Q-private-value-validity` | `SC-fee-payer-separable` |
| `SC-replay-by-nullifier` | `Q-private-value-validity` | `SC-replay-identifiers` |
| `SC-stage-b-proof-pool` | `Q-private-value-validity` | `SC-proof-dispatch-by-registry` |
| `SC-segregation-by-field-role` | `Q-private-value-validity` | `SC-typed-framing` |
| `SC-permanent-state-slots` | `Q-private-value-validity` | `SC-permanent-slots` |
| `SC-caps-are-parameters` | `Q-private-value-validity` | `SC-parameters` |
| `SC-contract-pays-lock` | `Q-private-value-validity` | `SC-contract-principals` |
| `SC-asset-held-by-contract` | `Q-private-value-validity` | `SC-contract-principals` |
| `SC-no-mandatory-party-topics` | `Q-private-value-validity` | `SC-topics-not-mandated` |
| `SC-hotspot-cap` | `Q-private-value-validity` | `SC-parameters` |
| `SC-lc03-boundary` | `Q-private-value-validity` | `SC-lc03-boundary` |
| `SC-key-private-delivery` | `Q-private-value-validity` | `SC-delivery-version-selectable` |
| `SC-keyed-mode` | `Q-entry-key-delivery` | `SC-hiding-commitment-declared` |
| `SC-entry-schema` | `Q-entry-key-delivery` | `SC-schema-open` |
| `SC-small-object` | `Q-entry-key-delivery` | `SC-schema-open` |
| `SC-archive-locator` | `Q-entry-key-delivery` | dropped; its sidecar instance excluded (see [Dropped and excluded](#dropped-and-excluded)) |
| `SC-scope-open` | `Q-entry-key-delivery` | `SC-scope-open` |
| `SC-mx-profile` | `Q-metadata-exposure` | `SC-capability-profile` |
| `SC-mx-principal` | `Q-metadata-exposure` | `SC-principal-unbound` |
| `SC-mx-sponsor` | `Q-metadata-exposure` | `SC-principal-unbound` |
| `SC-mx-delivery-version` | `Q-metadata-exposure` | `SC-delivery-version-selectable` |
| `SC-mx-length` | `Q-metadata-exposure` | `SC-no-unpadded-length` |
| `SC-mx-stem` | `Q-metadata-exposure` | `SC-relay-stem-admissible` |
| `SC-mx-read` | `Q-metadata-exposure` | `SC-read-transport-open` |
| `SC-mx-kind` | `Q-metadata-exposure` | `SC-schema-open` (opaque `schema_nsid`), `SC-topics-not-mandated` (topics), `SC-optional-public-hints` (hints) |
| `SC-mx-mls` | `Q-metadata-exposure` | `SC-mls-metadata` |

One condition no question handed is added, because `R05` (added by the owner on 2026-12-14 and dispositioned by none of the four records) needs it: `SC-no-body-dependence`.

## Consolidated seam conditions

Twenty-six conditions: twenty-five consolidated from the thirty-three handed in, and `SC-no-body-dependence`, added for `R05`. Each entry is a deduction from the clauses it cites; "precludes" and "degrades" are as defined in [How each condition is tested](#how-each-condition-is-tested). The summary table follows the entries.

### Chain layer: acceptance and carriage

#### SC-public-acceptance

- **Condition:** every Stage A check, every Stage B and Stateless Proof Pool check, and every `ProcessProposal` and `FinalizeBlock` rule reads public fields and public proofs only; a transaction may carry bytes that consensus interprets only as its target contract's code does, so an opaque ciphertext and a hiding commitment can be accepted, ordered, and executed over.
- **Clause:** P1 (`BS01`); P2 (Signed Intent, user contracts); P5 (`BS22`); P6 (`BS05`); T2, T4. **Layer:** chain.
- **Existing position: held.** Stage A reads size, nonce, quota or fee, and signatures, all public (P5). A Signed Intent is a call to a `target_contract` with a `call_payload` (P2), and user contracts are admitted (P2; "unprivileged user-space milestone/arbitrated escrows", blockchain.md, Pull-Payment `RevenueSplit`). A registry contract whose method stores a commitment, emits an event, and accepts a ciphertext argument without reading it is an ordinary contract; no new transaction kind is needed for `C-private-entries-in-public-block` or for the anchor of `C-anchored-private-subledger-block` (deduction from P2, P3; proposed as `S-contract-call-carriage`). `CheckTx` validity is the application's to define (T2), and execution must be deterministic over the block (T4), which a call over public bytes is.
- **Foreclosing instance:** a first-implementation rule under which consensus or Stage A decodes every `call_payload` against a registered schema, or an allowlist of deployable contracts. **Loss:** precludes readings B and D (`R01`).
- **Needed by:** steps 1, 2; target (a); readings B and D; `R05`.

#### SC-no-body-dependence

- **Condition:** no Layer 1 validity rule depends on the availability, decryptability, or contents of any object outside Layer 1 (an operator block, a sub-ledger block, a swarm object); Layer 1 accepts such an object only as an opaque commitment, and where a Layer 1 record links one (`UC05`: "include links to those verified blocks in my own blocks"), validators check the link's form, never the linked body.
- **Clause:** P1; P13 (`BS11`, `BS24`: Layer-2 gossip merges "without touching Layer-1 consensus"); T4; concept `UC05`, `C07`. **Layer:** chain (rule), network (bodies).
- **Existing position: held** as written: no Layer 1 rule reads a Layer 2 body (P13; `BX06` keeps Layer 2 non-consensus). **State** for the operator block and its links, which the first implementation will define (P18).
- **Foreclosing instance:** a Layer 1 rule that validates the contents of linked operator blocks, or requires their bodies to be available before a block or record is accepted. **Loss:** precludes readings C2 and D and fails `R05` ("does not block a consensus on chain state being reached"), because validators without the group key could then not decide validity.
- **Needed by:** steps 5, 7; target (a); readings C and D; `R05`.

#### SC-opaque-bytes-committed

- **Condition:** `tx_envelope_root_64B` commits the canonical unsigned bytes of every transaction whatever they carry, `archive_bytes` meters them, they are retained beyond the `HARD` window, and archive RPC can serve a retained call by a key, not only `E_n` by `(contract, token_id, interval_index)`.
- **Clause:** P3 (`BS08`, `BS23`); P9 (`BS07`, `BS22`); P11; Permanent Envelope Recoverability. **Layer:** chain.
- **Existing position: held** for commitment, metering, and retention: the `UnsignedIntent`, which carries `call_payload` (P2), commits under `tx_envelope_root_64B`, and only `π` is pruned (P3; "*Pruned Full Validators* drop `π` witnesses past the rolling `HARD` window", Multi-Root Header). **State** for lookup: archive operators are obliged to index `(contract, token_id, interval_index) → E_n` only.
- **Foreclosing instance:** an archive retention rule that keeps only indexed `E_n` and drops other calldata. **Loss:** precludes recovery of an entry carried as calldata (reading B); a missing lookup index alone only degrades, being an implementation choice of the RPC operator.
- **Needed by:** step 2; reading B; `C-private-entries-in-public-block`.

#### SC-typed-framing

- **Condition:** the Layer 1 transaction encoding carries a kind or version discriminator with unallocated values, each kind declares which of its fields are permanent (under `tx_envelope_root_64B`) and which are prunable witness (under `witness_root_64B`), and a receipt carries its transaction's kind.
- **Clause:** P3, P4 (`BS33`); T1. **Layer:** chain.
- **Existing position: state.** blockchain.md names no discriminator, fixes segregation to `(UnsignedIntent, E_n)` and `(Signatures, π)`, and requires trailing-byte rejection (P3, P4). Under strict framing without a discriminator, a later frame must be told apart "based only on the encoded payload" (T1, line 17), the burden EIP-2718 removed by "ensuring there is no numbering conflict" (T1, line 22).
- **Foreclosing instance:** one untyped frame with segregation fixed to the two named pairs. **Loss:** degrades: private entries and pool transfers still travel as Signed Intents (`SC-public-acceptance`), but a pool's proof then sits in permanent calldata instead of prunable witness, and any later kind with its own framing needs a payload-shape rule at an upgrade height (P10). Bears mainly on `P01`.
- **Needed by:** step 2; `C-pq-shielded-pool-hash-stark`, `C-lattice-ct-smile`; any later proof-carrying kind.

#### SC-hiding-commitment-declared

- **Condition:** a public record carrying a commitment to a private payload names its commitment scheme, and that scheme can be hiding (keyed or salted); the `Hash-Card` encoding keeps the declared disclosure mode with its `Keyed` and `Absent` values and the reserved verification capsule, even while every deployment the first implementation registers is `Public`.
- **Clause:** P14 (Plaintext Root Disclosure Modes; "MVP posture: public registries are Public mode without exception"); `Hash-Card` `commitment_scheme_id` (`BS15`, `BS35`); `CT-METAREF-V1` `payload` (P13). **Layer:** chain (record format), UI (verification).
- **Existing position: held** in the specification for `Hash-Card` objects (P14). **State** for the first implementation's encodings: the MVP posture is a registry policy, and an implementation that follows it could build a `Hash-Card` encoding with no mode field, which strict framing (P4) would then make unextendable. For entry records carried by contract call, the registry contract defines the scheme; for a `CT-METAREF-V1` record, no scheme field exists, so a private schema under `schema_nsid` must carry its scheme identifier inside its payload.
- **Foreclosing instance:** a `Hash-Card` encoding without the disclosure-mode field, or one that rejects `Keyed`; a rule that every `CT-METAREF-V1` payload is plaintext parsed by validators or indexers. **Loss:** precludes step 6 for `Hash-Card` objects, leaving only the bare-hash commitment that `X-unsalted-entry-hash` excludes under `R02`.
- **Needed by:** step 6; `S-private-commitments-hiding`; `C-entry-native-suite`, `C-entry-period-batch`, `C-private-entries-in-public-block`, `C-anchored-private-subledger-block`.

#### SC-schema-open

- **Condition:** `schema_nsid` admits a private-entry kind by registration, including one opaque kind shared by every private entry; nothing keys validity on `plaintext_root` being present; no minimum object size or piece count beyond Manifest Bounds Validation, so a deployment of one partial piece in one piece group stays valid.
- **Clause:** `Hash-Card` `schema_nsid` (`BS15`, `BS35`); private catalogs "omit `plaintext_root`" (`BS36`); [cryptography.md, Manifest Bounds Validation](../../../../cryptography/cryptography.md#manifest-bounds-validation). **Layer:** chain, network.
- **Existing position: held** as written (`S-entry-suite-applies`; the four bounds of Manifest Bounds Validation name no minimum).
- **Foreclosing instance:** a closed enumeration of `schema_nsid` values; a minimum piece count; a validity rule requiring a published plaintext root. **Loss:** precludes `C-entry-native-suite` for entry-sized objects.
- **Needed by:** steps 4, 6; `C-entry-native-suite`, `C-entry-period-batch`, `C-declared-exposure-profile`.

### Chain layer: authorization, fees, and replay

#### SC-replay-identifiers

- **Condition:** a transaction can take its replay protection from a fresh one-time `ML-DSA-87` signer at nonce zero, or from a contract-checked nullifier, without a prior funded account record for that signer.
- **Clause:** P5 (nonce freshness); P7 (`X33`); T2. **Layer:** chain.
- **Existing position: held** for the one-time signer: a key never seen before is at a fresh nonce under P5 as written, and P7 already names "contract replay nullifiers" as replay identifiers. `CheckTx` validity is application-defined (T2), so a per-kind freshness rule stays in the application's hands. **State:** that nonce freshness requires no account record or deposit for a new signer beyond what the fee path charges.
- **Foreclosing instance:** a Stage A rule that admits only signers with a pre-existing funded account. **Loss:** degrades: a pool spend then needs a prior public funding transaction, which links the one-time key (`P01`).
- **Needed by:** step 2; `C-pq-shielded-pool-hash-stark`, `C-lattice-ct-smile`, `C-per-entry-principals`.

#### SC-fee-payer-separable

- **Condition:** fee or quota solvency is checked against a public fee payer that need not be the value sender or the authorizing signer.
- **Clause:** P8 (`LC07`, normative). **Layer:** chain.
- **Existing position: held** by a normative invariant. A fee paid out of a pool contract's public value-out is not stated and is not needed while a sponsor can pay.
- **Foreclosing instance:** none consistent with `LC07`; only an owner change to that invariant. **Loss:** —.
- **Needed by:** step 2; both value-transfer candidates; `C-per-entry-principals`.

#### SC-principal-unbound

- **Condition:** holding an `Entitlement`, registering envelope keys, and signing an entry require no binding of the principal to a personhood credential or to another principal; the Era-1 fee path admits relayer-sponsored principals, not only personhood-gated `QuotaAllowance`s.
- **Clause:** P8 ("gated by `IPersonhoodCredentialAdapter` / relayer policies"); One-Way Persona Unlinkability (`BS13`, `BS37`); `BS36`; concept `R04` (Era 1, no native token). **Layer:** chain.
- **Existing position: held** in part: no clause binds a principal to personhood in order to hold, register, or sign, and liveness "never restrict[s] held bearer `Entitlement` ownership" (`BS37`). **State:** the Era-1 quota rules the gated document writes keep the relayer-policy path. Unlinkable payment for a fresh principal has no construction (`Q-unlinkable-sponsorship`, open); the seam only keeps one possible.
- **Foreclosing instance:** an Era-1 rule that every quota account, or every principal, is personhood-gated. **Loss:** degrades the overlay `C-per-entry-principals` (linkage through F2 survives); fails no requirement.
- **Needed by:** step 3; `C-per-entry-principals`.

### Chain layer: verification, state, and metering

#### SC-verifier-admission

- **Condition:** a new proof verifier (a STARK-only `0x0C` profile, a lattice transfer verifier, a key-private delivery verifier) can be bound by an additive admission without re-addressing or re-pricing an existing precompile.
- **Clause:** P10 (`BS26`; disabled unallocated precompile slots); `0x0C` (V2+); `0x0A` "registered alongside `AdapterRegistry` slots". **Layer:** chain.
- **Existing position: held.** Governance admits additive `AdapterRegistry` entries and binary upgrade heights (P10), and unallocated addresses are disabled rather than assigned. A verifier written as contract bytecode is also admissible as a user contract (P2), at its gas cost (deduction).
- **Foreclosing instance:** assigning every unallocated precompile address, or an `AdapterRegistry` keyed to a closed list of families. **Loss:** degrades (contract-bytecode verification remains).
- **Needed by:** step 2; both value-transfer candidates; `C-key-private-delivery`; `C-pir-reads` only if a proof is verified on chain.

#### SC-proof-dispatch-by-registry

- **Condition:** Stage B and the Stateless Proof Pool dispatch by registered verifier identifier, not by the fixed list `0x03`/`0x09`/`0x0A`.
- **Clause:** P5, P6 (`BS05`, `BS22`, `BS23`). **Layer:** chain.
- **Existing position: state.** Both passages name the three verifiers only.
- **Foreclosing instance:** the three verifiers hard-coded in the pre-verification stage. **Loss:** degrades: any other proof is verified inside `Block-STM` execution, serialized behind the contract's hotspot cap, instead of in parallel before it.
- **Needed by:** step 2; both value-transfer candidates (`P01`).

#### SC-permanent-slots

- **Condition:** the state-rent model admits slots that are never deleted (nullifiers, entry commitments) and never evicts a slot without its owning contract's action.
- **Clause:** P9 (refundable `StateSlotQuota` deposits; rebate percentage `Q15`-gated; `BS07`, `BS22`). **Layer:** chain.
- **Existing position: held** as written: a deposit is refunded on deletion, and nothing forces deletion. **State:** the rent model the gated document fixes under `Q15` keeps that property.
- **Foreclosing instance:** time-based rent with eviction of unpaid slots. **Loss:** precludes the value-transfer candidates (an evicted nullifier admits a double spend, `S-hidden-value-public-validity`) and any registry of entry commitments; bears on `P01` and on reading B.
- **Needed by:** step 2; both value-transfer candidates; `C-private-entries-in-public-block` where it keeps commitments in state.

#### SC-parameters

- **Condition:** `txMaxSize`, the per-block witness and archive caps, and the per-contract `24M` hotspot cap remain governed or calibrated parameters, so sizes measured later can be admitted.
- **Clause:** P9 (`Q15`; `txMaxSize ≥ 1.5 MiB` as a floor); P6 (hotspot cap); P10 (governance over "3D vector fee/quota parameters"). **Layer:** chain.
- **Existing position: parameter.**
- **Foreclosing instance:** a cap written as a consensus constant with no parameter path. **Loss:** degrades (an unmeasured STARK proof might not fit; a single registry or pool contract is throttled by the hotspot cap).
- **Needed by:** step 2; all candidates that carry proofs or concentrate writes on one contract.

#### SC-contract-principals

- **Condition:** a `Locks` `T2` payment can come from a contract caller in the same atomic transaction, and a `payment/contract_asset` token contract lets a contract hold and release balances.
- **Clause:** P8 (`payment/contract_asset`, `IPaymentAssetAdapter`); `Locks` (`BS36`). **Layer:** chain.
- **Existing position: state;** neither is stated. Era-1 assets escrowed on their home chain through `IExternalEscrowVerifier` cannot be held by a pool on `Chain_PQ` at all (deduction from P8), so hidden value is possible only for on-chain contract assets.
- **Foreclosing instance:** `Locks` requiring the transaction signer to be the payer; a payment-asset standard that refuses contract holders. **Loss:** bears on `P01` only: without it a pool pays a lock in two steps through a public account, linking the spend.
- **Needed by:** step 2; both value-transfer candidates.

#### SC-topics-not-mandated

- **Condition:** no rule requires every contract call, value movement, or entry to emit identity-bearing event topics; a pool emits commitments and nullifiers, an entry registry emits what its kind declares, and only public crossings emit amounts.
- **Clause:** P11 (`receipts_root_64B`, `BS30`); `IPaymentAssetAdapter`; `SC-mx-kind`'s topic part. **Layer:** chain.
- **Existing position: state;** blockchain.md commits whatever topics a call emits and mandates none, but a first-implementation event standard could.
- **Foreclosing instance:** an event standard under which every call emits sender and recipient topics, or every asset movement, including movements internal to a contract, emits `(from, to, amount)`. **Loss:** precludes hidden parties in a pool (`P01`) and removes the cells the metadata overlays hide (degrades step 3).
- **Needed by:** steps 2, 3; both value-transfer candidates; every overlay of `Q-metadata-exposure`.

#### SC-optional-public-hints

- **Condition:** `Block-STM` read/write hints stay optional, name public state keys, and are never derived from a private payload.
- **Clause:** P6 (`BS05`: "optional or mandatory state-access lists"). **Layer:** chain.
- **Existing position: held** (P6 calls them optional). A key derived from a private payload would be a construction error, not a first-implementation format; the condition binds later kinds.
- **Foreclosing instance:** mandatory hints that must name per-entry slots keyed by payload content. **Loss:** degrades step 3.
- **Needed by:** steps 2, 3; reading B.

#### SC-lc03-boundary

- **Condition:** hidden value lives only in opt-in contracts; `Entitlement` ownership, `T1`–`T4` locks, and `R11` registries stay public, and every crossing between them reveals its amount.
- **Clause:** P12 (`LC03`, `BX03`). **Layer:** chain.
- **Existing position: held;** it is the invariant as written (`S-lock-crossing-reveals-amount`, `S-opt-in-pool-not-bx03`). It binds later constructions, not the first implementation.
- **Foreclosing instance:** none; only an owner change to `LC03`. **Loss:** —.
- **Needed by:** step 2; both value-transfer candidates.

### Chain layer: adapters and declarations

#### SC-delivery-version-selectable

- **Condition:** the delivery-statement version stays a per-deployment `Hash-Card` field that the settlement contract honours, and the `kem` and `envelope` families admit new members, so a version whose statement and settlement record omit the recipient's keys, under a key-private encryption, can be registered later.
- **Clause:** P15 (Delivery Proof: "a further version is a further transcript description that changes nothing else"); Credential Delivery ("under the delivery-statement version the hash-card names"); Adapter/Interface Construction. **Layer:** chain; UI (trial decryption).
- **Existing position: held** in the specification. Whether any post-quantum key-private construction exists is open (`Q-pq-key-privacy`) and is not a seam matter.
- **Foreclosing instance:** a settlement contract that hard-codes one statement version, or records recipient keys in a fixed field outside the version's transcript. **Loss:** degrades step 3 (`C-key-private-delivery` cannot be added).
- **Needed by:** steps 3, 4; `C-key-private-delivery`; the note encryption of both value-transfer candidates.

#### SC-capability-profile

- **Condition:** the capability vocabulary adapters declare, and the compatibility statement that records it, is extensible, so a metadata profile over F1–F9 can be declared per member and read by a client before it publishes or reads.
- **Clause:** P15 (Adapters Declare Capabilities; Adapter Composition and Capability Declaration); P4 (strict framing). **Layer:** chain.
- **Existing position: state.** Declaration is part of every interface (P15), but no metadata vocabulary is named, and under strict framing a fixed-field statement encoding would refuse a later field.
- **Foreclosing instance:** a compatibility-statement encoding with a closed set of value identifiers. **Loss:** precludes `C-declared-exposure-profile` in its recorded form, and so the consumption-privacy answer that "an adapter for private content needs ... before it ships" (cryptography.md, Dependency Graph Privacy), which binds through concept `R01` (`S-profile-is-the-answer`).
- **Needed by:** step 3; `C-declared-exposure-profile`.

#### SC-no-unpadded-length

- **Condition:** no public field states a private object's unpadded plaintext length; the declared size is the ciphertext size.
- **Clause:** Manifest Bounds Validation; payload cipher "Length-preserving"; `Hash-Card` fields (`BS15`). **Layer:** chain, UI.
- **Existing position: held** as written: the manifest declares total size, the cipher preserves length, and no other size field exists, so padding inside the plaintext pads every public size (deduction; `C-padme-padding`).
- **Foreclosing instance:** a `Hash-Card` or entry format that adds a plaintext-length field. **Loss:** degrades step 3.
- **Needed by:** step 3; `C-padme-padding`.

#### SC-scope-open

- **Condition:** the `kem` identity-scope value set and the parameter-set liveness record are not bound to exactly one asset any further than the existing position binds them.
- **Clause:** Credential KEM (identity-scope value identifiers); "A parameter set belongs to the asset"; `live_parameter_set_digests_64B[]` (`BS15`, `BS35`). **Layer:** chain.
- **Existing position: held** for the value identifiers. The one-asset binding is defined behavior; whether a scope over a series of entries can exist is `Q-entry-series-credential`'s, and a change to defined behavior would be an owner matter, not a seam. **State:** the gated document adds no further one-asset binding (for example, a liveness record keyed only by asset).
- **Foreclosing instance:** a parameter-set registry whose key admits one asset and no other scope. **Loss:** degrades (the entries-times-recipients cost term of `S-entry-cost-term` stays).
- **Needed by:** step 4; `Q-entry-series-credential`. Conditional: confirmed or dropped by that question.

### Network layer

#### SC-operator-block-header

- **Condition:** whatever object the first implementation defines as the block a node operator emits (`UC05`, `UC06`, `C07`), its format lets the body be replaced by ciphertext while a signed header (author, own hash, back-links, type) stays readable, lets a back-link target an object whose body the linker cannot read, and has merge and linking rules that read only header fields.
- **Clause:** none in the existing position (P18); nearest are `CT-METAREF-V1` and the `Merkle-CRDT` overlay (`BS11`, `BS15`, `BS24`). **Layer:** network.
- **Existing position: state** (silent). Defining the operator block is outside this area; the condition binds its definition.
- **Foreclosing instance:** a signed block format interleaving body and header fields, or a link rule that checks the linked body. **Loss:** precludes reading C1 and reading D (`R01`).
- **Needed by:** steps 5, 7; `C-group-encrypted-mesh-block`, `C-anchored-private-subledger-block`.

#### SC-attestation-scope

- **Condition:** an attestation record states what was verified: inclusion and public checks only, header structure only, or contents.
- **Clause:** `CT-METAREF-V1` `kind` and `schema_nsid` (`BS15`); no `UC06` attestation record is defined. **Layer:** network; chain where anchored.
- **Existing position: held** if attestations are `CT-METAREF-V1` records, whose `kind` and `schema_nsid` can type the scope (P13); **state** if the first implementation defines another attestation format.
- **Foreclosing instance:** an untyped attestation ("operator verified block X"). **Loss:** degrades: a non-entitled attester would appear to vouch for plaintext it cannot read (`S-non-entitled-verification-is-structural`), and typed attestations added later leave earlier ones ambiguous.
- **Needed by:** steps 5, 6; readings B, C, D.

#### SC-relay-stem-admissible

- **Condition:** Layer 1 transaction relay admits a stem phase before diffusion, with Stage A checks over public fields at each stem node.
- **Clause:** P5 (`BS22`); P17 (`BS09`, `BS24`); T3. **Layer:** network.
- **Existing position: held** in part: optional `Dandelion++` relay privacy is named (P17); Stage A reads only public fields (P5); CometBFT admits application-level dissemination with its own mempool gossip turned off, the proposer adding transactions "via `PrepareProposal`" (T3); compact block relay already heals transactions a peer has not seen (P17). **State:** no peer-scoring or validity rule penalizes delayed forwarding.
- **Foreclosing instance:** a relay rule that scores down or disconnects a peer that does not flood a transaction on receipt. **Loss:** degrades step 3 (`C-stem-relay`).
- **Needed by:** step 3; `C-stem-relay`.

#### SC-read-transport-open

- **Condition:** `IEntitlementStateAdapter` admits evaluation of the per-attempt view by the client over a retrieved entitlement leaf and its `ct_getProof` path, so the query transport can be private-information retrieval and no read requires naming the `AttemptContext` to a server.
- **Clause:** P16 (`BS23`, `BS36`, `XA-06`; Capability-Only Adapter Isolation). **Layer:** network, UI.
- **Existing position: state.** `ct_getProof` serves inclusion proofs and the view is "a pure read-only state view" (P16), so client-side evaluation over a proven leaf is computable (deduction); the adapter interface itself is not specified to that depth.
- **Foreclosing instance:** an adapter interface that exposes only server-evaluated `evaluateAuthorization`. **Loss:** degrades step 3 (`C-pir-reads`).
- **Needed by:** step 3; `C-pir-reads`.

#### SC-mls-metadata

- **Condition:** if entry keys or private blocks sync over `MLS`, `GroupID` and `Epoch` are stripped and group operations travel encrypted.
- **Clause:** `BS21`, `BS42`; `X-public-mls-group-ops`. **Layer:** network.
- **Existing position: held** for geo-tags (`BS21`). **State** only if the first implementation builds `MLS` circles: the stripping is then general, not geo-tag specific. Conditional on `Q-entry-key-delivery-mls`.
- **Foreclosing instance:** a circle format that carries `GroupID` and `Epoch` in cleartext over public gossip. **Loss:** degrades step 3.
- **Needed by:** steps 3, 4; `Q-entry-key-delivery-mls`; reading C.

### Summary of the consolidated list

"Build?" asks whether holding the condition requires implementing any part of private entries or private blocks in the first implementation.

| ID | Layer | Clause constrained | Existing position | If foreclosed | Steps | Serves | Build? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `SC-public-acceptance` | chain | `BS01`, `BS22`, `BS05`, Signed Intent | held | precludes | 1, 2 | `R01`, `R05` | no |
| `SC-no-body-dependence` | chain, network | `BS01`, `BS11`, `BS24`; `UC05`, `C07` | held; state for operator-block links | precludes | 5, 7 | `R01`, `R05` | no |
| `SC-opaque-bytes-committed` | chain | `BS08`, `BS23`, `BS07`, `BS22` | held; state for archive lookup | precludes (retention); degrades (index) | 2 | `R01` | no |
| `SC-typed-framing` | chain | `BS08`, `BS23`, `BS33` | state | degrades | 2 | `P01` mainly | no |
| `SC-hiding-commitment-declared` | chain, UI | Disclosure Modes; `BS15`, `BS35` | held in spec; state for encodings | precludes | 6 | `R02` | no |
| `SC-schema-open` | chain, network | `BS15`, `BS35`, `BS36`; Manifest Bounds | held | precludes | 4, 6 | `R01`, `R02` | no |
| `SC-replay-identifiers` | chain | `BS22`, `X33` | held; state (no funded-account prerequisite) | degrades | 2 | `P01` | no |
| `SC-fee-payer-separable` | chain | `LC07` | held | — | 2 | `P01`, step 3 | no |
| `SC-principal-unbound` | chain | `LC07`, `BS22`, `BS36`, `BS37` | held in part; state | degrades | 3 | step 3 | no |
| `SC-verifier-admission` | chain | `BS26`; disabled slots | held | degrades | 2 | `P01` | no |
| `SC-proof-dispatch-by-registry` | chain | `BS05`, `BS22`, `BS23` | state | degrades | 2 | `P01` | no |
| `SC-permanent-slots` | chain | `BS07`, `BS22`, `Q15` | held; state for the rent model | precludes | 2 | `P01`, `R01` | no |
| `SC-parameters` | chain | `BS22`, `Q15`, `BS05` | parameter | degrades | 2 | `P01`, `R01` | no |
| `SC-contract-principals` | chain | `Locks`, `payment/contract_asset` | state | `P01` only | 2 | `P01` | no |
| `SC-topics-not-mandated` | chain | `BS30` | state | precludes (`P01`); degrades (step 3) | 2, 3 | `P01`, step 3 | no |
| `SC-optional-public-hints` | chain | `BS05` | held | degrades | 2, 3 | step 3 | no |
| `SC-lc03-boundary` | chain | `LC03`, `BX03` | held (invariant) | — | 2 | `P01` | no |
| `SC-delivery-version-selectable` | chain, UI | Credential Delivery; Delivery Proof | held | degrades | 3, 4 | step 3 | no |
| `SC-capability-profile` | chain | Adapter Composition; `BS33` | state | precludes | 3 | step 3, concept `R01` | no |
| `SC-no-unpadded-length` | chain, UI | Manifest Bounds; cipher contract | held | degrades | 3 | step 3 | no |
| `SC-scope-open` | chain | Credential KEM; `BS15`, `BS35` | held; state (no added binding) | degrades | 4 | cost | no |
| `SC-operator-block-header` | network | none (operator block undefined) | state | precludes | 5, 7 | `R01` | no |
| `SC-attestation-scope` | network | `BS15` | held if `CT-METAREF-V1`; else state | degrades | 5, 6 | `R02` | no |
| `SC-relay-stem-admissible` | network | `BS09`, `BS22`, `BS24` | held in part; state | degrades | 3 | step 3 | no |
| `SC-read-transport-open` | network, UI | `BS23`, `BS36`, `XA-06` | state | degrades | 3 | step 3 | no |
| `SC-mls-metadata` | network | `BS21`, `BS42` | held for geo-tags; conditional | degrades | 3, 4 | step 3 | no |

Counts (deduction from the entries): eight are held as written with nothing further to state (`SC-public-acceptance`, `SC-schema-open`, `SC-fee-payer-separable`, `SC-verifier-admission`, `SC-optional-public-hints`, `SC-lc03-boundary`, `SC-delivery-version-selectable`, `SC-no-unpadded-length`); one is a parameter (`SC-parameters`); seventeen carry a **state** obligation for the gated document: ten are held in part by the existing position (`SC-no-body-dependence`, `SC-opaque-bytes-committed`, `SC-hiding-commitment-declared`, `SC-replay-identifiers`, `SC-principal-unbound`, `SC-permanent-slots`, `SC-scope-open`, `SC-attestation-scope`, `SC-relay-stem-admissible`, `SC-mls-metadata`) and seven rest on text it does not have (`SC-typed-framing`, `SC-proof-dispatch-by-registry`, `SC-contract-principals`, `SC-topics-not-mandated`, `SC-capability-profile`, `SC-operator-block-header`, `SC-read-transport-open`). None is **build**.

## Clauses named in step 1, dispositioned

Each clause step 1 names ([notebook, Step 1](../../../private-transactions-research-notebook.md#step-1--introduction-is-additive)), with what it must keep open and the conditions that say so (deduction from the entries above).

| Clause named in step 1 | Disposition | Conditions |
| --- | --- | --- |
| Transaction kinds and `schema_nsid` typing (`Hash-Card` `schema_nsid`, `CT-METAREF-V1` `kind`, `BS15`, `BS35`) | `schema_nsid` and `kind` are open as written; no Layer 1 transaction kind is needed for private entries, which travel as calls (`S-contract-call-carriage`); a transaction-type discriminator is not in the existing position and is needed only to give later kinds their own framing | `SC-schema-open`, `SC-public-acceptance`, `SC-typed-framing`, `SC-attestation-scope` |
| `txid` and replay identifiers over canonical unsigned fields (`X33`) | held: unchanged by any candidate; nullifiers are already named replay identifiers | `SC-replay-identifiers` |
| Stage A mempool checks over public fields (`BS22`) | held: every Stage A check is over public fields | `SC-public-acceptance`, `SC-replay-identifiers`, `SC-fee-payer-separable`, `SC-principal-unbound` |
| Metering of opaque bytes (`BS07`, `BS22`) | held: `archive_bytes` meters the unsigned bytes of any transaction; slots are refundable, never forcibly deleted; caps are parameters | `SC-opaque-bytes-committed`, `SC-permanent-slots`, `SC-parameters` |
| Header roots over opaque bodies (`tx_envelope_root_64B`, `BS23`) | held for commitment and retention; state for archive lookup by key and for per-kind witness segregation | `SC-opaque-bytes-committed`, `SC-typed-framing` |
| `Block-STM` access hints (`BS05`) | held: optional, over public keys | `SC-optional-public-hints`, `SC-parameters` (hotspot cap) |
| `receipts_root_64B` event topics (`BS30`) | state: no identity-bearing topic may be mandated for every call or movement | `SC-topics-not-mandated` |
| The `envelope` and `kem` adapter families | held: families admit members additively; the delivery-statement version is per deployment; the identity-scope value set is open | `SC-delivery-version-selectable`, `SC-verifier-admission`, `SC-scope-open`, `SC-capability-profile` |
| The reach of the public-auditability invariant (`LC03`, `BS09`) | held: it confines hidden value to opt-in contracts and leaves private entries, which carry no scarcity state, outside its reach | `SC-lc03-boundary` |

Beyond the clauses step 1 names, the tests reached four clauses it did not name: strict wire framing (`BS33`, through `SC-typed-framing` and `SC-capability-profile`), the Stateless Proof Pool's verifier list (`BS05`, `BS23`, through `SC-proof-dispatch-by-registry`), the `Locks` and payment-asset payer rules (through `SC-contract-principals`), and the undefined operator block (through `SC-operator-block-header` and `SC-no-body-dependence`).

## Acceptance checks of step 2, dispositioned

Every check the existing position applies on the path from submission to read, with what a private entry (reading B), an anchor (reading D), and a value-transfer candidate need of it.

| Acceptance check | Where stated | Private entry or anchor | Value-transfer candidate (`P01`) | Conditions |
| --- | --- | --- | --- | --- |
| Size `≤ 1.5 MiB` | Stage A (`BS22`) | public; met | public; proof size unknown | `SC-parameters` |
| Nonce freshness | Stage A | met by the author's principal or a fresh one | met by a one-time key at nonce zero | `SC-replay-identifiers` |
| `QuotaAllowance` or fee solvency | Stage A (`LC07`) | met by author or sponsor | met by sponsor | `SC-fee-payer-separable`, `SC-principal-unbound` |
| `0x03` sender and sponsor signatures | Stage A | public; met | one-time `ML-DSA-87` key; met | — |
| `0x09`/`0x0A` pre-verification | Stage B; Stateless Proof Pool (`BS05`) | not used by reading B; used unchanged by `C-entry-native-suite` | needs dispatch by registry, else verified in execution | `SC-proof-dispatch-by-registry`, `SC-verifier-admission` |
| `PrepareProposal` within 3D limits | Phase 3 (`BS22`) | metered as `archive_bytes` | witness bytes metered | `SC-parameters`, `SC-typed-framing` |
| `ProcessProposal` and `FinalizeBlock` execution (`Block-STM`) | Phase 3; T4 | contract execution over public bytes; deterministic | public checks plus proof verification; deterministic | `SC-public-acceptance`, `SC-optional-public-hints`, `SC-permanent-slots` |
| Multi-root header verification | Phase 3 (`BS23`) | ciphertext under `tx_envelope_root_64B` | proof under `witness_root_64B` only with typed framing | `SC-opaque-bytes-committed`, `SC-typed-framing` |
| Delivery-gated atomic entitlement transitions (`LC02`) | State and Execution Invariants | unchanged for view entitlements under `C-entry-native-suite` | not touched; crossings are public | `SC-lc03-boundary` |
| `T1`–`T4` lock checks | `Locks` (`BS36`) | unchanged | lock paid from a pool needs a contract payer | `SC-contract-principals`, `SC-lc03-boundary` |
| Receipts and event topics | `BS30` | topics as the kind declares | commitments and nullifiers only | `SC-topics-not-mandated` |
| Per-attempt `evaluateAuthorization` reads | Phase 4 (`XA-06`) | unchanged; overlay reads need client-side evaluation | — | `SC-read-transport-open` |
| Linking and attesting (`UC05`, `UC06`) | concept; no record defined | public part only for non-entitled operators | public checks only | `SC-no-body-dependence`, `SC-operator-block-header`, `SC-attestation-scope` |

No check needs plaintext, a decryption secret, or a body Layer 1 does not hold (deduction from the rows; agrees with `S-private-part-outside-consensus`).

## The list against the requirements

Deduction from the entries above, against [private-transactions-requirements.md](../../../private-transactions-requirements.md).

- **`R01` (introduced later; no decision precludes them).** Met if the gated document holds the twenty-six conditions: each foreclosing instance named above is the decision that would preclude a recorded candidate, and none of those decisions is forced by anything the existing position states.
- **`R02` (readable only by entitled parties).** The list keeps step 4's delivery and step 6's verification open (`SC-hiding-commitment-declared`, `SC-schema-open`, `SC-delivery-version-selectable`); which entitlement form `R02` means is `Q-view-entitlement-form`'s.
- **`R03` (post-quantum).** No condition introduces a primitive; each keeps open a slot the existing post-quantum set (step 8) fills or a later admission fills under the same set.
- **`R04` (one layer each).** Every condition names its layer; none moves a mechanism across layers. `SC-archive-locator`, which would have, is dropped below.
- **`R05` (private blocks never block consensus).** Readings B, C, and D leave consensus able to decide on public data alone exactly when `SC-public-acceptance` and `SC-no-body-dependence` hold; reading A, the only reading that would block, is already excluded (`X-encrypted-consensus-block-body`). Proposed as `S-r05-by-body-independence`.
- **`N01` (not built now).** No condition is **build**.
- **`P01` (hidden-value transfers, preferred).** Six conditions serve `P01` alone or mainly (`SC-typed-framing`, `SC-replay-identifiers`, `SC-verifier-admission`, `SC-proof-dispatch-by-registry`, `SC-contract-principals`, `SC-lc03-boundary`), and two more in part (`SC-permanent-slots`, `SC-topics-not-mandated`). Each is a generality, not a build, so holding them costs the first implementation nothing it would otherwise build (deduction); dropping them would let the owner's preference lapse by default rather than by decision.

## The list against what is still open

`I01` must not wait on an answer the list could change. Each open item, and whether its outcome could add a **build** condition (deduction):

| Open item | Outcomes it may reach | Effect on the list |
| --- | --- | --- |
| Owner: which of readings B, C, D "private blocks" names; C1 or C2 (`Q-private-block-object`) | any subset | The list is the union over all three readings and both variants, so every outcome is covered; a choice can only make some conditions unnecessary. |
| Owner: whether hidden-value transfers are in scope (`P01`) | in or out | Out removes the `P01` conditions; in needs nothing more of the first implementation. |
| Owner: which metadata cells a private entry must hide (`Q-metadata-exposure`) | baseline or any set of overlays | Every overlay's condition is already listed. A requirement to hide principal-level ownership would need zero-knowledge entitlement proofs, which `LC03` confines to a separate overlay registry: a user-space contract under `SC-public-acceptance`, not a change to canonical state. |
| `Q-view-entitlement-form` | (a) the bearer `Entitlement`; (b) a separate view-right registry contract; (c) a change to canonical `Entitlement` semantics | (a) and (b) need no condition beyond the list ((b) is a user contract under `SC-public-acceptance` and `SC-contract-principals`). (c) would change an invariant ("No Party May Selectively Withhold an Entitlement Holder's Ability to Decrypt or Transfer") or defined behavior, which is an owner decision, not a seam the first implementation could hold or foreclose. |
| `Q-entry-key-delivery-mls` | candidate or excluded | `SC-mls-metadata` covers the candidate case. |
| `Q-entry-series-credential` | candidate or excluded | `SC-scope-open` covers it; a defined-behavior change would be an owner matter as in the row above. |
| `Q-unlinkable-sponsorship` | candidate or excluded | `SC-principal-unbound` and `SC-fee-payer-separable` keep any sponsor-side construction open; a construction verified by proof needs `SC-verifier-admission`. |
| `Q-pq-key-privacy` | candidate or excluded | `SC-delivery-version-selectable` and `SC-verifier-admission`. |

No open item can turn a listed condition into **build**, and the only outcomes not covered by a condition are changes to an invariant or to defined behavior, which no first-implementation decision could hold open and which are the owner's to make (deduction). `I01` therefore does not wait on any of them.

## Dropped and excluded

### SC-archive-locator, dropped

Handed by `Q-entry-key-delivery`: "`transport_locators` and `ISwarmTransportAdapter` do not exclude a locator form that resolves to Layer 1 archive, so an entry's ciphertext could travel as calldata; its `R04` placement is for the seam question to rule on."

- **Ruling (deduction).** Two cases separate. (i) An entry's ciphertext carried as the `call_payload` of a registry call (reading B) is an envelope-sized opaque payload of the same class as `E_n`, which the ledger already holds (P13: "It stores ... settlement history (`E_n`)"); it needs no locator, being found by its transaction, and it is held by `SC-public-acceptance` and `SC-opaque-bytes-committed`. (ii) A `Hash-Card` deployment whose ciphertext and header sidecar are placed in Layer 1 archive through a locator puts in Layer 1 what P13 assigns to the swarm: "The ledger never stores package tarballs, media pieces, or header sidecars." `C-entry-native-suite` needs a sidecar (its capsules, `122.4–151.6 KiB` at Cat 5), so the locator form would place sidecars in Layer 1.
- **Disposition.** Not a seam condition: case (i) needs no locator, and case (ii) conflicts with the existing position's placement and so with `R04` and `C01`. The instance of case (ii) is proposed as `X-sidecar-in-l1-archive`. Core Philosophy statements carry no statement-class label in blockchain.md; the record reads this one as the existing position's placement of bulk bytes, which `R04` ("The construction places each mechanism in one layer") binds through concept `C01`.

### X-sidecar-in-l1-archive (proposed)

- **Exact failed instance:** a transport locator under which a `Hash-Card` deployment's header sidecar, or its ciphertext of swarm size, is stored as Layer 1 calldata or archive and resolved from there.
- **Requirement it fails:** `R04` through concept `C01` and the existing position's placement, "The ledger never stores package tarballs, media pieces, or header sidecars" (blockchain.md, Core Philosophy).
- **Not excluded:** an envelope-sized ciphertext carried as the payload of a Layer 1 call under `C-private-entries-in-public-block`; a `Hash-Card` deployment whose bytes stay in the swarm.
- **Reopens only if:** the owner changes the placement of header sidecars, or the existing position admits a class of small deployments whose sidecars Layer 1 may hold.

### X-l1-validates-private-body (proposed)

- **Exact failed instance:** a Layer 1 validity rule (in `CheckTx`, `ProcessProposal`, or `FinalizeBlock`) that checks the contents of, or requires the availability of, an operator block or sub-ledger block whose body is encrypted to a group, before accepting a Layer 1 block or record that links or anchors it.
- **Requirement it fails:** `R05`, because validators without the group key could not decide validity, and concept `R01` through `BS01` if they held the key instead.
- **Not excluded:** Layer 1 acceptance of an anchor or link as an opaque commitment (`SC-no-body-dependence`); content verification by entitled operators off consensus (`S-non-entitled-verification-is-structural`).
- **Reopens only if:** a fetched primary source shows a construction under which validators decide such a rule from a public proof alone, in which case the rule reads a proof, not the body.

## Answer

**Which decisions would preclude private entries and private blocks, and what must each hold open?** Twenty-six seam conditions, listed above with the clause each constrains, its layer, its disposition against the existing position, its foreclosing instance, and the steps that need it. Of the thirty-three conditions the four earlier questions handed in, thirty-two are consolidated into twenty-five; `SC-archive-locator` is dropped, its sidecar instance excluded (`X-sidecar-in-l1-archive`); and `SC-no-body-dependence` is added for `R05`, with its failed instance excluded (`X-l1-validates-private-body`).

**Does the existing position preclude them?** No. As written, it holds eight conditions outright, holds one as a parameter, and holds ten more in part; it forecloses none. The central reason is that a Layer 1 transaction is a signed call to a contract with an opaque payload, user contracts are admitted, and every acceptance check reads public fields: an encrypted private entry, and the anchor of a private sub-ledger block, need no new transaction kind and no new consensus rule (`S-contract-call-carriage`).

**What the first implementation must hold open.** Seventeen conditions carry a **state** obligation: a generality the gated document must write into formats and interfaces it has not yet written, each paired above with the concrete first-implementation choice that would foreclose it. Seven of them bear on `R01`, `R02`, `R05`, or step 3's required consumption-privacy answer and would **preclude** if foreclosed: `SC-no-body-dependence` (operator-block links), `SC-opaque-bytes-committed` (retention), `SC-hiding-commitment-declared` (disclosure-mode field), `SC-permanent-slots` (no eviction), `SC-topics-not-mandated` (for `P01`), `SC-capability-profile`, and `SC-operator-block-header`. The rest would only **degrade** cost, throughput, or metadata overlays.

**`I01`: seam, not blocker.** No condition requires building any part of private entries or private blocks in the first implementation: every condition is held as written, a parameter, or a generality of a format or interface the first implementation builds anyway (deduction from the summary table, column "Build?"). The answer does not wait on the owner decisions still carried (readings B–D, `P01`, the metadata profile), because the list is their union, nor on the open queue questions, whose only uncovered outcomes are changes to an invariant or to defined behavior that no first-implementation decision could hold open (see [The list against what is still open](#the-list-against-what-is-still-open)). The answer holds on one obligation: `technical_approach` adopts the list, and in particular states the seventeen **state** conditions when it fixes the formats they name.

**Completion.** Every clause step 1 names and every acceptance check of step 2 is dispositioned in the two tables above, and the list states that no condition requires building private entries in the first implementation.

**Step 1 status proposed:** **closed**, with the bridge "the seam-condition list of `Q-seam-conditions`, adopted by `technical_approach`"; it reopens if `technical_approach` adopts a foreclosing instance named here, or if a later question hands a condition that is **build**. `I01` proposed settled as seam (`S-i01-seam`). The target remains not reached: steps 2–5 and 7 keep their own open obligations, and step 5 still waits on the owner's choice among readings, which this answer shows does not gate `technical_approach`.

## What the evidence does not settle

- **The first implementation's planned formats** do not exist yet (`technical_approach` is unwritten), so no planned format was checked; each **state** condition is a requirement on a format to be written, and whether the gated document meets it is for the walk after that document exists.
- **The operator block** of `UC05`/`UC06`/`C07` is undefined in the existing position; `SC-operator-block-header`, `SC-no-body-dependence`, and `SC-attestation-scope` constrain its definition without this area defining it.
- **Costs of holding the conditions** are not measured: in particular, contract-bytecode verification of proofs absent `SC-proof-dispatch-by-registry`, permanent calldata for proofs absent `SC-typed-framing`, and the locked deposit per never-deleted slot under `SC-permanent-slots`.
- **CometBFT version.** `E-cometbft-adr111` documents the `nop` mempool on branch `main`; which CometBFT release TorrentChain runs, and whether it carries that mempool type, is not fixed by the existing position (its stated alternative with "unmodified CometBFT since `v0.37.x`" covers the gap).
- **Commit identifiers** of the three GitHub captures: the GitHub API was refused; each is identified by branch, path, size, and sha256 instead.
- **Statement class of Core Philosophy.** blockchain.md labels every rule with one of four classes, but its Core Philosophy bullets carry no label; `X-sidecar-in-l1-archive` reads the placement sentence as binding through `R04`, and would need the owner's reading if that is disputed.

## Proposed entries for integration

The rows below are written for the notebook: their links are relative to [private-transactions-research-notebook.md](../../../private-transactions-research-notebook.md), where integration places them.

### Settled reasoning

| ID | Conclusion | Limit of the conclusion and reopening condition |
| --- | --- | --- |
| S-contract-call-carriage | In the existing position an encrypted private entry (reading B), and the anchor of a private sub-ledger block (reading D), need no new transaction kind or consensus rule: each is a Signed Intent calling a user contract whose `call_payload` carries ciphertext and a hiding commitment, committed under `tx_envelope_root_64B`, metered as `archive_bytes`, admitted by Stage A over public fields, and executed deterministically over public bytes. Support: blockchain.md Terminology (Signed Intent), Transaction Format (`BS08`, `BS22`, `BS23`), Core Philosophy (`LC03` programmability), `BS01`; `E-cometbft-abci-methods` (`CheckTx`), `E-cometbft-abci-app-requirements`. From `Q-seam-conditions`. | Holds while user contracts are admitted and Stage A reads only public fields. Reopens if the first implementation restricts contract deployment or parses payloads at ingress. |
| S-r05-by-body-independence | Readings B, C, and D meet `R05` exactly when Layer 1 validity reads public fields only (`SC-public-acceptance`) and never depends on the availability or contents of a body outside Layer 1 (`SC-no-body-dependence`); reading A, the only reading that blocks consensus, is already excluded. Deduction from `S-private-part-outside-consensus`, `BS01`, `BS11`, `E-cometbft-abci-app-requirements`. From `Q-seam-conditions`. | Reopens on a reading not among A–D, or if `R05` changes. |
| S-seam-list-union | The seam-condition list is the union over readings B, C (C1 and C2), and D, over both outcomes of `P01`, and over every metadata profile, so its adoption does not wait on the owner decisions those questions carry; the open queue questions can add only conditions already listed or changes to an invariant or defined behavior, which are owner decisions and not seams. Deduction. From `Q-seam-conditions`. | Reopens if an answered question hands a condition not on the list. |
| S-i01-seam | `I01` is settled as a seam, not a blocker: no seam condition requires building any part of private entries or private blocks in the first implementation; each is held by the existing position as written, a governed parameter, or a generality of a format or interface the first implementation builds anyway, which `technical_approach` must state. Deduction from the [consolidated list](scratch/private-transactions/Q-seam-conditions/working-record.md#consolidated-seam-conditions). From `Q-seam-conditions`. | Holds against the existing position as read on 2026-12-14, before `technical_approach` exists. Reopens if a later question hands a condition that is **build**, or if the owner reads "seam" (`R01`) as requiring some part built now. |

### Exclusions

| ID | Method or assumption | Disposition and reason | Reopen only if |
| --- | --- | --- | --- |
| X-sidecar-in-l1-archive | A transport locator under which a `Hash-Card` deployment's header sidecar, or its swarm-sized ciphertext, is stored in Layer 1 calldata or archive (the sidecar instance of the handed `SC-archive-locator`). From `Q-seam-conditions`. | Excluded as an instance. Fails `R04` through concept `C01` and the existing position's placement, "The ledger never stores package tarballs, media pieces, or header sidecars" (blockchain.md, Core Philosophy). Does not exclude an envelope-sized ciphertext carried as a call payload (`C-private-entries-in-public-block`). | The owner changes the placement of header sidecars, or the existing position admits small deployments whose sidecars Layer 1 may hold. |
| X-l1-validates-private-body | A Layer 1 validity rule that checks the contents of, or requires the availability of, a group-encrypted operator block or sub-ledger block before accepting a Layer 1 block or record that links or anchors it. From `Q-seam-conditions`. | Excluded as an instance. Fails `R05` (validators without the group key cannot decide), and concept `R01` through `BS01` if validators held the key. Does not exclude opaque anchors or links. | A fetched primary source shows validators deciding such a rule from a public proof alone. |

### Evidence

| ID | Primary source | Level | Evidence and use |
| --- | --- | --- | --- |
| E-cometbft-adr111 | CometBFT, "ADR 111: `nop` Mempool", Status: Accepted (changelog 2023-11-07 to 2023-11-22), `cometbft/cometbft` branch `main`, `docs/references/architecture/adr-111-nop-mempool.md` (324 lines, 18,422 bytes, sha256 `cbd2397712ab610c`), fetched 2026-12-14; commit not obtained (GitHub API refused). Captured: [cometbft-adr-111-nop-mempool.md](papers/cometbft-adr-111-nop-mempool.md). | reviewed, for the interface it documents | Passages: Context (lines 19–60), Proposal (113–121), Alternative Approaches 4 (134–141), Detailed Design and Configuration (146–200). CometBFT admits application-level transaction dissemination, the proposer adding transactions through `PrepareProposal`. Supports `SC-relay-stem-admissible`. From `Q-seam-conditions`. |
| E-eip-2718 | Zoltu, EIP-2718 "Typed Transaction Envelope", Status: Final, created 2020-06-13, `ethereum/EIPs` branch `master`, `EIPS/eip-2718.md` (79 lines, 6,825 bytes, sha256 `876de14066ad67c9`), re-fetched 2026-12-14 byte-identical to the existing capture. Captured: [eip-2718.md](papers/eip-2718.md). | reviewed | Passages: Abstract (line 14), Motivation (16–22), Transactions (29–37), Receipts (39–47). Without a type discriminator, new transaction types had to be distinguished "based only on the encoded payload". Supports `SC-typed-framing`. From `Q-seam-conditions`. |
| E-cometbft-abci-methods | CometBFT specification, `ABCI++` "Methods", `cometbft/cometbft` branch `main`, `spec/abci/abci++_methods.md` (954 lines, 78,212 bytes, sha256 `0f0d2adf76514f27`), re-fetched 2026-12-14 byte-identical to the existing capture; the blockchain notebook registers the same text as `BE68`. Captured: [cometbft-abci++_methods.md](papers/cometbft-abci++_methods.md). | reviewed, for `CheckTx` only | Passages: `CheckTx` (lines 130–168): application-defined ingress validity against current state; rejected transactions are neither broadcast nor proposed. Supports `SC-public-acceptance`, `SC-replay-identifiers`, `S-contract-call-carriage`. From `Q-seam-conditions`. |

`E-pt-blockchain-spec` and `E-pt-crypto-spec` are reused; this record read blockchain.md in full and cryptography.md at the sections listed under [Sources and access](#sources-and-access), so their passage lists may be extended by those sections at integration.

### Candidates and questions

No candidate is proposed: a seam condition is a property of the first implementation, not a construction. No queue question is proposed. `Q-seam-conditions` leaves the queue.

### Critical path changes proposed

- **Step 1:** **closed**. Bridge: the seam-condition list of `Q-seam-conditions`, adopted by `technical_approach`; checked against `R01`, `R05`, concept `R02`; reopens if `technical_approach` adopts a foreclosing instance named in the list or a later question hands a **build** condition.
- **Step 5:** unchanged (**open**, keyed to the owner's choice among readings), with the note that the choice does not gate `technical_approach` (`S-seam-list-union`).
- **Step 7:** unchanged; the placement of private blocks follows step 5, and `SC-no-body-dependence` and `SC-operator-block-header` hold every placement open meanwhile.
- **Order of work:** the sentence "`Q-seam-conditions` is the obligation the gated document depends on and is worked first" is discharged.
- **Do Not Re-Propose:** add `X-sidecar-in-l1-archive` and `X-l1-validates-private-body`.

## Report items

- **Done:** the question is answered; the scratchpad is this file; one new capture, [cometbft-adr-111-nop-mempool.md](../../../papers/cometbft-adr-111-nop-mempool.md).
- **For the gated document (through the walk and integration, not written here):** `technical_approach` must state the seventeen **state** conditions, each with its foreclosing instance avoided, and must define the node-operator block (`UC05`, `UC06`, `C07`) under `SC-operator-block-header`, `SC-no-body-dependence`, and `SC-attestation-scope`.
- **Owner queue:** nothing new. The decisions already carried (readings B–D and C1/C2; hidden-value scope under `P01`; which metadata cells a private entry must hide) are unchanged and, by `S-seam-list-union`, do not gate `technical_approach`.
