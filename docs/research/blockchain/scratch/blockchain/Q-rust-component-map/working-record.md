# Q-rust-component-map — Working Record

- **Group and area:** `blockchain/blockchain`.
- **Question (research queue):** For each component of the construction, which maintained Rust implementation exists, which must be ported from a non-Rust reference, and what does the port cover? Components: the `QRVM` with `BS40`'s precompile table; the `0x09`, `0x0A` and `0x0C` verifiers; the `ML-DSA-87`, `ML-KEM-1024`, `cSHAKE256-512` and `KMAC256` primitives; `CT-JMT-512`; the `MMR`; `Block-STM`; the `ABCI 2.0` application; `GossipSub v1.1`; `Iroh`/`Pkarr` discovery; `MLS` `0x0022`; `Plonky3` `keccak-air`; and contract compilation by `Hyperion`.
- **Required output (research queue):** a sourced table, one row per component: the Rust implementation with its source and version, or the reference to port and the port's scope. For the `QRVM`, what a Rust EVM base must change for 64-byte words and addresses (`BE90`). Components with no Rust path named, and `Hyperion`'s place (toolchain or node) stated for the owner's reading of `R-rust`.
- **Step bridged:** 14 of [blockchain-critical-path.md](../../../blockchain-critical-path.md). The engine part of step 14 belongs to `Q-pq-consensus-engine` and is not answered here (see "Handed to other questions").
- **Requirements read:** [blockchain-requirements.md](../../../blockchain-requirements.md), all rows; this question bears on `R-rust`, `R-qrvm-substrate`, `R-open-implementation`, `R-identity-width`, `R-phase-d-precompiles`, `R-phase-d-mls`, `R-gate2-consensus`, `R-gate3-register-gossip`.
- **Owner records read:** [concept.md](../../../../../planning/concept.md) (`C04` "We'll be using Rust.", `C06`, `O01`).
- **Run date:** 2026-12-14.

## Reopen Check

Checked before work began against the notebook's settled reasoning (`BS01`–`BS44`, `S-era1-quota-without-pol`, `S-construction-scope`), its exclusion ledger (`BX01`–`BX16`) and the inherited `X25`, `X27`, `X32`, `X33`, as read on 2026-12-14.

- This question reopens no settled or excluded entry. It maps the construction the critical path states onto implementation sources; it proposes no new mechanism for any step.
- `BX13` is respected: no candidate below translates 256-bit `solc` bytecode; contracts stay compiled from source (`BS27`).
- `BX16` and `BS40` are respected: the precompile table mapped is `BS40`'s, with `0x01`, `0x04`, `0x05`, `0x07` disabled.
- `X32` is used as a premise: every hash, root and address a Rust component would carry at 32 bytes is listed as a change the port must make, never as acceptable as is.
- Four findings below are new evidence bearing on settled entries, named here before the work as the evidence they rest on; none reopens an entry, and each is handed on rather than settled here: (1) the `aptos-core` licence on branch `main` (`E-aptos-core-licence`), which bears on the sources `BE73` and `BE76` name for `Block-STM` and `JMT`; (2) the classical identity keys of the Rust `libp2p`, `Iroh` and `Pkarr` crates (`E-libp2p-identity-rs`, `E-iroh-rs`, `E-pkarr-rs`), which bears on `BS16`, `BS20` and `BS24`; (3) the absence of a `CSHAKE256_512` opcode at the audited `go-qrl` and `hyperion` revisions (`E-goqrl-vm-widths`, `E-hyperion-builtins`), which bears on `S45` as `blockchain.md` states it; (4) the closed validator key type of the published Rust `ABCI` bindings (`E-rust-abci-bindings`), which bears on `BS19`.

## Statement Classes Used Here

Each finding below is marked as one of:

- **Source:** what a fetched or captured text states, with its location.
- **Deduction:** what this record infers from sources it cites; the inference is this record's, not the source's.
- **Composition:** a construction this record proposes from parts that sources give separately; no source states the whole.

## Sources

### How sources were identified

- Crates were identified from the crates.io sparse index (`index.crates.io`), which gives every published version, its yanked flag, its publication time and its archive checksum. The archive of each crate examined was fetched from `static.crates.io`, and its sha256 was checked equal to the index checksum. Versions named below are the latest non-yanked version in the index on 2026-12-14.
- Files of repositories not published as crates were fetched from `raw.githubusercontent.com` at a pinned commit where the notebook already names one (`go-qrl` `e45bdc6ad71edabc696646c9d308ef385d1a3578`, `BE90`; `hyperion` `52ac040998f45a9ddaf857d4898159b56de0bc93`, `BE91`), and otherwise at a branch or tag; a branch fetch is identified by branch, path, byte length and sha256, because the GitHub API and `github.com` refused this session (HTTP 403), so no commit identifier could be read for a branch.
- "Maintained" is judged here only from what the index shows: the publication time of the latest release, and pre-release markers in the version. No repository activity, issue tracker, download count or maintainer statement was reachable (the crates.io API and `docs.rs` refused, HTTP 403). Every "maintained" below means "has a release published in 2026" unless stated otherwise.

### Fetched and captured by this run (in [papers](../../../papers/))

Each sha256 below is of the captured file, given by its first 16 hex digits.

