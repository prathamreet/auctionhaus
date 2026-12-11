# Conference Defense Q&A Bank (Simple to Hard): Atomic Ladder Execution

**Paper:** *Atomic Ladder Execution: A Serializable Protocol for Concurrent Proxy Bidding in Real-Time Auction Platforms*  
**Venue:** 5th IEEE ICDDS 2026 | Paper ID `1255`  
**Companion Files:** [Atomic_Ladder_ICDDS2026_Final.pptx](file:///e:/project/auctionhaus/confrence/Atomic_Ladder_ICDDS2026_Final.pptx) | [icdds-ppt-readout.md](file:///e:/project/auctionhaus/confrence/icdds-ppt-readout.md) | [knowledge.md](file:///e:/project/auctionhaus/confrence/knowledge.md)

> **How to Practice Tonight:**  
> Questions progress strictly in difficulty from **Level 1 (Simple / Warm-Up)** through **Level 2 (Medium / Architecture & Code)** and **Level 3 (Hard / Database Theory & Proofs)** up to **Level 4 (Adversarial / Panel Traps)**. Read every answer out loud once so it feels natural on stage.

---

## Level 1: Simple & Foundational Questions (`Q1` to `Q30`)
*Questions from non-specialist faculty, students, or warm-up judges checking if you truly understand what your project does.*

### Q1. `[Simple]` What problem does your paper solve in one plain sentence?
When automated proxy bidders compete on the same item at the same time, websites normally either skip saving the middle bidding steps (breaking audit logs) or run steps one-by-one in loops (causing database deadlocks). We save **100% of intermediate bid history inside one deadlock-free database commit** and handle flash crowds with Redis queues.

### Q2. `[Simple]` Explain "Proxy Bidding" like I have never seen an online auction.
Suppose a watch is currently at `Rs. 1,000` and you are willing to pay up to `Rs. 2,500`, though you would prefer winning at `Rs. 1,100` if no one else bids. You tell the system: *"My private ceiling is Rs. 2,500."* Whenever a rival bids `Rs. 1,100`, the platform automatically counters at `Rs. 1,200` on your behalf until you either win or pass your secret limit.

### Q3. `[Simple]` Why call it a "Ladder"?
Because competitive proxy bids climb upward one fixed increment (`delta`, say `Rs. 100`) at a time like rungs on a ladder: `1,000 -> 1,100 -> 1,200 -> 1,300`.

### Q4. `[Simple]` Why does "Atomic" matter in Atomic Ladder Execution?
"Atomic" is an all-or-nothing database promise: either every single intermediate bid row, wallet refund, wallet lock, and the updated auction price save cleanly together, OR if anything goes wrong mid-way, the database rolls everything back so zero partial steps or leaked money ever remain.

### Q5. `[Simple]` What does AuctionHaus do as a real software platform?
AuctionHaus is our full-stack real-time auction platform built with PostgreSQL 15, Redis 7, Node.js, Prisma, and Socket.IO. Users hold pre-funded wallet balances, place manual or automated proxy bids on English, Dutch, and Sealed-Bid auctions, and stream live updates to spectator rooms and fraud checks.

### Q6. `[Simple]` Why don't you just use normal manual bidding without proxy automation?
Because real buyers cannot sit staring at a screen for three days waiting for last-second bidders. Without proxy auto-bidding, late snipers capture items below fair market value simply because the higher-willingness buyer was asleep.

### Q7. `[Simple]` Walk through the Alice (`Rs. 1,500`) and Bob (`Rs. 1,250`) example simply.
With `Rs. 100` steps starting at `Rs. 1,000` led by Alice: Bob steps to `1,100` (Alice refunded `1,000`), Alice counters to `1,200` (Bob refunded `1,100`), then Bob's `1,250` cap stops him before `1,300`, so Alice steps once more to `1,300` and wins fairly without spending all `Rs. 1,500`.

### Q8. `[Simple]` Wait: if Bob only bid up to `Rs. 1,250`, why did Alice have to pay `Rs. 1,300` instead of `Rs. 1,250` or `Rs. 1,200`?
Because platform rules enforce a `Rs. 100` step grid (`1,100, 1,200, 1,300`). Stopping at `1,200` would let Alice win *below* Bob's `1,250` valuation, while `1,250` itself violates the `Rs. 100` step rule. `Rs. 1,300` is the smallest legal step strictly beating Bob.

### Q9. `[Simple]` What happens if Bob actually entered a round ceiling like `Rs. 1,300` against Alice's `Rs. 1,500`?
At `1,300`, Bob is still legally alive! Knocking out a competitor sitting at `1,300` requires stepping one increment past them to **`Rs. 1,400`**.

### Q10. `[Simple]` What if Alice and Bob BOTH type the exact same limit (`Rs. 1,500`)? Who wins?
Whoever registered their auto-bid earlier wins via deterministic timestamp priority (`createdAt ASC`). The final price reaches `Rs. 1,500`, and neither user can bid `Rs. 1,600` over their ceiling.

### Q11. `[Simple]` Why didn't you just jump mathematically from `1,000` straight to `1,300` and save 1 database row?
Because skipping Steps `1,100` and `1,200` permanently destroys `7` out of `8` expected bid rows in an 8-step fight (`12.5%` audit log completeness). On an official audit trail, it would look like Alice mysteriously raised her own price by `Rs. 300` without any competitor!

### Q12. `[Simple]` Who cares if intermediate bid steps are missing?
Three groups: legal/regulatory financial auditors reconciling why someone paid a closing price, customers disputing escrow wallet movements, and downstream anti-fraud / shill-bidding models checking step size, challenger alternation, and timing.

### Q13. `[Simple]` Couldn't you animate the middle steps in JavaScript on screen while only saving 1 row in PostgreSQL?
No. First, refreshing the browser or restarting the server erases temporary JavaScript animations forever. Second, what spectators saw on screen would fail to match the official SQL ledger during financial audits.

### Q14. `[Simple]` What is a "database deadlock" (`40P01`) in everyday terms?
Suppose Worker 1 locks Alice's wallet and waits for Bob's wallet, while Worker 2 simultaneously locks Bob's wallet and waits for Alice's wallet. Both hold one resource and wait forever on the other until PostgreSQL steps in and kills one thread with error `40P01`.

### Q15. `[Simple]` How does sorting wallets alphabetically A-to-Z stop deadlocks?
If every worker in the entire system must ask for Alice (`A`) *before* Bob (`B`), two workers can never cross hands in opposite directions. Whoever locks `A` finishes cleanly before anyone even requests `B` after them.

### Q16. `[Simple]` What is "Wallet Escrow" (`heldAmount`) in AuctionHaus?
It works like a hotel security hold on a card. If you deposit `Rs. 5,000` (`balance = 5,000`) and bid `Rs. 1,000`, your total cash stays `5,000` while `heldAmount` becomes `1,000` (`available = 4,000`). When someone outbids you, `heldAmount` drops back to `0` immediately.

### Q17. `[Simple]` What is the difference between PostgreSQL and Redis in your project?
PostgreSQL is our durable source-of-truth financial database on disk (`ACID` wallets, bids, auctions). Redis is our high-speed in-memory streaming buffer (`Redis Streams`) that absorbs incoming bid crowds smoothly before Postgres writes them cleanly.

### Q18. `[Simple]` Why use an airport boarding-pass analogy for your Redis Stream Sequencer?
Direct Postgres lets 100 passengers physically wrestle through one locked doorway at once, causing timeouts. Redis acts like an express kiosk issuing numbered `8.1 ms` boarding passes (`HTTP 202`), while one calm worker clears passengers single-file into Postgres cleanly.

### Q19. `[Simple]` What does "Vickrey Equivalence" mean in simple words?
Nobel laureate William Vickrey showed that fair second-price auctions let the winner pay what the second-highest bidder pushed them up to rather than their full secret limit. Our protocol reaches that exact second-price stopping point (`P*`) step-by-step on a discrete increment grid.

### Q20. `[Simple]` What is "SHA-256 Determinism" in Table II of your paper?
We ran the exact same concurrent 8-step auction scenario 5 times and took a cryptographic SHA-256 fingerprint of the saved bid table after each run. Recursive code loops drifted across `3 to 5` unpredictable fingerprints; Atomic Ladder produced `1` identical fingerprint all 5 times.

### Q21. `[Simple]` What was your headline performance improvement under 100 concurrent bidders?
Direct Postgres failed `120` out of `570` bids (`21%` failure, `30.0` commits/sec, `5,772 ms` p95 tail wait). Our Sequencer pipeline accepted all `14,626` bids (`0` failures), admitting them in `8.1 ms` and committing durable Postgres disk writes at **`182.4 bids/sec`** (`6.1x` speedup).

### Q22. `[Simple]` What does "`10x` lighter WebSockets (`2,000 -> 200` frames)" mean?
Instead of sending 10 separate live socket broadcasts across 200 viewers during a 10-step proxy fight (`10 x 200 = 2,000` frames), we emit one summary packet (`bid:ladder`) after commit (`1 x 200 = 200` frames), keeping spectator screens crisp and flicker-free.

### Q23. `[Simple]` Does this apply to Dutch auctions or Sealed-Bid auctions?
No. Our Atomic Ladder explicitly guards `auction.type == ENGLISH`. Dutch auctions close on the very first accepting click, and Sealed-Bid auctions keep prices hidden until reveal with zero ascending ladder.

### Q24. `[Simple]` Why use `k6` instead of clicking buttons manually in Chrome?
Manual clicking creates 1 or 2 requests per second. `k6` spawns up to `100` concurrent virtual users (`VUs`) hammering the backend continuously for 15 seconds so lock contention and throughput saturation become reproducible and measurable.

### Q25. `[Simple]` What if someone has zero auto-bids competing against their manual bid?
The ladder loop executes zero iterations (`< 1 ms` check) and commits the manual bid cleanly without touching any loops or extra wallets.

### Q26. `[Simple]` How does anti-sniping work if a bot fight triggers 10 bids 5 seconds before closing?
Anti-sniping (`antiSnipingMins`) triggers **once per manual trigger bid** inside `placeBid`, NEVER 10 times inside the automated ladder (`workers/index.ts`), preventing two bots from extending closing deadlines infinitely.

### Q27. `[Simple]` Who wrote the implementation and benchmark tools, and can panelists run them?
Yes, our TypeScript backend uses Prisma + PostgreSQL 15 + Redis 7, and our `k6` suite sits at `packages/simulator/k6/bid-throughput.js`, runnable directly via `npm run sim:ladder`.

### Q28. `[Simple]` What are your paper's 3 main contributions in short?
(1) Two-tier dynamic lock protocol resolving proxy ladders atomically with complete audit logs; (2) Formal mathematical proofs (`Log Fidelity`, `Vickrey Equivalence`, `Serializability`, `Deadlock Freedom`, and `Runner-Up Bound`); (3) Decoupled Redis Stream architecture achieving `6.1x` durable Postgres scaling with `100%` determinism.

### Q29. `[Simple]` Which 4 initial engineering objectives guided this research?
Goal 1: `100%` gap-free SQL audit history; Goal 2: Fair discrete second-price wallet escrow; Goal 3: Zero deadlocks and `1` identical replay SHA-256 hash; Goal 4: High throughput at 100 concurrent users with zero timeouts.

### Q30. `[Simple]` Give your 20-second pitch if interrupted at the end of Q&A.
Auction platforms historically sacrificed audit history, concurrency safety, or speed. Atomic Ladder Execution locks the auction room first and wallets A-to-Z, proves fair second-price execution bounded strictly by second place, preserves `100%` persistent step rows (`1` identical SHA-256 hash), and delivers `6.1x` higher durable Postgres commits with zero dropped bids at 100 concurrent users.

---

## Level 2: Medium, Architecture & Implementation Questions (`Q31` to `Q65`)
*Questions from software architects and systems reviewers digging into your exact code design, bugs fixed, and component boundaries.*

### Q31. `[Medium]` Explain why static 1992 lock ordering (Gray & Reuter) was not enough on its own.
Static lock ordering assumes a transaction knows every resource ID upfront before touching the database (e.g., transfer `$50` from Account `X` to `Y`). In proxy bidding, when Human `u` bids, you have **no idea** which secret automated bots are active inside `Auction A` until after you lock and read `Auction A`! So we dynamically freeze `Auction A` (`Tier 1`) to discover `Maximal Envelope U`, then lock all wallets in `U` A-to-Z (`Tier 2`).

### Q32. `[Medium]` Why must `triggerBidderId` ALSO be included inside the `Tier 2` A-to-Z wallet lock list?
Because on Step 1 of the ladder (`Rs. 1,100`), a proxy challenger frequently outbids the manual triggering user (`triggerBidderId`). Refunding `triggerBidderId`'s previous escrow hold modifies `Wallet(triggerBidderId).heldAmount`, so locking their wallet upfront guarantees no race with deposits or other auctions.

### Q33. `[Medium]` What was the `ITEM-01` "Proxy Pool Filter Bug" you caught in early code, and how does `workers/index.ts` fix it?
Early code ran `pool = pool.filter(ab => ab.maxAmount >= next && ab.bidderId !== curWinner)`. The second Alice won Step 1, filtering `!== curWinner` permanently deleted Alice from `pool`, making her unable to counter-bid Bob on Step 2! Our fix only prunes proxies below `nextBid` and uses **`pool.find(ab => ab.bidderId !== curWinnerUserId)`** temporarily each iteration so Alice remains in the pool to reclaim Step 2.

### Q34. `[Medium]` Explain the `ITEM-03` "Double-Deducted Escrow Bug" fixed in AuctionHaus.
Early code subtracted bid holds from `wallet.balance` *and* added them to `wallet.heldAmount`, while computing `available = balance - heldAmount`, charging spending power twice! Fixing it to our hotel-card-hold invariant leaves `balance` intact as total deposited cash and updates **only `heldAmount`** during active bidding until final settlement (`settleWithinTx`).

### Q35. `[Medium]` Why does the `Decisive Final Rung` only require `req = delta` (`nextBid - curWinningAmount`) instead of full `nextBid`?
Look at `workers/index.ts` lines 534 to 539: suppose Alice has `balance = 1,350`, currently leads at `1,200` (`heldAmount = 1,200`, `available = 150`), and Bob capped at `1,250` drops out at `1,300`. Since Alice's `1,200` hold is released inside that same step as `1,300` locks, her net extra cash needed is just `+100` (`150 >= 100`). Asking naively for `1,300` (`150 < 1,300`) would falsely fail her!

### Q36. `[Medium]` Wait: why DOES Alice need full `next` (`1,200`) on Step 2 when coming back after Bob's Step 1 (`1,100`)?
Because on Step 1 (`1,100`), Bob's bid *already refunded* Alice's earlier `1,000` hold back into `Alice.available`! So by Step 2, Alice currently holds `0` on this auction and genuinely needs `available >= 1,200`. Net-increment checking only applies when the *standing winner* advances themselves (`challenger.bidderId === curWinnerUserId`).

### Q37. `[Medium]` Walk through what happens when a bidder runs out of money mid-ladder. Do prices leave gaps?
No! In `workers/index.ts` lines 539 to 547, when `available < requiredAvailable`, we immediately set `autoBid.isActive = false`, drop them from `pool`, and execute `continue` *before* stepping `cur = nextBid`. The loop stays on the exact same `nextBid` price target for the next rival, leaving zero integer gaps in the `Bid` table.

### Q38. `[Medium]` Suppose 5 active proxies exist with limits `1,500`, `1,400`, `1,300`, `1,200`, `1,100`. Why don't all 5 take slow alternating turns?
Because `autoBids` is sorted descending (`maxAmount DESC, createdAt ASC`). Greedy selection picks `#1` (`1,500`), then `#2` (`1,400`), then `#1` again. The top two overtake `1,100` to `1,300` cleanly in minimal valid rungs without wasting turns, settling at `1,500`!

### Q39. `[Medium]` Wait: if the `1,100` and `1,200` users never placed a `Bid` row above, is audit fidelity still 100%?
Yes! Audit log fidelity requires **1 authoritative accepted `Bid` row per valid discrete rung** (`1,100, 1,200, 1,300, 1,400, 1,500`), matching physical auctioneer rules, never accepting multiple identical-price winning rows.

### Q40. `[Medium]` Why does every money calculation use `Decimal` (`lib/decimal.ts`) instead of standard JS numbers?
Standard IEEE-754 floating-point math produces drift like `0.1 + 0.2 = 0.30000000000000004`, which breaks strict equality checks (`gte`, `eq`, `heldAmount` reconciliation) and rejects exact-ceiling bids. Arbitrary-precision `Decimal` guarantees penny-exact comparisons and SQL parity.

### Q41. `[Medium]` Why update `Auction.currentPrice` once at line 629 instead of updating it inside every step?
Inside a single transaction, external sessions cannot read intermediate uncommitted rows anyway (`READ COMMITTED`). Updating `Auction.currentPrice` once at the end avoids `K*` unnecessary dead heap tuple versions (`MVCC` bloat) on Postgres's `auctions` table while committing `100%` of `Bid` rows cleanly together.

### Q42. `[Medium]` How did `bid:ladder` plus `serverTs` solve frontend flickering and fraud chart drift (`Phase E1` & `E10`)?
Emitting 10 separate `'bid:new'` frames triggered `10` back-to-back TanStack Query refetches across every connected browser (`2,000` frames across 200 spectators). One post-commit `'bid:ladder'` packet updates React in 1 commit (`200` frames = `10x` cut), while embedding `serverTs` aligns UI timelines with `FraudEngine`'s `BidEvent` clock rather than drifting client clocks.

### Q43. `[Medium]` Why does `placeBid()` in `bid.service.ts` enqueue `autoBidQueue` *after* `$transaction(...)` exits instead of inside it?
Look at `bid.service.ts` lines 294 to 309: if you queued BullMQ *inside* `$transaction` and Postgres later rolled back that transaction, a ghost `process-ladder` job would sit in Redis pointing at a rolled-back trigger bid! Enqueueing post-commit guarantees only durable committed bids dispatch ladders.

### Q44. `[Medium]` What happens if a human manual bid enters far above every auto-bid (say manual `Rs. 5,000` vs proxies `<= 1,500`)?
`placeBid()` commits the `Rs. 5,000` lead safely; when `processAutoBidLadder` computes `tightCeiling`, `nextBid` (`5,100`) exceeds `highestMax` (`1,500`), so `maxSteps = 0`, the loop runs zero steps, and the human keeps the lead cleanly.

### Q45. `[Medium]` What stops a proxy worker from placing ladder bids *after* the auction countdown expires mid-queue?
Look at `workers/index.ts` lines 425 to 444 (`Phase E4`): right after acquiring `Auction FOR UPDATE`, the worker validates `auction.status === ACTIVE && Date.now() <= auction.endTime`. If the scheduled `end-auction` job beat it inside the lock, the ladder safely exits without illegal post-close writes.

### Q46. `[Medium]` What is Redis Stream `Backpressure` (`XLEN >= 750` vs `STREAM_TTL_ENTRIES = 1,000`), and why both numbers?
Look at `bid.sequencer.ts` lines 43 to 110: each auction stream caps memory via `'MAXLEN', '~', '1000'`. If Postgres drains slower than bursts arriving past 1,000, Redis would silently trim unconsumed bids! Rejecting at `XLEN >= 750` triggers clean `HTTP 503` + emits `'bid:backpressure'` to `'admin:fraud'` *before* silent message loss occurs.

### Q47. `[Medium]` Explain the subtle `ioredis` TCP blocking bug your team discovered in `bid.sequencer.ts` (`blockingRedis`)!
`ioredis` pipelines commands sequentially over one TCP socket. Originally the background consumer ran `XREADGROUP ... BLOCK 2000` on the *same* `redis` connection used by API `XADD` producers, freezing incoming bids up to `2,000 ms` during idle windows! Calling `redis.duplicate()` for `blockingRedis` separated producer appends from blocking reads cleanly (`8.1 ms` intake!).

### Q48. `[Medium]` How does Prisma ORM execute `SELECT ... FOR UPDATE` when `.findUnique()` doesn't support locking?
In TypeScript (`Prisma 5`), high-level methods omit row-lock clauses, so both `bid.service.ts` and `workers/index.ts` execute tagged raw SQL (`await tx.$queryRaw\`SELECT id FROM ... FOR UPDATE\``) inside interactive `prisma.$transaction(...)` callbacks before reading or mutating models.

### Q49. `[Medium]` What happens if someone changes or lowers their `AutoBid` limit while a manual trigger runs?
Because modifying an `AutoBid` goes through serialized checks or falls behind an ongoing `Auction FOR UPDATE` lock (which lasts `< 5 ms`), the new limit cleanly applies to the *next* trigger resolution in serial order with zero torn reads.

### Q50. `[Medium]` How did `bid-throughput.js` keep 100 concurrent virtual users from getting blocked at `HTTP 400` (`Minimum bid`)?
Every VU reads starting price once in `setup()` and submits `amount = base + inc + elapsed * 200 + __VU`. Climbing faster (`200/ms`) than real auction acceptance rate ensures requests stay legally valid bids testing actual database lock/stream saturation rather than bouncing off fast `HTTP 400` checks.

### Q51. `[Medium]` Why did you override `RATE_LIMIT_MAX=100000000` and `BID_STREAM_BACKPRESSURE=100000` during Table I runs?
Look at `bid-throughput.js` lines 30 to 37: default IP rate limits (`HTTP 429`) and production `750` queue caps (`HTTP 503`) protect production memory, whereas throughput benchmarking disables artificial API gates so all `14,626` bids exercise actual Redis + Postgres saturation cleanly.

### Q52. `[Medium]` Why run only 15 seconds per concurrency sweep in `k6`?
At `C = 100`, 15 seconds sends `14,626` monotonically increasing valid bids (~`975` req/s), reaching full CPU, PostgreSQL WAL, and connection-pool saturation without exhausting `Rs. 10^8` seeded test wallet limits or bloating disk artifacts.

### Q53. `[Medium]` Walk through `C = 1` Sequencer (`5.7 bids/s`) vs Direct (`3.5 bids/s`) when only 1 user bids.
In `k6`, one VU executes sequentially (send -> wait -> next). Direct waits full HTTP round-trip + PostgreSQL lock/WAL commit (`~236 ms` p95 -> `~3.5` bids/s), whereas Sequencer returns `HTTP 202` after Redis `XADD` (`~134 ms` p95 -> `~5.7` bids/s, overlapping async worker persistence right behind at `142 ms` p95).

### Q54. `[Medium]` Why is single-writer Postgres `6.1x` faster at disk writes (`182.4` vs `30.0 bids/s`) than Direct `FOR UPDATE` at `C = 100`?
PostgreSQL is NOT slow at disk commits; **100 competing threads fighting over 1 single `Auction` row simultaneously** causes intense lock convoying, CPU context switching, timeout aborts (`120 / 570`), and connection-pool exhaustion. Sending those same writes calmly through one sequential consumer removes convoy overhead cleanly (`0` failures!).

### Q55. `[Medium]` How is BullMQ job redelivery made idempotent in Section VII-A?
If BullMQ redelivers a `process-ladder` job after an already-committed ladder, `processAutoBidLadder` locks the item, reads the already-elevated `currentPrice`, finds `nextBid` exceeds remaining challenger limits (or equals resolved winner), executes 0 loop steps, and returns `[]` cleanly.

### Q56. `[Medium]` What does `getActiveStreamKeys()` in `bid.sequencer.ts` do, and how would production upgrade it?
For our evaluation harness, `getActiveStreamKeys()` uses cursor `redis.scan(..., 'MATCH', 'auction:*:bids')` to discover active streams cleanly. As noted right in `bid.sequencer.ts` line 164, high-scale production clusters replace `SCAN` with an explicit O(1) active-auction Redis `SET` registry or partitioned worker assignments.

### Q57. `[Medium]` How do all 4 Goals on Slide 6 match your final metrics on Slide 19?
Goal 1 (`Audit Fidelity`): `100.0%` (`8/8` rows vs `12.5%` / `78.8%`); Goal 2 (`Vickrey Escrow`): exact `P*` clearing + hotel-hold conservation; Goal 3 (`Determinism`): `0` deadlocks + `1` exact SHA-256 hash across 5 runs; Goal 4 (`Scale`): `6.1x` commits (`182.4` vs `30.0` bids/s), `0` failed bids (`120 -> 0`), `10x` lighter WebSockets (`2,000 -> 200`).

### Q58. `[Medium]` What is the modest performance trade-off of saving all middle rows vs Single-Jump?
Writing `K*` intermediate `Bid` rows inside one transaction adds ~`10%` raw write cost vs Single-Jump for multi-rung fights (`0%` when `K* = 1`). Upstream Redis sequencing (`6.1x`) plus `10x` lighter WebSocket fan-out completely mask that small relational persistence overhead.

### Q59. `[Medium]` When DOES Single-Jump actually remain the right architectural choice?
Section VII-A notes honestly: purely internal high-frequency matching engines where intermediate bids are unobservable (like hidden dark-pool crossing) can safely stick with `O(1)` Single-Jump; public financial/escrow auctions with user-visible histories require Atomic Ladder completeness.

### Q60. `[Medium]` Does `processAutoBidLadder` notify users inside the SQL transaction or after?
`notifyUser(...)` runs **after** `$transaction` exits (`workers/index.ts` lines 726 to 733) using BullMQ's dedicated `'notifications'` worker (`concurrency: 10`), keeping notification DB writes and Socket emits strictly off the critical database lock path!

### Q61. `[Medium]` Can an active bidder hold more than one active `AutoBid` on the exact same auction?
No (`System Model Section III-A`): at most one active `AutoBid` record exists per `(user, auction)` pair, preventing self-colluding proxy loops cleanly.

### Q62. `[Medium]` Why shouldn't an auctioneer allow sellers to set auto-bids on their own item?
`placeBid()` explicitly blocks `auction.sellerId === bidderId` (`403 Can't bid on your own auction`), and shill detection monitors bidder-seller graph relationships separately downstream.

### Q63. `[Medium]` What happens in `Decisive Final Rung` if Alice (`P[0]`) is insolvent on that exact last step?
Suppose `balance = 1,250`, already held `1,200`, needing `+100` (`50 < 100`). `available.lt(requiredAvailable)` detects insolvency, marks Alice's `AutoBid` inactive, and exits cleanly leaving `Auction.currentPrice = 1,200` fully backed by Alice's intact `1,200` escrow hold.

### Q64. `[Medium]` Why keep the `FOR UPDATE` row-locking `Direct` code path alongside the Redis Sequencer?
First, `Direct` guarantees immediate synchronous commit confirmation (`HTTP 201`) for platforms prioritizing zero async delay at low concurrency; second, keeping the exact core Atomic Ladder engine inside Postgres proves cleanly how much speedup comes strictly from upstream stream serialization (`6.1x`).

### Q65. `[Medium]` Where do all paper benchmark configs and scripts live cleanly?
`paper/auto-bid-ladder.tex` (IEEE manuscript), `back/src/workers/index.ts` (Atomic Ladder worker), `back/src/modules/bidding/bid.service.ts` (Manual trigger & escrow), `back/src/modules/bidding/bid.sequencer.ts` (Redis Streams + `XLEN >= 750`), and `packages/simulator/k6/bid-throughput.js` (`npm run sim:ladder`).

---

## Level 3: Hard, Database Internals, Proofs & Benchmark Nuances (`Q66` to `Q95`)
*Deep systems and theory questions from database professors and Senior IEEE reviewers.*

### Q66. `[Hard]` Why use `READ COMMITTED + FOR UPDATE` instead of PostgreSQL's strictest `SERIALIZABLE` (SSI) isolation level?
PostgreSQL `SERIALIZABLE` uses optimistic Serializable Snapshot Isolation (SSI): concurrent transactions read the *old* snapshot simultaneously, write conflicting edges, and trigger **`SQLSTATE 40001` (`serialization_failure`)** abort storms at high concurrency on a single hot auction row. `READ COMMITTED + FOR UPDATE` acts as an efficient 1-ms turnstile queue with **zero rollback retries**.

### Q67. `[Hard]` Explain PostgreSQL's internal `READ COMMITTED` tuple re-fetch behavior on `FOR UPDATE` wakeup.
In plain `READ COMMITTED`, `SELECT` reads a snapshot taken at statement start. Crucially, when Transaction 2 blocks on `SELECT ... FOR UPDATE` (`Auction A`) while Transaction 1 updates `Auction A` and commits, PostgreSQL's lock manager follows the newly committed update chain (`EvalPlanQual` / tuple re-fetch) and hands Transaction 2 the **fresh post-commit row version**, preventing lost updates completely.

### Q68. `[Hard]` Why does Optimistic Concurrency Control (`version` counters) fail harder than `FOR UPDATE` during flash crowds?
At `C = 100` on one auction, 99 workers out of 100 spend CPU scanning candidate pools, sorting `Decimal` lists, checking wallets, and building ladder SQL updates, only for 99 transactions to fail the `WHERE version = oldVersion` check at commit time (`99%` wasted work!). Pessimistic `FOR UPDATE` serializes cleanly before computing the ladder.

### Q69. `[Hard]` If you hold `Auction 1 + Wallet(Alice)` and concurrently start `Auction 2 + Wallet(Alice) + Wallet(Bob)`, prove deadlock freedom mathematically.
Every resource type sits on a strict total partial order rank: `All Auctions < Wallet('a...') < Wallet('b...') < ... < Wallet('z...')`. Because Transaction 1 and Transaction 2 lock non-conflicting `Auction 1` and `Auction 2` first (`Tier 1`), then BOTH acquire shared `Wallet` rows strictly ascending alphabetically (`Wallet(Alice) -> Wallet(Bob)`, never reverse), no wait-for graph cycle can form across *any* subset of platform transactions (`Gray & Reuter 1992`).

### Q70. `[Hard]` Wait: does Node.js `.sort()` match PostgreSQL string ordering (`ORDER BY userId`) for lock safety?
Node.js `Array.prototype.sort()` compares strings strictly by UTF-16 code units (equivalent to ASCII/bytewise `'C'` ordering for alphanumeric IDs / UUIDs / ASCII `userId`s). Wait: inside `workers/index.ts` and `bid.service.ts`, we iterate the JS `.sort()` array issuing **individual `SELECT ... WHERE "userId" = ${uid} FOR UPDATE` statements one by one** in exact array order! So PostgreSQL never chooses an alternate table-scan lock order regardless of OS locale collations (`en_US.UTF-8` vs `C`).

### Q71. `[Hard]` Why couldn't PostgreSQL Advisory Locks (`pg_advisory_xact_lock`) replace row-level `FOR UPDATE` cleanly?
Advisory locks only lock an abstract integer key in Postgres's lock table; they do not pin physical row tuples, do not participate in row-level `EvalPlanQual` fresh-snapshot re-fetches, and are bypassed automatically if another administrative endpoint updates a row without explicitly remembering to lock the same arbitrary integer hash.

### Q72. `[Hard]` Why does Theorem 1 invoke PostgreSQL `ctid` physical heap order instead of `Bid.createdAt` timestamps?
Inside a single PostgreSQL `BEGIN ... COMMIT` transaction, SQL `CURRENT_TIMESTAMP` (`now()`) stays frozen at transaction start time! Even JS `new Date()` across rapid sub-millisecond inserts can tie on the same millisecond. Because `INSERT` runs sequentially per loop rung inside 1 transaction, PostgreSQL appends heap tuples in strict monotonic `(page, offset)` (`ctid`) physical order on disk, guaranteeing lossless deterministic audit replay ordering.

### Q73. `[Hard]` Explain the `ITEM-02` flaw Reviewer #3 caught in your original Theorem 2 proof and how you fixed it.
Original prose loosely stated *"after k steps, the leader holds the k-th largest ceiling among all bidders"*, which was mathematically false because top two bidders (`#1` and `#2`) alternate back and forth across `k = 1..10`! We rewrote Theorem 2 cleanly using **alternating mathematical induction**: while `next <= M_(2)`, contenders `#3, #4, ...` are strictly dominated, forcing `#1` and `#2` to alternate step-by-step until `#2` drops out cleanly at `P*`.

### Q74. `[Hard]` Break down Property P5 complexity accurately (`ITEM-04` typo fix).
1. **Upfront DB + Sort (once per call):** Query active proxies and sort `O(|P| log |P|)` in RAM (`< 0.2 ms` even for `1,000` users). Lock `|U|` wallets `FOR UPDATE`.
2. **Per Ladder Iteration (inside loop, `k = 1..K*`):** RAM array filter/scan `O(|P|)` (`microseconds`), plus **strictly constant `O(1)` SQL writes** (`1` outbid update, `1` prev wallet refund + log, `1` new bid insert, `1` new wallet hold + log, `1` autoBid track). *(Earlier drafts accidentally wrote `O(|P|)` DB writes; corrected to `O(1)` DB writes per step!)*
3. **Total Commit Volume:** Bounded strictly by runner-up `M_(2)` (`K* <= ceil((floor_delta(M_(2)) + delta - p0) / delta)`), writing `O(K*)` rows inside `1` single SQL commit.

### Q75. `[Hard]` Why did Reviewer #3 flag `HTTP 202` vs `HTTP 201` (`ITEM-05`) and `570 vs 450` requests (`ITEM-06`) in Table I?
Earlier Table I showed `975.0 bids/s` vs `30.0 bids/s` without emphasizing that `HTTP 202` terminates at Redis `XADD` while `HTTP 201` includes PostgreSQL disk WAL flush. And `Direct` dropped `120` of `570` requests cleanly (`450 / 15s = 30.0 bids/s`). In the revised paper (`Table I`), we cleanly split **Completion Point (`201 Sync WAL` vs `202 Stream Enqueue` vs `Async DB Commit`)**, added **Total Reqs vs Accepted (`570` / `450`)**, and highlighted the **`182.4 bids/s` (`6.1x`) durable Postgres-only win**.

### Q76. `[Hard]` How exactly was `Sequencer Persistence` (`182.4 bids/s` and `410 ms` p95) instrumented?
Every enqueued Redis Stream entry stamps `{ bidderId, amount, ts: Date.now() }` inside `XADD`. The `XREADGROUP` worker records completion timestamps (`now - entry.ts`) right after PostgreSQL commits and `XACK` finishes, measuring genuine end-to-end queuing plus disk WAL persistence latency for all `14,626` bids.

### Q77. `[Hard]` If the Redis Stream Sequencer already drains serially (`one worker per auction`), why is DB throughput `182.4 bids/s` and not `2,000 bids/s`?
Because `bid.sequencer.ts` deliberately runs full individual ACID PostgreSQL commits (`BEGIN`, `SELECT FOR UPDATE`, `Bid INSERT`, `Wallet UPDATE`, `Transaction ledger INSERT`, `fsync` to local SSD WAL, `COMMIT`) per dequeued bid to measure pure contention elimination fairly without hiding group-commit batching tricks!

### Q78. `[Hard]` What happens if Redis crashes completely (power loss) vs Node.js worker crashing?
- **Worker crash:** Redis keeps all read-but-uncommitted bids safely inside its **`PEL` (Pending Entries List)** until PostgreSQL commits and calls `XACK`; restarted workers reclaim un-ACKed PEL messages seamlessly.
- **Redis node crash:** Production requires Redis **`AOF` (`appendonly yes` with `appendfsync everysec` / `always`)** plus Sentinel/Cluster replication so `XADD` persists cleanly beyond volatile RAM.

### Q79. `[Hard]` How does PostgreSQL multi-node distribution (`Citus / CockroachDB`) change Transaction RTT math in Section VII-B?
Across distributed shards where `Auction` and different `Wallets` live on separate machines, cross-shard locking incurs `2PC` + Raft consensus (`~2 x RTT` network hops). Placing Algorithm 1 inside a **PL/pgSQL stored procedure** ensures the server runs all `K*` rungs locally inside one transaction and pays network `2PC` **once** instead of `K*` times!

### Q80. `[Hard]` Wait: if two CockroachDB transactions touch wallets on 3 different shards, could distributed `2PC` still deadlock?
No! Our universal `Auction -> Wallets(A-to-Z)` global lock order spans all shards identically (`Gray & Reuter` applies independent of physical node count), ensuring wait-for edges remain globally cycle-free even across multi-node `2PC` coordinators.

### Q81. `[Hard]` Why do you claim single-host Windows 11 benchmarks are *conservative* relative to distributed clusters (`Section VII-C`)?
On a single machine, synchronous `FOR UPDATE` row locks pass over shared RAM (`~0.1 to 1 ms`), yet `C = 100` already collapsed to `30.0 bids/s` with `21%` aborts! On networked multi-node clusters (`1 to 5 ms` cross-node RTT), synchronous lock-hold duration magnifies super-linearly (`Bernstein 1987`), crushing Direct locking harder while partitioned Redis streams add merely one constant hop.

### Q82. `[Hard]` Look carefully at Theorem 3: if all transactions lock `Auction` first, doesn't `PlaceBid` serialize the whole site?
No! Tier 1 locks **specific auction row `Auction A`**, not the `auctions` table! Auctions #101, #102, and #103 execute completely concurrently on separate connections and CPU cores unless two bids happen to touch the same user's wallet simultaneously.

### Q83. `[Hard]` Why check `if (steps.length > 0)` before updating `Auction.currentPrice`, and what happens if `steps == []`?
When `steps.length === 0` (no active proxy outbids `cur`), skipping the redundant `UPDATE auctions` saves an unneeded table write, dead tuple version, and WAL record while cleanly committing/returning empty.

### Q84. `[Hard]` What if `Wallet` of `challenger` doesn't exist in DB (`if (!cw)` on line 529 of `workers/index.ts`)?
Our defensive guard filters that malformed proxy out of `pool` (`pool = pool.filter(ab => ab.id !== challenger.id)`) and continues on the same `nextBid` without crashing the whole transaction or leaking holds.

### Q85. `[Hard]` Explain how `Runner-Up` handles an odd non-grid trigger bid `p0` vs grid-aligned `M_(2)`.
Suppose `p0 = 1,000`, `delta = 100`, `M_(2) = 1,250`: `floor_delta(1,250) = 1,200`, `gridCeiling = 1,200 + 100 = 1,300`. Notice `tightCeiling = min(M_(1), 1,300)` stops at `1,300` *regardless* of whether trigger `p0` started at an even step (`1,000 -> 1,100 -> 1,200 -> 1,300`) or odd offset (`1,050 -> 1,150 -> 1,250`, capped cleanly at `nextBid <= tightCeiling`).

### Q86. `[Hard]` Could `tightCeiling.sub(cur).div(inc).ceil()` overflow JavaScript `Number` safely in `maxSteps`?
Yes if unbounded! Line 501 explicitly clamps `Math.max(0, Math.min(100000, ...))`, capping any single transaction cleanly at `100,000` rungs regardless of astronomical numbers.

### Q87. `[Hard]` Wait: why does `workers/index.ts` re-read `cw = await tx.wallet.findUnique(...)` inside every loop iteration (`line 528`) if all wallets were already locked at `line 471`?
Look at the code comment on lines 526 to 527: an earlier step inside the *same* ladder loop may have updated `heldAmount` on that user's wallet (or will modify it on the next cycle), and `cw` isn't cached in mutable JS variables across loop cycles, ensuring `available` always reflects exact updated PostgreSQL escrow state within the transaction!

### Q88. `[Hard]` Wait: if you already have `cw` (challenger wallet), why check `prevWallet = await tx.wallet.findUnique(...)` inside Step 2 (`line 556`) instead of assuming it exists?
Defensive null check guarding unit tests and unexpected legacy/manual seeds so refund logic never throws a null-dereference error mid-transaction and rolls back legitimately verified rungs.

### Q89. `[Hard]` Explain why Naive Recursive Chaining got `4 to 8` rows (`78.8%` mean) across 5 runs in Table III.
Without atomic grouping across rungs, each increment fired an independent `placeBid()` DB transaction. Depending on thread arrival jitter across 5 concurrent runs, one thread committed steps 1 to 4 before colliding into a `40P01` deadlock with a rival thread, leaving 4 rows committed (`50%`) on one run, 6 (`75%`) on another, or 8 (`100%`) occasionally (`mean = 78.8%`, `3 to 5` distinct SHA-256 table hashes!).

### Q90. `[Hard]` Why did Direct Pg (`FOR UPDATE`) also stay `100%` audit-exact when accepted (`450` commits at `C=100`), just slower?
Because Direct mode *still ran* the Atomic Ladder protocol inside PostgreSQL! The difference between Table I (`Direct` vs `Sequencer`) isolates **how traffic enters Postgres** (100 slamming connections vs calm Redis-serialized consumer), whereas Table II/III compare **how the ladder resolves** (`Single-Jump` vs `Recursive` vs `Atomic Ladder`).

### Q91. `[Hard]` Could Redis `XADD` + BullMQ `autoBidQueue` run out of order if two fast streams run?
No! Each auction stream (`auction:{auctionId}:bids`) is drained strictly FIFO by `processEntry` awaiting `await placeBid(...)` *one entry at a time per key* (`bid.sequencer.ts` line 188), preserving arrival sequence cleanly into PostgreSQL.

### Q92. `[Hard]` Why doesn't `XLEN >= 750` fail open when Redis is temporarily unreachable?
Look at line 95 of `bid.sequencer.ts`: `.catch(() => 0)` intentionally avoids masking Redis outages as fake `HTTP 503 ("Backpressure")` so `XADD` fails loudly with an explicit Redis fault instead of triggering false `'bid:backpressure'` fraud alerts!

### Q93. `[Hard]` What makes your protocol `Conflict-Serializable` rather than just `View-Serializable`?
Every conflicting read/write pair touches the exclusive `Auction` lock first (`Tier 1`), establishing a single conflict-precedence edge direction matching transaction lock commit order with zero cyclic precedence dependencies (`Theorem 3`).

### Q94. `[Hard]` What if `AutoBid` limit equals `curPrice + delta` (say `maxAmount = 1,100`, `cur = 1,000`, `delta = 100`)?
`nextBid = 1,100 <= 1,100`, so that proxy cleanly places `1,100` (`Step 1`) and is pruned cleanly on `nextBid = 1,200`, matching fairness cleanly.

### Q95. `[Hard]` What does Group-Commit Batching (`XREADGROUP COUNT > 1` merged into 1 SQL tx) represent for future speed?
Right now our worker drains 1 stream entry per `placeBid` transaction (`182.4` durable bids/s). Coalescing `10` queued human bids per auction into 1 batched SQL transaction could amortize WAL `fsync` further, pushing Postgres persistence toward `1,000+ bids/s`!

---

## Level 4: Adversarial, "Gotcha" & Cross-Examination Traps (`Q96` to `Q120`)
*Hostile panel traps designed to break overconfident presenters. Answering these calmly with exact code honesty wins Best Paper / Top Grades.*

### Q96. `[Trap]` "Wait: ordered locking (1992) and Redis Streams already exist. Isn't your entire paper just basic software engineering, not novel CS research?"
**Trap Defense:** Ordered 1992 locking works **only when read/write resource sets are known upfront (`a priori`)**. In proxy auctions, active participants are **hidden game state** discovered only *after* reading the auction! Our research novelty bridges **dynamic multi-agent economic equilibrium** with **static deadlock-freedom invariants**: (1) Runtime two-tier maximal-envelope locking (`Auction -> Sorted Wallets`); (2) discrete grid Vickrey resolution with non-round parity Decisive Rung conservation; (3) lossless single-tx audit guarantees (`ctid` monotonicity) paired cleanly with stream serialization (`6.1x`).

### Q97. `[Trap]` "Look at your code in `workers/index.ts` vs your paper's Algorithm 1: in TypeScript, `placeBid` commits first and hands off via BullMQ `autoBidQueue`! Isn't there an async race gap?!"
**Exact Honest Defense (Massive Panel Respect!):** Great eye reading both side by side! In the TypeScript codebase (`bid.service.ts` line 305), manual `placeBid` commits its trigger bid cleanly and dispatches `process-ladder` via BullMQ so notifications/streams decouple latency, and then `processAutoBidLadder` **re-acquires `Auction FOR UPDATE` cleanly** (`line 418`), re-reads current committed price & active status/deadline (`Phase E4`), and executes atomically. If a second human bid sneaks in *between* the BullMQ enqueue and worker lock pickup, `processAutoBidLadder` simply runs cleanly on the new committed state with zero corrupted invariants! Or, if strict single-call resolution is desired, calling the exact `processAutoBidLadder` helper inline inside `placeBid`'s transaction folds both into one lock directly.

### Q98. `[Trap]` "Your `workers/index.ts` line 458 loads ALL `isActive: true` proxies on an auction before locking wallets! What if 500 old dormant users set `Rs. 100` limits months ago on an item now at `Rs. 10,000`? Won't you lock 500 useless wallets?!"
**Exact Honest Defense:** You caught a real production optimization detail! Right now line 458 queries `{ auctionId, isActive: true, bidderId: { not: triggerBidderId } }` and prunes below `nextBid` on line 510 in RAM. Adding **`maxAmount: { gte: minNextBid }`** right inside that database `where` clause (or letting insolvent/priced-out proxies mark `isActive: false` promptly) restricts `Maximal Envelope U` strictly to live contenders above `currentPrice + delta`, keeping wallet locks tiny!

### Q99. `[Trap]` "If only ONE Redis Sequencer consumer drains an auction at a time, why waste CPU still locking PostgreSQL rows `FOR UPDATE`?"
**Defense in Depth:** Redis only serializes **bidding endpoint traffic** (`POST /bids/.../stream`). Other endpoints, like a user depositing cash (`wallet/deposit`), settling another winning auction (`endAuction` / `confirmPayment`), or an admin force-closing an item, write directly to PostgreSQL's `Wallet` and `Auction` tables in parallel! Without PostgreSQL `FOR UPDATE`, a user's withdrawal could race directly against the Sequencer worker's escrow hold.

### Q100. `[Trap]` "If you hold `bid:ladder` and emit ONE UI update at the end of the commit, isn't that visually the exact same thing to users as Single-Jump?!"
No! First, the `bid:ladder` JSON payload explicitly carries the entire `steps[]` array of every intermediate bidder, amount, and timestamp (`workers/index.ts` line 713), so the bid-history UI renders the complete accurate ladder without half-committed rollback flicker. Second, auditors, escrow transactions, and fraud pipelines read **real committed `Bid` and `Transaction` rows** from PostgreSQL, which Single-Jump completely deletes (`12.5%`).

### Q101. `[Trap]` "Why discuss shill/fraud detection on Slide 5 when your paper does zero machine learning experiments?"
Section I cites shill detection explicitly as **domain motivation, NOT a claimed contribution**: fraud detectors (`Trevathan & Read`, `Ford et al.`) depend on complete step-by-step increment sizes and inter-arrival timing gaps, which proves mathematically why `O(1)` Single-Jump cannot replace stepwise logging on compliant platforms.

### Q102. `[Trap]` "What if a user submits a bid over `HTTP 202` Sequencer (`bid.sequencer.ts`), gets told 'Accepted', and 300 ms later the worker rejects it for empty balance or stale amount?"
**Exact Code Honesty:** First, `HTTP 202 Accepted` semantically means *"Queued cleanly in order for evaluation"*, never *"Winning bid guaranteed"* (standard in exchange order books). Second, in `bid.sequencer.ts` lines 240 to 244 right now, if `placeBid` throws a permanent business error inside `processEntry`, the worker logs a warning and calls `XACK` cleanly so that doomed bid cannot head-of-line block valid queued offers behind it, and pushes successful outcomes live over Socket.IO (`'bid:new'` / `'bid:ladder'`). Pushing a dedicated per-user `'notification:new'` / rejection socket notice on caught permanent rejections is trivial inside that `catch` block (`notifyUser` already exists!).

### Q103. `[Trap]` "Wait: `bid.sequencer.ts` line 222 calls `placeBid`, which fires `'bid:new'` AND triggers `autoBidWorker` (`'bid:ladder'`). Can a `maxSteps = 100,000` fight STILL hang the Postgres lock if two billionaires both set `10,000,000` vs `9,999,999` with `delta = 1`?"
Yes, without `maxSteps`, two extreme adversarial bids `delta = 1` apart could try 10 million rows! That is why **two real production guards** exist: (1) hardcoded safety bound `Math.min(100000, ...)` (`workers/index.ts` line 501) bounds maximum transaction execution unconditionally; (2) real auction tiers scale `minIncrement` (`delta`) monotonically with item value (`e.g. delta = Rs. 1,000` on a Crore item), keeping practical `K*` small!

### Q104. `[Trap]` "Wait: if your `k6` script scales bids upward (`elapsed * 200`), didn't you run an *unrealistic* auction where nobody outbids nobody with real auto-bids during the throughput test?"
Read `bid-throughput.js` lines 18 to 28 carefully! The `k6` Table I experiment deliberately isolates **concurrent transactional ingestion & lock queueing overhead** (`570` vs `14,626` bids slamming `Auction FOR UPDATE` & `Wallet FOR UPDATE`) with `zero` artificial `HTTP 400` bounce noise, whereas Table II & III explicitly test **multi-proxy ladder contention (`K* = 8` concurrent replays)** for determinism (`1` hash) and log fidelity (`100.0%`). Together both orthogonal test suites isolate locking scale AND ladder correctness without confounding variables.

### Q105. `[Trap]` "Wait: in Table I at `C = 100`, Direct only sent `570` requests in 15s while Sequencer sent `14,626`! Did `k6` cheat by stalling Direct?"
Not at all: `k6` runs `constant-vus` (`100` closed-loop workers)! Each VU cannot send its *next* bid until the server replies to its *previous* bid. Because Direct stalled `~5,772 ms` (`p95`) waiting in Postgres's lock manager (`+ 120` timeout crashes), those 100 VUs could only complete `570` round-trips in 15 seconds, whereas `8.1 ms` Redis responses let those exact same 100 VUs cycle `14,626` requests cleanly!

### Q106. `[Trap]` "Can one bidder exhaust their wallet across TWO different auctions running at the exact same millisecond?"
Let's trace! Suppose Alice has `Rs. 1,500` total cash and holds live proxies of `Rs. 1,500` on BOTH **Auction 1** and **Auction 2** at once:
- Because both auctions lock `Wallet(Alice)` via `Tier 2` `SELECT ... FOR UPDATE`, **zero overdraft can ever occur**: whichever commits second immediately reads updated `heldAmount = 1,500`, sees `available = 0 < req`, deactivates cleanly on that auction, and never lets Alice spend `Rs. 3,000`!
- What IS legitimately listed as **Future Work (Slide 20 / Section VIII)**? **Multi-auction combinatorial budget preference** (letting Alice specify *"prefer Auction 1 over Auction 2 if my Rs. 1,500 runs short"* rather than first-lock-wins!).

### Q107. `[Trap]` "Your benchmarks ran on ONE Windows 11 laptop/PC for 15 seconds (`Section VII-C`). Why should an IEEE panel trust local single-node numbers for a 'Distributed Systems' paper?"
Section VII-C (`Threats to Validity`) discloses this openly without hiding anything! Importantly, single-host testing hurts our **relative speedup ratio conservatively**: on local loopback, Postgres `FOR UPDATE` contention burns `0.1 to 2 ms` RAM locks, whereas across geographically separated cluster nodes (`2PC` network hops), Direct row-lock wait time explodes **super-linearly** (`Bernstein 1987`), while Redis/Kafka partitioned streams remain additive, widening our relative advantage even further in real clusters!

### Q108. `[Trap]` "If you put your whole ladder inside a CockroachDB/Citus stored procedure (`Section VII-B`), don't distributed wallets still cross shards?"
Yes! Cross-shard wallet locks still require one distributed **`2PC` + Raft commit round (`~2 x RTT`)** at transaction start/commit, **NOT `K* x (2 x RTT)`**! Running the ladder in-DB inside a stored procedure collapses `K*` network round-trips down to `1` single round while preserving global deadlock freedom cleanly.

### Q109. `[Trap]` "Did you formally run a model checker like `TLA+` or Alloy on your Redis `PEL` + Postgres failover paths?"
Not yet! We state honestly in Section VIII and **Slide 20 (Future Work)** that current theorems (`Theorems 1 to 3`) are mathematical proofs alongside Jest/integration unit tests and `k6` stress suites; machine-checked **`TLA+`** specification over Redis `PEL` reclaim + PostgreSQL `READ COMMITTED` crash edges is explicitly planned as next research step.

### Q110. `[Trap]` "What if an attacker registers 1,000 fake accounts with `Wallet = Rs. 0` and submits micro-proxies to stall the ladder?"
Two layers block that immediately: (1) endpoint validation checks wallet affordability upfront before admitting manual triggers or active proxies, preventing `balance = 0` spam; (2) any active bidder whose balance later drops below `requiredAvailable` is permanently deactivated (`isActive = false`) on their very first failed rung (`line 541`), never burning iterations twice.

### Q111. `[Trap]` "Wait: what if `bidderId` and `previousWinnerId` are the *same* person increasing their own manual bid in `placeBid()`?"
Look cleanly at `bid.service.ts` lines 86 to 90 and 140 to 159: `if (prev && prev.bidderId !== bidderId) previousWinnerId = prev.bidderId`, keeping `[bidderId]` deduplicated (`1` lock!), then releasing their old manual `heldAmount` before locking the new higher `heldAmount` atomically inside one transaction!

### Q112. `[Trap]` "Does `new Set([...]).sort()` in `workers/index.ts` guarantee zero `FOR UPDATE` self-deadlock if someone triggers an auction they ALSO set an `AutoBid` on?"
Yes! First, line 459 explicitly excludes `triggerBidderId` from `autoBids` (`bidderId: { not: triggerBidderId }`) so you never bid against yourself; second, `new Set([triggerBidderId, ...])` deduplicates IDs so the same wallet is never redundantly re-queried out of order.

### Q113. `[Trap]` "Could `bid.sequencer.ts` `MAXLEN '~' 1000` silently lose messages if someone raises `BID_STREAM_BACKPRESSURE` above 1,000?"
If misconfigured (`threshold >= STREAM_TTL_ENTRIES`), yes, approximate `'~'` trimming in Redis could trim before warning. That is precisely why our default `BACKPRESSURE_THRESHOLD = 750` leaves a full `250`-entry (`25%`) safety buffer below `STREAM_TTL_ENTRIES = 1,000` (`bid.sequencer.ts` lines 53 to 58)!

### Q114. `[Trap]` "In `bid.sequencer.ts` lines 250 to 256, doesn't `redis.scan` (`O(N)` Redis keyspace scan) inside `consumeLoop` ruin `8.1 ms` intake latency when 100,000 keys exist in Redis?"
Remember `blockingRedis` runs `redis.scan` ONLY inside the **background consumer loop**, never inside the HTTP `enqueue` producer (`POST /stream` does `O(1) XLEN + O(1) XADD`), so API intake stays `8.1 ms` regardless! Still, switching the consumer loop from `SCAN` to a clean `SET` of active auction stream keys (`bid.sequencer.ts` line 164 comment!) eliminates background `SCAN` overhead in massive production deployments.

### Q115. `[Trap]` "If a bidder lowers their secret `maxAmount` while leading, or raises it right after losing, could `TightCeiling` go stale mid-tx?"
No! Because editing/canceling an `AutoBid` under `Tier 1` Auction locking serializes behind any active transaction cleanly, `TightCeiling` uses the exact locked snapshot of active proxies throughout that transaction.

### Q116. `[Trap]` "Could two different auctions trigger notifications out of step order cleanly?"
BullMQ `'notifications'` runs concurrency `10` asynchronously off the critical path, whereas the official price ledger (`Bid` table `ctid`) and live auction updates (`'bid:ladder'` with `serverTs` and full ordered `steps[]`) remain strictly in-order!

### Q117. `[Trap]` "What if a user places a bid at `t = endTime - 1ms` and network jitter brings it to PostgreSQL `2 ms` after `endTime`?"
`placeBid` evaluates `now > auction.endTime` inside the `Tier 1` locked Postgres transaction (`bid.service.ts` line 51) and returns clean `HTTP 400 ('Auction has ended')`, enforcing strict authoritative server clock fairness rather than untrusted browser clocks.

### Q118. `[Trap]` "Wait: why did you compare `Single-Jump` and `Recursive` on `8` rungs specifically in Tables II and III? What about `K* = 100`?"
`K* = 8` creates a dense interleaving window long enough that concurrent `40P01` deadlocks and thread scheduling split Naive Recursive runs noticeably (`4 to 8` rows, `3 to 5` SHA-256 hashes), while remaining clean enough to audit row-by-row deterministically. As `K*` climbs to `100`, Naive Recursive failure odds climb dramatically worse while Atomic Ladder stays at `1` commit.

### Q119. `[Trap]` "Could this Atomic Ladder pattern transfer outside consumer auctions cleanly?"
Yes! Any multi-actor discrete escalation protocol needing strict relational audit completeness under bursts, such as B2B reverse procurement auctions, GPU/cloud compute spot clearing, ride-share dynamic bid clearing, or private order-book crossing engines, maps straight onto our Two-Tier Dynamic Lock Envelope + Single-Writer Stream Sequencer architecture.

### Q120. `[Trap]` "Look honestly at every fix in `paper-refinements/open-items.md`. Is there ANY unresolved weakness left you must admit openly?"
Every item (`ITEM-01`..`ITEM-08`) is cleanly addressed in both code and camera-ready text (`Theorem 2` induction, hotel-hold escrow invariance, `O(1)` DB writes per step, `HTTP 202` vs `201` honest table split, `570 vs 450` drop transparency, `sim:ladder` reproducibility, and Citus/CockroachDB `2PC` stored-proc analysis). The three honest boundaries we highlight transparently on Slide 20 are: single-host empirical measurements, multi-auction combinatorial preference budgeting, and formal `TLA+` model-checking of failover edges.
