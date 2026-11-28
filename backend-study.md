# AuctionHaus Backend Architecture & Research Study Guide

This document is the comprehensive technical, conceptual, and empirical study guide for AuctionHaus. It covers the end-to-end backend architecture, the Three Auction Paradigms, the Two-Tier Concurrency Discipline, the Atomic Bid Ladder Protocol (Paper ID 1255), the empirical k6 benchmarks, the Streaming Graph Fraud Engine, and anticipated examination questions.

---

## 1. Executive Summary: The 30-Second Elevator Pitch

> "AuctionHaus is a high-concurrency auction engine engineered to bridge economic auction theory with ACID relational durability and distributed stream processing. While commercial platforms like eBay use single-jump approximations that discard intermediate bids to save database writes, we invented and implemented the **Atomic Ladder Execution Protocol**. This protocol resolves multi-agent proxy bids within a single database transaction, preserving 100% auditable log fidelity while guaranteeing mathematical deadlock freedom via a two-tier global lock hierarchy. We paired this with an event-sourced Redis Stream sequencer that sustains 975 bids/second at 8.1 ms latency, and an in-memory bipartite bid graph that extracts 5 streaming behavioral features to detect shill bidding in sub-millisecond execution."

---

## 2. System Architecture & Topology

### 2.1 Monorepo & Technology Stack
* **Runtime & HTTP Layer**: Node.js 20+, Express 4, TypeScript 5.
* **Relational Storage & Schema**: PostgreSQL 15/16 interfaced via Prisma ORM 5.22.
* **In-Memory Cache & Message Broker**: Redis 7.
* **Asynchronous Queue Engine**: BullMQ 5 backed by Redis (isolated connection pools for workers and schedulers).
* **High-Throughput Stream Ingestion**: Redis Streams (`XADD`, `XREADGROUP`, consumer groups).
* **Real-Time Push Gateway**: Socket.io 4 clustered with `@socket.io/redis-adapter` for multi-node event broadcasting.

### 2.2 Domain Entities & Schema Design (`schema.prisma`)
The platform revolves around 10 relational models:
* `User`: Credentials, RBAC (`USER` vs `ADMIN`), suspension status.
* `Wallet`: Equity store tracking `balance` (total funds) and `heldAmount` (encumbered escrow).
* `Transaction`: Double-entry financial audit ledger (`DEPOSIT`, `WITHDRAWAL`, `BID_HOLD`, `BID_RELEASE`, `PAYMENT`, `REFUND`).
* `Auction`: Carries format parameters, current price, reserve price, buy-now price, time bounds, anti-sniping duration, and status transitions (`PENDING`, `ACTIVE`, `ENDED`, `CANCELLED`).
* `Bid`: Individual bid rungs recording amount, bidder, auto-bid flag, and status (`WINNING`, `OUTBID`, `WON`, `LOST`).
* `AutoBid`: Delegated proxy ceiling ($M_i$) per user-auction pair.
* `Settlement`: Idempotent record preventing double-payment upon auction completion.
* `FraudFlag`: Persisted fraud detection incidents with behavioral feature snapshots.
* `WatchlistItem` & `Notification`: User alerting and live interest tracking.

---

## 3. The Three Auction Paradigms

AuctionHaus implements three distinct auction models, each with specialized transaction semantics:

### 3.1 English Auction (Ascending Open-Cry)
* **Mechanics**: Bids must satisfy $p_{\text{new}} \ge p_{\text{current}} + \delta_{\min}$. The highest accepted bid becomes `WINNING`.
* **Anti-Sniping Dynamic Extension**:
  * Prevents last-second bot manipulation ("sniping").
  * If a valid bid arrives within the final $N$ minutes (e.g. 5 minutes) of `endTime`, the deadline is automatically extended by $N$ minutes.
  * Emits `auction:extended` via WebSockets to synchronize client countdown timers.
* **Buy-Now Option**: An optional ceiling price. Bypasses the bidding ladder, immediately executes atomic seller settlement, and marks the auction `ENDED`.

