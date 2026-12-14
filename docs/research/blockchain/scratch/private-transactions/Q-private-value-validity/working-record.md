# Q-private-value-validity — Working Record

## Question and Scope

**Question (research queue, [notebook](../../../private-transactions-research-notebook.md#research-queue)):** Can a transaction that moves on-chain value with hidden amounts or parties be validated by public checks over post-quantum proofs, consistently with `LC03`, `BS09`, `BX03`, and the public `T1`–`T4` locks?

**Required output:** at least one candidate from fetched primary sources, with its statement, proof system, verifier (such as `0x0C` or `LNP22`), sizes and verification cost as published, and each requirement's disposition; or an exclusion of each instance examined with the condition that reopens it; complete when the seam conditions it needs are handed to `Q-seam-conditions`.

**Step bridged:** step 2, Public acceptance without disclosure, the part "Missing for transactions that move on-chain value with hidden amounts or parties".

**Owner decision not assumed.** The owner has not decided whether "private transactions" include moving value with hidden amounts or parties (step 2, "Owner decision needed"). This record answers only the technical question: whether such a transaction can be validated publicly, post-quantum, inside the existing position's invariants, and what the first implementation would have to hold open for it. Nothing here proposes that hidden-value transfers be in scope.

**Reopening check.** The notebook's Settled Reasoning and Exclusion ledger are empty. The existing position excludes one instance, `BX03` (Monero-model mandatory RingCT / opaque UTXO state as `Chain_PQ`'s canonical state machine), with the reopen condition "Never for canonical entitlement state". This record does not reopen `BX03`. It examines different constructions, named before the work: (a) an opt-in shielded value pool held as one contract's state beside the public ledger, in the note, commitment-tree, and nullifier pattern of the Zcash protocol, with post-quantum substitutions; (b) a lattice confidential-transaction system in the MatRiCT model as given by SMILE. Each is checked against `BX03`'s stated reason, not only its name.

**Requirements read:** `R01`–`R04`, `N01`, `I01` of [private-transactions-requirements.md](../../../private-transactions-requirements.md).

## Existing Position the Answer Must Respect

Read from the specs as they stand; each is cited by its own name and identifier.

| Ref | Clause | What it fixes for this question |
| --- | --- | --- |
| P1 | [blockchain.md, State and Execution Invariants](../../../blockchain.md#state-and-execution-invariants), "Publicly Auditable Scarcity State vs. Overlay Consumption Privacy" (`LC03`, `BS09`, `BS36`, `BX03`) | "Canonical Layer-1 `Entitlement` ownership, `T1`–`T4` payment locks, and `R11` parameter-set registries remain publicly auditable so deterministic contract verification and zero-gas `evaluateAuthorizationBatch` quorum reads succeed without interactive secrets". The auditable list is exactly these three. |
| P2 | [blockchain-research-notebook.md](../../../blockchain-research-notebook.md), `BX03` | Excluded: "Base-layer mandatory RingCT / opaque UTXO state (`Monero` model) as `Chain_PQ`'s canonical state machine", because it "precludes deterministic public contract state (`T1`–`T4` payment locks, `R11` parameter-set sidecar checks, and `evaluateAuthorizationBatch` quorum views". Reopen: "Never for canonical entitlement state". |
| P3 | blockchain-research-notebook.md, `BS09` | Consumption privacy for private V2 catalogs belongs at the application/overlay layer "rather than opaque RingCT base-ledger state". `BS09` speaks of catalog consumption privacy; it does not address fungible value transfer. |
| P4 | blockchain.md, Consensus and Ordering Invariants, "Consensus Orders Scarcity and Never Holds Secrets" | Validators never hold decryption material, so every acceptance check runs over public fields and proofs. |
| P5 | blockchain.md, "Signature-Byte Independence of Transaction and Replay Identifiers" (`X33`) | `txid`, idempotency keys, and replay nullifiers are computed over canonical unsigned fields and explicit nonces, never over signature bytes. |
| P6 | blockchain.md, Execution Environment, `0x0C` `pqStarkVerify` | "V2+ Category-5 hash-based FRI-STARK receipt verifier (`RISC Zero` / `Plonky3` over `cSHAKE256-512`, excluding classical `Groth16` wrappers `P16`)". Reference gas `~250k–500k` (blockchain-research-notebook.md, `Q15` pre-calibration, item 2), a calibration target, not a measurement. |
| P7 | blockchain.md, `0x0A` `ctMlweDeliverVerify`; [cryptography.md, Delivery Proof](../../../cryptography.md#delivery-proof-delivery-proof-adapter) | `0x0A` is a native verifier for the one `LNP22` (`E77`) delivery relation over `E_n`, not a general `LNP22` statement verifier. |
| P8 | blockchain.md, Bearer `Entitlement`, "Paginated Zero-Lock Authorization Views…" (`BS36`) | The existing position already admits PQ-ZK proofs over `CT-JMT-512` leaves "without revealing `tokenId` or `owner_64B`" through `0x0C`/`LNP22`, as an overlay read, not as hidden canonical state. |
| P9 | blockchain.md, Economic invariants, `LC07` | The fee-paying principal is separable from the authorizing signer (Sponsorship Envelopes, `QuotaAllowance`s); Era-1 `T2`–`T4` locks denominate in a publisher-named `(payment_asset_id: bytes64, price)` settled through `payment/contract_asset` token contracts or external escrows. |
| P10 | blockchain.md, Transaction Format: Stage A ingress, Segregated Witness Envelope (`BS08`, `BS22`, `BS23`) | Stage A checks size, nonce freshness, fee solvency, and `0x03` sender/sponsor signature; Stage B runs `0x09`/`0x0A`. `(UnsignedIntent, E_n)` commit under `tx_envelope_root_64B` (permanent), `(Signatures, π)` under `witness_root_64B` (prunable after `HARD`). |
| P11 | blockchain.md, Architectural and Governance Invariants (`BS26`) and Disabled Precompile Slots | Upgrades and `AdapterRegistry` additions "may bind new cryptographic suites, precompiles, and fee parameters"; unallocated precompile addresses (such as `0x0F`) are disabled from genesis. |
| P12 | blockchain.md, 3D Vector Metering (`BS07`, `BS22`, `BS38`, `Q15`) | Reference caps `[30M/60M gas, 2 MiB/8 MiB witness, 512 KiB/1.5 MiB archive]` per block; `txMaxSize ≥ 1.5 MiB`; refundable `StateSlotQuota` deposits; constants gated on `Q15`. |
| P13 | blockchain.md, State Model, Two-Phase Multi-Core Block Execution (`BS05`) | `Block-STM` with a per-writable-contract `24M` gas hotspot cap. |

## Sources Examined

### Fetched and captured

| Proposed ID | Exact identity and version | Captured text | Passages examined | Level |
| --- | --- | --- | --- | --- |
| E-zcash-protocol-spec | Zcash Protocol Specification, LaTeX source `protocol/protocol.tex` of `github.com/zcash/zips` at commit `a8afa34a097f104e7c094c1ec1c5f270b02ee8ab` (fetched 2026-12-14; the source's own version macro reads "Version unavailable (check protocol.ver)", and `protocol.ver` is absent at that commit) | [zcash-protocol-spec-a8afa34.tex](../../../papers/zcash-protocol-spec-a8afa34.tex) | §3.1 High-level Overview (source lines 3247–3380); Note Commitment Trees and Nullifier Sets (4388–4460); Sprout notes (around 3761–3785); Chain Value Pool Balances (7839–7900); JoinSplit Statement (Sprout) (7996–8080); concrete PRFs (10484–10530), Sprout note commitments (11401–11420), Sprout key agreement (10781–10800); JoinSplit signing key and `hSig` (4978, 6175, 6505–6560) | **reviewed** for the mechanism (statement conditions, public checks, pool balance rule); its security proofs were not examined |
| E-zcash-zip-2005 | ZIP 2005 "Ironwood Quantum Recoverability", Status: Final, Created 2025-03-31, `zips/zip-2005.md` of `github.com/zcash/zips` at commit `a8afa34a097f104e7c094c1ec1c5f270b02ee8ab` | [zcash-zip-2005-a8afa34.md](../../../papers/zcash-zip-2005-a8afa34.md) | Abstract, Motivation, Requirements, Non-requirements, High-level summary (lines 80–236); Proposed Recovery Statement and Cost (1009–1150); Adaptation to the quantum setting and QROM lift (1877–1981); Attacks addressed by the Recovery Protocol (2100–2125) | **reviewed** for its stated claims and the stated QROM argument structure; the classical-ROM proofs it lifts (lines 1151–1876) were not checked |
| E-smile-lns21 | Lyubashevsky, Nguyen, Seiler, "SMILE: Set Membership from Ideal Lattices with Applications to Ring Signatures and Confidential Transactions", full version of the CRYPTO 2021 paper (ePrint 2021/564), already captured before this run | [vertopal.com_2021-564.latex](../../../papers/vertopal.com_2021-564.latex) | Abstract and §1 (lines 68–170); §1.6 Application to Confidential Transactions (1145–1340); Fig. 4 (1440–1470); payment-system section and concrete sizes (7210–7235, 7740–7760, 7865–7890) | **reviewed** for the model, the three correctness constraints, and the published sizes; its proofs were not checked |
| E-lnp22 | Lyubashevsky, Nguyen, Plançon, "Lattice-Based Zero-Knowledge Proofs and Applications: Shorter, Simpler, and More General" (ePrint 2022/284), already captured | [2022-284.txt](../../../papers/2022-284.txt) | §1.1 footnote 4 (lines 85–100) and bibliography entries LNS21b, EZS+19, ESZ21 (6462–6506) | **reviewed** for one claim only: `LNP22` builds verifiable encryption and group signatures, and names anonymous transactions as a prior application area of the framework; it constructs no transaction system |
| E-risc0-readme | `README.md` of `github.com/risc0/risc0` at commit `6b4b78dca096e7689b38faebec56f19c48afdf29` (fetched 2026-12-14) | [risc0-README-6b4b78d.md](../../../papers/risc0-README-6b4b78d.md) | "Security" section (lines 65–75) | **reviewed** for the stated default stack and security level only |

### Not fetchable here

The network allowlist refused `eprint.iacr.org`, `arxiv.org`, and `zips.z.cash` (proxy HTTP 403). These primary texts were therefore not read, and nothing below rests on them:

- Ben-Sasson et al., "Zerocash: Decentralized Anonymous Payments from Bitcoin" (IEEE S&P 2014; ePrint 2014/349). The Zcash specification cites it as `BCGGMTV2014` §4.2 for the NP statement Sprout implements; the security definitions of a decentralized anonymous payment scheme (ledger indistinguishability, transaction non-malleability, balance) were not read.
- Esgin, Zhao, Steinfeld, Liu, Liu, "MatRiCT: Efficient, Scalable and Post-Quantum Blockchain Confidential Transactions Protocol" (CCS 2019), and Esgin, Steinfeld, Zhao, "MatRiCT+" (IEEE S&P 2022). Known here only through SMILE's and `LNP22`'s citations; their sizes as quoted by SMILE are SMILE's claims.
- The `Post-Quantum Zcash` (ZconVI) presentation and Unruh's collapsing papers, cited by ZIP 2005.
- Any primary text on the key privacy (anonymity under chosen-ciphertext attack) of `ML-KEM-1024`. `FIPS 203` itself was not fetched in this run.

## What the Sources Claim

Claims only; deductions follow in the next section.

### E-zcash-protocol-spec

- **Z1 (pools).** "All value in Zcash belongs to some chain value pool." Transparent value moves as in Bitcoin; value in a shielded pool is carried by notes, each with a note commitment. Value "transferred between chain value pools, either transparent or shielded … always reveals the amount transferred" (§3.1).
- **Z2 (public checks).** In each shielded transfer "the nullifiers of the input notes are revealed (preventing them from being spent again) and the commitments of the output notes are revealed"; proofs and signatures establish the per-input and per-output conditions; "Outside the zkSNARK, it is checked that the nullifiers for the input notes had not already been revealed" (§3.1). Nullifiers "MUST NOT repeat either within a transaction, or across transactions" (Nullifier Sets). The note commitment tree is append-only and "it is not the job of this tree to protect against double-spending" (Note Commitment Trees).
- **Z3 (balance, Sprout).** "For Sprout, the JoinSplit statement also includes an explicit balance check." The statement's public input is `(rt, nf_old[], cm_new[], vpub_old, vpub_new, hSig, h[])`; its conditions are Merkle path validity, Merkle path enforcement for nonzero inputs, Balance `vpub_old + Σ v_old = vpub_new + Σ v_new`, Nullifier integrity `nf = PRF^nf_{a_sk}(ρ)`, Spend authority `a_pk = PRF^addr_{a_sk}(0)`, Non-malleability `h_i = PRF^pk_{a_sk}(i, hSig)`, Uniqueness of `ρ_new`, and Note commitment integrity (JoinSplit Statement (Sprout)).
- **Z4 (balance, Sapling and Orchard).** "For Sapling and Orchard, the value commitments corresponding to the inputs and outputs are checked to balance (together with any net transparent input or output) outside the zkSNARK" (§3.1).
- **Z5 (pool balance rule).** For every pool, "If the … chain value pool balance would become negative in the block chain created as a result of accepting a block, then all nodes MUST reject the block as invalid" (Chain Value Pool Balances).
- **Z6 (primitives of Sprout).** Sprout's PRFs `PRF^addr`, `PRF^nf`, `PRF^pk`, `PRF^ρ` are all instantiated with `SHA256Compress`; a Sprout note commitment hashes `(a_pk, v, ρ, rcm)` with SHA-256; Sprout key agreement is Curve25519; Sprout proofs are `BCTV14` and later `Groth16` (concrete sections and the transaction encoding table). "Sending a transaction containing JoinSplit descriptions involves first generating a new JoinSplitSig key pair"; `hSig := hSigCRH(randomSeed, nf_old, joinSplitPubKey)`; `JoinSplitSig` "is instantiated by" Ed25519 (source lines 4978, 6175, 6513–6555).
- **Z7 (recipient delivery and viewing).** A shielded payment address carries a transmission key for a "key-private" asymmetric encryption scheme, used "to communicate encrypted output notes on the block chain to their intended recipient", who scans the chain with the receiving key; for Sapling and Orchard a full viewing key recognizes incoming and outgoing notes without spending authority (§3.1).
- **Z8 (privacy claim and its limit).** The spender proves only that some commitment had been revealed, so a note's traceability set "includes all previous notes that the adversary does not control or know to have been spent"; the claim is made "only for fully shielded transactions" and does not exclude inference from "the number of inputs and outputs, or metadata-based heuristics such as timing" (§3.1 and its footnote).

### E-zcash-zip-2005

- **W1.** "The existing Zcash shielded protocols are dependent on the hardness of finding discrete logarithms; an adversary who can do so (via quantum computers or otherwise) would be able to steal or forge funds."
- **W2.** "the note commitment algorithms used by the Sapling and Orchard shielded protocols are not post-quantum binding. This means that even if the proof system were upgraded to one that is believed to be secure against quantum computers, and even if the note commitment tree were to be reconstructed … to use a suitable hash function, it would still be possible for a quantum or discrete-logarithm-breaking adversary to forge and spend notes that are not actually in the commitment tree — thus breaking the Balance property."
- **W3.** The remedy derives the commitment randomness from all note fields through a PRF, so that the commitment scheme is argued post-quantum binding "as long as the new derivation of rcm is checked in the Recovery Protocol"; the Recovery Statement pins keys "via PRF^expand (modelled as collapsing), not via discrete-logarithm hardness", and its security analysis begins "Suppose that the proof system has been replaced by one that is post-quantum knowledge-sound".
- **W4.** Collapsing is "the natural quantum analog" of collision resistance for these reductions; the reductions are straight-line with no adaptive reprogramming, giving a QROM bound `O(q^3/N)` for collisions.
- **W5.** Non-requirements: "It is not required to address discrete-logarithm-breaking or quantum attacks on privacy with this proposal"; "It is not required for spends using the Recovery Protocol to be as efficient as spends using the Orchard or Sapling protocols". The Recovery Statement's expensive parts are "the 7 BLAKE2b compressions" plus two Pallas scalar multiplications and a Merkle path; no proof size or verification time is given.
- **W6.** Abstract: the change "does not by itself make the protocol secure against quantum adversaries".

### E-smile-lns21

- **M1 (model).** State "managed by the blockchain, and … outside the scope of this work" is a set of accounts `act = (pk, cn)` (public key, BDLOP commitment to the amount) and a set of serial numbers. Three correctness constraints: the spender knows the secret keys of the `M` input accounts; input amounts sum to output amounts; no input account was spent before (§1.6).
- **M2 (secrecy and anonymity).** Nothing about amounts is revealed except balance; the spender hides each input among `N` accounts it chooses, and "How the spender chooses the N − 1 other accounts is a policy issue that is outside the scope of this work" (§1.6).
- **M3 (sizes).** Two inputs, two outputs, anonymity set 1024: proof "26.49 Kilobytes"; `M = 100` inputs: "344.26 KB"; Fig. 4 gives 100 / 180 / 262 / 345 KB for `M` = 25 / 50 / 75 / 100 at `N = 1024`, against 370 / 610 / 900 / 1170 KB for MatRiCT at `N = 100`. "A public key pk has size 3.28 Kilobytes, and a coin has size 3.78 KB", output coins not counted in proof size. Ring signatures at "approximately 128-bit security level".
- **M4.** No implementation, prover time, or verification time is published in the captured text.

### E-lnp22

- **L1.** The earlier framework "was most appropriate for … protocols related to anonymous transactions (e.g. [EZS+19, LNS21b, ESZ21])"; `LNP22` instantiates a verifiable encryption scheme and a group signature, not a transaction system.

### E-risc0-readme

- **R0.** RISC Zero "implements a three-layer recursive proof system, based on the well-studied zk-STARK protocol and Groth16 protocol"; "With default parameters, this system achieves perfect zero-knowledgeness and 98 bits of conjectured security."

## Deductions

Each deduction names the claims and clauses it rests on. These are this area's reasoning, not the sources' claims.

- **D1 (validity decomposes into public checks over a proof).** From Z2, Z3, M1: hidden-value validity has five obligations: spend authority, membership of each input in the set of created value, no double spend, balance (no inflation), and value range. In both sources, all but double-spend prevention are proven in zero knowledge against public inputs, and double-spend prevention is a public set check on a revealed nullifier or serial number. A validator therefore needs only public data: the anchor root, the nullifiers, the output commitments, the public value-in and value-out, the proof, and the authorization signature. This is compatible with P4: no validator holds or receives a secret.
- **D2 (balance must be inside the proof or over post-quantum homomorphic commitments).** From Z4, W1, W2: the Sapling and Orchard balance check runs outside the proof over discrete-logarithm value commitments, which a quantum adversary breaks, inflating value. A post-quantum construction must either prove balance inside the statement (Sprout's form, Z3) or check it over commitments whose binding is post-quantum (SMILE's BDLOP commitments, M1).
- **D3 (what makes the hash pattern post-quantum).** From Z6, W2, W3, W4: Sprout's statement uses only PRFs and hash commitments, so its conditions are hash relations. W3 states the premise under which such a statement is post-quantum: commitments binding under a collapsing hash, and a post-quantum knowledge-sound proof system. Sprout as specified meets neither on its proof (`BCTV14`/`Groth16` are pairing-based) nor on its delivery (Curve25519, Z6). The relation is reusable; the instantiation is not.
- **D4 (the existing verifier set has a fit, but only by parameter).** From P6 and R0: `0x0C` is defined as a hash-based FRI-STARK verifier with `Groth16` wrappers excluded. RISC Zero's default stack ends in `Groth16` and states 98 bits of conjectured security. So the `0x0C` the existing position names is not RISC Zero's default; it is a STARK-only receipt at Category-5 parameters, which the existing position asserts and has not measured (P6, `Q15`). A hidden-value statement verified by `0x0C` inherits exactly that gap.
- **D5 (`0x0A` does not verify a transfer statement).** From P7: `0x0A` verifies one fixed delivery relation. A SMILE-style or other `LNP22`-family transfer proof needs its own verifier, admitted as a new precompile or registry-bound verifier (P11). No such verifier is specified.
- **D6 (consistency with `LC03` and `BX03`).** From P1, P2: the auditable list is `Entitlement` ownership, `T1`–`T4` locks, and `R11` registries; `BX03` excludes hidden value as the *mandatory canonical* state machine because it would preclude those three. A shielded value pool held as one contract's state, opt-in, beside public token balances, leaves all three public and leaves every other contract's state public. Its own state (commitment tree root, nullifier set, pool balance) is public data; only the openings are secret. So the pool is not the instance `BX03` excludes, and it does not touch what `LC03` lists. This is a reading of the clauses' text and stated reasons; whether a pool of hidden value is wanted at all is the owner decision this record does not assume.
- **D7 (the lock boundary reveals the amount).** From Z1, P1, P9: a `T2` lock is denominated in a public `(payment_asset_id, price)` and the lock is publicly auditable. Paying a lock from a pool is a pool-to-public crossing, which by Z1's rule reveals the amount; the amount equals the public price anyway. What can stay hidden is which note funded the payment and where the change went. The buyer identity in the lock and delivery transcript stays public ([cryptography.md, Delivery Proof](../../../cryptography.md#delivery-proof-delivery-proof-adapter), transcript fields); hiding the buyer at the lock is `BS36`'s ephemeral-principal direction, not this question's. Hidden amounts or hidden parties *inside* a lock or an `Entitlement` record contradict `LC03` and are not a candidate here.
- **D8 (a pool balance turnstile bounds a soundness failure).** From Z5: a public per-pool balance that may never go negative confines any forged value to what the pool holds. Applied here, a pool contract that escrows a payment asset's public balance can lose at most that escrow if its proof system or commitments are broken; no other contract's balance is affected. This is the property that lets a proof system with unmeasured parameters (D4) be admitted without putting the public ledger's value at risk beyond the pool.
- **D9 (authorization without a public sender).** From Z3 (Non-malleability binds `hSig`, which in Sprout derives from a per-transaction signing key) and P5, P9: a transfer with a hidden sender can still be signed by a fresh one-time `ML-DSA-87` key whose public key is a public input bound into the statement, and its fee paid by a sponsor (P9) or as a public value-out of the pool. The replay identifier is the nullifier, derived from a secret, never from signature bytes, so P5 holds. Stage A's "nonce freshness" (P10) has no sender nonce to check for such a transaction unless the one-time key is treated as a principal with nonce zero.
- **D10 (where the bytes go).** From P10, P12, Z7: the proof is needed only to validate and can commit under `witness_root_64B` and be pruned after `HARD`, like `π`; the output note ciphertexts must stay retrievable for recipients, like `E_n`, and commit under `tx_envelope_root_64B` with `archive_bytes` metering. The nullifier set grows without bound and its entries can never be deleted (Z2), so its slots cannot earn a `StateSlotQuota` deletion rebate (P12). Every shielded transfer writes the same pool contract's tree and nullifier set, so P13's per-contract hotspot cap bounds shielded throughput per pool.
- **D11 (what a non-entitled observer still learns).** From Z1, Z8: crossing amounts, the number of inputs and outputs, timing, and the fee payer stay visible. That exposure belongs to `Q-metadata-exposure` and is handed there.

## Candidates

Both are proposed compositions: the sources supply the mechanism, and the substitutions that make each post-quantum and fit the existing position are this record's, named as such.

### C-pq-shielded-pool-hash-stark

- **Source and version.** Mechanism: E-zcash-protocol-spec (Sprout JoinSplit statement, nullifier sets, note commitment trees, chain value pool balances) at commit `a8afa34`. Post-quantum premise: E-zcash-zip-2005 (W2–W4). Verifier: the existing position's `0x0C` (P6). Default-stack limit: E-risc0-readme (R0).
- **Mechanism (composition).** One `ShieldedPool` contract per payment asset (or one pool carrying `payment_asset_id` in each note), holding public state: an append-only commitment tree with its recent roots, a nullifier set, and the escrowed public balance of the asset. A transfer carries public inputs `(anchor, nf_in[], cm_out[], v_pub_in, v_pub_out, asset_id, auth_pk_one_time)`, a STARK proof of the Sprout conditions (Z3) restated over `cSHAKE256-512` / `KMAC256` PRFs and 64-byte commitments (`LC04`, `S41`, `S45`), with Non-malleability binding `auth_pk_one_time` in place of `joinSplitPubKey`, output note ciphertexts, and an `ML-DSA-87` signature by the one-time key over the unsigned fields. Commitment randomness is derived from all note fields as W3 prescribes, so binding rests on the hash alone.
- **Validator checks (all public).** `0x03` on the one-time signature; `anchor` is a recorded root; each `nf_in` absent from the set and distinct within the transaction; `0x0C` accepts the proof over the public inputs; then insert `nf_in`, append `cm_out`, move `v_pub_in` from the depositor's public balance into escrow and `v_pub_out` from escrow to the named public recipient; reject if escrow would go negative (Z5 applied per D8).
- **Assumptions.** (A1) The hash used for commitments and PRFs is collapsing and its PRF use is sound in the QROM (W3, W4; Unruh's papers not read). (A2) The `0x0C` STARK is knowledge-sound against quantum provers at the existing position's Category-5 parameters, as a STARK-only receipt without `Groth16` (P6; R0 shows the default stack is neither). (A3) The note encryption is key-private (Z7 requires it) when built from `ML-KEM-1024` plus the payload cipher; no fetched source establishes the key privacy of `ML-KEM-1024`.
- **Participants by lifecycle event.**

| Event | Sender | Recipient | Validator | Archive / quorum RPC operator | Sponsor / relayer | Observer |
| --- | --- | --- | --- | --- | --- | --- |
| Shield (deposit) | public principal; signs a public transfer of `v_pub_in` into the pool and posts `cm_out` with ciphertext | receives a note ciphertext it can trial-decrypt | runs the public checks; amount and depositor public | stores commitment, ciphertext, and the public deposit | optional fee payer | sees depositor, amount, one new commitment |
| Shielded transfer | holds note openings and spending key; proves; signs with a one-time key | trial-decrypts output ciphertexts with its receiving key | checks nullifiers, anchor, proof, signature; holds no secret | stores nullifiers, commitments, ciphertexts; serves tree paths and roots | pays the fee publicly or fee is a public `v_pub_out` | sees counts of inputs and outputs, sizes, timing, fee, the pool touched |
| Unshield, including payment of a `T2` lock | proves as above with `v_pub_out = price` to the lock in the same transaction | the lock's public payee | as above, then the lock's public checks | as above plus the lock's public record | as above | sees the amount (equal to the public price), the lock, and the buyer identity the lock records (D7) |
| Proof pruning after `HARD` | — | — | drops proof bytes with `π` (D10) | archive keeps ciphertexts and commitments | — | — |

- **Costs, as published.** None published for this statement. E-zcash-zip-2005 gives a constraint count for a different, hash-heavier statement (W5) and no size or time. The existing position gives `0x0C` `~250k–500k` gas as a calibration target (P6), not a measurement. Per transfer, the data carried is known in form: one 64-byte nullifier per input, one 64-byte commitment per output, and one ciphertext per output; the proof size is unknown.
- **Cases examined.** (i) Fully shielded transfer between holders; (ii) shield and unshield; (iii) payment of a `T2` lock from the pool (D7); (iv) soundness break of the proof system or hash (D8: loss bounded by the pool's escrow); (v) double spend attempt (rejected by the public nullifier check, Z2); (vi) replay (the nullifier is the replay identifier, D9, P5); (vii) hidden fee payer (not available; the fee payer is public, D9).
- **Requirement dispositions.** `R01`: additive only if the seam conditions below hold; `0x0C` is itself V2+ (P6), so the candidate cannot be built in the first implementation, which `N01` does not ask for. `R02`: the recipient reads its notes with its receiving key, and a viewing-key holder can read them without spending authority (Z7); whether a viewing key is the view entitlement `R02` means is `Q-view-entitlement-form`'s. `R03`: met only under A1–A3, of which A2 is unmeasured and A3 is unsourced. `R04`: chain holds the pool contract, the verifier, and the public state; network relays the opaque transaction; UI holds scanning, trial decryption, and proving in the wallet.
- **Status.** Candidate, evidence level **lead** for the construction as composed: the mechanism is reviewed, but no source has checked this statement under a STARK at the target parameters, and its proof size and verification time are unknown.

### C-lattice-ct-smile

- **Source and version.** E-smile-lns21 (full version of the CRYPTO 2021 paper), in the MatRiCT model (MatRiCT not read, see Sources).
- **Mechanism (source).** Accounts `(pk, cn)` with `cn` a BDLOP commitment to the amount; a transaction proves knowledge of input secret keys, hides each input among `N` accounts, reveals one serial number per input, and proves input and output amounts balance (M1, M2).
- **Mechanism (composition).** The accounts and serial-number set held as one contract's state, the proof checked by a dedicated lattice verifier admitted through `AdapterRegistry` or a governed precompile (D5, P11), with the same lock boundary (D7) and per-contract escrow turnstile (D8) as the first candidate.
- **Assumptions.** Module-SIS and Module-LWE hardness at the paper's parameters; Fiat–Shamir in the QROM for this multi-round protocol (not examined here; the area's existing `E84` argument covers `LNP22`'s delivery proof, not this protocol); the spender's choice of the `N − 1` decoys is outside the paper (M2).
- **Participants by lifecycle event.** As in the first candidate, with two differences: the sender's anonymity set is the `N` accounts it selects, not every unspent note (M2 against Z8); and each output adds a `3.28 KB` public key and a `3.78 KB` coin to contract state (M3), against 64 bytes per commitment in the first candidate.
- **Costs, as published.** Proof `26.49 KB` for two inputs, two outputs, `N = 1024`; `344.26 KB` for 100 inputs (M3); both fit `txMaxSize ≥ 1.5 MiB` and the `2 MiB` witness target per block (P12) by arithmetic. Security "approximately 128-bit" (M3), below the existing position's Category-3/5 targets, and no parameters at a higher level are published. No verification time is published (M4), so its gas cannot be set against P6's normalization.
- **Cases examined.** Same as the first candidate, plus decoy selection, which the source leaves to policy.
- **Requirement dispositions.** `R01`: additive only under the seam conditions, with a further verifier admission. `R02`: as the first candidate; recipient delivery of amounts and openings is outside the paper. `R03`: unmet as published (about 128-bit); open until parameters at the target level are published or derived and checked. `R04`: as the first candidate.
- **Status.** Candidate, evidence level **lead**: reviewed for model and sizes; security level below target; verifier cost unpublished.

## Exclusions

Each names the exact instance examined; none claims impossibility for a family.

| Proposed ID | Exact instance | Requirement it fails, and why | Reopen only if |
| --- | --- | --- | --- |
| X-orchard-sapling-as-specified | Zcash Sapling and Orchard shielded protocols as specified at commit `a8afa34` (discrete-logarithm note and value commitments, value balance checked outside the proof, `Groth16` / Halo 2 proofs) | `R03`: their note commitments "are not post-quantum binding", so even with a post-quantum proof system a quantum adversary can "forge and spend notes … breaking the Balance property" (W2); balance outside the proof rests on discrete-logarithm value commitments (Z4, D2). | A published revision of the commitment and balance construction is shown post-quantum binding and its proof system post-quantum knowledge-sound; ZIP 2005's Recovery Protocol is such a path but is not yet specified for consensus (W5, W6). |
| X-sprout-as-specified | Zcash Sprout as specified: SHA-256 PRFs and commitments, `BCTV14` / `Groth16` proofs, Curve25519 note encryption, Ed25519 `joinSplitSig` (Z6) | `R03`: pairing-based proofs, Curve25519, and Ed25519 are classical. Its statement (Z3) is not excluded; it is reused in `C-pq-shielded-pool-hash-stark` with every classical part replaced. | Never as specified; the statement alone is carried by the candidate. |
| X-groth16-wrapped-stark-receipt | A hidden-value proof verified through RISC Zero's default three-layer stack ending in `Groth16`, at its default 98-bit conjectured security (R0) | `R03`: the final layer is pairing-based (excluded in the existing position as `P16`), and 98 bits is below the Category-5 target `0x0C` names (P6). | Never for the `Groth16` layer; a STARK-only receipt at target parameters is what `0x0C` already names. |
| X-hidden-value-inside-locks-or-entitlements | Hidden amounts or hidden parties inside a `T1`–`T4` lock record or an `Entitlement` ownership record | `LC03` (P1), through concept `R01`: these records "remain publicly auditable"; this is the reason `BX03` gives (P2). | Only if the owner changes `LC03`; this record proposes no such change. |

## Seam Conditions Handed to Q-seam-conditions

Each condition is what the first implementation must not foreclose so that either candidate can be introduced later by registration. "Held open" states whether the existing position's text already holds it; the check of planned formats is `Q-seam-conditions`' work.

| Proposed seam | Clause it constrains | Layer | Condition to hold open | Held open by the existing position's text? | Needed by |
| --- | --- | --- | --- | --- | --- |
| SC-verifier-admission | P11 (`BS26`, `AdapterRegistry`; disabled unallocated precompiles); P6 (`0x0C`); D5 | chain | A new proof verifier (a STARK-only `0x0C` profile, or a lattice transfer verifier) can be bound by an additive admission without re-addressing or re-pricing existing precompiles. | Yes in general (P11). `0x0C` is V2+ only. | both candidates |
| SC-public-fee-payer-not-sender | P9 (`LC07`); Stage A fee solvency (P10); D9 | chain | Fee solvency is checked against a public fee payer (sponsor, or a public value-out of a pool contract), never against the value sender. | Yes: sponsor separation is a normative invariant. A fee paid from a contract's public value-out within the same transaction is not stated. | both |
| SC-replay-by-nullifier | `X33` (P5); Stage A nonce freshness (P10); D9 | chain | A registered transaction kind may take its replay protection from a contract-checked nullifier, and Stage A accepts a fresh one-time `ML-DSA-87` key as signer (nonce zero) or defers freshness to execution for that kind. | Partly: `X33` admits nullifiers as replay identifiers; Stage A's "nonce freshness" is stated without kinds. | both |
| SC-stage-b-proof-pool | Two-stage mempool and Stateless Proof Pool (P10, `BS05`) | chain | Stage B and the stateless proof pool dispatch by registered verifier, not by a fixed list `0x09`/`0x0A`/`0x03`. | Not stated; the text names those three. | both |
| SC-segregation-by-field-role | Segregated Witness Envelope (P10, `BS08`, `BS23`); D10 | chain | Witness segregation is by declared field role (prunable proof vs. permanent ciphertext), so a new kind places its proof under `witness_root_64B` and its note ciphertexts under `tx_envelope_root_64B`. | Not stated; the text names `(UnsignedIntent, E_n)` and `(Signatures, π)`. | both |
| SC-permanent-state-slots | `StateSlotQuota` rebate model (P12); D10 | chain | The state-rent model admits slots that are never deleted (nullifiers) without assuming every slot is refundable. | Not stated; rebate percentage is `Q15`-gated. | both |
| SC-caps-are-parameters | 3D metering caps, `txMaxSize` (P12) | chain | Per-transaction and per-block witness caps remain governed parameters, so a proof size measured later can be admitted. | Yes: caps are `Q15` calibration parameters and `txMaxSize` is a floor. | both; the STARK proof size is unknown |
| SC-contract-pays-lock | `Locks` `T2` payment (P9); D7 | chain | A lock accepts payment from a contract caller in the same atomic transaction (pool unshield to lock), not only from an externally owned account. | Not stated. | both, for paying locks from a pool |
| SC-asset-held-by-contract | `payment/contract_asset` token contracts (P9); D8 | chain | A payment-asset contract lets a contract hold and release balances, so a pool can escrow its public turnstile balance. | Not stated; standard for token contracts. | both |
| SC-no-mandatory-party-topics | `receipts_root_64B` event topics (`BS30`); `IPaymentAssetAdapter` | chain | No rule requires every value movement to emit sender and recipient topics; a pool emits commitments and nullifiers, and only its public crossings emit amounts. | Not stated. | both |
| SC-hotspot-cap | `Block-STM` per-contract `24M` gas hotspot cap (P13); D10 | chain | The cap is a parameter, since every transfer in a pool writes the same contract; shielded throughput per pool is bounded by it. | Yes as a calibration value. | both |
| SC-lc03-boundary | `LC03` (P1), `BX03` (P2); D6, D7 | chain | Hidden value lives only in opt-in pool contracts; `Entitlement` ownership, `T1`–`T4` locks, and `R11` registries stay public, and every crossing between a pool and them reveals its amount. | Yes: this is the invariant as written. | both |
| SC-key-private-delivery | Recipient delivery (Z7); post-quantum set (`BS42`, `ML-KEM-1024`) | chain (ciphertext carriage); UI (trial decryption) | An adapter slot for a key-private post-quantum note-encryption scheme. Its key privacy is unsourced (A3). | The `envelope`/`kem` adapter families exist; key privacy is not stated for any member. | both; also bears on `Q-entry-key-delivery` |

No condition above requires building hidden-value transfers in the first implementation. Every one is a condition on how the first implementation states its formats and checks (by kind, by role, by parameter), which is `Q-seam-conditions`' clause-by-clause check.

## What Is Missing

- **Proof size and verification time** of a Sprout-form transfer statement under a STARK-only receipt at Category-5 parameters over `cSHAKE256-512`. No fetched source publishes it; `0x0C`'s gas is a target (P6). This is a measurement, the same `Q15` harness the existing position already requires for `0x0C`.
- **Knowledge soundness of `0x0C` at target parameters** against quantum provers. The existing position asserts the profile; the only fetched STARK source states 98 bits conjectured for its default stack with a `Groth16` layer (R0).
- **Key privacy of `ML-KEM-1024`-based note encryption.** Z7 requires a key-private scheme; no fetched source establishes it for `ML-KEM-1024`, and `FIPS 203` was not fetched in this run.
- **Zerocash's security definitions** (`BCGGMTV2014`): not fetchable (`eprint.iacr.org` refused). The candidate rests on the Zcash specification's statement and ZIP 2005's post-quantum premise, not on Zerocash's proofs.
- **MatRiCT and MatRiCT+ texts:** not fetchable; SMILE's comparison figures for them are SMILE's claims.
- **SMILE at a security level matching the existing position**, and any SMILE implementation with verification time: not published in the captured text (M3, M4).
- **QROM soundness of Fiat–Shamir for SMILE's protocol:** not examined.

## Handoffs

- To `Q-seam-conditions`: the thirteen seam conditions above.
- To `Q-metadata-exposure`: D11, Z8, and the Observer column of the first candidate's lifecycle table (crossing amounts, input and output counts, timing, fee payer, pool touched).
- To `Q-view-entitlement-form`: whether a viewing key (Z7) can be the view entitlement `R02` means for value transfers.
- To `Q-entry-key-delivery`: SC-key-private-delivery; the key-privacy gap applies to any delivery that hides its recipient.
- To the owner, unchanged: the step-2 decision whether private transactions include hidden-value transfers. This record finds that the decision is not forced by feasibility in either direction, and that no seam condition requires deciding it now.

## Answer

Yes, in one bounded form, as a lead not yet a closed bridge. A transaction that moves on-chain value with hidden amounts and hidden parties can be validated entirely by public checks over a proof: an anchor root, revealed nullifiers checked against a public set, output commitments, public crossing amounts, a one-time `ML-DSA-87` signature, and a zero-knowledge proof of spend authority, membership, nullifier integrity, balance, and range (D1, from Z2, Z3, M1). It is post-quantum only when the commitments bind under a collapsing hash and the proof system is post-quantum knowledge-sound (D2, D3, from W2–W4). In the existing position, `0x0C` as defined (a STARK-only, Category-5 receipt verifier) is the verifier that fits; RISC Zero's default stack does not (D4, R0), and `0x0A` does not verify transfer statements (D5).

It is consistent with `LC03`, `BS09`, `BX03`, and the public `T1`–`T4` locks only in this shape: hidden value is held in opt-in pool contracts whose own state is public commitments, nullifiers, and an escrowed public balance; `Entitlement` ownership, locks, and registries stay public; and every crossing between a pool and them, including paying a lock, reveals its amount (D6, D7). Hidden amounts or parties inside a lock or an entitlement record are excluded by `LC03` (X-hidden-value-inside-locks-or-entitlements). A per-pool turnstile confines a soundness failure to the pool's escrow (D8).

Two candidates stand, both at evidence level lead: `C-pq-shielded-pool-hash-stark` (unknown proof size and cost; unmeasured `0x0C` soundness; unsourced key privacy) and `C-lattice-ct-smile` (published `26.49 KB` for 2-in/2-out at `N = 1024`, but about 128-bit security and no published verification time). Neither can be built before `0x0C` (V2+) or a further verifier is admitted, which `N01` permits. The question's completion condition is met: the candidates are recorded and their seam conditions are handed to `Q-seam-conditions`. Step 2's hidden-value part moves from "no construction" to "candidates at lead level, open on measurement and two unsourced assumptions", and stays open.

## Proposed Entries for Integration

### Settled reasoning

| ID | Conclusion | Limit of the conclusion and reopening condition |
| --- | --- | --- |
| S-hidden-value-public-validity | A hidden-value transfer's validity reduces to public checks (anchor, nullifier non-membership, signature) plus one proof of spend authority, membership, nullifier integrity, balance, and range; no validator holds a secret (D1; E-zcash-protocol-spec Z2, Z3; E-smile-lns21 M1). | Covers validity only, not metadata exposure. Reopens on a hidden-value construction whose validity needs a check that is neither public nor proven. |
| S-pq-hidden-value-premise | Such a transfer is post-quantum only if its commitments bind under a collapsing hash or a post-quantum homomorphic commitment, balance is proven inside the statement or over those commitments, and its proof system is post-quantum knowledge-sound (D2, D3; E-zcash-zip-2005 W2–W4). | Reopens on a source showing a weaker premise suffices, or that a collapsing hash does not give the binding claimed. |
| S-lock-crossing-reveals-amount | Under `LC03`, hidden value can only sit outside `Entitlement`, `T1`–`T4`, and `R11` records, and every crossing into them reveals its amount; what a pool can hide at a lock is the funding note and change, not the price or the lock's buyer (D7; E-zcash-protocol-spec Z1). | Reopens only if `LC03` changes. |
| S-opt-in-pool-not-bx03 | An opt-in pool contract whose public state is commitments, nullifiers, and an escrowed balance is not the instance `BX03` excludes, because it leaves `T1`–`T4`, `R11`, and `evaluateAuthorizationBatch` deterministic and public (D6). | A reading of `BX03`'s and `LC03`'s text; reopens if the owner reads `BX03` as excluding any hidden-content contract state. |
| S-pool-turnstile | A public per-pool balance that may never go negative confines a proof-system or commitment break to that pool's escrow (D8; E-zcash-protocol-spec Z5). | Holds only where the pool escrows a public asset balance; reopens for a design that mints into a pool. |

### Candidates

`C-pq-shielded-pool-hash-stark` and `C-lattice-ct-smile`, as recorded in [Candidates](#candidates), each at evidence level lead.

### Exclusions

`X-orchard-sapling-as-specified`, `X-sprout-as-specified`, `X-groth16-wrapped-stark-receipt`, `X-hidden-value-inside-locks-or-entitlements`, as recorded in [Exclusions](#exclusions).

### Evidence

| ID | Primary source | Level | Evidence and use |
| --- | --- | --- | --- |
| E-zcash-protocol-spec | Zcash Protocol Specification, `protocol/protocol.tex` at `zcash/zips` commit `a8afa34a097f104e7c094c1ec1c5f270b02ee8ab`; [captured](../../../papers/zcash-protocol-spec-a8afa34.tex) | reviewed (mechanism); proofs unchecked | Z1–Z8: pools and crossings, public nullifier and anchor checks, the Sprout statement with in-statement balance, the pool balance rule, Sprout's classical primitives, key-private delivery and viewing keys, the privacy claim's metadata limit. |
| E-zcash-zip-2005 | ZIP 2005 "Ironwood Quantum Recoverability" (Final, 2025-03-31) at the same commit; [captured](../../../papers/zcash-zip-2005-a8afa34.md) | reviewed (claims and argument structure); classical-ROM proofs unchecked | W1–W6: Sapling and Orchard commitments not post-quantum binding; binding via PRF-derived randomness under a collapsing hash and a post-quantum knowledge-sound proof system; QROM lift; no size or time published. |
| E-smile-lns21 | SMILE, full version of CRYPTO 2021 (ePrint 2021/564); [captured](../../../papers/vertopal.com_2021-564.latex) | reviewed (model and sizes); proofs unchecked | M1–M4: lattice confidential transactions in the MatRiCT model; `26.49 KB` (2-in/2-out, `N = 1024`); about 128-bit; no verification time. |
| E-lnp22 | `LNP22` (ePrint 2022/284); [captured](../../../papers/2022-284.txt) | reviewed (one claim) | L1: `LNP22` constructs no transaction system. |
| E-risc0-readme | RISC Zero `README.md` at `risc0/risc0` commit `6b4b78dca096e7689b38faebec56f19c48afdf29`; [captured](../../../papers/risc0-README-6b4b78d.md) | reviewed (one section) | R0: default stack is STARK plus `Groth16`, 98 bits conjectured. |

### Queue

No new question is proposed. The measurement in [What Is Missing](#what-is-missing) is the existing position's `Q15` harness applied to one more statement, and the key-privacy gap is handed to `Q-entry-key-delivery`.
