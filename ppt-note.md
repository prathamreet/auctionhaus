# AuctionHaus PPT Master Notes & 100 Q&A Guide (Plain-English Edition)

Complete slide-by-slide cheat sheet for **`AuctionHaus_SEE_Project_Review.pptx`** (**34 slides**, speaker notes, diagrams, **12 Nov 2026** demo captures, charts, references `[1]`–`[43]`, and IEEE/KSCST proofs) written in plain human English so everyone on the team understands *exactly* what is on screen and never freezes in Q&A.

---

## 0. Read This 30-Second Brief Before Walking On Stage

### Deck Basics (Slide 1)
* **College & Dept:** New Horizon College of Engineering (NHCE), Dept. of CSE, Bengaluru.
* **Course:** `22CSE74 : Project Phase-II` (`2026-27`).
* **Project Title:** `AUCTIONHAUS - Real-Time Unified Auction & Auto-Bidding Suite`.
* **Team (`7D`):** `1NH23CS171 - Nitin A Rane`, `1NH23CS176 - Om Ji Rao`, `1NH23CS191 - Pratham Reet`, `1NH23CS202 - Reeshav Sinha`.
* **Guide:** `Dr. Asha Joseph`, Professor and HOD, Dept. of ISE, NHCE (Slide 1 note cites CSE-2, NHCE).

### Four Crucial Distinctions Every Teammate Must Keep Straight
1. **Queue Admission Speed vs. Database Save Speed (Slide 26 vs. IEEE Paper):**
   * On **Slide 26**, **Direct (`56.5 req/s`, `1,227.7 ms` 95th-percentile wait, `959` stale rejects)** hits PostgreSQL directly and returns `HTTP 201` once saved to disk.
   * **Stream Admission (`725.1 req/s`, `45.8 ms` 95th-percentile wait, `0` rejects)** measures how fast Redis catches incoming bid tickets at the door (`XADD`, returning `HTTP 202 Accepted`) — it is **not** final database commit!
   * When an examiner asks *"Okay, when does Postgres actually save those bids?"*, answer smoothly: our Redis background worker drains the line sequentially without 99-way lock fights, and in our IEEE ICDDS paper benchmark commits real Postgres rows at **`182.4 bids/sec`** (`410 ms`) — still **6.1x faster** than Direct (`30.0 bids/sec`)!
2. **Three Fraud Cutoff Scores on Slides 25 & 27:**
   * **`0.35` (35%):** Cutoff score that gave the best test F1 (`0.923`) on our smaller **91-bid** simulated dataset (`74 train / 17 test`).
   * **`0.45` (45%):** Cutoff score that gave **`0.932` F1** (`87.2%` precision, `100%` recall) on our larger **Review 1 v13 `1,550`-bid** simulation (`1,127 train / 423 test`).
   * **`0.50` (50%):** Conservative **live production cutoff** shown on the Threat Monitor screen (`Slide 25`), where real-user live testing is honestly marked **`Pending`**.
3. **What Is Simulated vs. Production-Ready (Slide 13):**
   * Wallet money (`₹`) uses an internal Postgres ledger (`Available = Total - Held`); there is **no real Razorpay/Stripe card checkout** yet.
   * The 30-minute fraud network graph runs in **single-server RAM**; sharing it via Redis across multiple servers is Future Scope.
   * Sealed SHA-256 **Commit-Reveal (`[C6 / W1]`)** verifies hidden digital envelopes cleanly (`Slide 24`), while regular Sealed-Bid settlement currently reads ordinary `Bid` rows (`ready to unify in Future Scope #4`).
4. **Seven Details Visible Right On Your Slides That Examiners WILL Spot:**
   * **Trap 1 — Slide 2 Item 17 (`Patent Submission proof`) vs. Slide 34 (`Thank You`):** Outline lists item 17, but Slides 32–33 stop after IEEE acceptance and KSCST proof, and Slide 34 is the Thank You slide. Honest answer: the Indian Form 2 provisional patent draft sits complete inside `paper/patent-draft.md`, while this deck focuses on IEEE acceptance and KSCST submission proofs.
   * **Trap 2 — Slide 25 (`image13.png`) prints `REVENUE: ₹0`:** Even though Slide 23 sold the Dutch Camera for `₹9,500`, Admin prints `REVENUE: ₹0`! Why: `admin.service.ts` adds up all completed `PAYMENT` ledger entries, and double-entry accounting logs **both** buyer debit (`-₹9,500`) and seller credit (`+₹9,500`) — which cancel to **`₹0`**! Summing positive rows fixes it in 1 line.
   * **Trap 3 — Slide 25 (`image14.png`) says `Detector: Offline`:** Right next to `Open flags (DB): 4` and `0.421 ms` latency! Why: the frontend badge only flips to `Online` once a live WebSocket `fraud:flag` alert pushes into that open browser tab; DB flag counts and latency stats load from REST polling cleanly either way.
   * **Trap 4 — Slide 24 (`image10`–`image12`) shows TWO sealed numbers (`₹750` and `₹900`):** Ordinary Sealed Bid placed `₹750` (public price stays frozen at `₹500`), while the separate cryptographic `[C6 / W1]` box committed & revealed `₹900` (`"Two Winner ₹900"`). Slides 13 and 24 openly note both features live side-by-side right now.
   * **Trap 5 — Slide 21 (`image5.png`) footer prints `NODE 18 + POSTGRES 15` (`Protocol 1.0.4`):** Static label baked into that 12 Nov demo landing page footer (whereas workspace runtime/CI runs Node 20 + Postgres 15/16).
   * **Trap 6 — Slide 18 lists `Supertest`:** `supertest` packages sit in `devDependencies`, while our 27 Jest suites (`132` tests) test services and sockets directly with mocks alongside live k6 sweeps.
   * **Trap 7 — Slide 10 `[14] et al.`:** Slide 10 speaker note confirms `et al.` matches the exact published ACM SIGecom '24 citation record.

---

## 1. Plain-English Walkthrough of All 34 Slides

### Slide 1 — Cover Page
* Shows NHCE CSE header, `22CSE74 : Project Phase-II` (`2026-27`), title `AUCTIONHAUS - Real-Time Unified Auction & Auto-Bidding Suite`, all 4 `7D` teammates, and Guide `Dr. Asha Joseph` (Prof. & HOD, Dept. of ISE, NHCE).
* **Say out loud:** *"AuctionHaus brings three auction styles onto one ACID wallet ledger, solves competing auto-bids atomically, absorbs traffic bursts through Redis, and catches shill bidding live in under a millisecond."*

### Slide 2 — Outline (17 Sections)
* Covers Abstract -> Intro -> Motivation -> Objectives -> Social Relevance -> Literature Survey -> Scope -> Proposed System -> Design Flowchart -> System Analysis -> Comparisons -> Results -> Conclusion/Future -> References -> IEEE Proof -> KSCST Proof -> Patent Proof. *(Remember Trap 1 for Item 17!)*

### Slide 3 — Abstract (4 Cards)
1. **3 Auction Formats:** English going up, Dutch dropping down, Sealed-Bid hidden — all sharing one backend and ledger.
2. **Atomic Proxy Ladder:** Competing auto-bidders step past each other deterministically inside one database transaction (`[A]` auto vs `[M]` manual tags).
3. **Simulated Escrow:** Safe wallet holds (`Available = Total - Held`), lock-ordered transactions, and unique one-time settlement receipts.
4. **Integrity & Sync:** Real-time 5-clue fraud detector (`50%+` alert cutoff), optional SHA-256 digital envelopes, live Socket.IO rooms, Redis traffic buffer.

### Slide 4 — Introduction (3 User Steps)
1. **Browse & Reserve Funds:** Check live items, deposit wallet funds, freeze required rupees (`heldBalance`) cleanly when bidding.
2. **Automated Rule Engine:** Arm max English proxy ceilings or Dutch price-drop triggers; `[M]` manual and `[A]` auto steps stay crystal clear.
3. **Live Sync & Fraud Alerts:** Everyone sees instant updates (`auction:<id>` / `user:<id>`), burst traffic routes through Redis Streams (`HTTP 202`), and live bids run through the 5-clue fraud monitor.

### Slide 5 — Motivation (4 Problems We Solved)
1. **Fragmented Platforms:** Most student demos only support one format with mismatched tables.
2. **Hidden Auto-Bid Jumps:** Simple bots jump prices silently or drop intermediate steps under load, confusing buyers.
3. **Concurrency & Double-Spending:** Simultaneous clicks across auctions sharing one wallet can double-spend funds or trigger database deadlock crashes (`40P01`) unless locks follow a strict order.
4. **Slow Fraud & Leaked Bids:** Post-auction batch fraud checks arrive after sellers cash out; sealed lots leak bids unless carefully masked.