### 3.2 Dutch Auction (Descending Automated Ticker)
* **Mechanics**: The price starts high and automatically decrements on a fixed interval (`dutchInterval`, e.g. 60 seconds) by a fixed step (`dutchPriceStep`, e.g. ₹2,000).
* **Scheduler Worker (`dutch-auction` queue)**:
  * A recurring BullMQ repeatable job fires `drop-price`.
  * Computes $p_{\text{new}} = \max(0, p_{\text{current}} - \text{step})$.
  * If the price drops below the optional `reservePrice` or hits zero, the auction closes unsold.
  * Checks for pre-registered auto-accept thresholds.
* **Instant Clearing & Immediate Settlement**:
  * The first bidder to click "Accept" immediately wins the auction.
  * In the exact same transaction, the auction is marked `ENDED` and seller escrow settlement (`settleWithinTx`) is executed immediately, rather than waiting for an asynchronous closing job.

### 3.3 Sealed-Bid Auction (First-Price Blind Tender)
* **Mechanics**: Bidders submit secret bids above `startingPrice`. Bids remain completely hidden until `endTime`.
* **Privacy Invariant**:
  * In `placeBid`, `auction.currentPrice` **remains frozen** at `startingPrice`.
  * Updating `currentPrice` would leak the highest private bid to other users via API responses and socket broadcasts.
* **Atomic Batch Refund Protocol**:
  * At close, the auction flips to `ENDED` and identifies the single highest bidder.
  * All losing bidders must be refunded their escrow holds.
  * To prevent partial-commit failure, non-winning bids are filtered by `refundedAt IS NULL` and refunded inside an atomic transaction with `BID_RELEASE` ledger entries, stamping `refundedAt = now()`.

---

## 4. Concurrency Discipline & Financial Ledger

### 4.1 Decimal Money Arithmetic
* **Floating-Point Hazard**: Standard JavaScript numbers are IEEE 754 double-precision floats, subject to binary rounding errors (e.g. `0.1 + 0.2 = 0.30000000000000004`). In financial platforms, this creates balance drift and audit failures.
* **Implementation**: All financial fields in PostgreSQL use `Decimal(12,2)`. In TypeScript, all calculations are wrapped in `Decimal.js` via the `D()` constructor, `neg()`, and `serializeMoney()`. No floating-point arithmetic is permitted in the financial path.

### 4.2 Escrow Hold & Settlement Lifecycle
AuctionHaus uses a two-phase escrow ledger:
1. **Equity Separation**:
   * `balance`: Total deposited funds belonging to the user.
   * `heldAmount`: Funds temporarily encumbered for active bids.
   * Spendable balance: $\text{available} = \text{balance} - \text{heldAmount}$.
2. **Placing a Bid**: Increments `heldAmount` by bid amount. `balance` is not decremented yet. Records a `BID_HOLD` transaction.
3. **Being Outbid**: Decrements `heldAmount` by previous bid amount. Records an idempotent `BID_RELEASE` transaction.
4. **Winning Settlement (`settleWithinTx`)**:
   * Atomically decrements winner's `heldAmount` and `balance`.
   * Increments seller's `balance`.
   * Inserts a `Settlement` record (`WON_AUCTION` or `DIRECT_SALE`). Unique index on `auctionId` ensures double-payment is physically impossible on worker retries.

### 4.3 Two-Tier Global Lock Hierarchy (Deadlock Freedom)
To prevent circular wait-for deadlocks between concurrent manual bids, proxy workers, buy-now requests, and settlement routines, every database write operation obeys a strict universal lock ordering:

```
[Tier 1: Acquire Auction Row Lock FOR UPDATE]
                   │
                   ▼
[Tier 2: Acquire Participant Wallets FOR UPDATE (Ascending Lexicographical userId Order)]
```

* **Mathematical Guarantee**: By Gray and Reuter (1992), if all concurrent platform writers acquire resources in a universal acyclic total order, wait-for cycles are mathematically impossible.
* **Example**: If User A (`"usr_1"`) and User B (`"usr_2"`) place bids against each other at the exact same millisecond:
  * Both transactions must acquire the auction lock first. Only one succeeds; the second blocks.
  * When updating wallets, both transactions sort user IDs: `["usr_1", "usr_2"]`.
  * Because both lock User 1 before User 2, deadlocks cannot occur.

---

## 5. The Research Core: Atomic Bid Ladder Protocol (Paper ID 1255)

