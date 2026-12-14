# TorrentChain

## Concept

TorrentChain is a post quantum block mesh that supports its native token, uses a forex translator to support payments across any token, and maintains a public registry of arbitrary transaction types, including encrypted private transactions and blocks. TorrentChain provides off-chain content refs using the HashCard method that ChainTorrent uses, supports typical social media functionality (likes, reacts, comments, content links) through the HashCard, and enables UI/UX layer views of the block mesh that are effectively identical to standard social media sites.

TorrentChain is the PQ chain (mesh, actually) that its twin project, ChainTorrent, the content protocol, uses.

## Users and Problem

The user groups are:

- publishers;
- downloaders;
- node operators;
- transactors buying and selling tokens, nfts, and content access entitlements;
- observers who are consuming the block mesh node content through a UI/UX view and may or may not contribute in and of themselves.

The problem, in the owner's words:

> Existing chains are not post-quantum secure, they do not natively support a HashCard link to off-chain content swarms, and they do not natively support backlinks to node object refs that enable social media functionality. Many of them restrict the types of tokens that can be transacted, forcing users to move to an off-chain exchange to use a different token or convert between currencies and tokens.
>
> Social platforms are, definitionally, platforms, where the content access is tied to an identity that is bound to a platform. The platform provider can censor content or restrict a user's access. The user cannot access the platform content without going through the platform. TorrentChain is a public protocol that enables users to build and accumulate nodes independent of any platform intermediary. Even if a user pays to access a platform, then pays for content on that platform, the content is not portable, it can be taken away from them at the platform's whim, and the platform can overlay or impose ads and other elements into the content that the user has no control over and gains no benefit from.
>
> In essence, TorrentChain exists to resolve existing security and universality shortcomings with blockchains, while enabling arbitrary disintermediated distributed decentralized content publication, distribution, ownership, and access.

## Use Cases

In the owner's words:

- **UC01 (publisher, private).** "I am a publisher. I want to publish content securely to TorrentChain. I want to publish private content that a select number of contributors can interact with."
- **UC02 (publisher, public).** "I am a publisher. I want to publish content securely to TorrentChain. I want to publish public content that anyone can purchase an access entitlement to."
- **UC03 (downloader, seeding).** "I am a downloader. I want to use my UI/UX view of the TorrentChain system to filter node content against my preferences, and download that content to seed without buying an access entitlement."
- **UC04 (downloader, consuming).** "I am a downloader. I want to use my UI/UX view of the TorrentChain system to filter node content against my preferences, and download that content to consume, after buying an access entitlement."
- **UC05 (node operator, block linking).** "I am a node operator. I want to listen to the gossip and publication networks for sources I've chosen, whether specific identities or abstract types, obtain their new blocks, verify those blocks, and include links to those verified blocks in my own blocks."
- **UC06 (node operator, event attestation).** "I am a node operator. I want to listen to the gossip and publication networks for sources I've chosen, whether specific identities or abstract types, collect their gossip, transactions, and other registry events, verify those events, sign the verified events to prove I've verified them, and emit new blocks into the mesh for others to collect."
- **UC07 (transactor).** "I am a transactor. I want to buy and sell assets on TorrentChain. These assets may include tokens, NFTs that represent physical ownership certification and digital asset entitlements, translating between tokens and currencies using the forex exchange, running trading strategies through my trading UI/UX, encrypting private ledger entries where applicable, for example bank transactions or corporate financial records, so that they can be securely distributed between parties with the access entitlement to view them, and other typical buy-and-sell activities that produce ledger and registry events."
- **UC08 (observer).** "I am an observer. I love scrolling TikTok, Instagram, LinkedIn, Reddit, Twitter, Bluesky, Youtube, and other social media sites. I love reading people's comments, following links to other media, reacting to content, responding to comments, creating my own comments. I sometimes publish my own content, sometimes content I made myself, sometimes public for any viewer, sometimes private only to a chosen group. Sometimes I repost other people's comments, and sometimes I link to other people's content, but mostly I spend a consume the content others have published to TorrentChain."

## User Stories

