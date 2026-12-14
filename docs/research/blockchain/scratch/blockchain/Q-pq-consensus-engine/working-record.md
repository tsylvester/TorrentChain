# Q-pq-consensus-engine — Working Record

Area: `blockchain/blockchain`. Question, as the [research queue](../../../blockchain-research-notebook.md#next-research-queue) states it: "Which engine supplies `R-gate2-consensus`'s `ML-DSA-87` BFT behind `ABCI 2.0`, and what must it change? From primary sources, examine stock `CometBFT`, a `CometBFT` fork, and a Rust engine with the same protocol and interface. Check vote signature key types, header, commit and validator-set hash widths, block propagation, size limits and peer transport against what `BS19`, `BS23`, `BS24`, `BS30` and `BS34` assume."

Required output: "Per candidate: each surface sourced, the change it needs (configuration, application side, or engine code), and the language. `ML-DSA-87` votes, 64-byte header commitments, compact relay and post-quantum transport each shown possible or excluded, with evidence entries. The candidates that conform under each reading of `CometBFT` and `R-rust` listed for the owner."

Step it bridges: step 8, A post-quantum consensus engine, and the engine part of step 14, of the [critical path](../../../blockchain-critical-path.md). Requirements read: [blockchain-requirements.md](../../../blockchain-requirements.md), every row, with weight on `R-gate2-consensus`, `R-rust`, `R-identity-width`, `R-gate1-topology`, `R-finality-tiers`, `R-open-implementation`, `R-layers` and `N-era2-pol`. Owner records: [concept.md](../../../../../planning/concept.md) `C04` ("We'll be using Rust."), `C06`, `C07`.

The owner has not said whether "`CometBFT`" in `R-gate2-consensus` names the Go engine or the Tendermint protocol behind `ABCI 2.0`, nor whether `R-rust` covers the engine. This record answers the technical question under each reading and decides neither.

## Reopening check

Settled entries this question rests on, read as premises and not reopened: `BS03` (`ML-DSA-87` has no aggregation), `BS04` (single-slot BFT), `BS08` (segregated witness), `BS19` (tokenless power through `ValidatorUpdate`), `BS22` (`≤ 8 MiB` witness ceiling), `BS23` (64-byte `MMR` and `CT-JMT-512` roots), `BS24` (compact relay over post-quantum QUIC), `BS30` (64-byte header roots), `BS34` (`validators_hash_64B`), `S-construction-scope`. Exclusions read: `BX02`, `BX11`, `BX04`, `BX16`, and the cryptography group's `X27`, `X32`, `X33` (read only).

New evidence, named before the work: the fetched sources below show that (a) the `CometBFT` commit carries a 20-byte validator address in each `CommitSig`, where `BQ07` (notebook line 372) assumed an index or bitmap, and (b) the `ABCI 2.0` validator-set change activates at `H+2` in `CometBFT` but the Rust engine examined takes the next height's set from the application directly. Neither changes the conclusion of `BS19`; both change figures or limits it states, and are carried below as proposed notes on `BS19`, not as a reopening. No `BX` entry is reopened.

## Statement classes used here

- **Source:** what a fetched primary source states, cited by its proposed evidence entry and the capture's line numbers.
- **Deduction:** what this record derives from sources, naming them.
- **Composition:** a proposed combination no single source states.

## Sources and access

All fetches on 2026-12-14 from `raw.githubusercontent.com`, and two pages from `pkg.go.dev`. The GitHub API and `github.com` refused this run (HTTP 403), so no commit SHA could be read: each branch capture is identified by repository, branch, path, fetch date, byte count and the first 16 hex digits of its `sha256`. Captures are byte-for-byte except where noted; two files had lines over 1,000 characters (a base64 badge in the `Malachite` README, line 170; two hex test vectors in `rust-libp2p` `keypair.rs`, lines 974 and 978), and the capture splits those lines at 900 characters without other change. The `sha256` is of the fetched bytes.

### Existing position read

- [blockchain-research-notebook.md](../../../blockchain-research-notebook.md) at `BS03`, `BS04`, `BS08`, `BS19`, `BS22`, `BS23`, `BS24`, `BS30`, `BS31`, `BS34`, `S-era1-quota-without-pol`, `S-construction-scope`, `BQ07` (lines 360–377), `BQ10` (lines 410–424), the queue rows `Q-pq-consensus-engine`, `Q-rust-component-map`, `Q-node-operator-roles`, and the evidence rows `BE14`, `BE24`, `BE68`.
- [blockchain-critical-path.md](../../../blockchain-critical-path.md), steps 7, 8, 9, 12, 14 and Open Obligations.
- Cryptography group (external, read only): [cryptography-critical-path.md](../../../../cryptography/cryptography-critical-path.md) `X32`, `X33`; [cryptography-research-notebook.md](../../../../cryptography/cryptography-research-notebook.md) `S41`, `LC04`, `LC05`, `X32`; [PQ Rederivation Summary Conclusion.md](<../../../../cryptography/PQ Rederivation Summary Conclusion.md>) lines 238–239 (Category-5 hybrid pairing, `SecP384r1MLKEM1024` `0x11ED`; `X25519MLKEM768` only as a transport compatibility fallback).
- Existing capture [cometbft-abci++_methods.md](../../../papers/cometbft-abci++_methods.md) (`BE68`): refetched from `cometbft/cometbft` `main` `spec/abci/abci++_methods.md` this run and byte-identical (`diff` empty; `sha256` `0f0d2adf76514f27`, 954 lines). Passages: `ValidatorUpdate` (lines 750–758), `FinalizeBlockResponse.validator_updates` and the `H+1`/`H+2` rule (lines 643, 667–669), `Validator` (lines 734–746), `CommitInfo` (lines 875–887), hash and address fields typed `bytes` (lines 326–327, 431–435, 500–507, 564–565, 630–634).

### Primary sources fetched for this record

Each subsection is one proposed evidence entry. Captures are in [papers](../../../papers/); the line numbers are the capture's.

#### `E-cometbft-main-keytypes` — reviewed

`cometbft/cometbft`, branch `main` after release `v0.40.0` ("*July 27, 2026*", `CHANGELOG.md` lines 75–77), `version/version.go` `ABCISemVer = "2.0.0"`, `BlockProtocol = 11`, `P2PProtocol = 8`, fallback `0.40.0` (lines 10–23). README: Go `1.26.10` or higher for `main` (line 31).

- `crypto/encoding/codec.go` (5,862 B, `dc8e8398aad9c10c`): the validator key types are `ed25519`, `secp256k1`, `bls12381`, `mldsa65`, `secp256k1eth` (imports lines 6–12; `PubKeyToProto` lines 51–94; `PubKeyFromTypeAndBytes` lines 150–215). No `ML-DSA-87` case exists.
- `proto/tendermint/crypto/keys.proto` (456 B, `5f650381a011fa7e`): `oneof sum` fields 1–5, `mldsa65 = 4` (lines 13–19).
- `crypto/mldsa65/key.go` (7,119 B, `54b14f7ff7b3ae50`): "NIST ML-DSA-65 … for use as a CometBFT validator key type", circl packed form, deterministic signing with empty context (lines 1–8); `Address` is `tmhash.SumTruncated(pubkey)` (lines 180–182). `crypto/mldsa65/const.go` (833 B, `c77f45e5ed095807`): `KeyType = "ml_dsa_65"`, sizes from circl `mldsa65`.
- `types/signable.go` (861 B, `5a21e7f77863b8ca`): `MaxSignatureSize = max(ed25519, bls12381, mldsa65)` (lines 10–16).
- `types/params.go` (14,440 B, `7b470b3f658dceaf`): `MaxBlockSizeBytes = 104857600`, `BlockPartSizeBytes = 65536`, ABCI key-type names (lines 18–43); `BlockParams` note on `ml_dsa_65` 3,309-byte signatures and commit reserve (lines 58–69); `ValidatorParams.PubKeyTypes` (lines 79–87); `DefaultBlockParams` `22020096 + MaxCommitBytes(MaxVotesCount)` (lines 130–139); default validator key type `ed25519` only (lines 150–156).
- `CHANGELOG.md` (70,303 B, `752534468f8a42a0`): `v0.40.0` "Add ml-dsa-65 keytype" (lines 181, 196), max block bytes and `max_tx_bytes` raised for `mldsa65` (lines 168–171); unreleased: `UpdateValidator` accepts `ml_dsa_65` (line 15), minimum Go `1.26.10` (line 7); `v0.39.2` app-mempool flow ("Krakatoa", line 237; line 224).
- `crypto/mldsa65` is built on `github.com/cloudflare/circl v1.6.5` (`go.mod` line 10, not captured). `cloudflare/circl` tag `v1.6.5` `sign/mldsa/mldsa87/dilithium.go` (8,927 B, `bb67bf474a52e1cd`) exists, with `SignTo(sk, msg, ctx, randomized, sig)` (line 56) and `Verify(pk, msg, ctx, sig)` (line 115), the same calls `mldsa65/key.go` makes; branch `main` also captured (10,753 B, `d8120a3dfd7cbdeb`).
- `types/vote_set.go` `MaxVotesCount = 10000` (line 18): fetched, not captured.

#### `E-cometbft-main-hash-widths` — reviewed

Same branch and fetch.

- `crypto/tmhash/hash.go` (1,431 B, `028150350af6a133`): `Size = sha256.Size` (line 9); `TruncatedSize = 20` (line 39); `SumTruncated` (lines 75–77).
- `crypto/merkle/hash.go` (848 B, `a2ac0743130b4e50`): leaf and inner hashes are `tmhash` (lines 15–36).
- `types/validation.go` (17,550 B, `ceb18a15b7062bb6`): `ValidateHash` rejects any non-empty hash whose length is not `tmhash.Size` (lines 243–251).
- `types/block.go` (44,568 B, `3175812373cb7e92`): `Header` fields (lines 335–361); `Header.Hash` is `merkle.HashFromByteSlices` over the fields (lines 450–485); `ValidateBasic` applies `ValidateHash` to `LastCommitHash`, `DataHash`, `EvidenceHash`, `ValidatorsHash`, `NextValidatorsHash`, `ConsensusHash`, `LastResultsHash`, and requires a 20-byte `ProposerAddress` (lines 392–437), while "AppHash is arbitrary length" (line 436); `MaxCommitOverheadBytes = 94`, `maxCommitSigProtoEncOverhead`, `MaxCommitSigBytes = MaxSignatureSize + 20 + 1 + 14 + overhead`, `CommitSig` with `ValidatorAddress`, and `MaxCommitBytes` (lines 595–622); `BlockID` needs `tmhash.Size` hashes (lines 1498–1517).
- `types/validator_set.go` (36,023 B, `1374a2d8f0fd1032`): `ValidatorSet.Hash` is a `merkle` root over `Validator.Bytes` (lines 389–395). `types/validator.go` (4,840 B, `0f767ac3f94ac5eb`): `Validator.Bytes` is the protobuf `SimpleValidator{PubKey, VotingPower}` (lines 123–139).
- `spec/core/data_structures.md` (57,434 B, `1666cbee24018396`): `Header` (lines 123–143); `BlockID.Hash` "must be of length 32", `PartSetHeader.Hash` "Must be of length 32" (lines 156–182); `CanonicalVote` signs over the `BlockID` (lines 291–325); validator `Address` 20 bytes (lines 455–478); `ValidatorParams.pub_key_types` (lines 534–540).

#### `E-cometbft-main-transport-and-propagation` — reviewed

Same branch and fetch.

- `p2p/conn/secret_connection.go` (14,169 B, `f86b9feea730ccbc`): ephemeral X25519 key agreement (lines 107–129, 377–378), `ChaCha20-Poly1305` frames (lines 34–40), and the remote identity must be an `ed25519.PubKey` (lines 183–185).
- `lp2p/host.go` (10,106 B, `9d25489b90f7fa52`): an alternative `go-libp2p` host over `quic-v1` (lines 49–51) with the node key converted to a libp2p identity (lines 54–66) and `libp2p.Transport(quic.NewTransport)` (lines 90–96). `node/node.go` logs it as "EXPERIMENTAL" (line 576; fetched, not captured).
- `config/config.go` (56,870 B, `d68cedcb0234a0b8`): mempool types `flood`, `nop`, `app` (lines 46–48); `LibP2PConfig` "(experimental)" (lines 604–645); `max_tx_bytes` default `4 * 1024 * 1024` (lines 987–988, 1033).
- Block propagation: `BlockPartSizeBytes = 65536` and the `PartSetHeader` "Used for secure gossiping of the block during consensus" (`params.go` lines 21–25; `data_structures.md` lines 156–182). No compact-block or short-ID relay appears in the captured files or the changelog (searched `compact`, `propagat`: only database compaction, line 1310).

#### `E-go-libp2p-tls-identity` — reviewed

`libp2p/go-libp2p` branch `master` (`CometBFT` `main` pins `go-libp2p v0.52.0`, `CHANGELOG.md` line 8; the tag was not fetched).

- `core/crypto/pb/crypto.proto` (331 B, `6aa763bc60e4fb92`): `KeyType` is `RSA`, `Ed25519`, `Secp256k1`, `ECDSA` (lines 7–12).
- `p2p/security/tls/crypto.go` (8,950 B, `40fbef4ad68179ad`): TLS 1.3 with no `CurvePreferences` set (lines 90–94); the certificate key is an ephemeral `ECDSA P-256` key signed by the host key under the prefix `libp2p-tls-handshake:` (lines 26, 202–243).

#### `E-go-tls-pq` — reviewed

`golang/go` branch `master` and the released documentation at `pkg.go.dev` (`go1.27.5`).

- `src/crypto/tls/common.go` (77,913 B, `06d182ee3c6743f4`): `X25519MLKEM768 = 4588`, `SecP256r1MLKEM768 = 4587`, `SecP384r1MLKEM1024 = 4589` (`0x11ED`), `MLKEM1024 = 514` (lines 155–158); `MLDSA44/65/87` signature schemes `0x0904`–`0x0906` (lines 433–436); the `CurvePreferences` note that Go 1.26 adds `SecP384r1MLKEM1024` to the default (lines 835–847).
- `src/crypto/tls/defaults.go` (4,113 B, `817e44f95a0e41b0`): enabled-by-default groups and the preference order `X25519MLKEM768, SecP256r1MLKEM768, SecP384r1MLKEM1024, MLKEM1024`, then classical (lines 30–55).
- `src/crypto/mldsa/mldsa.go` (2,947 B, `c0f6aae4badf56c2`): FIPS 204 package; `MLDSA87PublicKeySize = 2592`, `MLDSA87SignatureSize = 4627` (lines 1–27).
- [pkg-go-dev-go1.27.5-crypto-tls-and-mldsa-excerpt.txt](../../../papers/pkg-go-dev-go1.27.5-crypto-tls-and-mldsa-excerpt.txt) (2,383 B, `7ab2d8502bff44bb`): the released `go1.27.5` `crypto/tls` carries `SecP384r1MLKEM1024` and `MLDSA87`, and `crypto/mldsa` carries `MLDSA87`. This is a text extraction made by this run from HTML, not a verbatim file.

#### `E-malachite-main` — reviewed

`circlefin/malachite` branch `main` (workspace version `0.9.0`, `code/Cargo.toml` line 41; README badge "Rust 1.88+"); `informalsystems/malachite` `main` serves the same README apart from the crate prefix and wording (`diff` of the two READMEs: five hunks, none on the engine's function).

- `README.md` (19,122 B, `3476ec7fd63a3558`): "a Byzantine-fault tolerant (BFT) consensus engine implemented in Rust" (line 32); "alpha software … has not been externally audited" (lines 38–40); "Tendermint as a Library" (lines 48–50); "780 ms at a scale of 100 validators with 1MB blocks" as early experiments (line 59, a project claim, not measured here); Apache 2.0 (license section).
- `ARCHITECTURE.md` (13,149 B, `93f56625dcda3388`): libp2p networking layer (line 90); three integration levels, channel, actor (swap the networking actor) and low-level core library (lines 94–115). No `ABCI` appears in the file.
- `code/Cargo.toml` (8,294 B, `2cd6c62ce0dd0de6`): workspace members, with signing crates `signing`, `signing-ed25519`, `signing-ecdsa` only (lines 4–36); `libp2p = 0.57.1` with `ed25519`, `ecdsa`, `tcp`, `quic`, `noise`, `gossipsub` (lines 138–141). `signing-ecdsa/Cargo.toml` (1,108 B, `73a5213b0c3fefeb`): `k256`, `p256`, `p384` (lines 16–29).
- `core-types/src/context.rs` (2,565 B, `8effa26cacc6db31`): `Context` makes `Address`, `Value`, `Vote`, `Proposal`, `ProposalPart`, `ValidatorSet`, `Extension` and `SigningScheme` associated types the application defines (lines 7–44). `core-types/src/signing.rs` (1,485 B, `486cb44a37229731`): `SigningScheme` encodes and decodes any signature and public key as bytes (lines 12–39).
- `core-types/src/height_params.rs` (1,260 B, `0381e5c31151919e`): `HeightParams { validator_set, timeouts, target_time, vote_extension_policy }` (lines 8–20).
- `core-types/src/certificate.rs` (23,257 B, `311d109f3573b909`): `CommitSignature { address, signature }` (lines 16–21) and `CommitCertificate { height, round, value_id, commit_signatures }` (lines 32–41).
- `app-channel/src/msgs.rs` (24,124 B, `5d9edf921abf8e6b`): `AppMsg` `ConsensusReady`, `StartedRound`, `GetValue`, `ExtendVote`, `VerifyVoteExtensions`, `RestreamProposal`, `ReceivedProposalPart`, `Decided`, `Finalized` (which replies with the next height's `HeightParams`), `GetDecidedValues`, `ProcessSyncedValue` (lines 270–530).
- `config/src/lib.rs` (50,177 B, `3e025d8be78c405a`): `pubsub_max_size` 4 MiB, per-topic limits, `rpc_max_size` 10 MiB (lines 136–172); transports `tcp` and `quic` (lines 369–392); `ValuePayload::ProposalAndParts` default, `ProposalOnly` marked "TODO" (lines 874–890).
- `network/src/lib.rs` (86,640 B, `16de22c07e0470d7`): libp2p `Keypair` identity (line 23); TCP with `noise` and `yamux`, or QUIC (lines 473–500).

#### `E-rust-libp2p-tls-identity` — reviewed

`libp2p/rust-libp2p` branch `master`. The release `Malachite` pins (`0.57.1`) was not reachable under the tag names tried (`libp2p-v0.57.1`, `libp2p-v0.57.0`: 404); `libp2p-v0.56.0` exists but was not examined.

- `identity/src/keypair.rs` (41,951 B, `3bf94105da8b973f`): `KeyPairInner` is `Ed25519`, `Rsa`, `Secp256k1`, `Ecdsa` (lines 88–103).
- `transports/tls/src/lib.rs` (10,210 B, `ee58cec6970984d2`): the `aws-lc-rs` provider; with `require_post_quantum` the only group is `X25519MLKEM768`, otherwise `X25519MLKEM768` is preferred and classical groups remain (lines 38–60).
- `transports/tls/Cargo.toml` (1,439 B, `bea9fe784b26cea5`): `rustls 0.23` with `aws-lc-rs`, `prefer-post-quantum` (lines 24–27). `transports/tls/src/certificate.rs` (28,693 B, `cc2235283eaffd86`): the certificate is `PKCS_ECDSA_P256_SHA256` (line 45).

#### `E-rustls-aws-lc-rs-pq` — reviewed

`rustls/rustls` branch `main`, workspace version `0.24.0-dev.3` (pre-release).

- `README.md` (8,435 B, `f06d8df12d480577`): `rustls-aws-lc-rs` has "a complete feature set (including post-quantum algorithms)"; `rustls-ring` does not (lines 69–83).
- `rustls-aws-lc-rs/src/kx.rs` (11,974 B, `c7547e0923e165ce`): `DEFAULT_KX_GROUPS` `X25519MLKEM768, SECP384R1, X25519, SECP256R1`; `ALL_KX_GROUPS` adds `SECP256R1MLKEM768`, `SECP384R1MLKEM1024`, `MLKEM768`, `MLKEM1024` (lines 15–37); `SECP384R1MLKEM1024` hybrid (lines 69–80).
- `rustls-aws-lc-rs/src/lib.rs` (9,995 B, `5c93fe1533b2f5d1`): verification algorithms include `ML_DSA_44`, `ML_DSA_65`, `ML_DSA_87` (lines 81–90). `rustls-aws-lc-rs/src/sign.rs` (31,860 B, `0c8f7a480901a01d`): signing keys `MlDsa44/65/87` over `aws-lc-rs` `ML_DSA_87_SIGNING` (lines 345–378).

#### `E-rustcrypto-ml-dsa` — lead (README and manifest read; implementation unchecked)

`RustCrypto/signatures` branch `master`, crate `ml-dsa` `0.1.3`, `rust-version = "1.87"` (`Cargo.toml` 2,046 B, `c88bdf745e69dded`, lines 2–9). `README.md` (2,262 B, `a5c191aba55d2dbe`): pure-Rust FIPS 204 with ML-DSA-44, -65, -87 (lines 9–23) and "never been independently audited" (lines 27–31). No source of the implementation was examined.

#### `E-tendermint-rs-scope` — reviewed for scope

`cometbft/tendermint-rs` branch `main` (`informalsystems/tendermint-rs` `main` serves the same bytes). `README.md` (5,079 B, `c570821fac590881`): libraries for data structures, `tendermint-abci` "for building Tendermint ABCI applications in Rust", light client, `p2p` secret connection, `proto`, `rpc` (lines 33–52); "tested for compatibility with Tendermint Core v0.34.21" (lines 15–17). It lists no consensus node.

### Not available, and what is missing

- **Commit identities.** `api.github.com` and `github.com` returned 403, so no branch head SHA, tag list, or repository search was available. Captures are pinned by branch, fetch date and content hash only. A later run that can read SHAs should record them against these hashes.
- **Search for other engines.** Without repository search, this run could not look for a `CometBFT` fork that already adds `ML-DSA-87` or 64-byte hashes, nor for a Rust engine, or a `Malachite` adapter, that already speaks `ABCI 2.0` as the engine side. Absence here means "not found by fetching known paths", not "does not exist".
- **Release tags.** The `rust-libp2p` release `0.57.1` that `Malachite` pins, and the `go-libp2p` release `v0.52.0` that `CometBFT` pins, were not examined; their `master` branches were. Whether those releases already prefer `X25519MLKEM768` is unchecked.
- **Standards texts.** FIPS 204 (NIST), `draft-ietf-tls-ecdhe-mlkem` / RFC 10024 and the `ML-DSA` TLS drafts (IETF) are blocked hosts. Sizes and code points are taken from implementations (`E-go-tls-pq`, `E-rustls-aws-lc-rs-pq`, `E-cometbft-main-keytypes`), which agree with the cryptography group's figures (`BS03`; `PQ Rederivation Summary Conclusion.md` line 238).
- **`aws-lc-rs`.** Its `ML-DSA` and `ML-KEM` source was not fetched; the claims rest on `rustls-aws-lc-rs`'s use of it.
- **`quinn`.** Whether the QUIC crate `Malachite` reaches through `libp2p-quic` accepts `rustls 0.24` pre-releases, or an `ML-DSA-87` end-entity certificate, was not examined.
- **Measurements.** No `ML-DSA-87` signing or verification time, no commit-verification time at `N = 21–64`, and no block-propagation time was measured in either engine. The `Malachite` latency figure is the project's own claim.

## The surfaces the existing position assumes

Each surface is what a settled entry assumes of the engine beneath `ABCI 2.0`. The test is the requirement it serves.

| Surface | Assumed by | What the engine must supply | Requirement |
| --- | --- | --- | --- |
| S1 vote keys | `BS19`, `BS03`, `BQ07` | validator proposal, prevote, precommit and vote-extension signatures in `ML-DSA-87` (`2,592 B` keys, `4,627 B` signatures) | `R-gate2-consensus` |
| S2 hash and address widths | `BS30`, `BS34`, `S41`, `X32` | the block hash each vote signs, the header's commitments and the validator-set hash at 64 bytes; validator identity at `≥ 32–64 B` (`X32`, `LC04`) | `R-identity-width` |
| S3 ancestry and application roots | `BS23`, `BS30` | `ancestry_mmr_root_64B`, `state_root_64B`, `receipts_root_64B`, `tx_envelope_root_64B`, `witness_root_64B` carried in what the header commits | `R-gate1-topology`, `R-identity-width` |
| S4 block propagation | `BS24` | compact relay: header plus short IDs, reconstruction from mempool-validated transactions, fetch of misses | `R-finality-tiers` (the `2.0 s` slot budget of `BS24`) |
| S5 size limits | `BX04`, `BS22`, `BS19` | transactions of `1.5 MiB`, a `≤ 8 MiB` witness ceiling per block, a `LastCommit` of `~96–294 KiB` at `N = 21–64` | `R-delivery-proof-verify`, `R-finality-tiers` |
| S6 peer transport | `BS24`, `BQ10` item 1 | QUIC with `SecP384r1MLKEM1024` (`0x11ED`) key exchange and pinned `ML-DSA-87` node identities | `R-gate2-consensus` (post-quantum engine), the cryptography group's Category-5 hybrid rule |
| S7 interface | `BS19`, `BS31`, `S-construction-scope` | `ABCI 2.0` `PrepareProposal`, `ProcessProposal`, `ExtendVote`, `VerifyVoteExtension`, `FinalizeBlock` with `validator_updates`, `Commit` | `R-gate2-consensus` |
| S8 language | concept `C04` | the language the engine is written in | `R-rust`, `R-open-implementation` |

## Engine A: stock `CometBFT` (`main`, after `v0.40.0`), Go

**S1 vote keys.** Source: the key types are `ed25519`, `secp256k1`, `bls12381`, `ml_dsa_65`, `secp256k1eth`; `ml_dsa_65` arrived in `v0.40.0`; `MaxSignatureSize` is the largest of `ed25519`, `bls12381` and `mldsa65` (`E-cometbft-main-keytypes`: codec lines 6–12, 150–215; `keys.proto` lines 13–19; `signable.go` lines 10–16; `CHANGELOG.md` lines 181, 196). Deduction: stock `CometBFT` signs votes with a post-quantum key, but at `ML-DSA-65` (Category 3), not `ML-DSA-87`. An `ML-DSA-87` signature (`4,627 B`) exceeds `MaxSignatureSize` (`3,309 B`) and fails `ValidateBasic` on votes and commit signatures (`types/block.go` lines 695–696, 767–768). Change: engine code. Not met.

**S2 widths.** Source: every header hash but `AppHash` must be `tmhash.Size` (SHA-256, 32 bytes) or empty; the `BlockID` and `PartSetHeader` hashes must be 32 bytes; votes sign a `CanonicalVote` over the `BlockID`; validator and proposer addresses are 20 bytes, `SHA256(pubkey)[:20]` for `ml_dsa_65` too; the validator-set hash is a SHA-256 Merkle root (`E-cometbft-main-hash-widths`: `tmhash` lines 9, 39; `validation.go` lines 243–251; `block.go` lines 392–437, 1498–1517; `data_structures.md` lines 162, 172, 291–325, 455–478; `validator_set.go` lines 389–395; `mldsa65/key.go` lines 180–182). Deduction: what each vote binds is a 256-bit digest, and each validator's identity is a 20-byte truncated key hash. `X32` excludes both as Category 3+ bindings, so stock `CometBFT` fails `R-identity-width` for header commitments and validator identity, whatever the application puts in `AppHash`. Change: engine code. Not met.

**S3 ancestry and application roots.** Source: "AppHash is arbitrary length" (`block.go` line 436; `data_structures.md` Header row `AppHash`). Deduction: the application can return a 64-byte `AppHash` that is itself a `cSHAKE256-512` commitment to the five 64-byte roots of `BS30` and `BS23`, so no header field needs adding. But the header still enters the vote through a SHA-256 Merkle root (S2), so the 64-byte roots are bound by consensus only at 256-bit strength until S2 is changed. Change: application side, after an engine change for S2. Not met alone.

**S4 propagation.** Source: blocks travel as 64 KiB parts under a SHA-256 `PartSetHeader` (`params.go` lines 21–25; `data_structures.md` lines 156–182); mempool `nop` and `app` let the application disseminate transactions itself (`config.go` lines 46–48; `CHANGELOG.md` line 237; captured `ADR 111`, [cometbft-adr-111-nop-mempool.md](../../../papers/cometbft-adr-111-nop-mempool.md)). No compact relay exists in the captured sources.

Deduction: the proposer's block parts carry every transaction byte, so a `4 MiB` `T3` block crosses the wire again at proposal although every validator already holds the transactions; `BS24`'s `< 12 KiB` announcement is not available stock.

Composition (unexamined; called the reference-block composition below): with an `app` or `nop` mempool, `PrepareProposal` could emit 64-byte transaction references instead of transactions, and `ProcessProposal` reject a block whose referenced payloads it lacks; `CometBFT` would then store and sync blocks of references, and the payloads would live only in the application.

Change: engine code for compact relay as `BS24` states it; application side only for the reference composition, whose data-availability and block-sync costs are not examined. Not met stock.

**S5 sizes.** Source: `max_tx_bytes` defaults to 4 MiB; `MaxBlockSizeBytes` is 100 MB; `BlockParams.MaxBytes` is a consensus parameter, default `~53 MiB` (`config.go` lines 987–988, 1033; `params.go` lines 18–19, 130–139). Deduction: `1.5 MiB` transactions (`BX04`) and an `8 MiB` witness ceiling (`BS22`) fit by configuration. Commit size at the stock encoding, `94 + N × (sig + 20 + 1 + 14 + 11 + 3)` bytes (`block.go` lines 595–622): with `ML-DSA-65`, `69.0 KiB` at `N = 21` and `210.0 KiB` at `N = 64`; with `ML-DSA-87`, `96.0 KiB` and `292.3 KiB`. The stock `CommitSig` carries a 20-byte address per signature, not the index or bitmap `BQ07` assumed (notebook line 372); the figures still fall inside `BS19`'s range. Change: configuration. Met.

**S6 transport.** Source: the default transport is `SecretConnection`: X25519, `ChaCha20-Poly1305`, and an `ed25519` remote identity only (`E-cometbft-main-transport-and-propagation`: lines 107–129, 183–185). The experimental `lp2p` host runs `go-libp2p` over `quic-v1` (`lp2p/host.go` lines 49–51, 90–96); `go-libp2p` sets no `CurvePreferences` and authenticates with an `ECDSA P-256` certificate signed by an `RSA`, `Ed25519`, `Secp256k1` or `ECDSA` host key (`E-go-libp2p-tls-identity`); Go's default groups include `X25519MLKEM768` first, then `SecP256r1MLKEM768` and `SecP384r1MLKEM1024` (`E-go-tls-pq`: `defaults.go` lines 30–55).

Deduction: `SecretConnection` is classical in both key exchange and identity. Under `lp2p`, two default Go peers negotiate `X25519MLKEM768`: a hybrid post-quantum key exchange, but Category 3, which the cryptography group admits only as a transport compatibility fallback, and identities stay classical.

Change: engine code (pin `SecP384r1MLKEM1024` in the TLS configuration; give nodes `ML-DSA-87` identities, which `go-libp2p`'s key types do not include). Not met.

**S7 interface.** Source: `ABCI 2.0` (`ABCISemVer = "2.0.0"`); `validator_updates` with `pub_key_type` and `pub_key_bytes`, activating at `H+2` (`BE68` capture lines 643, 667–669, 750–758). Met natively.

**S8 language.** Go. The repository is public; its license file was not fetched.

**Result.** Stock `CometBFT` fails S1, S2 and S6 by engine code, S4 as `BS24` states it, and meets S5 and S7. It is proposed as an exclusion below (`X-stock-cometbft-engine`).

## Engine B: a `CometBFT` fork, Go

No published fork was found (see Not available). This section states, from the sources of Engine A, what a fork must change on each surface, and is a composition throughout.

**S1 vote keys.** Composition: add `crypto/mldsa87` modelled line for line on `crypto/mldsa65/key.go` and `const.go`, over `circl v1.6.5` `sign/mldsa/mldsa87`, which already exists at the pinned tag with the same `SignTo`/`Verify` calls (`E-cometbft-main-keytypes`); add a `keys.proto` `oneof` field, the codec cases, an `ABCIPubKeyType`, and `mldsa87` in `MaxSignatureSize`; enable it through `ValidatorParams.pub_key_types`. Deduction: this follows the path `v0.40.0` took for `ml_dsa_65` (`CHANGELOG.md` lines 168–196; unreleased line 15 for `UpdateValidator`), so the work is bounded and its shape is known; the commit reserve grows with `MaxSignatureSize` (`params.go` lines 58–69). Alternatively, Go's own `crypto/mldsa` (`go1.27.5`, `E-go-tls-pq`) supplies `ML-DSA-87`. Engine code, small.

**S2 widths.** Composition: make `tmhash` a 64-byte hash (`cSHAKE256-512`, `S41`), which changes every Merkle root (`merkle/hash.go`), `ValidateHash`, `BlockID` and `PartSetHeader` validation, and the spec's "length 32" rules; widen `crypto.AddressSize` from 20 bytes to a 64-byte key hash, which changes `CommitSig`, `Vote`, `ProposerAddress` and the commit size constants (`block.go` lines 595–622). Deduction: hash width is concentrated in `tmhash` and `ValidateHash`, but the 20-byte address constant and the 32-byte rules recur in data structures, evidence, the light client and the spec; the fork leaves wire compatibility with every stock `CometBFT` network and light client, which this chain does not need. The size of the change was not measured (only the captured files were read). Engine code, wide.

**S3 roots.** Application side, as in Engine A: a 64-byte `AppHash` committing the five roots. Once S2 is changed, the vote binds them at 512 bits. A fork could instead add header fields; nothing found requires it.

**S4 propagation.** Composition: replace full-part proposal gossip with a compact announcement (header and short IDs, `BS24`) and a fetch for misses, in the consensus reactor, keeping the `app` mempool for dissemination. Engine code; the reactor source was not fetched, so the extent is unknown. The reference-block composition of Engine A is the application-side alternative, with the same open costs.

**S5 sizes.** Configuration, as in Engine A. With 64-byte addresses the commit grows by 44 B per signature: `96.9 KiB` at `N = 21`, `295.1 KiB` at `N = 64` (deduction from `block.go` lines 595–622), just above the `294 KiB` the critical path states for step 9.

**S6 transport.** Composition: either (a) keep `lp2p`, pin `CurvePreferences` to `SecP384r1MLKEM1024` in the `go-libp2p` TLS configuration, and add an `ML-DSA-87` key type to libp2p identities, which is a change to `go-libp2p` and its key protobuf (`crypto.proto` lines 7–12), shared with every libp2p implementation; or (b) replace `SecretConnection` with a QUIC transport using Go's `crypto/tls` directly, with `SecP384r1MLKEM1024` and pinned `ML-DSA-87` certificates, both present in released Go (`E-go-tls-pq`). Deduction: (b) stays inside the fork and needs no other project to change; (a) forks a second library. Engine code.

**S7 interface.** Unchanged `ABCI 2.0`. Met.

**S8 language.** Go.

**Result.** A fork meets every surface with engine code on S1, S2, S4 and S6. It is proposed as candidate `C-cometbft-pq-fork`.

## Engine C: a Rust engine on `Malachite` (`circlefin/malachite` `main`, `0.9.0`)

`Malachite` is the Rust implementation of the Tendermint algorithm found; `tendermint-rs` offers data structures, an `ABCI` application framework, a light client and RPC, but no consensus node (`E-tendermint-rs-scope`), so it is not an engine candidate.

**S1 vote keys.** Source: the signing scheme is an associated type of the application's `Context`, encoded as bytes; the shipped schemes are `ed25519` and `ecdsa` (`k256`, `p256`, `p384`) (`E-malachite-main`: `context.rs` lines 7–44, `signing.rs` lines 12–39, `Cargo.toml` lines 4–36). Rust `ML-DSA-87` exists in `aws-lc-rs`, as `rustls-aws-lc-rs` uses it (`E-rustls-aws-lc-rs-pq`, `sign.rs` lines 345–378), and in RustCrypto `ml-dsa` `0.1.3`, unaudited (`E-rustcrypto-ml-dsa`). Composition: a signing crate implementing `SigningScheme`, `Signer` and `Verifier` for `ML-DSA-87`, on the pattern of `signing-ed25519`. Change: a new crate beside the engine, no change to its core. Possible.

**S2 widths.** Source: `Address`, `Value`, `ValueId`, `Validator` and `ValidatorSet` are application-defined (`context.rs` lines 7–44); the commit certificate holds `(address, signature)` pairs and the `ValueId` (`certificate.rs` lines 16–41). Deduction: no hash or address width is fixed by the engine; 64-byte value IDs, 64-byte validator addresses and a 64-byte validator-set hash are the application's types. Change: application side (the `Context`). Possible.

**S3 roots.** Deduction: the block header is part of the application's `Value`, so `ancestry_mmr_root_64B` and the other roots are header fields the application defines directly. Application side. Possible.

**S4 propagation.** Source: values travel as a stream of application-defined `ProposalPart`s (`ReceivedProposalPart`, `msgs.rs` lines 400–415; `ValuePayload::ProposalAndParts`, default; `ProposalOnly` marked "TODO", `config/lib.rs` lines 874–890); the application owns the mempool (`ARCHITECTURE.md` line 59 lists "Should the application handle the dissemination of user transactions using a mempool?" among the application's choices). Composition: stream a `CT-CompactBlock` (header and short IDs) as the proposal parts and fetch misses over the application's own protocol. Change: application side within the engine's design; the miss-fetch protocol is new code. Possible.

**S5 sizes.** Source: `pubsub_max_size` 4 MiB, per-topic limits, `rpc_max_size` 10 MiB (`config/lib.rs` lines 136–172). Deduction: `1.5 MiB` transactions travel in the application's mempool, not consensus messages, and proposal parts are bounded per message by configuration; the commit-certificate encoding is the application's (with 64-byte addresses and `ML-DSA-87`, `~4,691 B` per signature before framing, by deduction). Configuration. Met.

**S6 transport.** Source: libp2p over TCP with `noise` and `yamux`, or QUIC (`network/lib.rs` lines 473–500); libp2p identities are `Ed25519`, `RSA`, `Secp256k1` or `ECDSA` (`E-rust-libp2p-tls-identity`, `keypair.rs` lines 88–103) with an `ECDSA P-256` certificate (`certificate.rs` line 45); `libp2p-tls` on `master` prefers `X25519MLKEM768` and can require it (`lib.rs` lines 38–60); `rustls-aws-lc-rs` offers `SECP384R1MLKEM1024` and `ML-DSA-87` signing and verification (`E-rustls-aws-lc-rs-pq`); the actor interface lets the application replace the networking actor (`ARCHITECTURE.md` lines 103–110).

Deduction: TCP with `noise` is classical; QUIC gives at most `X25519MLKEM768` with classical identities.

Composition: either a `libp2p-tls` change to offer only `SECP384R1MLKEM1024` (one provider line, `lib.rs` lines 44–50) plus an `ML-DSA-87` libp2p key type (the same cross-project change as Engine B (a)), or a replacement networking actor over QUIC with `rustls-aws-lc-rs`, `SECP384R1MLKEM1024` and pinned `ML-DSA-87` certificates.

Change: engine code at the network layer, in Rust. Possible; `rustls` `main` is a `0.24` pre-release and its use from the QUIC stack is unexamined.

**S7 interface.** Source: `Malachite` exposes `AppMsg`, not `ABCI` (`ARCHITECTURE.md`, no `ABCI`; `msgs.rs` lines 270–530); the next height's validator set is returned by the application in `HeightParams` on `Finalized` (`msgs.rs` lines 458–475; `height_params.rs` lines 8–20). Deduction, the correspondence by method:

| `ABCI 2.0` (`BE68`) | `Malachite` `AppMsg` | Gap |
| --- | --- | --- |
| `PrepareProposal` | `GetValue` | the adapter gathers the transactions; `Malachite` has no mempool |
| `ProcessProposal` | the `ProposedValue` the application returns from `ReceivedProposalPart` when the parts complete | how a rejection is expressed is defined outside the captured files; not checked |
| `ExtendVote`, `VerifyVoteExtension` | `ExtendVote`, `VerifyVoteExtensions` | none found |
| `FinalizeBlock`, `Commit` | `Decided`, then `Finalized` | the commit certificate replaces `CommitInfo`; evidence arrives on `Finalized` |
| `validator_updates`, active at `H+2` | `HeightParams.validator_set` for the next height | `Malachite` applies the set the application returns for the next height; an adapter keeps `H+2` by holding each update one height |
| `InitChain`, `Info`, snapshots | `ConsensusReady`, `GetDecidedValues`, `ProcessSyncedValue` | snapshot state sync was not found in the captured messages |

Composition: an `ABCI 2.0` client adapter, in Rust, that drives an `ABCI 2.0` application over socket, gRPC or in-process calls, with `ABCI 2.0` protobufs generated from the `CometBFT` `proto` tree (`tendermint-rs` is tested against `v0.34.21`, before `ABCI 2.0`). Change: new engine-side code. Possible; no existing adapter was found.

**S8 language.** Rust. Apache 2.0 (README license section). Maturity: "alpha … not externally audited" (README lines 38–40).

**Result.** A `Malachite`-based engine meets S1, S2, S3, S4 and S5 by application-side code and configuration, S6 by network-layer engine code, and S7 by a new adapter. It is proposed as candidate `C-malachite-pq-engine`.

## Surfaces by engine

| Surface | A: stock `CometBFT` | B: `CometBFT` fork | C: `Malachite`-based |
| --- | --- | --- | --- |
| S1 `ML-DSA-87` votes | not met (`ml_dsa_65` only) | engine code, small | new signing crate |
| S2 64-byte hashes, addresses | not met (SHA-256, 20 B) | engine code, wide | application types |
| S3 64-byte roots | `AppHash`, bound at 256 bits | `AppHash`, bound at 512 bits | application header |
| S4 compact relay | not met; reference-block composition unexamined | engine code (reactor) | application parts and miss fetch |
| S5 sizes | configuration | configuration | configuration |
| S6 PQ transport | not met | engine code (own QUIC, or libp2p change) | network-layer code (own actor, or libp2p change) |
| S7 `ABCI 2.0` | native | native | new adapter |
| S8 language | Go | Go | Rust |

Each of `ML-DSA-87` votes, 64-byte header commitments, compact relay and post-quantum transport is possible in B and in C, and excluded in A only as A ships.

## Readings and the candidates that conform

Readings of "`CometBFT`" in `R-gate2-consensus`:

- **K1** the released Go engine, unmodified;
- **K2** the Go `CometBFT` codebase, forked where the construction needs it;
- **K3** the Tendermint protocol behind the `ABCI 2.0` interface, in any engine.

Readings of `R-rust` (concept `C04`, "We'll be using Rust."):

- **U1** every component is Rust, the consensus engine included;
- **U2** what this project writes is Rust; an adopted engine may be in another language.

| | U1 | U2 |
| --- | --- | --- |
| K1 | none | none: stock `CometBFT` fails S1, S2 and S6 (`X-stock-cometbft-engine`) |
| K2 | none: the fork is Go | `C-cometbft-pq-fork` |
| K3 | `C-malachite-pq-engine` | `C-cometbft-pq-fork`, `C-malachite-pq-engine` |

Deductions from the table:

- Under K1 no candidate meets `R-gate2-consensus` as written, because the released engine has no `ML-DSA-87` key type. K1 can be met only by a change upstream (`CometBFT` adding `ml_dsa_87` and a 64-byte hash and address mode), which this record cannot bring about.
- K2 with U1 conflicts: no Go engine satisfies a Rust-only reading. Satisfying both takes the owner narrowing one of them.
- Under K3 the `ABCI 2.0` text holds in its stricter sense, the wire interface, through `C-malachite-pq-engine`'s adapter. A looser sense (the same method semantics through `Malachite`'s own `AppMsg`) would drop the adapter; this record does not adopt it.
- `N-era2-pol` is unaffected: both candidates keep a validator-set update path for the Era-2 swap (S7).

## Candidates

### C-cometbft-pq-fork

- **Source.** `E-cometbft-main-keytypes`, `E-cometbft-main-hash-widths`, `E-cometbft-main-transport-and-propagation`, `E-go-tls-pq`, `E-go-libp2p-tls-identity`; `BE68`. The fork itself is a composition; no published fork was found.
- **Mechanism.** `CometBFT` `main` with: an `ml_dsa_87` validator key type over `circl v1.6.5` or Go `crypto/mldsa`; `tmhash` widened to a 64-byte `cSHAKE256-512` and validator addresses to 64 bytes; the five 64-byte roots committed in a 64-byte `AppHash`; compact proposal relay in the consensus reactor with an `app` mempool; a QUIC transport on Go `crypto/tls` pinned to `SecP384r1MLKEM1024` with `ML-DSA-87` node certificates. `ABCI 2.0` unchanged.
- **Assumptions.** The fork is maintained against upstream; Go's `crypto/tls` `ML-DSA-87` and `SecP384r1MLKEM1024` support as in `go1.27.5`; the hash-width change is complete across data structures, evidence, light client and spec; no external `CometBFT` network or IBC light client must verify this chain.
- **Participants and lifecycle.**
  - *Genesis:* the application returns the `ML-DSA-87` `ValidatorRegistry` in `InitChain`; `ValidatorParams.pub_key_types = ["ml_dsa_87"]`.
  - *Ingress:* the application's mempool (`app`) holds and disseminates transactions; the engine does not re-gossip them.
  - *Proposal:* the round's proposer calls `PrepareProposal`, signs the proposal with `ML-DSA-87`, and announces header and short IDs; validators reconstruct, fetch misses, and call `ProcessProposal`.
  - *Votes:* each validator signs prevote and precommit (and the vote extension) over the 64-byte `BlockID` with `ML-DSA-87`.
  - *Commit:* `FinalizeBlock` and `Commit`; the next header carries the `LastCommit` (`96.9–295.1 KiB` at `N = 21–64`) and a 64-byte `AppHash` over the five roots.
  - *Validator change:* `validator_updates` at `H`, `NextValidatorsHash` at `H+1`, active at `H+2`; the Era-2 swap uses the same path.
  - *Non-validator nodes:* sync blocks and verify commits; they emit no proposals.
  - *Light and mesh clients (`BS34`):* verify 64-byte headers and `ML-DSA-87` commits against `validators_hash` (64 bytes once S2 is changed).
  - *Peer connection:* QUIC handshake with `SecP384r1MLKEM1024` and mutual `ML-DSA-87` certificates pinned to node IDs.
- **Costs.** Go, so it fails `R-rust` under U1. Engine code on S1 (small, on `ml_dsa_65`'s path), S2 (wide), S4 (reactor; extent unknown) and S6 (a new transport). A permanent fork with no wire compatibility with stock `CometBFT`. Commit verification of up to 64 `ML-DSA-87` signatures per height, unmeasured.
- **Cases examined.** `N = 21` and `N = 64` commit sizes; `1.5 MiB` transactions against `max_tx_bytes`; `8 MiB` witness ceiling against `MaxBlockSizeBytes`; validator activation timing; light-client verification width.

### C-malachite-pq-engine

- **Source.** `E-malachite-main`, `E-rust-libp2p-tls-identity`, `E-rustls-aws-lc-rs-pq`, `E-rustcrypto-ml-dsa`, `E-tendermint-rs-scope`; `BE68`. The engine assembly and the adapter are compositions.
- **Mechanism.** `Malachite` `0.9.0` core (Tendermint algorithm, vote keeper, driver, WAL, sync) with: an `ML-DSA-87` `SigningScheme` crate over `aws-lc-rs` or RustCrypto `ml-dsa`; a `Context` with 64-byte addresses, value IDs and validator-set hash and a header carrying the five roots; `CT-CompactBlock` proposal parts with an application miss-fetch protocol; a networking actor over QUIC with `rustls-aws-lc-rs` pinned to `SECP384R1MLKEM1024` and `ML-DSA-87` certificates (or a `libp2p-tls` change plus an `ML-DSA-87` libp2p key type); an `ABCI 2.0` client adapter in Rust.
- **Assumptions.** `Malachite` matures from alpha and is audited before mainnet; the `rustls` pre-release or its successor reaches the QUIC stack; the adapter reproduces `ABCI 2.0` semantics, including `H+2` activation, faithfully; no published adapter exists to reuse.
- **Participants and lifecycle.**
  - *Genesis:* the adapter calls `InitChain`; its reply becomes the first `HeightParams.validator_set`, answered to `ConsensusReady`.
  - *Ingress:* the application's mempool, outside the engine.
  - *Proposal:* on `GetValue` the adapter calls `PrepareProposal` and streams the compact block as proposal parts; receivers reassemble, fetch misses, and the adapter calls `ProcessProposal`.
  - *Votes:* the engine signs prevote, precommit and extension with the `ML-DSA-87` scheme; `ExtendVote` and `VerifyVoteExtensions` pass to the application.
  - *Commit:* on `Decided` and `Finalized` the adapter calls `FinalizeBlock` and `Commit` and answers with the next `HeightParams`.
  - *Validator change:* the adapter holds each `validator_updates` one height so the set takes effect at `H+2`; the Era-2 swap uses the same path.
  - *Non-validator nodes:* value sync (`GetDecidedValues`, `ProcessSyncedValue`); no proposals.
  - *Light and mesh clients:* verify the application's 64-byte header and the certificate's `ML-DSA-87` signatures; the light-client protocol is the application's to define, since `Malachite` ships none in the captured sources.
  - *Peer connection:* as in `C-cometbft-pq-fork`, in Rust.
- **Costs.** Alpha and unaudited engine; new code for the signing crate, the `Context`, compact relay, the networking actor and the `ABCI 2.0` adapter; a light client and state-sync snapshots to supply; unmeasured `ML-DSA-87` verification cost. Meets `R-rust` under both U1 and U2.
- **Cases examined.** The same as `C-cometbft-pq-fork`, plus the method-by-method `ABCI 2.0` correspondence and the `H+1` against `H+2` activation difference.

## Excluded

### X-stock-cometbft-engine (proposed)

- **Failed instance.** `cometbft/cometbft` `main` after `v0.40.0`, as fetched 2026-12-14, used unmodified as the Era-1 engine.
- **Requirements failed.** `R-gate2-consensus`: no `ML-DSA-87` key type; `MaxSignatureSize` rejects `4,627 B` signatures. `R-identity-width` with `X32`: votes bind a 32-byte SHA-256 `BlockID`, validator identities are 20-byte truncated hashes, and the validator-set hash is 32 bytes. The post-quantum transport of `BS24`: `SecretConnection` is X25519 and `ed25519`; the experimental `lp2p` gives `X25519MLKEM768` at best, with classical identities.
- **Not claimed.** Nothing here excludes `CometBFT` forks (`C-cometbft-pq-fork`) or the Tendermint protocol.
- **Reopens when** a released `CometBFT` adds an `ML-DSA-87` key type, a 64-byte hash and address mode, and a transport with `SecP384r1MLKEM1024` and post-quantum node identities.

### X-libp2p-default-pq-transport (proposed)

- **Failed instance.** libp2p QUIC with its default TLS handshake, in `go-libp2p` `master` (as `CometBFT`'s `lp2p` uses it) and in `rust-libp2p` `master` (as `Malachite` uses it), as the `BS24` peer transport.
- **Requirement failed.** `BQ10` item 1 and the cryptography group's Category-5 pairing (`PQ Rederivation Summary Conclusion.md` lines 238–239): the negotiated group is `X25519MLKEM768`, admitted only as a compatibility fallback, and node identities are `Ed25519`, `RSA`, `Secp256k1` or `ECDSA` with an `ECDSA P-256` certificate.
- **Not claimed.** libp2p with a changed group list and an added `ML-DSA-87` key type is not excluded; it is option (a) of both candidates.
- **Reopens when** libp2p offers `SecP384r1MLKEM1024` selection and `ML-DSA-87` peer identities.

## Settled reasoning proposed

- **S-cometbft-pq-key-is-mldsa65.** `CometBFT` `main` after `v0.40.0` supports `ml_dsa_65` validator keys (circl, deterministic, empty context, 20-byte `SHA256(pubkey)[:20]` address) and no `ML-DSA-87`; adding `ml_dsa_87` follows the same path, over the `mldsa87` package already present in the pinned `circl v1.6.5`. Source: `E-cometbft-main-keytypes`. Reopen if upstream adds `ml_dsa_87`.
- **S-cometbft-vote-binding-is-256-bit.** In stock `CometBFT`, `AppHash` may be 64 bytes, but every vote signs a `CanonicalVote` over a 32-byte SHA-256 `BlockID` whose header Merkle root contains `AppHash`; 64-byte application roots are therefore bound by consensus at 256-bit strength until `tmhash` and addresses are widened in the engine. Source: `E-cometbft-main-hash-widths`; deduction against `X32`, `S41`.
- **S-abci2-interface-is-width-neutral.** `ABCI 2.0` carries hashes and addresses as `bytes` whose widths it takes from the core data structures; an engine with 64-byte hashes and addresses can keep the `ABCI 2.0` method set. Source: `BE68` (capture lines 326–327, 431–435, 500–507, 564–565, 630–634, 734–746); deduction.
- **S-malachite-types-are-application-defined.** In `Malachite`, the signing scheme, addresses, values, value IDs, validator set and proposal parts are application types, so `ML-DSA-87`, 64-byte widths, the header roots and compact proposal parts need no change to its core; its interface is `AppMsg`, not `ABCI`, and the next height's validator set comes from the application directly. Source: `E-malachite-main`.
- **S-pq-transport-parts-exist.** Released Go (`go1.27.5`) `crypto/tls` and `rustls-aws-lc-rs` (`0.24.0-dev.3`, pre-release) both offer `SecP384r1MLKEM1024` key exchange and `ML-DSA-87` TLS 1.3 signatures; neither libp2p implementation offers an `ML-DSA-87` identity. A transport meeting `BS24` is therefore built on TLS directly, or by extending libp2p's key types. Source: `E-go-tls-pq`, `E-rustls-aws-lc-rs-pq`, `E-go-libp2p-tls-identity`, `E-rust-libp2p-tls-identity`.
- **Proposed note on `BS19` (limit column, not a reopening).** The stock `CometBFT` `CommitSig` carries a 20-byte validator address, a flag and a timestamp per signature rather than an index or bitmap; at `ML-DSA-87` the `LastCommit` is `96.0–292.3 KiB` at `N = 21–64` with 20-byte addresses and `96.9–295.1 KiB` with 64-byte addresses. The `H → H+2` activation is `CometBFT`'s; a `Malachite`-based engine activates the set the application returns for the next height, and keeps `H+2` only through its adapter. Source: `E-cometbft-main-hash-widths`, `E-malachite-main`, `BE68`.

## Answer

No engine supplies `R-gate2-consensus`'s `ML-DSA-87` BFT behind `ABCI 2.0` as released. Stock `CometBFT` (Go, `main` after `v0.40.0`) now has a post-quantum validator key, but it is `ML-DSA-65`; it binds votes to 32-byte SHA-256 block IDs and 20-byte addresses, which `X32` excludes; it relays full 64 KiB block parts, not compact blocks; and its transports are classical (`SecretConnection`) or `X25519MLKEM768` with classical identities (experimental `lp2p`). It meets the `ABCI 2.0` interface and every size limit by configuration. It is excluded as shipped (`X-stock-cometbft-engine`).

Two engines conform once changed:

- **`C-cometbft-pq-fork` (Go).** Engine code adds `ml_dsa_87` on the path `ml_dsa_65` took, widens `tmhash` and addresses to 64 bytes (the widest change), adds compact relay in the reactor, and replaces the transport with QUIC on Go `crypto/tls` (`SecP384r1MLKEM1024`, `ML-DSA-87` certificates). `ABCI 2.0` is unchanged; the 64-byte roots ride in `AppHash`.
- **`C-malachite-pq-engine` (Rust).** `Malachite` leaves signing, widths, header and proposal parts to the application, so `ML-DSA-87`, 64-byte commitments and compact relay are application-side crates; the post-quantum transport is network-layer code over `rustls-aws-lc-rs`; and `ABCI 2.0` needs a new Rust adapter, which also restores `H+2` activation. The engine is alpha and unaudited.

Each of `ML-DSA-87` votes, 64-byte header commitments, compact relay and post-quantum transport is shown possible in both candidates. None is shown possible in stock `CometBFT`; none is excluded for the family.

Conforming candidates by reading: under K1 (the released Go engine) none; under K2 (the Go codebase, forked) with U2 (`R-rust` covers only what the project writes), `C-cometbft-pq-fork`; under K2 with U1 (`R-rust` covers the engine) none; under K3 (the Tendermint protocol behind `ABCI 2.0`) with U1, `C-malachite-pq-engine`; under K3 with U2, both. Which reading holds is the owner's decision that step 8 already names.

## What the evidence does not settle

- The extent of the S2 width change in a `CometBFT` fork and of the S4 reactor change: only the files captured here were read.
- Whether a published `CometBFT` fork or `Malachite` `ABCI` adapter already exists: repository search was blocked.
- Whether the libp2p releases each engine pins behave as their `master` branches do.
- The cost of `ML-DSA-87` commit verification at `N = 21–64` in either engine, and the compact-relay latency inside the `2.0 s` slot of `BS24`: unmeasured. Step 9's analytic figures stand until the `BS44` harness measures them.
- The data-availability and block-sync costs of the reference-block composition, which would let stock `CometBFT` propagation approach `BS24` without engine code: unexamined.
- `Malachite`'s light-client and state-sync story against `BS34`'s mesh-node verification: not examined beyond the captured messages.

## Proposed entries for integration

### Evidence

Each row is one proposed evidence-register entry; the full source identities and passages are in Sources and access above.

| ID | Source | Level | Supports |
| --- | --- | --- | --- |
| E-cometbft-main-keytypes | `cometbft/cometbft` `main` after `v0.40.0`: `crypto/encoding/codec.go`, `crypto/mldsa65/key.go`, `const.go`, `proto/tendermint/crypto/keys.proto`, `types/signable.go`, `types/params.go`, `CHANGELOG.md`, `version/version.go`; `cloudflare/circl` `v1.6.5` and `main` `sign/mldsa/mldsa87/dilithium.go` | reviewed | `S-cometbft-pq-key-is-mldsa65`, `X-stock-cometbft-engine`, `C-cometbft-pq-fork` (S1) |
| E-cometbft-main-hash-widths | same branch: `crypto/tmhash/hash.go`, `crypto/merkle/hash.go`, `types/validation.go`, `types/block.go`, `types/validator_set.go`, `types/validator.go`, `spec/core/data_structures.md` | reviewed | `S-cometbft-vote-binding-is-256-bit`, the `BS19` note, `X-stock-cometbft-engine` |
| E-cometbft-main-transport-and-propagation | same branch: `p2p/conn/secret_connection.go`, `lp2p/host.go`, `config/config.go`; block parts in `types/params.go` and `data_structures.md` | reviewed | `X-stock-cometbft-engine`, `X-libp2p-default-pq-transport`, S4 and S6 of both candidates |
| E-go-libp2p-tls-identity | `libp2p/go-libp2p` `master`: `core/crypto/pb/crypto.proto`, `p2p/security/tls/crypto.go` | reviewed | `X-libp2p-default-pq-transport`, `S-pq-transport-parts-exist` |
| E-go-tls-pq | `golang/go` `master` `crypto/tls/common.go`, `defaults.go`, `crypto/mldsa/mldsa.go`; `pkg.go.dev` `go1.27.5` excerpt | reviewed | `S-pq-transport-parts-exist`, `C-cometbft-pq-fork` (S1, S6) |
| E-malachite-main | `circlefin/malachite` `main` `0.9.0`: `README.md`, `ARCHITECTURE.md`, `code/Cargo.toml`, `core-types` `context.rs`, `signing.rs`, `height_params.rs`, `certificate.rs`, `app-channel/src/msgs.rs`, `config/src/lib.rs`, `network/src/lib.rs`, `signing-ecdsa/Cargo.toml` | reviewed | `S-malachite-types-are-application-defined`, `C-malachite-pq-engine`, the `BS19` note |
| E-rust-libp2p-tls-identity | `libp2p/rust-libp2p` `master`: `identity/src/keypair.rs`, `transports/tls/src/lib.rs`, `Cargo.toml`, `certificate.rs` | reviewed | `X-libp2p-default-pq-transport`, `S-pq-transport-parts-exist` |
| E-rustls-aws-lc-rs-pq | `rustls/rustls` `main` `0.24.0-dev.3`: `README.md`, `rustls-aws-lc-rs/src/kx.rs`, `lib.rs`, `sign.rs` | reviewed | `S-pq-transport-parts-exist`, `C-malachite-pq-engine` (S1, S6) |
| E-rustcrypto-ml-dsa | `RustCrypto/signatures` `master` `ml-dsa` `0.1.3`: `README.md`, `Cargo.toml` | lead (implementation unchecked) | `C-malachite-pq-engine` (S1, alternative) |
| E-tendermint-rs-scope | `cometbft/tendermint-rs` `main` `README.md` | reviewed (scope only) | that `tendermint-rs` is no engine candidate |

### Candidates

`C-cometbft-pq-fork` and `C-malachite-pq-engine`, as stated under Candidates.

### Exclusions

`X-stock-cometbft-engine` and `X-libp2p-default-pq-transport`, as stated under Excluded.

### Settled reasoning

`S-cometbft-pq-key-is-mldsa65`, `S-cometbft-vote-binding-is-256-bit`, `S-abci2-interface-is-width-neutral`, `S-malachite-types-are-application-defined`, `S-pq-transport-parts-exist`, and the note on `BS19`'s limit column, as stated under Settled reasoning proposed.

### Critical path changes proposed

- **Step 8.** Bridge: `C-cometbft-pq-fork` or `C-malachite-pq-engine`, with stock `CometBFT` excluded (`X-stock-cometbft-engine`). Status stays **open**, now keyed only to the owner decision on reading `R-gate2-consensus` and `R-rust` together, put with the readings table above. Once the owner chooses, step 8 closes on the candidate the reading leaves; if K1 is chosen, no candidate conforms and the step reports a gap.
- **Step 9.** The `LastCommit` range becomes `96.0–295.1 KiB` at `N = 21–64` (`96.9–295.1 KiB` with 64-byte addresses); the vote form stays one `ML-DSA-87` signature per validator and the status stays **closed (analytic)**. Compact relay is not stock in either engine, so `BS24`'s propagation budget rests on the chosen candidate's S4 work.
- **Step 14.** The engine part is answered: Go for `C-cometbft-pq-fork`, Rust for `C-malachite-pq-engine`, with the Rust signing, transport and adapter crates of the latter as rows for `Q-rust-component-map`.
- **Step 12.** Under both candidates only the round's validator proposes; nothing here changes the step, and `Q-node-operator-roles` can read this answer.
- **Follow-up if the owner's reading leaves only `C-malachite-pq-engine`.** A question on its light-client and state-sync bridge for `BS34`'s mesh nodes, which `Malachite` does not provide in the captured sources.

## Report items

- **Route.** Done: to research-integrate, for this scratchpad.
- **Owner queue.** Which reading of `R-gate2-consensus`'s "`CometBFT`" holds (K1 the released Go engine, K2 the Go codebase forked, K3 the Tendermint protocol behind `ABCI 2.0`), and whether `R-rust` covers the consensus engine (U1) or only what the project writes (U2). The conforming candidates per pair are in the readings table: K1 none; K2 with U2 `C-cometbft-pq-fork`; K2 with U1 none; K3 with U1 `C-malachite-pq-engine`; K3 with U2 both.
