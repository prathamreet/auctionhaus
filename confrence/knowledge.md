# Complete Technical Master Guide (Plain-English Edition): Atomic Ladder Execution

**Paper:** *Atomic Ladder Execution: A Serializable Protocol for Concurrent Proxy Bidding in Real-Time Auction Platforms*  
**Venue:** 5th IEEE ICDDS 2026 | Paper ID 1255  
**Authors:** Asha Joseph, Pratham Reet, Nitin A. Rane, Reeshav Sinha, Om Ji Rao (NHCE Bengaluru)  
**Companion Deck & Prep:** [Atomic_Ladder_ICDDS2026_Final.pptx](file:///e:/project/auctionhaus/confrence/Atomic_Ladder_ICDDS2026_Final.pptx) | [icdds-ppt-readout.md](file:///e:/project/auctionhaus/confrence/icdds-ppt-readout.md) | [icdds-panel-100-qna.md](file:///e:/project/auctionhaus/confrence/icdds-panel-100-qna.md)

> **Purpose of This Document**  
> Read this once tonight or tomorrow morning and you will understand **every piece of math, PostgreSQL locking, TypeScript code logic, benchmark engineering, and peer-review fix** behind our research paper, translated into clear everyday language you can explain to anyone without getting stuck.

---

## 0. The 60-Second Cheat Sheet

If a panelist stops you in the hallway and asks what your paper actually does:

1. **The Situation:** In a real-money online auction (`AuctionHaus`), shoppers can either click manually or leave secret automated ceilings (`AutoBid`). When a late bid arrives, those bots must counter-bid each other step by step.
2. **The Trap:** Every team falls into one of two broken patterns. Either they use a **Math Shortcut** (jump straight to the final price, deleting `87.5%` of bid history) or a **Code Loop** (call `placeBid()` repeatedly in code, causing `40P01` database deadlocks and leaving partial broken histories).
3. **Our Solution (`Atomic Ladder Execution`):** Lock the auction first (`Tier 1`), discover all active bidders inside, lock their wallets strictly alphabetically `A-to-Z` (`Tier 2`), walk every valid price step safely inside **one atomic PostgreSQL transaction**, update `Auction` once, and push **one** WebSocket batch event (`bid:ladder`).
4. **The Flash-Crowd Turbocharger:** Putting a lightweight **Redis Stream Sequencer** in front lets `100` simultaneous users get an `8.1 ms` boarding pass (`HTTP 202`) while one calm background worker commits sequentially into Postgres at **`182.4 bids/sec`** (`6.1x` higher real durable disk throughput with zero timeouts).
5. **The Proof:** `100.0%` audit log completeness (`8/8` rows), `1` identical SHA-256 hash across every concurrent replay (`vs. 3 to 5` in loops), and `10x` lighter live spectator network traffic (`200 vs. 2,000` frames).

---

## Chapter 1: Domain Basics, Proxy Rules & Money Safety

### 1.1 The Three Auction Types in AuctionHaus
Why does `processAutoBidLadder` check `auction.type === AuctionType.ENGLISH` upfront?
- **English Auction:** Ascending live auction. Starts low, climbs by minimum increments (`minIncrement`, called `delta`), highest bid when timer ends wins. **Only English auctions run the Atomic Ladder.**
- **Dutch Auction:** Price drops or waits for first acceptance (`bid === currentPrice`). The moment someone clicks accept inside `placeBid()` (`bid.service.ts`), the auction ends and settles immediately in that same transaction (`status = ENDED`, `WON`). No ladder needed.
- **Sealed-Bid Auction:** Secret bids above `startingPrice`. `Auction.currentPrice` intentionally stays frozen at starting price until reveal so secret bids never leak via public UI or WebSockets (`auction:state`). No ladder needed.

### 1.2 What Is Proxy Bidding (`AutoBid`)?
Instead of forcing users to stare at their screens for hours, they deposit money into a **Wallet** and register an `AutoBid` record `(userId, auctionId, maxAmount)` with a private ceiling `M_i`. If an item sits at `Rs. 1,000` and Alice wants to pay up to `Rs. 1,500`, she sets `maxAmount = 1500`. She only wants to pay as little as necessary to beat the next highest buyer.

### 1.3 Second-Price Equilibrium on a Discrete Grid (`Vickrey` + `delta`)
In Nobel laureate William Vickrey's second-price auction theory, the winner with highest valuation `M_(1)` should pay roughly what second place `M_(2)` forced them to pay.

Real online auctions cannot jump to odd decimal amounts like `Rs. 1,250.01`; valid bids must land on discrete steps of `delta` (`minIncrement`, say `Rs. 100`). To defeat a runner-up whose secret limit is `M_(2)`, the winner must reach the smallest valid grid step strictly above `M_(2)`:
- **Step 1 (Snap runner-up down to grid):** Take `M_(2)` rounded down to the nearest multiple of `delta`. Example: if `M_(2) = 1,250` and `delta = 100`, rounding down gives `1,200`.
- **Step 2 (Add one increment to knock them out):** `1,200 + 100 = 1,300`.
- **Step 3 (Never exceed the winner's own limit):** Pick the smaller of `#1`'s budget `M_(1)` and `1,300`.
  - Formula in plain words: **`P* = smaller of (Highest Ceiling, Step Just Above Runner-Up)`**.

**Three Crucial Edge Cases Panelists Test You On:**
1. **Alice `1,500` vs Bob `1,250` (`delta = 100`, start `1,000` held by Alice):**  
   - Rung 1 (`1,100`): Bob takes lead, Alice refunded `1,000`.
   - Rung 2 (`1,200`): Alice re-enters, Bob refunded `1,100`.
   - Rung 3 (`1,300`): Bob's `1,250` is too small for `1,300`, so Bob drops out. Alice already holds `1,200`, steps one more notch to `1,300`, and wins at exact fair price **`Rs. 1,300`**.
2. **What if Bob entered a clean grid number `1,300` (`Alice = 1,500`)?**  
   At `1,300`, Bob can afford `1,300` too! Knocking out `1,300` forces Alice to bid **`1,400`** (`floor_100(1,300) + 100 = 1,400`).
3. **Exact Tie (`Alice = 1,500`, `Bob = 1,500`):**  
   Whoever registered their proxy earlier (`ORDER BY maxAmount DESC, createdAt ASC` in `workers/index.ts`) holds priority! Price climbs step by step until hitting `1,500`, where neither can bid `1,600`. Deterministic timestamp ordering ensures identical tie outcomes every time.

### 1.4 The Hotel-Card-Hold Escrow Model (Fixing Double-Charge Bug `ITEM-03`)
Think about how a hotel security deposit works on a credit card:
- **`wallet.balance`:** Total cash deposited in your account (`Rs. 5,000`). **This never changes when placing or outbidding active bids.** It only decreases when an auction finally ends and settles payment to the seller!
- **`wallet.heldAmount`:** Money temporarily frozen as escrow across active auctions (`held = 0 -> 1,100 -> 0`).
- **`available cash`:** Always computed as `balance - heldAmount`.

**The Bug Caught During Review (`ITEM-03`):** Earlier prototype math accidentally subtracted bid amounts from `balance` *while also* adding them to `heldAmount`, shrinking `available = balance - heldAmount` twice (`2x` over-deduction)! Today both `placeBid()` (`bid.service.ts`) and `processAutoBidLadder()` (`workers/index.ts`) touch **only `heldAmount`**, guaranteeing an ironclad conservation law at every instant:
> **At every instant on Auction A, the sum of all active users' `heldAmount` on A equals A's `currentPrice` (until final close settlement).**

---

## Chapter 2: Why Two Obvious Industry Designs Break (The Trilemma)

Platforms want three guarantees simultaneously:
1. **Audit Log Fidelity:** Save every intermediate bid increment cleanly in SQL (`100.0%`).
2. **Safety & Determinism:** Zero database deadlocks (`40P01`), zero lost money, identical replay hashes (`1 SHA-256`).
3. **Concurrency Speed:** Sustain heavy bursts (100 simultaneous bidders) without request timeouts.

| Approach | How It Works | Fidelity | Safety / Determinism | Why It Fails in Practice |
| :--- | :--- | :--- | :--- | :--- |
| **1. Math Shortcut** (`Single-Jump`) | Evaluates `P*` in memory, writes 1 row at `Rs. 1,300` | **`12.5%`** (`1/8` rows) | `1` hash (if isolated), races mid-flight | Erases 7 out of 8 rows, blinds downstream fraud/shill detectors needing increment size & alternation cadence, and races against late proxies unless locked. |
| **2. Code Loop** (`Naive Recursive`) | Loops `placeBid()` in app code step-by-step | **`78.8%`** (`4 to 8` rows) | **`3 to 5` random hashes** / 5 runs | Threads lock wallets in opposite directions (`40P01` deadlocks), nested Prisma calls tangle rollbacks, repeated network hops tank throughput, and partial ladders leak half-written rows. |
| **3. Fake UI Animation** | Saves 1 SQL row, animates steps in React | Fake in RAM | `0%` audit proof | Refreshing the browser or restarting the server erases fake steps; financial ledgers never see them. |
| **4. Atomic Ladder + Sequencer** | Redis gate -> A-to-Z Lock Envelope -> 1 SQL commit -> `bid:ladder` | **`100.0%`** (`8/8` rows) | **`1` exact hash**, `0` deadlocks | Satisfies all 3 goals together and delivers **`6.1x` more durable commits/sec** (`182.4` vs `30.0` bids/s). |

---

## Chapter 3: Database Locking & Isolation (Explained Without Jargon)

### 3.1 What `SELECT ... FOR UPDATE` Actually Does
Normally, reading a row in SQL is like looking through a bakery window: 10 people see the same last cake at once and all try to buy it. Adding `FOR UPDATE` puts a **"Reserved by Cashier #1"** sign on that exact row inside the database until Cashier #1 hits `COMMIT` or `ROLLBACK`.

### 3.2 Why `READ COMMITTED + FOR UPDATE` Beats `SERIALIZABLE` & `OCC`
Panelists often ask: *"PostgreSQL has a `SERIALIZABLE` mode. Why didn't you just use that?"*
Here is the exact reason:
1. **`SERIALIZABLE` (SSI) = Optimistic Referee:** Postgres lets 100 transactions run in parallel freely, then detects conflicts at commit time and blows a whistle (`SQLSTATE 40001`), forcing callers to roll back and retry! On one hot item with `100` concurrent bids, 99 transactions hit `40001` retry storms at once.
2. **Optimistic Concurrency Control (`OCC`, version column):** All 100 threads scan auto-bid pools and execute entire ladders, only for 99 to throw away their work at `COMMIT` because `version` changed (`99%` wasted work).
3. **`READ COMMITTED` + `FOR UPDATE` = A 1-ms Turnstile Line:** Waiters pause briefly at the lock on `Auction A` *before* reading `currentPrice`. The moment Transaction 1 commits (`1,100`), Postgres's lock manager **automatically re-fetches the brand-new committed row version** of `Auction A` before handing the lock to Transaction 2 (`tuple re-fetch rule`). Transaction 2 reads `1,100`, makes the right decision immediately, and succeeds on **Try #1 with zero retries**.

*(Wait: why not `pg_advisory_xact_lock` instead? Because PostgreSQL advisory locks only lock a bare abstract number in memory: they do NOT trigger automatic fresh row re-reads on `Auction` or `Wallet`, nor integrate with row foreign keys!)*

### 3.3 Why Textbook Sorted Locking Wasn't Enough -> Two-Tier Lock Hierarchy
Standard 1992 Gray & Reuter locking assumes you know every account ID *before* starting the transaction (e.g., transfer `$50` from Account `X` to `Y`).

**The Auction Twist:** When Alice bids on `Auction 1`, we have **no idea** which secret active proxy bots are waiting inside `Auction 1` until *after* we open and read `Auction 1`!

If Thread 1 manually locks `Alice`, sees `Bob`, and tries to lock `Bob`, while Thread 2 manually locks `Bob`, sees `Alice`, and tries to lock `Alice`: **instant `40P01` deadlock.**

**Our Two-Tier Solution (Implemented identically in `bid.service.ts` and `workers/index.ts`):**
- **Tier 1 (Lock the Room First):** `SELECT id FROM auctions WHERE id = ${auctionId} FOR UPDATE`. Nobody else can insert bids, buy now, end the auction, or touch this item while we hold it. The guest list inside freezes.
- **Inspect Dynamic Participants (`Maximal Envelope U`):** Collect `{ triggerBidderId, ...activeAutoBidders }`, deduplicate via `new Set(...)`, and sort strictly ascending alphabetically (`.sort()` -> lexicographical `userId ASC`).
- **Tier 2 (Lock Wallets Strictly A-to-Z):** Lock every wallet in `U` one by one in ascending alphabetical order (`SELECT id FROM wallets WHERE "userId" = ${uid} FOR UPDATE`).
- **Global Consistency Rule:** **Every** mutating endpoint across AuctionHaus (`placeBid`, `processAutoBidLadder`, `buyNow`, `endAuction`, `confirmPayment`, `withdraw`) obeys `Auction -> Wallets(A-to-Z)`.
- **Cross-Auction Safety Check:** What if `Auction 1` and `Auction 2` run in parallel on two CPU cores and *both* involve Alice and Bob? Both grab their respective non-conflicting Auction locks cleanly (`Auction 1` vs `Auction 2`), and then **both** must ask for `Wallet(Alice)` *before* `Wallet(Bob)`! Whichever finishes `Alice` first finishes `Bob` cleanly. Zero reverse wait arrows (`Auction < Wallet_A < Wallet_B < ...`). Unrelated auctions with disjoint users stay completely parallel!

---

## Chapter 4: Inside the Engine (`bid.service.ts` + `workers/index.ts`)

### 4.1 Real Code Execution Flow (How Paper & Repo Connect)
In the IEEE paper's system model (`Algorithm 1`), `ResolveAutoBids` logically succeeds `PlaceBid` on the auction lock. In our production TypeScript backend:
1. A human bid hits `placeBid()` (`back/src/modules/bidding/bid.service.ts`). Inside one Prisma interactive transaction (`$transaction`), it acquires Tier 1 `Auction` lock -> checks status (`ACTIVE`, `now <= endTime`, seller guard, min increment using exact `Decimal` arithmetic from `lib/decimal.ts`) -> acquires Tier 2 `Wallet` locks (`bidderId` and `previousWinnerId` sorted A-to-Z) -> releases previous winner's `heldAmount` -> adds `heldAmount` for the manual bidder -> writes the `WINNING` `Bid` -> updates `Auction.currentPrice` -> checks **Anti-Sniping once** (`now >= endTime - antiSnipingMins * 60_000` emits `'auction:extended'`).
2. **Post-Commit Side Effects (Only after Postgres commits cleanly):**
   - Feeds `FraudEngine.getInstance().onBid(...)` fire-and-forget.
   - Enqueues BullMQ job `autoBidQueue.add('process-ladder', { auctionId, triggerBidderId })`. Why post-commit? So a failed/rolled-back manual transaction never spawns phantom auto-bid ladder work!
3. The background `autoBidWorker` (`workers/index.ts`, concurrency `5`) executes `processAutoBidLadder(auctionId, triggerBidderId)`, which implements **Algorithm 1**:

### 4.2 Every Subtle Bug & Guard Inside `processAutoBidLadder`
Walk through the exact lines in `back/src/workers/index.ts` (lines 415 to 637):

1. **Snapshot Gate (Lines 417 to 447):** Locks `Auction` first (`FOR UPDATE`), checks `status === ACTIVE`, checks `Date.now() <= endTime` (stops race against BullMQ `end-auction` job closing the item!), checks `type === ENGLISH`. Importantly, **`endTime` is NOT extended inside the ladder loop** (`Phase E4`): 10 automated steps share the trigger bid's single wall-clock instant so two bots can never loop anti-sniping forever.
2. **Deterministic Tie-Breaking (Lines 453 to 461):** Queries active proxies (`bidderId !== triggerBidderId`) ordered deterministically by `[{ maxAmount: 'desc' }, { createdAt: 'asc' }]` so ties always pick the earlier bidder across PostgreSQL query plans.
3. **Maximal Wallet Locking (Lines 467 to 472):** `Array.from(new Set([triggerBidderId, ...autoBids.map(a => a.bidderId)])).sort()` -> locks every involved wallet `FOR UPDATE` upfront! *(Note: even `triggerBidderId` is locked because their manual hold may get refunded on Step 1!)*
4. **Tight Runner-Up Bound & Loop Cap (Lines 497 to 501):**
   - `highestMax = autoBids[0].maxAmount`
   - `runnerUpMax = autoBids.length > 1 ? autoBids[1].maxAmount : cur`
   - `gridCeiling = floor(runnerUpMax / inc) * inc + inc`
   - `tightCeiling = min(highestMax, gridCeiling)`
   - `maxSteps = clamp(ceil((tightCeiling - cur) / inc), 0, 100000)`  
   Why the `100000` cap? Even if two billionaires put `10,000,000` and `9,999,999` with `delta = 1`, a single SQL transaction can never spin past `100,000` steps.
5. **Non-Destructive Pool Filter Fix (`ITEM-01`, Lines 507 to 516):**
   - *Old buggy code:* `pool = pool.filter(ab => ab.maxAmount >= next && ab.bidderId !== curWinner)` -> permanently erased Alice the moment she won Step 1, so she couldn't counter-bid Bob on Step 2!
   - *Current clean code:* Only permanently prune proxies priced out (`maxAmount >= nextBid`), then use **`pool.find(ab => ab.bidderId !== curWinnerUserId)`** to temporarily skip the current leader without deleting them from `pool`!
6. **Decisive Final Rung (`req = delta` vs `nextBid`, Lines 520 to 539):**
   - Imagine Alice leads at `1,200` (`heldAmount = 1,200`, `balance = 1,350`, `available = 150`), and Bob capped at `1,250` drops out at `1,300`.
   - `challenger` is null, `pool[0].bidderId === curWinnerUserId` (Alice!), and `1,300 <= tightCeiling`, so Alice steps to the Decisive Final Rung.
   - How much free cash does Alice need? Her `1,200` hold is immediately released (`heldAmount: { decrement: curWinningAmount }`) and `1,300` is locked, a net addition of just **`+100` (`nextBid - curWinningAmount`, i.e., `delta`)**! So checking `available >= 100` (`150 >= 100`) passes cleanly! Without that net-increment check, asking for `1,300` (`150 < 1,300`) would wrongly mark Alice insolvent!
7. **Insolvency Retry Same Target (`Lines 539 to 547`):**
   - If a bidder runs short (`available < requiredAvailable`), we set `autoBid.isActive = false`, drop them from `pool`, and run `continue` **before incrementing `cur`**. The next loop iteration tries the exact same `nextBid` with the next candidate, guaranteeing zero numeric gaps (`Theorem 1`).
8. **Single Atomic Commit + One WebSocket Event (`Phase E1`, Lines 629 to 723):**
   - Updates `Auction.currentPrice` **once** after the loop finishes.
   - Outside the transaction, emits **one** `'bid:ladder'` socket payload carrying all `steps[]`, `finalPrice`, `lastBidId`, and `serverTs` (authoritative clock matching `FraudEngine`'s `BidEvent.ts`). Cuts 10 events x 200 spectators (`2,000` frames) cleanly down to `1 x 200` (`200` frames = `10x` reduction) and eliminates repeated TanStack Query refetches!

---

## Chapter 5: The Mathematical Proofs (Plain-English Version)

Reviewer #3 grilled our proofs during review (`open-items.md`). Here is exactly how all 4 Theorems / 5 Properties work in plain logic:

- **Property P1 (Log Fidelity, Theorem 1):** Every iteration only increases `cur` *after* inserting a verified `Bid` row at `nextBid`. Failed solvency runs `continue` without advancing `cur`. Because all inserts happen sequentially inside one Postgres transaction, even though PostgreSQL's `CURRENT_TIMESTAMP` freezes wall-clock `createdAt` inside a single tx, PostgreSQL assigns strictly increasing **physical heap tuple identifiers (`ctid`)** to every inserted row. So row sequence `(1, 2, ..., K)` matches prices `(p0 + delta, ..., P*)` `1-to-1` with zero gaps.
- **Property P2 (Discrete Vickrey Equivalence, Theorem 2, fixed via `ITEM-02`):** Proved via **alternating mathematical induction**:
  - *Base case:* If no proxy beats `p0 + delta`, trigger wins at `p0 = P*`. If only `#1` beats it, `#1` steps once and wins.
  - *Inductive step:* While price is still below `#2`'s limit, both `#1` and `#2` outrank `#3, #4, ...` (`min(M_(1), M_(2)) >= M_(j)`), and requiring `candidate != curWinner` guarantees `#1` and `#2` strictly bounce the baton back and forth by `+ delta` per step. *(Earlier buggy drafts said step `k` held the `k`-th largest bidder; we corrected that via `ITEM-02` to strict alternation between `#1` and `#2`!)*
  - *Termination:* Once `nextBid > M_(2)`, `#2` drops out forever. Either `#1` takes `P*` directly over `#2`, or if `#1` held the previous rung `< P*`, the Decisive Final Rung steps `#1` once more onto exact `P*`.
- **Properties P3 & P4 (Serializability & Deadlock Freedom, Theorem 3):** Every writer locks `Auction` first (total serial order across commits on that item -> conflict-equivalent serial schedule `P3`), then acquires involved wallets in strict ascending `userId` order (`Auction < Wallet A < Wallet B -> cycle-free graph -> deadlock-free P4` by Gray & Reuter 1992).
- **Property P5 (Bounded Work, Equation 2 & `ITEM-04`):** Loop steps `K*` scale strictly with runner-up limit `M_(2)` (`ceil((min(M_(1), floor(M_(2))_delta + delta) - p0) / delta)`), NEVER chasing a `Rs. 10,000` or `Rs. 10,000,000` `#1` budget once `#2` quits! Cost breakdown: sorting active proxies runs **once** upfront (`O(|P| log |P|)` in RAM, `< 0.2 ms`); each iteration scans small RAM `pool` (`O(|P|)`) and executes **constant `O(1)` SQL writes** (`1` Bid insert + at most `2` Wallet updates, fixing an old `ITEM-04` draft typo that wrongly wrote `O(|P|)` DB writes!), totaling `O(K*)` rows in one commit.

---

## Chapter 6: Scaling Flash Crowds (Redis Stream Sequencer & Benchmarks)

Even with zero deadlocks, if `100` concurrent web threads slam `SELECT ... FOR UPDATE` on one single auction row simultaneously, threads clog up the PostgreSQL connection pool and wait in OS lock queues until `21%` of requests time out (`120 / 570` failed bids!).

### 6.1 How the Express Gate Works (`back/src/modules/bidding/bid.sequencer.ts`)
1. **Producer (`POST /api/bids/auctions/:id/stream`):** Checks queue depth with `O(1)` `XLEN` (`auction:{auctionId}:bids`). If `currentLen >= 750` (`BACKPRESSURE_THRESHOLD`), emits `'bid:backpressure'` to `'admin:fraud'` and returns clean **`HTTP 503`** *before* Redis `MAXLEN ~ 1000` (`STREAM_TTL_ENTRIES`) can silently drop older unread bids! Otherwise runs `XADD` appending `{ bidderId, amount, ts }` in **`8.1 ms`** and returns **`HTTP 202 Accepted`**.
2. **Why `blockingRedis = redis.duplicate()` Was Crucial (Lines 146 to 152):** `ioredis` sends commands sequentially per TCP socket. When our first consumer called `XREADGROUP BLOCK 2000` on the *same* shared `redis` socket as producers, every new `XADD` paused up to 2 seconds waiting on idle consumer polls! Giving the blocking consumer its own `redis.duplicate()` connection decoupled reads from writes immediately.
3. **Consumer (`XREADGROUP GROUP bid-processors worker-{pid} COUNT 10 BLOCK 2000`):** Drains sequentially per auction and calls `placeBid()`, pushes Socket.IO `'bid:new'` (and bullmq triggers `'bid:ladder'`), then calls `XACK`. On permanent validation failure (e.g., stale bid or empty wallet), logs warning and calls `XACK` so a doomed entry never jams the line behind it.

### 6.2 Verified Benchmark Numbers (`paper/auto-bid-ladder.tex` Tables I, II, III)
Run on **PostgreSQL 15 + Redis 7 (Windows 11 host)** for **15s** per level using `k6` (`packages/simulator/k6/bid-throughput.js` via `npm run sim:ladder`), `p0 = Rs. 1,000`, `delta = Rs. 100`, `Rs. 10^8` wallet balances:

| Concurrency `C` | Pipeline Mode | Completion Rule | Total Reqs (15s) | Accepted Bids | Throughput (`bids/s`) | `p95` Latency |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| **`1`** | Direct (`FOR UPDATE`) | Sync WAL (`HTTP 201`) | `53` | `53` | `3.5` | `236 ms` |
| **`1`** | Sequencer Ingress | Redis Append (`HTTP 202`) | `86` | `86` | `5.7` | `134 ms` |
| **`1`** | Sequencer Persist | Async DB Commit | `-` | `86` | `5.7` | `142 ms` |
| **`10`** | Direct (`FOR UPDATE`) | Sync WAL (`HTTP 201`) | `143` | `143` | `9.5` | `1,284 ms` |
| **`10`** | Sequencer Ingress | Redis Append (`HTTP 202`) | `1,392` | `1,392` | `92.8` | `48 ms` |
| **`10`** | Sequencer Persist | Async DB Commit | `-` | `1,392` | `89.2` | `165 ms` |
| **`100`** | Direct (`FOR UPDATE`) | Sync WAL (`HTTP 201`) | `570` | `450` (`120` failed!) | `30.0` | `5,772 ms` |
| **`100`** | Sequencer Ingress | Redis Append (`HTTP 202`) | `14,626` | `14,626` (`0` failed!) | `975.0` | `8.1 ms` |
| **`100`** | **Sequencer Persist** | **Async DB Commit** | `-` | **`14,626`** | **`182.4` (`6.1x`)** | **`410 ms` (`14.1x` lower)** |

**Why the `k6` Formula Time-Scales Bids (`bid-throughput.js` line 113):**
`amount = data.base + data.inc + (elapsed * 200) + __VU`  
Without time-scaling, `99` out of `100` identical concurrent bids would immediately bounce off validation (`HTTP 400: Minimum bid is X`), tricking a naive benchmark into measuring fake fast `400` rejections instead of real `FOR UPDATE` locking and WAL disk writes! And for saturation tests we disabled artificial rate gates (`RATE_LIMIT_MAX=100000000`, `BID_STREAM_BACKPRESSURE=100000`) to measure raw Postgres vs Redis+Worker drain cleanly.

**Determinism & Log Fidelity (5 concurrent `K* = 8` replays, Tables II & III):**
- **Single-Jump:** `1` row (`12.5%` fidelity), `1` SHA-256 hash.
- **Naive Recursive:** `4 to 8` rows (`78.8%` fidelity), **`3 to 5` unpredictable hashes**.
- **Atomic Ladder:** **`8` rows (`100.0%` fidelity), `1` exact SHA-256 hash every run**.

---

## Chapter 7: Resilience, Cluster Scale & Honest Limitations

1. **Worker Crash Recovery (`PEL` + `XACK` + Idempotency):** Redis moves every entry read via `XREADGROUP` into its **Pending Entries List (`PEL`)** until the worker calls `XACK` *after* PostgreSQL commits cleanly. Un-acknowledged bids survive worker restarts cleanly, and BullMQ job redelivery is idempotent because re-running an already resolved price ladder exits cleanly with `0` rows. For durable queue storage against Redis server crashes, production deploys use Redis **AOF (`appendonly yes`)** + Sentinel/Replication.
2. **Multi-Node Cluster Scale (`Section VII-B`):**
   - **Partitioned Streams:** Route by `hash(auctionId)` across Kafka or Redis Cluster partitions so unrelated auctions scale linearly across workers with zero cross-lock waits.
   - **Distributed SQL (`Citus / CockroachDB`):** Universal `Auction -> Wallets(A-to-Z)` lock hierarchy keeps distributed deadlocks impossible. Cross-node `2PC` over Raft adds `2 x RTT` overhead, so moving Algorithm 1's ladder loop into a **PL/pgSQL stored procedure** pays `2PC` **once** for the entire `K*`-step transaction instead of per rung!
3. **Threats to Validity & Honest Scope:** Evaluated on one Windows 11 host. On geographically distributed clusters, synchronous row lock contention amplifies network RTT super-linearly while queued admission stays additive, making Sequencer gains even larger in multi-node clusters.
4. **Three Future Directions:** (a) Multi-auction combinatorial shared-wallet allocation (current `FOR UPDATE` prevents overdrafts on shared wallets cleanly, leaving user preference prioritization as future work), (b) formal machine-checked **TLA+** proofs over Redis `PEL` + `READ COMMITTED` failover edges, and (c) multi-region CockroachDB / Kafka benchmarks.
