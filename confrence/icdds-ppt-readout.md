# Slide-by-Slide Readout + Plain-English Guide (Slides 1 to 20)

**Venue:** 5th IEEE ICDDS 2026 | Paper ID `1255`  
**Deck:** [Atomic_Ladder_ICDDS2026_Final.pptx](file:///e:/project/auctionhaus/confrence/Atomic_Ladder_ICDDS2026_Final.pptx) (`20` Light Slides) | **Companion Guide:** [knowledge.md](file:///e:/project/auctionhaus/confrence/knowledge.md)  
**Target Slot:** `15` Minutes (`~14` min talk + `1` min buffer before Q&A)

> **How to Use This File Tomorrow:**  
> Every slide below gives you TWO modes:
> 1. **Plain-English Explanation ("Get the Slide") + 3 Memory Hooks:** Read this once so you truly understand *why* the slide exists and can talk naturally in your own words without staring at notes.
> 2. **Ready-to-Read Speech ("Readout"):** A smooth conversational script whenever you want exact wording, plus a 1-line interruption comeback.

---

## Slide 1: Title Hero (`0:00 - 0:45` | 45 sec)
- **What Is On Screen:** Headline *"One auction. A hundred late bids. Zero lost history."*, Paper ID `1255`, NHCE Bengaluru authors, and 3 bottom promise cards (`COMPLETE HISTORY`, `DEADLOCK-FREE LOCKS`, `FLASH-CROWD SCALE: 6.1x`).
- **Understand This Slide in Plain English:**  
  This opening slide hooks the audience immediately with a real-life headache: in the final seconds of a popular online auction, hundreds of people click bid at once AND hidden auto-bid bots counter-bid behind the scenes. Usually websites cheat either by deleting step-by-step history or by letting database threads crash into each other. Your paper delivers all three promises cleanly at the same time: full history, zero crashes, and high speed under crowds.
- **Memory Hooks (Speak From Your Mind):**
  - End-of-auction rush = 100 humans + hidden bots + real wallet money moving simultaneously.
  - Usual trade-off: lose audit logs OR crash in database deadlocks.
  - Our promise (`3 bottom cards`): 100% history, A-to-Z deadlock-free locks, `6.1x` faster commits.
- **Ready-to-Read Speech:**
  > "Good morning session chairs and panelists. Imagine the last three seconds of a high-stakes online auction. A hundred shoppers click bid at once, hidden automated proxy bots wake up to defend their owners' limits, and real wallet cash freezes and refunds every millisecond.
  >
  > Most platforms survive that rush by taking dangerous shortcuts: either deleting step-by-step history or crashing inside database deadlocks. Today I am presenting *Atomic Ladder Execution*, our protocol inside *AuctionHaus* that keeps 100% audit logs, removes deadlocks, and scales flash crowds together."
- **If Interrupted Here:** *"Is this a database paper or an auction economics paper?"* -> *"Both together: turning Nobel-winning second-price rules into a deadlock-free PostgreSQL commit scaled by Redis Streams."*
- **Bridge to Slide 2:** *"Let me quickly show how our story flows across four short chapters."*

---

## Slide 2: Presentation Roadmap (`0:45 - 1:15` | 30 sec)
- **What Is On Screen:** Four chapter boxes (`Ch. 01: Context, Motivation & Goals`, `Ch. 02: Problems & Solution`, `Ch. 03: Proofs & Bounded Work`, `Ch. 04: Scale, Findings & Conclusion`).
- **Understand This Slide in Plain English:**  
  Never dump technical architecture on listeners cold without telling them the map first. This slide gives the panel comfort that your 15-minute talk has a logical story: first why real auction platforms need this (`Ch. 01`), then what broke and how we fixed it (`Ch. 02`), why the math holds safely (`Ch. 03`), and finally real numbers (`Ch. 04`).
- **Memory Hooks (Speak From Your Mind):**
  - Ch. 1 (`Slides 3 to 6`): Context, Alice & Bob, Motivation, 4 Goals.
  - Ch. 2 (`Slides 7 to 12`): What broke, our solution design, step-by-step trace.
  - Ch. 3 (`Slides 13 to 14`): Safety proofs and why big budgets don't stall SQL.
  - Ch. 4 (`Slides 15 to 20`): Redis flash crowds, `6.1x` findings, crash recovery, closing.
- **Ready-to-Read Speech:**
  > "Our talk moves across four simple chapters. First, we look at the real auction platform we built and the four goals we set upfront. Second, we examine two common industry designs that broke under load and walk through our solution. Third, we summarize why our math stays deadlock-free and bounded. Finally, we share how Redis Streams handled 100 concurrent bidders and match every finding back to our initial goals."
- **If Interrupted Here:** *"Why wait until Chapter 3 for throughput benchmarks?"* -> *"First we want the lock and audit problem to be crystal clear on one item before throwing 100 users at it."*
- **Bridge to Slide 3:** *"So where did this whole research problem begin? It began when building AuctionHaus."*

---

## Slide 3: Project Context (`1:15 - 2:00` | 45 sec)
- **What Is On Screen:** Pipeline figure `fig12_project_context.png` (`Bidders & Wallets -> Bidding Modes -> Escrow Ledger -> Downstream Feeds`) + 3 bottom cards (`REAL WALLET ESCROW`, `HYBRID LIVE BIDDING`, `AUDITABLE LEDGER + UI`).
- **Understand This Slide in Plain English:**  
  Why couldn't we just treat bids like simple blog comments? Because *AuctionHaus* manages real user bankroll! Buyers put cash in digital wallets beforehand. Every time someone leads an item, their money gets locked safely ("Escrow") so they can't spend the same rupee twice or walk away broke at auction end. When outbid, money immediately unlocks back. Meanwhile, every single bid feeds both live spectator UI screens AND downstream fraud detectors and financial audits.
- **Memory Hooks (Speak From Your Mind):**
  - Built on PostgreSQL 15, Redis 7, Node.js, Socket.IO.
  - Pre-funded wallets (`balance` + locked `heldAmount`).
  - Supports manual live clicks AND secret automatic proxy ceilings.
  - Every move feeds live UI + audit/shill fraud detectors.
- **Ready-to-Read Speech:**
  > "We encountered this engineering challenge while building *AuctionHaus*, our live real-money auction platform powered by PostgreSQL 15, Redis 7, Node.js, and Socket.IO. Unlike simple mock demos that only update a single price number, *AuctionHaus* protects real pre-funded wallets.
  >
  > Users either place manual clicks or register secret proxy ceilings. Every price step must lock the new leader's escrow money and refund the previous leader safely, while feeding live spectator screens and our financial audit and fraud-monitoring pipelines."
- **If Interrupted Here:** *"Why lock wallet escrow during bidding instead of charging a credit card at the end?"* -> *"Pre-funded escrow guarantees a broke buyer can never drive up prices maliciously and vanish when payment comes due."*
- **Bridge to Slide 4:** *"To make this concrete, let's watch two everyday shoppers: Alice and Bob."*

---

## Slide 4: The Bidding Scenario (`2:00 - 2:45` | 45 sec)
- **What Is On Screen:** Alice (`Rs. 1,500` secret max) vs. Bob (`Rs. 1,250` secret max) on a `Rs. 100` step ladder starting from `Rs. 1,000` (`1,000 -> 1,100 -> 1,200 -> 1,300`).
- **Understand This Slide in Plain English:**  
  This slide teaches **proxy bidding + second-price rules** using a tiny arithmetic story everyone gets immediately. Even though Alice is willing to pay `Rs. 1,500`, it isn't fair to charge her `1,500` if Bob only pushes up to `1,250`! Just like eBay: Bob pushes to `1,100` (so Alice's `1,000` unlocks), Alice's bot replies at `1,200` (refunding Bob's `1,100`), and then Bob quits because the next legal `Rs. 100` rung (`1,300`) exceeds his `1,250` limit. So Alice wins cleanly at **`Rs. 1,300`**, saving `Rs. 200`!
