# Private Transactions Critical Path

## Chain Walk

The walk runs the [backward chain](private-transactions-research-notebook.md#backward-chain-from-the-observable-target) forward, from the existing position ([cryptography.md](cryptography.md), [blockchain.md](blockchain.md), [blockchain-research-notebook.md](blockchain-research-notebook.md), adopted by concept `R01`) to the observable target, and checks each step against `R01`–`R04` and `N01` of the [requirements](private-transactions-requirements.md). `N01` holds for every step: nothing here is built in the first implementation; the steps state what must be true when private entries are introduced, and step 1 states what the first implementation holds open meanwhile.

| Step | Establishes | Bridge | Checked against | Status |
| --- | --- | --- | --- | --- |
| 8 | Post-quantum primitive base | `LC01`, `LC04`, `S41`, `S45`, `X32`, `BS42`; the `C12-MP` KEM and `MlweEnvelopeAdapter` | `R03`: met, the set is the existing position's post-quantum set. | **closed**; reopens if a later construction needs a primitive outside the set. |
| 7 | Each mechanism has one layer | Three-Layer Architectural Firewall; Chain Holds Commitments and Envelopes, Swarm Holds Bulk Bytes; `BS11`, `BS15`, `BS20`, `BS21` | `R04`, `C01`: met for private entries carried as `Hash-Card` content or envelope-sized calldata; private blocks unplaced. | **open**: placement of private blocks, keyed to `Q-private-block-object` through step 5. |
| 6 | Entitled readers verify what they decrypt | `Keyed` plaintext-root mode; `ciphertext_root` as private identifier; authenticated `Hash-Card` (`BS15`, `BS35`) | `R02`, `R03`: met for objects a `Hash-Card` carries; confirmation of guessed records is not possible without the verification secret. | **closed** for `Hash-Card` objects; `Q-entry-key-delivery` carries the check if step 4 adopts another delivery. |
| 5 | The private block is a placed object | none known | `R04`: unmet until placed; `R01`: every reading is held open meanwhile. | **open**: keyed to `Q-private-block-object`, then an owner decision among the readings left standing. |
| 4 | Only view-entitled parties obtain the entry key | Native-credential suite at mint for swarm-sized private content to a chosen group (`BS36`) | `R02`: met for `UC01` content under the bearer entitlement; unexamined for ledger entries, both as to entitlement form and as to entry-sized objects. `R03`, `R04`: met by the suite. | **open**: keyed to `Q-view-entitlement-form` and `Q-entry-key-delivery`. |
| 3 | Declared metadata exposure | Directions only, none adopted (Dependency Graph Privacy; `BS09`, `BS36`) | Concept `R01` through [cryptography.md, Dependency Graph Privacy](cryptography.md#dependency-graph-privacy): a consumption-privacy answer is required before private content ships; none is chosen. | **open**: keyed to `Q-metadata-exposure`. |
| 2 | Public acceptance without disclosure | For encrypted records: consensus never holds secrets, the `E_n` calldata precedent (`BS08`, `BS23`), `ML-DSA-87` over unsigned fields (`LC01`, `X33`), `archive_bytes` metering (`BS07`, `BS22`) | `R02`, `R03`, `R04`: met for encrypted records. Hidden-value transfers: no construction; `BX03` and `LC03` bound where one may sit. | **open**: hidden-value transfers keyed to `Q-private-value-validity`; whether they are in scope is an owner decision. |
| 1 | Introduction is additive | Adapter/Interface Construction; additive `AdapterRegistry` admissions (`BS26`); canonical serialization (`BS33`), in general only | `R01`, concept `R02`: unmet until the seam conditions are listed; `I01` is settled by the same list. | **open**: keyed to `Q-seam-conditions`. |
| Target | Private entries and blocks introduced later, accepted publicly, readable only by view-entitled parties | Steps 1–8 | `R01`–`R04`, `N01` | **not reached**: steps 1–5 and 7 are open. |

Order of work: `Q-seam-conditions` is the obligation the gated document depends on and is worked first, because its answer settles `I01` and states what `technical_approach` must hold open. The other questions each hand the seam conditions they find to it.

## What the Walk Shows

## The Construction, Stated Once

## Open Obligations

## Accepted Residuals

## Do Not Re-Propose
| ID | Excluded |
| --- | --- |