| Proposed ID | Identity and version | Captured | Passages examined | Level |
| --- | --- | --- | --- | --- |
| `E-goqrl-vm-widths` | `theQRL/go-qrl` at `e45bdc6a…` (the `BE90` commit), eight files; byte lengths and sha256 in the note below the table | [common.go](../../../papers/go-qrl-e45bdc6a-core-vm-common.go), [stack.go](../../../papers/go-qrl-e45bdc6a-core-vm-stack.go), [types.go](../../../papers/go-qrl-e45bdc6a-common-types.go), [opcodes.go](../../../papers/go-qrl-e45bdc6a-core-vm-opcodes.go), [instructions.go](../../../papers/go-qrl-e45bdc6a-core-vm-instructions.go), [crypto.go](../../../papers/go-qrl-e45bdc6a-crypto-crypto.go), [go.mod](../../../papers/go-qrl-e45bdc6a-go.mod), [uint512.go](../../../papers/go-qrl-e45bdc6a-common-uint512-uint512.go) | common.go 27–30, 71–76; stack.go 17–36; types.go 36–47, 215–232, 364–370; opcodes.go 69, 121–122, 164, 200, 220, 240; instructions.go 1–15 (licence), 266–276, 460–475, 514–526, 547–563; crypto.go 80–104; go.mod 30; uint512.go 1–27 | reviewed |
| `E-revm-widths` | `revm-interpreter` 43.0.2 (crate archive `aa32f5099a266329`, published 2026-09-24): `src/interpreter/stack.rs` (`e1527506422c9b6d`), `src/interpreter/shared_memory.rs` (`ea683e4994d514c6`), `src/interpreter_types.rs` (`063704748035133d`); `revm-primitives` 43.0.0 `src/lib.rs` (read, not captured) | [stack.rs](../../../papers/revm-interpreter-43.0.2-interpreter-stack.rs), [shared_memory.rs](../../../papers/revm-interpreter-43.0.2-interpreter-shared_memory.rs), [interpreter_types.rs](../../../papers/revm-interpreter-43.0.2-interpreter_types.rs) | stack.rs 8–15; shared_memory.rs 556–561; interpreter_types.rs 161–166; `revm-primitives` lib.rs 43–55 (re-exports `Address`, `U256`, `B256` from `alloy-primitives`) | reviewed |
| `E-alloy-address` | `alloy-primitives` 1.7.3 (archive `d5e9dbd49258ac3a`, 2026-09-10), `src/bits/address.rs` (`1ff5e22e0825f5fd`) | [address.rs](../../../papers/alloy-primitives-1.7.3-bits-address.rs) | 45–89 (`pub struct Address<20>`, line 88) | reviewed |
| `E-revm-p256` | `revm-precompile` 43.0.3 (archive `aa80b8cef09bead8`, 2026-09-24), `src/secp256r1.rs` (`40de2b60de0db5d1`); module list and `Cargo.toml` dependencies read | [secp256r1.rs](../../../papers/revm-precompile-43.0.3-secp256r1.rs) | 1–40 (`P256VERIFY_ADDRESS = 256`, `P256VERIFY_BASE_GAS_FEE_OSAKA = 6900`); module list (`bls12_381`, `bn254`, `hash`, `modexp`, `identity`, `secp256k1`, `secp256r1`, `kzg_point_evaluation`, `blake2`) | reviewed for `0x0B` `P-256`; lead for the `BLS12-381` and `BN254` modules (not read) |
| `E-jmt-rs` | `jmt` 0.12.0 (`penumbra-zone/jmt`, Apache-2.0, archive `b37ade62ca224945`, 2025-10-28), `src/lib.rs` (`188afd29227fbffe`) | [lib.rs](../../../papers/jmt-0.12.0-lib.rs) | 14 ("logically is a 256-bit sparse Merkle tree"), 149, 172, 214, 233, 312–323 | reviewed |
| `E-aptos-core-licence` | `aptos-labs/aptos-core`: `LICENSE` on branch `main` (3,840 B, `78f84910abc6eb74`) and at tag `aptos-node-v1.30.0` (11,447 B, `a827c2644dc4463e`); `storage/jellyfish-merkle/src/lib.rs` on `main` (45,404 B, `93b95556d93558e1`) and at `aptos-node-v1.30.0` (45,020 B, `7fd766fbc26699ee`) | [main LICENSE](../../../papers/aptos-core-main-LICENSE), [v1.30.0 LICENSE](../../../papers/aptos-core-aptos-node-v1.30.0-LICENSE), [main JMT](../../../papers/aptos-core-main-jellyfish-merkle-lib.rs), [v1.30.0 JMT](../../../papers/aptos-core-aptos-node-v1.30.0-jellyfish-merkle-lib.rs) | main LICENSE 1–40; v1.30.0 LICENSE 1–3; main JMT 1–2; v1.30.0 JMT 1–3 | reviewed |
| `E-aptos-block-executor` | `aptos-core` branch `main`: `aptos-move/block-executor/src/lib.rs` (9,877 B, `fd9a669fc1c3b6be`), `src/task.rs` (9,967 B, `d3c5e2198731f0e4`); `Cargo.toml` (2,862 B, read, not captured) | [lib.rs](../../../papers/aptos-core-main-block-executor-lib.rs), [task.rs](../../../papers/aptos-core-main-block-executor-task.rs) | lib.rs 1–60; task.rs 68–130; `Cargo.toml` 7–52 (workspace dependencies on `aptos-*`, `move-*`, `mono-move-*` crates) | reviewed for structure and licence; the `aptos-node-v1.30.0` copy of the block executor was not fetched |
| `E-pevm` | `risechain/pevm` branch `main` `README.md` (9,121 B, `e7d2d4abb84f28fc`); crate `pevm` 0.1.0 (archive `5131ab4c0464ba6b`, 2024-05-28, the only version) | [README.md](../../../papers/risechain-pevm-main-README.md) | 5 ("work in progress ... not production ready"), 36–60 (legacy Block-STM design; new design replaces `revm`); crate archive holds only `Cargo.toml` and an empty `src/lib.rs` | reviewed |
| `E-ckb-mmr-rs` | `ckb-merkle-mountain-range` 0.6.1 (MIT, archive `327c468ff2702c0a`, 2025-03-11), `src/merge.rs` (`f1d719863e1b51f7`); `src/mmr.rs` lines 21–53 read | [merge.rs](../../../papers/ckb-merkle-mountain-range-0.6.1-merge.rs) | merge.rs 1–11 (generic `Merge` trait over `Item`) | reviewed |
| `E-rust-abci-bindings` | `tendermint-proto` 0.41.0 (Apache-2.0, archive `3552e80c009975e0`, 2026-10-26), `tower-abci` 0.19.1 (MIT, archive `1f20500d25342b86`, 2025-02-05), `tendermint-abci` 0.41.0 (archive `dbe73ca3edc86199`), `cometbft-proto` 0.1.0-alpha.2 (archive `b37df177a39e7400`, 2024-01-27, last release); files in the note below the table | [crypto.rs](../../../papers/tendermint-proto-0.41.0-v0_38-tendermint.crypto.rs), [abci.rs](../../../papers/tendermint-proto-0.41.0-v0_38-tendermint.abci.rs), [tower-abci lib.rs](../../../papers/tower-abci-0.19.1-lib.rs) | crypto.rs 60–80 (`Sum` = `Ed25519` or `Secp256k1`); abci.rs 196, 235, 786–791; tower-abci lib.rs 7–31 (`v034`, `v037`, `v038`); `tendermint-proto` `src/prost/` holds only `v0_34`, `v0_37`, `v0_38` | reviewed |
| `E-gossipsub-rs` | `libp2p-gossipsub` 0.50.1 (MIT, archive `6c28d7256540bd1a`, 2026-10-19), `src/protocol.rs` (`3d3796536850af98`) | [protocol.rs](../../../papers/libp2p-gossipsub-0.50.1-protocol.rs) | 50–64 (`/meshsub/1.3.0`, `1.2.0`, `1.1.0`, `1.0.0`) | reviewed |
| `E-libp2p-identity-rs` | `libp2p-identity` 0.3.1 (MIT, archive `4af6ad75465f6bf2`, 2026-10-27), `src/lib.rs` (`726aae92675c4516`); `Cargo.toml` features read | [lib.rs](../../../papers/libp2p-identity-0.3.1-lib.rs) | 125–130 (`KeyType` = `Ed25519`, `RSA`, `Secp256k1`, `Ecdsa`) | reviewed |
| `E-iroh-rs` | `iroh` 1.7.0 (MIT OR Apache-2.0, archive `1a77268a1eee8cc0`, 2026-12-10): `Cargo.toml` (`00ea2e81d700b3af`), `src/endpoint.rs` (`c82ebc8fba1d145a`); `iroh-base` 1.7.0 (archive `ab0fb09314c5b9f3`) `src/key.rs` (`9a810519e7c9dedf`) | [Cargo.toml](../../../papers/iroh-1.7.0-Cargo.toml), [endpoint.rs](../../../papers/iroh-1.7.0-endpoint.rs), [key.rs](../../../papers/iroh-base-1.7.0-key.rs) | Cargo.toml 66–104 (default feature `tls-ring-ml-kem`; `tls-aws-lc-rs` enables `rustls/prefer-post-quantum`); endpoint.rs 798–834 (`X25519MLKEM768` key exchange); key.rs 15, 30, 70, 107–108 (`EndpointId = PublicKey`, an `ed25519` key) | reviewed |
| `E-pkarr-rs` | `pkarr` 9.0.0 (MIT, archive `c5e60e8b1fb14176`, 2026-11-09), `README.md` (`65e311bbffd9ff28`) | [README.md](../../../papers/pkarr-9.0.0-README.md) | 1–5 ("Pkarr turns Ed25519 public keys into sovereign domain names") | reviewed |
| `E-openmls-0x0022` | `openmls` 0.10.0-rc.2 (MIT, archive `b14e060486439ab2`, 2026-12-08); `openmls_traits` 0.7.0-rc.2 (archive `065e969f6363bb9b`) `src/types.rs` (`748ce6ed6ed029ec`); `openmls_libcrux_crypto` 0.5.0-rc.2 (archive `5090ac548864891f`) `src/crypto.rs` (`159d049b866d6d0b`) and `Cargo.toml` features | [types.rs](../../../papers/openmls_traits-0.7.0-rc.2-types.rs), [crypto.rs](../../../papers/openmls_libcrux_crypto-0.5.0-rc.2-crypto.rs) | types.rs 569–572 (`MLS_256_MLKEM1024_AES256GCM_SHA384_MLDSA87 = 0x0022` behind feature `draft-ietf-mls-pq-ciphersuites`), 716 (`MlKem1024`, `HkdfSha384`, `Aes256Gcm`, `Sha2_384`, `MLDSA87`); crypto.rs 106–137 (supported suites), 126 | reviewed |
| `E-mls-rs-pq` | `mls-rs` 0.58.1 (archive `d2235537ab19411d`, 2026-12-10); `mls-rs-core` 0.27.0 (archive `e282079e5bd2fe95`) `src/crypto/cipher_suite.rs` (`a5cb4528c6ff7ee0`); `mls-rs-crypto-awslc` 0.28.1 (archive `bdbe81b94f3c3201`) `src/lib.rs` lines 150–160, 340–370 (read, not captured) | [cipher_suite.rs](../../../papers/mls-rs-core-0.27.0-cipher_suite.rs) | 73–75 (`ML_KEM_768 = 65002`, `ML_KEM_1024 = 65003`); awslc lib.rs 346 (`ML_KEM_1024` mapped to `P384_AES256`) | reviewed |
| `E-p3-keccak-air-rs` | `p3-keccak-air` 0.9.0-rc.2 (MIT OR Apache-2.0, archive `94a7df88a38fce5a`, 2026-10-16), `src/lib.rs` (`6d191cd4f8536a4a`) | [lib.rs](../../../papers/p3-keccak-air-0.9.0-rc.2-lib.rs) | 1–48 (`NUM_ROUNDS = 24`, `BITS_PER_LIMB = 16`, `RATE_BITS = 1088`) | reviewed |
| `E-rust-mldsa-mlkem` | RustCrypto `ml-dsa` 0.1.3 (archive `38e2882731920569`, 2026-12-09) and `ml-kem` 0.3.8 (archive `9925a4d0a6f32ee1`, 2026-12-12) `README.md` (`a5c191aba55d2dbe`, `c45d17e943d4b1b4`); Cryspen `libcrux-ml-dsa` 0.0.13 and `libcrux-ml-kem` 0.0.13 (archives `2b00332309ea847b`, `39c44bacc9330cc9`, 2026-12-09) `README.md` (`d236a227edd038fc`, `cec004b784586ee9`) | [ml-dsa](../../../papers/rustcrypto-ml-dsa-0.1.3-README.md), [ml-kem](../../../papers/rustcrypto-ml-kem-0.3.8-README.md), [libcrux-ml-dsa](../../../papers/libcrux-ml-dsa-0.0.13-README.md), [libcrux-ml-kem](../../../papers/libcrux-ml-kem-0.0.13-README.md) | ml-dsa 11–29 ("never been independently audited", line 29); ml-kem 11, 56–58; libcrux-ml-dsa 3–9 (variants 44, 65, 87; portable and AVX2 arithmetic formally verified with hax and F*); libcrux-ml-kem 3–20, 136, 184–187 | reviewed for scope and assurance claims; conformance to FIPS 203/204 not checked |
| `E-rust-qrllib` | `theQRL/rust-qrllib`, crate `qrllib` 0.1.7 (MIT, archive `620fbe4cf477546d`, 2026-10-20), `README.md` (`9564853df74cbdab`); `src/address.rs` lines 1–110 and `Cargo.toml` dependencies read | [README.md](../../../papers/rust-qrllib-0.1.7-README.md) | 7–20 ("a faithful port of go-qrllib"; `ML-DSA-87` FIPS 204, `ML-KEM-1024` FIPS 203), 33–60 (`ctx` argument, `from_bytes` rejecting wrong-length and weak keys) | reviewed |
| `E-cshake-rs` | RustCrypto `cshake` 0.2.1 (MIT OR Apache-2.0, archive `e6250a2d96a09edb`, 2026-05-15), `src/lib.rs` (`076d697d1b914161`); `sha3` 0.12.0 `src/lib.rs` read (fixed-output hashes only) | [lib.rs](../../../papers/rustcrypto-cshake-0.2.1-lib.rs) | 25–32 (`CShake256 = CShake<136>`), 53–67 (`new_with_function_name(function_name, customization)`), 96–104, 196 (`CShakeReader`, extendable output) | reviewed |
| `E-tiny-keccak-kmac` | `tiny-keccak` 2.0.2 (CC0-1.0, archive `2c9d3793400a45f9`, published 2020-04-01, last release), `src/kmac.rs` (`489805ef15caec95`) | [kmac.rs](../../../papers/tiny-keccak-2.0.2-kmac.rs) | 1–40 (`Kmac::v256(key, custom_string)`) | reviewed |
| `E-hyperion-build` | `theQRL/hyperion` at `52ac0409…` (the `BE91` commit): `README.md` (2,658 B, `33498eb60f4ac472`), `CMakeLists.txt` (5,189 B, `3826f5bc9037fb23`) | [README.md](../../../papers/hyperion-52ac0409-README.md), [CMakeLists.txt](../../../papers/hyperion-52ac0409-CMakeLists.txt) | README 74–77 (GPL-3.0); CMakeLists 24–28 (`PROJECT_VERSION "0.4.0"`, `LANGUAGES C CXX`) | reviewed |
| `E-hyperion-builtins` | `theQRL/hyperion` at `52ac0409…`: `libhyperion/analysis/GlobalContext.cpp` (6,895 B, `f8dcacfab0c1576e`), `libqrvmasm/Instruction.h` (14,788 B, `b989fb2b6ad47997`) | [GlobalContext.cpp](../../../papers/hyperion-52ac0409-libhyperion-analysis-GlobalContext.cpp), [Instruction.h](../../../papers/hyperion-52ac0409-libqrvmasm-Instruction.h) | GlobalContext.cpp 47–55, 79–89 (`keccak256` → `bytes32`, `keccak512` → `bytes64`, `sha256`, `shake256`); Instruction.h 65–66 (`KECCAK256 = 0x20`, `KECCAK512 = 0x21`), 109 (`MCOPY`), 175 (`PUSH64`), 245 | reviewed |
| `E-solar-rs` | `solar-compiler` 0.3.1 (`paradigmxyz/solar`, MIT OR Apache-2.0, archive `2e2a98b012dc9f70`, 2026-11-24), `README.md` (`7017d1b1ada4be3c`) | [README.md](../../../papers/solar-compiler-0.3.1-README.md) | 18–30 ("not yet feature complete ... do not use it in production"; "Compatibility with ... Solidity ... 0.8.*"), 56–64 (pipeline Solidity → AST → HIR → MIR → EVM IR → bytecode) | reviewed |
| `E-lazer-licence` | `lazer-crypto/lazer` branch `main`: `LICENSE` (1,052 B, `673927de3d620ffe`); `README.md` re-fetched, sha256 `163930617ff02cf5…`, equal to the existing capture `E-lazer-readme` of the `private-transactions` notebook | [LICENSE](../../../papers/lazer-main-LICENSE), [README.md](../../../papers/lazer-README.md) | LICENSE 1–3 (MIT, IBM); README 1–40 (C library; avx512; sagemath) | reviewed for language, platform and licence only |
| `E-malachite-rs` | `informalsystems-malachitebft-core-consensus` 0.5.0 (Apache-2.0, archive `39d51597b6b71f86`, 2025-08-01), `README.md` (`767bde6e3da7e1af`); `circlefin/malachite` branch `main` `README.md` read (19,122 B, not captured): "Flexible BFT Consensus Engine in Rust ... implementation of Tendermint" | [README.md](../../../papers/malachitebft-core-consensus-0.5.0-README.md) | 1–20 | lead (handed to `Q-pq-consensus-engine`) |