- **Memory Hooks (Speak From Your Mind):**
  - Item at `1,000` (Alice leads). Alice secret cap = `1,500`. Bob enters `1,250`. Step = `Rs. 100`.
  - Step 1: Bob bids `1,100` -> Alice refunded.
  - Step 2: Alice counters `1,200` -> Bob refunded.
  - Step 3: Bob (`1,250`) can't afford `1,300` -> Alice pays `Rs. 1,300` and wins!
- **Ready-to-Read Speech:**
  > "Picture an item sitting at Rs. 1,000 led by Alice, who registered a hidden limit of Rs. 1,500. Just before close, Bob submits a ceiling of Rs. 1,250 on a Rs. 100 step ladder.
  >
  > Fair second-price rules ensure Alice does not pay Rs. 1,500 right away. First Bob advances to Rs. 1,100, freeing Alice's Rs. 1,000. Next Alice's proxy automatically counters to Rs. 1,200 and refunds Bob. Finally, because Rs. 1,300 crosses Bob's Rs. 1,250 cap, Bob drops out and Alice wins cleanly at Rs. 1,300. Three tiny steps look effortless on paper, until real money and concurrent database threads collide."
- **If Interrupted Here:** *"Why Rs. 1,300 instead of Rs. 1,250 or Rs. 1,200?"* -> *"Valid bids must land on clean Rs. 100 steps (`1,200`, `1,300`). Stopping at `1,200` would let Alice beat Bob below his `1,250` limit, so `1,300` is the smallest valid step above him."*
- **Bridge to Slide 5:** *"Right away, a smart engineer will ask: why save Steps 1 and 2 at all instead of jumping straight from 1,000 to 1,300?"*

---

## Slide 5: Research Motivation (`2:45 - 3:30` | 45 sec)
- **What Is On Screen:** Flow diagram `fig5_motivation_flow.png` contrasting erased trails vs. saved SQL steps, plus 3 bottom cards (`REGULATORY & WALLET AUDITS`, `FRAUD & SHILL DETECTION`, `DURABLE TRUTH OVER UI TRICKS`).
- **Understand This Slide in Plain English:**  
  Why didn't we just compute `1,300` with math and write ONE database row (`1,000 -> 1,300`)? Imagine opening your bank statement and seeing `Rs. 1,000` jump mysteriously to `Rs. 1,300` by Alice *with Bob completely deleted*! First, auditors and unhappy winners ask who pushed the price up and where wallet holds moved. Second, fraud detection engines look at back-and-forth speed (`Alice -> Bob -> Alice`) and step sizes to catch seller shill rings; deleting middle bids literally makes fraud models blind. Third, browser JavaScript animations vanish if a server crashes or tab refreshes!
- **Memory Hooks (Speak From Your Mind):**
  - Erasing `1,100` & `1,200` makes logs look like Alice overbid herself out of nowhere.
  - Need full SQL steps for: (1) Wallet audit compliance, (2) Shill-bidding AI features (timing gaps + alternation), (3) Durable truth surviving crashes.
- **Ready-to-Read Speech:**
  > "Why keep Steps 1 and 2 instead of jumping straight from Rs. 1,000 to Rs. 1,300? Skipping intermediate bids breaks three real systems at once.
  >
  > First, regulatory and wallet audits: if Alice disputes paying Rs. 1,300, finance teams need proof of every challenger and every escrow release along the way. Second, shill-bidding detection: fraud models analyze step gaps, alternation, and millisecond timing between rivals; deleting middle records blinds those detectors. Third, browser animations vanish on restarts; only durable SQL rows remain trustworthy."
- **If Interrupted Here:** *"Do you train or test an ML fraud model inside this paper?"* -> *"No. Fraud engines are the downstream motivation documented in Section I explaining why real platforms cannot simply throw intermediate rows away."*
- **Bridge to Slide 6:** *"With those motivations clear, we wrote down four strict objectives our new solver had to satisfy."*

---

## Slide 6: Objectives & Goals (`3:30 - 4:10` | 40 sec)
- **What Is On Screen:** Four crisp cards: `GOAL 01: 100% Audit Log Fidelity`, `GOAL 02: Fair Second-Price Settlement`, `GOAL 03: Deadlock-Free Replay Determinism`, `GOAL 04: Burst-Ready Throughput`.
- **Understand This Slide in Plain English:**  
  This slide lays out the report card we will grade ourselves against at the end (`Slide 19`). Notice we refused to cheat: anyone can make an auction fast by deleting history, and anyone can keep full history if only 1 person bids per minute. Our challenge was getting ALL FOUR at once: every single bid row saved (`100%`), exact second-price money fairness, zero deadlocks + identical repeatable logs (`1` SHA-256 hash), AND smooth speed when 100 users bid together!
