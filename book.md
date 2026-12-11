# AuctionHaus — The Plain-English Master Guide

> Written so anyone on the team can read it once, actually **get** what is going on under the hood, and walk into tomorrow's review sounding calm, sharp, and bulletproof. Zero cryptic math notation, zero academic fluff — every single thing here is backed by our actual codebase and our accepted IEEE conference paper (`paper/auto-bid-ladder.tex`, Paper ID 1255).

---

## 0. Read This First (The 60-Second Big Picture)

### If You Only Have 30 Seconds Before Speaking, Say This:
> "AuctionHaus is a real-time auction platform that solves the things normal college auction apps ignore. Most student projects just check `if bid > price` and update a number. That breaks the moment two people bid at the exact same millisecond, or when auto-bidders try to outbid each other, or when a seller uses a fake friend account to pump prices up. We solved four real engineering problems together: (1) **rock-solid wallet escrow** so nobody can spend the same rupee twice or lose money to rounding errors; (2) our **Atomic Ladder Protocol** (accepted as an IEEE paper), which runs an entire auto-bidding battle cleanly inside one single database transaction so every step is logged and fair; (3) a **Redis high-speed waiting queue** that catches traffic spikes without crashing the database; and (4) a **live AI fraud detector** that checks every bid in under one millisecond to spot shill bidders before the auction even closes."

### The Scoreboard (Numbers Worth Knowing Cold)

| What | Plain-English Fact | Where It Lives |
|---|---|---|
| **Research Paper** | **Atomic Ladder Execution** (5th IEEE ICDDS 2026, Paper ID 1255) | `paper/auto-bid-ladder.tex` |
| **Patent Draft** | Indian Form 2 Provisional Patent Specification (same atomic ladder workflow) | `paper/patent-draft.md` |
| **Auto-Bid Audit Accuracy** | **100%** (every single step saved, `8/8`) vs Commercial shortcut **12.5%** (`1/8`) vs Recursive bots **78.8%** | `paper/auto-bid-ladder.tex` Table III |
| **Repeatability** | Produces the **exact same single result** across 5 runs (recursive bots produced 3–5 conflicting histories) | `paper/auto-bid-ladder.tex` Table II |
| **Winner Price Rule** | Winner pays just **one minimum step above the runner-up's max budget** (capped at winner's max) | `workers/index.ts`, Paper Eq. (1)–(2) |
| **Load Test (IEEE Paper, 100 concurrent users)** | Queue front-door takes **975 bids/sec** (`8.1 ms` wait), background saver writes **182.4 real DB commits/sec** (**6.1x faster** than hitting DB directly at `30.0 bids/sec` with 120 timeouts) | `paper/auto-bid-ladder.tex` Table I |
| **Load Test (June Repo Snapshot, 100 users)** | Queue takes **725.1 req/sec** (`45.8 ms`, 0 rejections) vs Direct hitting DB at **56.5 req/sec** (`1,227.7 ms`, **959** stale rejections) | `paper/figures/k6_results.json` |
| **Live AI Fraud Detector** | Checks **5 behavior clues** per bid, triggers an alert at score **0.50 (50%) or higher** | `packages/simulator/src/train.ts`, `fraud.classifier.ts` |
| **AI Fraud Test Accuracy** | Caught **100%** of simulated shill bids with **0.923 F1** on held-out test split (and **0.932 F1** on larger v13 run), vs **0.000** for naive rule | `paper/tables/metrics.tex` |
| **AI Inference Speed** | Under **1 millisecond** per bid (`0.09 ms` median, `0.42 ms` 95th percentile in demo) | `back/src/modules/fraud/fraud.engine.ts` |
| **Database & Tests** | **12 database tables**, exact `NUMERIC(18,2)` decimal money, **27 test files (132 unit tests)** | `back/prisma/schema.prisma`, `*.test.ts` |

