# Q-unlinkable-sponsorship — Working Record

Group `blockchain`, area `private-transactions`. Question, as the [research queue](../../../private-transactions-research-notebook.md#research-queue) states it: "Which post-quantum construction lets a fresh principal pay fees or spend quota without linking it to its owner's other principals or personhood credential, consistently with `BS06`, `BS22`, `BS37`, and `LC07`?"

Required output, as the queue states it: "At least one candidate from fetched primary sources with its statement, verifier, sizes, and requirement dispositions, or an exclusion of each instance examined; complete when `SC-mx-sponsor` is dispositioned." Proposed by [Q-metadata-exposure](../../../private-transactions-research-notebook.md#q-metadata-exposure).

Step it bridges: step 3, Declared metadata exposure ([critical path](../../../private-transactions-critical-path.md)), through assumption (b) of `C-per-entry-principals` and the seam condition `SC-mx-sponsor`.

All work on 2026-12-14.

## Reopen Check

Read before any proposal: the notebook's Settled Reasoning (`S-private-part-outside-consensus` through `S-inclusion-timing-public`), its Exclusion and Deferral Ledger (`X-encrypted-consensus-block-body` through `X-stem-vs-targeted`), its Candidate Register, and the critical path's Do Not Re-Propose table (empty).

- No settled or excluded entry concerns fee payment or quota spending, so nothing here reopens one.
- `C-per-entry-principals` already records three cases as "not met": a sponsor reused across fresh principals, the Era-1 personhood-gated quota keyed to a principal, and a public one-time funding transfer. This record does not reopen them; it states each as an exclusion instance (below), because the candidate records them as cases and the ledger holds no entry for them.
- `S-overlays-keep-lc03` and `S-opt-in-pool-not-bx03` are used as premises, unchanged.
- `C-pq-shielded-pool-hash-stark` is used as a component of one candidate, unchanged; its own assumptions A1–A3 carry over.

The existing position binds the work and is not reopened: `LC07` and its normative invariant (First-Class Fee Sponsorship), `BS06`, `BS22`, `BS37`, `BX15` (no persona-unmasking backdoors), `LC03`/`BX03`, and the post-quantum set of step 8.

## Statement Classes Used Here

Each claim is marked as one of three kinds, kept apart as the [evidence standard](../../../../../agents/standards/planning/research/evidence.md) requires:

- **Source:** what a fetched primary source or the existing position states, cited by its proposed evidence entry or by section and identifier.
- **Deduction:** what this record derives from sources, naming them.
- **Composition:** a combination of mechanisms that no single source states.

## Sources Fetched

Access, 2026-12-14: `raw.githubusercontent.com` admitted byte-exact download. `eprint.iacr.org`, `arxiv.org`, `www.rfc-editor.org`, and `csrc.nist.gov` were refused by the proxy (`HTTP 403`, "this session's network settings don't allow this host"). The GitHub API was refused for the repositories below, so the commit at each branch head was not read; each capture is identified by repository, branch, path, sha256, size, and fetch date.

| Proposed ID | Source, identity and version | Captured text | Passages examined | Level |
| --- | --- | --- | --- | --- |
| `E-rln-v1-spec` | Vac RFC 32/RLN-V1, "Rate Limit Nullifier", status `raw`, editor R. Ibragimov, `content/docs/rfcs/32/README.md`, branch `master` of `github.com/vacp2p/rfc`; sha256 `edf6de73d15ca8c8…`, 28,467 bytes, 651 lines | [vac-rfc-32-rln-v1.md](../../../papers/vac-rfc-32-rln-v1.md) | Abstract (line 15); Flow and Registration (30–75); External nullifier (103–109); Calculating output (145–170); Verification and slashing (203–286); ZK circuit, Groth16, Poseidon (326–379); Slashing and Shamir's Secret Sharing (392–423) | reviewed, for the statement and the verifier's checks; its security is not proved in the text |
| `E-circom-rln-v2` | `circuits/rln.circom`, branch `main` of `github.com/Rate-Limiting-Nullifier/circom-rln` (README states an audit by Veridise and yAcademy); sha256 `b7d6ad42b9951135…`, 1,156 bytes | [circom-rln-rln.circom](../../../papers/circom-rln-rln.circom) | whole file: `rateCommitment` over `(identityCommitment, userMessageLimit)` (line 25), `RangeCheck(messageId, userMessageLimit)` (30), `a1 = Poseidon(identitySecret, externalNullifier, messageId)` (33), `nullifier = Poseidon(a1)` (37), public inputs `x`, `externalNullifier` (40) | reviewed, for the statement |
| `E-semaphore-v4` | Semaphore, `packages/circuits/src/semaphore.circom` and `packages/contracts/contracts/Semaphore.sol`, branch `main` of `github.com/semaphore-protocol/semaphore`; sha256 `d67fbae450447656…` (3,888 bytes) and `bb6d92d9d4796bb4…` (9,058 bytes) | [semaphore-semaphore.circom](../../../papers/semaphore-semaphore.circom), [semaphore-Semaphore.sol](../../../papers/semaphore-Semaphore.sol) | circuit comments and body (lines 8–75): Baby Jubjub identity, Merkle membership, `nullifier = Poseidon(scope, secret)`, message bound by a constraint; contract `validateProof` (131–157) and root-history window `merkleTreeDuration` (159–210) | reviewed, for the statement and the on-chain nullifier check |
| `E-tornado-withdraw` | Tornado Cash core, `circuits/withdraw.circom` and `contracts/Tornado.sol`, branch `master` of `github.com/tornadocash/tornado-core`; sha256 `f1ba401c9a20c284…` (2,520 bytes) and `64e0d454d6c077c0…` (4,807 bytes). Cited for the structure of a relayer fee bound into a withdrawal proof only. | [tornado-core-withdraw.circom](../../../papers/tornado-core-withdraw.circom), [tornado-core-Tornado.sol](../../../papers/tornado-core-Tornado.sol) | circuit public inputs `recipient`, `relayer`, `fee`, `refund` and their binding constraints (lines 27–64); contract `withdraw` checks `_fee <= denomination`, nullifier unspent, known root, proof over `[root, nullifierHash, recipient, relayer, fee, refund]`, then pays (76–99) | reviewed, for the mechanism |
| `E-erc4337` | ERC-4337, "Account Abstraction Using Alt Mempool", status Final, created 2021-09-29, `ERCS/erc-4337.md`, branch `master` of `github.com/ethereum/ERCs`; sha256 `baaa07330dcb6783…`, 48,990 bytes | [erc-4337.md](../../../papers/erc-4337.md) | Definitions of Paymaster and Deposit (lines 58–63); Extension: paymasters (304–349); Simulation Rationale and Specification (408–447); Alternative Mempools (471–480) | reviewed, for the interface |
| `E-privacypass-arch` | *The Privacy Pass Architecture*, editor's copy `draft-ietf-privacypass-architecture-latest` (Davidson, Iyengar, Wood), branch `main` of `github.com/ietf-wg-privacypass/base-drafts`; sha256 `b700a5ef3bb25833…`, 62,301 bytes. The published RFC number was not checked, because the RFC hosts were refused. | [draft-ietf-privacypass-architecture-latest.md](../../../papers/draft-ietf-privacypass-architecture-latest.md) | Introduction (95–131); Privacy Goals and Threat Model, the four unlinkability goals (274–384); Future Issuance Protocol Requirements (665–680); Partitioning by Issuance Consistency (1056–1103); Token Caching (1128–1153) | reviewed |
| `E-privacypass-issuance` | *Privacy Pass Issuance Protocol*, editor's copy `draft-ietf-privacypass-protocol-latest`, same repository and branch; sha256 `8c01adb717817fef…`, 80,117 bytes | [draft-ietf-privacypass-protocol-latest.md](../../../papers/draft-ietf-privacypass-protocol-latest.md) | Token types registered: `0x0001` VOPRF(P-384, SHA-384) and `0x0002` Blind RSA (2048-bit) (lines 786–816); security considerations (752–766) | reviewed, for the primitives named |
| `E-lazer-readme` | `README.md` of `github.com/lazer-crypto/lazer`, branch `main`; sha256 `163930617ff02cf5…`, 6,591 bytes | [lazer-README.md](../../../papers/lazer-README.md) | lines 35–40 (paper commits `10eafeca…` and `51baa16c…`), 74–98 (demos: blind signature, anonymous credentials "paper section 6.2"), 139 | lead: states that implementations exist; the paper, its parameters, sizes, and proofs were not read |

Captured texts already in the group, read at new passages:

| Proposed ID | Source | Captured text | Passages examined | Level |
| --- | --- | --- | --- | --- |
| `E-lnp22` (existing; passages added) | Lyubashevsky, Nguyen, Plançon, ePrint 2022/284 | [2022-284.txt](../../../papers/2022-284.txt) (sha256 `59c53a3578e9ab44…`) | group signature overview (lines 493–600): roles of Setup Authority and Opener, privacy and traceability, Table 1 (`92KB` signature, `48KB` public key); §6.4 parameters (5954–5960: "security level 111") and Fig. 16 (6150–6189: signature `92KB`, public key `47.5KB`) | reviewed, for the interface and published sizes |
| `E-lattice-zk-toolkit` | Biasioli, Bolboceanu, Lyubashevsky, Merino-Gallardo, Osadnik, Seiler, Steuer, *A Toolkit for Succinct Lattice-Based Zero Knowledge Proofs*, vertopal conversion of ePrint 2026/1289 | [vertopal.com_2026-1289/42773d90c20647dca418cf2b3cb0fc59.latex](../../../papers/vertopal.com_2026-1289/42773d90c20647dca418cf2b3cb0fc59.latex) | introduction (lines 155–180: blind signatures and anonymous credentials, and Privacy Pass named as protocols to transition to quantum-safe); "Blind signatures" (2676–2735: the scheme of reference 12, Beullens–Lyubashevsky–Nguyen–Seiler, CCS 2023, and Table 4 timing of one sub-proof); reference 12 (2972–2975) | lead, for the blind-signature construction it summarizes; the cited CCS 2023 paper was not read |

Missing, stated exactly:

- Beullens, Lyubashevsky, Nguyen, Seiler, "Lattice-based blind signatures: Short, efficient, and round-optimal", ACM CCS 2023: not fetched (its ePrint host refused). Its signature size, security level, and one-more-unforgeability proof are unexamined.
- The LaZer paper ("The LaZer Library: Lattice-Based Zero Knowledge and Succinct Proofs for Quantum-Safe Privacy"), whose section 6.2 holds the anonymous-credential construction: not fetched (ePrint refused).
- Any post-quantum instantiation of Privacy Pass issuance (a post-quantum token type): none found on an admitted host.
- RFC 9576 and RFC 9578 (the published Privacy Pass architecture and issuance): refused; the editor's copies above were read in their place.
- No source publishes the proof size or verification time of an RLN- or Semaphore-shaped statement under a post-quantum proof system (hash-based STARK or lattice); no measurement was made here.

## Existing-Position Clauses That Bind the Answer

Labels P1–P10 are local to this record. Each is a Source claim from the existing position, which concept `R01` adopts.

| Label | Clause | What it states |
| --- | --- | --- |
| P1 | [blockchain.md, Economic, Fee, and Sponsorship Invariants](../../../blockchain.md#economic-fee-and-sponsorship-invariants), First-Class Fee Sponsorship (`LC07`, `BS06`, `BS22`) | "The fee/quota-paying principal is separable from the authorizing identity signer via per-tx `Sponsorship Envelope`s and account-level `QuotaAllowance`s (`PeriodicAllowance` + `AllowedMsgAllowance`). In Era 1 (pre-token), free-path developer flows spend `QuotaAllowance`s gated by `IPersonhoodCredentialAdapter` / relayer policies." |
| P2 | [blockchain.md, Transaction Format](../../../blockchain.md#transaction-format-two-stage-mempool-and-witness-segregation-layer-1--chain-trd); Data Model, "Sponsorship Envelope" | The envelope carries `sponsorAddr`, `sponsorSig`, `maxSponsorUnits`, `validUntil`; it is a "transaction wrapper binding a sponsor's fee commitment and `ML-DSA-87` signature around a sender's authenticated transaction or intent", "validated at mempool ingress and block execution; charges gas to sponsor". |
| P3 | `BS06` and `BE13` ([blockchain-research-notebook.md](../../../blockchain-research-notebook.md)) | Account-level allowances follow Cosmos `x/feegrant`: an on-chain `Grant(granter, grantee, allowance)` deducted in the `AnteHandler`. |
| P4 | [blockchain.md, Two-Stage Mempool Ingress Anti-DoS](../../../blockchain.md#transaction-format-two-stage-mempool-and-witness-segregation-layer-1--chain-trd) (`BS22`) | Stage A (`< 150 µs`) enforces size, nonce freshness, "Era-1 `QuotaAllowance` / Era-2 fee solvency", and `0x03` sender/sponsor signatures before Stage B's `0x09`/`0x0A` verification pool and relay. |
| P5 | [blockchain.md, Proof-of-Life](../../../blockchain.md#proof-of-life-ipersonhoodcredentialadapter-3-state-liveness-zk-selective-disclosure-and-anti-whale-reputation-layer-1--chain-trd) (`BS37`); `BS37` row | `verifyScopedNullifier(context_id_64B, action_id_64B, pq_nullifier_64B, zk_proof)` "enforces one-way multi-persona isolation and 1-human-per-action Sybil caps"; `0x0C`/`LNP22` verify selective-disclosure predicates; `NCA` status pauses "`PoL` free-path quota replenishment". The blockchain notebook's layer split places in Layer 1 a `PersonhoodRegistry` storing `(principal_id_64B, issuer_id, pq_nullifier_64B, status, expiry_epoch, reputation_score)` commitments, gating "free-path relayer allowances (`LC07`)"; its comparable `BE45` (World ID) gives "ZK `(RP_ID, Action) → Nullifier` proofs". |
| P6 | `BX15` | Excludes "Protocol-level `Glass Wallet` / judicial persona-unmasking backdoors"; "Linkability escrows destroy one-way cryptographic persona unlinkability"; reopen "Never; keep `(context_id, action) → pq_nullifier` strictly one-way (`BS37`)". |
| P7 | `0x0C` `pqStarkVerify` (as P6 of the [Q-private-value-validity record](../Q-private-value-validity/working-record.md)) | "V2+ Category-5 hash-based FRI-STARK receipt verifier ... over `cSHAKE256-512`, excluding classical `Groth16` wrappers `P16`"; gas `~250k–500k` is a calibration target, not a measurement. |
| P8 | [blockchain.md, Roles](../../../blockchain.md#roles), Sponsor / Relayer | "co-signs or funds onboarding ... and free-path grant fulfillments under Era-1 `QuotaAllowance` or Era-2 fee policy"; "cannot alter signed intent payloads, claim entitlements, or gate read-path decryption". |
| P9 | [blockchain.md, State and Execution Invariants](../../../blockchain.md#state-and-execution-invariants) (`LC03`, `BS09`, `BS36`, `BX03`) | Canonical `Entitlement` ownership, `T1`–`T4` locks, and `R11` registries stay publicly auditable; consumption privacy belongs to overlays "supported by unlinkably sponsored ephemeral per-asset 64-byte principals". The clause names unlinkable sponsorship and gives no mechanism. |
| P10 | [cryptography.md, Dependency Graph Privacy](../../../../cryptography/cryptography.md#dependency-graph-privacy) | "one deanonymizing transaction retroactively unmasks the history behind it"; any resolution "has to state which property it is sacrificing". |

Deduction D1 (from P1–P3, P5): every fee path the existing position specifies names the payer and, for allowances, the payee. A per-transaction envelope names `sponsorAddr` and carries its signature over the sender's transaction; a feegrant names `granter` and `grantee`; the Era-1 free path is a `QuotaAllowance` held by a principal and gated by a personhood registry entry that stores `principal_id_64B`. So a fresh principal paid through any of them is linked on chain to the sponsor, to the granter, or to the personhood entry. This is the F2 row of the [Q-metadata-exposure exposure table](../../../private-transactions-research-notebook.md#exposure-table-for-q-metadata-exposure), restated per path.

Deduction D2 (from P1, P8): the existing position already separates the fee-paying principal from the authorizing signer, so unlinkability needs no change to the signer side; it needs a payer whose authorization does not identify the human or the owner's other principals.

## Instances Examined and Excluded

Each entry is one failed instance, with the requirement or clause it fails and the condition that reopens it. None claims impossibility for a family.

### X-named-sponsor-of-owner

- **Instance:** a fresh principal's transaction carries a `Sponsorship Envelope` whose `sponsorAddr` is one of the owner's other principals, or a sponsor whose policy admits the transaction by identifying the owner (its account or personhood entry) and that serves that owner's principals.
- **Fails:** the purpose of `SC-mx-sponsor` and the `C-per-entry-principals` overlay: the envelope publishes `sponsorAddr` and the sponsor's signature over the sender's transaction (P2), so every chain reader links the fresh principal to the sponsor, and a sponsor that identifies the owner links it to the owner (D1). Recorded as a case of `C-per-entry-principals` ("sponsor reused across fresh principals ... not met").
- **Reopens if:** the sponsor's admission decision does not identify the owner, as in `C-blind-token-relayer` or `C-nullifier-quota` below.

### X-feegrant-from-owner

- **Instance:** a `BS06` account-level allowance granted from one of the owner's principals to the fresh principal.
- **Fails:** as above; the grant is an on-chain record `Grant(granter, grantee, allowance)` (P3), which names both principals.
- **Reopens if:** an allowance kind is admitted whose grantee is not named (a nullifier-keyed allowance, which is `C-nullifier-quota`).

### X-principal-keyed-personhood-quota

- **Instance:** the Era-1 free path as specified, a `QuotaAllowance` held by a principal and gated by a `PersonhoodRegistry` entry storing `principal_id_64B` (P1, P5), used to pay for a fresh principal, either by registering the fresh principal under the owner's personhood or by spending the owner's principal-keyed quota for it.
- **Fails:** the question's own condition, "without linking it to ... personhood credential": either the registry entry names the fresh principal, or the spend is attributed to the owner's principal (D1). Recorded as a case of `C-per-entry-principals`.
- **Reopens if:** quota is granted to a scoped nullifier rather than to a principal (`SC-us-personhood-commitment` below).

### X-public-funding-edge

- **Instance:** the owner funds the fresh principal by a public transfer, after which the fresh principal pays its own fees.
- **Fails:** the transfer is a public edge between the two principals. Recorded as a case of `C-per-entry-principals`.
- **Reopens if:** the funding comes out of a pool whose spend hides the depositor (`C-pool-funded-principal` below).

### X-group-signature-sponsorship

- **Instance:** the fresh principal's fee authorization is a lattice group signature on the transaction, of `[LNPS21]` or of `E-lnp22` §6.4, with the sponsor accepting any valid group signature from the set of personhood-verified members.
- **Source:** "An entity known as the Opener (or group manager) also has a special secret key that allows him to obtain the identity of the signer of any message"; "it should be impossible, for everyone but the Opener, to trace back a signature to the particular user, nor link that two signatures were signed by the same user" (`E-lnp22`, lines 495–501). The instantiation "achieves security level 111", with a `92KB` signature and `47.5KB` public key (`E-lnp22`, lines 5954–5955 and Fig. 16).
- **Fails (deduction):** (a) the Opener's key is a linkability escrow over every sponsored transaction, which `BX15` excludes (P6); (b) security level 111 is below the Category-5 target of the existing position, so `R03` is not met as published; (c) because no one but the Opener can link two signatures of one member, the chain cannot enforce a per-human, per-epoch quota without the Opener, so the scheme cannot meet the Sybil cap of `BS37` on its own.
- **Reopens if:** a variant without an opening capability and with a scoped, one-way linking tag is used (which is the shape of `C-nullifier-quota`), at a published Category-5 parameter set; or the owner changes `BX15`.

### X-privacy-pass-classical-token-types

- **Instance:** Privacy Pass issuance as registered, token type `0x0001` "VOPRF (P-384, SHA-384)" or `0x0002` "Blind RSA (2048-bit)" (`E-privacypass-issuance`, lines 786–816).
- **Fails:** `R03` and concept `O01` ("Every ledger, consensus, identity and encryption mechanism is post-quantum secure"): an elliptic-curve VOPRF and RSA blind signatures are classical, and step 8's post-quantum set holds neither.
- **Reopens if:** a post-quantum token type is published with a fetched construction and proof; the architecture (roles and unlinkability goals) is not excluded and is carried by `C-blind-token-relayer`.

### X-rln-semaphore-as-specified

- **Instance:** RLN (`E-rln-v1-spec`, `E-circom-rln-v2`) and Semaphore (`E-semaphore-v4`) as specified: a Groth16 proof over circomlib Poseidon on the BN254 scalar field, and, for Semaphore, an identity that is an EdDSA key on Baby Jubjub.
- **Source:** "The ZK Circuit is implemented using a Groth-16 ZK-SNARK" (`E-rln-v1-spec`, line 338); Semaphore's identity is "the EdDSA public key from a secret using Baby Jubjub" (`E-semaphore-v4`, circuit lines 47–52).
- **Fails:** `R03`: Groth16 is pairing-based, which the existing position excludes as `P16` (see `X-groth16-wrapped-stark-receipt` in this area), and Baby Jubjub EdDSA is classical. Deduction: a Poseidon output in a field of about 254 bits is also narrower than the 64-byte identifiers and commitments `LC04` fixes.
- **Reopens if:** never as specified; the statement shape (membership, scoped nullifier, bound signal, one-of-`limit` message index) is not excluded and is carried by `C-nullifier-quota` with every classical part replaced.

### X-rln-share-slashing-on-ledger

- **Instance:** enforcing the fee quota on `Chain_PQ` by RLN's Shamir-share slashing, so that a second signal under one external nullifier reveals the holder's `identity_secret_hash`.
- **Source:** "With more than one pair of unique shares, anyone can derive `a_0`, i.e. the `identity_secret_hash`" (`E-rln-v1-spec`, line 407); `a_1 = poseidonHash([a0, external_nullifier])` and `internal_nullifier = poseidonHash([a_1])` (lines 167–171); slashing exists because, in a distributed application, "the slashing will be implemented on each user's client" (lines 205–210).
- **Fails (deduction):** once `a_0` is known, anyone can recompute the holder's internal nullifier for every epoch, past and future, and so link every spend the holder ever made; this is the retroactive unmasking P10 names and the persona unmasking `BX15` excludes (P6). On a ledger it is also unnecessary: a global nullifier set rejects a second spend deterministically, as `Semaphore.sol` (`validateProof`, lines 131–145) and `Tornado.sol` (line 86) do.
- **Reopens if:** a quota must be enforced where no global nullifier set exists (for example a Layer-2 relay quota), and only with a penalty consistent with `BX15`.

## Candidates

### C-nullifier-quota

- **Source and version.** Statement shape: `E-rln-v1-spec` (membership, epoch-scoped external nullifier, signal bound into the proof), `E-circom-rln-v2` (a per-member limit committed in the leaf and a message index proven below it), `E-semaphore-v4` (an on-chain nullifier set and a window of recent roots). Payer contract: `E-erc4337` (a paymaster is "a helper contract that agrees to pay for the transaction", line 58, holding a deposit charged for the operations it validates). Existing position: P5 (`verifyScopedNullifier`, one-way `(context_id, action) → pq_nullifier`), P7 (`0x0C`), `S45` hashes.
- **Mechanism (composition).** A `QuotaPool` contract per free-path policy holds public state: an append-only tree of holder commitments `cm = H(s ‖ limit ‖ expiry_epoch)`, its recent roots, a nullifier set per epoch, and a budget (free-path quota units, or a deposit). Each `Alive` human enrolls one commitment through `IPersonhoodCredentialAdapter`; the enrolment is public and names the human's registry entry, while `s` stays with the holder.
- **Sponsorship carried (composition).** A fresh principal's transaction carries, in place of a named sponsor, a pool sponsorship `(pool_id, root, epoch, nf, maxUnits, π)`. The proof `π` shows knowledge of `s`, `limit`, `expiry_epoch`, a path, and an index `k` such that `cm` is in the tree under `root`, `expiry_epoch ≥ epoch`, `k < limit`, and `nf = PRF_s(pool_id ‖ epoch ‖ k)`, with the transaction's `txid` (computed over unsigned fields, `X33`) as a bound public input, as RLN binds `x` and Semaphore binds `message`. `H` and `PRF` are `cSHAKE256-512` / `KMAC256` (`S45`); `π` is a STARK checked by `0x0C`.
- **Validator checks (all public).** `root` is in the pool's recent-root window; `epoch` is current; `nf` is absent from the epoch's set and from the mempool's pending set; `0x0C` accepts `π` over `(pool_id, root, epoch, nf, txid, maxUnits)`; then insert `nf` and charge the pool's budget. No validator holds a secret (`S-private-part-outside-consensus`).
- **What the record derives (deduction).** The scoped nullifier is P5's `(context_id, action) → pq_nullifier` with `context_id = pool_id` and `action = epoch ‖ k`, so the existing interface already states the property; what the existing position lacks is the statement, its verifier binding, and a quota defined over nullifiers instead of over `principal_id_64B`. Nullifiers of past epochs can be dropped from state once the epoch closes, as RLN states for its metadata ("The data can be deleted when the `epoch` passes", `E-rln-v1-spec`, line 216), because only the current epoch is accepted. A human who becomes `NCA` or whose `expiry_epoch` passes has the commitment removed or outlived; an old root still admits that member until the window closes, as Semaphore's `merkleTreeDuration` does (`E-semaphore-v4`, contract lines 180–197), so the window bounds that delay.
- **Assumptions.** (A1) `H` is collision-resistant and `PRF` is pseudorandom against quantum adversaries, as `C-pq-shielded-pool-hash-stark` A1. (A2) The `0x0C` receipt is knowledge-sound against quantum provers at Category-5 parameters and is zero-knowledge; the existing position names soundness, and whether its `RISC Zero` / `Plonky3` receipts hide the witness was not checked. (A3) The holder computes `π` locally, so no prover service learns `s`. (A4) Network origin is protected separately (`C-stem-relay`). (A5) `0x0C` exists only from V2 (P7), so the candidate is not available in Era 1.
- **Participants by lifecycle event.**

| Event | Holder (owner) | Fresh principal | `QuotaPool` / registry | Validator | Mempool node | Observer |
| --- | --- | --- | --- | --- | --- | --- |
| Enrolment | proves personhood, posts `cm`, keeps `s` | — | appends `cm`; new root | runs the public registry checks | relays | sees that this human enrolled one commitment in this pool |
| Spend (epoch `e`, index `k`) | proves `π` locally | signs its own transaction (`ML-DSA-87`) | — | checks root, epoch, `nf`, `π`; inserts `nf`; charges budget | indexes `nf` as pending; drops a second transaction with the same `nf` | sees pool, epoch, a fresh `nf`, timing; not which member |
| Double spend | — | — | — | rejects: `nf` already in the set | drops the duplicate before inclusion | sees nothing new |
| Status change (`NCA`, expiry) | — | — | removes or outlives `cm`; new root | registry checks | — | sees the registry change, as for any status change today |
| Epoch close | — | — | drops the epoch's nullifier set | — | — | sees the set cleared |

- **Costs.** Source: none published for this statement under a post-quantum proof system. Deduction: per sponsored transaction, about five 64-byte public inputs and one 64-byte nullifier held in state until the epoch closes; the statement evaluates one commitment, one PRF, and one Merkle path of `log` of the pool's size in `cSHAKE256-512` calls; proof size and verification time are unknown; `0x0C` gas `~250k–500k` is a calibration target only (P7).
- **Anonymity set (deduction).** The members enrolled under the root the proof uses. The set is partitioned by pool, by root (a fresh root holds only members enrolled before it), and by any public difference between pools, which is the issuance-consistency partitioning `E-privacypass-arch` names (lines 1056–1103).
- **Mempool consideration (source and deduction).** `E-erc4337` states that "`UserOperation` validation rely on EVM state ... can be changed by other `UserOperations`", so it is simulated before admission, and that "the paymaster must either limit its storage usage, or deposit a stake in a reputation system" (lines 316, 412–423). Here (deduction) Stage A can check `nf` freshness and the pool's budget by lookup within its time bound (P4), with `π` checked in Stage B beside `0x09`/`0x0A`. A fresh principal has no funds, so an invalid `π` costs Stage B verification with no payer to charge; the existing position's Stage A protection rests on fee solvency, and no source fetched here gives a mitigation for unattributable invalid proofs. This is an open obligation, not a failure.
- **Consistency with the named clauses.** `BS06`: a third sponsorship kind beside per-transaction envelopes and account allowances, replacing neither. `BS22`: Stage A checks freshness and budget; the proof runs in Stage B (open obligation above). `BS37`: the quota is keyed to a one-way scoped nullifier and caps one human at `limit` spends per epoch; `NCA` pauses spending by removal from the tree. `LC07`: the paying party stays separate from the signer. `BX15`: no opening key and no reveal on overuse (`X-rln-share-slashing-on-ledger`). `LC03`, `BX03`: the pool holds fee budget, not `Entitlement`, `T1`–`T4`, or `R11` state, and is opt-in, as `S-opt-in-pool-not-bx03` reasons for value pools.
- **Auditability sacrificed (deduction).** Per-human accounting of free-path use: the public can check that each epoch's spends number at most `limit` per enrolled commitment and that no nullifier repeats, but not which human spent how much.
- **Requirement dispositions.** `R01`: additive only under the seam conditions below; `0x0C` is V2+, which `N01` does not require earlier. `R02`: unaffected. `R03`: met only under A1 and A2, of which A2's zero-knowledge part is unchecked. `R04`: chain holds the pool, registry, and verifier; network relays the opaque transaction; the wallet (UI) holds `s` and proves. `R05`: every check is public and deterministic, so consensus is never blocked by private material. `P01`: unaffected.
- **Status.** Candidate, evidence level **lead** for the post-quantum instantiation: the statement and verifier checks are reviewed in their classical sources; the post-quantum proof's size, time, and zero-knowledge property are unknown.

### C-blind-token-relayer

- **Source and version.** Architecture: `E-privacypass-arch` (Attester, Issuer, Origin, Client; the four unlinkability goals; partitioning; token caching and hoarding). Classical issuance: `E-privacypass-issuance`, excluded as `X-privacy-pass-classical-token-types`. Post-quantum blind signature: `E-lattice-zk-toolkit` (summary of the lattice blind signature of Beullens, Lyubashevsky, Nguyen, Seiler, CCS 2023) and `E-lazer-readme` (a blind-signature and an anonymous-credential implementation exist), both **lead**. Existing position: P2 (`Sponsorship Envelope`), P8 (Sponsor / Relayer role), P1 ("gated by `IPersonhoodCredentialAdapter` / relayer policies").
- **Mechanism (composition).** A relayer `R` takes the Issuer and Origin roles of Privacy Pass in its "Joint Origin and Issuer" deployment, and the personhood registry is the Attester. Per epoch, the owner proves personhood to `R` (by its registry entry, or by a scoped nullifier for context `R`, epoch `e`, P5) and obtains up to `k` blind signatures on random token values it chose, under `R`'s issuance key for that epoch. Later, through an anonymizing transport, a fresh principal sends `R` its signed transaction with one unspent token; `R` verifies the signature on the token, records the token as spent in its own list, and signs a `Sponsorship Envelope` as specified (P2). `R` publishes each epoch's issuance key in an ordinary contract, so clients can check that they all received the same key (composition from `E-privacypass-arch`, lines 1056–1103).
- **What the chain sees (deduction).** Only `sponsorAddr = R` and its signature, as for any relayer today: the fresh principal is linked to `R` and to every other principal `R` sponsors, not to its owner. No chain format or rule changes; the construction works with Era-1 envelopes as they are.
- **Source claims it rests on.** Privacy Pass's goal "Redemption context unlinkability": the Origin "cannot determine which issuance and attestation contexts each redemption corresponds to, even with the collaboration of the Issuer and Attester" (lines 353–358). Its conditions: an anonymization service may be needed, since "Failure to use an anonymization service ... can allow the set of possible Clients to be partitioned by the Client's IP address" (lines 373–375); "malicious Origins may attempt to link two redemption contexts together by using Client-specific Issuer public keys" (lines 375–377); cached tokens "help improve privacy by separating the time of token issuance from the time of token redemption" (lines 1129–1131); tokens "are not intrinsically bound to Clients", so Clients can pool them in a "hoarding attack" (lines 1137–1141).
- **Assumptions.** (A1) A post-quantum blind signature with blindness and one-more unforgeability at Category 5 exists in published form; the toolkit names one (`[12]`) and LaZer implements one, and neither the scheme's paper nor its parameters were read. (A2) Issuance and redemption reach `R` through a transport that hides the client's address (`C-stem-relay` covers only P2P relay, not a client-to-relayer request; no such transport was fetched here). (A3) The owner holds tokens for some time before redeeming, or many clients redeem in the same epoch, so timing does not link issuance to redemption.
- **Participants by lifecycle event.**

| Event | Owner / wallet | Fresh principal | Relayer `R` | Personhood registry | Validator | Observer |
| --- | --- | --- | --- | --- | --- | --- |
| Key publication | — | — | posts epoch key | — | orders the record | sees `R`'s key |
| Issuance | proves personhood to `R`; blinds `k` token values; unblinds signatures | — | checks attestation and per-human count; signs blinded values; learns the owner and `k` | answers the attestation | — | nothing, unless attestation is on chain |
| Redemption | hands one token to the fresh principal's client | signs its transaction | verifies token, records it spent, signs the envelope; learns the fresh principal, the transaction, and the request time | — | checks `R`'s envelope as for any sponsor | sees `R` sponsoring the principal |
| Double redemption | — | — | refuses: token in its spent list | — | — | nothing |
| Hoarding | owners pool tokens | — | cannot detect, beyond per-human limits at issuance | — | — | nothing |

- **Costs.** Chain: none beyond the existing envelope (deduction). Off chain: one blind-signature issuance per token and one verification per redemption; sizes and times unpublished here. The only figure read is a lead: Table 4 of `E-lattice-zk-toolkit` gives `1.22 s` prover and `0.62 s` verifier for one zero-knowledge sub-proof of the blind-signature protocol at message dimension 10, which is not the full signature cost.
- **Consistency with the named clauses.** `BS06`, `BS22`, `LC07`: uses the per-transaction envelope and its Stage A signature check unchanged. `BS37`: the Sybil cap is applied at issuance by the attestation; after issuance it is a cap on tokens, which hoarding can move between humans (source above). `BX15`: no opening key; `R` holds no means to link under A1. `LC03`, `BX03`: no ledger state changes.
- **Auditability sacrificed (deduction).** The relayer's own record of which human it paid for is replaced by a record of tokens; on chain, nothing changes from any shared relayer.
- **Requirement dispositions.** `R01`: met with no chain change; an Era-1 deployment needs no seam beyond `SC-us-relayer-path` below. `R02`: unaffected. `R03`: open on A1 (lead). `R04`: network and UI (relayer service and wallet); the chain sees an ordinary envelope. `R05`: no effect on consensus. `P01`: unaffected.
- **Status.** Candidate, evidence level **lead**: the architecture is reviewed; the post-quantum blind signature is unread.

### C-pool-funded-principal

- **Source and version.** The pool: `C-pq-shielded-pool-hash-stark` of this area, unchanged, with its sources (`E-zcash-protocol-spec`, `E-zcash-zip-2005`) and assumptions A1–A3. The relayer fee bound into a withdrawal proof: `E-tornado-withdraw`, cited for structure only (its proof is Groth16 over Pedersen hashes, classical). Fee payer of an unshield: D9 of the [Q-private-value-validity record](../Q-private-value-validity/working-record.md).
- **Mechanism (composition).** The owner shields value into the pool from any of its principals, in a fixed denomination `d`. Later, an unshield transfer names, as public inputs bound into the proof, the fresh principal `P` as recipient of `d − fee`, a relayer `R`, and `fee`, as Tornado's circuit binds `recipient`, `relayer`, `fee`, and `refund` "to make sure that tampering with recipient or fee will invalidate the snark proof" (`E-tornado-withdraw`, circuit lines 27–64). `R` submits the unshield under its own envelope and is paid `fee` in the same atomic transition, as `Tornado.sol` pays the relayer after checking `_fee <= denomination`, the nullifier, the root, and the proof (contract lines 76–99). `P` then pays its own fees from its balance, so no sponsor names `P`'s owner.
- **What links remain (deduction).** The deposit and the unshield are public, so linkage is limited by the pool's anonymity set (all unspent notes, Z8 of that record), by amount (hence a fixed `d`), and by the time between deposit and unshield. `P`'s own later transactions are linked to one another through `P`, which is the point of using one `P` per entry (`C-per-entry-principals`).
- **Assumptions.** Those of `C-pq-shielded-pool-hash-stark` (A1–A3); a pool asset in which fees can be paid. Deduction: the existing position states Era-1 fees as `QuotaAllowance` and Era-2 fees as fee solvency (P4), so the candidate pays fees only in Era 2 or where a pool asset is admitted for fees; Era-1 applicability is open. `0x0C` is V2+ (P7).
- **Participants by lifecycle event.**

| Event | Owner | Fresh principal `P` | Relayer `R` | Pool contract | Validator | Observer |
| --- | --- | --- | --- | --- | --- | --- |
| Shield | public transfer of `d` into the pool | — | optional sponsor | appends a commitment | public checks | sees the owner's principal deposit `d` |
| Unshield to `P` | proves spend authority, binds `(P, R, fee)` | receives `d − fee` | submits and pays the transaction fee; receives `fee` | inserts the nullifier; pays out | checks nullifier, root, proof; moves escrow | sees `P` funded from the pool, `R`, `fee`, timing |
| `P` acts | — | pays its own fees | — | — | ordinary fee checks | sees `P`'s transactions, not its owner |

- **Costs.** Source: none published for the post-quantum statement (see `C-pq-shielded-pool-hash-stark`). Deduction: one shield and one unshield per fresh principal; one 64-byte nullifier and one 64-byte commitment per note; proof size unknown.
- **Consistency with the named clauses.** `BS06`, `BS22`, `LC07`: `R` sponsors the unshield through an ordinary envelope; `P` later pays as any principal. `BS37`: no personhood link and no Sybil cap; the cost of a fresh principal is paid in value. `BX15`: no opening key. `LC03`, `BX03`: as `S-opt-in-pool-not-bx03`.
- **Requirement dispositions.** `R01`: additive under the seam conditions of `C-pq-shielded-pool-hash-stark` and those below. `R02`: unaffected. `R03`: under that candidate's A1–A3, of which A2 is unmeasured and A3 unsourced. `R04`: chain holds pool and verifier; network relays; the wallet proves. `R05`: public checks only. `P01`: this is a use of the hidden-value preference, and fails nothing if `P01` is left out, since the other two candidates do not need it.
- **Status.** Candidate, evidence level **lead**, as the pool it uses.

## Disposition of SC-mx-sponsor

`SC-mx-sponsor`, as [Q-metadata-exposure](../../../private-transactions-research-notebook.md#seam-conditions-handed-to-q-seam-conditions-from-q-metadata-exposure) proposed it: "Fee sponsorship and quota spending admit a sponsor that does not learn or reveal which of a party's principals it pays for, beyond the `Sponsorship Envelope` fields; no Era-1 rule makes the personhood-gated `QuotaAllowance` the only fee path for a principal." Status there: "check; no construction known".

Disposition (deduction from the three candidates): constructions are now known at composition level, each at evidence level lead, and the condition is replaced by the five conditions below, each tied to the candidate that needs it. None requires building any candidate in the first implementation; each is a format or rule property the first implementation can hold by not foreclosing it.

| ID (proposed) | Condition | Clause constrained | Layer | Status | Needed by |
| --- | --- | --- | --- | --- | --- |
| SC-us-relayer-path | A principal may be sponsored by any relayer's `Sponsorship Envelope` under that relayer's own admission policy, and no rule requires the relayer's policy, or the envelope, to identify the human or the other principals behind the sponsored principal. | P1 ("gated by `IPersonhoodCredentialAdapter` / relayer policies"), P2, P8 | chain | held: P1 already names relayer policies as a gate beside personhood; check that the first implementation's free-path rules keep it | `C-blind-token-relayer` |
| SC-us-payer-kind | Beside the signed envelope and the named-grantee allowance, the fee payer of a transaction may be a registered contract whose acceptance is a public check over the transaction (a proof verified by a registered verifier, against a nullifier set and a budget), charged to that contract; the kind is added by registration, not by a transaction-format migration. | P2 (`sponsorSig` is an `ML-DSA-87` signature of a sponsor), P3, `BS26`, `BS33` | chain | check: P2 defines the sponsor by a signature; whether `sponsorAddr` may be a contract whose acceptance is code, as an `E-erc4337` paymaster's is, is not stated | `C-nullifier-quota` |
| SC-us-stage-a-nullifier | Stage A admits a sponsorship whose solvency check is a nullifier-freshness and budget lookup, with its proof deferred to Stage B, and the mempool indexes pending nullifiers so a second transaction with the same nullifier is dropped. | P4 (`BS22`) | chain, network | check; the treatment of invalid proofs that no payer can be charged for is an open obligation | `C-nullifier-quota`; the unshield of `C-pool-funded-principal` |
| SC-us-personhood-commitment | The personhood registry admits, for each `Alive` human, a holder commitment from which scoped nullifiers are derived for a fee-quota context, and free-path quota may be granted to a scoped nullifier rather than only to `principal_id_64B`; status changes update that commitment set. | P5 (`BS37`), P1 | chain | held in part: `verifyScopedNullifier` and one-way `(context_id, action) → pq_nullifier` exist; check that free-path quota is not defined only as an allowance keyed to `principal_id_64B` | `C-nullifier-quota` |
| SC-us-refund-destination | Refunds of `StateSlotQuota` deposits and of unused sponsored fees are paid to the account that paid them (the fresh principal, the pool, or the relayer), and no rule routes them to a personhood-linked account. | `BS07`, `BS22`; [blockchain.md, 3D Vector Metering](../../../blockchain.md#economic-fee-and-sponsorship-invariants) | chain | check: the existing position states the rebate, not its destination | all three candidates |

Deduction behind `SC-us-refund-destination`: a fresh principal's first state slot needs a `StateSlotQuota` deposit (`C-per-entry-principals`, Costs), and a refund paid to an owner's other account would be a public edge of the kind `X-public-funding-edge` excludes.

The verifier slot that `C-nullifier-quota` and `C-pool-funded-principal` need is already held open: `0x0C` is named for V2+, and upgrades "may bind new cryptographic suites, precompiles, and fee parameters" (P11 of the [Q-private-value-validity record](../Q-private-value-validity/working-record.md)). No new condition is proposed for it.

## Answer

**Finding (deduction, D1).** No fee path in the existing position pays for a fresh principal without linking it: the per-transaction envelope names its sponsor, the account allowance names granter and grantee, the Era-1 free path is a quota keyed to a principal and gated by a registry entry that stores `principal_id_64B`, and public funding is a visible edge. Each is excluded as an instance above.

**Constructions (composition, each at evidence level lead).** Three post-quantum compositions let a fresh principal pay without that link, each consistent with `BS06`, `BS22`, `BS37`, and `LC07` as stated in its record, and none needing an opening key (`BX15`):

| Candidate | What pays | What links remain | When available | Weakest evidence |
| --- | --- | --- | --- | --- |
| `C-nullifier-quota` | a `QuotaPool` contract, admitted by a STARK proof of membership among personhood-enrolled holders and a per-epoch scoped nullifier (RLN and Semaphore statement shape, hashes and verifier from the existing position) | the pool, the epoch, timing; anonymity set is the enrolled members under the root used | V2+ (`0x0C`) | proof size, verification time, and zero-knowledge of the `0x0C` receipt unknown; Stage B denial of service open |
| `C-blind-token-relayer` | a relayer, through an ordinary `Sponsorship Envelope`, admitting the transaction on a post-quantum blind token issued after a personhood check (Privacy Pass architecture) | the relayer, as for any shared relayer; client address unless an anonymizing transport is used | Era 1, no chain change | the post-quantum blind signature is unread |
| `C-pool-funded-principal` | the fresh principal itself, funded by a fixed-denomination unshield from `C-pq-shielded-pool-hash-stark`, with the relayer's fee bound into the proof (Tornado structure) | deposit and unshield timing; anonymity set is the pool's unspent notes | V2+, and only where a pool asset pays fees | as `C-pq-shielded-pool-hash-stark` |

**The direct answer to the question as asked**, "pay fees or spend quota without linking it to its owner's other principals or personhood credential", is `C-nullifier-quota` for quota and `C-pool-funded-principal` for fees paid in value; `C-blind-token-relayer` meets it for relayer-paid fees under a trust assumption the other two do not need (the relayer cannot link only if the blind signature is blind, and the client hides its address). What every candidate sacrifices is per-human accounting of fee or quota use; no candidate touches `Entitlement`, `T1`–`T4`, or `R11` state.

**`SC-mx-sponsor`** is dispositioned: replaced by `SC-us-relayer-path` (held), `SC-us-payer-kind` (check), `SC-us-stage-a-nullifier` (check), `SC-us-personhood-commitment` (held in part), and `SC-us-refund-destination` (check). None requires building private entries or any candidate in the first implementation, so this question adds nothing toward `I01` being a blocker.

**Effect on `C-per-entry-principals` (deduction).** Its assumption (b), "no such construction is fetched", becomes: constructions are composed, at lead level. The overlay is not yet sufficient on evidence until one candidate reaches reviewed level.

**What the evidence does not settle.**

- The post-quantum blind signature (CCS 2023) and the LaZer anonymous credential: unread, host refused.
- The size, verification time, and zero-knowledge property of a Category-5 STARK for the nullifier-quota statement over `cSHAKE256-512`: unpublished and unmeasured.
- Denial of service at Stage B from fresh principals submitting invalid proofs that no payer can be charged for: no fetched source gives a mitigation that fits `BS22`.
- Whether Era-1 fees can be paid in a pool asset, which decides whether `C-pool-funded-principal` is available before Era 2.
- An anonymizing transport for client-to-relayer requests in `C-blind-token-relayer`: none fetched.

**Owner decision.** None is needed to answer the question or for `I01`. Which candidate a private-entry profile composes is the profile choice `Q-metadata-exposure` already carries to the owner.

## Proposed Entries

### Settled reasoning

| ID | Conclusion | Limit and reopening condition |
| --- | --- | --- |
| S-named-payer-links | Every fee path the existing position specifies (`Sponsorship Envelope`, `BS06` allowance, Era-1 personhood-gated `QuotaAllowance`, public funding) names its payer, its grantee, or a principal-keyed registry entry, so a fresh principal paid through any of them is linked on chain; unlinkable sponsorship needs a payer whose admission does not identify the owner. D1, from P1–P5 and `E-erc4337` (Paymaster definition). | Holds for the existing position as read on 2026-12-14. Reopens if it adds a payer kind that names no grantee. |
| S-ledger-quota-by-nullifier | On a ledger with a global nullifier set, a per-human, per-epoch quota is enforced by rejecting a repeated scoped nullifier; RLN's share-reveal slashing is not needed and would unmask every past and future spend of the holder. From `E-rln-v1-spec` (lines 167–171, 205–210, 407), `E-semaphore-v4`, `E-tornado-withdraw`, P6, P10. | Reopens only for a quota enforced where no global nullifier set exists. |
| S-sponsorship-sacrifice | Unlinkable sponsorship, in every candidate found, gives up per-human accounting of fee or quota use and touches no `Entitlement`, `T1`–`T4`, or `R11` state, so it does not conflict with `LC03` or `BX03`. Deduction from the three candidate records. | Reopens for a candidate that hides entitlement state. |

### Exclusions

| ID | Method or assumption | Disposition and reason | Reopen only if |
| --- | --- | --- | --- |
| X-named-sponsor-of-owner | A `Sponsorship Envelope` from the owner's other principal, or from a sponsor that admits by identifying the owner. | Links the fresh principal on chain through `sponsorAddr` (P2, D1). | The sponsor's admission does not identify the owner. |
| X-feegrant-from-owner | A `BS06` allowance from the owner's principal to the fresh principal. | The grant names both principals (P3). | An allowance kind names no grantee. |
| X-principal-keyed-personhood-quota | The Era-1 free-path `QuotaAllowance` keyed to a principal and gated by a registry entry storing `principal_id_64B`, used for a fresh principal. | Links the fresh principal to the personhood entry or to the owner's principal (P1, P5). | Quota is granted to a scoped nullifier. |
| X-public-funding-edge | A public transfer from the owner to the fresh principal. | Public edge between the two. | Funding leaves a pool that hides the depositor. |
| X-group-signature-sponsorship | Lattice group signatures (`E-lnp22` §6.4, `[LNPS21]`) as the fee authorization. | The Opener can trace every signature, a linkability escrow `BX15` excludes; security level 111, below Category 5 (`R03`); no per-human epoch cap without the Opener. | A variant with no opening capability and a scoped one-way tag at Category 5, or the owner changes `BX15`. |
| X-privacy-pass-classical-token-types | Privacy Pass token types `0x0001` VOPRF(P-384) and `0x0002` Blind RSA-2048 (`E-privacypass-issuance`). | Classical; fails `R03` and concept `O01`. | A post-quantum token type with a fetched construction. |
| X-rln-semaphore-as-specified | RLN and Semaphore as specified: Groth16 over Poseidon on BN254; Baby Jubjub EdDSA identity. | Fails `R03` (pairing-based proof, `P16`; classical curve). | Never as specified; the statement shape is carried by `C-nullifier-quota`. |
| X-rln-share-slashing-on-ledger | RLN Shamir-share slashing as the quota enforcement on `Chain_PQ`. | Reveals the holder's secret and so links all its spends (P10), against `BX15`; unnecessary with a global nullifier set. | A quota enforced where no global nullifier set exists, with a penalty consistent with `BX15`. |

### Candidates

`C-nullifier-quota`, `C-blind-token-relayer`, `C-pool-funded-principal`, as recorded above, each at evidence level lead.

### Evidence

`E-rln-v1-spec`, `E-circom-rln-v2`, `E-semaphore-v4`, `E-tornado-withdraw`, `E-erc4337`, `E-privacypass-arch`, `E-privacypass-issuance` (reviewed, at the passages and limits in Sources Fetched); `E-lazer-readme`, `E-lattice-zk-toolkit` (lead); passages added to the existing `E-lnp22` (group signature, lines 493–600, 5954–5960, 6150–6189).

### Seam conditions

`SC-us-relayer-path`, `SC-us-payer-kind`, `SC-us-stage-a-nullifier`, `SC-us-personhood-commitment`, `SC-us-refund-destination`, replacing `SC-mx-sponsor`, for `Q-seam-conditions`.

### Questions proposed for the research queue

| ID | Question | Required output and completion condition | Step it bridges |
| --- | --- | --- | --- |
| Q-pq-blind-token | Does a published post-quantum blind signature (Beullens–Lyubashevsky–Nguyen–Seiler, CCS 2023, or the LaZer anonymous credential) meet Category 5 with blindness and one-more unforgeability proved in the QROM, and at what issuance and verification cost? | The papers fetched and examined; parameters, sizes, and proofs dispositioned; complete when `C-blind-token-relayer` is reviewed or excluded. Blocked until the ePrint host is reachable. | Step 3 |
| Q-nullifier-quota-proof | Is the `0x0C` receipt zero-knowledge, and what are the proof size and verification time of the nullifier-quota statement at Category 5 over `cSHAKE256-512`, or over a lattice proof (`LNP22`) instead? | A source or a measurement for each; complete when `C-nullifier-quota` is reviewed or excluded. | Step 3 |
| Q-anonymous-payer-dos | How does Stage A bound verification work for transactions whose payer is a proof rather than a funded account, when an invalid proof leaves no one to charge? | A mechanism from fetched sources consistent with `BS22`, or an exclusion of each instance; complete when `SC-us-stage-a-nullifier` is held or dropped. May be merged into `Q-seam-conditions`. | Steps 1 and 3 |

## Report Items

- **Handoffs.** To `Q-seam-conditions`: the five `SC-us-*` conditions in place of `SC-mx-sponsor`. To the `C-per-entry-principals` record at integration: assumption (b) now cites the three candidates at lead level; its cases "sponsor reused", "Era-1 free-path quota", and "one-time funded account" now have exclusion entries.
- **Requirements read.** `R01`–`R05`, `N01`, `P01`, `I01` of the requirements file; every candidate is dispositioned against `R01`–`R05` and `P01`.
- **New captures** in `docs/research/blockchain/papers/`: `vac-rfc-32-rln-v1.md`, `circom-rln-rln.circom`, `semaphore-semaphore.circom`, `semaphore-Semaphore.sol`, `tornado-core-withdraw.circom`, `tornado-core-Tornado.sol`, `erc-4337.md`, `draft-ietf-privacypass-architecture-latest.md`, `draft-ietf-privacypass-protocol-latest.md`, `lazer-README.md`.
- **Line lengths outside this record.** Lines over 1000 characters exist in the external group `docs/research/cryptography/` (`PQ Rederivation Full Report.md` lines 3545, 3670, 3707; `PQ Rederivation Summary Conclusion.md` lines 91, 216, 253; `cryptography-critical-path.md` line 7; `cryptography-research-notebook.md` lines 65, 265). That group is read only; recomposing those lines is proposed for the project that owns it. None of them was needed here.