### 5.1 The Architectural Trilemma
In English auctions with proxy bidding (users delegate private valuation ceilings $M_i$), platforms encounter three choices:

1. **Single-Jump Evaluation (Commercial standard, e.g. eBay)**:
   * Evaluates closed-form second-price formula $P^\star = \min(M_{(1)}, M_{(2)} + \delta)$ and inserts only one winning row at $P^\star$.
   * *Deficiency*: Destroys auditable log fidelity. Regulators, dispute handlers, and fraud detection models lose the bidding trajectory.
2. **Naive Stepwise Chaining (Recursive calls to `placeBid`)**:
   * Recursively calls the bidding service once per increment.
   * *Deficiency*: Opens nested transactions, suffers severe ORM round-trip latency, deadlocks on wallet holds, and leaves corrupted partial states on failure.
3. **The Atomic Ladder Protocol (Our Approach)**:
   * Resolves competing proxy ceilings within a single atomic database transaction, committing every discrete rung as an individual `Bid` row while locking resources once.

### 5.2 Algorithm Walkthrough (`processAutoBidLadder`)
Located in `back/src/workers/index.ts`:

1. **Lock & Validate**: Starts `READ COMMITTED` transaction. Locks auction row `FOR UPDATE`. Hard-stops if status is not `ACTIVE` or `now > endTime`.
2. **Pool Sorting (Bit-Exact Determinism)**:
   * Queries active auto-bids excluding trigger bidder.
   * Ordered by: `[{ maxAmount: 'desc' }, { createdAt: 'asc' }]`.
   * **Tie-break rule**: Earlier-registered proxies win ties deterministically, guaranteeing identical log generation across runs.
3. **Upfront Wallet Locking**:
   * Derives maximal candidate envelope $U = \{u_{\text{trig}}\} \cup \{u_i \in \mathcal{P}\}$.
   * Locks all wallets in ascending lexicographical `userId` order `FOR UPDATE`.
4. **Calculates Discrete Tight Ceiling**:
   * Evaluates runner-up valuation: $M_{(2)}^{\text{eff}} = (|P| > 1 \mathrel{?} P[1].\text{max} : p_0)$.
   * Discrete grid projection: $P^\star = \min(\lfloor M_{(1)} \rfloor_{p_0,\delta},\; \lfloor M_{(2)}^{\text{eff}} \rfloor_{p_0,\delta} + \delta)$.
5. **The Escalation Loop**:
   * Checks `next = price + delta`. Prunes candidates whose $M_i < \text{next}$.
   * **Non-destructive challenger selection**: Chooses highest proxy where `bidderId !== curWinnerUserId`.
   * **Decisive Rung Handshake**: If runner-up drops out on an odd rung and price $< P^\star$, the leader places the decisive rung to establish Vickrey equilibrium over $M_{(2)}^{\text{eff}}$.
   * **In-transaction Affordability Probe**: Re-reads locked wallet. If available balance cannot cover increment, deactivates candidate (`isActive: false`) and continues without advancing price.
   * **Atomic Escrow Exchange**: Previous winning bid set to `OUTBID`, previous hold released (`BID_RELEASE`), new bid inserted as `WINNING`, challenger hold encumbered (`BID_HOLD`).
6. **Commit & Single-Frame Socket Delivery**:
   * Updates `auction.currentPrice` and commits.
   * Emits a single `bid:ladder` event carrying the entire `steps[]` array, reducing frame transmissions from 2,000 to 200 for 200 watchers.

---

## 6. Mathematical Formulations & Theorem Proofs

### Property P1: Log Fidelity
* **Theorem**: For trigger bid at $p_0$ clearing at $P^\star$, the database contains exactly one row for every discrete grid point $p \in \{p_0 + \delta, \ldots, P^\star\}$ committed in price-ascending order.
* **Proof**: Loop initializes at $p_0$ and advances strictly by $\delta$ per write. Insolvent candidate deactivations continue without advancing price. The exclusive auction row lock blocks concurrent manual writes, preventing interleaved gaps.