### Five Mistakes That Will Trap You If You Say Them Wrong
1. **Never say placing a bid takes cash out of `wallet.balance`.** Think of a hotel security deposit on your credit card: your total bank balance does not drop when you check in — a chunk simply gets **frozen (`heldAmount`)** so you cannot spend it elsewhere. Only when you **actually win** (`settleWithinTx`) does the cash permanently leave your balance (`balance` and `heldAmount` both drop together).
2. **Never say the auto-bid loop runs all the way up to the winner's secret max budget.** Think of two friends bidding with envelopes: Alice writes max `₹10,000`, Bob writes max `₹1,500`, step is `₹100`. Bidding stops the instant Alice beats Bob at **`₹1,600`**! The number of steps depends on the **second-highest** bidder, not the highest.
3. **Never mix up "Queue Accepted" (`HTTP 202`) with "Saved in Database" (`HTTP 201`).** Be honest and crystal-clear: `725` or `975` bids/sec is how fast Redis catches incoming tickets at the door; `182.4` bids/sec is how fast the background worker actually writes durable PostgreSQL commits — which is still **6.1x faster** than hitting the database directly (`30.0` bids/sec).
4. **Never call the AI fraud detector "our second research paper."** Keep it crisp: our **only** research paper for this review is **Atomic Ladder Execution**. The fraud engine is an integrated AI/ML safety subsystem inside AuctionHaus.
5. **Never claim the 132 Jest tests run against a live PostgreSQL server.** Those 132 tests use mocked database calls so CI finishes in seconds; real database contention and real multi-user locking were tested separately using **Grafana k6** and our **live multi-agent bot simulator**.

---

## 1. What AuctionHaus Actually Does (Three Auction Styles Under One Roof)

### Why Normal Auction Projects Break
Imagine selling one rare item to 100 excited buyers online at the same time:
- Two buyers click "Bid ₹1,100" at the exact same millisecond -> without locks, BOTH think they won.
- Regular JavaScript numbers have floating-point rounding bugs (`0.1 + 0.2 = 0.30000000000000004`) -> after 1,000 holds and refunds, your wallet ledger stops adding up by a few paise.
- Two auto-bid bots try to outbid each other by calling `placeBid()` inside loops -> they clash, skip steps, or crash halfway leaving broken money holds.
- Shill bidders (friends of the seller) quietly nudge prices up and get caught two days *after* the seller already took the money and ran.

AuctionHaus runs **three completely different auction formats** cleanly using one shared wallet ledger and real-time socket server:

| How It Works | English (`ENGLISH`) | Dutch (`DUTCH`) | Sealed-Bid (`SEALED_BID`) |
|---|---|---|---|
| **Price Movement** | Goes **UP** (`+ minIncrement` minimum each bid) | Starts high and drops **DOWN** automatically every few seconds (`dutchPriceStep` every `dutchInterval`) | **Hidden** (public price stays frozen at `startingPrice` until close) |
| **When It Ends** | Timer hits zero (or someone clicks **Buy Now**) | Timer stops the instant **any one buyer accepts** the current price — OR it drops below `reservePrice` (unsold) | Timer hits zero |
| **Last-Second Anti-Sniping?** | Yes: a manual bid in the final window extends the countdown automatically | No (first grab wins immediately) | No |
| **What Auto-Bid Means** | "Keep outbidding rivals for me, up to my secret max budget" (`maxAmount > currentPrice`) | "Grab the item immediately the second the falling price reaches or goes below my target" (`maxAmount < currentPrice`) | **Blocked (`HTTP 400`)** — you cannot creep up incrementally against bids you cannot see |
| **Privacy** | Everyone sees all bids live | Everyone sees the price dropping live | Competitors' bids and names are stripped out while open; also has an optional **SHA-256 digital envelope (`BidCommitment`)** |
| **Money & Payout** | Outbid loser's hold frees up right away; winner pays at end | First buyer wins and settles right inside that single click | Losers get automatic crash-safe refunds at close; winner settles |

**Buy Now (`buyNow`):** If the seller sets an instant `buyNowPrice`, any active buyer with enough free wallet balance can buy the item right away, skipping the countdown.

---

## 2. How the Pieces Fit Together (Architecture in Simple Terms)

We kept everything in one single repository (**monorepo**) with three folders so frontend, backend, and ML simulator never drift out of sync:
- `front/` — What the user sees in the browser (**Next.js 16 + React 19**), keeping data fresh via TanStack Query and live Socket.io updates.
- `back/` — The brain (**Express + TypeScript + PostgreSQL/Prisma + Redis + BullMQ + Socket.io**).
- `packages/simulator/` — Our bot army that simulates honest buyers and crooked shills against the real API, trains our AI model, and runs Grafana k6 stress tests.