Notes to the table:

- `E-goqrl-vm-widths` files: `core/vm/common.go` (2,780 B, `4f4fdf2860b98e52`), `core/vm/stack.go` (2,110 B, `b1fe25659b4d2dde`), `common/types.go` (22,240 B, `6f574484a81c9045`), `core/vm/opcodes.go` (13,621 B, `b8d3bb3cca7b1f62`), `core/vm/instructions.go` (29,383 B, `26da3b2fedb50ada`), `crypto/crypto.go` (6,661 B, `e88948afa55c6585`), `go.mod` (5,850 B, `1f7e74ffc2e38c7d`), `common/uint512/uint512.go` (17,787 B, `cd89d58fd1b82c3e`).
- `E-rust-abci-bindings` files: `tendermint-proto` `src/prost/v0_38/tendermint.crypto.rs` (`f76852705d717df0`) and `src/prost/v0_38/tendermint.abci.rs` (`b43c55ed761fdf76`); `tower-abci` `src/lib.rs` (`28d3bd138fa17b34`) and its `Cargo.toml`, which depends on `tendermint` and `tendermint-proto` 0.40; `cometbft-proto` `src/prost/cometbft.abci.v1.rs` lines 634–639 and `cometbft.crypto.v1.rs` lines 17–28 (read, not captured; `v1` `ValidatorUpdate` still takes the closed key enum).

### Identified from the index only (lead; contents not examined)

Each is named with its latest non-yanked version, publication time and archive checksum prefix from `index.crates.io` on 2026-12-14.

- `E-index-hashes`: `sha2` 0.11.3 (2026-11-30, `820083d430c52864`), `shake` 0.1.0 (2026-05-15, `09057cb2149ad4cb`, RustCrypto `XOFs` per its `Cargo.toml`).
- `E-index-curves`: `p256` 0.14.0 (2026-07-03, `d2c9239b2dbc807a`), `p384` 0.14.0 (2026-07-06, `d17b851e6b3e378a`), `blst` 0.3.17 (2026-07-24, `c20659f9bbee16cb`), `bls12_381` 0.9.2 (2026-11-11, `eeb89aafc396dc9e`).
- `E-index-stark-verifiers`: `risc0-zkvm` 3.1.0 (2026-11-10, `e204f853cb4e4017`), `p3-uni-stark` 0.9.0-rc.2 (2026-10-16, `d6649beb0478effe`), `p3-fri` 0.9.0-rc.2, `p3-keccak` 0.9.0-rc.2 (`7b70bd62db2f6dd6`), `p3-merkle-tree` 0.9.0-rc.2.
- `E-index-other`: `h3o` 0.11.2 (2026-12-12, `c886d80afb9ff9dd`), `reed-solomon-simd` 3.1.0 (2025-10-14, `cffef0520d30fbd4`), `ruint` 1.21.1 (2026-10-23, `a0de3fa9b4dac39c`; `src/aliases.rs` line 58 defines `U512` as `Uint<512, 8>`, read), `evm` (SputnikVM) 1.2.0 (2026-11-27, `78a2c2d6ef8ff072`; 268 uses of `H160`/`U256` in `src`, counted).
- Absent from the index: `kmac`, `kmac256`, `block-stm`, `qrvm`; `aptos-jellyfish-merkle` has every version yanked. The crate named `zond` is an unrelated collections crate; the crate named `hyperion` is unrelated to `theQRL/hyperion`.