### Property P2: Discrete Vickrey Equivalence
* **Theorem**: Final price equals $P^\star = \min(\lfloor M_{(1)} \rfloor_{p_0,\delta},\; \lfloor M_{(2)}^{\text{eff}} \rfloor_{p_0,\delta} + \delta)$ with $u_{(1)}$ winning.
* **Proof**: By induction on rungs $k \ge 1$. Bids strictly alternate between the top two valuations ($u_{(1)}$ and $u_{(2)}$). Lower proxies are dominated. When $u_{(2)}$ drops out, $u_{(1)}$ places the decisive rung to outbid $M_{(2)}^{\text{eff}}$.

### Properties P3 & P4: Serializability and Deadlock Freedom
* **Theorem**: Any interleaved execution is conflict-serializable and deadlock-free.
* **Proof**: Auction row lock is the unique entry resource and establishes serial schedule order. Subsequent wallet locks follow total lexicographical ordering. By Gray & Reuter (1992), total ordering eliminates wait-for cycles.

### Property P5: Bounded Work & Complexity
* **Theorem**: Total loop iterations satisfy $N_{\text{iter}} \le K^\star + |\mathcal{P}|$, where $K^\star = \lceil (P^\star - p_0)/\delta \rceil$.
* **Proof**: A candidate is deactivated at most once ($|\mathcal{P}|$ drops). Successful increments occur at most $K^\star$ times. Write volume is $O(K^\star)$ rows within a single database commit.

---

## 7. Dual Ingress Performance & k6 Empirical Benchmarks

### 7.1 The k6 Benchmark Harness (`bid-throughput.js`)
* Evaluates 15-second constant-load sweeps across 1, 10, and 100 concurrent Virtual Users (VUs).
* **Time-Scaled Monotonic Bids**:
  $$\text{amount} = \text{base} + \text{increment} + (\text{elapsed\_ms} \times 200) + \text{VU\_ID}$$
  Climbs faster than auction price rises, ensuring every request measures accepted system throughput rather than business rule rejection rates.

### 7.2 Two Architecture Pipelines
1. **Direct Mode (PostgreSQL FOR UPDATE)**: Synchronous database commit (HTTP 201).
2. **Sequencer Mode (Redis Stream Decoupled Ingestion)**: Low-latency append via `XADD` (HTTP 202). Decoupled consumer drains via `XREADGROUP` and batch-commits serially to PostgreSQL.

### 7.3 Canonical Benchmark Results (Table I in Paper)

| Concurrency | Pipeline | Completion Metric | Throughput | p95 Latency | Operational Profile |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **1 VU** | Direct Mode | Sync DB Commit (201) | 3.5 bids/s | 236 ms | Synchronous WAL commit |
| **1 VU** | Sequencer Ingress | Stream Enqueue (202) | 5.7 bids/s | 134 ms | In-memory append |
| **1 VU** | Sequencer Persistence| Async DB Commit | 5.7 bids/s | 142 ms | Minimal consumer lag |
| **10 VUs** | Direct Mode | Sync DB Commit (201) | 9.5 bids/s | 1,284 ms | Queued lock manager waits |
| **10 VUs** | Sequencer Ingress | Stream Enqueue (202) | 92.8 bids/s | 48 ms | Near-linear scaling |
| **10 VUs** | Sequencer Persistence| Async DB Commit | 89.2 bids/s | 165 ms | Smooth consumer drain |
| **100 VUs** | Direct Mode | Sync DB Commit (201) | 30.0 bids/s | 5,772 ms | Pool saturation (120 timeouts) |
| **100 VUs** | Sequencer Ingress | Stream Enqueue (202) | **975.0 bids/s** | **8.1 ms** | **32.5x throughput gain, 712x latency drop** |
| **100 VUs** | Sequencer Persistence| Async DB Commit | **182.4 bids/s** | **410 ms** | **6.1x durable commit gain** (no thrashing) |

### 7.4 The 80.2-Second Persistence Drain
* At 100 VUs, Sequencer Ingress absorbs 14,626 bids in 15 seconds without dropping a single packet.
* Background consumer persists these bids to PostgreSQL at 182.4 bids/s, requiring $14,626 / 182.4 \approx 80.2\text{ seconds}$ to drain completely.
* **Key finding**: Decoupling ingestion from relational storage eliminates database lock thrashing, increasing durable persistence throughput from 30.0 to 182.4 bids/s.