```mermaid
flowchart TB
    subgraph Client["User Browser (Next.js 16 + React 19)"]
        UI["Pages: Auctions, Live Room, Wallet, Admin Threat Monitor"]
        TQ["TanStack Query + Auto Reconnect Refresh"]
        SIO_C["Live Socket Listener"]
    end

    subgraph API["Backend Server (Express + Socket.io)"]
        MW["Security & Checks: Helmet -> CORS -> Rate Limit -> Login Token -> Input Validation"]
        CTRL["Route Handlers (Auctions, Bids, Auto-Bid, Wallet, Fraud, Admin)"]
        SEQ["Optional Traffic Buffer (Puts Spike Bids into Redis Line -> Returns Accepted 202)"]
        FR["Live AI Fraud Checker (30-Min Memory Graph + 5 Clues + Speed Timer)"]
        GW["Live Broadcast Channels (Auction Room, Private User Alerts, Admin Threat Room)"]
    end

    subgraph Workers["Background Helpers (BullMQ Workers)"]
        W_AUC["Auction Clock (Start & End Timers)"]
        W_DUT["Dutch Price Dropper (Steps Price Down & Checks Auto-Accept)"]
        W_AUT["Auto-Bid Ladder Solver (Runs Proxy Battle in One Transaction)"]
        W_NOT["Notification Sender (Saves & Pushes Alerts)"]
        W_SEQ["Queue Consumer (Picks Bids from Redis One-by-One Safely)"]
    end

    subgraph Data["Permanent Storage & Fast Queue"]
        PG[("PostgreSQL (ACID Database: Exact Paisa Math, Row Locks, Search Index)")]
        RD[("Redis 7 (Fast Memory Queue + Live Message Sync)")]
    end

    UI --> TQ --> MW --> CTRL
    CTRL --> PG
    CTRL --> SEQ --> RD
    CTRL --> FR --> GW
    SIO_C <--> GW
    GW <--> RD
    W_SEQ --> RD
    W_SEQ --> PG
    W_AUT --> PG
    W_AUT --> GW
    W_AUC --> PG
    W_DUT --> PG
    W_NOT --> PG
    W_NOT --> GW
```

### Why We Picked These Tools (Great Answers for "Why Didn't You Use Mongo / Firebase / Something Else?")
- **Why PostgreSQL instead of MongoDB?** An auction involves touching the auction price, marking the old bid `OUTBID`, creating the new bid, releasing Alice's wallet hold, holding Bob's wallet, and saving two ledger entries **all at the exact same time**. If step 4 crashes, steps 1–3 MUST undo automatically. Relational ACID transactions + row locking (`SELECT ... FOR UPDATE`) are built for banking-style integrity.
- **Why pessimistic row locks (`FOR UPDATE`) instead of optimistic retries?** Under a heavy flash sale where 100 people click "Bid" on one hot laptop at once, optimistic locking lets all 100 try and forces 99 to crash and retry. `FOR UPDATE` puts those writers in an orderly single-file queue at the database row so each request gets a clean, predictable turn.
- **Why Prisma + raw SQL together?** Prisma catches typo bugs and generates migrations nicely, while dropping down to `$queryRaw` lets us use PostgreSQL features Prisma doesn't expose natively — specifically `FOR UPDATE` row locking and fast English **full-text search** (replacing sluggish `LIKE '%word%'` full-table scans).
- **Why does Redis use 4+ separate connections (`back/src/lib/redis.ts`)?**
  1. `redis` — everyday fast commands (queue push `XADD`, length checks, user ban broadcast).
  2. `bullMQConnection` — dedicated for scheduled timer workers (start/end auctions, Dutch price drops, notifications).
  3. `redisPub` & `redisSub` — connects multiple Node servers together so Socket.io can push live bids across server pods.
  4. `redisInvalidateSub` — listens for "Admin just suspended this user!" messages so a banned user with a valid JWT token gets blocked across every server **immediately** without waiting 30 seconds for their auth cache to expire.
  5. Plus one extra cloned connection (`redis.duplicate()`) inside the queue consumer! *Why?* Because the queue worker sits waiting for 2 seconds (`BLOCK 2000`) listening for new bids. If it shared a socket with incoming `POST /stream` bids, new bids would get stuck waiting behind the listener!

---

## 3. Database & Safe Money Rules

### The 12 Database Tables (`back/prisma/schema.prisma`)
Everything in Postgres lives across **12 clean tables**:
1. `User` — accounts, hashed passwords, admin vs regular role, rating, `isSuspended`.
2. `Wallet` — each user's cash (`balance`) and frozen bid deposits (`heldAmount`), stored in exact decimals (`NUMERIC(18,2)`).
3. `Transaction` — permanent bank-statement style audit log (`DEPOSIT`, `WITHDRAWAL`, `BID_HOLD`, `BID_RELEASE`, `PAYMENT`, `REFUND`).
4. `Auction` — title, format (`ENGLISH` / `DUTCH` / `SEALED_BID`), start/reserve/current/buy-now prices, Dutch drop settings, start/end timers, winner.
5. `Bid` — every manual and auto-bid placed, whether it's `WINNING`, `OUTBID`, `WON`, or `LOST`, plus `refundedAt` so a sealed-bid loser can never be refunded twice by accident.
6. `AutoBid` — a user's max proxy ceiling (`maxAmount`) and how much it has used so far (`currentBid`), tied by earliest signup time (`createdAt`) for fair ties.
7. `WatchlistItem` — saved items (also receives automatic start/end alerts).
8. `Notification` — outbid, win, expiry, and alert messages.
9. `Rating` — post-auction 1–5 star seller/buyer feedback.
10. `FraudFlag` — saved AI warnings with probability score and human-readable reasons.
11. `BidCommitment` — SHA-256 digital sealed envelope (`commitHash`) and later reveal verification (`revealedAmount`, `revealedNonce`, `isValid`).
12. `Settlement` — locked final receipt with a strict `@unique` rule on `auctionId` so a sold item can **never** pay out twice, even if two workers try at once.