| ID | User story | Use case |
| --- | --- | --- |
| US01 | As a publisher, I publish private content to a chosen set of contributors, so that only they can view and interact with it. | UC01 |
| US02 | As a publisher, I publish public content with a purchasable access entitlement, so that anyone can buy access and I get paid. | UC02 |
| US03 | As a downloader, I filter node content against my preferences in my UI/UX view, so that I see only what I care about. | UC03, UC04 |
| US04 | As a downloader, I download and seed content without an entitlement, so that I help distribute it without being able to read it. | UC03 |
| US05 | As a downloader, I buy an access entitlement and download content, so that I can consume it. | UC04 |
| US06 | As a node operator, I choose sources to follow by specific identity or abstract type, so that I collect only the gossip and blocks I want. | UC05, UC06 |
| US07 | As a node operator, I verify other nodes' new blocks and link them from my own blocks, so that the mesh builds a web of verified history. | UC05 |
| US08 | As a node operator, I verify gossip, transactions and registry events and sign them, so that others can see I attested to them. | UC06 |
| US09 | As a node operator, I emit new blocks into the mesh, so that others can collect them. | UC06 |
| US10 | As a transactor, I buy and sell tokens, NFTs and entitlements, so that I can trade assets on TorrentChain. | UC07 |
| US11 | As a transactor, I hold NFTs that certify ownership of physical or digital assets, so that ownership is provable. | UC07 |
| US12 | As a transactor, I translate between tokens and currencies through the forex exchange, so that I can pay or be paid in any token. | UC07 |
| US13 | As a transactor, I run trading strategies through my trading UI/UX, so that I can trade automatically. | UC07 |
| US14 | As a transactor, I encrypt private ledger entries such as bank transactions or corporate records, so that only entitled parties can read them. | UC07 |
| US15 | As an observer, I scroll content in a feed like standard social media, so that TorrentChain feels like the sites I already use. | UC08 |
| US16 | As an observer, I react, comment, reply to comments, repost comments and link to others' content, so that I can take part in the conversation. | UC08 |
| US17 | As an observer, I publish my own content, public or private to a chosen group, if and when I choose, so that any observer can be a publisher. | UC08, UC01, UC02 |

## Outcomes Sought

Confirmed by the owner ("Yes that is accurate."):

- **O01.** Every ledger, consensus, identity and encryption mechanism is post-quantum secure.
- **O02.** Blocks natively carry HashCard links to off-chain content swarms.
- **O03.** Blocks natively carry backlinks to node object refs, enabling likes, reacts, comments and links.
- **O04.** Any token can be transacted, and the forex translator converts between tokens and currencies on-chain, with no off-chain exchange.
- **O05.** A public registry accepts arbitrary transaction types, including encrypted private transactions and blocks.
- **O06.** Users build and accumulate their own nodes and content independent of any platform, so access can't be censored, revoked or overlaid with ads.
- **O07.** Purchased content access is portable: an entitlement works through any UI/UX view.
- **O08.** UI/UX views of the mesh are effectively identical to standard social media sites.

Method: the owner states "you are encouraged to review the blockchain and crypto notebooks, you'll find that the relevant technical questions are well researched." Per-outcome methods:

| Outcome | Method | Owner's statement or pointer |
| --- | --- | --- |
| O01 | Known: `cryptography.md` and `blockchain.md` invariants | Not objected to when put as known. |
| O02 | Known: `blockchain.md` "Canonical Append-Only `Hash-Card` State Schema" (`ContentRegistry`, `BS15`, `BS35`) | "HashCard: See line 167 in blockchain.md that describes Hash-Card State Schema. This may answer your question." |
| O03 | Known: `BS11`, `BS15`, `CT-METAREF-V1`, `Merkle-CRDT` social gossip | Not objected to when put as known. |
| O04 | Seam, built later | "Forex is a seam we need to maintain so that it can be built later with minimal disruption." |
| O05 | Registry known; encrypted private transactions and blocks are a research area | "Encrypted private transactions and blocks should probably be a research area, but we should evaluate whether this is a blocker to the planning line, or a seam that we maintain for future implementation." |
| O06, O07 | Known: bearer `Entitlement` and `Locks` (`T1`–`T4`) | Not objected to when put as known. |
| O08 | UI layer, placing requirements on earlier layers | "Social experience is UI-level, but places requirements into earlier layers that must be understood and respected." |

## Requirements

| ID | Requirement | Owner's statement |
| --- | --- | --- |
| R01 | The requirements of `cryptography.md` and `blockchain.md` | "None beyond specs." |
| R02 | Private transactions and blocks can be introduced later without disruption | "we make no planning or implementation decisions that preclude it." |
| R03 | Forex can be built later with minimal disruption | "Forex is a seam we need to maintain so that it can be built later with minimal disruption." |
| R04 | Transaction forms at launch, which implies a token | "We'll need transaction forms at launch, which implies a token. At the moment it seems our options are: 1) Explicit support for an off-chain token source, 2) a forex primitive, even if not fully built, to access at least one token kind, 3) the chain token delivered alongside the chain, or 4) a fiat on ramp (which still implies the chain token as a necessity to complete a transaction event)." Owner's choice (2026-12-14): option 1, "Off-chain token source (spec Era 1)": launch with no native token; payments settle in publisher-named external assets as `blockchain.md` Era 1 specifies, with forex kept as a seam. |

## Constraints

- **C01 (layers).** "We have to keep a clear distinction between chain, network, and UI. Social experience is UI-level, but places requirements into earlier layers that must be understood and respected."
- **C02 (ledger and mesh).** The owner, on `blockchain.md`: "the document describes the scarcity & anchor ledger as a BFT and holds the mesh features for swarm, gossip, and local indexer."
- **C03 (forex seam).** "Forex is a seam we need to maintain so that it can be built later with minimal disruption."

