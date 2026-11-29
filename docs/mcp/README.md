# Multiple Concurrent Proposers

Notes on Solana's Constellation proposal: how transactions flow from proposers to the leader, and why attesters exist.

## Roles

| Role | Count | Job |
|---|---|---|
| Proposer | ~16 concurrent, rotated every 32 cycles (~1.6s) | Accepts user txs, builds a **pslice** each 50ms cycle |
| Attester | 256 | Receives one pshred per pslice, forwards it to the next ~2 leaders, signs what it saw |
| Leader | 1 (Alpenglow leader) | Rebuilds the pslices and must include every sufficiently attested one |
| Validator | all | Checks the block against the attestation record, then votes |

## Flow in one 50ms cycle

```
Users ──tx──► Proposer (1 of ~16)
                │
                │ 1. collect accepted txs → pslice (ordered tx list)
                │ 2. erasure-code pslice → 256 pshreds
                │    (any 64 are enough to rebuild the pslice)
                │ 3. each pshred carries the commitment (hash/root)
                │    of the whole pslice + proposer signature
                ▼
   pshred#0 ─► Attester 0
   pshred#1 ─► Attester 1
   ...
   pshred#255 ► Attester 255
                │
                │ each attester:
                │  a. forwards its pshred to the next ~2 leaders right away
                │  b. records the pslice's commitment hash
                │  c. at end of cycle, signs ONE attestation:
                │     "I saw commitments {C_p1, C_p2, ...}"
                ▼
             Leader
                - gets ≥64 pshreds per pslice → rebuilds the tx list
                - gets the attestations
                - must include every pslice attested by ≥40% of attesters
                - block is only valid if ≥60% of attesters attested at all
                ▼
          Validators (via Rotor) check block ⟷ attestation record
```

Each attester gets a **different** pshred. All 256 pieces go out, one per attester.

## Why split a pslice into 256 pshreds?

1. **Bandwidth.** Each pshred is about 1/64 of the pslice, so the proposer uploads about 4× the pslice size in total. Sending a full copy to every attester would cost 256×.
2. **Fault tolerance.** Only 64 of the 256 pieces have to reach the leader, so up to 192 attesters can fail.
3. **Binding.** Every pshred commits to the hash `C` of the whole pslice. The leader can't swap or reorder txs, because the rebuilt content would no longer hash to `C`.
4. **Equivocation detection.** A proposer that signs two different commitments for the same cycle has produced a provable fault.

This is **not hiding**. Standard Reed-Solomon can expose readable chunks of txs, and any 64 pieces rebuild the whole pslice. Hiding would need something like HECC (Garimidi, Neu, Resnick 2025).

## Why do we need attesters?

Attesters don't exist to forward data. They exist to **witness and sign**.

Without attesters (`Proposer ──pslice──► Leader`), the leader can drop a pslice and say "I never got it." A missing message leaves no trace, so validators can't tell who is lying, and inclusion rules can't be enforced.

With attesters, there's a signed, stake-weighted record that says "pslice `C` arrived before the cycle deadline":

| Leader's excuse | Why it fails |
|---|---|
| "I never received it" | ≥40% of attesters (~102) got pieces and forwarded them. Only 64 are needed to rebuild it. |
| "The data was unavailable" | Same answer: enough pieces provably existed. |
| "It arrived late" | The attestations were signed at the cycle boundary, so it was on time. |
| "Here's a slightly different version" | The rebuilt content wouldn't hash to the attested `C`. |

Attesters also provide:

- **A fixed cutoff.** The set of txs the leader must include is locked in before the leader sees their content.
- **No single point of trust.** Breaking the 40% threshold means corrupting a large fraction of 256 stake-weighted nodes.
- **Availability.** The 40% threshold (~102) is above the 64 pieces needed to rebuild, so anything the leader is forced to include can actually be rebuilt.

Analogy: the attesters are notaries for a registered letter. Delivery isn't the point. The point is that many independent parties signed "this letter, with this fingerprint, arrived on time."

## How the leader builds the batch

Each proposer sends **256 pshreds in total, one per attester**. With 16 proposers, that's 16 × 256 = 4,096 pshreds per cycle, and each attester receives 16 (one from each proposer).