### How Money Math Stays 100% Exact
- **Why regular JavaScript math fails:** Try typing `0.1 + 0.2` in any browser console — it prints `0.30000000000000004`. Over thousands of holds and releases, those tiny fractions create phantom money or missing cents.
- **How we stay exact (`back/src/lib/decimal.ts`):** Every rupee amount is saved as exact base-10 `NUMERIC(18,2)` in Postgres, computed using `Decimal.js` methods (`.add()`, `.sub()`, `.gte()`), and converted back into clean numbers only at the very end (`serializeMoney`) before leaving the API.
- **The Golden Wallet Rule (`Available = Total - Held`):**
  1. **When you place a bid (e.g., ₹1,500):** We verify `balance - heldAmount >= 1,500`. Your `balance` stays untouched; `heldAmount` simply goes up by `₹1,500` (`BID_HOLD` entry saved).
  2. **When someone outbids you:** Your `heldAmount` drops right back down by `₹1,500` (`BID_RELEASE` entry saved), making your money spendable again in milliseconds.
  3. **When you win (`settleWithinTx`):** First, Postgres tries to insert one unique `Settlement` receipt row (`auctionId` unique). If a duplicate worker hits unique error `P2002`, it backs out gracefully with zero double-charge. Otherwise, your `balance` AND `heldAmount` BOTH drop by `₹1,500`, and the seller's `balance` goes up by `₹1,500`. *(One small legacy quirk we spotted in our own code audit: `cancelAuction` still increments `balance` while releasing `heldAmount` from an older draft; `placeBid`, `processAutoBidLadder`, `endAuction`, and `settleWithinTx` all obey the clean hold-only model.)*

### How We Make Database Deadlocks Impossible ("Lock Elevator" Rule)
Imagine Transaction 1 locks **Alice's wallet**, then tries to lock **Bob's wallet**. At the exact same moment, Transaction 2 locks **Bob's wallet**, then tries to lock **Alice's wallet**. Both sit waiting for each other forever until PostgreSQL kills one with a deadlock crash (`40P01`).

We prevent deadlocks **by construction** across every single financial transaction:
1. Always lock the **Auction row first**.
2. Sort all user IDs involved **alphabetically from A to Z**, and lock their **Wallet rows one by one in that exact alphabetical order**.

Because every worker climbs locks in the exact same order (`Auction -> A -> B -> C`), two transactions can wait in line nicely behind each other, **never** in a circle.

---

## 4. Our IEEE Research Paper: The Atomic Ladder Protocol (Paper ID 1255)

> **Title:** *Atomic Ladder Execution: A Serializable Protocol for Concurrent Proxy Bidding in Real-Time Auction Platforms* (`paper/auto-bid-ladder.tex`)
> **Authors:** Asha Joseph, Pratham Reet, Nitin A. Rane, Reeshav Sinha, Om Ji Rao
> **Patent Draft:** Indian Form 2 Provisional Specification (`paper/patent-draft.md`)

### What Problem Does Our Paper Solve? (Plain-English Version)
Suppose a vintage synthesizer starts at `₹1,000` (minimum jump `₹100`).
- **One** quietly told the system: *"Keep bidding for me up to `₹2,000`."*
- **Two** quietly told the system: *"Keep bidding for me up to `₹2,500`."*
- Now **Three** manually bids `₹1,400`.