- **Memory Hooks (Speak From Your Mind):**
  - Goal 1: Zero missing bid rows (`100%` SQL audit trail).
  - Goal 2: Fair Vickrey clearing + never double-charge wallets.
  - Goal 3: Zero database deadlocks + bit-identical replay hash.
  - Goal 4: Stay fast without timeouts at 100 concurrent users.
- **Ready-to-Read Speech:**
  > "Before building our solver, we locked in four strict objectives. Goal 1: 100% audit log fidelity, saving every legitimate step in PostgreSQL without gaps. Goal 2: exact second-price settlement with zero wallet over-charges. Goal 3: zero runtime deadlocks and identical replay histories every single run. And Goal 4: sustained speed without timeouts when 100 bidders hit an auction at once."
- **If Interrupted Here:** *"What do you mean by '1 SHA-256 hash' in Goal 3?"* -> *"If you replay the exact same concurrent 8-step auction 5 times, taking a digital fingerprint of all Bid rows should give the exact same fingerprint every single time."*
- **Bridge to Slide 7:** *"Now let's see what went wrong when we tested the two standard industry ways of building this."*

---

## Slide 7: Problems Faced (`4:10 - 4:55` | 45 sec)
- **What Is On Screen:** Three cards comparing `APPROACH 1: MATH SHORTCUT (12.5% logs preserved)`, `APPROACH 2: CODE LOOP (78.8% partial broken history, 40P01 deadlocks, 3 to 5 random hashes)`, and `CORE CONFLICT DISCOVERED (Trilemma)`.
- **Understand This Slide in Plain English:**  
  Every software team tries these two obvious ideas first, and BOTH fail badly. Idea 1 ("Math Shortcut"): compute `1,300` in JS and write 1 row -> keeps only `1` out of `8` rows (`12.5%`), so audit history disappears, plus a 3rd bidder sneaking in while math runs causes wrong winners. Idea 2 ("Code Loop"): call `placeBid()` inside a `for` loop -> looks clean, EXCEPT two simultaneous buyers lock `Alice -> Bob` vs. `Bob -> Alice`, triggering PostgreSQL `40P01` deadlock crashes! When Postgres kills one loop halfway, half-written bids (`4 to 8` random rows = `78.8%`) get stranded on disk, making `5` identical runs create `3 to 5` completely different histories!
- **Memory Hooks (Speak From Your Mind):**
  - Shortcut = fast `1` write, loses `87.5%` logs (`12.5%` kept), races late bidders.
  - Code Loop = nested transactions, slow round-trips, `40P01` wallet deadlocks -> `78.8%` partial broken rows & `3 to 5` random hashes.
  - Core Trilemma = Fidelity vs. Safety/Determinism vs. Speed.
- **Ready-to-Read Speech:**
  > "When we benchmarked both standard patterns against those four goals, both failed.
  >
  > Approach 1, the Math Shortcut, computes the final price directly and writes one row. That preserves just 12.5% of history, keeping 1 of 8 rows, while racing against late arrivals. Approach 2 calls the manual bid service repeatedly inside a code loop. Under concurrency, threads grab wallets in opposite orders, hitting PostgreSQL 40P01 deadlocks, breaking half-written ladders at 78.8% logs, and yielding 3 to 5 random SHA-256 hashes across 5 identical runs. That left us facing a real architectural trilemma."
- **If Interrupted Here:** *"Why did Naive Recursive average 78.8% logs instead of rolling back cleanly?"* -> *"Because each loop increment executed as its own separate transaction or nested ORM call: if step 5 deadlocked after steps 1 to 4 committed, those 4 partial steps stayed permanently stranded!"*
- **Bridge to Slide 8:** *"Here is our solution overview showing how Atomic Ladder Execution solves all three sides together."*

---

## Slide 8: Our Solution Overview (`4:55 - 5:35` | 40 sec)
- **What Is On Screen:** Pipeline figure `fig6_architecture_flow.png` (`Concurrent Crowd -> Express Redis Gate -> Single Calm Worker -> Two-Tier Lock Envelope -> Single Commit + bid:ladder batch`), plus green summary bar.
- **Understand This Slide in Plain English:**  
  Here is the "30,000-foot view" of our entire design in one simple story. Instead of throwing 100 shouting users directly into the SQL vault, we split the job into three calm stages: (1) an express **Redis Stream gate** welcomes everybody fast and lines them up orderly; (2) **one worker per item** opens our **lock envelope** in strict A-to-Z order so zero deadlocks can happen; (3) **one PostgreSQL transaction** runs every bid step, fixes escrow holds, updates item price once at the end, and broadcasts one neat live UI packet!
- **Memory Hooks (Speak From Your Mind):**
  - Stage 1: Redis Stream gate catches bursts without database locks.
  - Stage 2: One calm worker locks `Auction` + `Wallets(A-to-Z)`.
  - Stage 3: One atomic SQL commit writes every step + updates wallets + pushes 1 `'bid:ladder'` UI frame.
- **Ready-to-Read Speech:**
  > "Our Atomic Ladder Execution protocol resolves that trilemma by separating burst intake from database execution.
  >
  > First, frantic concurrent bids enter an express Redis Stream gate without touching SQL locks. Second, a calm single worker enters our strict two-tier A-to-Z lock envelope. Third, one atomic PostgreSQL transaction walks every legitimate rung, settles wallet escrow holds, updates item price once, and broadcasts a single live WebSocket ladder frame."
- **If Interrupted Here:** *"So if Redis puts requests in line first, did you remove SQL locks?"* -> *"Not at all! Money deposits, withdrawals, and admin endpoints still run concurrently, so PostgreSQL locks inside Step 2 keep wallets completely safe."*
- **Bridge to Slide 9:** *"Now let's zoom into two sneaky engineering lessons inside the database layer that kept money safe and fast."*

---