### Existing position read (adopted by concept `R01`)

- [blockchain-research-notebook.md](../../../blockchain-research-notebook.md): settled `BS16`, `BS19`–`BS24`, `BS27`, `BS30`, `BS35`, `BS40`–`BS44`, `S-construction-scope`; exclusions `BX13`, `BX16`; evidence `BE14`, `BE24`, `BE40`–`BE42`, `BE60`, `BE68`, `BE73`, `BE73b`, `BE74`, `BE76`, `BE78`, `BE79`, `BE89`–`BE92`, `BE96`–`BE98`; the research queue rows `Q-pq-consensus-engine`, `Q-rust-component-map`, `Q-node-operator-roles`.
- [blockchain-critical-path.md](../../../blockchain-critical-path.md): steps 1–15, "The Construction, Stated Once", "Open Obligations".
- [blockchain.md](../../../blockchain.md): "Execution Environment, Virtual Machine, Multi-VM Extensibility, and Native Precompiles" (lines 140–157).
- [cryptography-research-notebook.md](../../../../cryptography/cryptography-research-notebook.md) (external, read only): `S41`, `S43`, `S45` (lines 70–72), `LC01`–`LC09` (lines 394–402), `E89` (line 561).
- Captures of the `private-transactions` area reused: [cometbft-abci++_methods.md](../../../papers/cometbft-abci++_methods.md) lines 750–758 (`ValidatorUpdate` with `pub_key_type` and `pub_key_bytes`, `E-cometbft-abci-methods` there, `BE68` here); [draft-ietf-mls-pq-ciphersuites-latest.md](../../../papers/draft-ietf-mls-pq-ciphersuites-latest.md) lines 163, 168–181 (`0x0022` = KEM `0x0042`, KDF `0x0002`, AEAD `0x0002`, `SHA384`, `mldsa87`).

### Needed and not fetched

The run's instructions state that arXiv, IACR ePrint, IETF/RFC Editor and NIST are not reachable; no request was made to them. The GitHub API, `github.com`, the crates.io API and `docs.rs` refused this session (HTTP 403).

- **NIST FIPS 202, SP 800-185, FIPS 203 and FIPS 204, and their test vectors.** Needed to check that `cshake`, a `KMAC256` built on it, `tiny-keccak`'s `KMAC256`, and the `ML-DSA-87` and `ML-KEM-1024` crates compute the standardized functions. Nothing here checks conformance; each Rust path for a primitive is "exists, conformance unchecked".
- **Block-STM, arXiv 2203.06871 (`BE73`).** Needed only for the path that implements `Block-STM` from the paper rather than from source; the notebook reviewed it on 2026-12-06 and this run did not re-read it.
- **Commit identifiers for branch fetches** (`aptos-core` `main`, `risechain/pevm` `main`, `circlefin/malachite` `main`, `lazer-crypto/lazer` `main`). The captures stand by byte length and sha256 only.
- **The `aptos-core` revision at which the licence changed.** Only two points were read: Apache-2.0 at tag `aptos-node-v1.30.0`, and the Innovation-Enabling Source Code License on `main`. Tags `aptos-node-v1.31.0` to `v1.40.0` returned 404 under the names tried. Whether `BE76`'s commit `aec84748` predates the change is not established (the short SHA did not resolve on `raw.githubusercontent.com`).
- **Repository activity and maintenance signals** for every crate (commits, issues, maintainers). "Maintained" rests on publication times alone.
- **`go-qrl`'s state database and header types** beyond `common.HashLength = 32` and `opBlockhash`; the state trie behind `StateDB` was not examined.
- **The remainder of the `revm` workspace** (`revm-handler`, `revm-context`, `revm-database`, `revm-state`): its uses of `U256`, `Address` and `B256` were not counted.
- **Performance.** No crate was built or run; every cost below is source size or a count of type uses, never a measurement of speed.

## Readings of R-rust Used Here

`R-rust` reads "Implementation in Rust" (concept `C04`: "We'll be using Rust."). The critical path records that the owner has not said whether it covers the consensus engine under `ABCI 2.0` and the contract compiler. The two are independent, so four readings exist. This record answers under each and chooses none.

| Reading | Covers | Does not cover |
| --- | --- | --- |
| `N` | the node: `QRVM`, precompiles, state, execution, `ABCI 2.0` application, node services, Layer-2 networking, and the client-side cryptography the node and its wallets run | the consensus engine; the contract compiler |
| `N+E` | `N` and the consensus engine | the contract compiler |
| `N+T` | `N` and the contract toolchain (`Hyperion`) | the consensus engine |
| `All` | `N`, the engine and the toolchain | nothing |

## Component Map

Status codes, defined here: **R** a maintained Rust implementation exists and the construction uses it by integration and configuration; **R-mod** a Rust implementation exists and must be modified (forked or widened); **port** no Rust implementation exists and a non-Rust reference must be ported; **new** no implementation of the construction's form exists in any language examined, so it is written from the construction's specification. Every row is under reading `N` unless the row says otherwise.