How should the computer resolve this? In the real world, developers hit a tough trade-off (what our paper calls the **Architectural Trilemma**):
1. **Option 1 — The Lazy Shortcut (Single-Jump):** Calculate the winner in your head (`Two wins at ₹2,100`) and write **1 single row** in the database (`12.5%` history fidelity). Fast, zero locks — **but you erase all the back-and-forth steps**! Buyers complain *"Why did it jump straight from ₹1,400 to ₹2,100?"*, and our fraud detector loses the bidding pattern it needs to spot shill rings.
2. **Option 2 — Recursive Calling (Simple Bots):** Write a function that calls `placeBid()` inside a loop, once per `₹100` step. Under real web traffic, **it breaks badly**: ORMs (like Prisma) cannot nest transactions properly, crashes halfway leave broken money holds (`78.8%` fidelity), and running the exact same scenario 5 times creates **3 to 5 different conflicting bid histories**!
3. **Option 3 — Our Atomic Ladder Protocol:** Run the entire counter-bid battle **inside ONE single locked PostgreSQL transaction**: figure out every step in sequence (`₹1,500 -> ₹1,600 -> ... -> ₹2,100`), save **every single step** as an official `[A]` auto-bid row, move wallet holds safely at each step, commit all of them together (either all succeed or nothing changes), and send **just ONE batched `bid:ladder` update** to watchers!

### Step-by-Step Walkthrough of `processAutoBidLadder` (`back/src/workers/index.ts`)
1. **Lock the Auction & Sanity Check:** Lock the `Auction` row first. Stop safely if it's missing, already ended, past its deadline (`endTime`), or not an `ENGLISH` auction. *(Note: auto-bid steps do NOT extend the countdown timer — only the real human trigger bid triggers anti-sniping once.)*
2. **Line Up Competing Auto-Bidders Fairly:** Grab all active proxies (except whoever just placed the manual bid), sorted **highest budget first**. If two people picked the exact same max budget, **whoever set theirs earlier (`createdAt ASC`) gets priority**.
3. **Lock All Participating Wallets Alphabetically:** Collect the trigger bidder and every competing auto-bidder, sort their user IDs alphabetically, and lock all their wallets upfront before moving a single paisa.
4. **Find the Exact Stopping Point (Vickrey Second-Price Rule):**
   - You never have to spend your entire secret max budget — you only have to go **one clean increment step above the second-highest rival**, without going over your own cap!
   - Example: Alice caps at `₹150`, Bob caps at `₹125`, minimum step is `₹10`. The next clean grid step above Bob's `₹125` is **`₹130`**. Since Alice is fine going up to `₹150`, the auction settles cleanly at **`₹130`** (`3` steps: `110, 120, 130`).
   - Hard safety guardrail: clamped at `100,000` max steps so someone using tiny `₹0.01` increments cannot hang a transaction.
5. **Walk Step by Step (Saving Every Rung Safely):**
   - Each loop step adds one `minIncrement` (`₹100` or `₹10`).
   - **Don't delete the current leader (our Reviewer #3 fix, ITEM-01):** Earlier buggy code accidentally kicked out whoever held the lead on the previous step, causing a 2-person battle to stall after 2 steps! Now we only kick out bidders whose max cap is strictly below the next bid, and pick the highest *other* rival still standing.
   - **The Final Climax Step (ITEM-25 parity fix):** Suppose Alice caps at `₹150`, Bob caps at `₹130`, step `₹10`. At `₹130`, Alice is winning (`Bob` maxed out right at `₹130`). On the next step (`₹140`), Bob drops out! Nobody is left to challenge Alice, yet she only matched Bob (`₹130`), she hasn't beaten him yet — so our code explicitly lets the remaining leader place **one decisive winning step (`₹140`)** to clear the runner-up cleanly! And because her `₹130` hold releases at the same instant, she only needs **`₹10` extra free cash** to cover `₹140`, not another `₹140`.
   - **What if someone runs out of money midway?** Before writing any step, we check their live wallet balance inside the transaction. If they don't have enough free funds, we quietly turn their `AutoBid` off (`isActive: false`) and skip them *without advancing the price*, so there are zero missing rungs (`100%` gap-free log).
6. **Commit Once & Broadcast Once:** Update `currentPrice` once, `COMMIT` everything atomically, and push **one** `bid:ladder` message over Socket.io (`200` viewers get `200` messages total instead of `2,000` messages for a 10-step ladder).

### Why Reviewers Accepted This Paper (How We Fixed a Rejection)
During peer review, Reviewer #3 found real flaws in an earlier draft: that accidental winner-drop bug (`ITEM-01`), subtracting money twice during hold (`ITEM-03`), saying loop steps scaled with the top cap instead of the runner-up (`ITEM-04`), missing that final `₹140` decisive step (`ITEM-25`), and mixing up queue accept speed vs real DB save speed (`ITEM-05`). We fixed every single bug in real TypeScript + unit tests + formal proofs + benchmarks (`paper-refinements/open-items.md`), turning rejection into acceptance at **5th IEEE ICDDS 2026**.

