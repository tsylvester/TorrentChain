# Q-pq-key-privacy — Working Record

- **Group and area:** `blockchain/private-transactions`.
- **Question (research queue):** Does `ML-KEM-1024` as standardized, and the `C12-MP` credential KEM, provide recipient anonymity, and what delivery-proof statement verifies a delivery without naming the recipient's keys?
- **Required output (research queue):** the full texts of `E-kyber-anonymity` and FIPS 203 examined, a disposition for `C12-MP`, and the statement or its absence; complete when `C-key-private-delivery` is a candidate at reviewed level or excluded. May be merged into `Q-entry-key-delivery`.
- **Steps bridged:** 3 (declared metadata exposure) and 4 (only view-entitled parties obtain the entry key) of the [backward chain](../../../private-transactions-research-notebook.md#backward-chain-from-the-observable-target).
- **Run date:** 2026-12-14.

## Reopen Check

Checked before work began against the notebook's Settled Reasoning, Candidate Register, and Exclusion and Deferral Ledger as read on 2026-12-14.

- This question reopens no settled or excluded entry. It works the open lead `C-key-private-delivery` and its two abstract-level evidence entries, `E-kyber-anonymity` and `E-grubbs-anon-pq-pke`, which is the work the queue assigns.
- `X-entry-mlkem-unproved-wrap` is respected: nothing here proposes a proof-less `ML-KEM-1024` wrap of an entry key. `ML-KEM-1024` is examined only as to whether its ciphertexts name their recipient.
- `S-baseline-exposure`, `S-profile-is-the-answer`, and `S-overlays-keep-lc03` are used as premises, not reopened.
- One proposed entry below (`X-hidden-key-statement-public-owner`) narrows `C-key-private-delivery`, and one finding bears on the "held" status the `Q-metadata-exposure` record gave the proposed seam `SC-mx-delivery-version`. Both are new findings from the existing-position text quoted below, named here before the work as the evidence they rest on; neither reopens a settled or excluded entry.

## Statement Classes Used Here

Each finding below is marked as one of:

- **Source:** what a fetched or captured text states, with its location.
- **Deduction:** what this record infers from sources it cites; the inference is this record's, not the source's.
- **Composition:** a construction this record proposes from parts that sources give separately; no source states the whole.

## Sources

### Fetched and captured by this run

All four were fetched on 2026-12-14 from `raw.githubusercontent.com`. The GitHub API was refused for both repositories ("GitHub access to this repository is not enabled for this session", HTTP 403), so no commit identifier could be read; each capture is identified by repository, branch or tag, path, byte length, and sha256.

| Proposed ID | Identity and version | Captured | Passages examined | Level |
| --- | --- | --- | --- | --- |
| `E-mlkem-native` | `pq-code-package/mlkem-native`, branch `main`: `mlkem/src/kem.c` (15,091 B, sha256 `3c803005…d66`), `mlkem/src/indcpa.c` (24,798 B, sha256 `070dfc3b…efa`), `mlkem/src/params.h` (2,566 B, sha256 `450fe3e0…8cb`), `README.md` (14,212 B, sha256 `8277a95e…01f`). Its README calls it "a secure, fast, and portable C90 implementation of ML-KEM" (line 13) and runs NIST ACVP and Wycheproof vectors (lines 105–142). | [kem.c](../../../papers/mlkem-native-main-kem.c), [indcpa.c](../../../papers/mlkem-native-main-indcpa.c), [params.h](../../../papers/mlkem-native-main-params.h), [README.md](../../../papers/mlkem-native-main-README.md) | kem.c lines 6–24 (references), 312–356 (`mlk_kem_enc_derand`), 398–468 (`mlk_kem_dec`); indcpa.c lines 538–596 (`mlk_indcpa_enc`, annotated as FIPS 203 Algorithm 14, `K-PKE.Encrypt`); params.h lines 12–75 | reviewed, as an implementation that cites FIPS 203 section by section; it is not the standard's text |
| `E-kyber-ref-versions` | `pq-crystals/kyber` reference implementation, `ref/kem.c` at branch `main` (6,070 B, sha256 `f73a1329…138`) and at tag `round3` (4,280 B, sha256 `9fef5424…601`). | [main](../../../papers/pq-crystals-kyber-main-ref-kem.c), [round3](../../../papers/pq-crystals-kyber-round3-ref-kem.c) | main lines 76–96 (`crypto_kem_enc_derand`), 140–170 (`crypto_kem_dec`); round3 lines 51–74 (`crypto_kem_enc`), 94–127 (`crypto_kem_dec`) | reviewed, for the key-derivation difference between the round-3 submission and the current reference only |

The branch `standard` of `pq-crystals/kyber` was also fetched; its `ref/kem.c` differs from `main` only in one buffer declaration (a `diff` showed lines 148–149 against 148), so it is not captured separately.

### Captured earlier and reused

| ID | Captured text | Passages examined here |
| --- | --- | --- |
| `E-lnp22` (and the cryptography group's `E77`) | [2022-284.txt](../../../papers/2022-284.txt) | Abstract (lines 15–28); "Quadratic Relations and Norms" (lines 347–360); "Proofs of Quadratic Relations" opening (lines 1681–1690); §6.3 Verifiable Encryption, equations (72)–(73) (lines 5274–5340); §6.4 group-signature opening (lines 5760–5775) |
| `E-smile-lns21` | [vertopal.com_2021-564.latex](../../../papers/vertopal.com_2021-564.latex) | Abstract (lines 81–105) |
| cryptography group's `E81` | [vertopal.com_2026-1289](../../../papers/vertopal.com_2026-1289/42773d90c20647dca418cf2b3cb0fc59.latex) | §4.1 Pseudorandom Generator and Verifiable Symmetric Encryption (lines 2141–2245); §4.2 opening (lines 2247–2255) |
| `E-zcash-protocol-overview` | [zcash-protocol-spec-a8afa34.tex](../../../papers/zcash-protocol-spec-a8afa34.tex) | Key-private definition (lines 3343–3349); security requirements on in-band encryption (lines 4917–4925); key-privacy note citing `[BBDP2001]` (lines 9813–9835); ECIES caveat (lines 16261–16270); KDF caveat (lines 16305–16313) |

### Existing position read (adopted by concept `R01`)

- [cryptography.md](../../../../cryptography/cryptography.md), read 2026-12-14 (no version field): Terminology rows "Envelope key pair" and "Envelope" (lines 161–162); Credential Delivery (lines 285–289); the `envelope` interface, adapter table, and reader device-pairing channel (lines 379–396); Credential KEM (lines 398–426); Delivery Proof, including "The transcript, per delivery-statement version" (lines 428–451); Phase 3 step 1 (line 826); Replay Attacks (lines 850–854); Entitlement Auditability vs. Content Key Traceability (lines 876–894); Dependency Graph Privacy (lines 1075–1083).
- [blockchain.md](../../../blockchain.md), read 2026-12-14: the `LC03` invariant (line 47) and the `BS36` defined behavior (line 175).
- [cryptography-research-notebook.md](../../../../cryptography/cryptography-research-notebook.md): `S28` (line 55), `X26` (line 478), `E69`, `E77`, `E78`, `E81` (lines 541–553).

### Needed and not fetched

The run's instructions state that the IACR ePrint, arXiv, IETF/RFC Editor, and NIST hosts are not reachable; no request was made to them. No copy of any text below was found on an allowlisted host.

- **FIPS 203**, *Module-Lattice-Based Key-Encapsulation Mechanism Standard* (NIST, `csrc.nist.gov/pubs/fips/203/final`). Its algorithms are seen here only through `E-mlkem-native`'s section-by-section annotations, so "as standardized" rests on an implementation's reading of the standard.
- **Maram, Xagawa, *Post-Quantum Anonymity of Kyber*, IACR ePrint 2022/1696** (`E-kyber-anonymity`). Its theorem statements, the exact Kyber version and FO variant they cover, and the security notion (`ANO-CCA` or other) are unexamined.
- **Grubbs, Maram, Paterson, *Anonymous, Robust Post-Quantum Public Key Encryption*, IACR ePrint 2021/708** (`E-grubbs-anon-pq-pke`). The barrier it names for Kyber is unexamined.
- **Bellare, Boldyreva, Desai, Pointcheval, *Key-Privacy in Public-Key Encryption*, ASIACRYPT 2001** (`[BBDP2001]`, the definition of `IK-CPA` and `IK-CCA` that `E-zcash-protocol-overview` cites). Only Zcash's paraphrase of it is read.

## Part 1 — `ML-KEM-1024` as standardized

### 1.1 What the standardized algorithm does

- **Source (`E-mlkem-native`, kem.c lines 331–347).** Encapsulation checks the encapsulation key ("Implements @[FIPS203, Section 7.2, Modulus check]"), sets `buf = coins ‖ H(ek)`, computes `kr = G(buf)`, encrypts `coins` under `ek` with the second half of `kr` as the K-PKE randomness, and outputs the first half of `kr` as the shared secret. No hash of the ciphertext enters the shared secret.
- **Source (`E-mlkem-native`, kem.c lines 420–459).** Decapsulation checks the decapsulation key ("Implements @[FIPS203, Section 7.3, Hash check]"), decrypts, recomputes `G(m' ‖ H(ek))`, re-encrypts, compares in constant time, and on mismatch returns the rejection key `J(z ‖ c)`.
- **Source (`E-mlkem-native`, indcpa.c lines 538–596, annotated as FIPS 203 Algorithm 14).** K-PKE encryption expands the matrix from the public seed carried in the encapsulation key, samples `r`, `e1`, `e2` from the coins, and outputs `u = Aᵀr + e1` and `v = tᵀr + e2 + Decompress(m)`, each compressed.
- **Source (`E-mlkem-native`, params.h lines 16–17, 48–55, 64–73).** For `ML-KEM-1024`: `k = 4`, `du = 11`, `dv = 5`, `q = 3329`, `n = 256`.
- **Deduction (arithmetic on those constants).** Encapsulation key `4 × 384 + 32 = 1,568 B`; ciphertext `4 × 352 + 160 = 1,568 B`; decapsulation key `1,536 + 1,568 + 64 = 3,168 B`. This fills the size gap `Q-entry-key-delivery` recorded ("`ML-KEM-1024` key and ciphertext sizes, which the existing position does not state"), at the level of an implementation, not of the standard's text.

### 1.2 How it differs from the Kyber that anonymity results were stated for

- **Source (`E-kyber-ref-versions`, round3 lines 60–73).** Round-3 Kyber hashes the system randomness before use (`m = H(coins)`), computes `(K̄, r) = G(m ‖ H(pk))`, and outputs `K = KDF(K̄ ‖ H(c))`; on decapsulation failure it outputs `KDF(z ‖ H(c))` (lines 119–125).
- **Source (`E-kyber-ref-versions`, main lines 85–95 and 154–167).** The current reference outputs the first half of `G(m ‖ H(pk))` directly as the key, with no `H(c)`, and computes the rejection key as `rkprf(z, c)`; `E-mlkem-native` does the same and labels it FIPS 203.
- **Deduction.** The Fujisaki–Okamoto variant changed between round 3 and the standardized form in exactly the places an anonymity proof under a decapsulation oracle works through: how the shared key depends on the ciphertext, and how implicit rejection derives its key. `E-kyber-anonymity`'s abstract says it treats "Kyber" (paraphrase recorded in the notebook); it was revised on 2023-02-13, before FIPS 203 was published. Whether its theorem covers the transform of FIPS 203 cannot be read from an abstract, and is not inferred here. `E-grubbs-anon-pq-pke`'s "barriers for Kyber" are likewise unread as to which version and which step they concern.

### 1.3 What can be said without the missing texts

- **Deduction (passive, chosen-plaintext level only).** Each `ML-KEM-1024` encapsulation key carries its own matrix seed and `t = As + e`. A ciphertext is `(Compress(Aᵀr + e1), Compress(tᵀr + e2 + Decompress(m)))` with `r`, `e1`, `e2` short and derived from coins that look random. Under decisional Module-LWE, `t` is indistinguishable from uniform, and then `(Aᵀr + e1, tᵀr + e2)` is indistinguishable from uniform with `r` as the secret; so the pre-compression ciphertext is indistinguishable from uniform for every key, and its compression has one distribution for all keys. All `ML-KEM-1024` ciphertexts are `1,568 B`. So an observer who sees ciphertexts and every candidate encapsulation key, and has no decapsulation oracle, cannot tell which key a ciphertext was made under. That `H(ek)` enters `G` does not change this: its outputs are the secret coins and the secret key, neither published.
  This is the standard argument shape, written here as the record's deduction; no fetched source states it for `ML-KEM`.
- **Source (`E-zcash-protocol-overview`, lines 16305–16313).** "Passing the recipient public key to the KDF could in principle compromise key privacy, but not confidentiality of encryption." Zcash also requires its in-band encryption to be "IND-CCA2-secure and key-private" (lines 4917–4925), and defines key privacy through `IK-CPA` and `IK-CCA` of `[BBDP2001]` (lines 9826–9830).
- **What is missing.** Anonymity against an adversary who can see how a recipient reacts to ciphertexts of its choosing (`IK-CCA` or `ANO-CCA`), in the quantum random oracle model, for the FIPS 203 transform. That is the content of the two unfetched papers. On a ledger this oracle is not hypothetical: a recipient who trial-decapsulates posted envelopes and then acts (reads a swarm object, uses a credential) reveals which ciphertexts decapsulated validly (deduction).

### 1.4 Disposition of `ML-KEM-1024`

`ML-KEM-1024`'s recipient anonymity is established here at the passive, chosen-plaintext level by deduction only; at the chosen-ciphertext level it is **unverified**, with the exact obligation stated in 1.2 and 1.3. In the existing position `ML-KEM-1024` is not a credential envelope: `S28` and `X26` confine it to pairwise channels, and `X-entry-mlkem-unproved-wrap` excludes its proof-less use for entry keys. Its anonymity therefore bears only on a future envelope adapter that would wrap under `ML-KEM-1024` with a delivery proof; for the existing suite, the envelope that matters is `MlweEnvelopeAdapter` (Part 3).

## Part 2 — The `C12-MP` credential KEM

- **Source ([cryptography.md, Credential KEM](../../../../cryptography/cryptography.md#credential-kem-deployment-encryption-adapter), lines 398–426).** `encapsulate(parameterSet) -> (capsule, encapsulatedKey)`, "once per piece group, at encryption"; `C12MpKemAdapter` is "asset scope"; the interface requires "a capsule cost independent of the number of entitlements".
- **Source ([cryptography.md, Entitlement Auditability vs. Content Key Traceability](../../../../cryptography/cryptography.md#entitlement-auditability-vs-content-key-traceability), lines 881–889).** "every credential under a set recovers the same encapsulated value from every capsule of that set"; a decrypted `C12-MP` credential "attributes to the asset (`S27`, `X34`)"; an envelope "is encrypted to one identity's registered keys and recorded against one interval".
- **Source ([cryptography.md, Delivery Proof](../../../../cryptography/cryptography.md#delivery-proof-delivery-proof-adapter), line 451).** "The identity target (... `u` in `kem/c12_mp`) is not a separate transcript field: the parameter-set digest and the target entitlement fix it."
- **Deduction.** Recipient anonymity is not a property `C12-MP` has or lacks, because a `C12-MP` capsule is encapsulated to no recipient. Its only public key is the asset's parameter set, whose digest the `Hash-Card` already publishes; a capsule therefore reveals the asset, which the sidecar that carries it reveals anyway, and nothing about any holder. A leaked asset-scope credential attributes to the asset, not to a holder. Everything in a delivery that can name a recipient lies outside the credential KEM: the envelope, the delivery statement, and the settlement record.
- **Disposition of `C12-MP`.** Not applicable as a recipient-anonymity question; no change to `C12-MP` is needed for any key-private delivery, and none is proposed. Under `Alternative D` the `C11a` half attributes a credential to one entitlement, but that entitlement's owner is public under `LC03` (Part 4), so the attribution adds no exposure beyond the entitlement record.

## Part 3 — The envelope the suite actually uses, `MlweEnvelopeAdapter`

- **Source ([cryptography.md](../../../../cryptography/cryptography.md#credential-kem-deployment-encryption-adapter), line 391).** The recipient registers "`Module-LWE` public key `(seed_B, t_B = B_0^T s_B + e_B ∈ R_p^{ν_{env}})`" with a mandatory `T1` proof of possession; the seller "samples ternary `s_{eph}`, encrypts `s_{eph}` to `t_B` (`ct_{kem}`), and masks the `(μ - ν)` non-identity credential polynomials `e_{rest}` via `ct_{pay} = A_{str}·s_{eph} + e_{str} + 8·e_{rest} mod p`" (`70.00–94.06 KiB` at Cat 5).
- **Source (`E-lnp22` §6.3, equation (72), lines 5277–5296).** The verifiable encryption proves knowledge of short `r` and binary `m` with `[t0; t1] = [A; bᵀ] r + [0; ⌊p/2⌉ m]`, "where `(A, b)` ... is the public key". The public key enters the proved relation as public coefficients.
- **Source (cryptography group `E81`, §4.1, lines 2201–2209 and footnote 4).** The stream construction it describes is "a pseudorandom generator under the hardness assumption of some Module-LWR problem"; footnote 4: "We have not performed any cryptanalysis of this function".
- **Deduction (passive, chosen-plaintext level only).** `ct_kem` has the shape of 1.3 under the recipient's own matrix, and `ct_pay` depends on the recipient only through `s_eph`, which `ct_kem` hides. By the same argument as 1.3, the envelope bytes, taken alone, look the same for every registered key of one parameter size. No source states key privacy for this envelope, and its behaviour under a decryption oracle is unexamined.
- **Deduction (the proof as published names the key).** Because `(A, b)` are public coefficients of the relation `proof/lnp22_ve` proves, the verifier must know the recipient's key to check the proof; a proof that hides the key is a different statement (Part 5), not a re-use of this one.

## Part 4 — What the existing position publishes about a recipient, whatever the KEM

### 4.1 Source

- Terminology (line 161): envelope keys are "**registered** on-chain with proofs of possession; **persistent** across entitlements".
- Phase 3 step 1 (line 826): "The buyer registers its recipient envelope keys ... with a proof of possession under a wallet/account signature ...; registered keys are reusable across entitlements."
- Credential Delivery (line 287): "The settlement contract ... records the recipient's envelope keys and the `bytes64` envelope digest"; "The proof's statement binds ... both parties, the recipient's (and, where the statement version chains envelopes, the seller's) registered envelope keys, ... under the delivery-statement version the hash-card names."
- Delivery Proof, transcript (line 449): it carries "the seller and buyer identities, the buyer's (and, for chained statement versions ..., the seller's) registered envelope keys as canonical field sequences".
- Replay Attacks (lines 852–854): "binding the statement into the challenge is what makes the settlement record an authoritative history of who was delivered what."
- `LC03` ([blockchain.md](../../../blockchain.md), line 47): "Canonical Layer-1 `Entitlement` ownership ... remain[s] publicly auditable"; `BS36` (line 175): the entitlement leaf is `(asset_root_64B, token_id, owner_64B, interval_index, valid_until)`.

### 4.2 Deductions

- **D-owner-names-keys.** Under the canonical bearer `Entitlement`, every delivery's recipient is the entitlement's new owner. That owner is public (`LC03`), and its envelope keys are registered on chain under its own signature and reused across entitlements. Any observer therefore maps the owner to its keys without reading an envelope, a statement, or a settlement record. Hiding the keys in the envelope and the statement removes no cell of the [baseline exposure table](../Q-metadata-exposure/working-record.md#exposure-table-baseline): the "via delivery" link of F3 is a copy of the "via entitlement" link. It gives up the settlement record's role as "an authoritative history of who was delivered what".
- **D-fresh-keys-need-no-anonymity.** Under `C-per-entry-principals`, the owner is a fresh principal with fresh registered envelope keys, never reused. Naming those keys in the statement links them to nothing but the fresh principal, which the entitlement already names. KEM anonymity again changes no cell; the linkage that remains (sponsor, funding) is the subject of `Q-unlinkable-sponsorship`.
- **D-where-it-matters.** Recipient anonymity of the envelope, and a statement that does not name the recipient's keys, change an exposure cell only for a view-entitlement form whose owner is itself hidden: a separate overlay registry of private view entitlements proven in zero knowledge, which `Q-metadata-exposure` handed to `Q-view-entitlement-form` and `Q-private-value-validity`. `LC03` and `X-hidden-value-inside-locks-or-entitlements` keep that form out of canonical `Entitlement` state.
- **D-version-does-not-cover-keys.** The Credential Delivery sentence lists the recipient's registered envelope keys without condition, and conditions only the seller's keys and the previous envelope on the statement version; the settlement contract "records the recipient's envelope keys" for every version. So "the delivery-statement version the hash-card names" admits a version that drops the seller's keys or the envelope chain, but a version that omits the recipient's keys contradicts the boundary as written. The `Q-metadata-exposure` record marked its proposed seam `SC-mx-delivery-version` as "held" by the version clause; on this reading it is "check", and a hidden-recipient statement needs a change to the Credential Delivery boundary, which is the existing position adopted by concept `R01`, not a registration.

## Part 5 — A delivery statement that does not name the recipient's keys

### 5.1 Sources for the parts

- **`E-lnp22`, lines 347–356.** "how to prove quadratic relations over committed values ... one can prove arbitrary quadratic relations over Rq between the committed polynomials in the polynomial vector s1 and m".
- **`E-lnp22`, §6.4, lines 5760–5763.** The group signature hides its signer by having the signer "encrypt their identity i, using a public key associated to a decryption key that the group manager possesses, and prove that this encryption is indeed of their identity"; membership rests on a credential the group manager issues.
- **`E-smile-lns21`, abstract, lines 81–105.** "In a set membership proof, the public information consists of a set of elements and a commitment. The prover then produces a zero-knowledge proof showing that the commitment is indeed to some element from the set"; size "logarithmic in the size of the set"; the derived ring signature is "16 KB for a set of 2^5 elements, and 22 KB for a set of size 2^25" (exponents as the capture's conversion renders "25elements" and "225"); "At an approximately 128-bit security level".
- **`E81`, §4.2 opening.** A Merkle–Damgård hash "based on the hardness of the M-SIS problem", designed to be proven in the paper's proof system.

### 5.2 The statement (composition)

Statement `HK` (hidden key), proved by the credential author at mint, grant, replacement, or sale:

- **Public inputs:** the suite identifier, chain, entitlement contract, asset root, parameter-set digest, purpose, the new envelope, expiry, and a public commitment to the set `R` of admissible recipient keys (the anonymity set); the target entitlement in whatever hidden form the view-entitlement registry uses.
- **Witness:** the recipient's key `(B, t_B)`, the envelope randomness `s_eph` and noise, the credential `e_rest`, and the membership witness of the key in `R`.
- **Relations:** (i) the committed key is an element of `R` (a `SMILE`-style set membership, or a Merkle path under an in-proof hash such as `E81` §4.2); (ii) the envelope encrypts the credential under the committed key, which is quadratic in witnesses because key and randomness are both committed (`E-lnp22` quadratic relations); (iii) the credential satisfies the existing linear validity relation for the parameter set (unchanged from `proof/lnp22_ve`); (iv) the committed key belongs to the hidden owner of the target entitlement, by taking `R`'s elements as (owner, key) pairs.

### 5.3 What each part needs that no fetched source supplies (deduction)

- **Key format.** `MlweEnvelopeAdapter` keys carry a per-key seed `seed_B` from which the matrix is expanded by an XOF. Relation (ii) would have to prove that expansion inside the lattice proof, which no fetched source provides; the evident alternative is an envelope algebra whose keys share one public matrix and differ only in `t_B`. That is a new `envelope` member with its own envelope-algebra identifier, which the `envelope` family admits by registration ([cryptography.md](../../../../cryptography/cryptography.md#credential-kem-deployment-encryption-adapter), line 387).
- **Set commitment.** The registries of the existing position commit under `cSHAKE256-512`; proving a `cSHAKE256-512` Merkle path inside an `LNP22` proof is not provided by any fetched source. `R` would need either an explicit list (whose size sets the verifier's input) or a registry root under an in-proof hash; `E81`'s hash is unanalysed as a production choice (its PRG footnote states no cryptanalysis was done; §4.2 was read at its opening only).
- **Binding to the hidden owner.** Registration binds a key to its principal by a wallet signature (`ML-DSA-87`); proving that signature inside the proof is not provided by any fetched source, so relation (iv) needs the registry itself to publish (owner, key) pairs as set elements, which is a registry format, not a proof.
- **Security level.** `SMILE` is published at about 128 bits; the existing position targets Category 3 and 5. No parameters for `HK` at the target level exist.
- **Size and verifier cost.** None published for the combination; `0x0A`'s cost (`0.58–1.14M` `mulmod`s) is for the linear statement only.
- **Recipient discovery.** With keys hidden, a recipient finds its envelopes by trial decryption. The existing position supplies the detection test: `checkCredential(parameterSet, identity, credential)` is public ([cryptography.md](../../../../cryptography/cryptography.md#credential-kem-deployment-encryption-adapter), lines 407 and 426), so a recipient can tell a real credential from the output of decrypting someone else's envelope. Scan cost is one unwrap and one check per posted envelope per recipient, unmeasured; scanning through a server reveals interest unless `C-pir-reads` or a full local scan is used.
- **Anonymity of the envelope under an oracle.** Part 3 gives passive, chosen-plaintext anonymity by deduction only; a recipient's observable reaction to envelopes is an oracle (1.3), so `HK` also needs the chosen-ciphertext notion for whichever envelope it uses.

### 5.4 Result

A statement that verifies a delivery without naming the recipient's keys can be **stated** (5.2), and each of its relations is of a kind a fetched source proves in general (quadratic relations, set membership); **no fetched source constructs, parameterizes, or costs it**, and it needs a new envelope algebra, a registry that publishes (owner, key) pairs under a provable commitment, a change to the Credential Delivery boundary (D-version-does-not-cover-keys), and parameters at the target level. It is a composition at lead level, useful only for a hidden-owner view-entitlement form (D-where-it-matters).

## Part 6 — Disposition of `C-key-private-delivery`

The candidate as `Q-metadata-exposure` recorded it has two instances, which this record separates.

### 6.1 Instance over the canonical bearer `Entitlement` (excluded)

- **Instance.** Key-private envelopes with a delivery statement and settlement record that omit the recipient's keys, while the recipient holds the canonical, publicly owned `Entitlement`.
- **Why excluded.** It changes no exposure cell (D-owner-names-keys), and it fails step 4's condition through concept `R01`: the Credential Delivery boundary binds and records the recipient's registered envelope keys for every statement version (D-version-does-not-cover-keys), and the Replay Attacks section rests the settlement record's authority on that binding. A change that removes a property the existing position requires, and buys nothing, is not a conforming instance.
- **Not excluded by this:** key privacy for a hidden-owner view-entitlement form (6.2); per-entry principals with fresh keys, which need no KEM anonymity (D-fresh-keys-need-no-anonymity).
- **Reopens only if** the owner changes the Credential Delivery boundary so that recipient keys are version-dependent, or the entitlement owner stops being public in the form that carries view rights (`Q-view-entitlement-form`).

### 6.2 Instance over a hidden-owner view-entitlement form (lead, kept)

- **Source and version.** `E-zcash-protocol-overview` (key-private transmission keys, structure only; not post-quantum); `E-lnp22` (quadratic relations; verifiable encryption §6.3); `E-smile-lns21` (set membership, abstract); `E81` §4.1–4.2 (stream and hash, read at the openings); `E-mlkem-native` and `E-kyber-ref-versions` (the transform an `ML-KEM` envelope would use).
- **Mechanism (composition).** For a view entitlement whose owner is hidden in a separate overlay registry, the credential author wraps the credential under a key-private envelope with a shared-matrix key format and proves statement `HK` (5.2) against a committed set of (owner, key) pairs; the settlement record stores the envelope digest and the proof, not the keys; recipients scan by trial decryption and `checkCredential`.
- **Assumptions.** (a) Chosen-ciphertext anonymity of the envelope used, in the quantum random oracle model (unverified for `ML-KEM-1024` as standardized and for `MlweEnvelopeAdapter`; Parts 1 and 3). (b) `HK` exists at Category 3 or 5 parameters (no source). (c) The owner changes the Credential Delivery boundary for this form (D-version-does-not-cover-keys). (d) `Q-view-entitlement-form` adopts a hidden-owner form.
- **Participants by lifecycle event.**
  - *E1, entry published:* the author posts the entry as `C-entry-native-suite` states; unchanged.
  - *E2, delivery:* the author holds the recipient's key from the registry set and posts envelope and `HK` proof; the verifier (`0x0A`-class precompile, extended) checks `HK` against the set commitment; validators hold no secret.
  - *E3, read:* the recipient scans posted envelopes, unwraps each, keeps the one whose credential passes `checkCredential`, and decrypts locally.
  - *E4, a party added or a right transferred:* the same as E2 for the new holder; the set commitment must include the new holder's (owner, key) pair before delivery.
- **Costs.** Envelope as `MlweEnvelopeAdapter` (`70.00–94.06 KiB` at Cat 5) or `1,568 B` per `ML-KEM-1024` ciphertext plus a wrap (implementation constants, Part 1); `HK` proof size and verifier cost unpublished; recipient scan of one unwrap and check per posted envelope, unmeasured.
- **Cases examined.** Canonical owner (6.1, excluded); fresh per-entry principal (no anonymity needed); hidden owner (this instance).
- **Requirement dispositions.** `R01`: not met by registration alone, because the Credential Delivery boundary must change (assumption c); the envelope algebra and statement version are otherwise additive. `R02`: met if `HK` is sound. `R03`: open on assumptions (a) and (b). `R04`: met (chain verifies `HK` and holds the set commitment; UI scans and decrypts). `R05`: met; verification reads public inputs and a public proof, so consensus never waits on a private part. `P01`: unaffected.
- **Status.** Candidate at **lead** level, conditional on a hidden-owner form; not reviewed.

### 6.3 Completion condition

The queue's condition ("`C-key-private-delivery` is a candidate at reviewed level or excluded") is **met in part**: the canonical-owner instance is excluded, and the hidden-owner instance stays a lead whose obligations are listed in 6.2. The required output "the full texts of `E-kyber-anonymity` and FIPS 203 examined" is **not met**: neither text was reachable (Sources).

## Part 7 — Answer

**Does `ML-KEM-1024` as standardized provide recipient anonymity?** Against a passive observer at the chosen-plaintext level, yes by this record's deduction from Module-LWE pseudorandomness and the fixed `1,568 B` ciphertext, over the algorithm as `E-mlkem-native` implements FIPS 203. Against an adversary who sees how recipients react to chosen ciphertexts, **unverified**: the FIPS 203 transform differs from round-3 Kyber's (the shared key no longer hashes the ciphertext, and implicit rejection uses `J(z ‖ c)`), so `E-kyber-anonymity`'s result for "Kyber" carries over only if its full text covers that transform, and that text, `E-grubbs-anon-pq-pke`, and FIPS 203 itself were not reachable.

**Does `C12-MP` provide recipient anonymity?** The question does not apply: a `C12-MP` capsule is encapsulated to the asset's parameter set, not to a recipient, and an asset-scope credential attributes to the asset. What can name a recipient is the envelope, the delivery statement, and the settlement record.

**Does recipient anonymity matter for the existing position?** Not for either entitlement form it has. Under the canonical bearer `Entitlement`, the public owner's registered keys are public anyway, so hiding them in a delivery hides nothing and gives up the settlement record's authority; that instance is excluded (`X-hidden-key-statement-public-owner`). Under fresh per-entry principals, naming fresh keys links to nothing new. Recipient anonymity matters only for a view-entitlement form whose owner is hidden.

**What delivery-proof statement verifies a delivery without naming the recipient's keys?** Statement `HK`: a set-membership proof that a committed key is one of a committed set of (owner, key) pairs, a quadratic verifiable-encryption relation under the committed key, and the existing credential-validity relation. Its parts are of kinds `E-lnp22` and `E-smile-lns21` prove in general, but no source constructs it; it needs a shared-matrix envelope algebra, a provable registry commitment, Category 3 or 5 parameters (`SMILE` is published at about 128 bits), and a change to the Credential Delivery boundary, which binds and records the recipient's keys for every statement version.

**Consequence for the area.** `C-key-private-delivery` is narrowed to a lead conditional on `Q-view-entitlement-form` adopting a hidden-owner form. Nothing here requires building anything in the first implementation; the seam conditions below are format properties.

## Part 8 — Seam conditions handed to `Q-seam-conditions`

Each is a condition the first implementation must not foreclose so that the lead in 6.2 can be introduced later (`R01`). "Held" means the existing position holds it open as cited; "check" means the first implementation's formats must be checked against it.

| ID (proposed) | Condition | Clause constrained | Layer | Status |
| --- | --- | --- | --- | --- |
| SC-mx-delivery-version (status revised) | The recipient's keys being bound and recorded is stated for every delivery-statement version; a hidden-recipient version needs the boundary text to make recipient keys version-dependent. The first implementation should not hard-code recipient-key recording outside the versioned statement and settlement record. | [cryptography.md, Credential Delivery](../../../../cryptography/cryptography.md#cryptographic-primitives) (line 287) | chain | **check**, revised from "held" (D-version-does-not-cover-keys); the boundary change itself is an existing-position change for the owner, not a seam |
| SC-pkp-envelope-algebra | A further `envelope` member with its own key format (for example one shared public matrix across keys) can be admitted by its envelope-algebra identifier, and the envelope-key registry does not fix the `(seed_B, t_B)` layout as the only registrable form. | `envelope` family and envelope-algebra identifier (line 387); Terminology "Envelope key pair" (line 161) | chain | held for the family; check for the registry's key layout |
| SC-pkp-key-set | The envelope-key registry can later expose a commitment over (owner, key) pairs that a proof can open, beside its `bytes64` key commitments. | Binding Schema on-chain fields `(scheme_id, key_commitment)` ([cryptography.md](../../../../cryptography/cryptography.md#binding-schema)) | chain | check; no construction fetched |
| SC-pkp-scan | Nothing requires an envelope to be addressed in the clear to be found: a client can scan settlement records and test credentials with the public `checkCredential`. | `ICredentialKemAdapter.checkCredential` (line 407) | UI | held |

## Part 9 — Proposed entries for integration

### Settled reasoning

| ID | Conclusion | Limit and reopening condition |
| --- | --- | --- |
| S-c12mp-no-recipient | A `C12-MP` capsule is encapsulated to the asset's parameter set, not to a recipient, and an asset-scope credential attributes to the asset; recipient anonymity is not a property of the credential KEM, and what can name a recipient is the envelope, the delivery statement, and the settlement record. Cites `E-pt-crypto-spec` (Credential KEM; Entitlement Auditability; Delivery Proof line 451). From `Q-pq-key-privacy`. | Holds for asset-scope members; reopens if a `kem` member with recipient-bound capsules is admitted. |
| S-mlkem-transform-differs | The `ML-KEM` encapsulation, as `E-mlkem-native` implements FIPS 203, derives the shared key as the first half of `G(m ‖ H(ek))` without hashing the ciphertext and rejects with `J(z ‖ c)`, whereas round-3 Kyber derived `KDF(K̄ ‖ H(c))` and `KDF(z ‖ H(c))`; an anonymity result for "Kyber" transfers to `ML-KEM-1024` only if it covers this transform. Cites `E-mlkem-native`, `E-kyber-ref-versions`. From `Q-pq-key-privacy`. | Rests on an implementation's annotations, not FIPS 203's text; reopens if FIPS 203, read in full, differs. |
| S-kem-anonymity-off-path | Under the canonical bearer `Entitlement` (public owner, keys registered under its signature and reused) and under fresh per-entry principals, recipient anonymity of the envelope KEM changes no exposure cell; it bears only on a view-entitlement form whose owner is hidden. Deduction from `E-pt-crypto-spec` (lines 161, 287, 826), `LC03`, `BS36`, and `C-per-entry-principals`. From `Q-pq-key-privacy`. | Reopens if registered envelope keys stop being bound to a public principal, or if `Q-view-entitlement-form` adopts a hidden-owner form for canonical state. |
| S-delivery-binds-recipient-keys | The Credential Delivery boundary binds and records the recipient's registered envelope keys for every delivery-statement version; the version clause varies only the seller's keys and the envelope chain. A delivery that omits the recipient's keys is a change to the existing position, not a registration. Reading of `E-pt-crypto-spec` (line 287, line 449, lines 852–854). From `Q-pq-key-privacy`. | A reading of the text as of 2026-12-14; reopens if the owner states the version clause governs the recipient's keys too. |

### Exclusions

| ID | Method or assumption | Disposition and reason | Reopen only if |
| --- | --- | --- | --- |
| X-hidden-key-statement-public-owner | Key-private envelopes with a delivery statement and settlement record that omit the recipient's keys, for a recipient holding the canonical, publicly owned `Entitlement`. From `Q-pq-key-privacy`. | Excluded as an instance. It removes no exposure cell, because the public owner's registered keys are public (`S-kem-anonymity-off-path`), and it fails step 4's condition through concept `R01`, because the Credential Delivery boundary binds and records the recipient's keys (`S-delivery-binds-recipient-keys`). Does not exclude key privacy for a hidden-owner form. | The owner makes recipient keys version-dependent in the Credential Delivery boundary, or the form carrying view rights stops having a public owner. |

### Candidate (revision of an existing entry)

`C-key-private-delivery`, replaced by the record in Part 6.2: scoped to a hidden-owner view-entitlement form, with statement `HK`, its participants, costs, cases, and requirement dispositions including `R05` and `P01`; status **lead**.

### Evidence

| ID | Primary source | Level | Use |
| --- | --- | --- | --- |
| E-mlkem-native | `pq-code-package/mlkem-native`, branch `main`, fetched 2026-12-14 (no commit readable; GitHub API refused): `mlkem/src/kem.c` (sha256 `3c803005…d66`), `mlkem/src/indcpa.c` (`070dfc3b…efa`), `mlkem/src/params.h` (`450fe3e0…8cb`), `README.md` (`8277a95e…01f`). Captured: [kem.c](../../../papers/mlkem-native-main-kem.c), [indcpa.c](../../../papers/mlkem-native-main-indcpa.c), [params.h](../../../papers/mlkem-native-main-params.h), [README.md](../../../papers/mlkem-native-main-README.md). | reviewed, as an implementation annotated against FIPS 203; not the standard's text | Passages in Sources. Supports `S-mlkem-transform-differs`, the `ML-KEM-1024` sizes (`1,568 B` key and ciphertext, `3,168 B` decapsulation key), and Part 1's deduction. |
| E-kyber-ref-versions | `pq-crystals/kyber` `ref/kem.c` at branch `main` (sha256 `f73a1329…138`) and tag `round3` (sha256 `9fef5424…601`), fetched 2026-12-14. Captured: [main](../../../papers/pq-crystals-kyber-main-ref-kem.c), [round3](../../../papers/pq-crystals-kyber-round3-ref-kem.c). | reviewed, for the key derivation only | Supports `S-mlkem-transform-differs`. |
| E-lnp-lite-labrados | Lyubashevsky et al., *Practical Post-Quantum Zero-Knowledge Proofs*, IACR ePrint 2026/1289 (the cryptography group's `E81`), captured before this run: [vertopal.com_2026-1289](../../../papers/vertopal.com_2026-1289/42773d90c20647dca418cf2b3cb0fc59.latex). | reviewed for §4.1 only; §4.2 opening only | The stream construction's stated assumption and its "no cryptanalysis" footnote; the in-proof hash named for a set commitment in `HK`. |
| E-lnp22 (passages added) | As registered. | reviewed | Lines 347–356 and 1681–1690 (quadratic relations over committed values), lines 5274–5340 (§6.3: the key as public coefficients of the verifiable-encryption relation), lines 5760–5763 (§6.4 group-signature anonymity via issued membership). Supports Part 3 and `HK`. |
| E-smile-lns21 (passages added) | As registered. | abstract, for this use | Abstract lines 81–105: set membership logarithmic in the set, ring-signature sizes, about 128-bit. Supports relation (i) of `HK` and its `R03` gap. |
| E-zcash-protocol-overview (passages added) | As registered. | reviewed | Lines 4917–4925, 9826–9835, 16261–16270, 16305–16313: key privacy required with `IND-CCA2`, defined via `[BBDP2001]` `IK-CPA`/`IK-CCA`, and the caveats on curve parameters and on passing the recipient key to the KDF. |
| E-kyber-anonymity, E-grubbs-anon-pq-pke (unchanged level) | As registered; full texts still not reachable. | abstract | Add to each: the full text must be read for the FO variant it covers against `S-mlkem-transform-differs`. |

### Questions

- **Remove** `Q-pq-key-privacy` from the research queue: its `C12-MP` and statement parts are answered here, and its canonical-owner instance is excluded.
- **Add** `Q-hidden-recipient-delivery` (steps 3 and 4): "For a view-entitlement form whose owner is hidden, which post-quantum envelope is anonymous under chosen ciphertexts, and which construction of statement `HK` exists at Category 3 or 5?" Required output: the full texts of `E-kyber-anonymity`, `E-grubbs-anon-pq-pke`, and FIPS 203 examined against `S-mlkem-transform-differs`; an envelope with a chosen-ciphertext anonymity argument; `HK` with parameters, sizes, and verifier cost, or an exclusion of each instance examined. Complete when the revised `C-key-private-delivery` is a reviewed candidate or excluded. Blocked until those hosts are reachable, and moot unless `Q-view-entitlement-form` adopts a hidden-owner form.

## Part 10 — Handoffs and what is missing

### Handoffs

- To `Q-seam-conditions`: `SC-mx-delivery-version` with its status revised to "check", `SC-pkp-envelope-algebra`, `SC-pkp-key-set`, `SC-pkp-scan`.
- To `Q-view-entitlement-form`: key privacy of delivery is needed only if it adopts a form whose owner is hidden; if it does, `Q-hidden-recipient-delivery` and a change to the Credential Delivery boundary (for the owner) follow.
- To `Q-entry-key-delivery` (integrated): the `ML-KEM-1024` sizes it recorded as missing, from `E-mlkem-native` at implementation level.
- To research-integrate: `S-delivery-binds-recipient-keys` conflicts with the "held" status the `Q-metadata-exposure` answer gives `SC-mx-delivery-version`; that status is a proposed seam in the notebook's answer section, not a settled or excluded entry.

### What the evidence does not settle

- The text of FIPS 203. Everything here about the standardized algorithm rests on `E-mlkem-native`'s annotations and on the current `pq-crystals` reference.
- The theorems, assumptions, and Kyber version of `E-kyber-anonymity` and `E-grubbs-anon-pq-pke`; whether `ML-KEM-1024` is anonymous under chosen ciphertexts in the quantum random oracle model.
- `[BBDP2001]`'s definitions, read only through Zcash's paraphrase.
- Any chosen-ciphertext anonymity argument for `MlweEnvelopeAdapter`.
- Any construction, parameters, size, or verifier cost for statement `HK`, and any in-proof check of an `XOF`-expanded matrix, a `cSHAKE256-512` path, or an `ML-DSA-87` signature.
- The commit identifiers of the two captured repositories (GitHub API refused).

## Part 11 — Report items

- No owner decision is needed to answer this question, so no discovery halt. The owner decision this record points to already exists in the queue's chain: whether a hidden-owner view-entitlement form is wanted (`Q-view-entitlement-form`), and, if so, a change to the Credential Delivery boundary.
- Files written: this working record, and six captures in `docs/research/blockchain/papers/`: `mlkem-native-main-kem.c`, `mlkem-native-main-indcpa.c`, `mlkem-native-main-params.h`, `mlkem-native-main-README.md`, `pq-crystals-kyber-main-ref-kem.c`, `pq-crystals-kyber-round3-ref-kem.c`.