### 7.5 Determinism & Fidelity Metrics
* **Determinism**: 5 repeated runs produced 1 SHA-256 hash (100% deterministic) for Atomic Ladder vs 3–5 hashes for recursive chaining.
* **Log Fidelity**: Atomic Ladder achieved 8/8 rows (100%), whereas single-jump retained only 1/8 rows (12.5%).

---

## 8. Streaming Graph Fraud Detection Engine (AI / ML)

### 8.1 In-Memory Bipartite Bid Graph
* Implemented in `back/src/modules/fraud/fraud.engine.ts` and `fraud.graph.ts`.
* Operates over an active **30-minute sliding window**:
  * Left partition: Bidders ($U$)
  * Right partition: Auctions ($A$)
  * Edges: Timestamped bids with increment amounts.
* Memory bounded by sliding-window pruning.

### 8.2 Five Extracted Behavioral Features
1. **`responseTimeMs`**: Elapsed time since previous bid by another user. Shill bots counter-bid immediately (< 2-3 s).
2. **`bidFrequencyPerMin`**: User bid count in sliding window divided by 30.
3. **`incrementRatio`**: $\Delta p / \delta_{\min}$. Scripted shills bid exact minimums ($\text{ratio} \approx 1.0$).
4. **`sellerCoOccurrence`**: Number of distinct auctions of the same seller the bidder targets. Primary shill-affiliation indicator.
5. **`reciprocityScore`**: Frequency of alternating bid pairs between two specific bidders, indicating collusion rings.

### 8.3 Logistic Regression Classifier & Scoring
* **Z-Score Normalization**: $z_i = \text{clamp}\left(\frac{x_i - \mu_i}{\sigma_i},\, -4,\, 4\right)$.
* **Sigmoid Probability**:
  $$\text{Logit} = 2.3568 + 0.0547 z_{\text{time}} - 0.0289 z_{\text{freq}} - 0.2463 z_{\text{inc}} - 0.8511 z_{\text{rec}} + 2.6207 z_{\text{seller}}$$
  $$P(\text{fraud}) = \frac{1}{1 + e^{-\text{Logit}}}$$
* **Threshold**: `0.5` (scores $\ge 0.5$ emit `fraud:flag`).
* **Sub-Millisecond Execution**: Measured via 1024-sample `LatencyRing` using `performance.now()`. Adds $< 1\text{ ms}$ overhead.

### 8.4 Synthetic Multi-Agent Simulator (`packages/simulator/src/`)
* **Personas**:
  * `TruthfulAgent`: Random timing, varied increments.
  * `SniperAgent`: Bids once near auction close.
  * `ShillAgent`: Bids rapidly at minimum increments across primary seller auctions.
  * `CollusionAgent`: Two collusive accounts artificially trading counter-bids.
* Multi-auction corpus uses a primary seller and a decoy seller so seller co-occurrence separates real fraud from general participation. Evaluated with deterministic FNV-1a train/test split.

---

## 9. Real-Time Layer, Gateway & Background Queues

### 9.1 Socket.io Gateway Architecture (`socket.gateway.ts`)
* **Clustered Pub/Sub**: Redis adapter enables horizontal multi-node broadcasting.
* **Room Topologies**:
  * `auction:{id}`: Bidding updates, countdown extensions, Dutch price drops.
  * `user:{id}`: Personal outbid notifications, payments, win alerts.
  * `admin:fraud`: Dedicated stream for real-time fraud flags.
* **Presence Tracking**: 250 ms debounced trailing-edge presence count via `io.in(room).fetchSockets()`.
* **Backpressure Alerting**: When Redis Stream unconsumed length exceeds 750 (`BACKPRESSURE_THRESHOLD`), backend emits `bid:backpressure` to admin room and returns HTTP 503.

### 9.2 BullMQ Background Workers (`workers/index.ts`)
* **`auction-scheduler`**: Manages delayed jobs for starting and ending auctions.
* **`dutch-auction`**: Repeatable job decrementing Dutch prices every `dutchInterval` seconds.
* **`auto-bid`**: Consumer queue executing `processAutoBidLadder`.
* **`notifications`**: Offloads database creation and WebSocket notification fan-out from the request path.

---

## 10. Security, Middleware & API Design