## Slide 9: Design Lesson One (`5:35 - 6:15` | 40 sec)
- **What Is On Screen:** Left Stone card (`Works like a hotel card hold: balance intact, move only heldAmount`); Right figure `fig7_isolation_lanes.png` comparing `SERIALIZABLE (40001 retries)` vs. `OCC (wasted work)` vs. `READ COMMITTED + FOR UPDATE (1-ms turnstile)`.
- **Understand This Slide in Plain English:**  
  Two simple but critical database lessons here! First (Left card): when checking into a hotel, they put a temporary hold on your credit card rather than double-taking cash out of your checking account twice. Our earliest prototype subtracted bid holds from BOTH `balance` AND `heldAmount`, accidentally shrinking budgets `2x`! Keeping `balance` untouched until auction close fixes that forever. Second (Right diagram): why use Postgres `READ COMMITTED + FOR UPDATE` instead of strict `SERIALIZABLE`? Strict `SERIALIZABLE` acts like letting 100 people push inside a room and then blowing a whistle (`40001` error!) forcing 99 of them to throw away work and retry over and over. `FOR UPDATE` acts like a polite subway turnstile: bidders pause 1 millisecond at the gate, read the newly updated price automatically upon wakeup, and succeed on Try #1!
- **Memory Hooks (Speak From Your Mind):**
  - Left: Fixed early `2x` escrow deduction bug (`ITEM-03`) -> `balance` = total deposited cash, move ONLY `heldAmount`.
  - Right: `SERIALIZABLE` throws `40001` retry storms; `OCC` wastes computed ladders; `READ COMMITTED + FOR UPDATE` auto-refetches committed price on lock wakeup (`Try #1 success`).
- **Ready-to-Read Speech:**
  > "Zooming into the database engine reveals two key lessons. On the left, early peer review caught a bug where holding a bid accidentally subtracted money from both total balance and held amount. Adopting a strict hotel-card-hold rule keeps deposited cash intact and updates only heldAmount until auction settlement.
  >
  > On the right, why use PostgreSQL READ COMMITTED with FOR UPDATE instead of SERIALIZABLE or Optimistic locks? Under flash crowds on one hot item, SERIALIZABLE blows 40001 retry storms while Optimistic concurrency wastes entire ladders before aborting. Ordered FOR UPDATE acts like a quiet 1-millisecond turnstile: queued transactions automatically read the freshly committed price upon entry and finish on Try 1."
- **If Interrupted Here:** *"Wait: in READ COMMITTED, how can Tx 2 see Tx 1's new price if Tx 2 started earlier?"* -> *"PostgreSQL's lock manager automatically re-fetches the brand-new committed row tuple the moment FOR UPDATE releases, so Tx 2 never sees a stale price!"*
- **Bridge to Slide 10:** *"Waiting at a turnstile only stays crash-free if nobody grabs wallet locks in reverse directions. That brings us to Lesson Two."*

---

## Slide 10: Design Lesson Two (`6:15 - 6:55` | 40 sec)
- **What Is On Screen:** `fig8_lock_dag.png` comparing left cyclic deadlock tangle (`Alice -> Bob` vs. `Bob -> Alice`) with right clean one-way hierarchy (`Tier 1: Lock Auction Row -> Tier 2: Lock Wallets A-to-Z`), plus bottom blue insight bar.
- **Understand This Slide in Plain English:**  
  Every CS textbook says: *"Sort account IDs alphabetically before locking to avoid deadlocks."* Why didn't that textbook trick work straight out of the box? Because in proxy auctions, **you don't know WHICH accounts need locking until AFTER you open the auction!** Imagine trying to sort guest badges before locking the meeting room door while new guests keep walking in! Our solution locks in Two Tiers: **Tier 1 locks the Auction room door first**, freezing who is inside. Then we list every active proxy user inside plus the bidder, **sort their IDs alphabetically A-to-Z**, and lock all their wallets upfront (**Tier 2**). Because every lock arrow goes `Auction -> A -> B -> C`, two transactions can NEVER cross hands in reverse, even across two different auctions sharing Alice and Bob!
- **Memory Hooks (Speak From Your Mind):**
  - Unknown runtime contenders break classic 1992 pre-sorted locking.
  - Tier 1 (`Auction FOR UPDATE`) = lock room door so guest list stops changing.
  - Tier 2 (`userId ASC`) = lock involved wallets alphabetically `A-to-Z` upfront.
  - Works even across two different auctions running simultaneously on Alice & Bob!
- **Ready-to-Read Speech:**
  > "Standard 1992 sorted locking assumes you know every account upfront. In proxy bidding, you do not even know which hidden automated bots live inside an item until after reading it!
  >
  > Our Two-Tier Lock Envelope fixes that cleanly. Tier 1 locks the Auction row first, freezing the guest list. Tier 2 sorts all participating bidder IDs strictly alphabetically A-to-Z and locks their wallets upfront before touching balances. Because every edge flows strictly forward, circular waits are mathematically impossible even across two auctions sharing Alice and Bob."
- **If Interrupted Here:** *"What if there are 100,000 wallets in the database? Do you lock all of them?"* -> *"Never! We only lock the small handful of active bidders competing on THIS single auction, for a couple milliseconds."*
- **Bridge to Slide 11:** *"Now let's walk inside that safely locked room and see how one calm commit handles every tricky edge case."*

---

## Slide 11: Inside One Commit (`6:55 - 7:45` | 50 sec)
- **What Is On Screen:** Clean light flowchart `fig9_ladder_flowchart.png` moving from `Lock Auction + A-to-Z Wallets -> Valid Rival != Leader? -> Wallet Has Enough? -> Refund/Lock -> Next step` vs. `Turn Off Auto-Bid / Retry same price` vs. `Odd Final Step Left? -> Top-Up +delta Only`.
- **Understand This Slide in Plain English:**  
  Once locks are safely held, the flowchart shows the simple traffic rules inside our single SQL commit, catching 3 sneaky bugs we uncovered during testing:
  1. **Keep the leader in the pool (Green dashed loop):** Our earliest bug deleted the winner from the contender array on Step 1! So when Bob beat Alice, Alice couldn't even bid back on Step 2! Today we keep Alice safely in the pool so winners and rivals bounce cleanly.
  2. **Ran out of money mid-climb? Retry same price (Red dashed loop):** If a rival goes broke mid-ladder, we turn off their auto-bid and **stay on the exact same price** so another contender can step in without leaving a skipped integer hole in audit history.
  3. **Odd Final Step (`+delta` only check):** When second place stops at `Rs. 1,250` and Alice steps from `1,200 -> 1,300`, Alice ALREADY has `1,200` sitting frozen in escrow! She only needs `+Rs. 100` extra free cash, NOT another `Rs. 1,300`.
