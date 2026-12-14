# Q-metadata-exposure — Working Record

Area: `private-transactions`. Question, as the [research queue](../../../private-transactions-research-notebook.md#research-queue) states it: "What does a party without the view entitlement learn from a private entry, its view entitlements, and the reads made against them, and which consumption-privacy answer meets [cryptography.md, Dependency Graph Privacy](../../../cryptography.md#dependency-graph-privacy) for private entries?"

Required output: an exposure table per observer (validator, node operator, seeder, RPC operator, observer) over parties, sizes, timing, and cross-entry linkage; the chosen answer among the named directions (`BS09`, `BS36`) or another, from fetched primary sources, stating which auditability property it sacrifices; complete when every observer and every field has a disposition.

Step it bridges: step 3, Declared metadata exposure ([critical path](../../../private-transactions-critical-path.md)).

## Reopen Check

The notebook's Settled Reasoning, Exclusion and Deferral Ledger, and the critical path's Do Not Re-Propose table hold no entries. Nothing here reopens a settled or excluded entry of this area.

The existing position binds this work and is not reopened: `BX03` (no mandatory RingCT or opaque base-ledger state for canonical entitlement state), `BS09` (consumption privacy for private catalogs belongs to overlays), `LC03` and the Publicly Auditable Scarcity State invariant ([blockchain.md, State and Execution Invariants](../../../blockchain.md#state-and-execution-invariants)). Every direction below is examined inside those limits.

## Statement Classes Used Here

Each claim below is marked as one of three kinds, kept apart as the [evidence](../../../../agents/standards/planning/research/evidence.md) standard requires:

- **Source:** what a fetched primary source or the existing position states, cited by its evidence entry or by its section and identifier.
- **Deduction:** what this record derives from sources, with the sources it derives from.
- **Composition:** a proposed combination of mechanisms that no single source states.

## Sources Fetched

All fetches on 2026-12-14. The session's network allowlist admitted `raw.githubusercontent.com` for byte-exact capture; `arxiv.org`, `eprint.iacr.org`, `www.rfc-editor.org`, `datatracker.ietf.org`, `zips.z.cash`, and `hyperledger-fabric.readthedocs.io` were refused to direct download (proxy `HTTP 403`). For the refused hosts a summarizing fetch tool returned page metadata, the abstract in paraphrase, and paraphrased body passages with short quotes; no byte-exact text of those sources was obtained, so each is recorded below at the level that access supports.

| Proposed ID | Source, identity and version | Captured text | Passages examined | Level |
| --- | --- | --- | --- | --- |
| `E-fabric-private-data` | Hyperledger Fabric documentation, "Private data", `docs/source/private-data/private-data.md`, branch `main` of `github.com/hyperledger/fabric`, fetched from `raw.githubusercontent.com`; sha256 `b58742aa319e769b1a857787505781df686cb0140db13ed7b30cc915d7cf2d7e`, 23,395 bytes | [hyperledger-fabric-private-data.md](../../../papers/hyperledger-fabric-private-data.md) | "What is a private data collection?"; "When to use a collection within a channel vs. a separate channel"; "Transaction flow with private data" steps 1–5; "Sharing private data"; the pattern "Keeping transactors private"; "Purging private data" | reviewed |
| `E-fabric-private-data-arch` | Hyperledger Fabric documentation, "Private Data" (architecture), `docs/source/private-data-arch.rst`, branch `main`; sha256 `c259505e19982212e15b55c66b61cdc7c554404f82ba291e5de01f9b540b50cb`, 26,626 bytes | [hyperledger-fabric-private-data-arch.rst](../../../papers/hyperledger-fabric-private-data-arch.rst) | "Private data collection definition" (`name`, `policy`); "Implicit private data collections"; "Protecting private data content" (salt against brute-force hashing) | reviewed |
| `E-mls-architecture` | IETF MLS working group, *The Messaging Layer Security (MLS) Architecture*, editor's copy `draft-ietf-mls-architecture-latest` (Beurdouche, Rescorla, Omara, Inguva, et al.), branch `main` of `github.com/mlswg/mls-architecture`; sha256 `1e7ce9d6820545d4d196262b6449713ea89416fe53016d5a73ea7b9d1a011d5b`, 102,266 bytes. The published RFC number of this draft was not checked, because the RFC hosts were refused. | [draft-ietf-mls-architecture-latest.md](../../../papers/draft-ietf-mls-architecture-latest.md) | "Security and Privacy Considerations" intro; "Assumptions on Transport Security Links" (header metadata `group_id`, epoch, content type); "Metadata Protection for Unencrypted Group Operations"; "Privacy of the Network Connections"; "Privacy of Delivery and Push Notifications"; "Privacy of the Group Membership" | reviewed |
| `E-zcash-protocol-overview` | Zcash Protocol Specification, `protocol/protocol.tex`, `github.com/zcash/zips`, commit `a8afa34` as identified by the capture another run of this area made of the same bytes; sha256 `a38687446ed5be85e54d82e8879fc8137e45546dfe96dea33b48290c76cac3a8`, 1,056,378 bytes (this run's download was byte-identical and was removed in favour of that capture) | [zcash-protocol-spec-a8afa34.tex](../../../papers/zcash-protocol-spec-a8afa34.tex) | §1.2 "High-level Overview" (lines 3247–3381 of the capture): note commitments, nullifiers, key-private transmission keys, the note traceability set, and the footnote that cleartext input and output counts and timing remain available to an adversary | reviewed |
| `E-bip156-dandelion` | BIP 156, *Dandelion — Privacy Enhancing Routing* (Denby, Miller, Fanti, Bakshi, Bojja Venkatakrishnan, Viswanath), Status: Closed, `bip-0156.mediawiki`, branch `master` of `github.com/bitcoin/bips`; sha256 `c96785f327c666bb99cb1fb39a2ecba20ca2365e399d81c7661328722a33380c`, 17,322 bytes | [bip-0156.mediawiki](../../../papers/bip-0156.mediawiki) | Abstract; Motivation; "How Dandelion Works" (stem, fluff, per-inbound-edge routing, the fingerprint attack, ten-percent fluff probability, and the stated limits against eclipse and ISP-like targeted adversaries) | reviewed |
| `E-dandelionpp` | Fanti, Bojja Venkatakrishnan, Bakshi, Denby, Bhargava, Miller, Viswanath, *Dandelion++: Lightweight Cryptocurrency Networking with Formal Anonymity Guarantees*, arXiv:1805.11060v1, 2018-05-28 | none; refused host | Abstract (paraphrase); body passages §3.1 adversary model, §4 epochs and approximately 4-regular anonymity graph, §5.3.1 `q = 0.1`/`0.2` and about 300 ms per stem hop, through a summarizing fetch | abstract; body claims are lead |
| `E-purbs-padme` | Nikitin, Barman, Lueks, Underwood, Hubaux, Ford, *Reducing Metadata Leakage from Encrypted Files and Communication with PURBs*, arXiv:1806.03160v4, 2019-07-25 | none; refused host | Abstract (paraphrase: PURBs leak only padded length; Padmé limits leakage to `O(log log M)` bits at most 12% overhead); body §4.4 Padmé algorithm and §3.8 recipient-count caveat, through a summarizing fetch | abstract; body claims are lead |
| `E-simplepir` | Henzinger, Hong, Corrigan-Gibbs, Meiklejohn, Vaikuntanathan, *One Server for the Price of Two: Simple and Fast Single-Server Private Information Retrieval*, IACR ePrint 2022/949 (last revised 2024-11-09; USENIX Security 2023); and the authors' repository README, branch `main` of `github.com/ahenzinger/simplepir`, sha256 `bb47e2a20702dda36f9626b96bc996a1f597f3bc9f7375a2bd1616361e084562`, 8,200 bytes | [simplepir-README.md](../../../papers/simplepir-README.md) (README, which quotes the paper's abstract); the paper itself was refused | The README's quoted abstract: LWE security, 10 GB/s/core server throughput, 121 MB hint and 242 KB per query for a 1 GB database, DoublePIR 16 MB hint and 345 KB per query | abstract |
| `E-grubbs-anon-pq-pke` | Grubbs, Maram, Paterson, *Anonymous, Robust Post-Quantum Public Key Encryption*, IACR ePrint 2021/708, last revised 2022-03-02 (major revision of EUROCRYPT 2022) | none; refused host | Abstract (paraphrase): anonymity proved for FrodoKEM and a Saber variant; barriers identified for Kyber | abstract |
| `E-kyber-anonymity` | Maram, Xagawa, *Post-Quantum Anonymity of Kyber*, IACR ePrint 2022/1696, last revised 2023-02-13 (minor revision of PKC 2023) | none; refused host | Abstract (paraphrase): establishes anonymity of Kyber and PKE schemes derived from it in a post-quantum setting; keywords include the quantum random oracle model | abstract |

Missing, stated exactly:

- The full texts of `E-dandelionpp`, `E-purbs-padme`, `E-simplepir` (paper), `E-grubbs-anon-pq-pke`, and `E-kyber-anonymity`. Their proofs, parameter tables, and measurements were not examined; the body figures named above are leads until checked against a captured text.
- Whether the anonymity result of `E-kyber-anonymity` carries over to `ML-KEM-1024` as standardized in FIPS 203 (the abstract speaks of Kyber); FIPS 203 was not fetched.
- RFC 9420 itself, for its padding and `PrivateMessage` header fields; the existing position already states the cleartext `GroupID`/`Epoch` exposure (`BS21`).
- No source was found or fetched for a post-quantum unlinkable sponsorship (fee-payment) construction; see the Gaps section.

## The Baseline Construction Examined

The exposure is stated for the construction steps 2, 4, and 6 of the chain already name, because no other construction for private entries exists in the existing position:

- **Entry carriage (step 2 bridge):** an opaque ciphertext carried in calldata, committed under `tx_envelope_root_64B`, authenticated by `ML-DSA-87` over unsigned intent fields, fee-paid or sponsored, metered as `archive_bytes` (`BS07`, `BS08`, `BS22`, `BS23`, `X33`); or, for swarm-sized objects, a `Hash-Card` deployment whose ciphertext is seeded (`BS15`, `BS35`).
- **View entitlement and key delivery (step 4 bridge):** a bearer `Entitlement` per view-entitled party, with the native credential delivered at mint through the Credential Delivery boundary ([cryptography.md, Cryptographic Primitives](../../../cryptography.md#cryptographic-primitives)).
- **Verification (step 6 bridge):** `Keyed` plaintext-root mode, with `ciphertext_root` as the public identifier ([cryptography.md, Plaintext Root Disclosure Modes](../../../cryptography.md#plaintext-root-disclosure-modes)).
- **Reads:** per-attempt `evaluateAuthorization` views across `2-of-3` RPC endpoints (`XA-06`; [blockchain.md, Phase 4](../../../blockchain.md#phase-4-verifiable-quorum-reads-link-cost-swarm-fetch-and-witness-pruning)).

If `Q-entry-key-delivery` or `Q-view-entitlement-form` adopts another delivery or entitlement form, the rows marked "via entitlement" and "via delivery" below move with it, and that question carries the re-check.

## Public Fields of the Baseline, Field by Field

Each row is a deduction from the existing-position clause it cites; the clause itself is the source.

| Field | What is public, and where | Cited clause |
| --- | --- | --- |
| F1 Author | The signer `signer_64B` and its `nonce`, over which `txid` is computed; every transaction names its sender. For a `Hash-Card` object, also `authority_64B`. | `X33`; [blockchain.md, Transaction Format](../../../blockchain.md#transaction-format-two-stage-mempool-and-witness-segregation-layer-1--chain-trd); `BS15` tuple |
| F2 Sponsor | `sponsorAddr`, `sponsorSig`, `maxSponsorUnits`, `validUntil` of a per-transaction `Sponsorship Envelope`, or the `QuotaAllowance` spent; in Era 1 free-path allowances are gated by `IPersonhoodCredentialAdapter` or relayer policy. | `BS06`, `BS22`, `LC07`; Economic, Fee, and Sponsorship Invariants |
| F3 View-entitled parties | Each bearer `Entitlement` binds an owner principal to the asset in public state (`CT-JMT-512` leaf `(asset_root_64B, token_id, owner_64B, interval_index, valid_until)`); the delivering settlement records the recipient's registered envelope keys and the `bytes64` envelope digest, and the delivery statement binds both parties and their keys. Registered keys "are reusable across entitlements". So the set of view-entitled principals, and its size, are public. | `BS36`; [cryptography.md, Credential Delivery](../../../cryptography.md#cryptographic-primitives); [Phase 3, Buyer Registration](../../../cryptography.md#phase-3-secondary-transfer-and-authorization-expiry) |
| F4 Size | Transaction size and `archive_bytes` used are metered and committed in `receipts_root_64B` (per-tx 3D gas vector). The payload cipher is length-preserving ("Cyphertext length equals plaintext length"), and the manifest declares total size, piece size and piece count; so ciphertext size equals plaintext size. Envelopes `E_n` are `52–94 KiB`. | `BS07`, `BS30`; [cryptography.md, Cryptographic Primitives](../../../cryptography.md#cryptographic-primitives) (Length-preserving); [Manifest Bounds Validation](../../../cryptography.md#manifest-bounds-validation) |
| F5 Timing | Block height and commit time of each entry, each mint, and each settlement; `created_at` in the `Hash-Card`; read timing at RPC operators ("the client's state reads form a traffic stream that shows whichever node serves them the same associations in real time, with decryption timing a ledger record would never carry"). | `BS15`; [cryptography.md, Dependency Graph Privacy](../../../cryptography.md#dependency-graph-privacy) |
| F6 Kind | `schema_nsid` of a `Hash-Card`; the contract and method an entry transaction calls; 64-byte event topics in `receipts_root_64B`; optional `Block-STM` read/write access hints, which name state keys. | `BS15`, `BS30`, `BS05` |
| F7 Cross-entry linkage | Every field above that repeats across entries links them: one `signer_64B` with its nonce sequence; one sponsor; one recipient principal and its reused envelope keys; `CT-JMT-512` leaves keyed `(shard_prefix ‖ principal_64B ‖ slot_key_64B)`; network endpoints (F9). | `X33`; `BS11`, `BS23`; [Phase 3](../../../cryptography.md#phase-3-secondary-transfer-and-authorization-expiry) |
| F8 Content | Ciphertext and commitments only; `Keyed` root prevents confirmation of a guessed plaintext without the verification secret. | step 6; [Plaintext Root Disclosure Modes](../../../cryptography.md#plaintext-root-disclosure-modes) |
| F9 Network origin | The IP endpoint that submits a transaction is visible to the first P2P peers or RPC endpoint it reaches; seeders announce `asset_root_64B → EndpointId` in the Layer-2 DHT and swarm peers see each other's endpoints; reads reach "the nodes the client configures and no others". | [blockchain.md, Compact Block Relay](../../../blockchain.md#compact-block-relay-link-cost-swarm-routing-social-merkle-crdt-gossip-and-zkp-geo-tags-layer-1-p2p--layer-2-overlay--network-trd); [Dependency Graph Privacy](../../../cryptography.md#dependency-graph-privacy) |

Source corroboration from outside the existing position: the same field classes are what a non-member learns in Fabric private data collections, where the hash of private data is "endorsed, ordered, and written to the ledgers of every peer on the channel" while the collection definition, including the `policy` "listing the organizations in the collection", is part of the chaincode definition approved by channel members (`E-fabric-private-data`, `E-fabric-private-data-arch`).

Fabric documents a pattern "Keeping transactors private" only as an application pattern of hashed references, not as a default (`E-fabric-private-data`). Zcash states that even fully shielded transactions leave "the number of inputs and outputs, or metadata-based heuristics such as timing" available for "probabilistic inferences about transaction linkage" (`E-zcash-protocol-overview`, footnote `securitycaveat`). MLS states that header metadata (`group_id`, epoch, content type) "when correlated with other data" lets a network observer reconstruct sensitive information (`E-mls-architecture`).

## Exposure Table, Baseline

Deduction from the field inventory above and from what each observer holds in the existing position: validators execute every block and run Layer-1 P2P relay (`BS04`, `BS05`, `BS24`); node operators follow chosen sources' blocks, gossip, and registry events and sign attestations (`UC05`, `UC06`), and so hold what a Layer-1 full or selective-interest node holds plus the Layer-2 gossip they subscribe to (`BS11`, `BS23`); seeders hold ciphertext, manifests and sidecars and serve swarm peers (`BS16`, `BS20`; [cryptography.md, Seeder Agnosticism](../../../cryptography.md#seeder-agnosticism)); RPC operators serve `evaluateAuthorizationBatch`, `ct_getProof`, `ct_getEvents` and archive `E_n` lookups (`BS23`, `BS30`); an observer is any party reading public chain state and public gossip through any view (`UC08`). Every observer here lacks the view entitlement.

"Yes" means the observer learns the field in the baseline; "No" means the baseline does not give it to that observer; each cell names the reason in brief.

| Field | Validator | Node operator | Seeder | RPC operator | Observer |
| --- | --- | --- | --- | --- | --- |
| Parties: author (F1) | Yes: signer of each entry | Yes: same, for followed sources | Only for `Hash-Card` objects (`authority_64B`); No for calldata entries | Yes: public state, plus the submitter if it submits through the RPC | Yes: public state |
| Parties: sponsor (F2) | Yes | Yes | No (calldata); No (`Hash-Card`), unless it reads the chain | Yes | Yes |
| Parties: view-entitled set and its size (F3) | Yes: owners in state, recipient keys at delivery | Yes | No from the swarm alone; Yes if it reads the chain, which any party can | Yes, and additionally which of them reads, from per-attempt `AttemptContext` queries | Yes: public state |
| Sizes (F4) | Yes: exact, since the cipher is length-preserving | Yes | Yes for swarm objects (manifest total size, piece count) | Yes | Yes |
| Timing (F5) | Yes: entry, mint and settlement heights; mempool arrival time | Yes: same, plus gossip arrival | Yes: fetch times per peer endpoint | Yes: entry and grant heights, and each read's time, which is the decryption timing | Yes: heights and `created_at` |
| Kind (F6) | Yes: contract, method, `schema_nsid`, event topics, access hints | Yes | Yes for swarm objects (`schema_nsid` in the `Hash-Card` it resolves) | Yes | Yes |
| Cross-entry linkage (F7) | Yes: signer, nonce, sponsor, recipient principals and reused keys, state-key prefixes, and the submitting endpoint for P2P first hops | Yes: the same, plus gossip-peer endpoints | Partial: endpoints fetching several `ciphertext_root`s link those objects to one fetcher | Yes: every chain link, plus the reader's endpoint across all its reads | Yes: every chain link; not endpoints |
| Content (F8) | No: ciphertext; `Keyed` root defeats confirmation | No | No | No | No |
| Network origin (F9) | Yes for first-hop P2P peers | Yes for its own P2P and gossip peers | Yes for its swarm peers | Yes for every client it serves | No, unless it is also one of the above |

What the table shows (deduction): in the baseline, a private entry hides content only. Parties, the size of the entitled set, exact sizes, timing, kind, and linkage across entries are public to every chain reader, and RPC operators additionally learn who reads which entry and when, which is the "live feed" the existing position names for public content. This is the posture Fabric private data collections take by default (`E-fabric-private-data`, `E-fabric-private-data-arch`), and it is exactly what the existing position calls a stated property for public content and an open case for private content ([cryptography.md, Dependency Graph Privacy](../../../cryptography.md#dependency-graph-privacy)).

## Directions Examined

Lifecycle events used for every candidate: **E1 publish** (a party writes a private entry), **E2 grant** (a party is given view entitlement and the entry key), **E3 read** (an entitled party checks authorization and decrypts), **E4 add or transfer** (a party is added after the entry is written, or a view entitlement changes hands). Each candidate names the baseline cells it changes; cells it does not name stay as the baseline table states.

### C-declared-exposure-profile

- **Source:** the existing position's posture for public content ([cryptography.md, Core Philosophy, Public Distribution Implies Public Consumption](../../../cryptography.md#core-philosophy)); the declared-mode precedent of Plaintext Root Disclosure Modes, "declared in the canonical record ... its absence is stated explicitly rather than inferred" ([cryptography.md](../../../cryptography.md#plaintext-root-disclosure-modes)); Adapters Declare Capabilities ([cryptography.md, Architectural Invariants](../../../cryptography.md#architectural-invariants)); Fabric private data collections as an external instance of content-only confidentiality with legible membership (`E-fabric-private-data`, `E-fabric-private-data-arch`).
- **Mechanism (composition):** each private-entry kind carries a declared metadata profile, stating for each field F1–F9 whether a non-entitled party learns it. The profile is read from the capability declarations of the adapters the deployment suite composes, so a consumer knows before it publishes or reads what the entry discloses, as it knows the root disclosure mode before it requests anything. The baseline table is the profile of the baseline suite.
- **Assumptions:** the deployment suite's compatibility statement is immutable and public (it is, [cryptography.md, Adapter Composition and Capability Declaration](../../../cryptography.md#adapter-composition-and-capability-declaration)); adapter capability declarations can carry the fields F1–F9.
- **Participants:** E1 the author selects a suite and so a profile; validators and node operators see the profile with the entry. E2 the grantee can read the profile before accepting. E3 the reader's client can warn before a read whose profile discloses read timing to RPC operators. E4 unchanged from baseline.
- **Costs:** none at the chain level beyond declaration bytes already present in the suite statement (deduction; unmeasured).
- **Cells changed:** none; it makes every cell of the baseline table a declared property rather than an emergent one.
- **Auditability sacrificed:** none.
- **Requirements:** `R01` met (additive declaration); `R02` met for content, silent on metadata; `R03` met (no primitive); `R04` met (chain-held declaration, UI-level warning).
- **Cases examined:** a corporate record shared with three named counterparties who accept public counterparty legibility (met); a bank transaction whose counterparty identity must stay confidential (not met: the profile declares the exposure but does not remove it).

### C-per-entry-principals

- **Source:** the existing position names "unlinkably sponsored ephemeral per-asset 64-byte principal onboarding" (`BS36`; [blockchain.md, Bearer `Entitlement`](../../../blockchain.md#bearer-entitlement-locks-t1t4-programmable-licensing-and-zk-leaf-compatibility-layer-1--chain-trd)) and "per-asset ephemeral wallets" ([cryptography.md, Dependency Graph Privacy](../../../cryptography.md#dependency-graph-privacy)). Externally, Zcash's key-private shielded payment addresses, under which "ciphertexts do not reveal information about which key they were encrypted to", show the same idea of fresh unlinkable destinations (`E-zcash-protocol-overview`; Zcash's constructions are not post-quantum and are cited for structure only).
- **Mechanism (composition):** for each private entry, the author signs from a fresh principal and each view-entitled party holds its view entitlement under a fresh principal with fresh registered envelope keys, never reused across entries.
- **Assumptions:** (a) a principal need not be bound to a personhood or long-lived identity in order to hold an `Entitlement` or register envelope keys; (b) fees for the fresh principal are paid without linking it to the party's other principals (see Gaps: no such construction is fetched); (c) network origin is protected separately (`C-stem-relay`, `C-pir-reads`).
- **Participants:** E1 author creates a principal, registers it, signs the entry. E2 grantee generates a fresh principal and envelope keys, registers them with proof of possession (`0x09`), and communicates the principal to the author out of band. E3 reader reads as that principal. E4 an added party is a fresh principal; a transfer moves to the buyer's fresh principal.
- **Costs (source and deduction):** one `ML-DSA-87` public key per principal (`2,592 B`, the figure the existing position uses for validator keys, [blockchain.md, Security and Operational Considerations](../../../blockchain.md#security-and-operational-considerations)), one envelope-key registration with proof of possession per principal, and one `StateSlotQuota` deposit per new state slot (`BS07`, `BS22`); out-of-band principal exchange for every grant. Throughput and fee cost unmeasured.
- **Cells changed:** F7 linkage by signer, nonce sequence, recipient principal, reused keys and state-key prefix becomes No for every chain observer. F1 and F3 become "a principal" with no identity, but the count of view-entitled principals per entry stays public.
- **Auditability sacrificed:** identity-level legibility of who holds view rights and of each party's history across entries. Principal-level 1:1 ownership, transfer history, and `evaluateAuthorization` stay exact and public, so `LC03` and `BX03` are unaffected (deduction).
- **Requirements:** `R01` met if assumption (a) holds in the first implementation; `R02` met; `R03` met (`ML-DSA-87`, existing envelope KEM); `R04` met (chain-held principals, UI-held key management).
- **Cases examined:** sponsor reused across fresh principals (linkage survives through F2: not met without unlinkable sponsorship); Era-1 free-path quota gated by `IPersonhoodCredentialAdapter` (`BS22`, `BS37`) used to pay for the fresh principal (linkage survives through the quota account: not met); principal paid from a one-time funded account whose funding transfer is itself public (linkage survives through the funding edge: not met).

### C-key-private-delivery

- **Source:** `E-zcash-protocol-overview` (key-private transmission keys; recipients scan the chain with the receiving key and decrypt notes addressed to them); `E-grubbs-anon-pq-pke` (anonymity barriers for Kyber, proofs for FrodoKEM and a Saber variant; abstract); `E-kyber-anonymity` (anonymity of Kyber and derived PKE in a post-quantum setting; abstract).
- **Mechanism (composition):** the entry key is delivered under a key-private KEM, so the envelope does not reveal which registered key it was encrypted to; the delivery statement and the settlement record omit the recipient's keys; recipients trial-decrypt the envelopes they are offered.
- **Assumptions:** (a) the KEM's anonymity holds for `ML-KEM-1024` as standardized (unchecked: `E-kyber-anonymity` is abstract-level and speaks of Kyber); (b) the native-credential suite's delivery proof can be restated without naming the recipient's keys, which the Credential Delivery boundary currently binds ("both parties, the recipient's ... registered envelope keys", [cryptography.md](../../../cryptography.md#cryptographic-primitives)); (c) recipients can find their envelopes without telling a server which ones are theirs.
- **Participants:** E1 author posts the entry. E2 author posts envelopes whose recipients are hidden; a verifier checks a proof that does not name them. E3 reader scans and decrypts locally. E4 the same at each addition.
- **Costs:** a trial decapsulation per candidate envelope per recipient (unmeasured); a delivery proof whose statement hides the recipient (no construction fetched).
- **Cells changed:** F3 recipient keys and the "via delivery" link become No; the owner principal in the entitlement leaf still names the holder unless `C-per-entry-principals` also applies.
- **Auditability sacrificed:** the settlement record no longer names whose keys received the credential, so "the settlement record [as] an authoritative history of who was delivered what" ([cryptography.md, Replay Attacks](../../../cryptography.md#replay-attacks)) is lost to outsiders.
- **Requirements:** `R03` open on assumption (a); `R02` open on assumption (b); `R01` met only if the delivery-statement version is selectable, which the existing position provides ("under the delivery-statement version the hash-card names"); `R04` met.
- **Status:** lead. The delivery-proof restatement belongs to `Q-entry-key-delivery`; this record hands it the exposure requirement.

### C-padme-padding

- **Source:** `E-purbs-padme` (abstract: Padmé limits length leakage to `O(log log M)` bits at most 12% overhead; body §4.4 algorithm, lead).
- **Mechanism:** before encryption, the plaintext of the entry is padded to the Padmé length: with `E = ⌊log2 L⌋` and `S = ⌊log2 E⌋ + 1`, the low `E − S` bits of the padded length are zero (body §4.4 through the summarizing fetch; lead). The true length is carried inside the plaintext.
- **Assumptions:** the payload cipher is length-preserving, so padding the plaintext pads the ciphertext and the manifest's declared size (source: [cryptography.md, Cryptographic Primitives](../../../cryptography.md#cryptographic-primitives)); no public field states the unpadded length.
- **Participants:** E1 the author's encoder pads; every observer sees only the padded size. E3 the reader's decoder strips the padding after verification against the `Keyed` root, which is computed over the padded plaintext (deduction). E2 and E4 unchanged.
- **Costs:** at most 12% added bytes (abstract), paid in `archive_bytes` or swarm storage.
- **Cells changed:** F4 becomes padded size (leaks `O(log log M)` bits per the abstract) for every observer.
- **Auditability sacrificed:** none of the scarcity state; exact size accounting of private payloads is lost to outsiders.
- **Requirements:** `R01` met (encoder choice, no chain change); `R02` met; `R03` met (no primitive); `R04` met (UI/application encoder).
- **Cases examined:** a fixed-format bank transaction record of tens of bytes (padding changes little, since records of one format already share a length: deduction); a corporate document of several MiB (Padmé hides the exact size within a bucket).

### C-stem-relay

- **Source:** `E-bip156-dandelion` (stem phase over a privacy graph, per-inbound-edge routing against the fingerprint attack, ten-percent fluff probability, limits: no protection against eclipse or "an ISP-like adversary"; "Individuals who are concerned about targeted deanonymization should still use Tor"); `E-dandelionpp` (abstract; body: epochs, approximately 4-regular anonymity graph, adversary as a fraction `p` of spy nodes, near-optimal precision, about 300 ms per stem hop and expected stem length `1/q`, lead). The existing position already names optional V2 `Dandelion++` read and relay privacy in Layer 2 (`BS09`; [blockchain.md, Three-Layer Architectural Firewall](../../../blockchain.md#three-layer-architectural-firewall-chain-trd--network-trd--app-prd)).
- **Mechanism:** a private-entry transaction is relayed along a stem of P2P peers before diffusion, so first-hop observation does not reveal the origin endpoint.
- **Assumptions:** the submitting client relays through P2P rather than handing the transaction to one RPC endpoint (an RPC endpoint receiving a submission sees the client's endpoint, `E-mls-architecture`, Privacy of the Network Connections, makes the same point for its delivery service); Stage A mempool checks are over public fields, so stem nodes can check a transaction before forwarding it (source: `BS22`).
- **Participants:** E1 only; the author's client and stem peers.
- **Costs (lead, deduction):** with `q = 0.1` the expected stem is 10 hops, at about 300 ms per hop roughly 3 s added before diffusion; this is latency before inclusion, not to `HARD` (`LC05`), and is unmeasured on `Chain_PQ`.
- **Cells changed:** F9 for validators and node operators becomes probabilistic against a botnet-style spy fraction; unchanged against an ISP-level or eclipsing adversary.
- **Auditability sacrificed:** none.
- **Requirements:** `R01` met if relay admits a stem phase; `R03` met (no primitive); `R04` met (network layer); `R02` unaffected.

### C-pir-reads

- **Source:** `E-simplepir` (abstract as quoted in the captured README: single-server PIR under learning with errors; 10 GB/s/core server throughput; for a 1 GB database a 121 MB client hint then 242 KB per query; DoublePIR 16 MB hint and 345 KB per query). The existing position names "blinded or private-information-retrieval authorization requests" and "PIR/quorum reads" as directions (`BS09`; [cryptography.md, Dependency Graph Privacy](../../../cryptography.md#dependency-graph-privacy)).
- **Mechanism (composition):** the reader retrieves the entitlement leaf it needs for a per-attempt view, and the authentication path that proves it against a quorum header, by PIR queries to each of its `2-of-3` RPC endpoints, instead of naming the `AttemptContext` in the clear.
- **Assumptions:** (a) the per-attempt view can be evaluated client-side from a leaf and its `ct_getProof` path checked against quorum headers, rather than only by a server-evaluated `evaluateAuthorization` call (deduction: the leaf `(asset_root_64B, token_id, owner_64B, interval_index, valid_until)` and its path carry everything the view checks, `BS36`, `BS23`; whether the existing adapter interface admits this was not checked); (b) the database served by PIR is the set of entitlement leaves, whose size sets the hint; (c) LWE parameters meet the Category 5 target of [cryptography.md](../../../cryptography.md#manifest-bounds-validation) (unchecked: SimplePIR's parameters were not examined).
- **Participants:** E3 only: the reader's client downloads a hint per endpoint, then issues one query per leaf and per path level (deduction: path depth `O(log_16 N)`, `BS23`); RPC operators answer without learning which leaf.
- **Costs:** per the abstract, 121 MB of hint per GB of database per endpoint and 242 KB per query; for `2-of-3` quorum reads, three times that; per-attempt reads within `τ_soft` multiply the query count (deduction; unmeasured on `CT-JMT-512`).
- **Cells changed:** F3 "which of them reads" and F5 read timing per entry become No for RPC operators; the reader's endpoint and the fact and time of some read stay visible.
- **Auditability sacrificed:** none of the ledger; operators lose per-read accounting.
- **Requirements:** `R01` met if the read interface admits client-side evaluation over retrieved leaves; `R03` open on assumption (c); `R04` met (network transport, UI-side evaluation); `R02` unaffected.
- **Status:** abstract-level; costs are as published and unmeasured here.

### Zero-knowledge entitlement proofs (handed off, not a candidate of this question)

The existing position names `CT-JMT-512` entitlement leaves provable in PQ-ZK (`0x0C`/`LNP22`) "without revealing `tokenId` or `owner_64B`" (`BS36`). Externally, Zcash shows the structure such a proof gives: a spender proves "that some commitment for it had been revealed, without revealing which one", so the note traceability set is all prior unspent notes, and nullifiers prevent reuse (`E-zcash-protocol-overview`).

Deduction: applied to view entitlements, this hides F3 and F7 for on-chain actions (E4) behind an anonymity set, but it makes the entitlement's ownership history illegible, which is the auditability property `LC03` keeps public for canonical entitlement state and `BX03` refuses to make opaque. It therefore fits only a separate overlay registry of private view entitlements, not canonical `Entitlement` state. Whether such a registry and its statement exist is the subject of `Q-private-value-validity` and `Q-view-entitlement-form`; this record hands them the exposure effect and adds no candidate.

### Group key sync over MLS (condition handed to Q-entry-key-delivery)

Source: MLS header metadata in the clear consists of "an opaque `group_id`, a numerical value to determine the epoch of the group ..., and whether the message is an application message, a proposal, or a commit"; "Observing the contents and signatures of the group operation messages may lead an adversary to extract information about the group membership"; "in a server-side fanout model, the Delivery Service can learn that a given client is sending the same message to a set of other clients" (`E-mls-architecture`). The existing position already strips `GroupID` and `Epoch` for geo-tags (`BS21`).

Deduction: if `Q-entry-key-delivery` adopts `MLS` `0x0022` groups for entry keys, the exposure profile holds only if (a) `GroupID` and `Epoch` are stripped as in `BS21`, (b) group operations travel encrypted, never as unencrypted group operations over public gossip, and (c) fan-out is client-side or through gossip rather than through a delivery service that can map senders to recipient sets.

### Timing and batching

Source: MLS recommends delaying notifications "randomly across recipient devices using a mixnet or other techniques" where real time is not needed, and names `Loopix` for server fan-out (`E-mls-architecture`); Zcash states that timing and input/output counts remain available for linkage inference even for fully shielded transactions (`E-zcash-protocol-overview`). Zcash uses dummy notes to encode transfers with fewer real inputs or outputs than a description holds (`E-zcash-protocol-overview`, subsection "Dummy Notes", line 6807 of the capture; examined as its opening paragraph only).

Deduction: inclusion height is public by construction of an ordered ledger, so F5 for chain observers can be blurred only by the author's own scheduling (publishing at fixed intervals, batching several entries, or posting cover entries at cost), never hidden; read timing at RPC operators is removed by `C-pir-reads` only as to which entry, not as to when the client reads. No mixnet or batching construction was fetched in full; timing beyond declaration is a lead.

## Instances Excluded

- **Unsalted public hash of a private entry as its commitment.** Source: "If the private data is relatively simple and predictable (e.g. transaction dollar amount), channel members who are not authorized to the private data collection could try to guess the content of the private data via brute force hashing of the domain space" (`E-fabric-private-data-arch`, Protecting private data content). Fails `R02`: a non-entitled party confirms a guessed bank transaction. Agrees with the existing position's `Public`-mode warning ([Plaintext Root Disclosure Modes](../../../cryptography.md#plaintext-root-disclosure-modes)). Reopens only if the commitment is keyed or salted with a secret that only view-entitled parties hold, which is the `Keyed` mode step 6 already adopts.
- **Unencrypted MLS group operations over public gossip for private-entry groups.** Source: `E-mls-architecture`, Metadata Protection for Unencrypted Group Operations ("Never use the unencrypted mode for group operations without using a secure channel"). Fails the exposure profile wherever group membership is declared hidden; leaks F3 to every gossip peer. Reopens only if the deployment's declared profile makes the group's membership public.
- **Stem relay as origin protection against a targeted network-level adversary.** Source: BIP 156 states its guarantees "do not address scenarios in which a node has been eclipsed by other nodes, or when a node is specifically targeted by an ISP-like adversary" (`E-bip156-dandelion`). The instance excluded is a profile that declares F9 hidden against that adversary on the strength of `C-stem-relay` alone. Reopens only if the profile composes a transport whose stated model covers that adversary, such as an anonymity network the profile names with its own source.

None of these claims impossibility for a family; each is the failed instance named.

## Answer

**Exposure.** For the only construction the existing position supplies (opaque calldata or `Hash-Card` carriage, bearer `Entitlement`s, native-credential delivery, `Keyed` roots, `2-of-3` RPC reads), a party without the view entitlement learns everything about a private entry except its content: author, sponsor, every view-entitled principal and their number, exact size, kind, every relevant height, and linkage across entries by signer, sponsor, recipient principal, reused envelope keys and state-key prefix. RPC operators additionally learn which entitled principal reads which entry and when, and every network-facing observer learns the endpoints it talks to. The baseline exposure table above gives the disposition of every observer and every field.

**Chosen answer (composition).** The consumption-privacy answer for private entries is `C-declared-exposure-profile`, made mandatory: every private-entry kind declares, through the capability declarations of its composed suite, which of F1–F9 a non-entitled party learns, before anything is published or read. The baseline profile is a conforming answer that sacrifices no auditability property and hides content only. Each further reduction is an optional overlay adapter that removes named cells, each declared in the profile:

| Overlay | Removes | Sacrifices | Evidence level |
| --- | --- | --- | --- |
| `C-per-entry-principals` | F7 chain linkage; identity behind F1 and F3 | identity-level legibility of who holds view rights; principal-level 1:1 accounting stays public | existing position (`BS36`); fee unlinkability has no fetched construction |
| `C-key-private-delivery` | recipient keys in delivery records | the settlement record as an outsider-readable history of who was delivered what | abstract and lead; delivery proof unbuilt |
| `C-padme-padding` | exact size (F4), to `O(log log M)` bits | exact payload-size accounting | abstract; body lead |
| `C-stem-relay` | first-hop origin (F9) against spy-node adversaries | none | reviewed (BIP 156); body of Dandelion++ lead |
| `C-pir-reads` | which entry a reader reads, at RPC operators | per-read accounting by operators | abstract |

What the composition sacrifices, stated as the existing position requires: no overlay touches the public auditability of canonical `Entitlement` ownership, `T1`–`T4` locks, or parameter-set registries (`LC03`, `BX03`), because each hides the link from principals to persons, the size, the origin, or the read, and never the principal-level state; the property given up, in proportion to the overlays a profile composes, is the legibility of which real party holds, receives, or reads a private entry. Zero-knowledge entitlement proofs that hide principal-level ownership are the only direction that would sacrifice `LC03`-level auditability, and they are confined to a separate overlay registry and handed to `Q-private-value-validity` and `Q-view-entitlement-form`.

**What the evidence does not settle.** Unlinkable payment of fees for fresh principals has no fetched construction (the existing position names it, `BS36`, without a mechanism), so `C-per-entry-principals` is not yet sufficient on its own; the post-quantum anonymity of `ML-KEM-1024`, SimplePIR's LWE parameters against the Category 5 target, and every cost figure are abstract-level or lead; timing at inclusion height cannot be hidden on an ordered ledger, only blurred by the author's scheduling.

**Owner decision.** Which cells a private entry must hide is not stated by the requirements: `R02` requires that entries be readable only by entitled parties, which the baseline meets for content; `UC07` names bank transactions and corporate financial records without saying whether counterparties, amounts' sizes, or timing must be hidden from the public. Whether the baseline profile suffices for `UC07`, or which overlays a private-entry kind must compose, is a decision only the owner can make. It does not block this question's output: every option leaves the first implementation's obligations the same (the seam conditions below), so it does not bear on `I01`.

## Seam Conditions Handed to Q-seam-conditions

Each condition is what the first implementation must not foreclose so that the overlays above can be added later by registration (`R01`). "Held" means the existing position already holds it open as cited; "check" means the first implementation's formats must be checked against it.

| ID (proposed) | Condition | Clause constrained | Layer | Status | Needed by |
| --- | --- | --- | --- | --- | --- |
| SC-mx-profile | A deployment suite's capability declarations can carry a metadata profile over F1–F9, read before publish or read. | [cryptography.md, Adapter Composition and Capability Declaration](../../../cryptography.md#adapter-composition-and-capability-declaration) | chain | check | `C-declared-exposure-profile` |
| SC-mx-principal | Holding an `Entitlement`, registering envelope keys, and signing an entry require no binding of the principal to a personhood credential or to another principal. | `BS36`, `BS37`, `IKeyCustodyAdapter` ([blockchain.md, State Model](../../../blockchain.md#state-model-programmable-account-custody-shard-prefix-keying-and-parallel-execution-layer-1--chain-trd)) | chain | check | `C-per-entry-principals` |
| SC-mx-sponsor | Fee sponsorship and quota spending admit a sponsor that does not learn or reveal which of a party's principals it pays for, beyond the `Sponsorship Envelope` fields; no Era-1 rule makes the personhood-gated `QuotaAllowance` the only fee path for a principal. | `BS06`, `BS22`, `LC07` | chain | check; no construction known | `C-per-entry-principals` |
| SC-mx-delivery-version | The delivery-statement version stays selectable per deployment, so a version whose statement and settlement record omit the recipient's keys can be registered. | [cryptography.md, Credential Delivery](../../../cryptography.md#cryptographic-primitives) ("under the delivery-statement version the hash-card names") | chain | held | `C-key-private-delivery` |
| SC-mx-length | No public field states a private object's unpadded plaintext length; the manifest's declared size is the ciphertext size. | [Manifest Bounds Validation](../../../cryptography.md#manifest-bounds-validation); `BS15` | chain, UI | check | `C-padme-padding` |
| SC-mx-stem | Layer-1 transaction relay admits a stem phase before diffusion, with Stage A checks over public fields at each stem node. | `BS22`, `BS24`, `BS09` | network | held in part (`BS09` names optional `Dandelion++`); check `BS24` compact relay | `C-stem-relay` |
| SC-mx-read | The entitlement-state adapter admits client-side evaluation of the per-attempt view over a leaf and its `ct_getProof` path, so the query transport can be PIR; no read requires naming the `AttemptContext` to a server. | `BS23`, `BS36`, `XA-06`; [Phase 2, Per-Attempt Authorization](../../../cryptography.md#phase-2-consumption-and-decryption) | network, UI | check | `C-pir-reads` |
| SC-mx-kind | A private-entry kind can use a single opaque `schema_nsid` and emit no identity-bearing event topics, and `Block-STM` access hints stay optional. | `BS15`, `BS30`, `BS05` | chain | held for access hints (optional); check for topics | all overlays |
| SC-mx-mls | If entry keys sync over `MLS`, `GroupID` and `Epoch` are stripped and group operations are encrypted. | `BS21`, `BS42` | network | held for geo-tags; check for entry groups | `Q-entry-key-delivery` |

None of these conditions requires building private entries in the first implementation: each is a format or interface property the first implementation can satisfy by not foreclosing it (deduction from the rows above).

## Proposed Entries

### Settled reasoning

| ID | Conclusion | Limit of the conclusion and reopening condition |
| --- | --- | --- |
| S-baseline-exposure | Under the existing position's construction (opaque calldata or `Hash-Card` carriage, bearer `Entitlement`s, native-credential delivery, `Keyed` roots, `2-of-3` RPC reads), a party without the view entitlement learns every field of a private entry but its content: author, sponsor, view-entitled principals and their number, exact size, kind, heights, and cross-entry linkage; RPC operators also learn who reads which entry and when. Derived from the existing-position clauses cited in the field inventory, corroborated by `E-fabric-private-data`, `E-fabric-private-data-arch`, `E-zcash-protocol-overview`, `E-mls-architecture`. | Holds for that construction only. Reopens when `Q-entry-key-delivery` or `Q-view-entitlement-form` adopts another delivery or entitlement form, which re-derives the rows "via delivery" and "via entitlement". |
| S-profile-is-the-answer | The consumption-privacy answer for private entries is a declared metadata profile over F1–F9, carried in the suite's capability declarations; the baseline profile conforms and sacrifices no auditability, and each overlay that reduces exposure is declared in the profile. Composition from the declared-mode precedent and Adapters Declare Capabilities ([cryptography.md](../../../cryptography.md#architectural-invariants)). | Conforms to Dependency Graph Privacy as an answer; whether the baseline profile suffices for `UC07` is an owner decision. Reopens if the owner states a metadata requirement no declared overlay meets. |
| S-overlays-keep-lc03 | Per-entry principals, key-private delivery, Padmé padding, stem relay, and PIR reads each hide the person behind a principal, a size, an origin, or a read, and none hides principal-level entitlement state; so none conflicts with `LC03` or `BX03`. The property they sacrifice is identity-level legibility. Deduction from the candidate records. | Reopens for any overlay that hides principal-level ownership, which only zero-knowledge entitlement proofs do. |
| S-inclusion-timing-public | On an ordered ledger an entry's inclusion height is public; timing exposure to chain observers can be blurred by the author's scheduling and cover entries, never removed. Deduction from `BS04`, `BS12`, with `E-zcash-protocol-overview` (timing heuristics survive full shielding). | Reopens only for a construction that publishes entries without per-entry inclusion, which would bear on `Q-private-block-object`. |

### Exclusions

| ID | Method or assumption | Disposition and reason | Reopen only if |
| --- | --- | --- | --- |
| X-unsalted-entry-hash | Publishing an unsalted hash of a private entry as its public commitment | Lets a non-entitled party confirm a guessed low-entropy entry by brute-force hashing (`E-fabric-private-data-arch`); fails `R02`. | The commitment is keyed or salted with a secret only view-entitled parties hold (the `Keyed` mode). |
| X-public-mls-group-ops | Unencrypted MLS group operations over public gossip for a private-entry group | Exposes group membership to gossip peers (`E-mls-architecture`); fails any profile that declares membership hidden. | The profile declares the group's membership public. |
| X-stem-vs-targeted | Declaring origin hidden against an eclipsing or ISP-level adversary on the strength of stem relay alone | BIP 156 states its guarantees do not cover that adversary (`E-bip156-dandelion`). | The profile composes a transport whose own source covers that adversary. |

### Candidates

`C-declared-exposure-profile`, `C-per-entry-principals`, `C-key-private-delivery`, `C-padme-padding`, `C-stem-relay`, `C-pir-reads`, each as recorded under Directions Examined with source, mechanism, assumptions, participants per lifecycle event, costs, cells changed, sacrifice, and cases.

### Evidence

`E-fabric-private-data`, `E-fabric-private-data-arch`, `E-mls-architecture`, `E-zcash-protocol-overview`, `E-bip156-dandelion`, `E-dandelionpp`, `E-purbs-padme`, `E-simplepir`, `E-grubbs-anon-pq-pke`, `E-kyber-anonymity`, each as recorded under Sources Fetched with its identity, captured text where one exists, passages examined, and level.

### Questions proposed for the research queue

| ID | Question | Required output and completion condition | Step it bridges |
| --- | --- | --- | --- |
| Q-unlinkable-sponsorship | Which post-quantum construction lets a fresh principal pay fees or spend quota without linking it to its owner's other principals or personhood credential, consistently with `BS06`, `BS22`, `BS37`, and `LC07`? | At least one candidate from fetched primary sources with its statement, verifier, sizes, and requirement dispositions, or an exclusion of each instance examined; complete when `SC-mx-sponsor` is dispositioned. | Step 3 |
| Q-pq-key-privacy | Does `ML-KEM-1024` as standardized, and the `C12-MP` credential KEM, provide recipient anonymity, and what delivery-proof statement verifies a delivery without naming the recipient's keys? | The full texts of `E-kyber-anonymity` and FIPS 203 examined, a disposition for `C12-MP`, and the statement or its absence; complete when `C-key-private-delivery` is a candidate at reviewed level or excluded. May be merged into `Q-entry-key-delivery`. | Steps 3 and 4 |

## Report Items

- Owner queue: which fields of a private entry must be hidden from parties without the view entitlement for `UC07` (bank transactions, corporate financial records) and `UC01`/`UC08` private content: the baseline profile (content only), or which overlays a private-entry kind must compose.
- Handoffs: the seam conditions above to `Q-seam-conditions`; the delivery-version, key-privacy and MLS conditions to `Q-entry-key-delivery`; the exposure effect of zero-knowledge entitlement proofs to `Q-private-value-validity` and `Q-view-entitlement-form`.