| # | Component | Status | Rust source, version | Reference to port, and scope | Evidence |
| --- | --- | --- | --- | --- | --- |
| 1 | `QRVM` interpreter | port onto R-mod | base: `revm-interpreter` 43.0.2 (MIT) with `ruint` `U512` | `go-qrl` `core/vm` at `e45bdc6a` (Go, LGPL-3.0); scope in "QRVM Port Scope" | `E-goqrl-vm-widths`, `E-revm-widths`, `E-alloy-address` |
| 2 | `0x02` `sha256hash`, `0x0D` `sha512hash` | R | `sha2` 0.11.3 | wrapper only: 64-byte word return and `BS40`/`BS29` gas | `E-index-hashes` (lead) |
| 3 | `0x03` `ML-DSA-87`/`65` verify with `ctx` and weak-key rejection | R | `qrllib` 0.1.7 (`theQRL/rust-qrllib`, port of `go-qrllib`); `libcrux-ml-dsa` 0.0.13; `ml-dsa` 0.1.3 | wrapper; differential test against `go-qrl` `0x03` | `E-rust-qrllib`, `E-rust-mldsa-mlkem` |
| 4 | `0x06` `shake256hash` | R | `shake` 0.1.0 | wrapper only | `E-index-hashes` (lead) |
| 5 | `0x08` `kmac256` | R-mod | `cshake` 0.2.1 (compose `KMAC256`), or `tiny-keccak` 2.0.2 (2020, last release) | about one screen of new code: `KMAC256` as `cSHAKE256` with function name `"KMAC"`, `bytepad(encode_string(K))` and `right_encode(L)` | `E-cshake-rs`, `E-tiny-keccak-kmac` |
| 6 | `0x09` `ctMlwePopVerify`, `0x0A` `ctMlweDeliverVerify` | new | none found | the cryptography group's statement (`E77`, `E81`, `E84`, `S45`); `LaZer` (C, MIT, avx512) is a lead for an `LNP22`-family cross-check only | `E-lazer-licence` (lead) |
| 7 | `0x0B` `p256Verify`, `p384Verify` | R-mod | `revm-precompile` 43.0.3 `P256VERIFY` (6,900 gas after Osaka); `p384` 0.14.0 | re-address to `0x0B`, 64-byte word ABI, add `P-384` with the `EIP-7951` checks (`BS44`) | `E-revm-p256`, `E-index-curves` (lead for `p384`) |
| 8 | `0x0C` `pqStarkVerify` (V2+) | R-mod (lead) | `risc0-zkvm` 3.1.0; `p3-uni-stark` 0.9.0-rc.2 | whether either verifies over `cSHAKE256-512` is unchecked | `E-index-stark-verifiers` (lead) |
| 9 | `0x0E` `ctRandaoBeacon` | new | none | written from `BS31`; its input is the engine's `ExtendVote` output | `BS31` |
| 10 | `0x10`–`0x16` `BLS12-381`, `0x17`–`0x19` `BN254` | R-mod (lead) | `revm-precompile` 43.0.3 `bls12_381` (`blst`/`arkworks`), `bn254` | re-address; conjunctive-only gating (`BS29`) is new code; input encoding against 64-byte words unchecked | `E-revm-p256` (module list only) |
| 11 | `ML-KEM-1024` | R | `libcrux-ml-kem` 0.0.13; `ml-kem` 0.3.8; `qrllib` 0.1.7 | none | `E-rust-mldsa-mlkem`, `E-rust-qrllib` |
| 12 | `cSHAKE256-512` | R | `cshake` 0.2.1, `CShake256` read to 64 bytes | none | `E-cshake-rs` |
| 13 | `CT-JMT-512` | R-mod | `jmt` 0.12.0 (Apache-2.0) | widen every 32-byte digest and the 256-bit key path to 512 bits; `cSHAKE256-512` hasher | `E-jmt-rs`, `E-aptos-core-licence` |
| 14 | `MMR` | R | `ckb-merkle-mountain-range` 0.6.1 (MIT, released 2025-03-11) | none beyond a 64-byte `Item` and a `cSHAKE256-512` `Merge` | `E-ckb-mmr-rs` |
| 15 | `Block-STM` | port | none maintained and open-licensed found | `aptos-core` block executor at an Apache-2.0 revision (tag `aptos-node-v1.30.0`), decoupled from Move | `E-aptos-block-executor`, `E-aptos-core-licence`, `E-pevm` |
| 16 | `ABCI 2.0` application | R-mod | `tower-abci` 0.19.1 or `tendermint-abci` 0.41.0, with `tendermint-proto` 0.41.0 | regenerate protobuf bindings for the `CometBFT` version the engine speaks, so `ValidatorUpdate` can carry an `ML-DSA-87` key | `E-rust-abci-bindings`, `BE68` |
| 17 | `GossipSub v1.1` | R | `libp2p-gossipsub` 0.50.1 (`/meshsub/1.1.0` among 1.0–1.3) | none for the protocol; peer identity keys are classical (`Q-layer2-pq-identity`) | `E-gossipsub-rs`, `E-libp2p-identity-rs` |
| 18 | `Iroh`/`Pkarr` discovery | R | `iroh` 1.7.0, `iroh-base` 1.7.0, `pkarr` 9.0.0 | none for the function; `EndpointId` and `Pkarr` names are 32-byte `Ed25519` keys (`Q-layer2-pq-identity`) | `E-iroh-rs`, `E-pkarr-rs` |
| 19 | `MLS` `0x0022` | R (release candidate) | `openmls` 0.10.0-rc.2 + `openmls_libcrux_crypto` 0.5.0-rc.2, feature `draft-ietf-mls-pq-ciphersuites` | none; a final release is not yet published | `E-openmls-0x0022` |
| 20 | `Plonky3` `keccak-air` and the `C_geo` circuit | R + new | `p3-keccak-air` 0.9.0-rc.2 | the `C_geo` AIR (`cSHAKE256` prefix and padding over one 1,088-bit rate block, `H3Index` masking, `BS42`) is new circuit code on top of the permutation AIR | `E-p3-keccak-air-rs`, `BE97`, `BE98` |
| 21 | Contract compilation by `Hyperion` | outside `N` and `N+E`; port under `N+T` and `All` | none; `solar-compiler` 0.3.1 is a Rust Solidity compiler for 256-bit `EVM` | `hyperion` 0.4.0 at `52ac0409` (C++, GPL-3.0); see "Hyperion's Place" | `E-hyperion-build`, `E-hyperion-builtins`, `E-solar-rs` |
| 22 | Consensus engine | outside `N` and `N+T`; under `N+E` and `All` answered by `Q-pq-consensus-engine` | lead: `informalsystems-malachitebft-core-consensus` 0.5.0 | not examined here | `E-malachite-rs` (lead) |

Components of the construction outside the queue's list, recorded so the map is complete; none is examined beyond the index:

- Compact block relay (`BIP 152`, `BS24`) and erasure-coded witness chunks: engine side, handed to `Q-pq-consensus-engine`; `reed-solomon-simd` 3.1.0 is an index-only lead for the coding.
- `H3` cell arithmetic on clients (`BS18`, `BS42`): `h3o` 0.11.2, index-only lead.
- Node services the construction specifies and no library supplies: two-stage mempool ingress (`BS22`), three-dimensional metering (`BS22`), `ct_getProof` and `ct_getEvents` with receipt proofs (`BS23`, `BS30`), pruned, selective and archive tiers (`BS23`), and atomic WAL crash recovery (`BS34`). Each is **new** Rust code written from its settled entry; none has a reference to port.

## QRVM Port Scope

What a Rust `EVM` base must change to become the `QRVM` that `BE90` audits, read against `revm` 43 as the base. Every item marked Source cites the captured text; the change itself is a Deduction.

1. **Stack word.** Source: `go-qrl` holds the stack as `[]uint512.Int` (stack.go 17–36), a 512-bit type "with an API compatible with github.com/holiman/uint256.Int" stored as eight 64-bit limbs (uint512.go 1–27), and `WordBytes = 64` (common.go 27–30). `revm`'s stack is `Vec<U256>` (stack.rs 13–15), and its `StackTr` interface returns `&[U256]` (interpreter_types.rs 161–166), so the word type is fixed in the interface, not a parameter. Deduction: every arithmetic, comparison, bitwise, shift and signed instruction moves to `ruint`'s `Uint<512, 8>`; `revm-interpreter` alone holds 356 uses of `U256` in 7,950 lines of source (counted in the crate archive), and the signed helper (`i256.rs`) becomes a 512-bit one.
2. **Memory word.** Source: `go-qrl` `toWordSize` rounds to 64-byte words (common.go 71–76) and `MLOAD`/`MSTORE` move 64 bytes (instructions.go 514–526); `revm` `num_words` is `len.div_ceil(32)` (shared_memory.rs 556–561). Deduction: memory expansion, `MLOAD`, `MSTORE`, copy-cost word counts and `CopyGas = 3` per 64-byte word (`BS44`) change together.
3. **Address.** Source: `go-qrl` `AddressLength = 64` (types.go 36–40); `alloy-primitives` `Address` is a fixed 20-byte newtype (address.rs 88), which `revm-primitives` re-exports. Deduction: a 64-byte address type replaces `Address` across the interpreter's host interface (53 uses in `revm-interpreter`) and the rest of the `revm` workspace (not counted); `ADDRESS`, `CALLER`, `ORIGIN`, `BALANCE`, `EXTCODE*` and the `CALL` family push and pop full words (instructions.go 280–300).
4. **Address derivation.** Source: `CREATE2` takes a 64-byte salt and the `Keccak-512` init-code hash, and every address hash is `Keccak-512(addressDomain ‖ data…)` (crypto.go 80–104). Deduction: `CREATE` and `CREATE2` derivation are reimplemented, not widened.
5. **Opcode numbering.** Source: `PUSH33`–`PUSH64` occupy `0x80` upward, `DUP1` is `0xa0`, `SWAP1` `0xb0`, `LOG0` `0xc0` (opcodes.go 164, 200, 220, 240); `KECCAK512` is `0x21` (opcodes.go 69); `TSTORE` `0x5d` and `MCOPY` `0x5e` (opcodes.go 121–122). Deduction: the instruction table is renumbered from `EVM`'s (`DUP1` `0x80`, `SWAP1` `0x90`, `LOG0` `0xa0`), so `revm`'s opcode constants and jump table are replaced, not extended.
6. **Hash opcode.** Source: at `e45bdc6a` the only 512-bit hash opcode is `KECCAK512` (`0x21`; instructions.go 266–276), and `hyperion` at `52ac0409` exposes `keccak256`, `keccak512`, `sha256` and `shake256` builtins and no `cSHAKE` builtin (GlobalContext.cpp 47–55, 79–89; Instruction.h 65–66). `blockchain.md` (line 144) specifies a 64-byte `CSHAKE256_512` / `SHAKE256_512` opcode "replacing `go-qrl`'s legacy 32-byte `KECCAK256`", and `S41` requires `cSHAKE256-512` digests. Deduction: the `CSHAKE256_512` opcode is not in either reference at the audited revisions; the port adds it (opcode number and gas unassigned here), and `Hyperion` needs a matching builtin. Under readings `N` and `N+E` that builtin is a C++ change to `hyperion`.
7. **Storage.** Source: slot values are 64 bytes (`StorageValue64`, types.go 44–47, 364–370), `SLOAD`/`SSTORE`/`TLOAD`/`TSTORE` take the key from the full 64-byte word (instructions.go 547–563); `types.go` line 366 still describes slot keys as "32 bytes", which the code at 549 does not match. Deduction: in the port, slot keys and values are both 64 bytes, keyed into `CT-JMT-512` as `(shard_prefix ‖ principal_64B ‖ slot_64B)` (`BS23`); the comment's 32-byte key is not carried over.
8. **Log topics.** Source: `LogTopicLength = 64` (types.go 41–42, 215–232). Deduction: `LOG0`–`LOG4` and receipts carry 64-byte topics, matching `receipts_root_64B` (`BS30`).
9. **Block hash.** Source: `HashLength = 32` (types.go 37–38) and `BLOCKHASH` pushes `GetHash(n)`, a 32-byte `common.Hash` (instructions.go 460–475). Deduction: the width `BLOCKHASH` returns follows the engine's header hash, which `BS30` and `BS34` set at 64 bytes; that width is the engine's (handed to `Q-pq-consensus-engine`), and the port only follows it.
10. **Precompile table.** Source: `BS40`'s table; `revm-precompile` holds `Ethereum`'s set (module list in `E-revm-p256`). Deduction: the `revm` table is replaced by rows 2–10 of the map above, and `ecrecover`, `ripemd160`, `identity`, `modexp`, `blake2f`, `KZG` and `secp256k1` are absent from the native table (`BX16`, `BS40`).
11. **Gas schedule and limits.** Source: `BE90` (`params/protocol_params.go`), `BS44`, `S44`, `S45`, and `blockchain.md` line 142 (`MaxCodeSize ≥ 65,536 B`, `MaxInitCodeSize ≥ 131,072 B`, `txMaxSize ≥ 1.5 MiB`). Deduction: `revm`'s `Ethereum` hardfork schedule (`SpecId`) is replaced by one frozen `QRVM` schedule.
12. **State backend.** Deduction from `HashLength = 32`: the state commitment behind `go-qrl`'s `StateDB` is not `CT-JMT-512`; the port does not take it from `go-qrl`, and binds the interpreter's host interface to the `CT-JMT-512` store instead (row 13). Not examined further (see "Needed and not fetched").