- **Memory Hooks (Speak From Your Mind):**
  - Bug Fix 1 (`Next step` dashed green): never delete standing winner from pool.
  - Bug Fix 2 (`Retry same price` dashed red): mark insolvent bidder inactive and keep `nextBid` intact (`0` log gaps!).
  - Bug Fix 3 (`Odd Final Step`): check only `+delta` net cash when leader advances themselves, then commit all rows + emit 1 `'bid:ladder'`.
- **Ready-to-Read Speech:**
  > "Inside our one atomic PostgreSQL transaction, this clean flowchart resolves three subtle edge cases automatically.
  >
  > First, keeping the standing leader inside the active array lets outbid leaders re-enter smoothly on the green Next Step loop. Second, if a wallet runs short mid-climb, we switch that auto-bid off and follow the dashed red loop back to the exact same target price so audit history never leaves a gap. Third, when second place stops mid-increment, the Odd Final Step check adds just the +delta top-up once, commits everything cleanly, and pushes a single bid:ladder event."
- **If Interrupted Here:** *"Why did Bug Fix 3 matter if Alice had plenty of cash?"* -> *"Suppose Alice had Rs. 1,350 total cash with Rs. 1,200 held (`Rs. 150 free`): a naive check requiring `available >= 1,300` would wrongly mark Alice broke and lose her the auction!"*
- **Bridge to Slide 12:** *"Let's watch Alice and Bob walk right through this exact flowchart rupee by rupee."*

---

## Slide 12: Worked Walkthrough (`7:45 - 8:25` | 40 sec)
- **What Is On Screen:** Left chart `fig1_ladder_trace.png` climbing steps `1,000 -> 1,100 -> 1,200 -> 1,300`; Right card tracking exact wallet holds ending with `3 real rows committed | Rs. 1,300 == Rs. 1,300`.
- **Understand This Slide in Plain English:**  
  Before moving to fancy math proofs, this slide proves with plain pocket change that zero rupees ever appear out of thin air or get stuck! Watch the total escrow held across both wallets: at start (`1,000`), Alice holds `1,000`; at Step 1 (`1,100`), Bob holds `1,100` and Alice's `1,000` is immediately released (`sum held = 1,100`); at Step 2 (`1,200`), Alice holds `1,200` and Bob gets every rupee back (`sum held = 1,200`); at Step 3 (`1,300`), Alice adds `+100` cleanly (`sum held = 1,300 == final item price`)!
- **Memory Hooks (Speak From Your Mind):**
  - Start: Alice holds `1,000`.
  - Step 1 (`1,100`): Bob locks `1,100`, Alice gets `1,000` back instantly.
  - Step 2 (`1,200`): Alice locks `1,200`, Bob gets `1,100` back instantly.
  - Step 3 (`1,300`): Bob stops (`1,250`); Alice adds `+100` -> `3` rows committed, `Rs. 1,300 == Rs. 1,300`.
- **Ready-to-Read Speech:**
  > "Tracing Alice and Bob rupee by rupee verifies perfect escrow conservation. At Rs. 1,000, Alice holds Rs. 1,000. On Step 1 at Rs. 1,100, Bob takes over and Alice's hold returns immediately. On Step 2 at Rs. 1,200, Alice re-enters cleanly and Bob gets his Rs. 1,100 back in full. Finally, Bob caps out below Rs. 1,300, so Alice adds just +Rs. 100 more and settles cleanly at Rs. 1,300 across 3 committed database rows with zero leaked funds."
- **If Interrupted Here:** *"Do Steps 1 and 2 happen across separate database commits?"* -> *"No! Every single insert and hold swap lives inside ONE PostgreSQL transaction, so either all 3 commit together or none do."*
- **Bridge to Slide 13:** *"Now let's make sure this works not just for Alice and Bob, but mathematically for every scenario."*

---

## Slide 13: Formal Safety Proofs (`8:25 - 9:10` | 45 sec)
- **What Is On Screen:** Three summary banners (`P1: NO MISSING HISTORY`, `P2: EXACT SECOND-PRICE FAIRNESS`, `P3 - P4: SERIALIZABLE & DEADLOCK-FREE`).
- **Understand This Slide in Plain English:**  
  Instead of putting intimidating Greek symbols on screen, explain the three real promises our paper proves cleanly:
  - **P1 (`No Missing History` & `ctid`):** Even when 8 rows insert inside the exact same millisecond (where SQL timestamps tie identically inside one transaction!), PostgreSQL numbers every physical disk row slot in strict arrival order (`ctid`), proving zero skipped steps or scrambled replay logs.
  - **P2 (`Second-Price Fairness`):** Using simple domino-style induction, top two contenders `#1` and `#2` bounce back and forth fairly until `#2` quits, with exact timestamp tie-breaking so two identical limits always yield the exact same winner.
  - **P3 & P4 (`Serializable & Deadlock-Free`):** Auction-first + A-to-Z wallet ordering means locks never loop backwards, proving zero `40P01` deadlocks mathematically.
- **Memory Hooks (Speak From Your Mind):**
  - `P1`: Zero skipped steps + Postgres physical `ctid` beats frozen `CURRENT_TIMESTAMP` ties.
  - `P2`: Alternating `#1 <-> #2` induction proves exact Vickrey fairness + earliest `createdAt` tie-break.
  - `P3 & P4`: Strict forward lock graph (`Auction < A < B < ...`) proves zero deadlocks + serializable schedule.
- **Ready-to-Read Speech:**
  > "In Section V of our paper, we prove three guarantees cleanly. Property P1 guarantees gap-free audit steps aligned with PostgreSQL physical row insertion order (`ctid`), keeping logs exact even when rows commit in the same microsecond.
  >
  > Property P2 uses alternating mathematical induction to prove fair second-price convergence, breaking tied ceilings deterministically by earliest signup timestamp. And P3 and P4 guarantee serializable commits with zero deadlocks from our strict A-to-Z wallet lock graph."
- **If Interrupted Here:** *"Wait: why couldn't you just sort audit bids by `createdAt` instead of caring about Postgres `ctid`?"* -> *"Because inside one PostgreSQL transaction, SQL's `CURRENT_TIMESTAMP` stays frozen at start time for all 8 inserted rows! Physical `ctid` order breaks those ties unambiguously."*
- **Bridge to Slide 14:** *"Now comes every systems panelist's favorite stress test: what happens if someone enters a Rs. 10,000 or Rs. 1 Crore secret budget?"*