### Slide 6 — Objectives (`O1`–`O8`)
Maps goals directly to proof: **`O1`** unified 3-format backend; **`O2`** single-transaction English proxy ladder (`Slide 22`); **`O3`** deadlock-free `Auction -> Sorted Wallets` escrow + unique settlement (`Slide 23`); **`O4`** masked sealed feeds + SHA-256 commit-reveal (`Slide 24`); **`O5`** Redis burst queue absorption (`Slide 26`); **`O6`** sub-millisecond 5-clue online fraud scoring (`Slides 25 & 27`); **`O7`** live Socket.IO sync + reconnect recovery + receipts; **`O8`** Jest tests + k6 sweeps + bot simulator + IEEE ICDDS 2026 acceptance (`Slide 32`).

### Slide 7 — Social Relevance
Covers Remote Participation, Transparent `[M]`/`[A]` Price Discovery, Auditable Double-Entry Custody, and Human-Friendly Safeguards without blockchain gas fees. Explicitly labels these as qualitative goals demonstrated using simulated internal wallets (`₹`).

### Slides 8–12 (Slide 8, Slide 9, Slide 10, Slide 11, Slide 12) — Literature Survey
* **Base Paper (`[17]`):** Taragi, Patel, Jain, and Bundela (IJIRCCE 2026) — *"Design and Implementation of a Secure Online Auction System with Automated Bidding"*. Good single-format automated web baseline; lacks multi-format parity, deadlock-proof multi-wallet locking, atomic step logging, Redis burst queuing, and live sub-ms fraud alerts.
* **Key Theory Citation (`[14]`):** Aggarwal et al. (ACM SIGecom '24) on auto-bidding market theory (kept as `et al.` per Slide 10 note).
* **Other Clusters (`[18]`–`[42]`):** Proxy engines (`[17]`–`[22]`), DB escrow/locking (`[23]`–`[29]`), Blockchain smart-contract auctions (`[30]`–`[34]` — suffer gas fees and slow block confirmations), and Shill fraud papers (`[35]`–`[42]` — mostly run offline *after* auctions close).
* **Slide 12 Summary (4 Gaps Solved):** Unified 3-format ACID ledger, deadlock-free step-faithful proxy ladder, Redis queue smoothing against synchronous lock congestion, and instant sub-ms online fraud + gas-free SHA-256 commit-reveal.

### Slide 13 — Scope & Clear Academic Boundaries

| Area | Built & Proven Today | Honest Boundary (Future Scope) |
| :--- | :--- | :--- |
| **1. Formats** | English, Dutch, Sealed-Bid sharing one DB & API | No multi-item bundles or second-price (Vickrey) sealed payout |
| **2. Automation** | Atomic English proxy ladder + Dutch timed drops & auto-accept | Sealed auto-bids intentionally blocked (`400`) |
| **3. Wallets** | Internal ACID ledger (`Available = Total - Held`), sorted locks, unique `Settlement` | Simulated rupees (`₹`) only — no live Razorpay/Stripe/UPI gateway or KYC |
| **4. Fraud AI** | 5-clue Logistic Regression over 30-min in-memory graph + `/admin/fraud` | Runs in single-server RAM; tested on simulated multi-agent traffic (live traffic `Pending`) |
| **5. Privacy** | Public sealed bids hidden + separate SHA-256 commit-reveal showcase | Cryptographic reveal does not yet drive final ordinary sealed payout |
| **6. Verification** | 27 Jest suites (`132` tests), k6 `1/10/100` VU runs, 12 Nov demo, IEEE ICDDS & KSCST | Multi-server DB sharding, shared Redis fraud graph, external audit deferred |

### Slide 14 — Proposed System (3 Auction Styles)
* **English:** Goes up by `minIncrement`, anti-sniping deadline extension near close, atomic `[M]`/`[A]` proxy ladder, optional `buyNowPrice`.
* **Dutch:** Drops every `dropIntervalSeconds` by `dropAmount` down to `reservePrice`; automatically sells immediately if any buyer's `AutoBid` limit matches `currentPrice`.
* **Sealed-Bid:** Hides bids until end, blocks auto-bids, and offers standalone SHA-256 `(bidCents + nonce)` digital envelopes (`[C6 / W1]`).

### Slide 15 — System Architecture Flowchart (`image3.png`)
Reads strictly left-to-right across 4 boxes:
1. **`User Browser (Frontend)`:** Next.js 16 + React 19 UI + Zustand session store + auto reconnect refresh.
2. **`API & Live Gateway`:** Express REST API (JWT, validation, chooses Direct `201` or Burst Queue `202`) + Socket.IO rooms (`Auction Rooms`, `User Alerts`, `Admin Threat`).
3. **`Core Auction Modules`:** 3-Format Bidding Engine + Escrow Lock/Settlement + SHA-256 Verifier + 5-Clue Fraud Scorer.
4. **`Storage & Queues`:** Redis 7 + BullMQ (burst queue, Dutch drop timer, expiry jobs) + PostgreSQL (`12` locked ACID tables).

### Slide 16 — Design & Transaction Flowchart (`image4.png`)
Three clean vertical stages:
* **Stage 1 (`Request Entry`):** Bid hits traffic fork -> **Normal (`Direct 201`)** goes straight to Stage 2, while **Spike (`Burst Queue 202`)** buffers safely in Redis and feeds Stage 2 one-by-one (`Run Next Bid`).
* **Stage 2 (`Inside One Locked DB Transaction`):** Grabs **Auction row 1st -> Wallet rows sorted alphabetically 2nd** -> checks format & `Available >= Required` -> either **`5A. Single Atomic Commit`** or **`5B. Safe Rollback & Error`**.
* **Stage 3 (`Only After Commit`):** Fires **`6A. Live Room Push`** + **`6B. User Notifications & 5-Clue Fraud Check`** outside the lock so users never see uncommitted state.

### Slide 17 — Core Engineering Rules
Summarizes the 4 mechanisms: Atomic Auto-Bid Ladder (`maxAmount DESC, createdAt ASC` ties, jumps cleanly to beat runner-up while logging every `[A]` step); `Available = Total - Held >= 0` + `@unique Settlement`; sub-ms 5-clue fraud alerting (`>= 0.50`) over 30-min memory graph; SHA-256 `bidCents + nonce` verification + BullMQ workers.

### Slide 18 — System Analysis & Planned Hardening
* **Exact Stack Versions:** `Next.js 16.1.6`, `React 19.2.3`, `Express ^4.18.3`, `Socket.IO ^4.7.4`, `PostgreSQL (15/16)`, `Prisma ^5.22.0` (`12` models), `Redis 7`, `BullMQ ^5.4.2`, `Jest`, `Supertest` (`devDependencies`), `Grafana k6`, `TypeScript Simulator`. Minimum hardware: `64-bit Multi-Core CPU, 8 GB+ RAM`.
* **4 Honest Planned Improvements Listed on Slide 18:** (1) align Buy-Now available-funds check; (2) safely score proxy automation signals; (3) share fraud graph across multiple servers in Redis; (4) auto-reclaim stalled queue entries cleanly.

### Slides 19–20 — Comparisons
* **Slide 19:** 7-row capability table showing why commercial black boxes lack open step-audit transparency and why earlier academic papers `[17]`–`[39]` lack unified 3-format settlement, lock-ordered escrow, burst queues, and sub-ms online fraud checks.
* **Slide 20:** Contrasts directly against **Base Paper `[17]`** (adds 3 formats, deadlock-free lock order, atomic `[A]` trace, Redis `202` ingress, and ML alerts) and **Blockchain `[30, 31]`** (instant speed + zero gas fees, keeping SHA-256 commit-reveal fairness off-chain).

### Slide 21 — Demo Screenshots: Landing & Catalogue (`image5.png`, `image6.png`)
* `image5.png` (`localhost:3000`, `12 Nov 2026`): Shows `Protocol 1.0.4`, `REF_001`–`REF_003` cards, footer `NODE 18 + POSTGRES 15`.
* `image6.png`: Shows all `3 lots` hosted `by Hoster`: `Lot 001` Sealed Card (`₹5,000`), `Lot 002` Dutch Unsold Sports Coupe (`₹45,000`, scheduled end `14 Nov 2026`), `Lot 003` English Modular Synth (`₹1,000`).

### Slide 22 — Demo Screenshot: English Atomic Ladder (`image7.png`)
* Lot: `Smart Modular Synthesizer System` (`Start ₹1,000`, `Step ₹100`). Pre-set proxies: `One` (`₹2,000` cap) and `Two` (`₹2,500` cap).
* `Three` places manual `[M]` bid `₹1,400` at `03:04:27`.
* Inside one atomic commit (`03:04:28`), 7 consecutive `[A]` auto-bids climb `₹1,500 -> ₹1,600 -> ₹1,700 -> ₹1,800 -> ₹1,900 -> ₹2,000 -> ₹2,100`, stopping right one step above `One`'s `₹2,000` ceiling (`Two WINNING`, `11 entries`, `4` persistent bell notifications).

### Slide 23 — Demo Screenshots: Dutch Auto-Accept & Wallet Ledger (`image8.png`, `image9.png`)
* `image8.png` (`Report Demo — Dutch Camera`, `Start ₹10,000`, `Reserve ₹5,000`, `-₹250 / 60s`): dropping price hits `Two`'s armed rule at **`₹9,500`** (`03:11:00`), crowning `[A] Two you` and issuing Winner Certificate **`AH-7B491789-2026`** (`12 November 2026`).
* `image9.png` (`Two`'s Ledger): Traces earlier `BID HOLD -₹1,200` / `BID RELEASE ₹1,200` pairs cleanly up to `BID HOLD -₹9,500` followed by final **`PAYMENT -₹9,500`** (`0` stuck holds remaining!).

### Slide 24 — Demo Screenshots: Sealed Privacy & Digital Envelope (`image10.png`–`image12.png`)
* `image10.png` (`Report Demo — Sealed Collectible`, `Start ₹500`, `8m 1s` left): `Two` bids `₹750` (`"YOUR SEALED BID ₹750"`), while public `CURRENT BID` stays frozen at **`₹500`** (`1 entry`) so nobody peeks.
* `image11.png`–`image12.png` (`Cryptographic Sealed Bid [C6 / W1]`): Standalone commit-reveal panel hashes `₹900` (`Hash: 1b02d572cf81bce856f8ee9b001d0c71134d0e45324b8d165147f18e2c94fd13`), then reveals (`nonce: 0ab7741da1d5b81df5d784c4bd1ea83175bc9589e4a6649d` -> `"Bid revealed and verified."`, `Two Winner ₹900`).

### Slide 25 — Demo Screenshots: Admin Dashboard & Live Threat Monitor (`image13.png`, `image14.png`)
* `image13.png`: `Total Users: 5`, `Total Auctions: 5` (`3 Active`, `2 Ended`), `Total Bids: 13`, **`REVENUE: ₹0`** (due to double-entry `-₹9,500 + ₹9,500 = 0` sum; see Trap 2!).
* `image14.png` (`/admin/fraud`): `Live events: 0`, `Open flags (DB): 4`, `Total flags: 4`, `Detector: Offline` (see Trap 3!), `5 SAMPLES`: median **`0.093 ms`**, 95%/99%/Max **`0.421 ms`**, `Auctions: 3`, `Bidders: 3`, `Bids in window: 5`, **`Approx. Memory: 2.1 KB`**, `Flag Threshold: 0.50`.

### Slide 26 — Load Benchmark (`image15.png`, k6 `1 / 10 / 100` VUs)

| Simultaneous Bots | Direct DB (`HTTP 201`) Speed | Direct 95%-Wait | Direct Stale `400` Rejects | Redis Queue (`HTTP 202`) Speed | Queue 95%-Wait | Queue Rejects |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`1 VU`** | `8.3 req/s` | `21.7 ms` | `0` | `9.5 req/s` | `5.7 ms` | `0` |
| **`10 VUs`** | `58.1 req/s` | `85.7 ms` | `71` | `93.8 req/s` | `10.0 ms` | `0` |
| **`100 VUs`** | `56.5 req/s` | `1,227.7 ms` | `959` | **`725.1 req/s`** | **`45.8 ms`** | **`0`** |

* **Plain takeaway:** Slamming Postgres directly at `100` concurrent users stalls everything behind row locks (`1.23` seconds wait and `959` stale-price rejections). Routing surges into Redis Streams (`XADD` admission, **12.8x faster acceptance, 26.8x shorter wait, 0 rejects**) lets incoming buyers get quick `202` confirmations while workers drain Postgres cleanly afterward.

### Slide 27 — AI Fraud Detection Results & Feature Drop Test (`image16.png`)
* **Small Held-Out Split (`91` simulated bids: `74 train / 17 test`):**
  * Old count rule (`outbids > 10`): **0.000 F1** (misses everything on short runs).
  * 1-Clue Cutoff (`Same-Seller Habit > 1.50`): **100% precision, 75% recall, 0.857 F1**.
  * **Full 5-Clue Model (`0.35` sweep cutoff): 85.7% precision, 100% recall, `0.923` F1**.
* **Larger Validation Run (`Review 1 v13`, `1,550` bids: `1,127 train / 423 test`, `0.45` cutoff):** **`0.932` F1** (`87.2%` precision, `100%` recall).
* **Live Server Setting (`0.50` cutoff):** Real-user production testing marked **`Pending`**.
* **What Happens When You Remove Clues (Ablation on `91`-bid test):**
  * Drop timing/pace/minimum-step clues -> **`0.923` F1** (unchanged on this tiny 17-bid test, still kept to catch fresh burner bots with zero seller history).
  * Drop **Ping-Pong Reciprocity** -> **`0.857` F1 (`-0.066`)**.
  * Drop **Same-Seller Habit** -> **`0.828` F1 (`-0.095` biggest drop — #1 strongest clue!)**.

### Slide 28 — Conclusion & Future Scope
Four wins summarized cleanly (unified 3-format DB, deadlock-free atomic ladder + escrow, `12.8x` stream burst admission + sub-ms `0.923–0.932` fraud AI, IEEE + KSCST proof), paired with the 4 planned Next-Phase upgrades (Real payment gateway + KYC, queue stalled-job reclaim, multi-server Redis fraud graph + safe proxy scoring, end-to-end sealed crypto payout).

### Slides 29–31 (Slide 29, Slide 30, Slide 31) — References (`[1]`–`[43]`)
Slides 29–30 cover literature references `[14]` and `[17]`–`[42]`; Slide 31 covers tool/tech citations `[1]`–`[13]`, `[15]`, `[16]`, plus `[43]` pinning repo commit `40080c24ba68450b34b457788182274c62431647`.

### Slide 32 — Proof of IEEE Acceptance (`image17.png`–`image19.png`)
Microsoft CMT email dated **`Mon 19/10/2026 14:28`** to **`Nitin A Rane`** accepting *"Atomic Ladder Execution: A Serializable Protocol for Concurrent Proxy Bidding in Real-Time Auction Platforms"* at **5th IEEE ICDDS 2026** (PDF eXpress ID `72315X`, camera-ready deadline `30 Oct 2026`, `ICDDS26_XXX.pdf`, eCF copyright + registration).

### Slide 33 — KSCST Proof (`image20.jpg`)
Confirmation screenshot (**`"Your response has been recorded."`**) for **KSCST Student Projects Programme (SPP) 50th Series (Golden Jubilee) : 2026 - 2027** (ARTPARK / IISc Bengaluru).

### Slide 34 — Thank You (`image21.png`)
Closing slide.

---

## 2. 100 Plain-English Reviewer Questions About Your PPT (`Q1`–`Q100`)

### Section A: Title, Problem & Objectives (Slides 1–7)

**Q1. [Slide 1 & 3] Why call this a "Unified Suite" instead of three separate web pages?**
* *Answer:* Because English, Dutch, and Sealed-Bid all run on **one** shared Postgres `Auction` schema, **one** shared escrow `Wallet`, **one** transaction audit table, and **one** idempotent `Settlement` receipt — not three stitched-together student demos.

**Q2. [Slide 3] Why say "Simulated Escrow" openly on Slide 3?**
* *Answer:* To be 100% honest that live RBI/UPI bank money isn't moving yet. Our innovation is the concurrency-safe wallet ledger (`Available = Total - Held`, alphabetical lock order, audit history), which sits cleanly above any real Razorpay/Stripe integration later.

**Q3. [Slide 4] Give one quick human walkthrough of Slide 4's 3-step flow.**
* *Answer:* Step 1 (**Reserve**): add rupees to your wallet and place a bid — funds get frozen safely without vanishing from `Total`. Step 2 (**Automate**): arm an English max budget or Dutch drop price — bots duel cleanly inside one DB transaction (`[A]` rows). Step 3 (**Sync & Guard**): watchers see live updates via WebSockets, burst rushes smooth out in Redis (`HTTP 202`), and every bid is checked for shill fraud under 1 ms.

**Q4. [Slide 5] How can a normal auction suffer "Double-Spend" without cryptocurrency?**
* *Answer:* Suppose you have `₹1,000` free and click `₹900` on two different items at the exact same moment. Without locks, both requests check your wallet, both see `₹1,000`, and both approve — committing `₹1,800` out of a `₹1,000` wallet! Worse, locking wallets in conflicting orders triggers Postgres deadlock crashes (`40P01`). Locking `Auction -> Wallets sorted A-to-Z` prevents both completely.

**Q5. [Slide 5] Why does hiding intermediate auto-bid steps upset buyers?**
* *Answer:* If prices leap magically from `₹1,400` to `₹2,100` with 1 database line, losing users think the seller rigged the jump, and AI detectors lose the step-by-step pattern. Saving visible `[M]` (manual) and `[A]` (auto) rows makes every rupee transparent (`Slide 22`).

**Q6. [Slide 6] Pick any two Objectives (`O1`–`O8`) and show where the PPT proves them.**
* *Answer:* **`O2` (Deterministic Auto-Bid Ladder)** is proved visually on **Slide 22** (`image7.png`), where `Three`'s manual `₹1,400` climbs cleanly through 7 `[A]` steps to `₹2,100`. **`O5` (Surge Absorption)** is proved on **Slide 26** (`image15.png`), where Redis absorbs `725.1 req/sec` at `45.8 ms` with zero rejected arrivals vs `959` rejections on Direct.

**Q7. [Slide 6] Objective `O8` mentions "Empirical & Formal Validation." Which is which?**
* *Answer:* **Empirical (tested by running code):** 132 Jest unit tests, `1/10/100`-VU k6 load sweeps, simulated fraud evaluations, and the 12 Nov demo screenshots. **Algorithmic / Proof checks:** our peer-reviewed IEEE ICDDS 2026 proofs showing deadlock-free lock hierarchy, exact second-price convergence, and unique single settlement (`not` TLA+ machine proofs yet).

**Q8. [Slide 7] Your Social Relevance slide admits these are "qualitative design goals." What technical features back them up?**
* *Answer:* Transparent discovery -> `[M]`/`[A]` step trace (`Slide 22`); Inspectable custody -> signed `BID_HOLD` / `BID_RELEASE` / `PAYMENT` rows (`Slide 23`); Safeguards -> sub-ms shill alerts (`Slide 25`) + gas-free SHA-256 digital envelopes (`Slide 24`).

**Q9. [Slide 2 & 7] Who would actually use this outside college?**
* *Answer:* B2B surplus/liquidation marketplaces (Dutch drops for aging stock), institutional/estate portals (English auto-bidding), and closed tender/collectible auctions (Sealed privacy without crypto gas fees).

**Q10. [Slides 1–7] In one sentence, what separates this from a generic MERN/PERN auction project?**
* *Answer:* Deadlock-free single-transaction proxy ladder resolution + dual-mode `HTTP 201` / Redis `HTTP 202` burst queuing + live sub-millisecond 5-clue shill detection, validated by an accepted **5th IEEE ICDDS 2026** paper.

---

### Section B: Literature Survey, Base Paper `[17]` & Scope (Slides 8–13)

**Q11. [Slide 8 / Base Paper `[17]`] Summarize your Base Paper `[17]` cleanly.**
* *Answer:* Base Paper `[17]` (**Taragi, Patel, Jain, & Bundela, IJIRCCE 2026**, *"Design and Implementation of a Secure Online Auction System with Automated Bidding"*) implements a clean single-format online auction with basic auto-bidding. Its limitations are handling multiple auction models under one ledger, avoiding concurrent multi-wallet deadlocks, absorbing flash-crowd traffic bursts, and detecting shill fraud live while bidding happens.

**Q12. [Slides 8–12] How does `[14]` (Aggarwal et al., ACM SIGecom '24) connect to your project?**
* *Answer:* `[14]` studies the economic game theory of automated proxy agents (budgets & bidding dynamics), whereas AuctionHaus solves the **systems database problem** of executing colliding auto-bids deterministically and safely in real web traffic.

**Q13. [Slide 10] Why does your Slide 10 note highlight "`[14]` uses `et al.`"?**
* *Answer:* Matches the exact published ACM SIGecom '24 bibliographic record cleanly without guessing unprinted co-author names.

**Q14. [Slides 8–12 & 20] Why argue against Blockchain auctions (`[30, 31]`)?**
* *Answer:* Smart-contract auctions make every bid wait seconds-to-minutes for block confirmations and charge users real gas fees on every bid/refund — unacceptable UX during `100`-user bidding rushes. AuctionHaus stays sub-second and zero-fee while still using SHA-256 sealed commitments off-chain (`Slide 24`).

**Q15. [Slides 8–12] Why couldn't earlier fraud papers (`[35]`–`[42]`) solve AuctionHaus's fraud goal directly?**
* *Answer:* Traditional papers run heavy offline batch analysis on closed logs *hours or days after sellers already got paid*. AuctionHaus scores every bid in **`< 0.5 ms` live in memory** so admins catch shills before settlement.

**Q16. [Slide 12] Name the 4 Research Gaps highlighted on Slide 12.**
* *Answer:* (1) Unified English + Dutch + Sealed engine over one ledger; (2) Deadlock-free, step-faithful single-transaction proxy ladder; (3) Redis queue surge absorption stopping synchronous lock rejections; (4) Sub-ms live shill detection + lightweight off-chain sealed crypto.

**Q17. [Slide 13] Why block Auto-Bidding on Sealed-Bid auctions (`HTTP 400`)?**
* *Answer:* Proxy creeping means *"raise my bid slowly whenever a rival beats me."* When bids are secret, there is no visible rival price to creep against! Allowing Auto-Bid on Sealed lots contradicts sealed privacy, so we block it upfront.

**Q18. [Slide 13] If money is "simulated," how do you guarantee no paisa rounding errors?**
* *Answer:* Everything sits in PostgreSQL `DECIMAL` columns (`Decimal.js` math, zero binary floats!), and SHA-256 commitments convert rupees into integer paise (`bidCents`) before hashing.

**Q19. [Slide 13] What happens to the 30-min fraud graph if the backend restarts or scales to 2 servers?**
* *Answer:* As Slide 13 and Slide 18 openly admit, RAM graph history resets on restart (though saved `FraudFlag` alerts remain in Postgres) and 2 servers wouldn't share window state — moving that graph into Redis is Future Scope #3.

**Q20. [Slide 13] Why aren't SHA-256 commits (`[C6 / W1]`) deciding the ordinary Sealed-Bid winner yet?**
* *Answer:* Keeping them modular lets normal buyers place one-click private bids (`₹750` on Slide 24) while showcasing zero-leak cryptographic commit-reveal (`₹900`) separately; wiring revealed `BidCommitment` rows straight into `Settlement` is clean Future Scope #4.

**Q21. [Slide 13] Did real human bidders generate the fraud accuracy scores on Slide 27?**
* *Answer:* No — Slide 13 and Slide 27 state clearly those come from our **TypeScript simulated bot framework** (`91`-bid and `1,550`-bid synthetic runs), while live real-world calibration is marked **`Pending`**.

**Q22. [Slide 13] Wait — Sealed Auto-Bid is blocked, so how does Auto-Bid work on Dutch auctions?**
* *Answer:* On Dutch lots, setting `AutoBid` arms a **price-drop trigger**: whenever the falling ticker reaches `maxAmount`, the highest armed eligible buyer claims the item and settles on the spot (which won `Dutch Camera` at `₹9,500` on Slide 23!).

**Q23. [Slides 11–13] Why leave multi-unit bundles and Vickrey second-price sealed payouts out of scope?**
* *Answer:* First-price Sealed, descending Dutch, and ascending English already exercise blind custody, time-stepped drops, and live proxy escalations cleanly; combinatorial bundles add NP-hard multi-item matching outside Phase-II goals.

**Q24. [Slide 13] Could someone cheat your `Available = Total - Held` check with 2 simultaneous requests?**
* *Answer:* No — `SELECT ... FOR UPDATE` locks that user's `Wallet` row first! The second concurrent request waits behind the lock and sees the already-reduced available balance when it finally wakes up.

**Q25. [Slides 8–13] Two-sentence summary: how does AuctionHaus beat Base Paper `[17]`?**
* *Answer:* While Base Paper `[17]` runs basic single-format CRUD auto-bidding, AuctionHaus unifies three formats (`English`, `Dutch`, `Sealed`) with mathematically deadlock-free lock ordering (`Auction -> Sorted Wallets`) and atomic proxy stepping inside single transactions. On top of `[17]`, we add a **12.8x** Redis surge buffer (`HTTP 202`), **sub-millisecond** online fraud AI, and **SHA-256 commit-reveal**.

---

### Section C: Architecture, Flowcharts & System Analysis (Slides 14–18)

**Q26. [Slide 14] What stops bots from winning English auctions in the final 0.5 seconds ("sniping")?**
* *Answer:* Anti-sniping (`extensionSeconds`): if a manual bid arrives inside the closing window, `endTime` jumps forward atomically inside the transaction and pushes the extended countdown to everyone live.

**Q27. [Slide 14] What happens if a Dutch auction falls past `reservePrice` with zero buyers?**
* *Answer:* The price dropper stops cleanly at the floor and ends the item unsold (`zero` charges, `zero` settlements) — demonstrated by Slide 21's `Lot 002: Dutch Unsold Sports Coupe`.

**Q28. [Slide 15, `image3.png`] Why does Column 1 (`Client Sync Layer`) need BOTH Socket.IO AND "Reconnect Refresh"?**
* *Answer:* When Wi-Fi drops for 3 seconds, Socket.IO does not replay missed messages automatically. Re-fetching via REST the moment the socket reconnects ensures buyers never stare at an outdated price.

**Q29. [Slide 15, `image3.png`] Explain the dotted `Burst Queue` arrow on Slide 15.**
* *Answer:* Normal traffic routes directly (`2. Route Bid`) into database locks (`HTTP 201`). Burst traffic switches onto the dotted path into Redis (`HTTP 202 Accepted`), letting the queue worker drain bids into Postgres one-by-one calmly.

**Q30. [Slide 15, `image3.png`] Why isolate `Auction Rooms`, `User Alerts`, and `Admin Threat` on separate Socket channels?**
* *Answer:* Keeps personal outbid/sealed notices (`user:<id>`) and sensitive shill risk scores (`admin:fraud`) strictly private away from public `auction:<id>` watchers.

**Q31. [Slide 16, `image4.png`] Look at Stage 1 (`2. Traffic Mode?`): how does the server switch between Normal (`201`) and Spike (`202`)?**
* *Answer:* Express exposes dedicated direct (`POST /bids/...` returning `HTTP 201`) and Redis-buffered (`POST /bids/.../stream` returning `HTTP 202`) endpoints (`BID_SEQUENCER=true`), letting k6 benchmarks or burst-routed clients hit the queue seamlessly before entering the exact same Stage 2 database lock engine.

**Q32. [Slide 16, `image4.png`] Explain simply WHY locking `Auction 1st -> Wallets Sorted 2nd` guarantees zero deadlocks.**
* *Answer:* Deadlocks only occur when Transaction A holds Lock 1 waiting for Lock 2, while Transaction B holds Lock 2 waiting for Lock 1. Because every transaction grabs `Auction` first and then locks wallets **strictly A-to-Z**, everyone climbs the stairs in the exact same direction — impossible to form a circle!

**Q33. [Slide 16, `image4.png`] What happens on branch `5B. Safe Rollback` if a bid was already given `HTTP 202` in Stage 1?**
* *Answer:* If another bid ahead in the queue raised the price or spent the buyer's wallet before this queued ticket reached Stage 2, Postgres safely rolls back branch `5B` with zero broken balances and alerts the user without crashing the queue consumer!

**Q34. [Slide 16, `image4.png`] Why MUST Stage 3 (`Live Room Push` & `5-Clue Fraud`) happen ONLY *after* `5A. Single Atomic Commit`?**
* *Answer:* Sending Socket alerts *before* Postgres commits would show fake prices to browsers if the transaction rolled back a moment later, AND holding database locks open while doing network IO slows everybody else down.

**Q35. [Slide 17] How does the Atomic Ladder save steps without hanging if budgets are far apart?**
* *Answer:* All active proxies load once into RAM sorted highest-max-first; the stopping ceiling is clamped tightly to **just above the runner-up** (`max 100,000` safety limit), writing each `[A]` rung cleanly in one uncontended transaction (`a few milliseconds` for 8 rungs!).

**Q36. [Slide 17] Walk through `totalBalance`, `heldBalance`, and `available` when B outbids A on an English item.**
* *Answer:* Say A bid `₹1,400` (`Total ₹5,000, Held ₹1,400, Avail ₹3,600`), and B has `Total ₹5,000, Held ₹0`. When B bids `₹2,000`: (1) A's hold drops to `₹0` (`Avail` returns to `₹5,000`, `BID_RELEASE` logged); (2) B's hold jumps to `₹2,000` (`Avail ₹3,000`, `BID_HOLD` logged). Neither user's `totalBalance` changes until someone actually wins!

**Q37. [Slide 17] How does `Settlement` stop two workers from paying the seller twice?**
* *Answer:* `Settlement.auctionId` has a Postgres **`@unique`** database constraint. Even if two settlement timers collide, Postgres approves #1 and throws unique violation `P2002` at #2, exiting cleanly with zero duplicate payout.

**Q38. [Slide 18] Name the `12 core models` listed in your schema (`Slide 18`) cleanly.**
* *Answer:* `User`, `Wallet`, `Transaction`, `Auction`, `Bid`, `AutoBid`, `WatchlistItem`, `Notification`, `Rating`, `FraudFlag`, `BidCommitment`, `Settlement`.

**Q39. [Slide 18] Slide 18 lists `Supertest` under Testing — are all routes covered by live Supertest integration tests?**
* *Answer:* Honest answer (Trap 6!): `supertest` is installed in `back/package.json` `devDependencies`, while our current 27 Jest suites (`132` tests) test service, worker, and socket units directly with mocks, paired with live end-to-end HTTP testing via **Grafana k6** and our **TypeScript bot simulator**.

**Q40. [Slide 18] Why list 4 "Planned Engineering Hardening" flaws openly at the bottom of Slide 18?**
* *Answer:* Auditing your own gaps (`Buy-Now` available-balance check, safe `[A]` proxy fraud scoring, shared Redis fraud graph, Redis stalled-job reclaim) shows engineering maturity and prevents surprises when reviewers inspect the code!

---

### Section D: Comparisons — Commercial, Base Paper `[17]` & Blockchain (Slides 19–20)

**Q41. [Slide 19] Where do BOTH commercial auction sites and earlier academic papers `[17]`–`[39]` fall short compared to Slide 19?**
* *Answer:* Commercial sites run at huge scale as closed-source black boxes (hidden proxy rules, zero verifiable ledger audit), while prior student/research papers `[17]`–`[39]` mostly implement single-format CRUD bidding without sorted multi-wallet lock ordering, Redis burst queues, or sub-ms online fraud AI.

**Q42. [Slide 19] Isn't comparing against commercial platforms unfair on throughput?**
* *Answer:* We never claim global commercial user volume; Slide 19 compares **features and architectural transparency** — open verifiable step traces (`[M]`/`[A]`), provable lock hierarchies, reproducible load scripts, and unified three-format escrow in one open suite.

**Q43. [Slide 20] Four quick upgrades AuctionHaus adds directly on top of Base Paper `[17]`:**
* *Answer:* (1) Three formats instead of one; (2) Deterministic `[M]`/`[A]` atomic ladders with deadlock-free sorted wallet locks; (3) Redis `HTTP 202` burst buffer (`725.1 req/sec` queue ingress); (4) Sub-millisecond 5-clue AI shill detector + off-chain SHA-256 commit-reveal.

**Q44. [Slide 20] Doesn't a centralized Postgres database require trusting the server owner more than a Blockchain smart contract (`[30, 31]`)?**
* *Answer:* Yes — custodial SQL assumes a trusted operator (typical for institutional/college/B2B portals where users won't pay ETH gas fees or wait 15 seconds per bid). Adding off-chain SHA-256 digital envelopes (`Slide 24`) still prevents even server admins from peeking at sealed bids before close!

**Q45. [Slide 19–20] Why include reproducible k6 & TS bot simulations in the comparison?**
* *Answer:* Anyone can paste screenshots of clicking 2 bids locally; providing scripted `1/10/100`-VU k6 runs (`Slide 26`) and deterministic FNV-1a bot evaluations (`Slide 27`) makes every latency and F1 number repeatable by examiners.

**Q46. [Slide 19] Why pick 5-clue Logistic Regression instead of complex Deep Learning / Graph Neural Nets from `[35]`–`[42]`?**
* *Answer:* Neural nets need heavy Python/GPU sidecars adding 10–100+ ms delays per bid. Plain Logistic Regression takes `5` multiplications right inside Node memory (**`0.093 ms` median**, `0.421 ms` 95th percentile), hits **`0.923`–`0.932` F1**, and prints clear human reasons (`"same seller across 3 auctions"`) for admins.

**Q47. [Slide 20] Why support BOTH Direct (`HTTP 201`) and Stream Queue (`HTTP 202`) instead of sending everything through Redis?**
* *Answer:* During normal traffic (`1–10` users), going directly to Postgres takes just `21–86 ms` and gives the browser the final result synchronously inside one click. During flash surges (`100` users), Direct gets stuck at `1,228 ms` with `959` stale rejections, so Redis `202` absorbs the stampede smoothly and updates screens over Socket.IO.

**Q48. [Slide 20] In Stream Queue (`HTTP 202`), who wins if two people bid at the exact same moment?**
* *Answer:* Redis adds sequential IDs cleanly in single-threaded arrival order, and the consumer drains tickets FIFO one-by-one — strictly first-come, first-served without DB thread chaos.

**Q49. [Slide 19] How does AuctionHaus break ties fairly if Two and One both set `maxAmount = ₹2,000`?**
* *Answer:* **`createdAt ASC`** — whoever registered their `₹2,000` limit earlier wins cleanly! Joining late at the exact same cap never steals lead priority.

**Q50. [Slides 19–20] Could a seller switch a live English auction to Dutch mid-way?**
* *Answer:* No — `Auction.format` stays locked once live because each format runs incompatible escrow rules, drop clocks, and auto-bid logic.

---

### Section E: Live Demo Screenshots & Visual Traps (Slides 21–25)

**Q51. [Slide 21, `image5.png`] Look at the footer of your landing screenshot: why does it say `NODE 18 + POSTGRES 15` (`Protocol 1.0.4`) when your CI runs Node 20?**
* *Answer:* Honest answer (Trap 5!): that footer line in `image5.png` was a static design label rendered in our 12 Nov demo build, whereas actual workspace/CI containers run Node 20 + Postgres 15/16 (`Slide 18`).

**Q52. [Slide 21, `image6.png`] Your `12 Nov` demo catalogue shows `Lot 002`: `"Dutch Unsold Sports Coupe"` dated `14 Nov 2026`. Why show an unsold item dated two days ahead?**
* *Answer:* `14 Nov 2026` was the seeded closing timestamp of that Dutch lot (`2 days` out from `12 Nov`), and including `"Dutch Unsold Sports Coupe"` demonstrates our reserve-price unsold floor path right beside active `Lot 001` (Sealed `₹5,000`) and `Lot 003` (English `₹1,000`).

**Q53. [Slide 21, `image6.png`] All 3 catalogue lots are listed `by Hoster`. What stops `Hoster` from bidding on their own items?**
* *Answer:* `bid.service.ts` and `auto-bid.service.ts` strictly forbid `sellerId === bidderId` (`HTTP 403`). When dishonest sellers enlist accomplice accounts (`One`, `Three`), the 5-clue fraud detector catches them by watching `Same-Seller Habit` and `Ping-Pong Reciprocity`.

**Q54. [Slide 22, `image7.png`] Trace `Smart Modular Synthesizer` (`Start ₹1,000, Step ₹100`): why did bidding stop at `₹2,100` (`Two WINNING`) when `One` capped at `₹2,000` and `Two` capped at `₹2,500`?**
* *Answer:* You never pay your whole secret max (`₹2,500`) — you only pay **one `₹100` step above the runner-up (`One` = `₹2,000`)**! After `Three`'s `₹1,400` manual bid, `One` and `Two` step up cleanly `1,500 -> 1,600 -> 1,700 -> 1,800 -> 1,900 -> 2,000` (`One` taps out), and `Two` places one final decisive rung at **`₹2,100`**!

**Q55. [Slide 22, `image7.png`] Why do `Three`'s manual `[M]` `₹1,400` (`03:04:27`) and all `7` `[A]` counter-bids (`03:04:28`) show `11 entries` happening within 1 second?**
* *Answer:* Because `processAutoBidLadder` runs **all 7 `[A]` counter-bids inside one single database commit** triggered immediately after `Three`'s manual bid (`plus` initial earlier seed entries = `11` total rows) — proving atomic speed without slow polling loops!

**Q56. [Slide 22, `image7.png`] Why did the top bell badge hit `4` persistent notifications during that ladder?**
* *Answer:* Post-commit notification alerts fired cleanly for `Three` (outbid), `One` (outbid notifications as the ladder passed their limits), and `Two` (leading status update), saved persistently so users see why they lost or won.

**Q57. [Slide 22, `image7.png`] If `Three` immediately places a manual `[M] ₹2,200` bid right after `₹2,100`, what happens next?**
* *Answer:* `Three` temporarily leads at `₹2,200` (releasing `Two`'s `₹2,100` hold), then `Two`'s still-live `₹2,500` proxy fires one automatic step upward to **`[A] Two ₹2,300`**, re-holding `₹2,300` and sending `Three` an outbid alert!

**Q58. [Slide 23, `image8.png`] On `Dutch Camera` (`Start ₹10,000, Drop ₹250 / 60s`), `Two` auto-accepted at `₹9,500`. What if BOTH `One` and `Two` set `₹9,500` auto-accept?**
* *Answer:* Eligible `AutoBid` triggers sort **highest ceiling first**, breaking exact ties by **earliest signup (`createdAt ASC`)**. Winner #1 buys and settles on the spot (`SETTLED`); loser #2 pays zero!

**Q59. [Slide 23, `image8.png`] What is Certificate `AH-7B491789-2026`?**
* *Answer:* An auditable settlement certificate ID generated from the unique `Auction` / `Settlement` record and settlement year (`12 November 2026`), linking winner `Two` and seller `Hoster` directly to the paid `Settlement` receipt.

**Q60. [Slide 23, `image9.png`] WAIT A SECOND! Look at `Two`'s wallet history in `image9.png`: `BID HOLD -₹9,500` AND `PAYMENT -₹9,500`! Did you double-charge `Two` `₹19,000`?!**
* *Answer:* **No!** That's standard hold-then-settle ledger accounting:
  1. `BID HOLD -₹9,500` only freezes `availableBalance` (`heldAmount` goes up, **`totalBalance` stays intact** — notice earlier pairs like `BID HOLD -₹1,200` + `BID RELEASE +₹1,200` unfreezing cash cleanly).
  2. When Dutch settlement completes immediately, `PAYMENT -₹9,500` deducts `₹9,500` from **both `heldAmount` (clearing the hold to `₹0`) and `totalBalance`**, transferring `₹9,500` **once** to `Hoster`!

**Q61. [Slide 24, `image10.png`] In `Sealed Collectible`, `Two` bid `₹750`, so why does the big public box say `CURRENT BID ₹500` (`1 entry`)?**
* *Answer:* Public sealed APIs and sockets intentionally hide competitor bid amounts and keep the public display anchored at opening `startingPrice` (`₹500`) so rivals cannot guess anyone's valuation — only `Two`'s private banner displays `"YOUR SEALED BID ₹750"`.

**Q62. [Slide 24, `image10`–`image12`] Explain why `image10` says `"YOUR SEALED BID ₹750"`, while `image12` shows `"Two Winner ₹900"`!**
* *Answer:* Crucial honest detail (Trap 4!): the upper box (`₹750`) is our ordinary database-backed Sealed Auction flow (`Bid` table), whereas the lower `[C6 / W1]` **`Cryptographic Sealed Bid`** box (`₹900`) is a standalone SHA-256 Commit-Reveal proof module (`BidCommitment` table). Both work cleanly side-by-side on the page today, and uniting cryptographic reveal directly with `Settlement` payout is Future Scope #4.

**Q63. [Slide 24, `image11`–`image12`] How was `Hash: 1b02d572...fd13` verified using `nonce: 0ab7741d...1ea83175bc9589e4a6649d`? Why hash `bidCents`?**
* *Answer:* Both browser and backend convert the price into exact integer paise hex (`"bidCents:nonce"`), hashing with `SHA-256`. Using integer sub-units guarantees `"900"` vs `"900.00"` formatting never causes false verification failures!

**Q64. [Slide 24, `image11`–`image12`] What stops a dishonest buyer from changing their sealed bid after closing, or refusing to reveal?**
* *Answer:* **Changing fails immediately** because changing even 1 paisa completely scrambles the SHA-256 hash (`"Hash mismatch"`). Refusing to reveal disqualifies the commitment (`forfeiture deposit / collateral penalty` applies once wired into production settlement in Future Scope #4).

**Q65. [Slide 25, `image13.png`] EXPLAIN THIS: Slide 23 sold a camera for `₹9,500`, yet Slide 25 Admin prints `REVENUE: ₹0`!**
* *Answer:* Trap 2! Our own code audit in `admin.service.ts` (`getDashboardStats`) spotted why: `escrow.service.ts` logs double-entry `PAYMENT` records (`-₹9,500` paid out by buyer `Two` AND `+₹9,500` received by seller `Hoster`, with `0%` platform fee). Summing raw `Transaction.amount` across all `PAYMENT` rows literally cancels `-9,500 + 9,500 = ₹0`! Summing `Settlement.amount` (GMV) or positive-only `PAYMENT` rows fixes that display metric in 1 line.

**Q66. [Slide 25, `image14.png`] Look right beside it: `Detector: Offline`, `Live events: 0`, yet right underneath it shows `Open flags (DB): 4` and `P95 0.421 ms`!**
* *Answer:* Trap 3! In the `/admin/fraud` page, `Detector: Offline` only reflects whether a live WebSocket `fraud:flag` alert arrived **since opening that browser tab** (`Live events: 0` because nobody submitted a shill bid during screenshot capture). Meanwhile, the `4` saved Postgres alerts and **`0.093 ms` / `0.421 ms`** server scoring speeds load via live REST polling (`/api/fraud/flags`, `/api/fraud/perf`), proving the server engine WAS running!

**Q67. [Slide 25, `image14.png`] Read the bottom telemetry card (`Auctions: 3, Bidders: 3, Bids in window: 5, Approx. Memory: 2.1 KB, Flag Threshold: 0.50`) in plain English.**
* *Answer:* Inside that live 30-minute window, the backend tracked `5` recent bids across `3` items and `3` buyers using just **`2.1 KB` of RAM**, scoring each bid in **`0.093 ms` median (`0.421 ms` slowest of last 5)** and flagging scores `>= 50%` (`0.50`).

**Q68. [Slide 25, `image13.png`] Who are the `5` users (`Hoster, Three, Two, One, Admin`) and why wasn't `Admin` bidding?**
* *Answer:* Our seeded accounts (`seed-demo.ts`): `Hoster` (Seller), `One`, `Two`, `Three` (Bidders), and `Admin` (`ADMIN` role restricted cleanly by RBAC middleware to `/admin` moderation views).

**Q69. [Slides 21–25] Are `12 November 2026` screenshots static Figma mockups or real captured UI?**
* *Answer:* Authentic captures from running the live local Next.js + Postgres + Redis stack (`localhost:3000`) — complete with live SHA-256 digests (`image11`), real `BID_HOLD`/`PAYMENT` ledger trails (`image9`), and microsecond `LatencyRing` timings (`image14`).

**Q70. [Slide 25, `image14.png`] If 5 bids took `2.1 KB` RAM, what happens at 100,000 bids? Will Node crash out-of-memory?**
* *Answer:* No — lazy pruning automatically erases events older than **`30 minutes`** (`WINDOW_MINUTES = 30`). Even `100,000` bids crammed into a single 30-minute window only occupy `~42 MB` RAM, and moving graph buckets to Redis (`Future Scope #3`) decouples heap usage completely.

---

### Section F: Load Tests & AI Fraud Charts (Slides 26–27)

**Q71. [Slide 26, `image15.png`] At 100 simultaneous VUs on Direct (`HTTP 201`), why did speed dip slightly (`58.1 -> 56.5 req/s`) while 95%-wait exploded `14x` to `1,227.7 ms`?**
* *Answer:* Every Direct bid targeting the same auction fights over **one single Postgres row lock (`FOR UPDATE`)**. That serial lock tops out around `~58` writes/sec — stacking `100` callers creates a 99-deep line waiting behind that lock, bloating tail waits above `1.2 seconds` while actual commits stall!

**Q72. [Slide 26, `image15.png`] Why did Direct fail `959` requests with `HTTP 400` at 100 VUs? Did the server crash?**
* *Answer:* Zero `500` crashes! Those `959` errors are wasted **stale-price rejections**: 100 bots read the same price simultaneously and send overlapping bids; winner #1 commits and bumps `currentPrice`, so the next 99 wake up behind the lock, fail `"Bid too low"`, and throw `HTTP 400` after wasting precious DB lock time!

**Q73. [Slide 26, `image15.png`] Look at your disclaimer: `"Stream Admission = XADD, NOT DB commit"`. Isn't comparing `725.1` (`202`) vs `56.5` (`201`) misleading?!**
* *Answer:* That exact footnote proves we are **not** hiding the difference! Slide 26 compares front-door **admission capacity under a stampede** (`725.1 req/sec` accepted smoothly at `45.8 ms` with zero dropped doors vs synchronous Postgres stalling at `1,227.7 ms`). And when asked about disk writes, we state our **IEEE ICDDS consumer persistence rate (`182.4 bids/s` at `410 ms` — `6.1x` faster DB saves than Direct `30.0 bids/s`)**!

**Q74. [Slide 26, `image15.png`] If 100 concurrent callers submit stale bids into Redis `XADD`, don't they still fail later inside the worker?**
* *Answer:* Yes, stale prices still safely roll back (`Branch 5B`) cleanly **without jamming 100 HTTP sockets or exhausting Postgres's connection pool** — and staggered valid bids drain smoothly at full speed (`182.4 bids/sec`).

**Q75. [Slide 26] Why didn't Slide 26 print `182.4 bids/s` directly on the bar chart?**
* *Answer:* Because Slide 26 plots our reproducible `paper/figures/k6_results.json` HTTP client comparison (`HTTP 201` Direct vs `HTTP 202` Stream enqueue); keeping both metrics crystal clear prevents conflating front-door HTTP latency with background consumer drain speed.

**Q76. [Slide 26, `image15.png`] Even with just 1 single bot (`1 VU`), why is Stream almost `4x` faster (`5.7 ms` vs `21.7 ms`)?**
* *Answer:* Writing one append entry into Redis RAM (`5.7 ms`) avoids PostgreSQL transaction start, row locking, bid insert, ledger audit insert, and WAL disk flush (`21.7 ms`), while single-VU pacing caps closed-loop throughput around `8–9.5 req/sec`.

**Q77. [Slide 27, `image16.png`] Name all 5 behavioral clues your AI Fraud Detector checks.**
* *Answer:* (1) **Reaction Speed** (how quickly someone bids right after a rival — `200–800 ms` bot bursts); (2) **Bidding Pace** (bids per minute over last 30 min); (3) **Minimum-Step Habit** (always poking `1.0x` minimum increment like a script); (4) **Same-Seller Habit** (#1 clue — repeatedly appearing across multiple auctions by the *same seller*); (5) **Back-and-Forth Ping-Pong** (two accounts mutually outbidding each other).

**Q78. [Slide 27, `image16.png`] Why did the basic Count Baseline (`bids > 10`) score `0.000 F1`?**
* *Answer:* Because on realistic 60-second runs (`91` bids total), sneaky shills place `3–5` strategic bids per item without crossing `10` outbids on one single lot — catching **zero** shills (`0.000`)!

**Q79. [Slide 27, `image16.png`] On the 91-bid test, the 1-clue cutoff (`Same-Seller > 1.50`) scored `100%` precision (`0.857` F1), whereas your 5-clue model (`0.35`) scored `85.7%` precision (`0.923` F1). Why pick `0.35`?**
* *Answer:* Look at **Recall**: the 1-clue stump missed **25% of shills** (`Recall = 0.750` — letting first-lot shills slip right past!). At `0.35`, our 5-clue model catches **100% of shills (`Recall = 1.000`)** while only raising mild false flags (`14.3%`) — right trade-off since a human Admin reviews every alert before suspending anyone!

**Q80. [Slide 27, `image16.png`] Your Ablation table shows dropping timing, pace, and minimum-step clues left F1 unchanged at `0.923` (`0.000` drop)! Why keep those 3 clues?**
* *Answer:* On our small 17-bid test split, shills were already cleanly separated by `Same-Seller Habit` + `Ping-Pong`. We keep timing/pace/increment clues because in real life, a brand-new shill burner bidding super fast on just **1 auction** (`Same-Seller = 1`) gets caught by bot speed + `1x` scripting even before multi-lot history builds up!

**Q81. [Slide 27, `image16.png`] Why did removing `Same-Seller Habit` cause the biggest crash (`-0.095` to `0.828` F1), followed by `Ping-Pong` (`-0.066` to `0.857`)?**
* *Answer:* Because a shill's whole job is raising one partner seller's payouts across lots (`Same-Seller`), often assisted by an accomplice bouncing bids back and forth (`Ping-Pong`). Remove those two relational clues and bots start blending into legitimate fast buyers!

**Q82. [Slide 27, `image16.png`] Compare the `91`-bid run (`0.923` @ `0.35`) against `Review 1 v13` (`1,550` bids, `0.932` @ `0.45`). Why grow to `1,550` bids?**
* *Answer:* Having only `17` test bids gives coarse jumps (`1` changed bid moves F1 several points). Scaling to `1,550` synthetic bids (`423` test rows) gave smooth decision statistics, raising Precision to `87.2%` while keeping `100%` Recall (**`0.932` F1**) at cutoff `0.45`.

**Q83. [Slide 27] If `0.45` gave `0.932` F1, why set the live app cutoff conservatively at `0.50` (`Pending` live check)?**
* *Answer:* Real shoppers browse noisier patterns than clean synthetic scripts; starting live at `0.50` avoids alert fatigue for admins while real marketplace data collects for calibration.

**Q84. [Slide 27] How does Logistic Regression run in `< 0.5 ms` without a Python microservice?**
* *Answer:* `train.ts` learns the 5 clue weights offline and writes them as static TypeScript constants directly into `fraud.classifier.ts` — runtime prediction just multiplies `5` numbers, adds the bias, and passes through `1 / (1 + e^-score)` in pure V8 RAM!

**Q85. [Slide 27] How do you guarantee test bids never leaked into training (`train / test` split)?**
* *Answer:* `splitTrainTest` hashes every `bidId` with deterministic FNV-1a (`80%` train / `20%` test), computing feature averages and standard deviations **strictly on train** before scoring `test`.

**Q86. [Slide 27] How could a clever fraud ring beat your detector tomorrow?**
* *Answer:* Using **disposable seller accounts** (one new seller ID per item resets `Same-Seller Habit` to `1`) AND pausing `> 30 minutes` between fake bids (`edges expire out of 30-min RAM`). Mitigations: real KYC (`Future Scope #1`), device/IP clustering, and longer Redis graph windows (`Future Scope #3`).

---

### Section G: Future Scope, References & Publication Proofs (Slides 28–34)

**Q87. [Slide 28] Why do Slide 28's Future Scope bullets mirror Slide 18's Engineering Hardening bullets?**
* *Answer:* Honest alignment: every boundary we spotted auditing our Phase-II code (`Slide 18`) flows directly into clear Phase-III build goals (`Slide 28`).

**Q88. [Slide 28] If you add Razorpay/Stripe (`Future Scope #1`), won't external bank latency ruin your `FOR UPDATE` row locks?**
* *Answer:* Never call Razorpay/Stripe inside a bid transaction! Payments stay **async webhooks** topping up `Wallet.totalBalance` first (`DEPOSIT`). Once cash sits safely in our internal ledger, live bids only touch local PostgreSQL (`< 50 ms`) with zero external network delays inside locks!

**Q89. [Slide 28] Explain Future Scope #2 ("stalled queue reclaim + post-tx socket safety").**
* *Answer:* (1) If a Redis consumer crashes after pulling a bid before sending `XACK`, running periodic `XAUTOCLAIM` recovers stranded entries cleanly; (2) pairing Socket emits with an outbox table protects instant pushes even if Node dies milliseconds after Postgres `COMMIT`.

**Q90. [Slide 28] Why didn't you run `[A]` auto-bid steps straight through `FraudEngine` (`Future Scope #3`)?**
* *Answer:* Because our solver generates 7 `[A]` steps in `1 millisecond` (`Slide 22`)! Scoring automated rungs as human reaction speeds would falsely accuse every proxy bidder of bot speed; Future Scope #3 scores suspicious *proxy ceiling setup patterns* instead.

**Q91. [Slide 28] What needs to connect for Future Scope #4 ("End-to-end cryptographic sealed payout")?**
* *Answer:* Lock forfeiture deposits when submitting SHA-256 commitments (`COMMIT` phase), verify matching preimages (`REVEAL` phase), and rank verified `BidCommitment` amounts (`₹900`) straight into `Settlement` payout instead of ordinary unhashed `Bid` rows (`₹750`).

**Q92. [Slides 29–31] What is Reference `[43]` (`40080c24ba68450b34b457788182274c62431647`)?**
* *Answer:* Our exact 40-character Git repository commit SHA pinned so examiners/readers can inspect the exact frozen AuctionHaus source code behind all metrics.

**Q93. [Slides 29–31] Why split References `[14, 17–42]` from `[1–13, 15, 16, 43]`?**
* *Answer:* Slides 29–30 group academic survey/research foundations (`[14], [17–42]`), while Slide 31 groups engineering tools, runtime specs, and repository artifact `[43]`.

**Q94. [Slide 32, `image17`–`image19`] Recite the verified IEEE proof details cleanly.**
* *Answer:* Official Microsoft CMT acceptance email (`Mon 19/10/2026 14:28` to **`Nitin A Rane`**) for **5th IEEE ICDDS 2026**, paper title ***"Atomic Ladder Execution: A Serializable Protocol for Concurrent Proxy Bidding in Real-Time Auction Platforms"***, PDF eXpress ID **`72315X`**, camera-ready deadline **`30 Oct 2026`**.

**Q95. [Slide 32] Does the IEEE ICDDS paper cover the AI fraud module (`Slide 27`)?**
* *Answer:* No — keep scopes strictly truthful! The accepted IEEE ICDDS paper strictly covers the 3-format engine, Atomic Ladder Protocol, sorted lock hierarchy, settlement idempotency, and dual-mode k6 throughput. The 5-clue live AI fraud engine and bot simulator sit separately as AuctionHaus's built-in integrity subsystem.

**Q96. [Slide 33, `image20.jpg`] Does Slide 33 (`"Your response has been recorded."`) mean KSCST funded/approved the project?**
* *Answer:* No — it explicitly proves **submission** to the **KSCST Student Projects Programme (SPP) 50th Series (Golden Jubilee) : 2026 - 2027** (ARTPARK / IISc Bengaluru), matching Slide 2 (`"16. KSCST submission proof"`), whereas Slide 32 is acceptance proof for IEEE.

**Q97. [Slide 2 Item 17 vs Slides 32–34] WHERE IS THE PATENT SUBMISSION PROOF LISTED ON SLIDE 2?!**
* *Answer:* Direct, calm answer (Trap 1!): Item 17 was kept in Slide 2's outline checklist, while only IEEE (`Slide 32`) and KSCST (`Slide 33`) screenshots were inserted in this Phase-II review file (`Slide 34` is Thank You). Our complete **Indian Form 2 Provisional Patent draft** (independent + dependent claims + architecture disclosures for Atomic Ladder Execution) is written and stored inside `paper/patent-draft.md` ready for official IPO filing!

**Q98. [Team Roles] If the panel asks `"Who built what?"` across your 4 `7D` members (`Nitin`, `Om`, `Pratham`, `Reeshav`), how should you divide ownership clearly tonight?**
* *Answer:* Align explicitly before tomorrow along the 4 crisp pillars matching Slides 14–27:
  1. **Escrow, Database Locks & Core Bidding/Settlement** (`schema`, `bid.service`, `escrow.service`)
  2. **Atomic Auto-Bid Ladder Solver, Redis Burst Queue, Workers & k6 Benchmarks** (`workers/index.ts`, `bid.sequencer.ts`, `k6`)
  3. **Next.js 16 Frontend UI, Live Socket.IO Sync, Dutch/Sealed Workflows & SHA-256 Commit-Reveal** (`front/`, `socket.gateway.ts`, `commitment.service.ts`)
  4. **AI 5-Clue Online Fraud Graph, TypeScript Bot Simulator & Paper/Publication Packaging** (`fraud/*.ts`, `packages/simulator`, IEEE/KSCST).

**Q99. [No-WiFi Demo Fallback] If localhost/Docker refuses to start tomorrow, how do you defend the entire system in 60 seconds using Slides 21–27?**
* *Answer:* Walk straight across the real screenshots: **Slide 21** proves 3 unified formats (`Lot 001`–`003`); **Slide 22** proves deterministic 7-rung English proxy execution (`₹1,400 -> ₹2,100`) with `[M]`/`[A]` audit rows; **Slide 23** proves Dutch auto-accept (`₹9,500`, `AH-7B491789-2026`) and clean `BID HOLD -> PAYMENT` ledger conservation; **Slide 24** proves frozen public sealed pricing (`₹500`) + verified SHA-256 nonce reveal (`₹900`); **Slides 25–27** prove sub-ms fraud latency (`0.421 ms`, `2.1 KB`), `725.1 req/sec` queue surge absorption, and `0.923–0.932` AI F1!

**Q100. [Closing Knockout Question] "What was the single hardest engineering bug you solved, and which slides prove it?"**
* *Answer:* Stopping concurrent **wallet double-spends / database deadlock crashes (`40P01`)** and **`959`-rejection synchronous lock thrashing** when 100 buyers stampede the same auction. Sorting every database lock **`Auction 1st -> Wallets A-to-Z 2nd`** (`Slide 16`) kills deadlocks forever while preserving every step of proxy history (`Slides 22–23`), and separating incoming spikes into `HTTP 202` Redis Streams pushes front-door burst throughput **`12.8x` higher (`725.1 req/sec`, `45.8 ms`) with zero rejections** (`Slide 26`)!