- **C06 (Chain_PQ).** "TorrentChain is an embodiment of Chain_PQ in blockchain.md. Chain_PQ was written to derive the requirements for a PQ blockchain adapter for ChainTorrent. We are now taking that exercise and seeing if we can describe an implementation path for the idealized embodiment."
- **C07 (node operators).** "Node operators are doing multiple things: Collecting gossip blocks to redistribute to its listeners in L2, collecting L1 transactions and registrations to include in L1 block candidates they emit, and collecting existing L1 blocks."
- **C04 (language).** "We'll be using Rust."
- **C05 (no further constraints).** Requirements and constraints: "None beyond specs."

## Preferences, Concessions and Non-Goals

| ID | Topic | Disposition | Owner's statement |
| --- | --- | --- | --- |
| P01 | ChainTorrent's MVP Scope and MVP Application Requirements | Out of this project's sources | "I ... left out MVP Scope and MVP App Reqs because those describe the twin project, ChainTorrent, which is the content protocol, whereas this project describes TorrentChain, which is the PQ chain (mesh, actually) that ChainTorrent uses." |
| P02 | Observer and publisher | No distinction | "I don't really mean to distinguish between publisher and observer where an observer's publications are distinguished from a publishers, just to say that any observer can be a publisher if and when they choose. So there's no difference between an observer and a publisher, and there's no "full" or "not full" publisher." |
| P03 | Further preferences, concessions and non-goals | None | Asked whether anything else is ruled out: "Nothing else." |
| P04 | Hidden-value private transfers | Preferred, not required | "Preferentially, yes. As an obligation or requirement, no. We can add this as a desired condition that can be left out if we are otherwise unable to reach the objective." |
| P05 | Native token | Separate planning line | "Native token is a separate planning line." |

## Research Areas

| Group | Area | Outcome without a known method | Gated document |
| --- | --- | --- | --- |
| `blockchain` | `private-transactions` | O05: encrypted private transactions and blocks; first evaluate "whether this is a blocker to the planning line, or a seam that we maintain for future implementation" | `technical_approach` (owner: "When I say it's a seam, I just mean we leave that space open for introduction of private transactions and blocks later, so we make no planning or implementation decisions that preclude it. We should probably add it to the research open questions, the sooner we look into it the sooner we have an answer.") |
| `blockchain` | `blockchain` | The implementation path for `Chain_PQ` as TorrentChain, keeping `blockchain.md` current with its notebook (C06) | `technical_approach` (owner: "Yes, presumably."; requirements confirmed: "Otherwise, accepted.") |

## External Research Groups

| Group | Owner | Owner's statement |
| --- | --- | --- |
| `cryptography` | ChainTorrent | "don't mess with cryptography.md, that's not our file, that's ChainTorrent's file." |

## Answers to Document Questions

| Document | Question | Owner's answer |
| --- | --- | --- |
| `business_case` | OQ07: Is TorrentChain the `Chain_PQ` of `blockchain.md`? | "TorrentChain is an embodiment of Chain_PQ in blockchain.md." (see C06) |
| `business_case` | OQ08: Where do node operators' blocks sit? | See C07. |
| `business_case` | OQ10: Is the Era-2 native token in this planning line? | "Native token is a separate planning line." |
| `business_case` | OQ05: Who are the Era-1 validator operators? | "Open question." |
| `business_case` | OQ09: How is development and operation funded pre-token? | "Open question." |
| `business_case` | OQ02: First launch segment and adoption scale? | "Intended to be the native chain candidate for ChainTorrent. Other uses unresolved." |
| `business_case` | OQ01, OQ03, OQ04, OQ06: market size, demand evidence, competitors, legal duties | "Research areas." Gated documents: *pending owner answer.* |
| `blockchain.md` | Is Phase D (`BQ15`–`BQ19`) part of R01 and promoted into `blockchain.md`? | "It sounds like the spec file has fallen out of sync with the research outcomes." Promotion: *pending.* |

# References

- [cryptography.md](../research/cryptography/cryptography.md), pulled in by the owner as a source.
- [cryptography-requirements.md](../research/cryptography/cryptography-requirements.md), [cryptography-research-notebook.md](../research/cryptography/cryptography-research-notebook.md), [cryptography-critical-path.md](../research/cryptography/cryptography-critical-path.md) and [cryptography-pq-credential-kem-derivation.md](../research/cryptography/cryptography-pq-credential-kem-derivation.md), added by the owner as sources for the known method of O01.
- [blockchain.md](../research/blockchain/blockchain.md) and [blockchain-research-notebook.md](../research/blockchain/blockchain-research-notebook.md).
- [private-transactions-requirements.md](../research/blockchain/private-transactions-requirements.md).
