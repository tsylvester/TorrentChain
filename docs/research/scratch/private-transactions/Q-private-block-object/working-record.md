# Q-private-block-object — Working Record

Area: `private-transactions`. Question, from the [research queue](../../../private-transactions-research-notebook.md#research-queue): "What object does "private block" name: a chain block, a block of private entries under public header commitments, or a mesh block a node operator emits encrypted to a group, and what stays public in each?"

Required output: for each reading, its layer, its public and encrypted parts, what `UC05` linking and `UC06` attestation verify, and its fit with consensus never holding secrets (`BS04`, `BS05`, `BS12`, `BS23`); the readings left standing go to the owner as a decision. Complete when each reading is dispositioned or carried to the owner.

Step bridged: step 5 of the [backward chain](../../../private-transactions-research-notebook.md#step-5--the-private-block-is-a-placed-object) ("The private block is a placed object"), which also gates step 7's placement of private blocks in the [critical path](../../../private-transactions-critical-path.md).

## Reopening check

The area notebook's Settled Reasoning, Exclusion and Deferral Ledger, Candidate Register, and Answered Questions are empty, and the critical path's Do Not Re-Propose table is empty. Nothing settled or excluded is reopened by this record. The existing position ([cryptography.md](../../../cryptography.md), [blockchain.md](../../../blockchain.md), [blockchain-research-notebook.md](../../../blockchain-research-notebook.md)) is read as binding through concept `R01` and is not reopened; where a reading collides with it, the collision is stated and the reading is dispositioned against it.

## Where "private block" comes from

The owner records use "block" in two senses, both quoted from [concept.md](../../../../planning/concept.md):

- The phrase itself: concept summary, "maintains a public registry of arbitrary transaction types, including encrypted private transactions and blocks"; outcome `O05`, "A public registry accepts arbitrary transaction types, including encrypted private transactions and blocks"; owner on `O05`, "Encrypted private transactions and blocks should probably be a research area".
- Blocks node operators make: `UC05`, "obtain their new blocks, verify those blocks, and include links to those verified blocks in my own blocks"; `UC06`, "collect their gossip, transactions, and other registry events, verify those events, sign the verified events to prove I've verified them, and emit new blocks into the mesh for others to collect"; `US07`, `US08`, `US09`.
- Placement constraint: `C02`, the owner on `blockchain.md`, "the document describes the scarcity & anchor ledger as a BFT and holds the mesh features for swarm, gossip, and local indexer"; `C01`, "We have to keep a clear distinction between chain, network, and UI."

The `O05` sentence makes the registry the party that "accepts" private blocks. `UC05`/`UC06` make the node operator the party that emits, verifies, links, and attests blocks. The owner records do not say whether the `O05` "blocks" are the `UC05`/`UC06` blocks. That identity is itself part of what this question carries to the owner.

## What the existing position says about blocks

Deduction from reading the existing position, each fact cited:

- The only block object the existing position defines is the Layer 1 `CometBFT` block: proposed by validators, executed through `ProcessProposal` and `FinalizeBlock` with `Block-STM`, header committing `state_root_64B`, `ancestry_mmr_root_64B`, `receipts_root_64B`, `tx_envelope_root_64B`, `witness_root_64B`, `validators_hash_64B` ([blockchain.md, Multi-Root Block Header](../../../blockchain.md#multi-root-block-header-bounded-proofs-offline-mesh-checkpoints-and-verifiable-quorum--event-rpcs-layer-1--chain-trd); `BS04`, `BS05`, `BS12`, `BS23`, `BS30`).
- Validators are the only block producers there; the Roles table names Validator, Archive / Quorum RPC Operator, Sponsor / Relayer, and Swarm Seeder, and no "node operator" who emits blocks ([blockchain.md, Terminology, Roles](../../../blockchain.md#roles)).
- Layer 2 carries non-consensus `CT-METAREF-V1` records (`id_unsigned_64B`, `author_64B`, `kind`, `schema_nsid`, `refs_64B[]`, `payload`) as join-semilattice `Merkle-CRDT` DAGs over `GossipSub v1.1` (`BS11`, `BS15`, `BS24`; [blockchain.md, Layer-2 Social `Merkle-CRDT` Gossip](../../../blockchain.md#compact-block-relay-link-cost-swarm-routing-social-merkle-crdt-gossip-and-zkp-geo-tags-layer-1-p2p--layer-2-overlay--network-trd)). `BQ02a` names the overall shape a "Dual-Plane Mesh Architecture": prefix shardchains for 1:1 scarcity, `Merkle-CRDT` append-only sub-DAGs for partition-tolerant content and social records ([blockchain-research-notebook.md, `BQ02a`](../../../blockchain-research-notebook.md#bq02a--block-mesh-splintermerge-topologies--scarcity-invariants-log-4-be29be35)).
- Search of [blockchain.md](../../../blockchain.md) and [blockchain-research-notebook.md](../../../blockchain-research-notebook.md) for "node operator", "block mesh", "block-mesh", and "attestation" (case-insensitive) finds no object that is the `UC05`/`UC06` operator block; the matches are the `BQ02a` heading and upstream-ingest attestations (`0x0B`/`0x0D`, `in-toto`). The existing position therefore does not define the operator's block.
- Consensus Orders Scarcity and Never Holds Secrets: "Neither validators, proposers, nor contract execution ever generate, hold, or release private decryption material" ([blockchain.md, Consensus and Ordering Invariants](../../../blockchain.md#consensus-and-ordering-invariants)); `BS01`.
- Opaque bytes are already accepted publicly: the segregated witness envelope commits `(UnsignedIntent, E_n)` under `tx_envelope_root_64B` with `E_n` an encrypted credential envelope retrievable from archive, and `archive_bytes` is a metered dimension (`BS07`, `BS08`, `BS22`, `BS23`; [blockchain.md, Transaction Format](../../../blockchain.md#transaction-format-two-stage-mempool-and-witness-segregation-layer-1--chain-trd)).
- Subgroup-private Layer 2 payloads exist already for geo-tags: `MLS` suite `0x0022` epoch keys exported into headerless `AE1` ciphertexts with blinded `KMAC256` rendezvous tags, indistinguishable from random to non-members (`BS21`, `BS42`).

## Readings examined

The queue names three readings. Working them showed the first splits in two (an encrypted chain block versus a chain block carrying private entries), and the fetched sources show a fourth reading the queue did not name: a block produced by a group off the public ledger and anchored to it. The four readings examined:

- **Reading A — encrypted chain block.** A Layer 1 `CometBFT` block whose body (the transactions validators execute) is encrypted, so that parties outside a group cannot read it.
- **Reading B — private entries under public header commitments.** An ordinary public Layer 1 block, some of whose transactions carry private entries as opaque ciphertext under public commitments; "private block" names such a block, or the set of private entries one block orders.
- **Reading C — group-encrypted mesh block.** The block a node operator emits into the mesh under `UC05`/`UC06`, with its body encrypted to a chosen group.
- **Reading D — anchored private sub-ledger block.** A block of a ledger kept by a group (its own entries, ordered among the group), held encrypted to the group, whose commitment the public registry accepts and orders as one opaque record.

Proposed vocabulary for this record only: the **public part** of a reading is what any party without the view entitlement can read and check; the **encrypted part** is what only view-entitled parties can read.

## Sources

All fetched 2026-12-14 from `raw.githubusercontent.com`, at the head of the named branch on that date. The GitHub commits API was not reachable, so no commit hash is recorded; each capture is identified by its path, branch, fetch date, and the first 16 hex digits of the SHA-256 of the fetched bytes. Captured texts are byte-identical to the fetch except where noted.

- **E-fabric-private-data.** Hyperledger Fabric documentation, "Private data", `hyperledger/fabric`, branch `main`, `docs/source/private-data/private-data.md` (398 lines, sha256 `b58742aa319e769b`). Captured: [hyperledger-fabric-private-data.md](../../../papers/hyperledger-fabric-private-data.md). Passages examined: "What is a private data collection?" (lines 26–60), "When to use a collection within a channel vs. a separate channel" (lines 61–71), "Transaction flow with private data" steps 1–5 (lines 111–162), "Sharing private data" and "Private data sharing patterns" (lines 164–292). Level: **reviewed** for the interface it documents (what the ordered block holds and what the private-data path holds); Fabric is a permissioned ledger with classical cryptography, so the instance is not a candidate for `R03`.
- **E-fabric-private-data-arch.** Hyperledger Fabric documentation, "Private Data" reference, `hyperledger/fabric`, branch `main`, `docs/source/private-data-arch.rst` (460 lines, sha256 `c259505e19982212`). Captured: [hyperledger-fabric-private-data-arch.rst](../../../papers/hyperledger-fabric-private-data-arch.rst). Passages examined: private data dissemination and the pull at commit time (lines 183–235), "Protecting private data content" (lines 289–301), query limitations on peers that lack the private data (lines 347–365). Level: **reviewed**.
- **E-cometbft-abci-app-requirements.** CometBFT specification, "Requirements for the Application", `cometbft/cometbft`, branch `main`, `spec/abci/abci++_app_requirements.md` (1113 lines, sha256 `661abbdfbc217a20`). Captured: [cometbft-abci++_app_requirements.md](../../../papers/cometbft-abci++_app_requirements.md). Passages examined: Requirements 3–5 on `ProcessProposal` (lines 104–131), Requirements 11–12 on `FinalizeBlock` (lines 190–203). Level: **reviewed** for the determinism requirements; the existing position adopts `CometBFT` `ABCI 2.0` (`BS04`, `BS19`).
- **E-goquorum-private-public.** ConsenSys GoQuorum documentation, "Public and private transactions", `Consensys/doc.goquorum`, branch `main`, `docs/concepts/privacy/private-and-public.md` (75 lines, sha256 `83339676094316f5`). Captured: [goquorum-private-and-public.md](../../../papers/goquorum-private-and-public.md). Passages examined: the whole page, in particular lines 9–12 (payload replaced by a key to the encrypted payload), 53–63 (non-privy participants skip execution; private state is "not globally synchronized"), 65–75 (state verification and limitations). Level: **reviewed** for the interface; the linked "private transaction lifecycle" and "private transaction manager" pages were not fetched. GoQuorum is permissioned and classical, so the instance is not a candidate for `R03`.
- **E-holochain-private-entries.** Holochain developer documentation, `holochain/docs-pages`, branch `main`: `src/pages/concepts/3_source_chain.md` (138 lines, sha256 `4b0bfbfeb8581b53`), `src/pages/concepts/4_dht.md` (204 lines, sha256 `b4033d908075b5a7`), `src/pages/concepts/7_validation.md` (334 lines, sha256 `5814de17cfb5821d`), `src/pages/build/entries.md` (486 lines, sha256 `7d3e5b47008410e7`).
  - Captured: [holochain-concepts-3_source_chain.md](../../../papers/holochain-concepts-3_source_chain.md), [holochain-concepts-4_dht.md](../../../papers/holochain-concepts-4_dht.md), [holochain-concepts-7_validation.md](../../../papers/holochain-concepts-7_validation.md), [holochain-build-entries.md](../../../papers/holochain-build-entries.md); in the last, two embedded mermaid SVG lines (7,332 and 7,256 characters) are replaced by a capture note to respect the line limit, and no prose is altered.
  - Passages examined: source chain records and actions (3_source_chain lines 51–55, 94–112), private entries and the DHT (4_dht lines 25–45, 178–186), system-level validation and source chain forks (7_validation lines 38–48, 277–286), private entry type (entries line 67).
  - Level: **reviewed** for the documented behavior; the action's exact field list (whether a private entry's action carries the entry hash) is not stated in the passages read and is **not checked**.
- **E-zcash-zip307.** Zcash Improvement Proposal 307, "Light Client Protocol for Payment Detection", `zcash/zips`, branch `main`, `zips/zip-0307.rst` (621 lines, sha256 `fb129ba976391e88`), Status: Draft, Created 2018-09-17. Captured: [zcash-zip-0307.rst](../../../papers/zcash-zip-0307.rst). Passages examined: Security Model (lines 62–76), Compact Stream Format and Output Compression (lines 77–170). Level: **reviewed** for the block contents a recipient needs to find and check its own private outputs; how Zcash validators verify shielded transactions is in the Zcash protocol specification, which was **not fetched** (the host `zips.z.cash` is outside the allowlist). Sapling is classical, so the instance is not a candidate for `R03`.

What could not be fetched and is not relied on: the rendered Fabric site (`hyperledger-fabric.readthedocs.io`), the Zcash protocol specification (`zips.z.cash/protocol/protocol.pdf`), `RFC 9420` from `www.rfc-editor.org`, and `arXiv:2004.00107` (`Merkle-CRDTs`) from `arxiv.org` were refused by the network allowlist. `RFC 9420` and `Merkle-CRDTs` are already reviewed evidence of the existing position (`BE71`, `BE35`, used through `BS11`, `BS21`, `BS42`), and this record cites them only through those entries.

## What the sources claim

Stated as each source states it, without this area's deductions.

- **Fabric, collections (`E-fabric-private-data`).** A collection is "the actual private data, sent peer-to-peer via gossip protocol to only the organization(s) authorized to see it ... The ordering service is not involved here and does not see the private data" and "a hash of that data, which is endorsed, ordered, and written to the ledgers of every peer on the channel. The hash serves as evidence of the transaction and is used for state validation and can be used for audit purposes" (lines 30–42).
  - In the flow, endorsing peers return "the endorsed read/write set, which includes public data, as well as a hash of any private data keys and values"; "The block with the private data hashes is distributed to all the peers. In this way, all peers on the channel can validate transactions with the hashes of the private data in a consistent way, without knowing the actual private data"; at commit, authorized peers "validate the private data against the hashes in the public block" (lines 136–158).
  - Collections are used "since private data is disseminated peer-to-peer rather than via blocks ... when transaction data must be kept confidential from ordering service nodes"; channels are used "when entire transactions (and ledgers) must be kept confidential within a set of organizations" (lines 63–71).
  - A third party given the private data "can then compute the hash of the private data and see if it matches the state on the channel ledger" (lines 49–53).
- **Fabric, reference (`E-fabric-private-data-arch`).** A collection member that cannot pull the private data in time commits "the transaction to it's blockchain (including the private data hash), without the private data", and then "will not be able to endorse future transactions that reference the missing private data" (lines 222–229). "If the private data is relatively simple and predictable (e.g. transaction dollar amount), channel members who are not authorized ... could try to guess the content of the private data via brute force hashing ... Private data that is predictable should therefore include a random "salt"" (lines 292–298). Range or rich queries that also update cannot be "validated on the peers that don't have access to the private data" (lines 354–356).
- **CometBFT (`E-cometbft-abci-app-requirements`).** Requirement 4: "`ProcessProposal` is a (deterministic) function of the current state and the block that is about to be applied ... acceptance or rejection exclusively depends on *u* and *s<sub>p,h-1</sub>*" (lines 117–120). Requirement 11: the state *s<sub>p,h</sub>* "exclusively depends on *s<sub>p,h-1</sub>* and *v<sub>p,h</sub>*" (lines 195–196). "Requirements 11 and 12, combined with the Agreement property of consensus ensure state machine replication" (lines 201–202).
- **GoQuorum (`E-goquorum-private-public`).** A private transaction's payload is replaced "with a key for the location of the encrypted payload, such that the original payload isn't visible to participants who aren't privy" (line 12). "Participants not privy to the transaction skip the transaction and don't execute the contract code", so the two sets "end up with different state databases and can't reach consensus"; private contract state lives "in a private state trie not globally synchronized" (lines 55–63). "Block validation includes a check on the root of the public state trie ... It also includes a check the global transaction hash, which is a hash of all public and private transactions in a block" (line 67). Private transactions cannot change public state (line 75).
- **Holochain (`E-holochain-private-entries`).** Each participant writes a signed, hash-chained "source chain"; an action "includes the hash of the previous action, a timestamp, and the entry's type" (3_source_chain lines 51–53, 102). A private entry type is "never published to the DHT, but exists only on the author's source chain" (entries line 67). "When you commit a record with private data, the entry data stays in your source chain, but the record's action portion is still shared"; "Source chain _actions_ are always public" (4_dht lines 41, 186). "Agent activity authorities also check that source chain actions are integrated in sequence, and form a non-broken chain", and two parallel histories are a "fork" treated as a validation error against the author (7_validation lines 279–283; 4_dht line 180). Peers keep validation results and issue "warrants" carrying "proof of the invalid action" (7_validation lines 42–46).
- **Zcash ZIP 307 (`E-zcash-zip307`).** A compact block carries, per output, a note commitment `cmu`, an ephemeral key `epk`, and a ciphertext, and per spend a nullifier (lines 88–124). "A recipient detects their transactions by trial-decrypting this ciphertext" (line 146). "Since the note commitment is sent outside the ciphertext and is authenticated by the binding signature over the entire transaction, it serves as an adequate check on the validity of the decrypted plaintext ... We therefore recalculate the note commitment from the decrypted plaintext" (lines 165–168). The proxy is "honest but curious" (line 71).

## Deductions, reading by reading

Each reading below is this area's deduction from the source claims above and the existing position; where a statement is a source's own claim it carries that source's identifier.

### Reading A — encrypted chain block

- **Layer:** chain (Layer 1, `[Chain-TRD]`).
- **Public part:** the header and its roots, the `LastCommit` signatures, and the block's size and height.
- **Encrypted part:** the transactions of the block body.
- **What validators must do:** under `ABCI 2.0`, acceptance in `ProcessProposal` depends exclusively on the block and the prior state, and the new state in `FinalizeBlock` depends exclusively on the prior state and the block (`E-cometbft-abci-app-requirements`, Requirements 4 and 11). A transaction's effect on state is a function of its contents. A validator that cannot read a transaction cannot compute that function, so it can neither accept nor reject the block on the transaction's merits nor compute `state_root_64B`, `receipts_root_64B`, or the `Block-STM` read/write sets (`BS05`, `BS23`, `BS30`).
- **Ways the body could still be executed, and what each costs:**
  - (1) every validator holds the group key: that is validators holding private decryption material, which Consensus Orders Scarcity and Never Holds Secrets forbids (`BS01`).
  - (2) validators hold threshold shares and decrypt at execution: the same invariant forbids holding the shares.
  - (3) validators order the ciphertext without executing it, and only group members execute: that is GoQuorum's model, in which non-privy participants "skip the transaction", the two sets "can't reach consensus" on private state, and that state is "not globally synchronized" (`E-goquorum-private-public`) — the block's consensus part is then the public block of reading B or the anchor of reading D, and the private execution is no longer a chain block.
  - (4) the body carries a publicly verifiable proof that the hidden transactions are valid: the validators then verify the proof and the public commitments, which again is reading B with a proof-carrying entry, the case `Q-private-value-validity` owns.
- **`UC05` linking:** a linker without the key can check header signatures and ancestry (`BS12`, `BS34`) but not that the body's execution yields the committed roots. The block it links is unverifiable to it.
- **`UC06` attestation:** an attester without the key cannot verify the events inside, so it can attest nothing about them.
- **Fit with consensus never holding secrets:** none. Every way of executing the encrypted body at Layer 1 either puts secrets in consensus (ways 1 and 2) or stops being an encrypted chain block (ways 3 and 4).
- **Disposition:** excluded as an instance (proposed `X-encrypted-consensus-block-body`). This excludes the Layer 1 block whose executed body is encrypted; it does not exclude private entries inside a public block (reading B) or proof-carrying entries (way 4).

### Reading B — private entries under public header commitments

- **Layer:** chain (Layer 1) for ordering, acceptance, and commitments; network (Layer 2) for relay of the same opaque bytes; UI for local decryption.
- **Public part:** the whole block as validators see it: header roots, `LastCommit`, every transaction's public fields (sender `principal_64B`, nonce, sponsor, fee or quota, size in each metered dimension, `ML-DSA-87` signatures, any declared state-access hints), and for each private entry its ciphertext bytes and a commitment to its plaintext. The ciphertext is committed under `tx_envelope_root_64B` exactly as `E_n` is today (`BS08`, `BS23`), and its execution result under `receipts_root_64B` (`BS30`).
- **Encrypted part:** each private entry's plaintext. The block itself is not encrypted.
- **Precedents:** the shape is the one Fabric collections use for the hash (`E-fabric-private-data`: "The block with the private data hashes is distributed to all the peers ... without knowing the actual private data"), except that here the ciphertext rides in the block instead of travelling peer-to-peer; and the one ZIP 307 shows a recipient using, where a public block carries per-output commitments and ciphertexts, recipients trial-decrypt, and the recomputed commitment checks the decrypted plaintext (`E-zcash-zip307`). In the existing position, the `E_n` envelope is already an opaque ciphertext that validators carry, commit, meter, and archive without reading (`BS07`, `BS08`, `BS22`, `BS23`).
- **What validators do:** Stage A mempool checks, `ProcessProposal`, and `FinalizeBlock` read only public fields; their acceptance and state result depend only on the block and prior state, which satisfies `ABCI 2.0` Requirements 4 and 11 (`E-cometbft-abci-app-requirements`) because the plaintext never enters the function. A private entry therefore has no plaintext-dependent effect on public state; any state transition it drives is one the public fields (or a public proof over them, `Q-private-value-validity`) determine.
- **Readers:** a view-entitled party obtains the entry key (step 4; `Q-entry-key-delivery`), decrypts, and checks the plaintext against the public commitment (step 6; ZIP 307's recompute-and-compare check is the same act).
- **Commitment requirement:** the commitment must be hiding. Fabric's own guidance is that predictable private data hashed bare is open to brute force, and a random salt is required (`E-fabric-private-data-arch`, lines 292–298); bank transactions and corporate records are low-entropy. The existing position already has the construction for `Hash-Card` objects: `Keyed` plaintext-root mode, under which confirmation is not possible without the verification secret ([cryptography.md, Plaintext Root Disclosure Modes](../../../cryptography.md#plaintext-root-disclosure-modes)). For entry-sized payloads outside a `Hash-Card`, the commitment construction is not fixed by the existing position; that is a seam condition below.
- **`UC05` linking:** a node operator links the block by its header hash and can verify everything consensus verified: `LastCommit` against `validators_hash_64B`, `MMR` ancestry, inclusion of each private entry's ciphertext under `tx_envelope_root_64B`, the entry's signatures, fees, and size (`BS12`, `BS23`, `BS34`). The private entries do not reduce what a linker can verify about the block, because consensus never read them either.
- **`UC06` attestation:** an operator without the view entitlement can attest that the entry was ordered and passed the public checks; it cannot attest to the plaintext. An operator holding the view entitlement can additionally attest that the plaintext opens the commitment and meets an application rule, but that attestation is a signed claim by an entitled party, and publishing it reveals that the operator holds the entitlement — an exposure `Q-metadata-exposure` must disposition.
- **Fit with consensus never holding secrets:** full. Validators hold only ciphertext and commitments, as with `E_n` (`BS01`). `BS04` single-slot finality is unchanged. `BS05` access hints and `Block-STM` work because read/write sets are over public keys. `BS12` and `BS23` roots are over bytes and commitments, never plaintext.
- **Limits:** private entries cannot be validated on their plaintext by anyone outside the view-entitled set. Fabric reports the operational form of this: a member missing private data "will not be able to endorse future transactions that reference" it (`E-fabric-private-data-arch`, lines 226–229). Hidden-value transfers are not covered without a proof (`Q-private-value-validity`).
- **Disposition:** standing; proposed candidate `C-private-entries-in-public-block`.

### Reading C — group-encrypted mesh block

- **Layer:** network (Layer 2, `[Network-TRD]`): the object a node operator emits into the mesh under `UC05`/`UC06`. The existing position does not define that object (see "What the existing position says about blocks"); the nearest it defines is a signed `CT-METAREF-V1` record with `refs_64B[]` in a Layer 2 `Merkle-CRDT` DAG (`BS11`, `BS15`, `BS24`). This reading assumes the operator block is such a Layer 2 object; if the owner places operator blocks elsewhere, this reading moves with them.
- **Public part, two variants:**
  - *C1, public link header:* author `author_64B`, signature, the block's own hash, its back-links (`refs_64B[]`, including the previous block of the same author), `kind`/`schema_nsid` if declared, size, timing. This is Holochain's split: "the entry data stays in your source chain, but the record's action portion is still shared"; "Source chain _actions_ are always public" (`E-holochain-private-entries`).
  - *C2, headerless:* nothing but ciphertext bytes and, if used, a blinded rendezvous tag, as `BS21` does for subgroup geo-tags ("indistinguishable from random noise to non-members").
- **Encrypted part:** C1, the block body (the linked or attested contents, any payload); C2, everything, including author and links.
- **Group keying:** `MLS` suite `0x0022` epoch keys exported into an `AE1` envelope are in the existing position for Layer 2 subgroups (`BS21`, `BS42`). Whether `MLS` group membership is the view entitlement `R02` requires is `Q-view-entitlement-form`'s question; whether its key delivery sits inside the credential-delivery boundary is `Q-entry-key-delivery`'s.
- **`UC05` linking:**
  - by a group member: everything, as for a public block.
  - by a non-member under C1: the author's signature, hash-link integrity, sequence, and fork detection — Holochain's agent activity authorities check that actions "form a non-broken chain" and treat parallel histories as a fork, without the private entry (`E-holochain-private-entries`, 7_validation lines 279–283). A non-member can therefore link the block as "this author's block at this position" but not verify its contents.
  - by a non-member under C2: nothing but "an opaque object with this hash exists"; linking it vouches for bytes only.
- **`UC06` attestation:** by a member, a signed claim that the contents verified; by a non-member, only the C1 structural facts. Holochain's warrants show that structural validity (signatures, sequence, forks) can be policed by non-holders, while content rules on a private entry cannot be checked by anyone who does not hold it (`E-holochain-private-entries`, 4_dht line 41, 7_validation lines 42–46; the absence of content validation on private entries is this area's deduction from "never published to the DHT", not a sentence the source states).
- **Fit with consensus never holding secrets:** full, trivially: consensus is not involved. If the mesh block is anchored on Layer 1, the anchor is a public commitment (reading B's shape, one entry per block).
- **Interaction with existing Layer 2 rules:** `Merkle-CRDT` merge needs only hashes and links, not bodies (`BS11` via `BE35`), so C1 blocks merge like public ones; C2 blocks merge only as opaque leaves, and their back-links are invisible to non-members. Non-monotonic state (1:1 transfers) still cannot finalize in a mesh block (`BX06`): a private mesh block can carry records and attestations, not settlement.
- **Disposition:** standing; proposed candidate `C-group-encrypted-mesh-block`, with C1 and C2 as variants for the owner.

### Reading D — anchored private sub-ledger block

- **Layer:** the sub-ledger's blocks are held and exchanged at the network layer (Layer 2) among group members; the anchor is a chain (Layer 1) record; the group's local ordering among its members, if any, is not a Layer 1 consensus.
- **Public part:** the anchor transaction: its signer (a group principal or a member), a hiding commitment to the sub-ledger block (and, if the sub-ledger is hash-chained, to its predecessor), size, fee, and its Layer 1 position, all under the public header roots as in reading B.
- **Encrypted part:** the sub-ledger block entire: its entries, its internal ordering, and its membership if the group wishes.
- **Precedents:** Fabric channels, used "when entire transactions (and ledgers) must be kept confidential within a set of organizations" (`E-fabric-private-data`); GoQuorum's private state, which only privy participants execute and which is "not globally synchronized", with block validation covering only the public state root and a hash of all transactions (`E-goquorum-private-public`).
- **`UC05` linking:** a non-member can verify that the anchor was ordered on Layer 1 and its signature and commitment, and so can link "the group's block whose commitment is X, ordered at height h"; it cannot verify the sub-ledger block's contents or that consecutive anchors form one consistent sub-ledger.
- **`UC06` attestation:** members can attest the contents; non-members, only the anchor.
- **Fit with consensus never holding secrets:** full for the anchor. The sub-ledger's own validity, however, is decided by its members alone: GoQuorum states the consequence for its design ("can't reach consensus"; private state "not globally synchronized"), and Fabric that a member missing private data cannot endorse transactions that depend on it (`E-fabric-private-data-arch`). Deduction: a sub-ledger cannot hold 1:1 bearer scarcity that the public ledger relies on, because non-monotonic transfers need an intersecting public quorum (`BS11`, `BX06`) and public auditability of entitlement and lock state is a normative invariant (`LC03`, `BS09`, `BX03`).
- **Relation to readings B and C:** in the public record, D is reading B with one entry per sub-ledger block; in the mesh, D's blocks are reading C's objects exchanged among members. D adds one thing B and C do not: a private ordering among the group that is committed to, but not decided by, the public ledger.
- **Disposition:** standing; proposed candidate `C-anchored-private-subledger-block`. It is a composition of B and C, kept separate because it is the reading under which "the registry accepts ... encrypted ... blocks" reads most literally (the registry accepts the block's commitment as one record).

## Candidates

Each candidate is a proposed composition of this area, not a construction any one source states. Sizes and costs are unmeasured unless the existing position gives them.

### C-private-entries-in-public-block

- **Source:** composition over the existing position (`BS07`, `BS08`, `BS22`, `BS23`, `BS30`, `BS01`), with `E-fabric-private-data`, `E-fabric-private-data-arch`, `E-zcash-zip307` as precedents for the split and the reader check, and `E-cometbft-abci-app-requirements` for the acceptance rule.
- **Mechanism:** a private entry is a Layer 1 transaction whose payload is ciphertext plus a hiding commitment to the plaintext; validators accept and execute it on public fields only; the block is an ordinary public block; entitled readers decrypt and check the commitment.
- **Assumptions:** an entry key reaches exactly the view-entitled parties (step 4, open); the commitment is hiding for low-entropy plaintext (seam condition 3 below); the entry's effect on public state, if any, is a function of public fields or of a public proof (step 2, `Q-private-value-validity`).
- **Participants by lifecycle event:**
  - *Write:* the author encrypts the entry, computes the hiding commitment, signs the unsigned intent (`ML-DSA-87`, `X33`), and pays or is sponsored.
  - *Relay and mempool:* relays and Stage A see ciphertext, commitment, public fields; they check size, nonce, fee or quota, signatures (`BS22`).
  - *Order and execute:* validators include and execute on public fields; they hold ciphertext and commitment only.
  - *Archive:* archive operators retain the ciphertext under `tx_envelope_root_64B`, as for `E_n` (`BS08`, `BS23`); they hold no key.
  - *Link (`UC05`):* any operator verifies header, ancestry, and inclusion; contents are not verifiable without entitlement.
  - *Attest (`UC06`):* a non-entitled operator attests ordering and public checks; an entitled operator may attest the plaintext, at the metadata cost stated in reading B.
  - *Read:* an entitled party fetches the ciphertext from any archive or relay, decrypts, and checks the commitment.
  - *Later reader:* adding a reader after the write needs only key delivery to that reader; the public record does not change (whether that delivery is a new Layer 1 record is `Q-entry-key-delivery`'s and `Q-view-entitlement-form`'s question).
- **Costs:** ciphertext and commitment bytes charged to `archive_bytes` (`BS07`, `BS22`); validator execution limited to the existing signature and fee checks; reader cost of decryption, plus trial decryption if recipients are not public (ZIP 307: "On a full node that has the entire block chain, the primary cost is computational", lines 146–147); no figure is measured here.
- **Cases examined:** encrypted record with no value effect (bank transaction, corporate record): accepted by public checks alone. Entry referencing a public object: the reference is a public field or inside the ciphertext, at the author's choice, with the exposure difference handed to `Q-metadata-exposure`. Hidden-value transfer: not covered without a proof (`Q-private-value-validity`). A batch of private entries in one block: still one public block; "private block" under this candidate names nothing beyond the set of private entries a block orders.

### C-group-encrypted-mesh-block

- **Source:** composition over the existing position's Layer 2 (`BS11`, `BS15`, `BS21`, `BS24`, `BS42`), with `E-holochain-private-entries` as the precedent for the public action / private entry split and for structural policing by non-holders.
- **Mechanism:** the block a node operator emits into the mesh carries its body encrypted to a group under a group key; variant C1 keeps a public signed link header (author, own hash, back-links, type), variant C2 publishes only ciphertext and a blinded tag.
- **Assumptions:** the operator block is a Layer 2 object (the existing position does not define it; owner decision); group keying and membership meet `R02` (`Q-view-entitlement-form`, `Q-entry-key-delivery`); the block carries no non-monotonic state (`BX06`).
- **Participants by lifecycle event:**
  - *Write:* the operator builds the block (links to verified blocks, signed attestations), encrypts the body under the group epoch key, signs the header (C1) or the ciphertext (C2).
  - *Gossip:* `GossipSub` peers relay ciphertext; under C1 they read the header, under C2 nothing.
  - *Link (`UC05`) by a non-member:* C1, signature, hash-link integrity, sequence, fork detection; C2, existence of the bytes only.
  - *Link and attest by a member:* full verification of contents and a signed attestation.
  - *Merge:* `Merkle-CRDT` merge over hashes and links (C1 links visible; C2 links visible to members only).
  - *Read:* members decrypt locally; a new member reads blocks from before joining only if the group re-shares those epochs' keys or bodies, which `MLS` forward secrecy does not do by default (`BE71` via `BS21`; whether it must is `Q-view-entitlement-form`'s question).
  - *Anchor (optional):* a Layer 1 commitment as in `C-private-entries-in-public-block`.
- **Costs:** no Layer 1 cost unless anchored; Layer 2 bandwidth for ciphertext; group key maintenance at `O(log G)` per update for `MLS` (`BE71` via `BQ10`); unmeasured otherwise.
- **Cases examined:** a private comment thread or circle feed (`UC01`, `UC08`): fits, member-only content, structure public under C1. An operator attesting a group's events (`UC06`): fits for members. Non-member linking a private block (`UC05`): C1 structural only, C2 bytes only. A private block carrying a 1:1 transfer: excluded by `BX06`.

### C-anchored-private-subledger-block

- **Source:** composition of the two candidates above, with `E-fabric-private-data` (channels) and `E-goquorum-private-public` (private state) as precedents.
- **Mechanism:** a group keeps its own hash-chained ledger of private entries, exchanges its blocks encrypted among members (as in `C-group-encrypted-mesh-block`), and submits each block's hiding commitment to Layer 1 as one public record (as in `C-private-entries-in-public-block`).
- **Assumptions:** those of both candidates; the group has some rule for ordering its own entries, which is not Layer 1 consensus and is not examined here; no public scarcity depends on sub-ledger state (`BS11`, `BX06`, `LC03`).
- **Participants by lifecycle event:** members write and order entries among themselves; a member (or a sponsor) submits the anchor; validators order the anchor on public fields; non-members link and attest the anchor only; members verify sub-ledger blocks against anchors and read them; a later member needs the bodies and keys of earlier blocks from existing members.
- **Costs:** one Layer 1 transaction per anchored block (commitment, signature, fee), amortized over the block's entries; the group's ordering cost, unmeasured.
- **Cases examined:** corporate financial records kept by a set of firms (`UC07`, `US14`): fits; the public sees anchors and their timing. A group wanting non-members to rely on sub-ledger balances: not supported without a public proof (`Q-private-value-validity`), on the reasoning GoQuorum states for its private state.

## Exclusion

### X-encrypted-consensus-block-body

- **Exact failed instance:** a Layer 1 `CometBFT` block whose body — the transactions validators execute in `ProcessProposal` and `FinalizeBlock` — is encrypted so that validators outside a group cannot read it, executed by validators holding the group key or threshold shares of it.
- **Requirement it fails:** concept `R01` through the normative invariant Consensus Orders Scarcity and Never Holds Secrets (`BS01`), because executing the body requires validators to hold decryption material; without that material the block fails `ABCI 2.0` Requirements 4 and 11 (`E-cometbft-abci-app-requirements`) as an executable block.
- **Not excluded:** private entries in a public block (`C-private-entries-in-public-block`), proof-carrying entries whose validity a public proof establishes (`Q-private-value-validity`), and opaque anchored blocks that validators order without executing (`C-anchored-private-subledger-block`).
- **Reopens only if:** the invariant that consensus never holds secrets is changed by the owner, or a construction is shown in which validators execute an encrypted body to a deterministic public state without holding any decryption material (for example, fully homomorphic execution with a public, verifiable result), from a fetched primary source.

## Seam conditions handed to Q-seam-conditions

Each is a condition the first implementation must hold open so that the readings left standing can be introduced later (`R01`), with the clause it constrains, its layer, and whether the existing position already holds it open, as far as this question saw. `Q-seam-conditions` owns the final list.

1. **Acceptance over public fields.** Stage A mempool checks, `ProcessProposal`, and `FinalizeBlock` for any transaction kind are computed from public fields and public proofs only, never from a payload's plaintext; a transaction kind may carry a payload validators do not parse. Clause: [blockchain.md, Transaction Format](../../../blockchain.md#transaction-format-two-stage-mempool-and-witness-segregation-layer-1--chain-trd) (`BS22`); Consensus Orders Scarcity and Never Holds Secrets. Layer: chain. Existing position: holds it for `E_n` inside `T3` settlement; whether a general opaque-payload transaction kind is admissible by registration is not stated. Needed by: readings B and D.
2. **Opaque bytes under header roots.** `tx_envelope_root_64B` commits canonical bytes without interpreting them, and `archive_bytes` meters them, for any registered kind, not only `E_n`. Clause: `BS08`, `BS23`, `BS07`, `BS22`; Canonical Deterministic Wire Serialization (`BS33`). Layer: chain. Existing position: holds it for `E_n`. Needed by: readings B and D.
3. **Hiding commitments for private payloads.** The commitment a public record carries for a private payload is a hiding construction (keyed or salted), and the record names its scheme, so that a low-entropy plaintext cannot be confirmed by guessing (`E-fabric-private-data-arch`, lines 292–298). Clause: Plaintext Root Disclosure Modes ([cryptography.md](../../../cryptography.md#plaintext-root-disclosure-modes)) and `Hash-Card` `commitment_scheme_id` (`BS15`, `BS35`) for `Hash-Card` objects; for `CT-METAREF-V1` `payload` and any entry-sized record, no commitment scheme field is named. Layer: chain (record format). Existing position: holds it for `Hash-Card`s; not stated for other records. Needed by: readings B, C (if anchored), D.
4. **Operator block with a separable header.** Whatever object the first implementation defines as the block a node operator emits (`UC05`, `UC06`), its format lets the body be replaced by ciphertext while a signed header (author, own hash, back-links, type) stays readable, and lets a back-link target an object whose body the linker cannot read; merge and linking rules read only header fields. Clause: none yet: the existing position defines no operator block; nearest are `CT-METAREF-V1` and the `Merkle-CRDT` overlay (`BS11`, `BS15`, `BS24`). Layer: network. Existing position: silent. Needed by: readings C and D.
5. **Typed attestation scope.** An attestation record distinguishes what was verified — inclusion and public checks only, header structure only, or contents — so that an attester without the view entitlement never appears to vouch for plaintext it cannot read. Clause: `CT-METAREF-V1` `kind` and `schema_nsid` (`BS15`); no attestation record is defined for `UC06`. Layer: network (attestations), with a chain anchor when anchored. Existing position: silent. Needed by: readings B, C, D.
6. **Public state-access hints.** Any read/write set a private entry declares for `Block-STM` is public and is not derived from plaintext. Clause: `BS05`, `BS23`. Layer: chain. Existing position: hints are optional and over public keys; holds it. Needed by: reading B.

## Answer

"Private block" cannot name a Layer 1 consensus block whose executed body is encrypted: executing it would put decryption material in consensus, which the existing position forbids (`X-encrypted-consensus-block-body`). Three readings stand, and each places the private part outside consensus while consensus holds at most ciphertext and hiding commitments:

| Reading | Layer | Public | Encrypted | `UC05` linking by a non-entitled operator | `UC06` attestation by a non-entitled operator | Consensus never holds secrets |
| --- | --- | --- | --- | --- | --- | --- |
| A, encrypted chain block | chain | header, `LastCommit` | executed body | header and ancestry only; body unverifiable | nothing about contents | fails; excluded |
| B, private entries in a public block | chain; network relay; UI read | whole block, every public field, ciphertext, hiding commitment | each entry's plaintext | everything consensus verified | ordering and public checks | holds (`E_n` precedent) |
| C, group-encrypted mesh block | network | C1: signed header with author, hash, back-links, type; C2: ciphertext and blinded tag only | C1: body; C2: everything | C1: signature, chain integrity, forks; C2: existence of bytes | C1: structure only; C2: nothing | holds; consensus not involved |
| D, anchored private sub-ledger block | network for blocks; chain for anchor | anchor: signer, commitment, position | whole sub-ledger block | anchor only | anchor only | holds for the anchor; sub-ledger validity is members' alone |

In every standing reading, an operator holding the view entitlement can verify and attest contents, and its attestation is a signed claim by an entitled party whose publication is a metadata exposure for `Q-metadata-exposure`. No standing reading lets a non-entitled party verify private contents; only a public proof would (`Q-private-value-validity`). No standing reading can carry 1:1 bearer scarcity in its private part (`BS11`, `BX06`, `LC03`).

Readings B, C, and D are not exclusive: D is B's record shape carrying C's objects. Which of them the owner's "encrypted private transactions and blocks" names, and whether the `O05` "blocks" are the `UC05`/`UC06` operator blocks, is an owner decision. Until it is made, `R01` requires the first implementation to hold all three open, which the six seam conditions above state.

Step 5 status proposed: still **open**, now keyed to the owner decision only (the question's research obligation is discharged); step 7 placement follows the decision: B places private entries in the chain layer, C places private blocks in the network layer, D places them in the network layer with a chain anchor.

## What the evidence does not settle

- The Zcash protocol specification was not fetched; how a public chain's validators verify shielded transactions by proof was not examined here and belongs to `Q-private-value-validity`.
- The GoQuorum private transaction lifecycle and private transaction manager pages were not fetched; only the public-versus-private page was read.
- Whether a Holochain action for a private entry carries the entry's hash was not stated in the passages read.
- No size or cost was measured for any candidate.
- The existing position does not define the `UC05`/`UC06` operator block. Defining it is outside this area's scope; its format is constrained here only through seam condition 4.

## Proposed entries

### Settled reasoning

- **S-private-part-outside-consensus.** Whatever "private block" names, its private part is never executed by Layer 1 consensus: validators hold at most ciphertext and hiding commitments, and every acceptance check they run reads public fields or a public proof. Support: Consensus Orders Scarcity and Never Holds Secrets (`BS01`); `E-cometbft-abci-app-requirements` (Requirements 4, 11); `E-goquorum-private-public`. Limit: holds under the existing position's invariant; reopens only if the owner changes that invariant.
- **S-private-commitments-hiding.** A public commitment to a private payload must be hiding, because private ledger entries are low-entropy and a bare hash admits confirmation by guessing. Support: `E-fabric-private-data-arch` (lines 292–298); [cryptography.md, Plaintext Root Disclosure Modes](../../../cryptography.md#plaintext-root-disclosure-modes). Limit: states the property, not the construction for entry-sized records (seam condition 3).
- **S-non-entitled-verification-is-structural.** A party without the view entitlement can verify, link, and attest a private entry or block only as to its public part (ordering, inclusion, signatures, chain integrity); verification of contents by a non-entitled party needs a public proof. Support: `E-fabric-private-data`, `E-fabric-private-data-arch` (lines 226–229, 354–356), `E-holochain-private-entries` (7_validation lines 279–283), `E-goquorum-private-public`. Limit: reopens if a construction lets non-holders check content rules without a proof.

### Exclusion

- **X-encrypted-consensus-block-body**, as stated above.

### Candidates

- **C-private-entries-in-public-block**, **C-group-encrypted-mesh-block** (variants C1, C2), **C-anchored-private-subledger-block**, as stated above.

### Evidence

- **E-fabric-private-data**, **E-fabric-private-data-arch**, **E-cometbft-abci-app-requirements**, **E-goquorum-private-public**, **E-holochain-private-entries**, **E-zcash-zip307**, each **reviewed** for the passages listed under Sources, with the captured texts linked there.

### Owner decision carried

- Which of readings B, C, and D (one, several, or all) the owner's "encrypted private transactions and blocks" names; for C, whether variant C1 (public signed header) or C2 (headerless) or both; and whether the `O05` "blocks" are the blocks node operators emit under `UC05`/`UC06`.