### Traffic Spike Absorber: The Redis Stream Sequencer (`bid.sequencer.ts`)
- **The Bottleneck:** When 100 virtual buyers slam `POST /api/bids/auctions/:id` directly at once, 99 connections stall waiting for Postgres row locks — dropping throughput to `30.0 bids/sec` with `120` timeouts (or `56.5 req/sec` and `959` stale `400` errors in the June k6 sweep).
- **Our Fix (`HTTP 202` Queue Mode):** Express checks queue length in Redis (`O(1)` instant check). If over `750` pending tickets, it cleanly says **"Too busy, try again (`HTTP 503`)"** instead of silently dropping bids. Otherwise, it stamps the bid onto a fast Redis Stream (`XADD`) and immediately returns **`HTTP 202 Accepted`**. A dedicated background worker pulls bids out one-by-one in clean arrival order (`XREADGROUP`) against an **uncontested** Postgres lock (no 99-way traffic jam!) and pushes the live result back over WebSockets — hitting **`182.4` real durable database commits/sec (`6.1x` speedup)**, while the front-door Redis queue handles **`725–975` bursts/sec**.

---

## 5. AI/ML Section: Live Shill-Bidding Fraud Detection (How We Built & Trained It)

*(Present this clearly as the built-in AI/ML safety system inside AuctionHaus — how we simulate realistic bidders, engineer features, train without data leakage, and detect shills in under 1 millisecond.)*

### Why Not Just Wait Until After the Auction?
Classic fraud systems run heavy batch scripts **hours after the auction finishes** — long after the fake bidder helped drive up the price and the seller cashed out. Worse, simple SQL rules like *"flag anyone outbid more than 10 times on one item"* got **`0.000 F1`** (caught **nothing**) on short auctions because smart bots spread their fake bids across multiple items without crossing 10 bids on any single one.

AuctionHaus checks every newly committed bid **live in under 1 millisecond** using a small in-memory brain (`FraudEngine`), running right after the database saves the bid so it can never slow down or break legitimate purchases.

### Step 1: A 30-Minute Memory Graph (`fraud.graph.ts`)
Instead of paying slow network calls to an external graph database like Neo4j, `FraudEngine` keeps two fast JavaScript maps covering the **last 30 minutes**:
- Every bid placed on each **auction** (in time order).
- Every auction touched by each **bidder** across the whole site.
- Whenever a new bid arrives, anything older than 30 minutes is trimmed automatically (**lazy pruning**), keeping memory tiny (`2.1 KB` in our live demo!). A fixed circular timer (`LatencyRing`, `1,024` samples) measures exact speed (`P50 / P95 / P99`) in memory.

### Step 2: The 5 Plain-English Fraud Clues (`fraud.features.ts`)