```
            Attester 0   Attester 1   ...   Attester 255
Proposer A   A#0          A#1         ...    A#255
Proposer B   B#0          B#1         ...    B#255
...
Proposer P   P#0          P#1         ...    P#255
```

Each attester signs one attestation per cycle listing the commitments it saw: `{C_A, C_B, ..., C_P}`.

The leader then:

1. Collects forwarded pshreds and rebuilds each pslice (any 64 per proposer).
2. Collects attestations. It needs ≥60% (~154) for the block to be valid.
3. Marks as mandatory every pslice attested by ≥40% (~102).
4. Merges the pslices into a batch: dedupes txs, sorts by bid (fee per CU, highest first), and applies the compute limit.
5. Sends the batch to validators via Rotor. A slot covers several cycles, so a block is several batches.

The leader doesn't really *choose* anything. Attestations fix which pslices go in, and the protocol fixes the order. Validators repeat the check and vote to skip the window if the leader gets it wrong.

## Conflicts when a user submits to multiple proposers

### Same tx via several proposers (duplicate)

```
User ──tx(sig=S)──► Proposer A ─┐
     ──tx(sig=S)──► Proposer B ─┼──► batch contains S three times
     ──tx(sig=S)──► Proposer C ─┘
```

Txs are identified by signature, so the merge dedupes and `S` executes **once**. The user pays **3 inclusion fees** (each proposer did work) and **1 ordering fee**.

### Different txs that conflict

For example, a user with 1 SOL sends "pay Alice 1 SOL" to proposer A and "pay Bob 1 SOL" to proposer B. Neither proposer can see the other's pslice, so both accept, and both get attested and included.

1. The batch is sorted by bid, so the higher bidder runs first.
2. Execution is sequential, so the first tx succeeds.
3. The second **fails at execution** (insufficient funds). The block is still valid.

Conflicts are resolved deterministically **at execution**, not at inclusion.

### Fee payer overdrawn by concurrent inclusion

If a payer has just enough SOL for one tx's fees but submits to 5 proposers, each proposer sees a valid tx, but together they would overdraw the account. To prevent this, every fee-payer account must keep a **minimum reserve (~0.001 SOL)**, so inclusion fees can always be collected. Without it, users could spam many proposers for free.

### Why proposers can't prevent conflicts

A proposer can only check what it can verify alone: signature, format, fee-payer reserve, and recent blockhash. It can't know whether a tx will succeed, because that depends on the other pslices and on the final ordering.

| Situation | Resolution |
|---|---|
| Same tx via n proposers | Dedupe; runs once; n inclusion fees + 1 ordering fee |
| Conflicting txs (same funds or account) | Both included; sorted by bid; later one fails at execution |
| Fee payer overdrawn by concurrent inclusion | Prevented by the ~0.001 SOL reserve |
| Equal bids | Needs a deterministic tiebreak (not specified in the article) |

## Malicious behavior by role

Items marked *(inference)* are reasoned from the design, not stated in the Helius article. Check them against the whitepaper.

### Proposer

| Attack | Possible? | Notes |
|---|---|---|
| Refuse txs it receives | ✅ Yes, allowed | No rule forces a proposer to accept txs. The only remedy is the user sending to another proposer. |
| Frontrun or sandwich txs it sees | ✅ Yes | It sees plaintext. It can add its own tx with a higher bid (runs before) and one with a lower bid (runs after), since the batch is sorted by bid. |
| Leak tx content to searchers | ✅ Yes | Nothing stops it. Sending to more proposers means more parties see the tx. |
| Delay its pshreds so they miss the cycle window | ✅ Yes, unpunishable | "Layer 3". It looks the same as network delay. |
| Send conflicting pshreds/commitments to different attesters | ❌ Detectable | Two signed commitments for one cycle is a fault witness, and the proposer is excluded. |
| Send pshreds to only some attesters, on purpose *(inference)* | ⚠️ Maybe | If it lands below 40%, inclusion becomes optional and the leader gets discretion. That could be used for proposer–leader collusion. |
| Badly encoded pshreds that rebuild to garbage *(inference)* | ⚠️ Needs handling | Everyone needs a way to agree the pslice is invalid. That's a whitepaper detail. |

### Attester

