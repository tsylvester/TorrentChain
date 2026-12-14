# Q-entry-key-delivery-mls — Working Record

Area: `blockchain/private-transactions`. Question, from the [research queue](../../../private-transactions-research-notebook.md#research-queue): "Can an `MLS` `0x0022` group deliver entry keys to view-entitled parties inside the credential-delivery boundary, and with what membership rules, sizes, and verification?" It bridges step 4 of the [backward chain](../../../private-transactions-research-notebook.md#step-4--only-view-entitled-parties-obtain-the-entry-key) ("Only view-entitled parties obtain the entry key"). It was proposed by [Q-entry-key-delivery](../../../private-transactions-research-notebook.md#q-entry-key-delivery), which left the `MLS` alternative "neither candidate nor excluded" because the primary texts could not be fetched.

Required output (queue): from fetched `RFC 9420` and `draft-ietf-mls-pq-ciphersuites-08`, the add and remove mechanism and who can perform it, message sizes, what a settlement could verify, composition with step 6, and each requirement's disposition. Completion condition: the instance is a candidate or excluded.

## Reopening check

Read before the work began: the notebook's Settled Reasoning, Candidate Register (in particular `C-entry-native-suite`, `C-entry-period-batch`, `C-group-encrypted-mesh-block`), Answered Questions (`Q-entry-key-delivery`, `Q-metadata-exposure`), the Exclusion and Deferral Ledger, and the critical path's Do Not Re-Propose table.

- `X-entry-mlkem-unproved-wrap` excludes a proof-less per-recipient `ML-KEM-1024` wrap of a common entry key. This record does not reopen it. It finds (Part 4) that the `MLS` Welcome is itself an instance of that mechanism, and applies the exclusion's reasoning as it stands.
- `X-public-mls-group-ops` excludes unencrypted `MLS` group operations over public gossip where a profile declares membership hidden. This record applies it unchanged where a composition would publish group operations.
- The `MLS` entry in [Q-entry-key-delivery](../../../private-transactions-research-notebook.md#alternatives-examined-for-q-entry-key-delivery) was left open, not settled or excluded. Taking it up is the question's own obligation; the new evidence is the fetched primary texts listed below.
- The existing position's own entries on `MLS` (`BS21`, `BS42`, `BE96` in [blockchain-research-notebook.md](../../../blockchain-research-notebook.md)) place `0x0022` groups in Layer 2 for geo-tags. Nothing here changes them; this record asks only whether the same mechanism can carry entry keys under the credential-delivery boundary.

## Statement separation

Each finding is labelled as one of three kinds: **Source** (what a cited text states, with its line numbers in the captured text), **Deduction** (what this record concludes from cited statements), or **Composition** (a construction this record proposes that no cited source adopts).

## Sources and access

### Fetched and captured (2026-12-14, through `raw.githubusercontent.com`)

| Ref | Source and version | Capture | Level for this area |
| --- | --- | --- | --- |
| M | *The Messaging Layer Security (MLS) Protocol*, the working group's kramdown source `rfc9420.md` on branch `master` of `github.com/mlswg/mls-protocol` (Barnes, Beurdouche, Robert, Millican, Omara, Cohn-Gordon). 6,175 lines, 263,078 bytes, sha256 `ec352c31f3db23e5…74c32`. Its `docname` field reads `draft-ietf-mls-protocol-latest`; its IANA table lists the base suites as "RFC 9420". The commit hash could not be read (the GitHub API is refused for this repository). | [rfc9420-mlswg-mls-protocol-master.md](../../../papers/rfc9420-mlswg-mls-protocol-master.md) | reviewed, for the sections listed below; identity with the RFC Editor's published `RFC 9420` text is not checked |
| Q | *ML-KEM and Hybrid Cipher Suites for Messaging Layer Security* (Mahy, Barnes), kramdown source `draft-ietf-mls-pq-ciphersuites.md` on branch `main` of `github.com/mlswg/mls-pq-ciphersuites`, editor's copy (`docname: draft-ietf-mls-pq-ciphersuites-latest`). 226 lines, 15,262 bytes, sha256 `5290c069b2ba7d13…3c32`. The rendered text on branch `gh-pages` (503 lines, sha256 `3e7687169d3dd81d…5e06`, not captured) is dated "14 December 2026", expires "17 June 2027". | [draft-ietf-mls-pq-ciphersuites-latest.md](../../../papers/draft-ietf-mls-pq-ciphersuites-latest.md) | reviewed, whole text; whether it equals the `-08` revision `BE96` cites is not checked |
| H | *Post-Quantum and Post-Quantum/Traditional Hybrid Algorithms for HPKE* (Barnes et al.), kramdown source `draft-ietf-hpke-pq.md` on branch `main` of `github.com/hpkewg/hpke-pq`, editor's copy (`docname: draft-ietf-hpke-pq-latest`). 449 lines, 18,371 bytes, sha256 `bddd3323d8d1ba37…c1d3`. | [draft-ietf-hpke-pq-latest.md](../../../papers/draft-ietf-hpke-pq-latest.md) | reviewed, for the ML-KEM section, Security Considerations, and the KEM table |

Passages of M examined, by line in the capture:

- Introduction cost statements (170–185).
- Protocol Overview (371–438).
- Cryptographic State and Evolution (439–503).
- External Joins (693–731).
- Relationships between Epochs (732–760).
- Ratchet Tree Concepts (815–822).
- Views of a Ratchet Tree (978–1000).
- Cipher Suites and Public Key Encryption (1043–1067, 1136–1172).
- Credentials, Credential Validation, Credential Expiry and Revocation (1218–1343).
- Content Authentication and Public Message (1524–1612).
- Leaf Node Contents (1819–1895).
- Ratchet Tree Evolution (2046–2080).
- Update Paths (2263–2310).
- Key Schedule (2613–2700).
- Exporters, Resumption PSK, Epoch Authenticators (3032–3088).
- Key Packages (3256–3328).
- Group Creation (3351–3365).
- Reinitialization and Subgroup Branching (3438–3495).
- Group Evolution, Proposals, Add, Update, Remove (3496–3626).
- External Proposals and External Senders (3723–3775).
- Proposal List Validation (3776–3843).
- Commit (3877–3994).
- Adding Members, Joining via Welcome (4212–4345).
- Joining via External Commits (4443–4520).
- Sequencing (4827–4859).
- Application Messages, Padding, Restrictions (4860–4913).
- Confidentiality of Group Secrets (4957–4971).
- Confidentiality of Group Metadata (5009–5094).
- Authentication (5095–5125).
- Forward Secrecy and Post-Compromise Security (5126–5175).
- Delivery Service Compromise, Authentication Service Compromise, Additional Policy Enforcement, Group Fragmentation by Malicious Insiders (5205–5296).

Passages of Q examined: the whole text; cited below at Introduction (81–95), Post-quantum KEM Cipher Suites (96–144), IANA tables (145–185), Security Considerations (187–219).

Passages of H examined: ML-KEM (149–228), Security Considerations (321–371), Updated ML-KEM KEM Entries (383–396).

### Existing position read (adopted by concept `R01`)

- [cryptography.md](../../../../cryptography/cryptography.md): Credential Delivery (Credential Delivery Boundary) and its three obligations; Credential KEM, "What the interface constrains"; `MlKemPairwiseAdapter`; Plaintext Root Disclosure Modes, as cited in [Q-entry-key-delivery](../Q-entry-key-delivery/working-record.md). Read on 2026-12-14.
- [blockchain.md](../../../blockchain.md): the Layer 2 row of the Three-Layer Architectural Firewall; Subgroup-Private ZKP Geo-Tag; Layer-2 Subgroup-Indecipherable + Post-Quantum ZKP Geo-Tags; Open Problem 3. Read on 2026-12-14.
- [blockchain-research-notebook.md](../../../blockchain-research-notebook.md), as a source only: `BS03` (`ML-DSA-87` sizes), `BS21`, `BS42`, `BE96`, `BQ17`.
- This area's [notebook](../../../private-transactions-research-notebook.md) and [critical path](../../../private-transactions-critical-path.md), and the [requirements](../../../private-transactions-requirements.md) (`R01`–`R05`, `N01`, `P01`, `I01`).

### Not fetched

| Source | Attempt | Bearing |
| --- | --- | --- |
| `RFC 9420` as published by the RFC Editor | `www.rfc-editor.org` refused by the network allowlist (`connect_rejected, HTTP 403`) | M is the working group's source named `rfc9420.md`; byte identity with the published RFC is unchecked. |
| `draft-ietf-mls-pq-ciphersuites-08` | `www.ietf.org` and `datatracker.ietf.org` refused (`HTTP 403`) | Q is the editor's copy, not the numbered `-08`. Its `0x0022` row matches what `BE96` records for `-08` (KEM `0x0042`, KDF `0x0002`, AEAD `0x0002`, `SHA384`, `mldsa87`). |
| `FIPS 203` (ML-KEM), `FIPS 204` (ML-DSA), `RFC 9180` (HPKE), `FIPS 180-4` | not attempted again; [Q-entry-key-delivery](../Q-entry-key-delivery/working-record.md) recorded the NIST and RFC hosts refused | `ML-KEM-1024` sizes are taken from H's IANA table. `ML-DSA-87` sizes (`4,627 B` signature, `2,592 B` key) are the existing position's (`BS03`), unchecked here. `KDF.Nh` for `HKDF-SHA384` and the `AES-256-GCM` tag length are written as symbols, because no fetched text states them. |
| `mlswg.github.io` rendered editor's copies | refused (`HTTP 403`) | none; the kramdown sources were read instead. |

## Part 1 — The mechanism, as the sources state it

Each claim is **Source** unless marked. Line numbers are in the capture of M unless another ref is named.

### 1.1 Groups, epochs, and the exported key

- **M1.** "In each epoch, a set of authenticated _members_ agree on an _epoch secret_ that is known only to the members of the group in that epoch … MLS ensures that only the members in the current epoch have access to the epoch secret" (405–411). "This fresh entropy is provided only to members in the new epoch and not to members who have been removed" (494–496).
- **M2.** The epoch secret is derived from "The init secret from the previous epoch", "The commit secret for the current epoch", and "The GroupContext object for current epoch" (2655–2657, key schedule diagram 2660–2700).
- **M3.** `MLS-Exporter(Label, Context, Length) = ExpandWithLabel(DeriveSecret(exporter_secret, Label), "exported", Hash(Context), Length)`. "The exported values are bound to the group epoch from which the `exporter_secret` is derived"; refreshing them after each Commit is RECOMMENDED (3032–3055).
- **M4.** A Welcome gives new members "the secrets they need to participate in the epoch initiated by the Commit message"; they "will not be able to decrypt or verify the Commit message" (4273–4276). Resumption PSKs link epochs so that members agree on a key "if and only if they were members of the group during the epoch from which the resumption key was extracted" (742–746).

### 1.2 Adding a member

- **M5.** A client pre-publishes a KeyPackage carrying an `init_key`, a `LeafNode`, and a signature; KeyPackages "are intended to be used only once" (3256–3302). The LeafNode carries `encryption_key`, `signature_key`, `credential`, `capabilities`, source-specific fields, extensions, and a signature (1819–1877).
- **M6.** An Add proposal carries the KeyPackage; it "is applied after being included in a Commit message" (3545–3575). Proposals and Commits are "sent from one member of a group to the others" (433–434), and "A member of the group or a new member broadcasts a Commit message" (3504–3505).
- **M7.** The committer sends a Welcome to each new member. The group information is encrypted under a key derived from the `joiner_secret`, and "The `joiner_secret` is then encrypted to each new member using HPKE" (4260–4287): `encrypted_group_secrets = EncryptWithLabel(init_key, "Welcome", encrypted_group_info, group_secrets)` (4335–4341). `EncryptWithLabel` is HPKE `SealBase` in Base mode (1136–1166).
- **M8.** "The Welcome message corresponding to a Commit MUST NOT be delivered to a new joiner until it's clear that the Commit has been accepted"; applications "MUST have an established way to resolve conflicting Commit messages for the same epoch" (4838–4853).
- **M9.** External join: a member publishes a GroupInfo with an `external_pub` key, and the joiner adds itself with an external Commit (693–731, 4443–4520). "Each GroupInfo object can be used for one external join, since that external join will cause the epoch to change"; "The information in a GroupInfo is not generally public information" (4475–4486). An external Commit may contain at most one Remove, "with which the joiner removes an old version of themselves" (3830–3834).
- **M10.** An `external` sender, pre-provisioned through the `external_senders` group context extension, may send `add`, `remove`, `psk`, `reinit`, and `group_context_extensions` proposals, only as PublicMessage (3723–3775). Committing remains a member's act (M6), except the joiner's own external Commit (M9).

### 1.3 Removing a member

- **M11.** A Remove proposal names a leaf index; applying it blanks the leaf and its direct path (3600–3626). A Commit covering a Remove must carry an UpdatePath (`path`), which "is required to evict the removed member" (3940–3979). A regular Commit's list is invalid if "It contains a Remove proposal that removes the committer" (3790).
- **M12.** "Forward secrecy between epochs is provided by deleting private keys from past versions of the ratchet tree … There is thus a risk to forward secrecy as long as any member has not deleted these keys" (5158–5166). Post-compromise security takes effect "when the members of the group process the relevant Commit, not when the sender creates it" (5146–5156).

### 1.4 Who decides membership

- **M13.** "MLS enables any participant to add or remove members of a group; a DS could enforce a policy that only certain members are allowed to perform these operations" (5245–5254). Proposal-list validation may be extended by "application-level permissions to add members" (3821–3823); a Commit list is invalid if it adds a member "when the sender does not have the application-level permission to add new users" (3918–3921).
- **M14.** Membership is authenticated by credentials validated with an Authentication Service, whose identifier policy "the application" specifies (1265–1303). "MLS assumes a trusted AS but a largely untrusted DS" (383). "A compromised AS can assert a binding for a signature key and identity pair of its choice, thus allowing impersonation" (5228–5244). A member may Remove another whose credential expired or was revoked (1304–1343).
- **M15.** A compromised DS "can selectively delay or remove" messages and "can permanently block messages to and from a group member", and, where it orders Commits, can prevent "a member from ever having its Commits applied" (5205–5227).

### 1.5 What can be checked, and by whom

- **M16.** Every FramedContent carries a signature by the sender (`SignWithLabel` over `FramedContentTBS`, which includes the GroupContext for member and `new_member_commit` senders); a Commit also carries a `confirmation_tag = MAC(confirmation_key, confirmed_transcript_hash)`; a PublicMessage from a member carries a `membership_tag`, "a MAC over the message, under a key derived from the group secrets" (1524–1612, 5097–5102).
- **M17.** "The UpdatePath syntax allows the sender to encrypt arbitrary, unrelated secrets. The syntax also does not guarantee that the encrypted path secret for a given node corresponds to the public key provided for that node." Malformed Commits "can only be recognized by certain members of the group"; "MLS does not provide a built-in mechanism for such acknowledgements" (5256–5296).
- **M18.** MLS does not protect KeyPackages, GroupInfo, the unencrypted part of a Welcome, PublicMessage Proposals and Commits, PrivateMessage headers, or ciphertext lengths; an observer may infer group ID, epoch, extensions, and membership (5009–5094).

### 1.6 The `0x0022` suite

- **Q1.** `0x0022` is `MLS_256_MLKEM1024_AES256GCM_SHA384_MLDSA87`, with HPKE KEM `0x0042`, KDF `0x0002`, AEAD `0x0002`, hash `SHA384`, and signature `mldsa87` (Q 145–185). For ML-DSA suites the `SignaturePublicKey` is the `pkEncode` key and `SignWithLabel` uses ML-DSA with an empty context (Q 141–142).
- **Q2.** The first eight suites "provide authenticity against classical attacks only"; "The last three cipher suites also use post-quantum signature algorithms" (Q 189–195). "Security levels for an MLS cipher suite take the security level of the weakest component" (Q 119).
- **H1.** KEM `0x0042` is ML-KEM-1024 with `Nsecret = 32`, `Nenc = 1568`, `Npk = 1568`, `Nsk = 64` (seed form), and no `AuthEncap` (H 214–216, 383–396). HPKE with an IND-CCA KEM is IND-CCA2; ML-KEM is stated to meet `LEAK-BIND-K-PK` and `LEAK-BIND-K-CT` (H 321–350).

## Part 2 — Message sizes under `0x0022`

**Deduction**, from the structures in M and the sizes in H and `BS03`. Inputs: ML-KEM-1024 encapsulation key and HPKE `enc` `1,568 B` each (H1); ML-DSA-87 public key `2,592 B` and signature `4,627 B` (`BS03`, existing position, `FIPS 204` unchecked here); `Nh` the `HKDF-SHA384` output length and `τ` the `AES-256-GCM` tag length, both left as symbols (no fetched text states them; neither changes a figure below by more than a few hundred bytes). Each figure is a lower bound over the dominant fields: it omits length prefixes, the credential body, capabilities, lifetimes, and extensions. `G` is the number of members; a full, unblanked tree of `G = 2^d` leaves is assumed, so a filtered direct path has `d` nodes, each with a resolution of one node.

| Object | Dominant fields | Lower bound |
| --- | --- | --- |
| LeafNode | `encryption_key` + `signature_key` + signature (M5) | `1,568 + 2,592 + 4,627 = 8,787 B` |
| KeyPackage, published once per joiner | `init_key` + LeafNode + signature (M5) | `14,982 B` (about `14.6 KiB`) |
| Add proposal by value | one KeyPackage (M6) | `14,982 B` |
| Welcome, per joiner | `KeyPackageRef` + HPKE `enc` + sealed `GroupSecrets` (joiner secret, optional path secret) (M7) | `1,568 + 3·Nh + τ`, about `1.7 KB` |
| Welcome, once per Commit | sealed GroupInfo: GroupContext, `confirmation_tag`, signer index, signature (4212–4258) | `4,627 + Nh + τ` plus GroupContext; with the optional `ratchet_tree` extension add the tree, at least `G·8,787 + (G−1)·1,568 B` |
| UpdatePath | LeafNode + `d` × (`encryption_key` + one HPKE ciphertext of a path secret) (2263–2310) | `8,787 + d·(3,136 + Nh + τ)` |
| Commit framing | sender signature, `confirmation_tag`, and for a PublicMessage the `membership_tag` (M16) | `4,627 + 2·Nh` |

Worked cases (Deduction, same assumptions; the numbers take `Nh = 48` and `τ = 16` as placeholders, unchecked against `RFC 9180` and `SP 800-38D`, and a GroupContext of about `0.2 KB`):

| Event | Messages | Lower bound |
| --- | --- | --- |
| Add one party to a group of 3, "partial" Commit without path (M11: `add` needs no path) | Commit with Add by value + framing; Welcome to one joiner without the tree | `≈ 19.7 KB` Commit; `≈ 6.5 KB` Welcome |
| The same, Welcome carrying the tree (`G = 4`) | tree term `4·8,787 + 3·1,568` | Welcome `≈ 46 KB` |
| Remove one party from a group of 4 | Commit with Remove (`4 B` index) and mandatory UpdatePath, `d = 2` | `≈ 19.9 KB` |
| Remove one party from a group of 16 | `d = 4` | `≈ 26.3 KB` |
| A new entry while membership is unchanged | none: the entry key is `MLS-Exporter(label, entry context, Length)` of the current epoch (M3) | `0 B` of key delivery |

Against [S-entry-cost-term](../../../private-transactions-research-notebook.md#settled-reasoning) (one settlement per party per entry, `319–350 KiB` carried and `70.00–94.06 KiB` kept at Cat 5), the `MLS` cost is paid per membership change, not per entry and party, and a membership change is one to two orders of magnitude smaller. This comparison is between published structure sizes, not measurements; the gap is the reason the question is worth closing, and it does not by itself bear on conformance.

## Part 3 — What a settlement could verify

The settlement contract is not a group member and holds no group secret (`S-private-part-outside-consensus`; Consensus Orders Scarcity and Never Holds Secrets, `BS01`). Each row is a **Deduction** from the claims cited.

| Check | Possible for a non-member contract? | Basis |
| --- | --- | --- |
| A Commit, Proposal, or KeyPackage is signed by the key in a given LeafNode | Yes, with `ML-DSA-87` verification over `SignContent`, given the GroupContext the signature covers. The GroupContext holds hashes and identifiers, not secrets. | M5, M16, Q1 |
| The signing leaf is in the group's current tree | Only if the full public tree is supplied and hashed against the GroupContext's tree hash; that publishes the membership (M18), which `X-public-mls-group-ops` excludes for any profile that declares membership hidden. | M18; `X-public-mls-group-ops` |
| A Commit's `membership_tag` and `confirmation_tag` | No: both are MACs under keys derived from group secrets. | M16 |
| A Welcome delivers the epoch's secrets to the KeyPackage it names | No. The `joiner_secret` is sealed by HPKE to the joiner's `init_key` (M7), and no fetched text gives a statement or proof that the sealed value equals the `joiner_secret` of the Commit's epoch. | M7, M17 |
| An UpdatePath delivers the new path secrets to the remaining members | No. The syntax "does not guarantee that the encrypted path secret for a given node corresponds to the public key provided for that node", and only certain members can detect a malformed Commit (M17). | M17 |
| An entry ciphertext is encrypted under a key exported from a given epoch | No: the exporter secret is a group secret (M3). | M3 |

So a settlement could bind a membership change to a signature and, by publishing the tree, to the group's public state; it could not bind it to a delivered key. MLS's own integrity checks (`confirmation_tag`, path-secret consistency, `epoch_authenticator` at 3067–3088) are checks by members, and the source states that their combination still leaves members locked out by a malformed Commit when the members who could detect it are offline (5279–5287).

## Part 4 — The instance against the credential-delivery boundary

**The instance examined (Composition, as the existing position names it):** the view-entitled parties of private entries form an `MLS` group under `0x0022`; an entry's key is `MLS-Exporter(label, entry context, 64)` of the epoch current when the entry is written (the derivation `BS42` uses for geo-tags); the ciphertext is carried as the [Q-entry-key-delivery](../../../private-transactions-research-notebook.md#q-entry-key-delivery) record places entries; parties are added by Add with Welcome or by external Commit, and removed by Remove with UpdatePath.

The boundary, from [cryptography.md, Credential Delivery](../../../../cryptography/cryptography.md#cryptographic-primitives) (Source, existing position): delivery "only within the settlement that creates its interval, bound by proof to the complete statement above"; "Suites may vary *what* credential they deliver and *how* its validity is proved; they may never vary *whether* delivery is verified"; "A transfer needs no party but the seller and the buyer, and once payment is locked and the envelope posted, no live action by anyone completes or blocks it"; per-attempt authorization by the conforming client. From "What the interface constrains": "a single-recipient KEM wrapping a shared content key (`X02`, `X26`) is non-conforming".

| Obligation | Disposition of the instance | Reasoning (Deduction) |
| --- | --- | --- |
| Delivery inside settlement, bound by proof | **Fails.** | Part 3: no fetched source gives a proof a non-member can verify that a Welcome, an UpdatePath, or an external Commit's group state yields the entry's key for the party the settlement names. The existing position's only delivery proof (`Lnp22VeDeliveryProofAdapter`) covers `MlweEnvelopeAdapter` envelopes of `C12-MP` credentials, not HPKE ciphertexts. |
| Not a single-recipient KEM wrapping a shared content key | **Fails.** | The Welcome seals the `joiner_secret`, from which every member's shared epoch secret and exporter keys derive (M2, M3), to one joiner's ML-KEM-1024 `init_key` by HPKE Base mode (M7, H1). That is a per-recipient `ML-KEM-1024` encapsulation plus wrap of a secret common to the group, the mechanism `X-entry-mlkem-unproved-wrap` excludes when no proof is verified at settlement. |
| No selective withholding | **Fails.** | Admission takes effect only when a Commit is processed (M6, M8, M12), and the joiner cannot add itself without a GroupInfo that a member publishes for the current epoch, usable for one join (M9). Removal needs a Commit by a party other than the removed one (M11). The DS can block a member's messages and, where it orders Commits, keep a member's Commits from ever applying (M15), and a malicious member can fragment the group (M17). Each is a live action by a party other than seller and buyer on the path to the buyer's key. |
| Per-attempt authorization by the client | Met in kind. | Nothing in M prevents the conforming client from checking chain state before each attempt; MLS neither helps nor hinders it. |

**A further failure under `R02`, independent of the boundary (Deduction from M1, M2, M4).** A party admitted at epoch `n` derives the secrets of epoch `n` and later only: the epoch secret chains from the previous epoch's `init_secret`, which a joiner never holds, and the Welcome gives "the secrets they need to participate in the epoch initiated by the Commit" and not earlier ones. So a party who becomes view-entitled to an entry after it is written (a buyer of a bearer entitlement, or a party granted access later, the case [Q-view-entitlement-form](../../../private-transactions-research-notebook.md#research-queue) must disposition) cannot obtain that entry's key from the group. Reaching it needs the entry key re-sent by a member, which is a further delivery the boundary governs, or the entry re-encrypted, which is a new entry.

**Conversely, when a view right ends (Deduction from M11, M12):** a Remove with UpdatePath denies the removed party every later epoch's key, once processed, and leaves it the keys of epochs it was in. Until some other member commits the Remove, the party keeps receiving new epochs' keys; the timing of loss of access to new entries is set by a live member, not by the chain.

## Part 5 — Composition with step 6

Step 6 rests on `Keyed` mode: the verification secret is "the encapsulated value of a reserved capsule in the header sidecar", under the asset's parameter set, so "no delivery step exists" ([cryptography.md, Plaintext Root Disclosure Modes](../../../../cryptography/cryptography.md#plaintext-root-disclosure-modes)).

- **Deduction.** Under the instance there is no `C12-MP` parameter set or credential for the entry, so the reserved capsule cannot be opened by the parties; step 6's bridge does not carry over unchanged, as the step's own text anticipated ("If step 4 adopts a delivery outside the native-credential suite, the verification secret's source moves with it").
- **Composition.** The verification secret is a second export, `MLS-Exporter(label_verify, entry context, 64)` with a distinct label (M3 asks for unique labels per purpose, 3043–3047), and the keyed plaintext root is computed under it. Members of the writing epoch can verify; a non-member cannot confirm a guessed plaintext, because the secret is a group secret (M1).
- **Deduction.** The composition inherits the `R02` failure of Part 4: a party admitted after the writing epoch cannot derive the verification secret either. It also leaves the `Hash-Card`'s `live_parameter_set_digests_64B[]` and the `Keyed` capsule formats unused for such entries, so it would be a new disclosure-mode source, not the existing mode.

## Part 6 — Participants by lifecycle event, for the instance

**Deduction** from Parts 1–5. "Chain" is the Layer 1 settlement contract; "DS" is whatever orders and relays `MLS` messages (Layer 2 gossip in the existing position, `BS21`, `BS42`).

| Event | Writer (a member) | Other members | Joiner or buyer | Removed party | Chain | DS / gossip peers |
| --- | --- | --- | --- | --- | --- | --- |
| Group set-up | creates group, fetches KeyPackages, commits Adds, sends Welcomes (3351–3365) | process Welcome | — | — | records nothing MLS defines | relays; sees KeyPackages, Welcome lengths, group ID and epoch unless stripped (M18, `BS21`) |
| Entry written | exports the entry key and verification secret from the current epoch; encrypts; publishes ciphertext and commitment | derive the same keys locally | not yet entitled | — | orders and stores ciphertext and commitment; verifies signatures only | relays ciphertext |
| Party added after the entry | commits Add, sends Welcome; or publishes GroupInfo for an external join | process the Commit | derives the new epoch only; **cannot** read the earlier entry (Part 4) | — | could verify signatures; cannot verify delivery (Part 3) | can delay or block (M15) |
| Bearer entitlement sold | seller is a member and can commit Add(buyer); cannot remove itself in the same Commit (M11) | one of them, or the buyer once joined, must commit Remove(seller) | as above | seller keeps the keys of past epochs | records the transfer; cannot bind it to the group change | as above |
| View right ends | — | some member must commit Remove with UpdatePath | — | loses later epochs once the Commit is processed; keeps earlier ones | may record the end of the right; cannot force the Remove | as above |
| Read | — | each decrypts locally after the client's per-attempt check | same, for epochs it holds | same, for epochs it held | consulted by the client | none on the read path |

## Part 7 — Compositions examined to bring the instance inside the boundary

Each is a **Composition** no source adopts, with the **Deduction** that disposes of it.

1. **Chain-keyed membership policy.** Every member's proposal-list validation (M13) and credential validation (M14) admit an Add or Remove only if it matches an entitlement transition in consensus state, so the chain acts as the Authentication Service. *Deduction:* this constrains which changes members accept; it does not prove delivery (Part 3), does not let a later joiner read earlier entries (Part 4), and leaves each change waiting on a live Commit (M6, M11). It is a useful policy for any `MLS` use beside the chain, not a delivery inside settlement.
2. **GroupInfo with `external_pub` posted on chain after every Commit**, so a buyer joins by external Commit with no member online (M9). *Deduction:* the buyer then derives its own epoch keys, but only for the epoch it creates, not for entries already written; a GroupInfo is single-use per epoch and must be re-posted by whoever commits; publishing it exposes the GroupContext and, with the tree, the membership (M18), which `X-public-mls-group-ops` excludes under a hidden-membership profile; and anyone holding the GroupInfo can attempt to join, so admission rests on composition 1.
3. **Re-sending past entry keys to a joiner inside the group** (an application message carrying earlier exports). *Deduction:* this is delivery of a confidential value by a member outside any settlement and without proof, which the boundary forbids ("No confidential value is ever delivered outside this settlement").
4. **One `MLS` group per entry.** *Deduction:* removes the later-joiner problem only by fixing the party set at write time; every party is still reached by an HPKE Welcome without a settlement-verified proof (Part 4, rows 1–2), and the cost advantage of Part 2 disappears, since each entry pays a group set-up.

None of the four meets the first two obligations. A fifth route, a post-quantum proof that an HPKE Welcome or an UpdatePath ciphertext seals the epoch's committed secret to the named key (a verifiable group key exchange), would address Part 3 and the first obligation; no fetched source gives one, and it would still leave the later-joiner failure of Part 4.

## Part 8 — Requirement dispositions for the instance

| Requirement | Disposition | Basis |
| --- | --- | --- |
| `R01` | Not precluded. An `MLS` suite is already registered for Layer 2 (`BS42`); nothing here asks the first implementation to build or forbid anything. | Deduction. |
| `R02` | **Unmet** for a party entitled after an entry is written (Part 4). For parties entitled at write time, met only while members commit the matching changes and the DS relays them (M13, M15); access is then resolved by group state in the network layer, not by the entitlement. | Deduction from M1, M2, M4, M13, M15. |
| `R03` | Met in kind: `0x0022` pairs ML-KEM-1024 with ML-DSA-87, and the source counts it among the suites with post-quantum signatures (Q1, Q2); the suite is an editor's-copy registration request, not yet an RFC. | Source Q1, Q2, H1. |
| `R04` | Met as placement (group keying is one Layer 2 mechanism, `BS21`, `BS42`), but only by leaving delivery outside the chain settlement that step 4's condition requires. | Deduction. |
| `R05` | Not engaged: group operations never enter consensus. | Deduction from `S-private-part-outside-consensus`. |
| Step 4 condition through concept `R01` (credential-delivery boundary) | **Fails** its first obligation and its "no selective withholding" obligation, and matches the interface's non-conforming shape (Part 4). | Deduction. |
| `P01`, `N01` | Not engaged. | — |

## Answer

**Can an `MLS` `0x0022` group deliver entry keys to view-entitled parties inside the credential-delivery boundary?** No, as `RFC 9420` and the `0x0022` registration specify it. The fetched texts show four things:

1. **Membership rules.** An Add or Remove takes effect only when a member processes a Commit that some member sends. The exception is a joiner's own external Commit, which needs a single-use GroupInfo that a member publishes. A pre-provisioned external sender may propose but not commit. Who may add or remove is application policy that each member enforces, together with a trusted Authentication Service (M6, M9–M14).
2. **Sizes.** Under `0x0022`, a KeyPackage is at least `14.6 KiB`, a membership change about `20–26 KB`, and a Welcome about `1.7 KB` per joiner plus the group information. Once a party is in the group, each new entry costs nothing in key delivery. The native suite pays `319–350 KiB` per party per entry (Part 2).
3. **Verification.** A settlement can verify `ML-DSA-87` signatures on group messages. It cannot verify that any party received any key. The source says the path-secret syntax is not self-validating and that MLS's own integrity tags are MACs under group secrets (Part 3).
4. **Delivery shape and timing.** The Welcome is a per-recipient ML-KEM-1024 HPKE wrap of a secret common to the group, sent without a proof checked at settlement. Membership changes depend on live parties other than seller and buyer. A party admitted at epoch `n` cannot read entries keyed to earlier epochs (Part 4).

The instance is therefore excluded (proposed `X-entry-mls-exporter-delivery`).

**Composition with step 6.** A second exporter label can stand in for the `Keyed` verification secret. It inherits the same failure for later joiners and does not reuse the existing `Keyed` capsule (Part 5).

**What stays open.** If `Q-view-entitlement-form` settles a view form that the credential-delivery boundary does not govern, and that form accepts access only to entries written while the party is a member, the instance becomes worth examining as a candidate for that form. The sizes and membership rules here would then carry over. A post-quantum verifiable-delivery proof for HPKE Welcomes would answer obligation 1, but not the later-joiner failure.

**Completion.** The queue's condition, "the instance is a candidate or excluded", is met by the exclusion.

## Proposed entries

Links in these entries are written relative to the [notebook](../../../private-transactions-research-notebook.md), where integration places them.

### Settled

| ID | Conclusion | Limit of the conclusion and reopening condition |
| --- | --- | --- |
| S-mls-epoch-forward-access | An `MLS` member admitted at epoch `n` derives the group secrets and exported keys of epoch `n` and later only; a key exported for an entry in an earlier epoch is not available to it from the group, and reaching it needs a further delivery or a re-encryption. Cites `E-rfc9420-mls` (M1, M2, M4). From [Q-entry-key-delivery-mls](#q-entry-key-delivery-mls). | Holds for `RFC 9420` as captured. Reopens on a fetched `MLS` extension or successor that gives joiners earlier epochs' secrets under the protocol's own checks. |
| S-mls-delivery-member-checked | Whether an `MLS` Welcome or UpdatePath delivered the epoch's secrets is checkable only by members, and not by all of them; a non-member, such as a settlement contract, can verify signatures and, given the public tree, membership, but not delivery. Cites `E-rfc9420-mls` (M16, M17). From [Q-entry-key-delivery-mls](#q-entry-key-delivery-mls). | Holds for `RFC 9420` as captured. Reopens on a fetched post-quantum proof that an `MLS` handshake ciphertext seals the committed epoch secret to a named key, verifiable by a non-member. |

### Excluded

| ID | Excluded | Requirement it fails | Reopening condition |
| --- | --- | --- | --- |
| X-entry-mls-exporter-delivery | Entry keys as `MLS-Exporter` outputs of a `0x0022` group (Add/Welcome or external-Commit joins, Remove/UpdatePath removals), as `RFC 9420` and the `0x0022` draft specify. From `Q-entry-key-delivery-mls`. | Step 4's condition via concept `R01`: delivery bound by proof (`S-mls-delivery-member-checked`), no selective withholding (changes wait on live members, DS), no single-recipient KEM wrap of a shared key (the Welcome); `R02` for a later-entitled party (`S-mls-epoch-forward-access`). Cites `E-rfc9420-mls`, `E-hpke-pq`, `E-pt-crypto-spec`. `MLS` geo-tags (`BS21`, `BS42`) are untouched. | (a) A fetched source gives a post-quantum proof, checked at settlement, that an `MLS` handshake delivers the committed epoch secret to the named key, and a later-entitled party gets its key inside settlement; or (b) `Q-view-entitlement-form` settles a view form outside the boundary granting access only to entries written during membership; then examined for that form. |

### Evidence

| ID | Primary source | Level | Evidence and use |
| --- | --- | --- | --- |
| E-rfc9420-mls | *The Messaging Layer Security (MLS) Protocol*, working-group kramdown source `rfc9420.md`, branch `master` of `github.com/mlswg/mls-protocol` (sha256 `ec352c31f3db23e5…74c32`, 263,078 bytes), fetched 2026-12-14. Captured: [rfc9420-mlswg-mls-protocol-master.md](papers/rfc9420-mlswg-mls-protocol-master.md). Not checked against the published `RFC 9420` (host refused); commit hash not read. | reviewed, for the sections the [working record](scratch/private-transactions/Q-entry-key-delivery-mls/working-record.md#sources-and-access) lists; MLS's security proofs were not examined | Claims M1–M18 of [Q-entry-key-delivery-mls](#q-entry-key-delivery-mls): epochs, exporters, Add, Welcome, external join and senders, Remove, policy and the AS, DS compromise, member-only checks, metadata. Supports `S-mls-epoch-forward-access`, `S-mls-delivery-member-checked`, `X-entry-mls-exporter-delivery`. Confirms `BS21`'s cleartext `GroupID`/`Epoch` (5050–5053). |
| E-mls-pq-ciphersuites | *ML-KEM and Hybrid Cipher Suites for Messaging Layer Security* (Mahy, Barnes), editor's copy `draft-ietf-mls-pq-ciphersuites-latest`, kramdown source on branch `main` of `github.com/mlswg/mls-pq-ciphersuites` (sha256 `5290c069b2ba7d13…3c32`, 15,262 bytes), rendered copy dated 14 December 2026, fetched 2026-12-14. Captured: [draft-ietf-mls-pq-ciphersuites-latest.md](papers/draft-ietf-mls-pq-ciphersuites-latest.md). Not checked to equal `-08` (`www.ietf.org` refused). | reviewed, whole text | Claims Q1–Q2: `0x0022` = KEM `0x0042`, KDF `0x0002`, AEAD `0x0002`, `SHA384`, `mldsa87`, empty ML-DSA context; post-quantum signatures only in `0x0020`–`0x0022`. Matches `BE96`'s reading of `-08` on every field read. Supports `R03`'s disposition in `X-entry-mls-exporter-delivery`. |
| E-hpke-pq | *Post-Quantum and Post-Quantum/Traditional Hybrid Algorithms for HPKE*, editor's copy `draft-ietf-hpke-pq-latest`, kramdown source on branch `main` of `github.com/hpkewg/hpke-pq` (sha256 `bddd3323d8d1ba37…c1d3`, 18,371 bytes), fetched 2026-12-14. Captured: [draft-ietf-hpke-pq-latest.md](papers/draft-ietf-hpke-pq-latest.md). | reviewed, for the ML-KEM section, Security Considerations, and KEM table | Claim H1: ML-KEM-1024 as HPKE KEM `0x0042` with `Nenc = Npk = 1568`, `Nsk = 64`, no `AuthEncap`; HPKE over an IND-CCA KEM is IND-CCA2; ML-KEM meets `LEAK-BIND-K-PK` and `LEAK-BIND-K-CT`. Supplies the sizes of Part 2 and the Welcome's wrap shape. The first fetched primary text in this area giving `ML-KEM-1024` sizes; `FIPS 203` itself remains unfetched. |

### Amendment proposed to an existing entry

- `E-pt-bs42-mls`: its obligation ("The mechanism, sizes, and membership rules are unchecked for this area; `Q-entry-key-delivery-mls` carries the obligation") is discharged by `E-rfc9420-mls`, `E-mls-pq-ciphersuites`, and `E-hpke-pq`. The entry stays **lead** for what it cites (`BS21`, `BS42`, `BE96`); its "primary texts not fetched" note can point to the three new entries.

### Candidates and questions

No candidate is proposed. No new question is proposed: the one open route, a view form outside the boundary, is already `Q-view-entitlement-form`'s question, and the verifiable-delivery route is recorded as the exclusion's reopening condition (a).

## Handoffs

- **To `Q-view-entitlement-form`:** `S-mls-epoch-forward-access`. If a view form "access to entries written while a member" is admissible for `UC07`, `X-entry-mls-exporter-delivery` reopens under condition (b), with the sizes of Part 2 and the membership rules of Part 1 ready. Whether such a form is acceptable for bank and corporate records is an owner decision that question carries, not this one.
- **To `Q-entry-series-credential`:** `MLS` is a worked instance of one key source spanning a series of entries for a standing set of parties. Its cost per entry is `0 B` of delivery. A party's view right ends by Remove with UpdatePath, at a time a live member sets. It fails the boundary for the reasons in Part 4, so that question's instances must answer the same two obligations.
- **To `Q-pq-key-privacy`:** a Welcome names its recipient by `KeyPackageRef`, a hash of the KeyPackage, so anyone with the KeyPackage pool can tell who was added (M18, 5082–5087). The `MLS` delivery format is not recipient-private, whatever ML-KEM's own key privacy turns out to be. H states the `LEAK-BIND` properties, not anonymity.
- **To `Q-metadata-exposure` / `SC-mx-mls`:** unchanged; M confirms that group ID, epoch, KeyPackages, GroupInfo, and Welcome lengths are unprotected by MLS (5009–5053). The condition stays as `Q-metadata-exposure` worded it.
- **To `Q-seam-conditions`:** no new seam condition. The `0x0022` registration (`BS42`) already holds `MLS` open as a Layer 2 adapter, and nothing found here requires the first implementation to keep anything further open for it.

## What Q-entry-key-delivery-mls leaves missing

- **Published texts.** `RFC 9420` from the RFC Editor and `draft-ietf-mls-pq-ciphersuites-08` from the IETF archive were refused by the network allowlist. The record rests on the working groups' sources, `rfc9420.md` on `master` and the editor's copy of the suite draft. Neither is checked byte-for-byte against the published revision.
- **Commit identities.** The GitHub API was refused for `mlswg/*` and `hpkewg/*`, so the captures are identified by branch, size, and sha256, not by commit hash.
- **`FIPS 203`, `FIPS 204`, `RFC 9180`, `SP 800-38D`.** Not fetched. The ML-DSA-87 sizes are the existing position's. `Nh` and `τ` are placeholders in Part 2.
- **Verifiable group key exchange.** No source was searched for or fetched that proves, post-quantum and to a non-member, that a continuous group key agreement delivers its committed secret. `eprint.iacr.org` and `arxiv.org` were refused in earlier runs of this area, and this run did not retry them. Reopening condition (a) waits on such a source.
- **Measurements.** All sizes are structure-size lower bounds, not encodings measured from an implementation.