---

## Slide 14: Handling Extreme Budgets (`9:10 - 9:50` | 40 sec)
- **What Is On Screen:** Left card `THE RUNNER-UP BOUND (P5)` (`Always 5 DB steps`) next to `fig2_bound_scaling.png` contrasting climbing gray bars (`5 -> 15 -> 40 -> 65 -> 90`) against flat dark bars (`5 steps` across `Rs. 1,500` to `Rs. 10,000`).
- **Understand This Slide in Plain English:**  
  A reviewer will ask: *"Wait: if your code walks step by step, what if a millionaire types Rs. 1,00,00,000? Won't your database loop forever?"* Answer smoothly: **Who drives an auction price upward? Second place, NEVER first place!** If second place quits at `Rs. 1,450`, it makes zero difference whether #1's secret wallet limit is `1,500`, `10,000`, or `1 Crore`: nobody exists past `1,450` to push them higher! So our loop finishes in **`5` flat database writes every time** (with `< 0.1 ms` RAM candidate filtering and a hard `100,000`-step safety clamp in code just in case two billionaires collide at `Rs. 1` steps!).
- **Memory Hooks (Speak From Your Mind):**
  - Loop iterations depend ONLY on **runner-up `#2`** (`M_(2)`), never **winner `#1`** (`M_(1)`).
  - `#2 = 1,450`: whether `#1` enters `1,500` or `10,000`, DB steps stay flat at **`5`** (not `90`!).
  - Plus RAM scan `< 0.1 ms`, constant `O(1)` DB writes per step, and hard `100,000`-step code cap.
- **Ready-to-Read Speech:**
  > "Property P5 explains why huge bidder budgets do not hang PostgreSQL. As Figure 2 shows, imagine second place quits at Rs. 1,450 while the winner raises their secret budget from Rs. 1,500 up to Rs. 10,000.
  >
  > A naive loop chasing the winner would execute 90 pointless database rounds. Our protocol stops with second place, never chasing winner #1! RAM checks finish in under 0.1 milliseconds, keeping database steps flat at 5 regardless of extreme #1 limits, further guarded by a hard 100,000-step safety limit in code."
- **If Interrupted Here:** *"What if TWO billionaires both bid Rs. 10,000,000 and Rs. 9,999,999 at Rs. 1 increments?"* -> *"Two protections handle that: real auction items scale `minIncrement` cleanly with price tier, and our hardcoded `100,000` iteration cap prevents any runaway single-transaction loop."*
- **Bridge to Slide 15:** *"That handles one ladder completely. Next: what happens when 100 separate humans slam the exact same auction item at the same millisecond?"*

---

## Slide 15: Scaling Flash Crowds (`9:50 - 10:35` | 45 sec)
- **What Is On Screen:** `fig10_sequencer_swimlane.png` contrasting 100 slamming threads vs. `Express Redis Gate (8.1 ms HTTP 202)` -> `Single-Writer Consumer` -> `Calm Postgres`, with airport boarding-pass bar at bottom.
- **Understand This Slide in Plain English:**  
  Notice the difference between concurrency *locks* vs. concurrency *traffic jams*: even if locks never deadlock, letting `100` separate API threads knock on the exact same `Auction` lock simultaneously clogs Postgres's connection pool and makes threads wait nearly 6 seconds until `120` of them time out! Think of a busy airport: instead of making 100 flyers physically wrestle through one metal detector together, **Redis Streams** acts like an automated kiosk handing out instant numbered boarding passes in `8.1 ms` (`HTTP 202 Accepted`, guarded at `750` entries by `HTTP 503` backpressure so queues never overflow memory!). Then **one calm background worker** walks each passenger cleanly through PostgreSQL one at a time, giving **0 timeouts and 0 lock fighting!**
- **Memory Hooks (Speak From Your Mind):**
  - 100 threads hitting 1 row lock = connection-pool clog & lock convoy waits.
  - Redis Stream Sequencer = instant `8.1 ms` `HTTP 202` boarding pass + `750`-entry `HTTP 503` safety gate.
  - Dedicated consumer drains FIFO sequentially into Postgres (`XREADGROUP -> placeBid -> XACK`), running the exact same Atomic Ladder code calmly!
- **Ready-to-Read Speech:**
  > "Even a deadlock-free lock slows down if 100 live web threads slam one auction row at the exact same millisecond.
  >
  > Think of a crowded airport checkpoint. Instead of letting 100 passengers physically wrestle through one metal detector at once, our Redis Stream Sequencer issues instant digital boarding passes in 8.1 milliseconds, returning HTTP 202 safely behind a 750-entry overload gate. Behind the scenes, one dedicated consumer drains each auction's queue calmly in arrival order into PostgreSQL with zero lock fighting."
- **If Interrupted Here:** *"Did separating producer writes from consumer reads require any special Redis trick?"* -> *"Yes! We gave our blocking consumer its own `redis.duplicate()` socket connection because `ioredis` shares one connection sequentially, which previously stalled `XADD` behind idle `BLOCK` reads!"*
- **Bridge to Slide 16:** *"Notice we ran the exact same Atomic Ladder logic inside Postgres for both paths. Look at the measured performance difference."*

---

## Slide 16: Empirical Findings I (`10:35 - 11:25` | 50 sec)
- **What Is On Screen:** `fig3_throughput_latency.png` (Throughput + p95 Latency panels) above 3 key cards (`120 -> 0 failed bids`, `6.1x real DB commits`, `Honest split metrics`).
- **Understand This Slide in Plain English:**  
  This slide has two things panelists love: **dramatic speedup** AND **brutal metric honesty**. First, we scaled our `k6` stress bids upward with time (`elapsed * 200`) so every single request tested real database lock work instead of bouncing off invalid-price `HTTP 400` errors. Second, when someone asks *"Wait: did you compare fast Redis RAM writes (`8.1 ms` `HTTP 202`) against slow disk Postgres writes (`5,772 ms` `HTTP 201`)?"*, point straight to the green bar: **NO!** Even when we ignore `8.1 ms` Redis intake completely and measure ONLY **actual background worker durable disk commits inside PostgreSQL**, eliminating lock fighting alone boosted Postgres from **`30.0` bids/s (`120` crashes)** to **`182.4` durable commits/s (`0` crashes, `410 ms` p95)**, a clean **`6.1x` disk-commit speedup**!