Two bases were compared:

- **Fork `revm`.** Keeps `revm`'s interpreter architecture and test harness; changes items 1–12 through a type that is fixed in its public interfaces. Its licence is MIT.
- **Transliterate `go-qrl` `core/vm`.** `instructions.go` 908 lines, `jump_table.go` 1,204, `contracts.go` 574, `qrvm.go` 443, plus `common/uint512` (counted). Semantics follow the reference line for line. Source: the files carry the `go-ethereum` LGPL-3.0 header (instructions.go 1–15); Deduction: a transliteration is a derivative work under LGPL-3.0, which `R-open-implementation` admits.

Either base needs differential tests against `go-qrl` at a pinned commit for the instructions the construction keeps. Neither was built, so no performance claim is made.

## Hyperion's Place

- **Source:** `hyperion` 0.4.0 at `52ac0409` is a C and C++ project under GPL-3.0 (CMakeLists.txt 24–28; README 74–75). It emits `QRVM` instructions (`BE91`; Instruction.h 65–66, 109, 175).
- **Source:** `BS27` settles that native contracts "compile from source via `Hyperion`"; `BS35` records "zero in-validator builds" for build attestations.
- **Deduction:** `Hyperion` runs where contracts are authored and where builds are reproduced, never in the node: a validator, full node or archive node executes `QRVM` bytecode and never compiles. Genesis system contracts (`ValidatorRegistry`, `Locks`, `ContentRegistry`) enter the node as bytecode built before genesis. So `Hyperion` is **toolchain**, and the node build does not link it.
- **Under readings `N` and `N+E`:** `Hyperion` stays C++; the only change the construction asks of it is the `CSHAKE256_512` builtin (QRVM Port Scope item 6) and whatever the PQ standard library needs (`BS27`), made in C++.
- **Under readings `N+T` and `All`:** no Rust `Hyperion` exists. The nearest Rust source is `solar-compiler` 0.3.1, which compiles Solidity 0.8 to 256-bit `EVM` bytecode and states it is "not yet feature complete" and not for production (README 18–30, 56–64). A Rust path is either a new `QRVM` back end for `Solar` plus `Hyperion`'s language differences (64-byte `address`, `bytes64`, `keccak512`, `shake256`, `PUSH33`–`PUSH64`, the renumbered `DUP`/`SWAP`/`LOG`), or a port of `hyperion`'s C++ code generator. Either is a compiler project; neither is sized here.
- **Not proposed:** writing system contracts as native Rust modules instead of `Hyperion` contracts would change `BS27`'s settled path and is named only as the change it would be.

## Answer

Source facts, deductions and compositions are marked in the sections above; this section states the answer they support.