| Attack | Possible? | Notes |
|---|---|---|
| Don't forward its pshred to the leader | Tolerated | The leader only needs 64 of about 102+. |
| Leave a commitment out of its attestation (censor a proposer) | Needs heavy collusion | Pushing a pslice below 40% takes more than 60% of attesters cooperating. |
| Attest a commitment it never received *(inference)* | ⚠️ Liveness attack | Fake attestations can force the leader to include a pslice it can't rebuild, so the block fails. The gap between 40% (~103) and 64 means about 39 fake attesters can be absorbed. More than that breaks the slot. |
| Refuse to attest at all | Liveness attack | If more than 40% abstain, participation drops below 60% and the block is skipped. That costs throughput but nobody's funds. |
| Sign two different attestations | ❌ Detectable | Equivocation, provable. |
| Peek at content | ✅ Partially | Reed-Solomon isn't hiding. Pieces may expose readable chunks, and 64 colluding attesters can rebuild the whole pslice early. |
| Laziness | ⚠️ Incentive gap | Attesters aren't separately paid, so the role relies on goodwill, as Turbine does today. |

### Leader

| Attack | Possible? | Notes |
|---|---|---|
| Drop a pslice attested by ≥40% | ❌ Prevented | The block is invalid and validators skip the window. |
| Reorder or swap txs | ❌ Prevented | Content must hash to `C` and ordering is by bid. |
| Wait to see content before deciding what goes in | ❌ Prevented | The required set is locked by the attestations before the leader rebuilds anything. |
| Pick and choose among pslices below 40% *(inference)* | ⚠️ Probably | They aren't required, so including them is up to the leader. |
| Choose *which* attestations to aggregate *(inference)* | ⚠️ Open question | If more than 60% attest, the leader might pick a subset that pushes some pslice from 41% to 39%. It depends on whether the threshold counts all attestations or only the submitted ones. |
| Go offline or withhold the block | Liveness only | The slot is skipped and Alpenglow moves on. |
| Backrun using content it sees after the deadline | ✅ Likely | It knows the batch before execution. If it is also a proposer in the next cycle, it can act on that. |

### Collusion across roles

Selection is weighted by stake, and Validator-as-a-Service (VaaS) operators run many validators, so one entity could be a proposer, many attesters, and the next leader at the same time:

- The proposer delays pshreds into the leader's optional zone, and the leader drops them.
- The proposer sees a big swap, then frontruns it in its own pslice and backruns it as leader.
- Colluding attesters rebuild pslices early and trade on them.

### Summary

```
Prevented by cryptography:   equivocation, leader excluding/reordering attested txs
Tolerated by thresholds:     a few lazy or lying attesters
Liveness-only damage:        mass abstention, offline leader → skipped slots
Still possible:              frontrunning, leaking content, timing delays,
                             proposer censorship (user can switch),
                             leader discretion over sub-threshold pslices
```

Constellation makes **hard censorship by the leader** impossible. Most other misbehavior moves to proposers and timing, where it's harder to prove and punish.

## What's still open

- **Timing games (Layer 3).** A proposer can delay its own pshreds so they miss the window. That looks just like network delay, so it can't be punished.
- **Content visibility (Layer 2).** The receiving proposer sees tx content. The leader sees it after rebuilding.

## References

- [Constellation: A Proposal For MCP on Solana](https://www.helius.dev/blog/constellation)
- [White Paper](https://drive.google.com/file/d/1MiGlZ_OORdnq6znkVQ5LrenBF3kyBIWf/view)
- https://constellation.anza.xyz/
- https://ieeexplore.ieee.org/abstract/document/9152675
- https://arxiv.org/pdf/2505.14914
- https://arxiv.org/pdf/2509.23984
- https://academic.oup.com/qje/article/130/4/1547/1916146?login=false
- https://arxiv.org/pdf/2606.01874
- https://arxiv.org/abs/2606.01874
- https://vitalik.eth.limo/general/2021/12/06/endgame.html
- https://medium.com/@VitalikButerin/the-meaning-of-decentralization-a0c92b76a274
- https://buildernet.org/docs#key-services
- https://collective.flashbots.net/t/searching-in-tdx/3902
- https://arxiv.org/pdf/2112.01472
- https://collective.flashbots.net/
- https://writings.flashbots.net/decentralized-building-wat-do