- **Memory Hooks (Speak From Your Mind):**
  - `15s` Postgres 15 + Redis 7 benchmarks (`k6`, time-scaled bids so zero `400` bounce fake speeds).
  - At `100` concurrent users (`C=100`): Direct dropped `120 / 570` (`30.0 bids/s`, `5,772 ms` p95); Sequencer dropped `0 / 14,626`!
  - Split metrics honestly: `975.0/s @ 8.1 ms` (`HTTP 202` Queue Intake) vs. **`182.4/s @ 410 ms` (`6.1x` Durable Postgres Persistence)**.
- **Ready-to-Read Speech:**
  > "We evaluated both pipelines over 15-second k6 bursts on PostgreSQL 15 and Redis 7 using monotonic time-scaled bids so every request exercised genuine row locks.
  >
  > At 100 concurrent virtual users, Direct Postgres failed 120 out of 570 requests, managing just 30 commits per second with 5,772 millisecond tail waits. With Redis Streams upfront, zero out of 14,626 bids failed. Crucially, we report queue intake (`975` bids/s at `8.1 ms`) separately from asynchronous PostgreSQL disk commits (`182.4` durable commits/s at `410 ms`). Measuring real disk writes alone, calming lock contention delivered a clean 6.1x speedup."
- **If Interrupted Here:** *"Why did Direct only manage `570` requests in 15s while Sequencer ran `14,626`?"* -> *"Because `k6` VUs wait for each reply before sending the next request! Waiting 5.7 seconds per locked reply throttled Direct's 100 VUs down to 570 total round-trips."*
- **Bridge to Slide 17:** *"Speed is only half the story. Slide 17 verifies what happened to audit accuracy, determinism, and live spectator traffic."*

---

## Slide 17: Empirical Findings II (`11:25 - 12:05` | 40 sec)
- **What Is On Screen:** `fig4_fidelity_ws.png` showing 3 metrics side-by-side (`12.5%` / `78.8%` / `100.0%` log fidelity; `3 to 5` hashes vs. `1` hash; `2,000 -> 200` Socket frames), plus bottom summary bar.
- **Understand This Slide in Plain English:**  
  Here is where we prove we kept our promise from Slide 1 without ugly side-effects. Across 5 concurrent replays of an 8-step bidding ladder, Shortcuts threw away almost everything (`12.5%`), Code Loops left torn partial tables (`78.8%`, giving `3 to 5` unpredictable SHA-256 hashes!), and Atomic Ladder hit `100.0%` rows and `1` exact fingerprint every run! Better yet: reviewers always ask *"Don't 8 extra SQL rows make the system slow?"* Saving extra rows costs roughly `~10%` raw write work, yet batching 1 post-commit `'bid:ladder'` UI frame drops network traffic across 200 viewers by **`10x` (`2,000 -> 200` frames)**, completely drowning out that tiny `10%` DB write cost!
- **Memory Hooks (Speak From Your Mind):**
  - 5 concurrent `K*=8` replays: Shortcut `12.5%`, Recursive `78.8%` (`3 to 5` hashes), Atomic Ladder **`100.0%` + `1` exact SHA-256 hash**.
  - Socket fan-out across 200 spectators: `10 events x 200 = 2,000` -> `1 batch bid:ladder x 200 = 200` (**`10x` reduction**, zero React refetch spam!).
- **Ready-to-Read Speech:**
  > "Measuring consistency over 5 concurrent 8-step replays confirms the gap clearly: Math Shortcuts retain only 12.5% of bid logs, Naive Loops drift at 78.8% across 3 to 5 unpredictable SHA-256 hashes, whereas Atomic Ladder saves 100.0% of rows with 1 identical fingerprint every run.
  >
  > Pushing a single post-commit bid:ladder packet also slashes Socket.IO network frames across 200 room viewers by 10x, dropping from 2,000 frames down to 200 and easily offsetting the ~10% extra persistence cost."
- **If Interrupted Here:** *"So if spectators receive 1 update packet, isn't that the same UI experience as Single-Jump?"* -> *"Our `bid:ladder` packet ships the entire steps array so charts show the complete bid history cleanly without flicker, backed by 100% real SQL records on disk."*
- **Bridge to Slide 18:** *"Finally, let's check what happens if a worker crashes mid-bid, how this scales across clusters, and where our honest testing bounds sit."*

---

## Slide 18: Resilience & Cluster Scale (`12:05 - 12:45` | 40 sec)
- **What Is On Screen:** `fig11_cluster_sharding.png` (`hash(auctionId)` partitions across workers + stored-proc SQL shards) above 3 cards (`WORKER CRASH RECOVERY`, `DISTRIBUTED SQL SCALING`, `HONEST VALIDITY SCOPE`).
- **Understand This Slide in Plain English:**  
  Three grown-up production questions answered cleanly on one slide:
  1. **What if the worker process crashes while draining Redis?** Redis holds every read entry inside its **`PEL` (Pending Entries List)** until Postgres commits cleanly and calls `XACK`, so zero bids vanish! Plus streams guard at `750` entries (`HTTP 503`) before `1,000`-entry memory limits trim old bids.
  2. **How do we scale to 50 servers & CockroachDB/Citus?** Route queues by `hash(auctionId)` so Auction #1 and #2 never touch each other, and put the loop inside a **SQL stored procedure** so distributed `2PC` pays network latency **once** instead of per ladder step!
  3. **Honest disclaimer:** We tested on one Windows 11 machine (`Threats to Validity`), and multi-machine network lock latency slows unqueued Direct bids *even worse*, making our relative `6.1x` gain conservative!
- **Memory Hooks (Speak From Your Mind):**
  - Worker crash safety: Redis `PEL` until Postgres `XACK` + Redis `AOF` durability + `750` backpressure gate (`503`).
  - Cluster scale: shard streams via `hash(auctionId)`; inline loop in PL/pgSQL stored proc (`1` round of `2PC` instead of `K*`).
  - Honest scope: single Windows 11 host -> multi-node RTT hurts Direct locking super-linearly.