1. **Every component in the queue's list has a Rust path, but only some have a maintained Rust implementation used as is.** Under reading `N`:
   - **Rust, by integration:** `ML-DSA-87` and `ML-KEM-1024` (three crates each, one of them `theQRL`'s own port of `go-qrllib`), `cSHAKE256-512` (`cshake`), the `MMR`, `GossipSub v1.1`, `Iroh`/`Pkarr`, `MLS` `0x0022` (release candidate only), the `keccak-air` permutation AIR, and the precompiles `0x02`, `0x03`, `0x06`, `0x0D`.
   - **Rust, modified:** `CT-JMT-512` (widen `jmt` 0.12.0 from 32 to 64 bytes throughout), the `ABCI 2.0` application (regenerate bindings so validator keys are not limited to `Ed25519`/`Secp256k1`), `KMAC256` (compose on `cshake`), `0x0B` (re-address `revm`'s `P-256`, add `P-384`), `0x10`–`0x19` (re-address, add conjunctive gating; lead), `0x0C` (lead, V2+).
   - **Port from a non-Rust reference:** the `QRVM` (from `go-qrl`, Go, onto a forked `revm` or by transliteration; scope above) and `Block-STM` (from `aptos-core` at an Apache-2.0 revision, Rust but coupled to Move; no open-licensed, maintained, standalone Rust `Block-STM` exists).
   - **New code, no implementation in any language found:** `0x09` and `0x0A` (the ChainTorrent lattice verifiers), `0x0E`, the `C_geo` AIR, the `CSHAKE256_512` opcode, and the node services listed under the map.
2. **Components with no Rust path named:** none under reading `N`, if "new code" counts as a path. Under readings `N+T` and `All`, contract compilation has no Rust implementation and no Rust compiler targets `QRVM`; it is a compiler project. Under readings `N+E` and `All`, the engine is `Q-pq-consensus-engine`'s.
3. **`Hyperion` is toolchain, not node.** Reading `N` and `N+E` leave it in C++; `N+T` and `All` make it a port with no Rust base.
4. **Under every reading,** the `QRVM` port's scope is the twelve items above, two of which follow other questions: item 9 (block hash width) follows the engine, and item 6 (`CSHAKE256_512`) adds an opcode no reference has.
5. **Three findings constrain the sources the notebook names,** and are handed on: `aptos-core` code on branch `main` cannot be used to launch a chain (`E-aptos-core-licence`), so `BE73`/`BE76` implementations must come from an Apache-2.0 revision or from `jmt`; the Rust Layer-2 stack authenticates peers and endpoints with classical 32-byte keys (`E-libp2p-identity-rs`, `E-iroh-rs`, `E-pkarr-rs`), which `BS16`'s `endpoint_pubkey_64B` and concept `O01` do not obviously admit; the published Rust `ABCI` bindings cannot carry an `ML-DSA-87` validator key (`E-rust-abci-bindings`).
6. **`R-open-implementation`** is met by every path above: all Rust sources named are MIT, Apache-2.0, MIT-or-Apache-2.0 or CC0-1.0; a `go-qrl` transliteration is LGPL-3.0; `hyperion` is GPL-3.0. The one source that fails it, `aptos-core` on `main`, is excluded below.

Step 14 can move from **open** to **closed** for reading `N` once this record is integrated and `Q-layer2-pq-identity` is answered, because the remaining items are build work with a named source or specification. It stays open for `N+E` and `All` until `Q-pq-consensus-engine` answers, and for `N+T` and `All` the toolchain row is a compiler project that the owner's reading decides whether to take on.

## Proposed Entries

### Settled reasoning

| ID | Conclusion | Limit / reopening condition |
| --- | --- | --- |
| `S-rust-component-map` | Each component of the construction has a Rust path: integration of a maintained crate (`ML-DSA-87`, `ML-KEM-1024`, `cSHAKE256-512`, `MMR`, `GossipSub v1.1`, `Iroh`/`Pkarr`, `MLS` `0x0022`, `keccak-air`, `0x02`, `0x03`, `0x06`, `0x0D`); modification of a Rust crate (`CT-JMT-512`, the `ABCI 2.0` application, `KMAC256`, `0x0B`, `0x10`–`0x19`, `0x0C`); a port (`QRVM` from `go-qrl`, `Block-STM` from an Apache-2.0 `aptos-core` revision); or new code from the construction's own specification (`0x09`, `0x0A`, `0x0E`, `C_geo`, the `CSHAKE256_512` opcode, node services). | Derived from the evidence entries of this record (Q-rust-component-map, 2026-12-14). Covers reading `N` of `R-rust`; the engine is `Q-pq-consensus-engine`'s, and the compiler is `S-hyperion-is-toolchain`'s. Reopen if a named crate is yanked or relicensed, or if a component's form changes. |
| `S-qrvm-port-scope` | A Rust `QRVM` changes, against `revm` 43: the stack word to 512 bits; the memory word to 64 bytes; the address to 64 bytes; `CREATE`/`CREATE2` derivation to domain-prefixed `Keccak-512` with a 64-byte salt; the opcode numbering (`PUSH33`–`PUSH64`, `DUP`/`SWAP`/`LOG` moved); a new `CSHAKE256_512` opcode beside `KECCAK512`; 64-byte slot keys and values bound to `CT-JMT-512`; 64-byte log topics; a `BLOCKHASH` width set by the engine; `BS40`'s precompile table; one frozen gas schedule. | Derived from `E-goqrl-vm-widths`, `E-revm-widths`, `E-alloy-address`, `E-hyperion-builtins`, `BE90`, `BS23`, `BS30`, `BS40`, `BS44` (Q-rust-component-map). Reopen if the `go-qrl` reference commit changes or `BS40` changes. |
| `S-hyperion-is-toolchain` | `Hyperion` compiles contracts where they are authored and where builds are reproduced; nodes execute `QRVM` bytecode and never compile, and genesis system contracts enter as bytecode. `Hyperion` is in `R-rust`'s scope only if the owner reads `R-rust` to cover the toolchain. | Derived from `BS27`, `BS35`, `BE91`, `E-hyperion-build` (Q-rust-component-map). Reopen if any construction step compiles source inside a node. |

### Candidates

Each candidate's participants are named per lifecycle event: **build** (a developer or CI builds the node or tool), **genesis** (operators initialize the chain), **propose** (the round's proposer assembles a block), **validate** (validators run `ProcessProposal` and `FinalizeBlock`), **replay** (full and archive nodes re-execute), **serve** (nodes answer reads), and, for Layer 2 and the toolchain, the events named in the entry.

- **`C-rust-qrvm-port`**
  - Source: `go-qrl` `core/vm` at `e45bdc6a` (reference) and `revm-interpreter` 43.0.2, `revm-primitives` 43.0.0, `revm-precompile` 43.0.3, `ruint` 1.21.1 (base).
  - Mechanism: the `QRVM` Port Scope, on a forked `revm` (variant A) or by transliterating `go-qrl` (variant B).
  - Assumptions: `go-qrl` at `e45bdc6a` is the reference `R-qrvm-substrate` names; the `CSHAKE256_512` opcode number and gas are assigned by the construction (not yet); the engine fixes the header hash width.
  - Participants: build — developers maintain the fork and a differential test suite against `go-qrl`; genesis — operators load system-contract bytecode; propose, validate, replay — every node runs the same interpreter; serve — `eth_call`-style reads run it read-only.
  - Costs: variant A changes a type fixed in `revm`'s public interfaces (356 `U256` and 53 `Address` uses in the interpreter alone, the rest of the workspace uncounted); variant B is about 3,100 lines of Go plus `uint512` to transliterate and takes LGPL-3.0.
  - Cases examined: stack, memory, address, derivation, opcode numbering, hash opcodes, storage, logs, block hash, precompiles, gas.
  - Level: reviewed (source sizes and type uses counted; nothing built).
- **`C-ct-jmt-512-from-jmt`**
  - Source: `jmt` 0.12.0.
  - Mechanism: widen `RootHash`, `KeyHash`, `ValueHash`, `SimpleHasher::finalize`, the placeholder hash and the 256-bit nibble path to 512 bits, with a `cSHAKE256-512` hasher; keys are the `CT-JMT-512` tuple's 512-bit hash or the tuple itself as `BS23` settles.
  - Assumptions: `jmt`'s algorithms do not depend on the key width beyond the constants and types found (105 uses of 32-byte arrays in 11,218 lines, counted; not all checked).
  - Participants: validate and replay — every node updates the tree per block; serve — `ct_getProof` produces proofs; light clients verify them.
  - Costs: a maintained fork; proofs and nodes double in hash bytes.
  - Cases examined: `jmt` 0.12.0 types and hasher; `aptos-core` `main` (excluded, licence); `aptos-core` `aptos-node-v1.30.0` (Apache-2.0, `HashValue` from `aptos-crypto`, an alternative base not examined further).
  - Level: reviewed.
- **`C-block-stm-from-aptos-apache`**
  - Source: `aptos-core` `aptos-move/block-executor` at an Apache-2.0 revision (tag `aptos-node-v1.30.0` carries the Apache-2.0 licence; the block executor at that tag was not fetched).
  - Mechanism: the scheduler and multi-version map behind `ExecutorTask` and `TxnOutput` (task.rs 68–130, read on `main`), with `Key` a `CT-JMT-512` key and the `QRVM` as the executor.
  - Assumptions: the Apache-2.0 revision holds the same design (not checked); its Move and Aptos workspace dependencies can be cut.
  - Participants: validate and replay — each node executes a block's transactions in preset order with speculative parallelism; propose — the proposer may pre-execute.
  - Costs: extracting a crate from the `aptos-core` workspace and keeping it outside the `main` licence; or implementing from the `BE73` paper.
  - Cases examined: `aptos-core` `main` (excluded, licence); `pevm` (crate 0.1.0 is an empty placeholder; the repository says "not production ready" and its new design replaces `revm` and moves past Block-STM).
  - Level: lead for the Apache-2.0 block executor (not fetched); reviewed for the two cases excluded or set aside.
- **`C-rust-abci-bindings`**
  - Source: `tower-abci` 0.19.1 and `tendermint-proto` 0.41.0; the `CometBFT` `main` specification of `ValidatorUpdate` with `pub_key_type` and `pub_key_bytes` (captured methods lines 750–758).
  - Mechanism: an `ABCI 2.0` application server in Rust whose protobuf bindings are generated from the `CometBFT` `.proto` files of the engine version chosen, so `ValidatorUpdate` and `InitChain` can carry an `ML-DSA-87` key.
  - Assumptions: the engine accepts a key-type-agnostic `ValidatorUpdate` (`Q-pq-consensus-engine`).
  - Participants: genesis — `InitChain` sets the PoA set; propose — `PrepareProposal`; validate — `ProcessProposal`, `ExtendVote`, `VerifyVoteExtension`, `FinalizeBlock`, `Commit`; the engine calls, the application answers.
  - Costs: owning generated bindings; `tower-abci` trails `tendermint` by one minor version (0.40 against 0.41).
  - Cases examined: `tendermint-proto` 0.41.0 (`v0_34`, `v0_37`, `v0_38` only; key enum `Ed25519`/`Secp256k1`); `cometbft-proto` 0.1.0-alpha.2 (2024, `v1` still the closed enum).
  - Level: reviewed.
- **`C-pq-primitives-rust`**
  - Source: `qrllib` 0.1.7, `libcrux-ml-dsa` 0.0.13, `libcrux-ml-kem` 0.0.13, `ml-dsa` 0.1.3, `ml-kem` 0.3.8, `cshake` 0.2.1, `tiny-keccak` 2.0.2.
  - Mechanism: `0x03` and wallet signing on `qrllib` (same lineage as `go-qrl`'s `go-qrllib`) or `libcrux` (formally verified arithmetic); `ML-KEM-1024` likewise; `cSHAKE256-512` on `cshake`; `KMAC256` composed on `cshake` or taken from `tiny-keccak`.
  - Assumptions: each computes the standard (unchecked; NIST unreachable).
  - Participants: validate and replay — nodes verify; wallets and clients sign, encapsulate and derive.
  - Costs: RustCrypto's `ml-dsa` and `ml-kem` state they were never independently audited; `tiny-keccak` has had no release since 2020.
  - Cases examined: the seven crates named, and the absence of any `kmac` crate in the index.
  - Level: reviewed for scope and assurance statements; conformance unchecked.
- **`C-precompiles-rust`**
  - Source: `sha2` 0.11.3, `shake` 0.1.0, `revm-precompile` 43.0.3 (`P256VERIFY`, `bls12_381`, `bn254`), `p384` 0.14.0.
  - Mechanism: native precompiles `0x02`, `0x06`, `0x0B`, `0x0D`, `0x10`–`0x19` as thin wrappers returning 64-byte words at `BS40`'s addresses and gas.
  - Assumptions: the `EIP-2537` encodings sit in 64-byte words without change (unchecked).
  - Participants: validate and replay — every node; contract callers — `LC08` ingest verifiers and `Alternative D` verifiers.
  - Costs: wrapper code and gas calibration (`BS44`).
  - Cases examined: `revm`'s `P256VERIFY` at 6,900 gas matches `BS44`'s `EIP-7951` baseline; its address is `0x100`, not `0x0B`.
  - Level: reviewed for `0x0B` `P-256`; lead for the rest.
- **`C-lnp22-verifier-rust`**
  - Source: the cryptography group's `E77`, `E81`, `E84` and `S45` statements; `LaZer` (C, MIT) as a lead.
  - Mechanism: new Rust verifiers for `0x09` and `0x0A` written from the specification, cross-checked against an independent implementation where one exists.
  - Assumptions: the specification is complete enough to implement (not checked here; the cryptography group owns it).
  - Participants: buyers and sellers produce proofs off chain; validate and replay — nodes verify in the stateless proof pool (`BS23`).
  - Costs: the largest new cryptographic code in the node; no reference implementation in any language was found for the exact parameters (`p, q_2 ≡ 5 mod 8`, `S45`).
  - Cases examined: `LaZer` README (C, avx512, sagemath) and licence.
  - Level: lead.
- **`C-openmls-0x0022`**
  - Source: `openmls` 0.10.0-rc.2, `openmls_traits` 0.7.0-rc.2, `openmls_libcrux_crypto` 0.5.0-rc.2.
  - Mechanism: subgroup `MLS` trees on suite `0x0022` with the `draft-ietf-mls-pq-ciphersuites` feature; exporter secrets feed `AE1` (`BS21`, `BS42`).
  - Assumptions: a final release follows the release candidates; `ctx = ""` for `ML-DSA-87` inside `MLS` (unchecked).
  - Participants: circle members join, commit, export per epoch; relays carry ciphertexts only.
  - Costs: tracking a pre-release and a draft codepoint.
  - Cases examined: `openmls` (`0x0022` maps to `MlKem1024`, `HkdfSha384`, `Aes256Gcm`, `Sha2_384`, `MLDSA87`, matching the draft's table); `mls-rs` (excluded below).
  - Level: reviewed.
- **`C-c-geo-air-plonky3`**
  - Source: `p3-keccak-air` 0.9.0-rc.2; `BS42`, `BE97`, `BE98`.
  - Mechanism (composition): the permutation AIR plus new constraints for the `cSHAKE256` encoding of `"CT-GEO-CMT-V1"`, padding of the 86-byte input into one 1,088-bit rate block, and `H3Index` parent masking.
  - Assumptions: one rate block suffices (`BS42`); a 0.9 release is published.
  - Participants: clients prove; verifiers check through `0x0C` (V2+) or off chain.
  - Costs: new circuit code and its audit.
  - Cases examined: the crate's rate and limb constants.
  - Level: reviewed for the permutation AIR; the `C_geo` AIR is a composition.
- **`C-hyperion-toolchain`**
  - Source: `hyperion` 0.4.0 at `52ac0409`; `solar-compiler` 0.3.1.
  - Mechanism: under readings `N` and `N+E`, keep `Hyperion` in C++ and add the `CSHAKE256_512` builtin; under `N+T` and `All`, a Rust compiler (a `QRVM` back end for `Solar`, or a port of `hyperion`'s code generator).
  - Assumptions: the owner's reading of `R-rust`.
  - Participants: contract authors compile; deployers submit bytecode; auditors reproduce builds (`BS35`); nodes only execute.
  - Costs: under `N+T` and `All`, a compiler project with no Rust base for `QRVM`.
  - Cases examined: `hyperion` builtins and opcodes; `Solar`'s pipeline and status.
  - Level: reviewed.

### Exclusions

| ID | Exact failed instance | Requirement failed | Reopen only if |
| --- | --- | --- | --- |
| `X-aptos-main-code` | Taking `CT-JMT-512` or `Block-STM` code from `aptos-labs/aptos-core` branch `main` as fetched on 2026-12-14, under the Innovation-Enabling Source Code License, which forbids using the licensed work "for the purpose of creating, publishing, deploying, launching or offering any blockchain or protocols" outside personal, non-production, non-commercial environments until four years after upload (main LICENSE 1–40) | `R-open-implementation` | the code used is under Apache-2.0 (an earlier revision such as tag `aptos-node-v1.30.0`, or after its Change Date), or Aptos relicenses it |
| `X-jmt-unwidened` | `jmt` 0.12.0 used as `CT-JMT-512` without change: 32-byte root, key and value hashes and a 256-bit key path (lib.rs 14, 149, 172, 214, 233, 318) | `R-identity-width`, `X32` | a `jmt` release makes the digest width a parameter and is configured to 64 bytes |
| `X-revm-unwidened` | `revm` 43 used as the `QRVM` without change: 256-bit words, 20-byte addresses, 32-byte memory words (stack.rs 13–15; address.rs 88; shared_memory.rs 556–561) | `R-qrvm-substrate`, `R-identity-width` | never as is; the widened port is `C-rust-qrvm-port` |
| `X-mls-rs-0x0022` | `mls-rs` 0.58.1 with `mls-rs-core` 0.27.0 as the `0x0022` implementation: it defines no `0x0022`; its `ML_KEM_1024` suite is private codepoint 65003 and the `aws-lc` provider pairs it with `P-384` (cipher_suite.rs 73–75) | `R-phase-d-mls` | a `mls-rs` release registers `0x0022` |
| `X-abci-v038-validator-key` | `tendermint-proto` 0.41.0 `v0_38` `ValidatorUpdate` used unchanged for `ML-DSA-87` validators: its key is the closed enum `Ed25519` or `Secp256k1` (crypto.rs 60–80; abci.rs 786–791) | `R-gate2-consensus` | a release of the bindings carries `pub_key_type`/`pub_key_bytes` or an `ML-DSA-87` variant |

### Evidence

Every entry in the two source tables above, with the level stated there: `E-goqrl-vm-widths`, `E-revm-widths`, `E-alloy-address`, `E-revm-p256`, `E-jmt-rs`, `E-aptos-core-licence`, `E-aptos-block-executor`, `E-pevm`, `E-ckb-mmr-rs`, `E-rust-abci-bindings`, `E-gossipsub-rs`, `E-libp2p-identity-rs`, `E-iroh-rs`, `E-pkarr-rs`, `E-openmls-0x0022`, `E-mls-rs-pq`, `E-p3-keccak-air-rs`, `E-rust-mldsa-mlkem`, `E-rust-qrllib`, `E-cshake-rs`, `E-tiny-keccak-kmac`, `E-hyperion-build`, `E-hyperion-builtins`, `E-solar-rs`, `E-lazer-licence` (reviewed); `E-malachite-rs`, `E-index-hashes`, `E-index-curves`, `E-index-stark-verifiers`, `E-index-other` (lead).

### Queue questions proposed

| Question | Required output | Bridges |
| --- | --- | --- |
| `Q-layer2-pq-identity` | The Rust Layer-2 components authenticate with classical keys: `libp2p` peer identities are `Ed25519`, `RSA`, `Secp256k1` or `ECDSA` (`E-libp2p-identity-rs`); `Iroh`'s `EndpointId` is a 32-byte `Ed25519` key, with only key exchange hybrid `X25519MLKEM768` (`E-iroh-rs`); `Pkarr` names are `Ed25519` keys (`E-pkarr-rs`). Does the construction (`O01`, `R-identity-width`, `BS16`'s `endpoint_pubkey_64B`, `BS20`, `BS24`) require post-quantum authentication at each of these points? For each point that does, which bridge supplies it: `ML-DSA-87`-signed application records over classical transport, a forked identity type, or a post-quantum transport authentication, with what each participant holds and checks. | Step 11; the Layer-2 rows of step 14. |

### Handed to other questions

- **To `Q-pq-consensus-engine`:** (1) `E-rust-abci-bindings` and `X-abci-v038-validator-key`: no published Rust `ABCI` binding carries a key-type-agnostic `ValidatorUpdate`, so a Rust application pairs with whatever `.proto` version the engine speaks; (2) `go-qrl`'s 32-byte `HashLength` and `BLOCKHASH` (QRVM Port Scope item 9): the `QRVM` follows the engine's header hash width; (3) `E-malachite-rs`: a Rust Tendermint engine as a lead for readings `N+E` and `All`; (4) compact relay and erasure coding (`reed-solomon-simd` lead).
- **To the integrating run:** the `aptos-core` licence finding bears on the sources `BE73` and `BE76` name; their entries could note that implementation must come from an Apache-2.0 revision or from `jmt`.
- **To the owner queue (no halt; the critical path already holds this decision after `Q-pq-consensus-engine`):** whether `R-rust` covers the consensus engine and the contract compiler. Consequences per reading: `N` — the map above, with `Hyperion` in C++ and the engine outside; `N+E` — adds a Rust engine (from `Q-pq-consensus-engine`); `N+T` — adds a Rust `QRVM` compiler with no Rust base; `All` — both.