| Clue Name in Code | Plain-English Meaning | What It Catches |
|---|---|---|
| `responseTimeMs` | **Reaction Speed:** How many milliseconds after someone else's bid this person jumped in (`default 8,000 ms` on opening bid) | Automated bots jump back in `200–800 ms`, faster than normal humans reading prices |
| `bidFrequencyPerMin` | **Bidding Pace:** Total bids placed by this user across all auctions over the last 30 min, divided by 30 | High-tempo shills keep hammering across multiple lots |
| `incrementRatio` | **Minimum-Step Habit:** Size of this bid jump compared to `minIncrement` (`default 5.0` on opening bid) | Scripted bots blindly bid the bare minimum `1.0x` increment over and over |
| `sellerCoOccurrence` | **Same-Seller Habit (#1 Strongest Clue):** How many *different* auctions owned by this **exact same seller** this bidder popped up in during the last 30 min | Accomplices follow their partner seller from auction to auction! |
| `reciprocityScore` | **Back-and-Forth Ping-Pong:** Fraction of bidder pairs on this auction who keep outbidding *each other* back and forth | Catches two colluding friend accounts bouncing prices upward together |

### Step 3: Teaching the Model With a Bot Simulator (`packages/simulator/`)
Since no public real-time live-streaming shill dataset fits our exact schema, we built a custom TypeScript simulator that registers real accounts, deposits funds, and places real HTTP bids against our running server using **4 distinct buyer/bot personalities**:
1. **`TruthfulAgent` (Honest buyer):** Waits 2–20 seconds casually, bids 1–3x increments up to a private limit. Bids on **1 primary auction + 1 separate "decoy" seller's auction**.
2. **`SniperAgent` (Honest last-second bargain hunter):** Waits quietly until the last 15% of the timer, then drops one fast late bid. *Crucial test: proves we don't wrongly accuse real human last-second snipers!*
3. **`ShillAgent` (Cheating bot):** Fires in 200–800 ms, always uses `1x` min step, stops slightly below the reserve threshold so it **never gets stuck buying the item**, and bids across **all 3** primary seller auctions.
4. **`CollusionAgent` (Cheating pair):** Two partner bots (`colA`, `colB`) that *only* bid when their partner is losing, taking turns pushing prices up across all 3 primary auctions.

**Why that "Decoy Seller" auction was a genius fix:** Earlier tests only had 1 auction, so every bidder only ever saw 1 seller (`sellerCoOccurrence` couldn't tell anyone apart!). Adding 3 auctions from Seller A plus 1 decoy auction from Seller B meant honest users also stayed active across 2 auctions (scoring only `1` per seller), while shills piled up **`3` auctions on Seller A** — isolating real seller-ring loyalty from normal active shopping.

### Step 4: Clean Training & Zero Data Leakage (`dataset.ts` & `train.ts`)
1. **Identical Feature Code:** `dataset.ts` replays saved simulation logs (`runs/{runId}/events.jsonl` + `manifest.json`) through the **exact same** `BidGraph` + `extractFeatures()` function used in live production — **zero training/serving mismatch**.
2. **Deterministic 80/20 Split (`bidId` hash):** Instead of `Math.random()` (which leaks test bids between runs), `splitTrainTest` hashes every bid's ID using FNV-1a (`80%` train, `20%` held-out test). Both training and evaluation see the **exact same split** independently.
3. **Train-Only Scaling:** Computes average (`mean`) and spread (`std`) **strictly from the 80% training rows** (never touching the test rows!), scales features cleanly, and clamps extreme outliers to `[-4, +4]` so one weird pause (like waiting 20 minutes to bid) cannot break the probability math.
4. **Logistic Regression Training:** Runs `10,000` gradient-descent passes with mild L2 regularization (`alpha = 0.2`, `lambda = 0.01`) to stop weights from overfitting, then auto-generates `back/src/modules/fraud/fraud.classifier.ts` with learned weights:
   - `sellerCoOccurrence` (**`+2.6207`** — overwhelmingly dominant positive weight!)
   - `intercept = +2.3568`, plus secondary adjustments (`responseTimeMs: +0.0547`, `bidFrequencyPerMin: -0.0289`, `incrementRatio: -0.2463`, `reciprocityScore: -0.8511` due to overlap with honest decoy-pair bidding once `sellerCoOccurrence` is already known).
   - **Why simple Logistic Regression instead of a Deep Neural Net?** Because Logistic Regression is **5 multiplications + 1 exponential** straight inside Node.js (`0.09 ms` median, zero Python/GPU server needed), and every single alert can explain *why* in plain English (`"3 auctions with same seller"`, `"250 ms bot-speed"`, etc.)!

### Step 5: Honest Test Results & What Happens When an Alert Fires
- **Training Accuracy (74 bids, threshold `0.50`):** `89.19%` accuracy, **0.9273 F1**.
- **Held-Out Test Results (`paper/tables/metrics.tex`, `91`-bid corpus):**
  - Naive rule (`outbid > 10`): **0.000 F1** (completely blind to short auctions)
  - Best 1-clue rule (`Same-Seller > 1.50`): **0.857 F1** (`100%` precision, misses `25%` of shills)
  - **Our 5-Clue Logistic Regression (at `0.35` sweep threshold): `0.923` F1** (**`100%` recall**, **`85.7%` precision** — catches **every** shill while keeping false alarms low!)
- **Larger Validation Run (v13 `1,550` synthetic bids, `1,127 train / 423 test`):** Reached **`0.932` F1** (`87.2%` precision, **`100%` recall** at threshold `0.45`), while live production defaults conservatively to **`0.50`** (`Pending` real-user calibration) so admins aren't overwhelmed with false alarms.
- **Feature Ablation Proof:** Dropping **Same-Seller Habit** causes the biggest F1 crash (**`-0.095`** down to `0.828`), followed by **Ping-Pong Reciprocity** (**`-0.066`** down to `0.857`). Keeping the timing/step clues still protects against first-time burner bots with zero prior seller history.
- **Human-in-the-Loop Enforcement (`/admin/fraud`):** We never auto-ban real users off one score. Instead, any bid scoring `>= 0.50` saves a `FraudFlag` row and flashes live on `/admin/fraud` with clue tags, where an admin can click **Dismiss** or **Suspend** (instantly killing the user's session across every server via Redis pub/sub!).

---

## 6. Sealed-Bid Cryptography & Frontend Polish

### Digital Sealed Envelope: SHA-256 Commit-Reveal (`commitment.service.ts`)
- **Why ordinary masking wasn't enough:** Hiding competitor bids on the website keeps buyers from peeking, **but** plaintext bid numbers still sit in PostgreSQL — meaning a curious DB admin could peek before the deadline!
- **How Commit-Reveal works (2 phases):**
  1. **Seal Phase (Auction `ACTIVE`):** Browser picks a huge secret random password (`nonce`, 24 random bytes saved in browser `localStorage`), converts your rupee bid into exact integer paise (`amountCents`), computes a one-way digital fingerprint `SHA-256(amountHex + ":" + nonce)`, and sends **only the scrambled hash** to the server. No human or admin on earth can reverse-engineer your bid from that hash!
  2. **Open Phase (Auction `ENDED`):** Your browser sends the original `{ amount, nonce }`. The server re-hashes them and checks if it matches the fingerprint saved earlier. If yes -> verified winner proof! If someone tries lying (`"Actually I meant ₹500 instead of ₹900"`), the fingerprint refuses to match (`isValid = false`).
- **Honest Boundary:** Right now, this `[C6 / W1]` commit-reveal panel verifies hashes alongside regular sealed bidding (`Bid` rows drive payout). Because SHA-256 hides the amount completely, the server also cannot verify your wallet balance during commit without advanced zero-knowledge proofs (Pedersen + Bulletproofs, noted as Future Work).

### Smart Frontend Details (`front/src/`)
- **Next.js 16 Edge Guard (`src/proxy.ts`):** Uses Next.js 16's `proxy` gate (which replaced `middleware.ts`) to keep logged-out visitors off `/dashboard`, `/wallet`, and `/admin` cleanly before rendering.
- **Auto-Sync on Wi-Fi Drops (`useSocketListener.ts`):** If a user's internet blips during a live bidding war, WebSocket connections silently drop missed updates. The instant Socket.io reconnects, our hook automatically re-joins `auction:<id>` AND refreshes the page data via REST so prices never freeze stale (`ConnectionStatus` shows amber `Reconnecting` / red `Offline` pills only when unhealthy).
- **Clear Visual Cues for Live Bidding:**
  - `LadderBanner` pops up neatly when auto-bids cascade (`"Auto-bid ladder · 7 rungs resolved"`).
  - `BidHistory` marks manual bids with `[M]` and groups rapid `[A]` auto-bids within 2 seconds with a clean left accent bar + pure custom SVG `BidChart` (zero bloated external chart libraries!).
  - `AutoBidHealth` tells you instantly whether your proxy is `WINNING` (green), `ARMED` with exact remaining headroom (amber), or `EXHAUSTED` (red).
  - `Countdown` speeds up its clock tick from 1s to **4 times a second (`250 ms`)** inside the final minute, pulsing red under 30 seconds — and automatically disables animations for users with `prefers-reduced-motion` turned on!

---

## 7. Testing, Stress Benchmarks & DevOps

1. **Automated Unit Tests (`27` files, `132` tests):** Run in CI (`.github/workflows/backend-ci.yml`) on every push to `back/**`. Uses `jest-mock-extended` and custom decimal matchers (`m()`) to verify every branch of escrow holds, idempotent `Settlement` race guards (`P2002`), sealed masking, and our exact **ITEM-01 / ITEM-25** auto-bid ladder regressions (`150` vs `125` -> settles at `130`). *(Be honest if asked: Jest runs mocked unit checks; real multi-connection SQL contention is proven with k6 and our live HTTP simulator below.)*
2. **Grafana k6 Concurrency Sweeps (`packages/simulator/k6/bid-throughput.js`):** Fires 1, 10, and 100 simultaneous virtual users (`15s` bursts) against both Direct (`HTTP 201`) and Stream (`HTTP 202`) endpoints. To stop 100 bots from trivially colliding on minimum bid errors, each VU climbs its bid smoothly by elapsed milliseconds (`+ 200 * elapsed_ms + __VU`) backed by a ₹100M seeded benchmark account (`db:prepare-bench`).
3. **Docker Compose (`docker-compose.yml`):** Spins up 5 containers (`postgres:15-alpine`, `redis:7-alpine`, `back`, `front`, and optional `simulator`) with health checks so backend waits cleanly until DB and Redis are ready.

---

## 8. Commands You Might Want Tomorrow

```bash
# 1. Start Postgres + Redis
docker compose up -d

# 2. Seed demo users (all passwords: 123123) + 3 live auctions (English, Dutch, Sealed)
cd back && npx prisma migrate dev && npm run db:seed-demo

# 3. Run all 132 backend unit tests
npm run test:back

# 4. Run Bot Simulator -> Retrain AI Fraud Model -> Evaluate on Held-Out Split
npm run sim:run
npm run train:fraud
npm run eval:fraud
```