* **Edge Route Protection**: Next.js 16 route proxy convention (`proxy.ts`) validates `ah_logged_in` cookies.
* **Authentication**: Stateless HMAC-SHA256 JWT tokens verified in Express middleware.
* **Rate Limiting**: Dual-tier rate limiter (`express-rate-limit`) protecting public endpoints against DDoS while allowing high-throughput benchmark overrides.
* **Input Validation**: Strict Zod schemas on every controller request body and query param.
* **Security Headers**: Helmet integration setting CSP, HSTS, and X-Frame-Options.

---

## 11. Intellectual Property & Academic Context

* **Conference Publication**: Paper ID 1255 for ICDDS 2026: *"Atomic Ladder Execution: A Serializable Protocol for Concurrent Proxy Bidding in Real-Time Auction Platforms"*.
* **Patent Application**: Indian Patent Office (IPO) Form 2 Provisional Specification:
  * Title: *"Atomic Proxy-Bid Resolution with Per-Increment Logging for Online Auctions"*.
  * Independent Method Claim: Covers the 7-step atomic resolution procedure.
  * 8 Dependent Claims: Postgres implementation, lock-order invariant, BullMQ idempotency, anti-sniping decoupling, and CRM medium claims.

---

## 12. Viva & Technical Defense Cheat Sheet

### Q1: "Why not use an existing proxy bidding system like eBay's?"
> **Answer**: "eBay uses a closed-form single-jump formula that inserts only the final clearing price into the database. While that reduces write load, it completely discards the intermediate bid trajectory. Without intermediate rungs, regulatory compliance audits and fraud detection models (like our shill-bidding graph) have no velocity or increment data to inspect. Our Atomic Ladder commits every single intermediate rung within a single database transaction, achieving 100% log fidelity without multiple transaction round-trips."

### Q2: "How do you prove your system cannot deadlock under high concurrency?"
> **Answer**: "We enforce a two-tier global acyclic lock hierarchy. Every transaction touching an auction first acquires the row lock on that auction record `FOR UPDATE`. Second, all participating user wallets are locked `FOR UPDATE` in ascending lexicographical `userId` order. Because resource acquisition across all platform endpoints is globally acyclic, circular wait-for dependencies are mathematically impossible according to Gray and Reuter's theorem."

### Q3: "What is the point of the Redis Stream Sequencer if PostgreSQL already handles locking?"
> **Answer**: "At 100 concurrent virtual users, direct row locking causes severe lock manager wait queues and saturates the connection pool: 120 of 570 requests failed due to timeouts in our benchmarks, yielding only 30.0 bids/second at 5.7 seconds p95 latency. Buffering bids via Redis Streams absorbed the burst at 975 bids/second with 8.1 ms latency. Because the background consumer applies bids serially, database lock contention dropped to zero, allowing durable database persistence throughput to increase by 6.1x to 182.4 bids/second."

### Q4: "How does your fraud detection operate in real time without slowing down bids?"
> **Answer**: "We maintain an in-memory bipartite bid graph over a 30-minute sliding window rather than querying relational tables. Feature extraction and logistic regression scoring execute entirely in memory using typed arrays. High-resolution performance timers prove that scoring completes in under 1 millisecond. Alerts to administrators are emitted asynchronously to a dedicated Socket.io room, keeping the bidding critical path completely non-blocking."

### Q5: "What happens if a BullMQ worker crashes halfway through a ladder resolution?"
> **Answer**: "Because the entire ladder resolution executes inside a single PostgreSQL interactive transaction, a worker crash triggers an immediate database rollback. No partial rungs are committed, and no money is leaked. Upon job redelivery by BullMQ, the worker re-evaluates the auction state. If the auction price has already changed or the auction closed, it safely short-circuits without duplicate writes, guaranteeing idempotency."

### Q6: "Why does the Dutch auction settle immediately while English settles at auction close?"
> **Answer**: "In an English auction, bids can be outbid until the clock expires, so funds are held in escrow (`heldAmount`). In a Dutch auction, the descending price ticker means the first bidder to click Accept wins the auction immediately. There are no subsequent bids. Therefore, `placeBid` marks the auction `ENDED` and executes `settleWithinTx` immediately within the same transaction, crediting the seller's balance without needing an asynchronous closing job."