- **Ready-to-Read Speech:**
  > "Operationally, Redis retains read entries safely inside its Pending Entries List until PostgreSQL commits and calls XACK, preventing lost bids on worker crashes, while stream depth past 750 returns clean HTTP 503 backpressure before 1,000-entry trimming occurs.
  >
  > Across clusters, sharding queues by auctionId hash scales workers linearly across items, and placing the ladder inside a PL/pgSQL stored procedure on Citus or CockroachDB reduces distributed 2PC network round-trips down to one commit. Honestly, testing on one Windows 11 host makes our gains conservative because multi-node lock latency penalizes Direct contention even more sharply."
- **If Interrupted Here:** *"What if one bidder puts their limited Rs. 1,500 across two auctions at the exact same second?"* -> *"Tier 2 locks Wallet(user) FOR UPDATE in both, so whichever commits second immediately sees `heldAmount = 1,500` and avoids overdraft cleanly."*
- **Bridge to Slide 19:** *"Now let's grade our work straight back against the four goals we set in Chapter 1."*

---

## Slide 19: Summary of Findings (`12:45 - 13:25` | 40 sec)
- **What Is On Screen:** Four sleek white cards mapping `GOAL 01` -> `100.0% saved (8 of 8 rows)`, `GOAL 02` -> `Exact discrete settlement`, `GOAL 03` -> `0 deadlocks, 1 exact hash`, `GOAL 04` -> `6.1x commits, 10x lighter UI`.
- **Understand This Slide in Plain English:**  
  Reviewers love symmetry! Back on Slide 6, you promised four strict things. Here on Slide 19, you show a 1-to-1 report card proving every single promise was kept with real numbers (`100.0%` rows, zero double-charges, `0` deadlocks + `1` hash, `6.1x` durable commits + `0` failures + `10x` lighter sockets). No vague hand-waving, just clean proof closing your narrative loop.
- **Memory Hooks (Speak From Your Mind):**
  - Goal 1 (`Audit`) -> `100.0%` (`8/8` rows vs `12.5%` / `78.8%`).
  - Goal 2 (`Fairness & Escrow`) -> Exact Vickrey grid + Hotel-Hold `balance`/`heldAmount` conservation.
  - Goal 3 (`Determinism`) -> `0` deadlocks + `1` SHA-256 hash over 5 concurrent replays.
  - Goal 4 (`Scale`) -> `182.4` commits/s (`6.1x`), `0` dropped bids @ 100 VUs, `8.1 ms` ingress, `200` vs `2,000` frames.
- **Ready-to-Read Speech:**
  > "Closing the loop directly back to our Slide 6 goals: Goal 1 achieved 100.0% persistent step fidelity, rising from 12.5% and 78.8%. Goal 2 delivered fair discrete Vickrey settlement without wallet over-deductions. Goal 3 eliminated deadlocks cleanly and produced 1 bit-identical SHA-256 hash across replays. And Goal 4 achieved 6.1x faster durable Postgres commits with zero dropped requests at 100 concurrent buyers alongside 10x lighter WebSocket frames."
- **If Interrupted Here:** *"In one breath, what is the biggest misconception your results overturn?"* -> *"That saving every intermediate proxy step in SQL forces you to sacrifice flash-crowd throughput or lock safety."*
- **Bridge to Slide 20:** *"Let me leave you with four takeaways and where we want to take this research next."*

---

## Slide 20: Conclusion & Next Chapters (`13:25 - 14:15` | 50 sec)
- **What Is On Screen:** Left Warm card (`Core Conclusions`), Right Ice card (`Future Research Directions: Shared Multi-Auction Wallets, Formal TLA+ Failover Proofs, Multi-Region Cluster Benchmarks`), Footer bar (`Thank You: Questions and Discussion Welcome`).
- **Understand This Slide in Plain English:**  
  End confidently and modestly! First summarize your 4 core lessons on the left in plain speech ("you don't need to drop audit logs for speed when you lock right and queue calmly"), then show academic maturity on the right by naming 3 real future research chapters rather than pretending everything is finished forever: (1) smart wallet budget preference across *bundles* of simultaneous auctions, (2) automated `TLA+` formal model checking of Redis-to-Postgres failover, and (3) multi-region CockroachDB / Kafka cluster stress testing. Thank the panel clearly!
- **Memory Hooks (Speak From Your Mind):**
  - Left card: No trade-off (`100%` logs + speed), Auction -> A-to-Z lock rank, Runner-up `#2` bound, `6.1x` Redis admission scaling.
  - Right card: (1) Multi-auction combinatorial budgets, (2) Machine-checked `TLA+` proofs over Redis `PEL`, (3) Live CockroachDB / Kafka benchmarks.
  - Invite questions warmly!
- **Ready-to-Read Speech:**
  > "To wrap up: auction platforms do not have to choose between honest financial records, safety, and scale. Opening the auction room before locking participant wallets alphabetically eliminates deadlocks, bounding step loops by second place protects SQL against extreme winner limits, and pairing an express Redis Stream gate with single-commit PostgreSQL unlocks 6.1x more durable throughput under crowds.
  >
  > Next, we plan to extend budget allocation preferences across linked multi-auction portfolios, formally verify crash recovery in TLA+, and run live benchmarks across multi-region CockroachDB and Kafka clusters. Thank you very much for your time, and I welcome your questions."
- **If Interrupted Here:** *"Are your code and benchmarks available to verify?"* -> *"Yes! Our full load script sits at `packages/simulator/k6/bid-throughput.js` and runs cleanly via `npm run sim:ladder`."*

---

## 14-Minute Timing Checkpoint Cheat Sheet

| Time Window | Target Slides | Mental Milestone |
| :--- | :--- | :--- |
| `0:00 - 2:00` | `Slides 1 - 3` | Hook landed + AuctionHaus real-escrow context clear. |
| `2:00 - 4:55` | `Slides 4 - 7` | Alice & Bob explained, 4 Goals set, Shortcut (`12.5%`) + Loop (`78.8%`) failures clear. |
| `4:55 - 8:25` | `Slides 8 - 12` | Overview, Hotel-Hold + Turnstile, A-to-Z DAG, Flowchart & Alice/Bob trace done. |
| `8:25 - 9:50` | `Slides 13 - 14` | Formal proofs (`P1 - P4`) + Runner-Up Bound (`P5 = flat 5 steps`) done. |
| `9:50 - 14:15` | `Slides 15 - 20` | Sequencer, `6.1x` commits, `1` hash, `10x` frames, Goal wrap & Thank You complete! |
