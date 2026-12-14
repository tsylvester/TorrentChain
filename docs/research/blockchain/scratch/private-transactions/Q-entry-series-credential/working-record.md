# Q-entry-series-credential — Working Record

Group `blockchain`, area `private-transactions`. Question, from the [research queue](../../../private-transactions-research-notebook.md#research-queue): "Can a credential span a series of entries for a standing set of parties, consistently with 'an entitlement binds to the asset', per-attempt authorization, and `R02` when a party's view right ends?" It bridges step 4 of the [backward chain](../../../private-transactions-research-notebook.md#backward-chain-from-the-observable-target) ("Only view-entitled parties obtain the entry key"). It was proposed by [Q-entry-key-delivery](../../../private-transactions-research-notebook.md#q-entry-key-delivery), whose [working record, section 2.5](../Q-entry-key-delivery/working-record.md#25-one-credential-across-a-series-of-entries-channel-scope-parameter-set) left the channel-scope parameter set neither a candidate nor excluded.

Required output (queue): a construction from fetched primary sources, with its identity scope, entitlement form, cost per entry, and the ending of a party's access, or an exclusion of each instance examined. Completion condition: the series credential is a candidate or excluded, and the seam condition `SC-scope-open` is confirmed or dropped.

## Reopening check

Read before any proposal: the notebook's Settled Reasoning, Candidate Register, Answered Questions, and Exclusion and Deferral Ledger, and the critical path's Do Not Re-Propose table (empty).

- `S-entry-suite-applies` and `C-entry-native-suite` are not reopened; the candidate below reuses the per-entry deployment they describe unchanged.
- `S-entry-cost-term` names this question in its own reopening condition ("if a scope over a series of entries is adopted"). This record proposes such a scope as a candidate and adopts nothing, so it does not reopen `S-entry-cost-term`; it proposes a sentence for that entry's limit column (Part 7).
- `C-entry-period-batch` is not reopened; it composes with the candidate (section 4.6).
- `X-entry-mlkem-unproved-wrap` is not reopened; instance I3 below is a different instance (a symmetric key delivered inside the suite, not a proof-less KEM wrap).
- The external group's exclusions are applied as they stand, not reopened: `X05`, `X21`, `X26`, `X34` and settled `S01`, `S02`, `S27` of the [cryptography notebook](../../../../cryptography/cryptography-research-notebook.md). Instance I1 is examined because the existing position's `X21` concerns puncturable and forward-secure KEMs, not a series-scoped parameter set; its stated reason is used as a source claim.

New evidence named before the work began: the source text of `RFC 9420` turned out to be reachable at `raw.githubusercontent.com` (section "Sources and access"). It bears on this question only as precedent for epoch rekeying; it does not reopen `Q-entry-key-delivery-mls`, which stays with that question (Part 8).

## Statement separation

Each finding is labelled **Source** (what a cited text states), **Deduction** (what this run concludes from cited statements), or **Composition** (a construction this run proposes that no cited source adopts). The existing position is [cryptography.md](../../../../cryptography/cryptography.md), [blockchain.md](../../../blockchain.md), and the two research notebooks, adopted by concept `R01`; for this area they are sources, cited by section and line as read on 2026-12-14.

## Sources and access

### Existing position read at the cited sections

- [cryptography.md](../../../../cryptography/cryptography.md), no version field, read 2026-12-14: Economic Invariants (line 33, "An Entitlement Binds to the Asset"); Cryptographic Authorization Invariants (lines 45–48); Architectural Invariants (line 53, no selective withholding); Core Philosophy (line 65, retained plaintext); Terminology, Objects (lines 152–167, parameter set, native credential); payload nesting (line 214); Credential Delivery boundary (lines 285–287).
- [cryptography.md](../../../../cryptography/cryptography.md), continued: Credential KEM and "What the interface constrains" (lines 398–426); Delivery Proof transcript (lines 449–451); Phase 1 step 3 and the publisher lineage (lines 674–710); Escrow Key Lineage Across a Claim (lines 721–735); Phase 1 step 7 (Minting); Phase 2 (lines 800–820); Phase 3 (lines 822–838); Modified Clients (lines 866–874); Entitlement Auditability vs. Content Key Traceability (lines 876–894); Blast Radius Containment (lines 896–898); Common Piece-Group Keys (lines 1069–1073). Level: reviewed.
- [blockchain.md](../../../blockchain.md), read 2026-12-14: line 47 (`LC03`, publicly auditable `R11` parameter-set registries); line 161 (`txMaxSize ≥ 1.5 MiB` "for atomic single-transaction `T3` delivery"); line 167 (`Hash-Card` tuple); line 170 (V2+ rolling `StreamChannel` epoch-root anchors); lines 174–176 (bearer `Entitlement`, `evaluateAuthorization` correspondence check, `Subscription` `valid_until` "terminating conforming `τ_soft` views and future deployment/stream-epoch issuance"). Level: reviewed for the text; the `StreamChannel` and stream-epoch clauses name objects without a mechanism, so for this question they are **lead** evidence.
- [blockchain-research-notebook.md](../../../blockchain-research-notebook.md), as a source only: `BS15`, `BS35`, `BS36`, `BX03`.
- [cryptography-research-notebook.md](../../../../cryptography/cryptography-research-notebook.md) (external group, read only): `S01`, `S02` (lines 28–29), `S27` (line 54), `X05` (line 457), `X21` (line 473), `X26`, `X34`. [cryptography-requirements.md](../../../../cryptography/cryptography-requirements.md): `R04` (line 16), `R08` (line 20), `R11` (line 23), `P08` (line 42), `P15` (line 49). Level: reviewed for their stated text; the ledger logs behind them were not re-checked.
- [concept.md](../../../../planning/concept.md): `UC01`, `UC07`, `US01`, `US14`, `US17`, `R01`.
- The area's [requirements](../../../private-transactions-requirements.md) `R01`–`R05`, `N01`, `P01`, `I01`, and the [critical path](../../../private-transactions-critical-path.md).

### Primary sources fetched and captured

| Source | Identity and version | Capture | Passages examined | Level |
| --- | --- | --- | --- | --- |
| `RFC 9420` source text | *The Messaging Layer Security (MLS) Protocol*, Barnes, Beurdouche, Robert, Millican, Omara, Cohn-Gordon; file `rfc9420.md`, branch `main` of `github.com/mlswg/mls-protocol`, fetched 2026-12-14 from `raw.githubusercontent.com`; its front matter reads `docname: draft-ietf-mls-protocol-latest`, `category: std`; 6,175 lines, 263,078 bytes, sha256 `ec352c31f3db23e5…17c4a9`. Commit hash not obtainable (GitHub API refused); identity with the published RFC text unchecked (RFC host refused). | [mlswg-mls-protocol-rfc9420.md](../../../papers/mlswg-mls-protocol-rfc9420.md) | Introduction (lines 153–186); Cryptographic State and Evolution (lines 439–503); Credential Expiry and Revocation (lines 1304–1343); Remove (lines 3600–3626); Commit (lines 3877–3952); Forward Secrecy and Post-Compromise Security (lines 5126–5175) | reviewed, for the epoch and removal mechanism only; its security analysis, sizes, and cipher suites were not examined |
| Hyperledger Fabric "Private Data" reference | already captured for `E-fabric-private-data-arch` (sha256 `c259505e…50cb`); not refetched | [hyperledger-fabric-private-data-arch.rst](../../../papers/hyperledger-fabric-private-data-arch.rst) | "Private data collection definition" (lines 7–60); "Updating a collection definition" (lines 417–437); "Private data reconciliation" (lines 439–455) | reviewed |
| Zcash Protocol Specification | already captured for `E-zcash-protocol-spec`, commit `a8afa34` | [zcash-protocol-spec-a8afa34.tex](../../../papers/zcash-protocol-spec-a8afa34.tex) | §1.2 full viewing key (lines 3352–3355); diversified addresses sharing one incoming viewing key (lines 3690–3696) | reviewed, for those sentences only |

### Primary sources needed and not fetched

| Source needed | Why | Status |
| --- | --- | --- |
| `RFC 2627`, *Key Management for Multicast* (logical key hierarchy) | a rekey on removal whose cost is logarithmic in the number of parties, as an alternative to the linear rekey of the candidate | not attempted: the RFC Editor and IETF hosts are refused by the allowlist (recorded by earlier runs) |
| Naor, Naor, Lotspiech, *Revocation and Tracing Schemes for Stateless Receivers* (CRYPTO 2001; IACR ePrint 2001/059) | stateless broadcast revocation (subset cover) for the same purpose | not attempted: the ePrint host is refused |
| `draft-ietf-mls-pq-ciphersuites-08` | whether an MLS epoch could carry post-quantum keys | refused; belongs to `Q-entry-key-delivery-mls` |
| The published size of a `C12-MP` public parameter set | the per-epoch cost term | the existing position does not state it |

Consequence: no sub-linear rekey construction is examined from a primary text. The candidate below uses the existing position's suite unchanged and pays a rekey cost linear in the number of parties; the sub-linear alternatives are named as missing, not excluded.

## Part 1 — What the existing position fixes about scope (Source)

Each row quotes or closely paraphrases the existing position; the column on the right is this record's reading of what it constrains for a series (Deduction).

| ID | Source statement | What it constrains for a series |
| --- | --- | --- |
| P1 | "An access right is held against the content, and it authorizes decryption of **any live deployment of that asset**"; "the plaintext root is what establishes that two deployments are the same asset" (cryptography.md line 33). | An entitlement's object is one content; a series of different plaintexts is not one asset under this definition. |
| P2 | "A parameter set belongs to the asset, not to the deployment: every deployment of the asset carries a sidecar under every set live for the asset" (line 674, defined behavior); under the publisher lineage "every asset a publisher releases has an independent parameter set" (line 704). | One set per asset is defined behavior, not a normative invariant; per-asset isolation is a property of the publisher derivation. |
| P3 | A native credential "decrypts every capsule of every deployment under its parameter set" (line 160). Under `C12-MP` the credential is a short preimage `e` with `A·e = u`, asset scope, and "every valid credential recovers the identical `K`" from a capsule (Credential KEM, lines 415–420). | A credential's reach is exactly the set of capsules under its set. Under asset scope a credential is not bound to any one entitlement: every holder's credential opens every capsule of the set. |
| P4 | The `kem` family "provides the **credential-form** and **identity-scope** value identifiers"; `setup(scope)` takes a scope argument; the named scopes are entitlement scope (`C11a`, classical only) and asset scope (`C11c`, `C12-MP`) (lines 400–416). | The scope value set is an open identifier; the post-quantum suite offers asset scope only. |
| P5 | "The protocol-facing boundary delivers a native credential exactly once per ownership interval, inside the settlement that creates the interval … No confidential value is ever delivered outside this settlement" (lines 285–287). | A second credential for the same interval, under a second set, is outside the boundary as written. |
| P6 | "The native credential is issued for exactly one ownership interval of one entitlement"; the per-attempt check confirms the identity "holds the exact entitlement at the interval its credential was issued for" (lines 45–48). | The check keys on (entitlement, interval). |
| P7 | `evaluateAuthorization` verifies "current `tokenId` ownership, `tokenId → asset_root_64B` correspondence, active interval, and optional `valid_until` expiry" (blockchain.md line 175). | The view's correspondence is token to asset. |
| P8 | "Once an entitlement is minted and its credential delivered, the publisher cannot revoke it, deny its use, or prevent its transfer" (line 53); "Publisher discretion is a right over new issuance and forbidden over existing entitlements" (cryptography-requirements `R08`). | A series design may leave writing new entries to the author's discretion, but may not let the author exclude a current holder from what that holder's entitlement covers. |
| P9 | The reference client destroys the decrypted credential at `HARD` after a transfer out; "A modified client can preserve that material and is outside this guarantee" (lines 47, 820, 866–874); retained plaintext "is a Deliverable, Not a Leak" (line 65); `S01`, `S02`, `X05`: retained compatible inputs keep decrypting unchanged ciphertext. | The accepted residual is that a modified former holder keeps reading what its right covered. |
| P10 | `X21` (external): forward security "protects past ciphertexts after compromise rather than excluding old keys from future epochs (which needs per-epoch capsules or a forbidden read-path secret service, R07/X12)". | Excluding a former holder from content created later needs per-epoch capsules under material that holder never received. |
| P11 | "Because parameter sets are per asset … a leaked credential exposes exactly one asset" (line 896). Under `C12-MP` attribution of a leaked credential reaches the asset only, and two colluding holders strip it (`S27`; line 888). | A series-scoped set widens the blast radius of one leaked credential from one asset to everything under the set. |
| P12 | A deployment's plaintext "may itself hold … another ChainTorrent object with its own deployment, parameter set, and entitlements"; "an outer entitlement authorizes decryption of the outer cyphertext only" (line 214). | Nesting does not let one entitlement reach a series. |
| P13 | V2+ `StreamChannel` "rolling epoch-root anchors for live broadcasts" (blockchain.md line 170); `Subscription` `valid_until` predicates terminate "conforming `τ_soft` views and future deployment/stream-epoch issuance per `P15`/`X05`" (line 176). | The existing position already names an entitlement over a rolling series with per-epoch issuance, ended by expiry, and specifies no mechanism for it (lead). |
| P14 | `txMaxSize ≥ 1.5 MiB` "for atomic single-transaction `T3` delivery" (blockchain.md line 161); one Cat 5 settlement `E_n + π` is `319–350 KiB` (cryptography.md, Delivery Proof). | At most four Cat 5 settlements fit one transaction (`1536 / 350 ≈ 4.4`). |

## Part 2 — What the fetched precedents state (Source)

None of these is post-quantum in the form cited or sits inside the existing position's credential-delivery boundary; each is cited for the structure of a series key and of its ending, not as a candidate.

**MLS (`RFC 9420` source text).**

- M1 (lines 439–497): group state advances in epochs; "Each new epoch is initiated with a Commit message", which "uses the updated ratchet tree to distribute fresh entropy to the group. This fresh entropy is provided only to members in the new epoch and not to members who have been removed. Commits thus maintain the property that the epoch secret is confidential to the members in the current epoch."
- M2 (lines 3600–3626): a Remove proposal blanks the removed leaf and "the intermediate nodes along the path from L to the root"; the only proposal types that do not require a Commit path are `add`, `psk`, and `reinit` (lines 3940–3952), so a Commit covering a Remove carries a path, which is what re-keys the group without the removed member.
- M3 (lines 3912–3914): "A group member that has observed one or more valid proposals within an epoch MUST send a Commit message before sending application data. This ensures, for example, that any members whose removal was proposed during the epoch are actually removed before any application data is transmitted."
- M4 (lines 164–178): with symmetric "sender keys" distributed over pairwise channels, recovering from a compromised key "requires computation and communications resources that scale linearly with the size of the group"; the tree reduces update costs to "the log of the group size".
- M5 (lines 5158–5167): forward secrecy between epochs depends on deleting past private keys, and "There is thus a risk to forward secrecy as long as any member has not deleted these keys."
- M6 (lines 1335–1343): a member whose credential is revoked or expired is removed by a Remove in a Commit; the protocol treats expiry and revocation alike.

**Hyperledger Fabric private data.**

- F1 (lines 7–60): a collection names the organizations "allowed to retrieve and persist the collection data"; it spans every write to the collection, so it is a standing set of parties for a series of records.
- F2 (lines 417–437): membership changes by updating the collection definition, effective "when a peer commits the block with the updated chaincode definition"; "collections cannot be deleted".
- F3 (lines 439–448): "peers of organizations that are added to an existing collection will automatically fetch private data that was committed to the collection before they joined".
- Deduction: Fabric's ending is a dissemination policy over peers that hold plaintext, not a key change; a removed organization keeps what it received. It shows the series-scoped shape and joiner history; it has no cryptographic ending.

**Zcash.**

- Z1 (lines 3352–3355, 3690–3696): one full viewing key recognizes "both incoming and outgoing notes"; many diversified addresses "share the same full viewing key and incoming viewing key". Deduction: a viewing key is a key whose scope is every note to its addresses, past and future; the source states no per-note scope and no mechanism that ends a disclosed key's reach except new keys.

**What the precedents share (Deduction).** Each series key, once held, reaches everything encrypted under it. Ending a party's reach over later records is done, where it is done at all, by moving later records to fresh key material the departing party never receives (M1, M2), before any later record is sent (M3), at a cost linear in the group without a tree (M4). This agrees with the existing position's `X21` (P10).

## Part 3 — Instances examined and not carried

Terms. A **series** is an ordered run of private entries written by one author for a standing set of parties. An **ending** is any event after which a party no longer holds the view right to later entries: its transfer of the right, the lapse of a `valid_until`, or, under a form `Q-view-entitlement-form` might define, the author's removal of it. Each entry is a deployment as in `C-entry-native-suite` (one piece group, `Keyed` mode, two capsules).

### I1 — One series-scoped parameter set for the series' lifetime, no epochs

- **Mechanism (Composition):** the author runs `setup` once for the series; every entry's `Hash-Card` lists that set; each party receives one credential once, under one entitlement to the series; an ending is enforced only by the conforming client's per-attempt check.
- **Participants:** writing, the author holds the issuance secret and plaintext; delivery, each party holds one credential for the series' lifetime; ending, the former party's conforming client destroys its credential at `HARD` (P9); a modified former client keeps it.
- **Deduction:** by P3, the retained credential opens every capsule under the set, including those of entries written after the ending; by P10 (`X21`) and M1, nothing short of fresh per-epoch material excludes it. In the existing position the modified-client residual (P9) is bounded by what the holder's right covered, which is why retained material is tolerable there: the content it reaches is content the holder was entitled to and may keep as plaintext (line 65). Under I1 the residual reaches entries written after the right ended, which the former party never had a right to view.
- **Requirements:** `R02` ("readable only by parties with the access entitlement to view them") unmet for entries written after an ending, against a modified former party. Met against conforming clients. `R01`, `R03`, `R04`, `R05` as for the candidate below.
- **Disposition:** excluded as an instance (`X-series-set-without-epochs`), under the reading that `R02` covers modified former parties for entries written after their ending. That reading is the record's; whether the owner reads `R02` as binding conforming clients only, as the existing position does for one asset, is carried as an owner decision (Part 9). If the owner takes the weaker reading, I1 is the cheapest series construction (no rekey cost) and reopens.

### I2 — Per-entry entitlements whose credentials share one series set

- **Mechanism (Composition):** keep one entitlement per party per entry (so P1 is untouched) but issue all credentials under one set covering the series.
- **Deduction:** under `C12-MP` asset scope a credential is any short preimage of the set's one target and is not bound to an entitlement (P3, `S27`). A sale of the entitlement to one entry therefore hands the buyer, by the seller's `reissue`, a credential that opens every entry of the set. Transfer of one entry's right becomes transfer of reading rights over the whole series. Each mint still needs a delivery settlement, since P5 delivers a credential "exactly once per ownership interval", so the per-entry settlement term is not removed either.
- **Requirements:** `R02` unmet (the buyer of one entry reads all); cost not reduced.
- **Disposition:** excluded as an instance (`X-entry-entitlements-shared-set`). Reopens only with a post-quantum entitlement-scope credential KEM, which the existing position does not have (`S27`, `X34`).

### I3 — A series key delivered once as a private asset

- **Mechanism (Composition):** the author publishes a small private asset whose plaintext is a symmetric series key, mints one entitlement per party under `C-entry-native-suite`, and encrypts or wraps each entry's key under keys derived from the series key, with no capsule per entry.
- **Deduction:** once decrypted, the series key is plaintext of the key asset; by P12 an entry encrypted under it does not resolve "under its own entitlement" but under possession of that plaintext, so no per-attempt check gates entry reads, against P6 ("No conforming decryption occurs that is not covered by such a check"). The series key is one common value for every party, a "transport envelope around a common key", which cryptography-requirements `R04` states "does not satisfy" distinct per-window material; it is the shape `X02` and `X26` name. Its leak is unattributable and reaches the whole series, beyond the accepted Common Piece-Group Keys residual, which is "bounded per group and per deployment" (line 1071). An ending still needs a fresh series key for later entries.
- **Cost (Deduction):** it would replace two capsules per entry (`122.4–151.6 KiB` at Cat 5) with a wrap of tens of bytes, so it is the cheapest per entry of all instances.
- **Requirements:** `R02` unmet as a conforming design (no per-attempt check on entry reads); the existing position's `R04` (external) unmet.
- **Disposition:** excluded as an instance (`X-series-symmetric-key`). Reopens if the owner accepts, for private ledger entries, a common series key outside the per-attempt rule, which would change the existing position's authorization invariants and is not this area's to propose.

### I4 — The series as one asset, entries as its deployments

- **Mechanism (Composition):** register the series as one asset and each entry as a further deployment, so that one entitlement and one set reach every entry by P1 and P2 as written.
- **Deduction:** deployments of an asset are "Multiple deployments of the same plaintext content version", proven the same by a shared plaintext root (Distribution Invariants; line 33); entries have different plaintexts. An entitlement to the asset "authorizes decryption of any live deployment", so no ending short of transfer exists and a former holder's set reaches every later entry (as I1).
- **Disposition:** excluded as an instance (`X-entries-as-deployments`): it contradicts the content-identity invariant and fails `R02` as I1 does. Reopens never in this form.

### I5 — Puncturable or forward-secure keys for the series

Not re-examined: the existing position's `X21` excludes them for exactly this use (P10), and this record has no new evidence against it.

## Part 4 — Candidate: epoch-keyed series under the native suite (`C-entry-series-epoch`)

**Source of each element.** The credential KEM, envelope, delivery proof, `Keyed` mode, and per-entry deployment are the existing position's, unchanged (`C-entry-native-suite`). Epoch rekeying before the next record, excluding departed members, is MLS's mechanism (M1–M3) and the existing position's own direction (`X21`: "per-epoch capsules"; P13: "stream-epoch issuance" ended by `valid_until`). The series record, the epoch registry rule, and the per-epoch interval are this record's composition; no source adopts them.

### 4.1 Objects (Composition)

- **Series record** `S` on Layer 1: a 64-byte `series_id`, its author (the issuing authority), the current epoch index `e`, the list of epoch parameter-set digests `set_1 … set_e`, the height at which each epoch was opened, the height of the latest ending among its entitlements, and a declared joiner-history policy (section 4.4). It is the shape the existing position names as a `StreamChannel` with rolling epoch roots (P13), here carrying parameter-set digests.
- **Epoch parameter set** `set_e`: a `C12-MP` parameter set produced by `setup` for one epoch of one series, registered in the parameter-set registry with owner `(S, e)` rather than an asset. The KEM itself is unchanged: asset scope as `C12-MP` defines it, with the epoch in place of the asset (P3, P4). Under the publisher lineage its seed is derived with the series identifier and epoch index in place of the plaintext root (P2).
- **Series entitlement**: a 1:1 bearer entitlement bound to `S`, minted by the author, optionally with `valid_until` (blockchain.md line 176).
- **Per-epoch interval**: for each (series entitlement, epoch) the holder was delivered a credential for, an interval record holding the counter, the recipient's envelope keys, and the `bytes64` envelope digest. "Exactly once per ownership interval" (P5) then holds per (entitlement, epoch).
- **Entry**: a deployment as in `C-entry-native-suite`, whose `Hash-Card` lists `set_e` in `live_parameter_set_digests_64B[]`. Because the registry knows `set_e`'s owner `(S, e)`, the existing tuple already binds the entry to its series and epoch; no new `Hash-Card` field is needed (Deduction from blockchain.md line 167 and P2).

### 4.2 The registry rule (Composition)

`ContentRegistry` admits an entry `Hash-Card` listing `set_e` of series `S` only if all three hold, each a check over public state (`LC03`):

1. `set_e` is the current epoch's set of `S`;
2. no ending of any entitlement of `S` is ordered after epoch `e` was opened;
3. every entitlement of `S` current at that height holds a per-epoch interval for `e`.

Rule 2 is MLS's M3 made a consensus check: no entry is written to an epoch from which a party has since departed. Rule 3 is what keeps the author from excluding a current holder from an epoch (P8); the author's remaining discretion is whether to write at all, which is discretion over new issuance.

### 4.3 Lifecycle, each participant at each event

| Event | Author | Each current party | Departed party | Chain (validators, registry) | Swarm |
| --- | --- | --- | --- | --- | --- |
| Open series | runs `setup` for `set_1`, holds its issuance secret; registers `S` and `set_1` | — | — | records `S` and `set_1` with owner `(S, 1)` | — |
| Admit a party | mints a series entitlement; issues a credential under `set_e` and posts `E_n + π` (mint) | the new party holds its envelope and, at start-up, the decrypted credential in memory | — | verifies `π` with `0x0A`; records the entitlement and its interval for `e` | — |
| Write an entry | encrypts as a one-piece-group `Keyed` deployment under `set_e`; registers its `Hash-Card` | — | — | applies the registry rule (4.2) | holds ciphertext and sidecar (two capsules) |
| Read an entry | — | fresh state view: owns the series entitlement, its interval for `e` is current, `valid_until` not passed, `set_e` belongs to `S`; decapsulates locally and checks the `Keyed` root | — | serves the zero-gas view | serves ciphertext and sidecar |
| Ending by transfer | — | the seller reissues its `set_e` credential for the buyer and posts it (transfer); the buyer holds it | the seller's conforming client destroys its credentials at `HARD`; a modified client keeps `set_1 … set_e` credentials | verifies `π`; advances the interval; records the ending height | — |
| Ending by `valid_until` | — | — | the conforming client stops at the lapse; a modified client keeps its credentials | the lapse is public; it counts as an ending | — |
| Open the next epoch | runs `setup` for `set_{e+1}`; issues a credential under it for every current entitlement and posts each `E_n + π` | each receives its `set_{e+1}` credential | receives nothing under `set_{e+1}` | records `set_{e+1}`, then each per-epoch interval; the epoch is usable when rule 3 holds | — |
| After the next epoch | — | reads epochs it holds intervals for | with retained credentials reads only entries of epochs up to `e`, all of them written before its ending (rule 2) | — | — |

Deliveries that open an epoch may span several transactions (P14: at most four Cat 5 settlements each); the epoch is not usable until rule 3 holds, so a transfer during the opening only changes which holders rule 3 counts. The author's liveness is needed only to write, which only the author does.

### 4.4 History for joiners and buyers (Composition, with the choice left open)

What a party admitted or bought into mid-series may read of earlier entries is a policy the series record declares. The precedents differ: Fabric gives an added organization everything committed before it joined (F3); MLS gives a new member only the epochs from its joining on (M1). Three policies fit the rule of 4.2:

- **H-epoch:** a joiner receives the current epoch's credential and reads that epoch's earlier entries, nothing older. One settlement per joiner.
- **H-none:** admitting a party first opens a new epoch, so the joiner reads only later entries. Cost: one epoch opening (one settlement per current holder) per admission.
- **H-full:** when an epoch opens, the author adds a sidecar under the new set to every earlier entry of the series, as the existing position lets an asset's authority add a sidecar for a newly live set (line 674; Escrow Key Lineage, lines 727–729). The newest credential then reads the whole series. Cost: two capsules (`122.4–151.6 KiB` at Cat 5) per earlier entry per epoch opened, growing with the series.

Transfers. A sale is one atomic `T3` settlement (P14 allows at most four Cat 5 settlements per transaction). Under H-epoch and H-none the buyer receives the seller's current-epoch credential, so the right the buyer receives reads the current epoch on, and the seller's older epochs are not carried; under H-full the one credential reads everything. Whether a bearer series right may narrow at sale in this way is a question of entitlement form, handed to `Q-view-entitlement-form`.

### 4.5 Costs, as the existing position states the sizes (not re-measured)

| Item | When paid | Cat 5 size | Where |
| --- | --- | --- | --- |
| Two `C12-MP` capsules (piece group and `Keyed` verification secret) | per entry | `122.4–151.6 KiB` | Layer 2 swarm |
| `Hash-Card` tuple | per entry | not stated | Layer 1 |
| Settlement `E_n + π` | per admission; per transfer; per current holder at each epoch opening | `319–350 KiB` carried until `HARD` pruning, of which `E_n` `70.00–94.06 KiB` is kept permanently | Layer 1 |
| `C12-MP` parameter set | per epoch | **not stated** in the existing position | off chain, `bytes64` digest on chain |
| Series record update | per epoch opening and per ending | not stated | Layer 1 |

Deduction, steady state: an entry costs two capsules and a `Hash-Card`, with no settlement for any party; settlements are paid per membership event, not per entry. Under `C-entry-native-suite` each entry costs `k` settlements (`S-entry-cost-term`).

Deduction, worked case at Cat 5. A series of 100 entries of `1 KiB` for three parties A, B, C; C's `valid_until` lapses after entry 50; D is admitted for entries 51–100; policy H-epoch.

| Term | `C-entry-native-suite` | `C-entry-series-epoch` |
| --- | --- | --- |
| Settlements | 300 (three per entry) | 6 (three mints for epoch 1; two deliveries opening epoch 2; one mint of D into epoch 2) |
| Layer 1 carried until `HARD` pruning | `95,700–105,000 KiB` (`93.5–102.5 MiB`) | `1,914–2,100 KiB` (`1.87–2.05 MiB`) |
| Layer 1 kept permanently (`E_n`) | `21,000–28,218 KiB` (`20.5–27.6 MiB`) | `420.0–564.4 KiB` |
| Swarm (ciphertext and capsules) | `12,340–15,260 KiB` | `12,340–15,260 KiB` |
| Parameter sets | 100 | 2 |

The settlement term falls fifty-fold in this case; the swarm term is unchanged, and `C-entry-period-batch` remains the lever for it (4.6). In general the candidate pays `k` settlements per epoch opening against `k` per entry, so it saves whenever epochs are opened less often than entries are written; in the worst case, an ending before every write, it pays what the native suite pays plus one parameter set per entry.

### 4.6 Composition with other entries

- **Step 6:** unchanged. Each entry's `Keyed` verification secret is its reserved capsule under `set_e`, derived by every holder of an interval for `e`.
- **`C-entry-period-batch`:** composes within an epoch; batching entries of one epoch divides the per-entry capsule term as it does today.
- **Metadata (`S-baseline-exposure`):** the series record makes public that entries belong to one series, the epoch boundaries, and so the timing of every ending. This adds a linkage row to the exposure table of `Q-metadata-exposure`; it is handed there, not settled here.
- **Blast radius:** a leaked credential under `set_e` exposes every entry of epoch `e`, where under the native suite it exposes one entry (P11); attribution reaches the epoch's set only, and two colluding holders strip it (`S27`). The author bounds it by opening epochs on a schedule, at one settlement per holder per epoch.

### 4.7 Cases examined (Deduction)

| Case | Outcome |
| --- | --- |
| (a) One party, many entries | One mint, then entries with no settlement; one epoch for the series' life unless the author schedules more. |
| (b) Three parties, one lapse, one admission | The worked case of 4.5. |
| (c) A party sells its series right | One atomic settlement to the buyer; the next write needs a new epoch (rule 2), costing one settlement per current holder. |
| (d) An ending with no later write | No epoch is opened; nothing is paid; nothing later exists for the departed party to read. |
| (e) An ending and an entry in the same block | Consensus order decides; rule 2 is evaluated in that order, so an entry ordered after the ending is refused under the old epoch. |
| (f) A transfer that reverts below `HARD` after an epoch was opened for it | An unneeded epoch was paid for; no one gains or loses access. |
| (g) A transfer while an epoch is opening | Rule 3 is evaluated at use, against the holders current then; the buyer needs its own `set_{e+1}` delivery before the epoch is usable, and the seller's is void. |
| (h) More than four holders at an opening | The opening spans transactions (P14); entries wait until rule 3 holds; only the author's liveness is involved. |
| (i) A modified former party | Reads, with retained credentials, only entries written before its ending (rule 2); the same residual the existing position accepts for one asset (P9). |
| (j) A current holder passes a departed party its credential or plaintext | Outside any cryptographic control: plaintext redistribution is not prevented (cryptography-requirements `P08`), and a passed credential attributes only to the epoch (`S27`). The same as for one asset today. |
| (k) The author stops writing, or never opens a further epoch | No holder loses anything its right covered; writing is new issuance, which is the author's discretion (`R08`). |
| (l) The author tries to open an epoch without delivering to one current holder | Refused by rule 3; no entry can be written to that epoch. |
| (m) A successor deployment of an old entry | Must carry a sidecar under that entry's epoch set, as every later body carries every live set today (line 674); a set is retired only when no interval under it remains live (line 733). |
| (n) A departed party is later re-admitted | A fresh mint into the current epoch; its old credentials still read only its old epochs. |

## Part 5 — Requirement dispositions for `C-entry-series-epoch`

| ID | Disposition | Basis |
| --- | --- | --- |
| `R01` | Met if the seam conditions of Part 6 are held open; it needs a new chain record (series), a parameter-set owner other than an asset, a per-epoch interval, a further delivery-statement version, and a registry predicate, each additive by registration only if the first implementation does not hard-bind the items Part 6 names. | Part 6 |
| `R02` | Met as this record reads it: entries written after a party's ending are under sets it never received (rules 2–3), so neither its conforming nor a modified client reads them; entries written before its ending stay readable by a modified client, the residual the existing position accepts (P9). Which earlier entries joiners and buyers read is the declared policy of 4.4, and whether the bearer series right is the view entitlement `R02` means is `Q-view-entitlement-form`'s. | 4.2, 4.3, 4.7 (i) |
| `R03` | Met: `C12-MP`, `MlweEnvelopeAdapter`, `LNP22` with `0x0A`, `ML-DSA-87`, `KMAC256`, `AES-256-CTR`, as in `C-entry-native-suite`; nothing new is a primitive. | P3, step 8 |
| `R04` | Met: series record, epoch sets, entitlements, deliveries, and the registry rule in the chain layer; ciphertext and sidecars in the network layer; local decryption and `Keyed` checks in the reader. | 4.3 |
| `R05` | Met: every check the chain runs reads public state or verifies a public proof; consensus holds no secret and is never blocked by private data (`S-private-part-outside-consensus`). | 4.2 |
| `N01` | Nothing is built in the first implementation. | — |
| `P01` | Not engaged; the candidate concerns encrypted records, not hidden-value transfers. | — |

Consistency with the clauses the question names (Deduction):

- **"An entitlement binds to the asset."** Not satisfied as written: the series right binds to the series, which is not an asset under P1. The candidate needs the existing position's anticipated but unspecified series object (P13, `StreamChannel`, stream-epoch issuance) to be defined, with an entitlement bound to it. What the invariant protects carries over: no deployment-as-deniability, because rule 3 forces every epoch to reach every current holder and case (m) forces successor bodies to carry the epoch's set. This is a change to the existing position's definitions, not to this area's requirements.
- **Per-attempt authorization.** Kept: every read still needs a fresh state view at the declared tier; only the view's correspondence changes, from `tokenId → asset_root` (P7) to `tokenId → S` with `set_e → (S, e)` and the interval for `(tokenId, e)`.
- **Per-interval credentials (P5, P6).** Kept by defining the interval per (entitlement, epoch). As written, "exactly once per ownership interval" forbids a second credential for one interval; the candidate needs that sentence read, or amended, per parameter set.
- **No selective withholding (P8).** Kept by rule 3; the author's only discretion is over writing.

## Part 6 — Seam conditions for `Q-seam-conditions`

`SC-scope-open` is **confirmed**, and narrowed to what the candidate needs. Each row is a condition the first implementation must keep open so that `C-entry-series-epoch` can be introduced later by registration (`R01`); each is a Deduction from the clause cited, for `Q-seam-conditions` to check clause by clause.

| ID | Condition to hold open | Clause it constrains | Layer | Held open by the existing position? |
| --- | --- | --- | --- | --- |
| SC-scope-open (confirmed, restated) | The parameter-set registry keys a set's owner by a typed reference that may later name a series epoch, not by `asset_root` alone; the `kem` identity-scope value set stays an open identifier; nothing derives "one set, one asset" structurally (for example, a set digest stored only inside an asset record). | "A parameter set belongs to the asset" (cryptography.md line 674, defined behavior); `R11` registries (blockchain.md line 47); `kem` identity-scope identifiers (lines 400–416) | chain | The identifier is open; the one-asset binding is defined behavior, so it is at risk in the first implementation's storage layout. |
| SC-series-record | A further chain record kind (a series, or the `StreamChannel` the existing position names for V2+) can be registered later and referenced by entitlements and parameter sets. | blockchain.md line 170 (`StreamChannel`), line 176 (stream-epoch issuance) | chain | Named as V2+, without a format. |
| SC-entitlement-target | An entitlement's bound object is a typed reference, so a later entitlement can bind to a series; `evaluateAuthorization`'s correspondence check sits behind the entitlement-state adapter so a series correspondence can be admitted. | "An Entitlement Binds to the Asset" (line 33); `tokenId → asset_root_64B` correspondence (blockchain.md line 175) | chain | Not stated either way. |
| SC-interval-per-set | The interval record can later be keyed by (entitlement, parameter set), so a holder may hold one delivered credential per epoch. | "exactly once per ownership interval" (lines 285–287); "issued for exactly one ownership interval of one entitlement" (line 47) | chain | No; as written one interval holds one credential. |
| SC-statement-version | The delivery transcript's asset field and purpose codes stay versioned, so a later statement version can carry a series and epoch, and an epoch-opening purpose. | "a further version is a further transcript description that changes nothing else"; purposes 1–4 as sixteen-bit codes (lines 449–451) | chain | Yes, as written. |
| SC-registration-predicate | `Hash-Card` registration can later admit a predicate keyed by the listed set's owner, so the registry can refuse an entry under a stale epoch. | `ContentRegistry` `Hash-Card` admission (blockchain.md line 167) | chain | Not stated either way. |

None of these requires building private entries in the first implementation; each is a constraint on how the first implementation stores and keys records it builds anyway. This bears on `I01` in the same direction as the other questions' seam conditions.

## Part 7 — Answer

**Can a credential span a series of entries for a standing set of parties?** Yes, as a composition: one `C12-MP` credential per party per epoch of a series, with a fresh parameter set opened before any entry written after an ending (`C-entry-series-epoch`). It uses the existing position's suite unchanged and needs no new primitive.

**Identity scope.** `C12-MP`'s asset scope, applied to one epoch of one series in place of one asset. No entitlement scope is needed or available post-quantum (`S27`).

**Entitlement form.** A 1:1 bearer entitlement bound to a series record, optionally with `valid_until`; the per-attempt view checks it against a per-epoch interval. Whether this bearer form is the view entitlement `R02` means for ledger entries, and whether a sale may narrow the history a right reads, stays with `Q-view-entitlement-form`.

**Cost per entry.** Two capsules (`122.4–151.6 KiB` at Cat 5) and a `Hash-Card`, with no settlement; settlements move from per entry to per membership event (one per admission or sale, one per current holder per epoch opening). In the worked case the settlement term falls from 300 to 6. The per-epoch parameter-set size is not stated in the existing position.

**Ending a party's access.** An ending (sale or `valid_until` lapse) forces a new epoch before the next entry, enforced by the registry over public state; the departed party never receives the new set, so neither a conforming nor a modified client of it reads later entries. What it read before its ending it may keep, the residual the existing position already accepts. The precedent for this mechanism is MLS's epoch Commit (M1–M3); the existing position's `X21` states it as the only route.

**Consistency with the named clauses.** Per-attempt authorization and no-selective-withholding are kept. "An entitlement binds to the asset" and "exactly once per ownership interval" are not kept as written: the candidate needs the existing position's anticipated series object (`StreamChannel`, stream-epoch issuance) defined, and the interval read per parameter set. Those are changes to the existing position's definitions that this area may propose and not adopt.

**Instances excluded.** A series set without epochs (`X-series-set-without-epochs`, under the record's reading of `R02`); per-entry entitlements sharing one set (`X-entry-entitlements-shared-set`); a series symmetric key (`X-series-symmetric-key`); entries as deployments of one asset (`X-entries-as-deployments`).

**Completion.** The series credential is a candidate, and `SC-scope-open` is confirmed, narrowed, and joined by five further seam conditions.

## Part 8 — Proposed entries for integration

### Settled reasoning

| ID | Conclusion | Limit and reopening condition |
| --- | --- | --- |
| S-series-ending-needs-epoch | A party whose view right over a series ends can be kept from entries written later only by writing those entries under key material it never received, and before any of them is written; a credential that spans the series without epochs leaves a modified former party reading every later entry. Support: `X21` and `S01`/`S02` of the cryptography notebook (external); `E-rfc9420-mls` M1–M3; P3. | Holds while a credential under a set opens every capsule of that set; reopens on a construction that removes an old credential's reach over later capsules by an operation neither the old holder nor a read-path secret service performs (`X21`'s own reopening condition). |
| S-series-cost-moves-to-membership | Under `C-entry-series-epoch` the per-recipient settlement term moves from each entry to each membership event: one per admission or sale, and one per current holder per epoch opening; an entry costs its two capsules and its `Hash-Card`. Support: `E-pt-crypto-spec`, `E-pt-blockchain-spec` sizes; Part 4.5 worked case. | Uses the existing position's published sizes, not measurements; the per-epoch parameter-set size is missing. Reopens if those sizes change. |

Proposed addition to the limit column of `S-entry-cost-term`: "A series scope (`C-entry-series-epoch`) moves the per-recipient term from entries to membership events; this entry holds for entries delivered one asset at a time."

### Candidate

`C-entry-series-epoch`, recorded in full in Part 4: source and version (existing position as read 2026-12-14, `E-pt-crypto-spec`, `E-pt-blockchain-spec`; epoch precedent `E-rfc9420-mls`; series-object lead `E-pt-streamchannel`); mechanism (4.1–4.2); assumptions (the existing position's series object is defined, the interval is keyed per parameter set, and the bearer series right is accepted as the view form or replaced by the form `Q-view-entitlement-form` settles); participants by lifecycle event (4.3); costs (4.5); cases examined (4.7); dispositions (Part 5). Status: candidate, as a composition; the joiner-history policy (4.4) is open.

### Exclusions

| ID | Method | Disposition and reason | Reopen only if |
| --- | --- | --- | --- |
| X-series-set-without-epochs | One parameter set for a series' lifetime, one credential per party, endings enforced only by the conforming client's per-attempt check (I1). | Excluded as an instance: a modified former party reads entries written after its ending, which `R02` as read here forbids (P3, P9, `X21`). | The owner reads `R02` for ledger entries as binding conforming clients only, as the existing position does for one asset. |
| X-entry-entitlements-shared-set | Per-entry entitlements whose credentials are issued under one shared series set (I2). | Excluded as an instance: under `C12-MP` asset scope a credential is not bound to an entitlement, so the sale of one entry's right gives the buyer every entry (`R02`), and per-entry settlements remain. | A post-quantum entitlement-scope credential KEM exists (`S27`, `X34`). |
| X-series-symmetric-key | A symmetric series key delivered once as a private asset, with entry keys derived from or wrapped under it (I3). | Excluded as an instance: entry reads are gated by possession, not by a per-attempt entitlement check (cryptography.md lines 45–48, 214); a common key fails the external `R04` and exceeds the accepted common-key residual (line 1071). | The owner accepts, for ledger entries, a common series key outside the per-attempt rule, which would change the existing position's authorization invariants. |
| X-entries-as-deployments | A series registered as one asset with each entry as a deployment (I4). | Excluded as an instance: deployments of an asset carry the same plaintext content version (line 33); and a former holder's set would reach every later entry, as in I1. | Never in this form. |

### Evidence

| ID | Primary source | Level | Use |
| --- | --- | --- | --- |
| E-rfc9420-mls | Barnes, Beurdouche, Robert, Millican, Omara, Cohn-Gordon, *The Messaging Layer Security (MLS) Protocol*, source text `rfc9420.md` (front matter `docname: draft-ietf-mls-protocol-latest`), branch `main` of `github.com/mlswg/mls-protocol`, fetched 2026-12-14 (sha256 `ec352c31f3db23e5…17c4a9`, 263,078 bytes; commit hash not obtained; identity with the published RFC text unchecked, RFC host refused). Captured: [mlswg-mls-protocol-rfc9420.md](../../../papers/mlswg-mls-protocol-rfc9420.md). | reviewed, for the epoch and removal mechanism only | Passages: Introduction (153–186), Cryptographic State and Evolution (439–503), Credential Expiry and Revocation (1304–1343), Remove (3600–3626), Commit (3877–3952), Forward Secrecy and Post-Compromise Security (5126–5175). Claims M1–M6. Supports `S-series-ending-needs-epoch` and the epoch mechanism of `C-entry-series-epoch`. Cipher suites, sizes, and security analysis not examined. |
| E-pt-streamchannel | [blockchain.md](../../../blockchain.md) line 170 (V2+ rolling `StreamChannel` epoch-root anchors) and line 176 (`Subscription` `valid_until` terminating "future deployment/stream-epoch issuance"), with `BS35` and `BS36`, as read 2026-12-14. | lead | The existing position names a series object with per-epoch issuance ended by expiry and gives no mechanism. Supports the series record of `C-entry-series-epoch` as anticipated, not as specified. |
| E-pt-crypto-ledger | [cryptography-research-notebook.md](../../../../cryptography/cryptography-research-notebook.md) `S01`, `S02`, `S27`, `X05`, `X21`, `X26`, `X34`, and [cryptography-requirements.md](../../../../cryptography/cryptography-requirements.md) `R04`, `R08`, `R11`, `P08`, `P15`, external group, as read 2026-12-14. | reviewed, for their stated text; the logs behind them were not re-checked | Supports `S-series-ending-needs-epoch`, the four exclusions, and the withholding and residual readings of Part 5. |

Existing entries read at further passages: `E-pt-crypto-spec` (cryptography.md lines 33, 45–48, 53, 65, 158–160, 214, 285–287, 400–426, 449–451, 674–710, 721–735, 820, 866–898, 1069–1073); `E-pt-blockchain-spec` (blockchain.md lines 47, 161, 167, 174–176); `E-fabric-private-data-arch` (lines 7–60, 417–455; claims F1–F3); `E-zcash-protocol-spec` (lines 3352–3355, 3690–3696; claim Z1).

## Part 9 — What is missing, owner decisions, and handoffs

### Missing

- A rekey whose cost is sub-linear in the number of parties (logical key hierarchy, `RFC 2627`; subset-cover revocation, Naor–Naor–Lotspiech, ePrint 2001/059; MLS's ratchet tree, M4): not examined from a primary text for use inside the credential-delivery boundary; the RFC and ePrint hosts are refused, and MLS's tree uses HPKE outside that boundary.
- The size of a `C12-MP` public parameter set, which is the per-epoch cost term.
- Whether `rfc9420.md` on `main` is byte-identical to the published `RFC 9420`.
- Whether the existing position's owner would define the series object and the per-set interval; this area can propose them and cannot adopt them.

### Owner decisions carried (none blocks this question)

- Whether `R02` binds modified former parties for entries written after their ending (decides `X-series-set-without-epochs`, and with it whether the cheaper I1 is admissible).
- Which joiner-history policy (H-epoch, H-none, H-full) a series declares, and whether it is the author's choice per series.
- Whether the larger blast radius of a leaked credential (one epoch instead of one entry) is acceptable for `UC07`, given the author can bound it by scheduled epochs.

### Handoffs

- To `Q-seam-conditions`: `SC-scope-open` confirmed as restated, and `SC-series-record`, `SC-entitlement-target`, `SC-interval-per-set`, `SC-statement-version`, `SC-registration-predicate`.
- To `Q-view-entitlement-form`: whether a bearer series right is the view entitlement for ledger entries; whether a sale may narrow the history a right reads (4.4); author-initiated removal, which the bearer form does not allow and the candidate would accommodate as one more kind of ending.
- To `Q-metadata-exposure`: the series record publishes series membership of entries, epoch boundaries, and the timing of endings; a linkage row for its exposure table.
- To `Q-entry-key-delivery-mls`: the `RFC 9420` source text is reachable at `raw.githubusercontent.com/mlswg/mls-protocol/main/rfc9420.md` and is captured; the `0x0022` draft remains unfetched.
