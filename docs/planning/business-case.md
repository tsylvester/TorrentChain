# TorrentChain Business Case

Every element below names its source in parentheses. The sources are the concept record ([concept.md](concept.md), cited as "concept" with its identifiers), the specifications and notebooks the concept record adopts as known methods ([cryptography.md](../research/cryptography.md), [blockchain.md](../research/blockchain.md), [blockchain-research-notebook.md](../research/blockchain-research-notebook.md)), and the open `private-transactions` research area ([requirements](../research/private-transactions-requirements.md), [critical path](../research/private-transactions-critical-path.md)). No research area is concluded yet. Where no source supports an element, the element is stated as an open question (`OQ`), either for the owner or as an outcome that needs research; the open questions are collected under [Next Steps](#next-steps).

# Executive Summary

TorrentChain is a post-quantum block mesh with a native token, a forex translator for payments across any token, and a public registry of arbitrary transaction types, including encrypted private transactions and blocks (concept, Concept). It carries off-chain content references through the HashCard, supports likes, reacts, comments and content links through the HashCard, and presents UI/UX views of the mesh that are effectively identical to standard social media sites (concept, Concept). It is the post-quantum chain that its twin project, ChainTorrent, the content protocol, uses (concept, Concept).

The case for building it rests on the owner's problem statement (concept, Users and Problem):

- existing chains are not post-quantum secure, do not natively link to off-chain content swarms, and do not natively carry backlinks that enable social functionality;
- many chains restrict the tokens that can be transacted, pushing users to off-chain exchanges;
- social platforms bind content access to a platform identity, so the platform can censor, revoke, or overlay ads, and purchased content is not portable.

The outcomes sought are `O01`–`O08` (concept, Outcomes Sought): post-quantum security of every ledger, consensus, identity and encryption mechanism; native HashCard links and backlinks; any-token transactions through an on-chain forex translator; a public registry of arbitrary transaction types including encrypted private ones; platform-independent nodes and content; portable entitlements; and social-media-equivalent views.

Most of the method is already specified. The owner adopts `cryptography.md` and `blockchain.md` as the known methods for `O01`, `O02`, `O03`, `O06` and `O07` (concept, Outcomes Sought, method table), and `blockchain.md` records its fourteen research tracks (`BQ01`–`BQ14`) as closed at the architectural level, with only calibrations and one deferred cross-currency specification remaining (blockchain.md, Open Problems). Forex (`O04`) is a seam built later (concept `R03`, `C03`); encrypted private transactions and blocks (`O05`) are an open research area gated on `technical_approach`, held as a seam that no decision may preclude (concept `R02`, Research Areas). TorrentChain launches with no native token: payments settle in publisher-named external assets as the `blockchain.md` Era 1 specifies (concept `R04`).

What the sources do not supply is the market side of the case: market size, demand evidence, the beachhead user group, and how the project sustains itself while no native token exists. These are open questions `OQ01`–`OQ03` and `OQ09`, collected under [Next Steps](#next-steps).

# Market Opportunity

The sources name the markets TorrentChain addresses through its user groups and use cases; they give no size, growth, or revenue figure for any of them.

| Segment | What TorrentChain offers it | Source |
| --- | --- | --- |
| ChainTorrent, the twin content protocol | The post-quantum chain it runs on: a first, committed consumer of the ledger. | concept, Concept |
| Publishers | Secure publication of public content with a purchasable access entitlement, and of private content to a chosen set of contributors. | concept `UC01`, `UC02`, `US01`, `US02` |
| Downloaders | Preference-filtered content, seeding without an entitlement, and consumption after buying one. | concept `UC03`, `UC04`, `US03`–`US05` |
| Node operators | Following chosen sources, verifying and attesting blocks and events, and emitting blocks into the mesh. | concept `UC05`, `UC06`, `US06`–`US09` |
| Transactors | Buying and selling tokens, NFTs and entitlements, ownership certification of physical and digital assets, cross-token payment, trading strategies, and encrypted private ledger entries such as bank transactions or corporate financial records. | concept `UC07`, `US10`–`US14` |
| Observers | A feed, reactions, comments, reposts, links and optional publishing, experienced like TikTok, Instagram, LinkedIn, Reddit, Twitter, Bluesky and YouTube. | concept `UC08`, `US15`–`US17`; observers and publishers are one group (concept `P02`) |

The opportunity the owner names is structural rather than numeric: a chain that is post-quantum secure, links content swarms and social backlinks natively, accepts any token without an off-chain exchange, and lets users accumulate nodes and portable purchased content outside any platform (concept, Users and Problem; `O01`–`O08`).

- **`OQ01` (research).** Size and growth of each segment above: the post-quantum ledger market, decentralized social media, paid digital content access, and private financial-record distribution. No source holds market data.
- **`OQ02` (owner).** Which segment TorrentChain launches into first, beyond ChainTorrent as its twin consumer, and what scale of adoption the owner targets for the first release.

# User Problem Validation

The problem is stated by the owner, and each part of it is told through the owner's own use cases (concept, Users and Problem; Use Cases). The sources validate parts of it technically; none validates demand.

| Problem, in the owner's terms | Use cases | Validation in the sources |
| --- | --- | --- |
| Existing chains are not post-quantum secure. | `UC05`–`UC07` | Partly validated. The blockchain survey found that no surveyed post-quantum chain (`Intrana`, `QRL 2.0`, `QoreChain`, `Algorand`, `Sui`, `Quantus`, or the draft `EIP-8051`/`7932`) meets the requirements turnkey on mainnet (blockchain-research-notebook.md, Baseline constraints, `LC01`–`LC09` and `X27`). The seven surveyed classical Layer-1 chains authorize with classical signatures, for example Bitcoin over `secp256k1` (blockchain-research-notebook.md, `BC01`), and Monero's commitments and rings are rejected as not post-quantum (blockchain-research-notebook.md, `BC03`). |
| Chains do not natively link to off-chain content swarms or carry backlinks that enable social functionality. | `UC01`–`UC04`, `UC08` | Partly validated. The survey of AT Protocol/Bluesky, Farcaster, Nostr and Arweave `ANS-104` finds each solves part of the record and backlink problem, and the notebook combines them into one Layer-1 metareference envelope (`CT-METAREF-V1`) with `Hash-Card` anchors (blockchain-research-notebook.md, `BQ04a`, `BS15`). |
| Many chains restrict transactable tokens, forcing users onto off-chain exchanges. | `UC07` | Not validated by a source; stated by the owner. |
| Platforms bind content access to a platform identity, can censor or revoke it, overlay ads, and leave purchased content non-portable. | `UC02`, `UC04`, `UC08` | Stated by the owner and adopted as design intent: "the transient copy that evaporates when a subscription lapses is precisely the platform behavior this design exists to replace" (cryptography.md, Core Philosophy); Platform Independence and Intermediary Replaceability are normative invariants (cryptography.md, Distribution Invariants). No source measures the problem among users. |

- **`OQ03` (research).** Evidence that each user group experiences the problem and would move to TorrentChain to solve it: user interviews, usage data, or published studies. No source holds any.

# Competitive Analysis

The sources compare TorrentChain's design against existing systems at the architectural level. They hold no comparison of adoption, users, funding, or market share.

| Competitor group | Members named in the sources | Finding in the sources | Source |
| --- | --- | --- | --- |
| Post-quantum chains | `Intrana`, `QRL 2.0`, `QoreChain`, `Algorand`, `Sui`, `Quantus`, draft `EIP-8051`/`7932` | None meets the requirements turnkey on mainnet. `theQRL/go-qrl` (`QRVM`) is adopted as the reference VM and account substrate rather than competed with. | blockchain-research-notebook.md, Baseline constraints; blockchain.md, State Model (`S43`, `S45`) |
| Classical Layer-1 chains | Bitcoin, Ethereum, Monero, Solana, Sui, Cosmos/CometBFT, Polkadot | Surveyed for mechanisms to adopt or reject: `CometBFT` `ABCI 2.0` is adopted as the consensus engine, while Monero's mandatory opaque base-ledger state is rejected because it forecloses public stateful contracts. | blockchain-research-notebook.md, `BQ01`, `BC03`, `BC06`; blockchain.md, Two-Era Consensus |
| Decentralized social and record protocols | AT Protocol/Bluesky, Farcaster, Nostr, Arweave `ANS-104` | Each separates signed records from aggregation views or bundles records cheaply; TorrentChain combines their mechanisms into `CT-METAREF-V1` and `Hash-Card` records, with feeds and moderation in Layer-3 views. | blockchain-research-notebook.md, `BQ04a`, `BS15` |
| Centralized social platforms | TikTok, Instagram, LinkedIn, Reddit, Twitter, Bluesky, YouTube | The experience observers know and expect TorrentChain views to match (`O08`); the platform model is the one the owner's problem statement opposes. | concept `UC08`, `O08`, Users and Problem |
| Private-ledger systems | Hyperledger Fabric private data, GoQuorum private transactions, Monero | Captured as primary sources for the open `private-transactions` area; no finding is concluded. | docs/research/papers; private-transactions critical path, step 2 (`BX03`) |

- **`OQ04` (research).** The market position of the named competitors: users, activity, funding, and trajectory of the post-quantum chains and the decentralized social protocols, and whether any of them is moving toward native content swarms, social backlinks, or any-token payment.

# Differentiation & Value Proposition

| Differentiator | Value to users | Source |
| --- | --- | --- |
| Post-quantum native authority from genesis: transaction, validator and randomness signatures use only post-quantum primitives (`ML-DSA-87`), with no classical fallback; 64-byte identifiers and commitments. | Ledger, identity and encrypted content stay secure against a quantum adversary (`O01`). | blockchain.md, Consensus and Ordering Invariants (`LC01`), State and Execution Invariants (`LC04`, `S41`) |
| Native `Hash-Card` content anchors that are append-only, author-signed and unremovable, with magnet-sufficient swarm discovery and bulk bytes kept in the swarm. | Publishers link content swarms from the chain without on-chain bloat, and content cannot be unpublished out from under buyers (`O02`). | blockchain.md, ContentRegistry (`BS15`, `BS35`), Data Availability Invariants (`BS20`) |
| Native backlinks: one `CT-METAREF-V1` typed record carries comments, reactions, links and advisories, synced as Layer-2 `Merkle-CRDT` gossip and aggregated in Layer-3 views. | Social functionality without a platform, and social traffic kept off consensus (`O03`, `O08`). | blockchain.md, Social `Merkle-CRDT` Gossip (`BS11`, `BS15`); concept `C01` |
| Bearer entitlements with atomic, delivery-verified transfer; no party may revoke, deny or block use or transfer of a delivered entitlement; nothing but the holder's credential and a state view sits on the read path. | Purchased access is owned, transferable and portable across any UI/UX view, and cannot be censored or revoked by a platform (`O06`, `O07`). | cryptography.md, Economic and Architectural Invariants; blockchain.md, Bearer `Entitlement` (`LC02`, `X25`, `BS36`) |
| Payments in any publisher-named asset from launch, with no native token required in Era 1, and the forex translator kept as an independent seam. | Transactors pay and are paid in the asset the publisher names, without an exchange coupled to the core contracts (`O04`). | concept `R03`, `R04`, `C03`; blockchain.md, Economic Invariants (`BS28`) |
| Non-PoW, non-PoS, non-plutocratic consensus and governance: Era-1 federated validators across at least 21 independent operators, then Era-2 Proof-of-Life and seeder retention, with one-human-one-vote governance. | No capital-weighted capture of consensus or governance; seeding is rewarded in Era 2. | blockchain.md, Consensus and Ordering Invariants (`BS19`, `BS34`), Governance (`BS39`) |
| Frictionless access over DRM: no hardware enclaves, plaintext that runs in any software, and a protocol that "optimizes for frictionless distribution and access". | Legitimate access is easier than piracy, and users keep what they buy. | cryptography.md, Core Philosophy |
| A public registry open to arbitrary transaction types, with encrypted private transactions and blocks introducible later without disruption. | Transactors can later distribute private ledger entries only to entitled parties (`O05`, `UC07`). | concept `R02`, `O05`; private-transactions requirements `R01`–`R05` |

The value proposition, in the owner's words: TorrentChain "exists to resolve existing security and universality shortcomings with blockchains, while enabling arbitrary disintermediated distributed decentralized content publication, distribution, ownership, and access" (concept, Users and Problem).

# Risks & Mitigation

| ID | Risk | Mitigation in the sources | Source |
| --- | --- | --- | --- |
| K01 | Mainnet parameters cannot freeze until precompile, state-tree, quota and payment-channel costs are benchmarked (`Q15`); every "required but unresolved" calibration blocks the freeze. | Pre-mainnet readiness gates: cost and throughput harnesses, known-answer and property tests, fuzzing, formal verification, economic simulation, and independent audits before each phase. | blockchain.md, Statement Classes; Pre-Mainnet Verification gates 1–4; Open Problems 1 |
| K02 | The native token and Era-2 consensus wait on selecting the Proof-of-Life issuer set and calibrating the "Game of Life" macroeconomic parameters. | Era 1 runs with no native token and settles in external assets (concept `R04`); the validator-power adapter moves from Era 1 to Era 2 without replacing the consensus engine. | blockchain.md, Open Problems 2; Two-Era Consensus (`BS19`) |
| K03 | Era 1 needs at least 21 independent validator operators across jurisdictions, none controlling a third of halt power. No source names who they are or how they are recruited. | None stated; see `OQ05`. | blockchain.md, Consensus and Ordering Invariants (`BS34`) |
| K04 | Post-quantum settlement is heavy: credential envelopes of 52–94 KiB and delivery proofs of 170–582+ KiB per transfer, up to a 1.5 MiB transaction. | Witness segregation with proof pruning after `HARD` (75–85% disk savings), a two-stage mempool, compact block relay, and three-dimensional resource metering. | blockchain.md, Data Availability Invariants (`BS08`, `BS23`); Transaction Format (`BS22`); Compact Block Relay (`BS24`); 3D Vector Metering (`BS07`) |
| K05 | Entitlements are public records, so who holds what is publicly legible; private content needs a consumption-privacy answer before it ships, and none is chosen. This bears on private publishing (`UC01`, `US17`) and private ledger entries (`UC07`). | Held as a step of the `private-transactions` research area (`Q-metadata-exposure`); directions such as per-asset ephemeral principals and zero-knowledge entitlement proofs are named but not adopted. | cryptography.md, Core Philosophy and Dependency Graph Privacy; private-transactions critical path, step 3; blockchain.md, `BS36` |
| K06 | Encrypted private transactions and blocks (`O05`) have no construction yet; private blocks are unplaced, and hidden-value transfers have no construction. | Held as a seam no decision may preclude (concept `R02`), researched before `technical_approach`; private blocks may take any form that does not block consensus on chain state (private-transactions `R05`); hidden-value transfers are preferred but may be left out (concept `P04`). | concept `R02`, `P04`; private-transactions requirements and critical path |
| K07 | Publishers expecting DRM get none: a modified client can keep a sold credential, and piece-group keys are common to every holder and exportable. | A deliberate design commitment: per-interval credentials, credential destruction in the reference client, no credential for a non-holder, and the piece-group size as the lever on how much one leaked key unlocks. | cryptography.md, Modified Clients; Common Piece-Group Keys; Recipient-Bound Decryption Credentials |
| K08 | Canonical records are immutable and swarm content cannot be recalled, so unwanted or illegal content cannot be taken down; the legal obligations of gateway, indexer and default trust-set operators are unanswered. Private financial records and trading (`UC07`) raise further regulatory questions no source addresses. | Advisory backlinks evaluated against each user's trust set, and client refusal to fetch, seed or display; the legal questions are open (`OQ06`). | cryptography.md, Deprecation, Advisory Flags, and Content Governance; Unwanted and Illegal Content |
| K09 | Without seeder compensation, seeding is voluntary and swarm resilience decays toward what altruism sustains. | Market-paid seeder egress through `VoucherChannelEscrow` in both eras, and Era-2 `WindowPoSt` retention rewards with slashing. | cryptography.md, Seeder Compensation; blockchain.md, 3D Vector Metering, `VoucherChannelEscrow`, and Two-Era Tokenomics (`BS32`, `BS38`) |
| K10 | Any-token payment (`O04`) is not met at launch: a buyer without the publisher's named asset has no on-chain conversion until the forex translator is specified and built. | The forex translator is an independent deferred specification and a seam kept so it can be built later with minimal disruption; home-chain escrows are admitted in Era 1. | concept `R03`, `R04`, `C03`; blockchain.md, Economic Invariants (`BS28`) and Open Problems 4 |
| K11 | Social-media-equivalent views (`O08`) place requirements on the chain and network layers that are not yet stated. | The three-layer firewall keeps feeds and views in Layer 3 and social records in Layer-2 gossip. | concept `O08`, `C01`; blockchain.md, Three-Layer Architectural Firewall |
| K12 | Private social circles and subgroup geo-tags depend on a post-quantum `MLS` cipher suite still being standardized. | Tracked as an open problem for the network layer. | blockchain.md, Open Problems 3 |
| K13 | The adopted specification is written for ChainTorrent: it includes a classical Stage 1 on `Base` before the post-quantum chain, and cites ChainTorrent's MVP documents, which the owner excludes from this project. The boundary between TorrentChain and ChainTorrent is not stated. | None stated; see `OQ07`. | blockchain.md, Overview and Core Philosophy (Two-Stage Pragmatism); concept `P01` |
| K14 | Node operators emitting their own blocks into a mesh (`UC05`, `UC06`) is not mapped onto the BFT anchor ledger and Layer-2 mesh the owner describes. | None stated; see `OQ08`. | concept `UC05`, `UC06`, `C02` |

# SWOT

## Strengths

- The method for most outcomes is already specified and adopted: `O01`, `O02`, `O03`, `O06` and `O07` are known (concept, Outcomes Sought), and the blockchain research tracks `BQ01`–`BQ14` are closed at the architectural level (blockchain.md, Open Problems).
- Post-quantum authority from genesis with no classical fallback, where no surveyed post-quantum chain meets the requirements turnkey (blockchain.md, `LC01`; blockchain-research-notebook.md, Baseline constraints).
- Native content anchors and backlinks in one record design that unifies comments, reactions, links and advisories (blockchain.md, `BS15`).
- Owned, transferable, portable entitlements with no party on the read path (cryptography.md, Economic and Architectural Invariants).
- A committed first consumer in ChainTorrent (concept, Concept).
- Strict layering of chain, network and UI, which keeps social traffic and UI churn out of consensus (concept `C01`; blockchain.md, Three-Layer Architectural Firewall).
- Launch needs no native token, so the chain can operate before tokenomics are calibrated (concept `R04`; blockchain.md, Era 1).

## Weaknesses

- Heavy post-quantum settlement payloads and signatures raise bandwidth and storage cost per transfer (blockchain.md, Units; `BS03`, `BS23`).
- Unresolved calibrations block the mainnet parameter freeze (blockchain.md, Statement Classes; Open Problems 1).
- Any-token payment and encrypted private transactions, both named in the concept, are not in the first build: forex is a seam and private transactions are researched as a seam (concept `R02`, `R03`).
- No DRM guarantee against modified clients, and exportable piece-group keys (cryptography.md, Modified Clients; Common Piece-Group Keys).
- Public entitlement records expose consumption, and no consumption-privacy answer is chosen (cryptography.md, Dependency Graph Privacy).
- Era 1 depends on a federated validator set whose operators are not yet identified (blockchain.md, `BS34`).
- The adopted specification is written for ChainTorrent, and the boundary between the two projects is unstated (concept `P01`; blockchain.md, Overview).

## Opportunities

- Paid content with portable entitlements for publishers and downloaders who today depend on platforms (concept `UC02`, `UC04`, `O07`).
- Encrypted private ledger entries for bank transactions or corporate financial records once the private-transactions seam is filled (concept `UC07`, `O05`).
- Cross-token payment once the forex translator is built on its seam (concept `O04`, `R03`).
- Era-2 Proof-of-Life consensus and native token issuance tied to human existence and seeder retention (blockchain.md, Era 2).
- Later extensions the specification already provides seams for: multi-VM and zkVM execution, horizontal sharding, and rolling `StreamChannel` roots for live broadcasts (blockchain.md, `BS11`, `BS27`, `BS35`).
- The size of each opportunity is unknown (`OQ01`).

## Threats

- Competing post-quantum chains or social protocols adding the features TorrentChain differentiates on; their trajectory is not researched (`OQ04`).
- Legal and regulatory exposure from immutable content, unanswered operator obligations, and private financial records (cryptography.md, Unwanted and Illegal Content; `OQ06`).
- Swarm decay if seeding is not compensated enough (cryptography.md, Seeder Compensation).
- Delay of Era 2 if the Proof-of-Life issuer set or macroeconomic calibration stalls (blockchain.md, Open Problems 2).
- Dependence on post-quantum `MLS` standardization for private social circles (blockchain.md, Open Problems 3).
- Observers may not adopt unless views are effectively identical to the platforms they use (concept `UC08`, `O08`); no source measures this.

# Next Steps

1. Continue the chain: `feature_spec`, `success_metrics`, then `technical_approach` (the chain, [planning-documents](../agents/standards/planning/planning-documents/chain.md)). `technical_approach` waits on the `private-transactions` research area, whose first obligation is the list of seam conditions it must hold open (`Q-seam-conditions`) (concept, Research Areas; private-transactions critical path).
2. Answer the owner questions below, so later documents can state the launch market, the project boundary and the operating model.
3. Open or assign the research outcomes below, so the business case's market claims can be supported before the critique (`business_case_critique`).
4. Carry the pre-mainnet readiness gates of `blockchain.md` into planning as required work before any mainnet phase (blockchain.md, Pre-Mainnet Verification).

## Open Questions

| ID | Kind | Question | Raised in |
| --- | --- | --- | --- |
| `OQ01` | Research outcome | Size and growth of each market segment: post-quantum ledgers, decentralized social media, paid digital content access, and private financial-record distribution. | Market Opportunity |
| `OQ02` | Owner | Which segment TorrentChain launches into first, beyond ChainTorrent, and what scale of adoption the first release targets. | Market Opportunity |
| `OQ03` | Research outcome | Evidence that each user group has the problem and would move to TorrentChain to solve it. | User Problem Validation |
| `OQ04` | Research outcome | Market position and trajectory of the named post-quantum chains and decentralized social protocols. | Competitive Analysis |
| `OQ05` | Owner | Who the Era-1 validator operators are (at least 21, independent, across jurisdictions), and how they are recruited and sustained with no native token. | Risks `K03` |
| `OQ06` | Research outcome | The legal and regulatory obligations of gateway, indexer and default trust-set operators for immutable content, and of private financial-record distribution, trading and cross-token payment. | Risks `K08` |
| `OQ07` | Owner | Is TorrentChain the post-quantum chain (`Chain_PQ`) of `blockchain.md`, and does its scope include the classical Stage 1 on `Base` and the `B_freeze` migration, or do those belong to ChainTorrent? | Risks `K13` |
| `OQ08` | Owner | Where do the blocks node operators emit into the mesh (`UC05`, `UC06`) sit relative to the BFT anchor ledger and the Layer-2 mesh (`C02`)? | Risks `K14` |
| `OQ09` | Owner | How the project sustains development and operation while no native token exists: who pays for the Era-1 free path, and whether the project takes any fee or revenue. | Executive Summary |
| `OQ10` | Owner | Is the Era-2 native token, which the concept names ("supports its native token"), within this planning line, or a later one after the Era-1 launch the owner chose? | Executive Summary; concept, Concept and `R04` |

# References

- [concept.md](concept.md), the concept record.
- [cryptography.md](../research/cryptography.md), adopted by the owner as a known method (concept `R01`, References).
- [blockchain.md](../research/blockchain.md) and [blockchain-research-notebook.md](../research/blockchain-research-notebook.md), adopted by the owner as known methods (concept `R01`, References).
- [private-transactions-requirements.md](../research/private-transactions-requirements.md) and [private-transactions-critical-path.md](../research/private-transactions-critical-path.md), the open research area gated on `technical_approach`.

# Additional Content

None.
