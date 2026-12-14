# Q-entry-key-delivery — Working Record

Area: `private-transactions`. Question, from the [research queue](../../../private-transactions-research-notebook.md#research-queue): "Does the native-credential suite apply to an entry of bytes to kilobytes, and if not, which post-quantum multi-recipient delivery keeps entry keys inside the credential-delivery boundary?" It bridges step 4 of the [backward chain](../../../private-transactions-research-notebook.md#backward-chain-from-the-observable-target) ("Only view-entitled parties obtain the entry key"), and it carries step 6 if step 4 adopts a delivery outside the native-credential suite.

Required output (queue): a fit analysis of the suite for entry-sized objects (deployment, piece group, `Hash-Card`, swarm seeding, and per-delivery sizes as the existing position states them); for each alternative examined (such as the `ML-KEM-1024` pairwise channel or `MLS` `0x0022` groups, `BS42`), from fetched primary sources, its mechanism, sizes, delivery verification, how it composes with step 6, and each requirement's disposition. Completion condition: one delivery is a candidate, or every instance examined is excluded.

## Reopening check

The notebook's Settled Reasoning, Candidate Register, Answered Questions, and Exclusion and Deferral Ledger are empty, and the critical path's Do Not Re-Propose table is empty. Nothing this run proposes reopens a settled or excluded entry of this area. The existing position's own exclusions that bear on the question (the credential-KEM non-conformance list naming `X02`, `X19`, `X24`, `X26`, `X29`, and `BX03`) are applied as they stand, not reopened.

## Statement separation

Each finding below is labelled as one of three kinds: **Source** (what a cited text states), **Deduction** (what this run concludes from cited statements), or **Composition** (a construction this run proposes that no cited source adopts).

## Sources and access

### Read in full at the cited sections (existing position, adopted by concept `R01`)

- [cryptography.md](../../../cryptography.md): Distribution, Economic, Cryptographic Authorization, and Architectural Invariants; Core Philosophy; Decentralization Is Layer-Specific; Terminology (Objects, Roles, Units); Cryptographic Primitives (payload cipher, Manifest Bounds Validation, Plaintext Root Disclosure Modes, Credential Delivery and its three obligations, Key Agreement and Recipient Envelopes, Credential KEM with "What the interface constrains", Delivery Proof); The Hash-Card; Protocol Flow Phases 1–2 and the start of Phase 3; MVP Posture: Native Credentials; Open Problems (Recipient-Bound Decryption Credentials, Common Piece-Group Keys, Dependency Graph Privacy). File state read on 2026-12-14; it carries no version field.
- [blockchain.md](../../../blockchain.md): Three-Layer Architectural Firewall; State and Execution Invariants (Publicly Auditable Scarcity State vs. Overlay Consumption Privacy); Permanent Envelope Recoverability; Terminology (Objects, Roles, Units); Transaction Format (`txMaxSize`, Segregated Witness Envelope, Two-Stage Mempool); `Hash-Card` State Schema (line 167); Bearer `Entitlement`, `Locks`; Multi-Root Header; Layer-2 gossip and `MLS` subgroups; Open Problems. File state read on 2026-12-14.
- [blockchain-research-notebook.md](../../../blockchain-research-notebook.md), read as a source only: `BS08`, `BS09`, `BS15`, `BS21`, `BS36`, `BS42`, `BX03`, `BE96`.
- [concept.md](../../../../planning/concept.md): `O01`, `O05`, `UC01`, `UC07`, `UC08`, `US01`, `US14`, `US17`, `R01`, `R02`, `C01`, `C02`.

### Primary sources needed and not fetched

Network access for this run is limited to an allowlist. Each fetch below was refused by the agent proxy with `connect_rejected, HTTP 403` ("this session's network settings don't allow this host"):

| Source needed | URL attempted | Needed for |
| --- | --- | --- |
| `RFC 9420`, The Messaging Layer Security (MLS) Protocol | `https://www.rfc-editor.org/rfc/rfc9420.txt` | the `MLS` group mechanism: Welcome and Commit messages, the ratchet tree, sizes, who can add a member, and what a non-member can verify |
| `draft-ietf-mls-pq-ciphersuites-08` | `https://www.ietf.org/archive/id/draft-ietf-mls-pq-ciphersuites-08.txt` | the `0x0022` suite parameters and their sizes |
| `FIPS 203`, ML-KEM | `https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf` | `ML-KEM-1024` encapsulation key and ciphertext sizes, and its single-recipient structure |
| `RFC 9180`, HPKE | `https://www.rfc-editor.org/rfc/rfc9180.txt` | the KEM-DEM wrapping a pairwise channel or a per-recipient key wrap would use |

The working group's source repository for `RFC 9420` (`github.com/mlswg/mls-protocol`) was also tried through `gh`, and it answered that GitHub access to that repository is not enabled for this session. This run did not ask for wider access.

Consequence: no alternative to the native-credential suite can be examined from a fetched primary source in this run. The only description of the alternatives available here is the existing position's own: `MlKemPairwiseAdapter` in [cryptography.md, Key Agreement and Recipient Envelopes](../../../cryptography.md#cryptographic-primitives), and `BS42` with the blockchain notebook's evidence entry `BE96`, which that notebook records as reviewed on 2026-12-08. For this area those are **lead** evidence: this run did not check them against the primary text. No captured text was added to `docs/research/papers/`, because nothing was fetched.

## Part 1 — Fit of the native-credential suite to entry-sized objects

An entry here is one private ledger record of bytes to kilobytes (`UC07`, `US14`: "bank transactions or corporate financial records"), read by a small chosen set of parties.

### 1.1 Structural fit, element by element

| Element | Source: what the existing position states | Deduction: fit for one entry of bytes to kilobytes |
| --- | --- | --- |
| Asset and identity | A private asset (`Keyed` or `Absent` mode) is publicly identified by its deployment's `ciphertext_root`, "which links to no other object" ([cryptography.md, Decentralization Is Layer-Specific](../../../cryptography.md#decentralization-is-layer-specific)). | Fits. One entry is one asset. Its public identifier reveals nothing about the plaintext. |
| Piece geometry | A piece is "configurable, power of two, ≥ 16 KiB". Only the final block of a deployment is partial, and "CTR mode handles it by keystream truncation, so no padding exists anywhere in the object". The cipher is length-preserving ([cryptography.md, Units; Cryptographic Primitives](../../../cryptography.md#units)). | Fits. An entry shorter than one piece is a deployment of one partial piece, and its ciphertext is as long as its plaintext. Manifest Bounds Validation requires total size, piece size, and piece count to be "mutually consistent", which a one-piece object meets. Nothing states a minimum object size. |
| Piece group | A piece group is the unit of key encapsulation, with one capsule and one piece-group key ([cryptography.md, Units](../../../cryptography.md#units)). | Fits. An entry is one piece group: one capsule and one 256-bit piece-group key per live parameter set. |
| Commitment tree | `CT-MERKLE-512-4K-V1` uses `4 KiB` leaves, and a single-leaf object hashes as a root leaf ([cryptography.md, Integrity & Streaming Merkle Commitments](../../../cryptography.md#cryptographic-primitives)). | Fits. An entry of up to `4 KiB` has a one-leaf ciphertext root and a one-leaf plaintext root. |
| `Hash-Card` | `ContentRegistry` anchors immutable, author-signed, unremovable `Hash-Card` tuples with `asset_root_64B`, `ciphertext_root_64B`, `authority_64B`, `entitlement_contract_64B`, `live_parameter_set_digests_64B[]`, `sidecar_roots_64B[]`, `commitment_scheme_id`, `schema_nsid`, `created_at`, and `transport_locators` ([blockchain.md, line 167](../../../blockchain.md#contentregistry-dual-tier-namespacepackage-aliases-ct-metaref-v1-and-first-finder-escrow-layer-1--chain-trd)). | Fits. One card per entry. `schema_nsid` can type the entry as a private ledger record. The card is permanent and cannot be unpublished, which suits a ledger entry. |
| Swarm seeding | Ciphertext, manifest, and header sidecar are seeded to public CANs, and seeders host opaque bytes blindly ([cryptography.md, Phase 1 step 5](../../../cryptography.md#phase-1-encryption-minting-and-seeding)). | Fits, but it is out of proportion for small objects: a separate swarm object, locator, and seeding obligation for each entry of a few hundred bytes. Section 1.3 takes this up. |
| Parameter set | "A parameter set belongs to the asset, not to the deployment". Under publisher lineage the asset seed mixes in the `plaintext_root`, so "every asset a publisher releases has an independent parameter set" ([cryptography.md, Phase 1 step 3](../../../cryptography.md#phase-1-encryption-minting-and-seeding)). | Fits, at a cost: one parameter set per entry. The existing position does not state the size of a `C12-MP` public parameter set (`A = [A_0 | A_1]`, `u`, `z_pub`); only its `bytes64` digest is on chain. **Missing:** the published size of a `C12-MP` parameter set. |
| Delivery to each party | Every mint delivers the first credential, encrypted to the recipient's registered envelope keys, with a delivery proof that the settlement contract verifies ([cryptography.md, Phase 1 step 7; Credential Delivery](../../../cryptography.md#cryptographic-primitives)). A publisher may mint at `$0.00` ([blockchain.md, Bearer `Entitlement`](../../../blockchain.md#bearer-entitlement-locks-t1t4-programmable-licensing-and-zk-leaf-compatibility-layer-1--chain-trd)). | Fits. The author mints one entitlement for each chosen party and posts one envelope and proof for each. A party added later is a later mint by the author, who can rederive the issuance secret from its seed under publisher lineage. |
| Reader verification (step 6) | `Keyed` is "the recommended default for private content". The verification secret is "the encapsulated value of a reserved capsule in the header sidecar", so "no delivery step exists" ([cryptography.md, Plaintext Root Disclosure Modes](../../../cryptography.md#plaintext-root-disclosure-modes)). | Fits unchanged. A party without the entitlement cannot confirm a guessed low-entropy record against the public record. It costs one more capsule per entry (section 1.2). |

Deduction: the native-credential suite applies to an entry of bytes to kilobytes without any change to its formats or rules. No clause read in the existing position excludes a one-piece, one-piece-group, one-leaf deployment. The question is therefore one of cost, not of applicability.

### 1.2 Per-entry cost as the existing position states it

Source figures. All are the existing position's own published or derived sizes for the primary post-quantum suite (`C12MpKemAdapter`, `MlweEnvelopeAdapter`, `Lnp22VeDeliveryProofAdapter`). This run did not re-measure them.

| Item | Cat 3 | Cat 5 | Paid | Where it lives | Source |
| --- | --- | --- | --- | --- | --- |
| `C12-MP` capsule | `45.6–53.7 KiB` | `61.2–75.8 KiB` | per piece group per live set; plus one reserved capsule for the `Keyed` verification secret | Layer 2 swarm (header sidecar) | [cryptography.md, Credential KEM](../../../cryptography.md#credential-kem-deployment-encryption-adapter) |
| Envelope `E_n` | `52.50–65.88 KiB` | `70.00–94.06 KiB` | per recipient per entry | Layer 1 calldata, kept permanently by archive nodes under `tx_envelope_root_64B` | [cryptography.md, Key Agreement](../../../cryptography.md#cryptographic-primitives); [blockchain.md, Permanent Envelope Recoverability](../../../blockchain.md#data-availability-history-and-migration-invariants) |
| Settlement `E_n + π` (Regime B, QROM) | `223–245 KiB` | `319–350 KiB` | per recipient per entry | Layer 1; `π` pruned after the rolling `HARD` window | [cryptography.md, Delivery Proof](../../../cryptography.md#delivery-proof-delivery-proof-adapter); `BS08` |
| `0x0A` verifier | `0.58–1.14M` `mulmod`s (`~0.29–0.57 ms` at 3 GHz) | same range stated | per recipient per entry | validators | [cryptography.md, Delivery Proof](../../../cryptography.md#delivery-proof-delivery-proof-adapter) |
| Envelope public key, with `T1` PoP | `3.78–4.28 KiB` key; `75–112 KiB` PoP | `6.03–6.59 KiB` key; `75–112 KiB` PoP | once per recipient, reused across every entitlement | Layer 1 | [cryptography.md, Key Agreement](../../../cryptography.md#cryptographic-primitives) |
| `C12-MP` parameter set | not stated | not stated | once per entry (one asset each) | off chain, with a `bytes64` digest on chain | **missing** |
| Maximum transaction size | `≥ 1.5 MiB` | `≥ 1.5 MiB` | — | — | [blockchain.md, Transaction Format](../../../blockchain.md#transaction-format-two-stage-mempool-and-witness-segregation-layer-1--chain-trd) |

Deduction, worked case. Take one `1 KiB` entry written for `k` parties at Cat 5, the primary target of [cryptography.md, Post-Quantum Security & Hybrid Policy](../../../cryptography.md#cryptographic-primitives), with one live parameter set and `Keyed` mode:

- swarm: `1 KiB` of ciphertext plus two capsules, `122.4–151.6 KiB`;
- chain, carried until `HARD` pruning: `k × 319–350 KiB`;
- chain, kept permanently by archive nodes: `k × 70.00–94.06 KiB`, plus the `Hash-Card` tuple;
- for `k = 3`: about `957–1050 KiB` carried and `210–282 KiB` kept on chain, plus `122–152 KiB` in the swarm.

That is roughly `330–430` times the entry's size in permanent storage, chain and swarm together, and roughly `1,100–1,200` times in bytes carried. The `~1.5–1.8%` capsule overhead the existing position quotes holds only for a `4 MiB` piece group ([cryptography.md, Units](../../../cryptography.md#units)). For entry-sized objects the fixed per-entry and per-recipient costs dominate.

Deduction on what drives the cost. One term scales with entries times recipients: one settlement, one `E_n`, and one `π` per party per entry. It does so because the existing position binds a parameter set to one asset and an entitlement to one asset ([cryptography.md, Economic Invariants; Phase 1 step 3](../../../cryptography.md#economic-invariants)), and each new entry has new plaintext, so it is a new asset. The per-entry capsule term is fixed and is independent of the number of parties ([cryptography.md, What the interface constrains](../../../cryptography.md#credential-kem-deployment-encryption-adapter): "a capsule cost independent of the number of entitlements").

Requirement check. The [requirements file](../../../private-transactions-requirements.md) states no size, cost, or throughput requirement, and no preference about them. These costs therefore fail no requirement. Whether they are acceptable for the transactor use case (`UC07`) is a fact for the owner to weigh. The findings do not decide it.

### 1.3 Where an entry's bytes live

Source: the chain holds commitments and envelopes, and the swarm holds bulk bytes ([blockchain.md, Three-Layer Architectural Firewall](../../../blockchain.md#three-layer-architectural-firewall-chain-trd--network-trd--app-prd)). The `Hash-Card` carries `transport_locators`, and "each serving transport adapter contributes its own locator" ([cryptography.md, The Hash-Card](../../../cryptography.md#the-hash-card-deployment-descriptor)). An opaque `E_n` of `52–94 KiB` is already carried in Layer 1 calldata and kept by archive nodes (`BS08`, `BS23`).

Deduction: for an entry of bytes to kilobytes, its ciphertext and its header sidecar are about the size of an `E_n` or smaller. The existing position defines no transport locator that points into Layer 1 calldata or archive, so every entry under the suite as written becomes a separate Layer 2 swarm object.

Composition (not adopted by any source): a transport adapter whose locator names a Layer 1 archive key, carrying the entry ciphertext (and optionally its sidecar) in calldata under `tx_envelope_root_64B`, metered as `archive_bytes` (`BS07`, `BS22`). This is a registration of one more `ISwarmTransportAdapter` and changes no format. It is handed to `Q-seam-conditions` as a condition to examine: the first implementation's `transport_locators` and `ISwarmTransportAdapter` should not exclude a locator form that resolves to chain archive. Its layer placement under `R04` and `C01`, bulk bytes in Layer 1, is a tension the seam question must rule on. It is not settled here.

### 1.4 Requirement dispositions for the native-credential suite applied per entry

| Requirement | Disposition | Basis |
| --- | --- | --- |
| `R01` | Met. Introducing it is a registration: a `schema_nsid` for private ledger entries, `Keyed` mode, and `$0.00` mints. No format changes. | Deduction from section 1.1. Every element is used as the existing position defines it. |
| `R02` | Met for the 1:1 transferable bearer entitlement. Only an identity whose entitlement and interval the conforming client confirms from a fresh state view decrypts. Whether that bearer form is the view entitlement `R02` means for ledger entries, given that its holder may always transfer it, is `Q-view-entitlement-form`'s question and is handed to it. | [cryptography.md, Cryptographic Authorization Invariants; Architectural Invariants](../../../cryptography.md#cryptographic-authorization-invariants) |
| `R03` | Met at Cat 5 with the primary suite (`C12-MP`, `MlweEnvelopeAdapter`, `LNP22`, `ML-DSA-87`, `KMAC256`, `AES-256-CTR`). | [cryptography.md, Post-Quantum Security & Hybrid Policy](../../../cryptography.md#cryptographic-primitives); step 8 of the chain |
| `R04` | Met. The entitlement, settlement, and delivery proof sit in the chain layer. Ciphertext and sidecar sit in the network layer (unless the composition of 1.3 is adopted, which `Q-seam-conditions` would rule on). Local decryption and `Keyed` verification sit in the reader. | [blockchain.md, Three-Layer Architectural Firewall](../../../blockchain.md#three-layer-architectural-firewall-chain-trd--network-trd--app-prd) |

Handed to `Q-metadata-exposure`: under this delivery every party's entitlement to each entry is a public Layer 1 record, so who can read which entry, and when they were added, is public ([cryptography.md, Dependency Graph Privacy](../../../cryptography.md#dependency-graph-privacy)). The suite's delivery does not change that exposure, and this question does not answer it.

## Part 2 — Alternatives and compositions examined

### 2.1 What binds any delivery of an entry key (step 4's condition)

Source, [cryptography.md, Credential Delivery](../../../cryptography.md#cryptographic-primitives). Any suite behind the credential-delivery boundary carries three obligations:

- delivery inside the settlement that creates the interval, "bound by proof to the complete statement", which the contract verifies;
- no selective withholding;
- per-attempt authorization by the client.

"No confidential value is ever delivered outside this settlement, and nothing is delivered at read time." The interface constraints add that "a single-recipient KEM wrapping a shared content key (`X02`, `X26`) is non-conforming", and that "Plain `ML-KEM-1024` has one decapsulation key per public key and is excluded here (`X26`)" ([cryptography.md, Credential KEM](../../../cryptography.md#credential-kem-deployment-encryption-adapter)). Phase 1 step 7 adds that "no ownership change can leave its recipient without a credential".

Note on identifiers: `X02`, `X19`, `X24`, `X26`, and `X29` are cited by [cryptography.md](../../../cryptography.md), but the ledger that defines them is not among the files this run reads. This run relies only on the sentences of cryptography.md quoted above, not on the ledger entries.

### 2.2 Per-recipient `ML-KEM-1024` wrap of the entry key

- **Source:** `MlKemPairwiseAdapter` in [cryptography.md, Key Agreement and Recipient Envelopes](../../../cryptography.md#cryptographic-primitives). In the existing position its only role is the reader device-pairing channel, which syncs a holder's `envelope_secrets` to its own admitted device (`Q17g`, `S42`). It is not a credential or entry-key delivery. The primary source, `FIPS 203`, was not fetched (see Sources and access).
- **Mechanism (Composition):** the author draws an entry key, encrypts the entry under it, and for each chosen party encapsulates to that party's `ML-KEM-1024` key and wraps the entry key under a key derived from the shared secret. It posts each wrap on chain or sends it over the network.
- **Assumptions:** each party has registered an `ML-KEM-1024` encryption key, and the entry key is common to every party.
- **Participants by event:** at writing, the author holds the plaintext and the entry key and produces `k` wraps. At delivery, each party holds its wrap and its decapsulation key, and the chain or network holds the wraps. At read time the party decapsulates locally. If the view entitlement transfers, the seller holds only the common entry key and can pass it on only by wrapping that same key again.
- **Delivery verification (Deduction):** the existing position specifies no proof that an `ML-KEM-1024` ciphertext plus a wrap decrypts to the key that encrypts a given entry. Its only delivery proof, `Lnp22VeDeliveryProofAdapter`, proves that an `MlweEnvelopeAdapter` envelope decrypts to a valid `C12-MP` credential. Without a proof, a settlement could record a party's view entitlement while delivering bytes that do not decrypt the entry. That fails the "delivery inside settlement … bound by proof" obligation and the rule that no ownership change leaves its recipient without a credential.
- **Transfer (Deduction):** re-wrapping the common entry key to a buyer is the shape the interface names as non-conforming ("a single-recipient KEM wrapping a shared content key").
- **Composition with step 6:** a `Keyed` plaintext root needs a verification secret. Under the native suite that secret comes from a reserved capsule. Under this wrap it would have to be delivered with the entry key, which is one more confidential value outside the native construction.
- **Costs:** `ML-KEM-1024` key and ciphertext sizes are not stated in the existing position, and `FIPS 203` was not fetched. **Missing.** This run states no figure.
- **Requirement dispositions:** `R01`: as a later registered adapter, not precluded by itself. `R02`: unmet as specified, because access is not tied to a verified delivery. `R03`: met in kind (`ML-KEM-1024` is in the existing position's post-quantum set), with the primary source unchecked. `R04`: chain layer if wraps are posted on chain, network layer if sent over gossip.
- **Disposition:** proposed exclusion of this exact instance, the **proof-less** per-recipient wrap. It does not exclude `ML-KEM-1024` with a delivery proof, and it does not exclude other wrap constructions. See the proposed exclusion entries.

### 2.3 `MLS` `0x0022` groups

- **Source:** `BS21` and `BS42` in [blockchain-research-notebook.md](../../../blockchain-research-notebook.md), and the Layer-2 subgroup text of [blockchain.md](../../../blockchain.md#compact-block-relay-link-cost-swarm-routing-social-merkle-crdt-gossip-and-zkp-geo-tags-layer-1-p2p--layer-2-overlay--network-trd). In the existing position, `MLS` groups are Layer 2 (network) social circles. They export `64 B` `MLS-Exporter` secrets into `KMAC256`/`cSHAKE256` envelopes for geo-tags, under suite `0x0022` (`BS42`, citing `BE96`, which that notebook reviewed on 2026-12-08). The primary sources, `RFC 9420` and `draft-ietf-mls-pq-ciphersuites-08`, were not fetched.
- **Mechanism (Composition):** the chosen parties form an `MLS` group, and an entry is encrypted under a key exported from the group's current epoch.
- **Deduction from the existing position alone:** the existing position places `MLS` group keying in Layer 2 and specifies no settlement-verified delivery for it. As written it therefore sits outside the credential-delivery boundary, which requires delivery verified by the settlement contract. An entry readable through group membership would make access depend on group state held in the network layer, not on an on-chain entitlement, which bears on `R02` and `R04`.
- **Not examined:** how members are added and removed, who can do so, the sizes of group messages, and what a non-member can verify. These need `RFC 9420` and the `0x0022` draft, which this run could not read. No claim about them is made here.
- **Disposition:** neither a candidate nor excluded. It is left open as `Q-entry-key-delivery-mls` (proposed below), blocked on the missing primary sources.

### 2.4 Period batching under the native-credential suite unchanged

- **Source:** the existing position puts no constraint on what a deployment's plaintext contains ("Payload contents are opaque to this layer, and nesting is permitted", [cryptography.md, Cryptographic Primitives](../../../cryptography.md#cryptographic-primitives)), and an asset is any immutable bytes identified by their root.
- **Mechanism (Composition from defined behavior only):** an author gathers the entries written for one fixed set of parties over a period into one object, publishes it as one private asset (`Keyed`, one piece group per `4 MiB` or less), and mints one entitlement per party for that asset.
- **Participants by event:** at writing, the author holds the entries until the period closes. At publication, the chain records one `Hash-Card`, and the swarm holds one ciphertext and one sidecar. At delivery, each party receives one `E_n` with its proof. At read time each party decrypts locally under a fresh state view.
- **Costs (Deduction from section 1.2):** per period, two capsules (`122.4–151.6 KiB` at Cat 5) plus `k` settlements. Per entry, those fixed terms are divided by the number of entries in the period.
- **Cases examined, and limits:** (a) entries for different sets of parties cannot share a batch, because every holder of the batch reads all of it (an outer entitlement authorizes the whole outer plaintext). (b) An entry is not readable until its period's asset is published, so latency equals the period. (c) A party added mid-period receives the whole period. (d) Nesting a separately encrypted entry inside the batch does not give its parties a cheaper path, because the inner object "resolves under its own entitlement".
- **Composition with step 6:** unchanged. `Keyed` verification covers the batch as one plaintext.
- **Requirement dispositions:** as section 1.4 (`R01`–`R04` met; `R02` subject to `Q-view-entitlement-form`).
- **Disposition:** proposed candidate, as a cost-reducing use of the native suite. It needs no new primitive or format.

### 2.5 One credential across a series of entries (channel-scope parameter set)

- **Source:** "A parameter set belongs to the asset". A native credential "decrypts every capsule of every deployment under its parameter set". The `kem` family declares **identity-scope** value identifiers, of which the existing position names entitlement scope (`C11a`) and asset scope (`C11c`, `C12-MP`) ([cryptography.md, Terminology; Credential KEM](../../../cryptography.md#credential-kem-deployment-encryption-adapter)). The `Hash-Card` carries a list, `live_parameter_set_digests_64B[]`, not a single digest (`BS15`, `BS35`).
- **Mechanism (Composition, not in any source):** the parties of a standing relationship each receive one credential under a parameter set that covers a series of entries. Each new entry then adds only its own capsule under that set, with no new settlement for any party.
- **Deduction on what it would cost and what it would break:** the per-recipient settlement term of section 1.2 would be paid once per party per series instead of once per entry. But it contradicts "a parameter set belongs to the asset" and "an entitlement binds to the asset", because the per-attempt check reads ownership of one asset's entitlement. It would need a new identity scope and an entitlement over a series. A party whose view right ends would still hold a credential that can decrypt later entries of the series, gated only by the conforming client's per-attempt check ([cryptography.md, Modified Clients](../../../cryptography.md#modified-clients-the-honesty-assumption)). That bears on `R02` for ledger records.
- **Disposition:** not a candidate. Proposed as a queue question (`Q-entry-series-credential`) and as a seam condition handed to `Q-seam-conditions` (Part 3).

## Part 3 — Seam conditions handed to `Q-seam-conditions`

Each condition is something the first implementation must keep open so that the delivery found here can be introduced later by registration (`R01`). Each is a Deduction from the sections cited, for `Q-seam-conditions` to check clause by clause.

| ID (proposed) | Condition to hold open | Clause it constrains | Layer | Already held open by the existing position? | Basis |
| --- | --- | --- | --- | --- | --- |
| SC-keyed-mode | `Keyed` plaintext-root mode and its reserved verification capsule remain in the `Hash-Card` and sidecar formats, even though the MVP's public registries use `Public` mode only. | [cryptography.md, Plaintext Root Disclosure Modes](../../../cryptography.md#plaintext-root-disclosure-modes) ("MVP posture: public registries are Public mode without exception") | chain (commitment), UI (verification) | Yes in the specification. At risk if the first implementation builds only the `Public` path into its formats. | sections 1.1, 1.4; step 6 |
| SC-entry-schema | `schema_nsid` admits a private-ledger-entry kind by registration, and nothing keys validity on the plaintext root being present. | `Hash-Card` `schema_nsid`; private catalogs "omit `plaintext_root`" (`BS36`) | chain | Yes, as written. | section 1.1 |
| SC-small-object | No minimum object size or piece count beyond Manifest Bounds Validation is introduced, so one partial piece in one piece group stays a valid deployment. | [cryptography.md, Manifest Bounds Validation](../../../cryptography.md#manifest-bounds-validation) | chain, network | Yes, as written. | section 1.1 |
| SC-archive-locator | `transport_locators` and `ISwarmTransportAdapter` do not exclude a locator form that resolves to Layer 1 archive, so an entry's ciphertext could travel as calldata. Its `R04` placement is for the seam question to rule on. | `Hash-Card` `transport_locators`; [cryptography.md, Swarm Transport](../../../cryptography.md#cryptographic-primitives) | chain, network | Not stated either way. | section 1.3 |
| SC-scope-open | The `kem` identity-scope value set, and the registry's parameter-set liveness record, are not fixed to exactly one asset in a way that would forbid a later scope over a series of entries. | "A parameter set belongs to the asset"; `live_parameter_set_digests_64B[]` (`BS15`, `BS35`) | chain | The value identifier is open. The one-asset binding is stated as defined behavior. | section 2.5 |

## Part 4 — Answer

**Does the native-credential suite apply to an entry of bytes to kilobytes?** Yes. Read against the existing position, every element of the suite applies to a one-piece, one-piece-group, one-leaf deployment without changing any format or rule: the asset identified by `ciphertext_root`, the `Hash-Card`, the header sidecar, `$0.00` mint with `MlweEnvelopeAdapter` delivery and an `LNP22` proof verified by `0x0A`, and `Keyed` verification. Step 6 composes with it unchanged. `R01`, `R03`, and `R04` are met, and `R02` is met for the 1:1 transferable bearer entitlement. Whether that form is the view entitlement `R02` means for ledger records belongs to `Q-view-entitlement-form`.

**At what cost?** The cost is dominated by a term of entries times recipients: one settlement per party per entry, of `319–350 KiB` at Cat 5 carried until `HARD` pruning and `70.00–94.06 KiB` kept permanently. On top of that is a fixed `122.4–151.6 KiB` of capsules per entry in the swarm. For a `1 KiB` entry to three parties that is roughly `330–430` times the entry's size in permanent storage. The requirements state no cost bound, so no requirement fails. Whether the cost is acceptable is for the owner to weigh. Period batching (2.4) divides the fixed per-entry terms using defined behavior only, at the price of latency and of one party set per batch.

**Is there a lighter post-quantum multi-recipient delivery inside the boundary?** None was found that the existing position supports. A proof-less per-recipient `ML-KEM-1024` wrap fails the boundary's verified-delivery obligation and the interface's rule against single-recipient wraps of a shared key, and that exact instance is proposed for exclusion. `MLS` `0x0022` groups are unexamined, because `RFC 9420` and the `0x0022` draft could not be fetched. As the existing position places them, in Layer 2 with no settlement-verified delivery, they sit outside the boundary. A credential spanning a series of entries (2.5) would remove the entries-times-recipients term, but it needs a new identity scope and an entitlement over a series, which the existing position does not define.

**Completion:** the queue's completion condition, "one delivery is a candidate", is met by `C-entry-native-suite`, with `C-entry-period-batch` beside it.

**What is missing:**

- the primary texts `RFC 9420`, `draft-ietf-mls-pq-ciphersuites-08`, `FIPS 203`, and `RFC 9180`, all refused by the network allowlist;
- the published size of a `C12-MP` public parameter set, which the existing position does not state;
- any post-quantum proof that an `ML-KEM-1024` wrap decrypts to a committed key, which the existing position does not contain and this run could not search for.

## Part 5 — Proposed entries for integration

### Settled reasoning

| ID | Conclusion | Limit of the conclusion and reopening condition |
| --- | --- | --- |
| S-entry-suite-applies | The native-credential suite (`C12-MP`, `MlweEnvelopeAdapter`, `LNP22`, `Keyed` mode) applies to an entry of bytes to kilobytes as a one-piece, one-piece-group, one-leaf private asset, without any change to format or rule, and step 6 composes with it unchanged. Cites `E-pt-crypto-spec`, `E-pt-blockchain-spec`. | Holds for the existing position as read on 2026-12-14. Reopens if the specifications introduce a minimum object size, drop `Keyed` mode, or change the delivery boundary, or if `Q-view-entitlement-form` rejects the bearer form for ledger entries. |
| S-entry-cost-term | Under that suite the cost of private entries is dominated by one settlement per recipient per entry (`319–350 KiB` carried, `70.00–94.06 KiB` kept permanently at Cat 5), because each entry is a new asset with its own parameter set and entitlements. The per-entry capsule term (`122.4–151.6 KiB` at Cat 5) does not depend on the number of parties. Cites `E-pt-crypto-spec`, `E-pt-blockchain-spec`. | Uses the existing position's published sizes, not measurements. Reopens if those sizes change, or if a scope over a series of entries is adopted (`Q-entry-series-credential`). |

### Candidates

| ID | Source and version | Mechanism | Assumptions | Participants by lifecycle event | Costs | Cases examined | Requirements |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C-entry-native-suite | [cryptography.md](../../../cryptography.md) and [blockchain.md](../../../blockchain.md) as read on 2026-12-14 (`E-pt-crypto-spec`, `E-pt-blockchain-spec`) | each entry is a private asset in `Keyed` mode; the author mints one `$0.00` entitlement per chosen party and delivers `E_n` with an `LNP22` proof verified by `0x0A` | parties have registered envelope keys with `T1` PoP; the bearer entitlement is accepted as the view form | see the participants list below | section 1.2 | one-piece object; one party; three parties; party added later; reader verification of a guessed record (`Keyed`) | `R01`, `R03`, `R04` met; `R02` met for the bearer form, with the form handed to `Q-view-entitlement-form` |
| C-entry-period-batch | as above | entries for one fixed set of parties over a period form one private asset under `C-entry-native-suite` | the parties accept a period's latency and a shared batch | as above, once per period | fixed terms divided across the entries of a period; `k` settlements per period | different party sets (cannot share a batch); party added mid-period; nested entry (no saving) | as `C-entry-native-suite` |

Participants of `C-entry-native-suite`, by lifecycle event:

- writing: the author holds the plaintext and the issuance secret;
- publication: the chain holds the `Hash-Card`, and the swarm holds the ciphertext and sidecar;
- delivery: each party holds its `E_n`, and archive nodes keep it;
- read: the party decrypts locally under a fresh state view;
- adding a party: a later mint by the author;
- transfer: as the bearer entitlement rules state.

### Exclusions

| ID | Method or assumption | Disposition and reason | Reopen only if |
| --- | --- | --- | --- |
| X-entry-mlkem-unproved-wrap | Delivering an entry key to view-entitled parties as a per-recipient `ML-KEM-1024` encapsulation plus wrap of the common entry key, with no proof verified at settlement | Fails step 4's condition through concept `R01`. The credential-delivery boundary requires delivery "inside settlement … bound by proof", and the existing position has no proof for this wrap. Re-wrapping the common key at transfer is the "single-recipient KEM wrapping a shared content key" the interface names as non-conforming. Cites `E-pt-crypto-spec`. | a fetched primary source gives a post-quantum proof, verifiable at settlement, that such a wrap decrypts to a key committed for the entry; or `Q-view-entitlement-form` settles a view form that the credential-delivery boundary does not govern |

### Evidence

| ID | Primary source | Level | Evidence and use |
| --- | --- | --- | --- |
| E-pt-crypto-spec | [cryptography.md](../../../cryptography.md), as read on 2026-12-14: the sections listed under Sources and access | reviewed | The existing position adopted by concept `R01`. Supplies the suite's structure, the credential-delivery obligations, the interface constraints, `Keyed` mode, and the capsule, envelope, proof, and key sizes used in Parts 1–2. |
| E-pt-blockchain-spec | [blockchain.md](../../../blockchain.md), as read on 2026-12-14: Units, Transaction Format, `Hash-Card` State Schema, Permanent Envelope Recoverability, Three-Layer Architectural Firewall | reviewed | The existing position. Supplies the `Hash-Card` fields, `txMaxSize`, `E_n` retention and `π` pruning, and the layer placement. |
| E-pt-bs42-mls | `BS21`, `BS42`, `BE96` in [blockchain-research-notebook.md](../../../blockchain-research-notebook.md); primary texts `RFC 9420` and `draft-ietf-mls-pq-ciphersuites-08` not fetched (host refused by the allowlist) | lead | Places `MLS` `0x0022` in Layer 2 as the existing position states it. The mechanism, sizes, and membership rules are unchecked for this area. |

### Queue questions proposed

| ID | Question | Required output and completion condition | Step it bridges |
| --- | --- | --- | --- |
| Q-entry-key-delivery-mls | Can an `MLS` `0x0022` group deliver entry keys to view-entitled parties inside the credential-delivery boundary, and with what membership rules, sizes, and verification? | From fetched `RFC 9420` and `draft-ietf-mls-pq-ciphersuites-08`: the add and remove mechanism and who can perform it, message sizes, what a settlement could verify, composition with step 6, and each requirement's disposition. Complete when the instance is a candidate or excluded. Blocked until those hosts are reachable. | Step 4 |
| Q-entry-series-credential | Can a credential span a series of entries for a standing set of parties, consistently with "an entitlement binds to the asset", per-attempt authorization, and `R02` when a party's view right ends? | A construction from fetched primary sources, with its identity scope, entitlement form, cost per entry, and the ending of a party's access, or an exclusion of each instance examined. Complete when it is a candidate or excluded, and the seam condition `SC-scope-open` is confirmed or dropped. | Step 4 |

### Handed to other questions

- `Q-seam-conditions`: `SC-keyed-mode`, `SC-entry-schema`, `SC-small-object`, `SC-archive-locator`, and `SC-scope-open` (Part 3).
- `Q-view-entitlement-form`: whether the transferable bearer form serves ledger entries; adding a party after an entry is written is a later mint by the author (section 1.1).
- `Q-metadata-exposure`: under this delivery, who holds view entitlements to which entry, and when, is public on Layer 1 (section 1.4).
