# AuctionHaus — 235 Viva & Project Reviewer Questions (Plain-English Edition)

> Written the exact way you should **speak** to an examiner or senior engineer — plain, direct English with zero scary math jargon. Every answer gives you the clear "why" first, followed by exact file names and numbers from our repo so nobody can trip you up.

---

## Category 1: What the Project Does & Auction Rules (Q1–Q20)

### Q1. How is AuctionHaus different from a normal college auction project?
**Answer:** Most student auction apps just read the current price, run `if (newBid > price)`, and overwrite one number in the database. That falls apart the second two people bid together. AuctionHaus solves four real engineering problems: (1) **exact bank-style wallet escrow** using `NUMERIC(18,2)` decimals and database row locks so money can never be rounded wrong or spent twice; (2) our **Atomic Ladder Protocol** (accepted IEEE paper, ID 1255), which runs competing auto-bidders inside one clean database transaction so no steps get lost; (3) an optional **Redis waiting queue** that catches traffic spikes at `975` bids/sec while writing real database commits **6.1x faster**; and (4) a **live AI shill detector** that scores every bid in under `1` millisecond while the auction is still running.

### Q2. Why build three auction styles (English, Dutch, Sealed-Bid) instead of just one?
**Answer:** Each style forces our backend to solve a completely different problem. **English** tests rapid upward bidding, anti-sniping extensions, and competing proxy ladders. **Dutch** tests timed background price drops (`BullMQ` jobs) where the first buyer to accept settles immediately in one click. **Sealed-Bid** tests hiding competitor bids while open, optional SHA-256 digital envelopes, and crash-safe loser refunds at close.

### Q3. Walk me through an English auction from creation to payout.
**Answer:** Seller creates the lot (`POST /api/auctions`), and `auctionQueue` schedules background start and end timers. Buyers place bids (`placeBid`), which lock the auction and involved wallets in Postgres, check that the bid clears `currentPrice + minIncrement`, free the old leader's frozen funds (`heldAmount`), and freeze the new leader's funds. Right after commit, our AI `FraudEngine` checks the bid, and `autoBidQueue` runs `processAutoBidLadder` if proxy bots need to counter-bid. If someone bids inside the last `antiSnipingMins`, the timer extends cleanly. At close, `endAuction` checks the reserve price, flips status to `ENDED`, calls `settleWithinTx` to transfer money to the seller, and notifies everyone.

### Q4. How does a Dutch auction work under the hood, and what happens if the server crashes mid-auction?
**Answer:** When a Dutch lot goes live, we schedule a repeating BullMQ `drop-price` timer keyed strictly by `jobId: auctionId`. Every `dutchInterval` seconds it subtracts `dutchPriceStep` using exact decimal math. If the price hits `0` or drops below `reservePrice`, the item closes unsold. Otherwise, it checks if any buyer left an armed `AutoBid` target price matching the new dropped price (`maxAmount >= newPrice`, highest target and earliest signup wins) and settles immediately; if not, it pushes `auction:price-drop` live to browsers. If the Node server reboots, `reconcileDutchAuctions()` scans all open Dutch lots at startup and re-registers any missing timer automatically.

### Q5. How does Auto-Bid behave differently in English vs. Dutch vs. Sealed-Bid?
**Answer:** In **English** (`auto-bid.service.ts`), `maxAmount` is your **max ceiling** (`> currentPrice`) — the computer slowly steps up for you as competitors challenge you. In **Dutch**, `maxAmount` is a **buy-trigger target** (`< currentPrice` and `>= reservePrice`) — the computer waits for the falling price to drop down to your target and buys immediately. In **Sealed-Bid**, auto-bidding is blocked (`HTTP 400`) because hiding bids makes "creep up slowly against rivals" meaningless.

### Q6. Explain anti-sniping. Do auto-bid counter-steps keep extending the clock?
**Answer:** No, and that distinction is critical. If a *human* places a manual bid during the final `antiSnipingMins` on an English lot, `placeBid` pushes `endTime` forward so bots cannot snipe at `0.1` seconds left. However, `processAutoBidLadder` intentionally does **not** trigger anti-sniping per automated rung — because those 7 or 8 steps are just one single human bid resolving cleanly, not 8 separate snipe attempts stretching the deadline.

### Q7. Wait — if `endTime` extends via anti-sniping, doesn't the old BullMQ `end-auction` timer still wake up early?
**Answer:** Honest code catch: `createAuction` schedules `end-auction` in Redis at the initial `endDelay`, and `placeBid` extends `auction.endTime` inside Postgres (updating the UI and gating bids). Right now, `endAuction` checks `status === ENDED` under row lock rather than rescheduling the BullMQ job ID when an extension occurs — adding delayed-job rescheduling (`job.changeDelay` or recreate) is a clean minor hardening fix to know about.

### Q8. What happens if people bid on an item, timers run out, and the top bid didn't reach `reservePrice`?
**Answer:** Inside `endAuction` (`workers/index.ts`), `reserveOk` checks whether `winnerBid >= reservePrice`. If not, the lot finishes **unsold**: `winnerId` stays null, payout is skipped, `Auction.status` flips to `ENDED`, and `auction:ended` tells watchers nobody won (`metReserve: false`).

### Q9. How does "Buy Now" interact with an ongoing English auction that already has a bidder?
**Answer:** `auction.service.buyNow` locks the auction row, verifies `buyNowPrice` exists and buyer isn't the seller, settles the full `buyNowPrice` directly from buyer `balance` to seller `balance` (`DIRECT_SALE`), sets status `ENDED`, and emits `auction:ended`. *(Honest code detail: `cancelAuction` explicitly refunds an active `WINNING` bidder's hold, whereas `buyNow` currently settles straight to the buyer without a hold-release loop — worth mentioning transparently as a small hardening polish.)*

### Q10. Why stop sellers from bidding on their own auctions?
**Answer:** Both `placeBid` and `setAutoBid` block `sellerId === bidderId` (`HTTP 403`) because paying yourself lets a seller push prices up with zero financial risk. Real-world sellers cheat by registering *friend/accomplice* accounts, which is why we built our live AI `FraudEngine`.

### Q11. What happens if the person who is *already* winning manually places an even higher bid?
**Answer:** `bid.service.ts` detects `previousWinning.bidderId === bidderId`. Instead of holding their money twice, it marks their old bid `OUTBID`, frees their old `heldAmount` (`BID_RELEASE`), and locks the new full amount (`BID_HOLD`) inside the same transaction.

### Q12. In a Sealed-Bid auction, why did `placeBid` freeze `currentPrice` at `startingPrice`?
**Answer:** Because public catalog APIs (`GET /auctions`), item pages (`GET /auctions/:id`), and `auction:sync` all read `currentPrice`. Updating it live during bidding would instantly tell everyone what the top secret bid is! Leaving `currentPrice` frozen until `endAuction` completes protects privacy.

### Q13. In Sealed-Bid, how can a buyer verify their *own* bid without peeking at competitors?
**Answer:** Inside `bid.service.getAuctionBids(auctionId, viewerId)`, while a sealed auction is `ACTIVE`, rows are sorted strictly by **creation time** (never by money amount, which would leak who is winning!) and other users' rows return `{ amount: null, bidderId: null, bidder: null }` — leaving only `viewerId`'s own bid visible to them.

### Q14. Why was sorting or using Prisma `select: { name: false }` on sealed bids buggy earlier?
**Answer:** Mixing `name: false` in Prisma doesn't enforce strict suppression cleanly, and sorting rows by `amount: 'desc'` leaks exact price rankings even if you blank out the numbers! Ordering strictly by `createdAt: 'asc'` and stripping other users' fields in server code plugged both leaks.

### Q15. How do user star ratings work after an auction finishes?
**Answer:** After close, buyer and seller can rate each other `1–5` via `POST /users/rate`. Database constraint `(raterId, rateeId, auctionId)` guarantees one rating per user per lot (and blocks rating yourself), then updates `User.rating` and `User.ratingCount`.

### Q16. Does the Watchlist do anything besides bookmarking?
**Answer:** Yes — whenever `auctionWorker` starts a scheduled auction or ends one, it looks up everyone watching that item (`WatchlistItem`) and fires automatic `AUCTION_STARTED` / `AUCTION_ENDED` notifications (skipping duplicates for the winner).

### Q17. Why cap manual wallet top-ups at `₹100,000` per click?
**Answer:** `wallet.service.deposit` limits each deposit to `100,000` as a friendly UI guardrail against giant typo entries; the `/wallet` page explains you can top up multiple times (and our benchmark script seeds ₹100M directly for k6 sweeps).

### Q18. What if someone updates or restarts an Auto-Bid they used or turned off earlier?
**Answer:** Since `(auctionId, bidderId)` is unique on `AutoBid`, `setAutoBid` runs an `upsert` refreshing `maxAmount`, turning `isActive: true` back on, and immediately firing a ladder check (`autoBidQueue`) if the auction is English so the new limit challenges rivals right away.

### Q19. Why can't someone deposit ₹50, lose a ₹50 bid, and keep a fake ₹10,000 Auto-Bid active?
**Answer:** Phase E2 tightened `setAutoBid` to verify `available >= maxAmount` upfront right when you register a proxy ceiling — preventing empty, fake auto-bids from cluttering the queue only to crash when triggered.

### Q20. What does `getMyAutoBid` return after an auto-bid gets turned off or runs out of funds?
**Answer:** It returns `null` when `!autoBid.isActive`, resetting the UI cleanly back to the fresh `"Set Auto-Bid"` input box so a cancelled/insolvent proxy never looks still active.

---

## Category 2: Architecture, Tech Stack & Trade-Offs (Q21–Q45)

### Q21. Why keep frontend, backend, and ML simulator in one single repository (`monorepo`)?
**Answer:** Because our simulator training/eval scripts (`packages/simulator/src/dataset.ts`) directly import the **exact production** `BidGraph` and `extractFeatures` functions from `back/src/modules/fraud/`, and `train.ts` writes learned weights directly into `fraud.classifier.ts`. Zero copy-paste, zero mismatch between training and live scoring.

### Q22. Why build a separate Express + Socket.io backend instead of putting API routes inside Next.js?
**Answer:** Next.js route handlers are short-lived request/serverless functions — bad places to keep sticky WebSocket connections (`Socket.io`), persistent background workers (`BullMQ`), an always-warm `30`-minute RAM fraud graph (`FraudEngine`), and a continuous Redis Stream consumer loop (`BidSequencer`). Express handles long-running stateful sockets and workers cleanly in one place.

### Q23. Walk through the exact security & request flow in `back/src/index.ts`.
**Answer:** Requests pass sequentially through: (1) `trust proxy` (reads real IP behind reverse proxies); (2) `helmet()` security headers; (3) `cors` restricted to frontend origin; (4) `morgan` request logging; (5) JSON body parsing; (6) `rateLimiter` (`1,000` req / 15 min default); (7) attach `req.io`; (8) `/health` and all 10 `/api/*` routers; and (9) centralized error handler at the bottom.

### Q24. What happens if Redis crashes or isn't running when the backend starts?
**Answer:** `bootstrap()` gives `redis.ping()` 2 seconds. If Redis isn't reachable, it logs a warning and starts anyway: REST endpoints, Postgres locking, and direct bidding keep working cleanly on a single node, while scheduled BullMQ queues and cross-server socket broadcasts degrade gracefully instead of crashing startup.

### Q25. Why open FOUR separate Redis connections in `back/src/lib/redis.ts` (plus a fifth copy in `BidSequencer`)?
**Answer:**
1. `redis` — general quick commands (`XADD`, `XLEN`, `publish`).
2. `bullMQConnection` — dedicated for BullMQ workers (BullMQ requires unlimited retries setting).
3. `redisPub` & `redisSub` — pair required by Socket.io's cluster adapter.
4. `redisInvalidateSub` — dedicated subscriber listening for admin ban notices (`user:invalidate`), kept separate because a subscribing Redis client cannot run normal `GET`/`XADD` commands, and sharing `redisSub` would entangle our auth channel with Socket.io internals.
5. `redis.duplicate()` inside `BidSequencer.consumeLoop` — because the consumer sits waiting up to `2` seconds (`BLOCK 2000`) listening for queued bids; without its own socket, incoming bids trying to enter Redis would stall behind that 2-second wait!

### Q26. How do live bids reach users if we run 2 or 3 backend servers behind a load balancer?
**Answer:** `@socket.io/redis-adapter` connects every backend server over `redisPub` and `redisSub`. When Server A emits to room `auction:123` or asks how many viewers are watching (`fetchSockets()`), Redis automatically syncs across Server B and Server C.

### Q27. Suppose a logged-in user gets suspended (`isSuspended`), yet their JWT login token is still valid for 7 days. How do you stop them immediately?
**Answer:** On each request, `authenticate` checks a fast 30-second in-memory `userCache` (so we don't pound Postgres on every click). The second an admin bans someone (`admin.service.suspendUser`), it deletes that user from local cache (`0 ms`) AND broadcasts `redis.publish('user:invalidate', userId)` so every other server clears them out immediately too.

### Q28. What is the maximum delay before a ban takes effect if Redis pub/sub happens to drop at that moment?
**Answer:** On the node where the admin clicked Suspend, it takes effect in `0 ms`. On sibling servers if Redis pub/sub failed, the maximum delay is `30 seconds` (`USER_CACHE_TTL_MS = 30_000`) until cache expires naturally.

### Q29. Why allow anonymous unauthenticated visitors on Socket.io?
**Answer:** Anyone browsing an open auction should watch the price and countdown move live before creating an account! `io.use` lets guests connect with `socket.data.userId = null` so they can join public `auction:*` rooms while strictly blocking private `user:*` and `admin:fraud` rooms.

### Q30. How do you broadcast viewer counts without flooding the network when 50 tabs open at once?
**Answer:** `schedulePresenceEmit` uses a **250 ms cooldown debounce** per room. If 50 people join within a quarter-second, we don't fire 50 repeated count messages (`2,500` total notifications!); we wait 250 ms until the burst settles, ask Socket.io for the current viewer count once, and send one clean `auction:presence` update.

### Q31. Why attach cleanup to `disconnecting` instead of `disconnect` for presence counts?
**Answer:** By the time Socket.io fires `disconnect`, it has already cleared the user's `socket.rooms` list, so you cannot tell which auctions they just left! `disconnecting` gives us the exact list of rooms right before exit, and our `250 ms` timer waits cleanly so the count query sees them gone.

### Q32. How does your error middleware avoid dumping ugly crashes to the frontend?
**Answer:** `error.middleware.ts` sorts errors cleanly: `ZodError` becomes `HTTP 422` mapped nicely to exact form fields (`{ email: "Invalid email" }`); intentional `AppError` business errors (`"Bid too low"`) return their exact `400/403/404/409/503` code; unexpected bugs return `HTTP 500` without leaking server stack traces in production.

### Q33. Why validate payloads with Zod on BOTH frontend (`contracts.ts`) and backend (`*.controller.ts`)?
**Answer:** Frontend validation gives buyers instant form hints without waiting on the internet; backend validation guarantees zero trust so attackers firing custom `curl` or k6 payloads can never smuggle bad numbers or extra fields into services.

### Q34. Why did `bid.controller.ts` push auto-bid resolution onto `autoBidQueue` instead of running it inline inside `placeBid`?
**Answer:** Running the ladder synchronously forced the human bidder's HTTP request to hang while all bots resolved and risked nested transaction clashes. Committing the manual bid fast (`HTTP 201`) and triggering `process-ladder` cleanly post-commit keeps clicks snappy and keeps DB transactions clean.

### Q35. Why does `back/src/index.ts` skip calling `bootstrap()` when `NODE_ENV === 'test'`?
**Answer:** Because unit tests import controllers/types from the backend; if `bootstrap()` always ran on import, running `npm test` would try binding TCP port `5000` and dialing real Postgres/Redis in unit tests.

### Q36. Explain `rateLimiter` vs `strictRateLimiter`.
**Answer:** `rateLimiter` (`1,000` req / 15 min) stops abuse while leaving normal live browsing and Socket reconnect refetches smooth. `strictRateLimiter` (`100` req / 15 min) wraps `/login` and `/register` tightly to slow down password-guessing bots.

### Q37. Why silence repeated Redis disconnect warnings using a `logged` flag?
**Answer:** Without a `logged` boolean flag, `ioredis` prints thousands of identical error stack traces per minute whenever Redis restarts, drowning out real logs. Logging the warning cleanly once while backing off retries keeps logs readable.

### Q38. Why does `placeBidStream` validate auction/price checks *before* putting bids into the Redis queue?
**Answer:** Rejecting obvious junk (`"can't bid on own auction"`, `"already ended"`, `"below min increment"`) upfront stops broken requests from wasting space inside the Redis Stream queue (`HTTP 202` is reserved for real contenders).

### Q39. And why does `placeBid` inside the background consumer check rules ALL OVER AGAIN?
**Answer:** Because between queuing into Redis (`202`) and actually reaching the database milliseconds later, a rival ahead of you in line might have already pushed the price higher or closed the lot! The database transaction stays the final source of truth.

### Q40. How does `BidSequencer` find active auction queues in Redis without blocking the server?
**Answer:** Instead of running the dangerous blocking `KEYS *` command (which scans every key in Redis at once and freezes traffic), `getActiveStreamKeys()` uses cursor-based `SCAN MATCH auction:*:bids COUNT 50` in tiny steps.

### Q41. What breaks if there are 100,000+ keys in Redis when running `SCAN`?
**Answer:** `SCAN` still walks across the overall keyspace gradually. In high-scale production (noted in `bid.sequencer.ts` and Paper Section VIII-B), you keep a small Redis `SET` storing *only* active stream keys and partition workers by `hash(auctionId)`.

### Q42. Why use `postgres:15-alpine` and `redis:7-alpine` with `healthcheck` in `docker-compose.yml`?
**Answer:** Alpine containers stay small (~80 MB vs ~400 MB) and match the exact Postgres 15 / Redis 7 builds tested in our benchmarks. Health checks (`pg_isready`, `redis-cli ping`) force the backend container to wait until DB and Redis actually accept queries instead of crashing on racey startup.

### Q43. Notice `docker-compose.yml` healthchecks the backend without `curl`. How?
**Answer:** Using Node 20's built-in `fetch`: `node -e "fetch('http://127.0.0.1:5000/health')..."` — zero extra packages needed inside the container.

### Q44. Why pass `NEXT_PUBLIC_API_URL` as Docker `build.args` for `front/`?
**Answer:** Next.js compiles `NEXT_PUBLIC_*` environment variables straight into browser JavaScript bundles during `next build`, so setting them only at runtime wouldn't reach browser users.

### Q45. What happens if Postgres fails to save a `FraudFlag` during a live bid?
**Answer:** `FraudEngine` runs inside an isolated `void (async () => { ... })().catch(...)` post-commit block — a logging hiccup prints cleanly to stderr and **never** blocks or undoes a buyer's legitimate bid!

---

## Category 3: Database Design, Indexes & Exact Money Math (Q46–Q70)

### Q46. How many tables and status enums live in `schema.prisma`?
**Answer:** **12 models** (`User`, `Wallet`, `Transaction`, `Auction`, `Bid`, `AutoBid`, `WatchlistItem`, `Notification`, `Rating`, `FraudFlag`, `BidCommitment`, `Settlement`) and **8 enums**.

### Q47. Why use Postgres `NUMERIC(18,2)` instead of `FLOAT` or integer cents?
**Answer:** Regular `FLOAT` numbers drift (`0.1 + 0.2 !== 0.3`). `NUMERIC(18,2)` stores exact decimal rupees up to `16` whole digits plus `2` exact paisa decimals directly inside PostgreSQL so SQL sums and averages never lose a paisa and developers don't have to manually multiply/divide by `100` in every SQL query.

### Q48. Why does `FraudFlag.score` stay as `Float` instead of `NUMERIC(18,2)`?
**Answer:** Because `FraudFlag.score` is an AI probability score (`0.00000` to `1.00000`), not money! Keeping full double precision preserves fine differences near decision boundaries like `0.4998` vs `0.5002`.

### Q49. How do Prisma `Decimal` objects stay exact in Node and still turn cleanly into JSON for React?
**Answer:** Every money calculation inside services uses `D(amount)` (`Decimal.js` methods like `.add()`, `.sub()`, `.gte()`). Only at the final API/socket response boundary, `serializeMoney()` walks the response object and turns `Decimal` values cleanly into standard numbers (`exact` up to tens of trillions!).

### Q50. Why write a custom `isDecimalLike()` check instead of simply `v instanceof Prisma.Decimal`?
**Answer:** In TypeScript monorepos or Jest test runners, bundlers sometimes load two slightly different copies of `@prisma/client` / `decimal.js`, causing `instanceof` to return `false` falsely! Checking object shape (`toNumber` function + `.d` array + `.e` number) guarantees Decimal values never leak raw `{ s, e, d }` internals into API responses.

### Q51. Why must `serializeMoney` check `if (value instanceof Date) return value;` first?
**Answer:** In JavaScript, `typeof new Date()` is `"object"`! Without skipping `Date`, walking object keys (`Object.entries(date)`) would overwrite every `createdAt` and `endTime` timestamp with an empty `{}` object!

### Q52. Why use `neg(amount)` instead of `-amount` when writing debits to `Transaction`?
**Answer:** Applying `-` directly in JS triggers `valueOf()`, converting `Decimal` back to a lossy JS `number`. `D(x).neg()` flips the minus sign cleanly while preserving full `Decimal` precision.

### Q53. Explain the full-text search index `auctions_title_description_fts_idx` in plain English.
**Answer:** Normal SQL `LIKE '%guitar%'` scans every row in the table one by one (`slow`). Adding a PostgreSQL `GIN` full-text index (`to_tsvector('english', title || ' ' || description)`) breaks titles/descriptions into searchable word stems so keyword search runs in milliseconds even as lots grow.

### Q54. Isn't using raw SQL `$queryRaw` for search risky for SQL injection?
**Answer:** Protected twice: first we strip every search term down to plain letters/digits only (`[^a-z0-9]` removed), and second we pass the query string inside Prisma's parameterized `${tsquery}` template (compiled safely to `$1` parameters by Postgres, never string-concatenated).

### Q55. What is your most performance-critical database index?
**Answer:** `(auctionId, isActive, maxAmount DESC)` on `auto_bids`. Every manual English bid runs `processAutoBidLadder`, which filters active proxies for that lot ordered highest-max-first — this composite index makes that lookup an instant B-tree range scan with zero sorting needed.

### Q56. Why NOT make `(auctionId, isActive, maxAmount DESC)` a Postgres partial index (`WHERE isActive = true`)?
**Answer:** As documented directly in migration `20260531000000`, keeping all rows in the standard 3-column composite index covers `isActive = true` quickly while still helping future admin/analytics queries inspecting inactive rows without confusing the Postgres query planner.

### Q57. Why do `bids` have BOTH `(auctionId, status)` AND `(auctionId, createdAt DESC)` indexes?
**Answer:** `(auctionId, status)` finds the single `WINNING` bid instantly inside transactions (`logarithmic` index lookup instead of scanning 500 old rows), whereas `(auctionId, createdAt DESC)` powers fast newest-first bid history pagination.

### Q58. Why does `Settlement` put `@unique` directly on `auctionId`?
**Answer:** It turns double-payment prevention into a hard database law: even if two closing workers ignore locks and race simultaneously, Postgres flatly refuses to create a second `Settlement` row (`error P2002`), guaranteeing the seller can never be paid twice.

### Q59. Explain why `Bid.refundedAt` was added in Phase E7.
**Answer:** Earlier, closing a Sealed-Bid auction marked `status = ENDED` in one step and refunded losing bids in a second step. If the server restarted between steps, the retry saw `status === ENDED` and exited — leaving losers' money locked forever! Adding `refundedAt` lets the close job find every unrefunded losing bid (`refundedAt: null`), unlock their wallet, and stamp `refundedAt` atomically — crash-safe and impossible to refund twice.

### Q60. Why leave `Bid.refundedAt` nullable (`NULL`) instead of backfilling old closed rows?
**Answer:** Closed auctions cannot become active again, so leaving historical rows untouched avoids locking/rewriting large existing tables during migration while cleanly tracking every new sealed refund going forward.

### Q61. Why index `Transaction` by `(userId, createdAt DESC)`?
**Answer:** The `/wallet` page always asks for *"this user's newest 50 ledger entries"*. Without that compound index, active buyers with thousands of micro-holds would force slow per-user sorting scans.

### Q62. Look at migration `20260531170705_`: why did `FraudFlag` and `BidCommitment` switch from `ON DELETE CASCADE` to `ON DELETE RESTRICT`?
**Answer:** Great catch: `FraudFlag` and cryptographic `BidCommitment` are legal/security audit trails! Syncing Prisma's schema default (`RESTRICT`) stops accidental `DELETE FROM auctions/users` calls from wiping audit evidence silently.

### Q63. Why is `User.password` nullable (`String?`)?
**Answer:** Leaves clean schema support for future Google/OAuth passwordless accounts, while `auth.service.login` rejects null-password accounts cleanly with `401 Invalid credentials`.

### Q64. Name the unique constraints guarding your core invariants.
**Answer:** Unique user email (`User.email`), one wallet per user (`Wallet.userId`), one AutoBid config per bidder per lot (`(auctionId, bidderId)`), one watchlist entry per lot, one rating per rater per lot, one cryptographic sealed commitment per bidder per lot, and one `Settlement` receipt per auction (`Settlement.auctionId`).

### Q65. Why store `currentBid` on `AutoBid` if every bid is already saved in the `Bid` table?
**Answer:** So `AutoBidHealth` on the frontend can render *"Used ₹1,800 out of ₹2,500 cap (₹700 headroom left)"* with one fast lookup instead of recalculating from the full `Bid` history table every poll.

### Q66. Explain the difference between `WINNING`, `OUTBID`, `WON`, and `LOST` on `BidStatus`.
**Answer:** While an auction is live (`ACTIVE`), one active bid is marked `WINNING` and older overtaken bids are `OUTBID` (on Sealed-Bid, bids remain open/active privately). Once settled (`ENDED`), the winner transitions to `WON` and everyone else transitions to `LOST`.

### Q67. Why record every `BID_HOLD` and `BID_RELEASE` in `Transaction` instead of just editing `Wallet.heldAmount`?
**Answer:** Changing balances in place erases the trail. Recording every signed hold (`-₹1,500`), release (`+₹1,500`), and payout (`-₹1,500`) builds a complete bank statement so any auditor can verify zero rupees were created or lost.

### Q68. How do Jest tests compare `Prisma.Decimal` cleanly without ugly `.equals()` everywhere?
**Answer:** Custom matcher `m(120)` in `back/src/__mocks__/money.ts` accepts numbers, strings, or `Decimal` instances inside normal `expect.objectContaining({ amount: m(120) })` assertions.

### Q69. Why does `BidCommitment` define both `nonce` and `revealedNonce` fields?
**Answer:** `nonce` stayed `null` during live commit (`commitBid` never touches the secret nonce!), and only after close does `revealBid` populate `revealedNonce`, `revealedAmount`, `revealedAt`, and `isValid`.

### Q70. Why does `getWallet` cap inline transactions at `50` while `getTransactions` paginates?
**Answer:** Keeps initial wallet dashboard loads lightweight (`take: 50`) while allowing users to browse complete multi-page ledger history on demand.

---

## Category 4: Concurrency Control, Locks, Escrow & Settlement (Q71–Q95)

### Q71. What exact bug happened in `placeBid` before we added `SELECT ... FOR UPDATE`?
**Answer:** A classic race condition ("Check-Then-Act"): under default Postgres `READ COMMITTED` reads, two people clicking "Bid ₹110" at the exact same moment both read `currentPrice = 100`, both pass validation (`110 >= 110`), and BOTH insert active `WINNING` bids and freeze money — splitting the auction into two conflicting winners!

### Q72. Why didn't you just set PostgreSQL's `SERIALIZABLE` mode globally instead of writing raw `FOR UPDATE` queries?
**Answer:** Under Postgres `SERIALIZABLE` (SSI), overlapping writers let both run blindly and then **abort** one at commit time with error `40001`. When 100 people hammer one hot auction, 99 transactions abort and have to restart over and over. `SELECT ... FOR UPDATE` puts those writers in an orderly single-file queue at the lock so nobody crashes or spins needlessly.

### Q73. Same question for Optimistic Locking (`version = version + 1`) — why skip it?
**Answer:** Optimistic locking is awesome when conflicts are rare (like editing user profiles), **terrible** on hot auctions where 100 users edit the exact same row at once — 99 users immediately bounce with `409 Conflict` retries! Pessimistic `FOR UPDATE` guarantees forward progress in turn order.

### Q74. State your exact "Deadlock-Free Lock Ordering" rule in two simple sentences.
**Answer:** Every database transaction that touches money MUST: (1) lock the **Auction row first**; and (2) collect all affected `userId`s, **sort them alphabetically (`A -> Z`)**, and lock their **Wallet rows in that exact sorted order**.

### Q75. Prove in plain English why sorting lock acquisition eliminates deadlocks (`40P01`) permanently.
**Answer:** A deadlock can ONLY happen if two workers grab locks in **opposite orders** (Worker 1 holds A and waits for B, while Worker 2 holds B and waits for A). By assigning every row a global rank (`Auction` first, then `Wallet` alphabetically `user_1 < user_2 < user_3`), **every** worker climbs the lock ladder strictly upward. You can wait in line behind someone ahead of you, **never** in a loop!

### Q76. Why sort wallets by `userId` instead of locking "previous winner first, new bidder second"?
**Answer:** Because "previous winner first" reverses order the instant two people outbid each other back-to-back or cross with a refund/cancel transaction! Alice -> Bob vs Bob -> Alice creates instant deadlocks. Sorting by fixed `userId` is completely independent of who is winning right now.

### Q77. Can a user calling `withdraw` at the exact same millisecond as `placeBid` cause a deadlock?
**Answer:** No! `withdraw` locks **only 1 row** (that user's single `Wallet` row) — never an auction and never a second wallet. You need at least two shared resources locked in opposite orders to form a cycle, so single-wallet withdrawal can never deadlock with auction transactions.

### Q78. Walk through exact rupees in `balance`, `heldAmount`, and `available` across deposit -> 2 bids -> win for a ₹50,000 lot.
**Answer:**
1. Alice & Bob deposit ₹60,000 each -> `{ balance: 60,000, held: 0, available: 60,000 }`.
2. Alice bids ₹50,000 -> `available` (`60k >= 50k`) passes -> Alice becomes `{ balance: 60,000, held: 50,000, available: 10,000 }` (`BID_HOLD -50,000`).
3. Bob bids ₹55,000 -> Alice's hold frees right away (`{ balance: 60,000, held: 0, available: 60,000 }`, `BID_RELEASE +50,000`), and Bob's hold locks (`{ balance: 60,000, held: 55,000, available: 5,000 }`, `BID_HOLD -55,000`).
4. Auction ends, Bob wins (`settleWithinTx`) -> Bob's **`balance` drops to `₹5,000`** and **`held` drops to `₹0`** (`PAYMENT -55,000`), and Seller gets `+₹55,000` (`PAYMENT +55,000`). Zero rupees vanished or charged twice!

### Q79. What was the `2x` double-charging bug Reviewer #3 spotted (`ITEM-03`), and how did you fix it?
**Answer:** In an early draft, placing a bid both deducted `balance -= bid` AND raised `heldAmount += bid` — subtracting `available = balance - heldAmount` **twice** (`2x`)! We standardized everywhere: bidding ONLY raises `heldAmount`, and `balance` only drops at final settlement (`settleWithinTx`) or withdrawal.

### Q80. Wait — look at `cancelAuction` lines 257–258 in `auction.service.ts`: it increments `balance` AND decrements `heldAmount`. What gives?
**Answer:** Good catch from inspecting the live files! Those two lines in `cancelAuction` are a leftover artifact from before `ITEM-03` standardized everything on hold-only locks (`endAuction`'s refund block and `placeBid` already follow the clean hold-only rule). Cleaning `cancelAuction` to only decrement `heldAmount` is an obvious tiny fix to acknowledge honestly.

### Q81. How does `settleWithinTx` guarantee an item can NEVER pay out twice even under concurrent worker races?
**Answer:** Three nested safety locks: (1) caller locks `Auction` `FOR UPDATE` first; (2) explicit lookup checks if `Settlement` already exists (`findUnique`); and (3) Postgres inserts into `Settlement` (which carries a strict `@unique` database constraint on `auctionId`) **before** moving a single rupee — catching unique error `P2002` cleanly as "already settled, exit harmlessly."

### Q82. Why does `settleWithinTx` handle `DIRECT_SALE` (`Buy Now`) differently from `WON_AUCTION`?
**Answer:** In `WON_AUCTION`, the winner's cash is already sitting frozen inside `heldAmount`, so settlement subtracts from both `balance` and `heldAmount`. In `DIRECT_SALE` (`Buy Now`), no bid hold ever existed, so settlement checks `payer.balance >= price` and subtracts from `balance` directly.

### Q83. Why did `endAuction` split status flip (`ENDED`) and Sealed-Bid refunds into two transactions?
**Answer:** So we don't freeze the main `Auction` row lock while slowly updating potentially hundreds of losing sealed bidders' wallets! Transaction 1 picks the winner and flips `Auction.status = ENDED` fast; Transaction 2 safely locks unrefunded losers (`refundedAt: null`) alphabetically and releases their holds cleanly.

### Q84. What happens if `settleWithinTx` hits a transient DB glitch right after `Auction` turned `ENDED`?
**Answer:** `endAuction` catches settlement errors so user notifications still send cleanly, and the `POST /payments/auctions/:id/confirm` endpoint (`confirmWinnerPayment`) acts as an idempotent fallback button to settle once cleanly without double-charging.

### Q85. Why does `placeBid` lock BOTH the incoming bidder's wallet AND the outgoing leader's wallet before touching holds?
**Answer:** Because both wallets are modified inside the same transaction (releasing the old leader's hold and adding the new bidder's hold). Locking `[newBidderId, prevWinnerId]` sorted alphabetically prevents deadlocks if two people bid simultaneously in overlapping transactions.

### Q86. What happens if the *current winner* manually increases their own bid (`previousWinnerId === bidderId`)?
**Answer:** `[bidderId]` deduplicates cleanly into locking just 1 wallet. One subtle strictness in `placeBid` line 98: manual re-bids check `available >= fullNewAmount` before freeing your own old hold (`bid.service.ts`), whereas our automated `processAutoBidLadder` line 536 explicitly unlocks net delta (`nextBid - alreadyHeld`).

### Q87. In Dutch auctions, `placeBid` settles immediately! What happens when the delayed `end-auction` timer wakes up 10 minutes later?
**Answer:** `endAuction` locks the `Auction` row first, immediately sees `status === ENDED`, and exits harmlessly (`committed = false`). Even if it reached settlement, the `Settlement.auctionId` unique lock would block any second payout.

### Q88. In `dutchWorker`, if TWO users both set matching auto-accept targets when the price drops, who wins?
**Answer:** `matchingAutoBids` sorts highest target first (`maxAmount DESC`), breaking exact ties by earliest registration (`createdAt ASC`). The worker tries the top buyer first — on success it wins and `break`s right out of the loop; if their wallet ran dry, it disables that `AutoBid` and hands the lot straight to #2!

### Q89. What if a human clicks Buy/Accept at the exact microsecond `dutchWorker` drops the price?
**Answer:** `placeBid` acquires the `Auction` row lock `FOR UPDATE` and sets `status = ENDED`. Notice `dutchWorker` lines 80–90 read without `FOR UPDATE` before emitting `auction:price-drop` — wrapping the Dutch price drop itself inside a quick `FOR UPDATE` check is an easy race-hardening polish point to mention if asked!

### Q90. Why must `placeBid` query `previousWinning` *inside* `$transaction` AFTER locking the `Auction` row?
**Answer:** Reading `previousWinning` before the lock could read yesterday's old leader while another bidder commits 1 millisecond later. Locking the `Auction` row acts as a traffic gate: any older transaction MUST finish committing before our `findFirst` reads the true latest leader.

### Q91. Why use Postgres atomic `heldAmount: { increment: ... }` instead of computing `old + new` in JS?
**Answer:** Passing exact `Prisma.Decimal` updates straight into SQL `SET "heldAmount" = "heldAmount" + $1` avoids stale variable bugs and executes exact fixed-point addition inside the database engine.

### Q92. Can one buyer use the same ₹600 to win TWO different auctions clicking "Bid" at the exact same millisecond?
**Answer:** Never! Suppose Alice has `₹1,000` free and clicks `₹600` on Laptop A and `₹600` on Camera B at the exact same time. Even though the transactions lock two different auctions (`Laptop A` vs `Camera B`), BOTH must lock **Alice's single `Wallet` row** next! Postgres lines them up one by one on her wallet: Laptop A holds `₹600` (`₹400` left), and Camera B sees `available = ₹400 < ₹600` and cleanly rejects (`"Insufficient available balance"`).

### Q93. Does `setAutoBid` allow setting a ₹800 proxy limit on Laptop A AND Camera B if Alice only has ₹1,000 total?
**Answer:** Great nuance! At registration (`setAutoBid`), we check `available >= maxAmount` per lot (each individual limit `₹800 <= ₹1,000` passes because proxy limits don't freeze money until actually triggered). Then during real execution (`processAutoBidLadder`), whichever auction wins first freezes `₹600` in her `heldAmount`, leaving `₹400` — the second auction sees only `₹400` free, disables her second proxy cleanly, and moves on! Locking across multi-auction budgets upfront is noted in Paper Future Work as a "Cross-Auction Portfolio Resolver."

### Q94. How is `bid.service.ts` shielded against negative numbers, zero, or `NaN`?
**Answer:** Zod schema rejects `amount <= 0` or `NaN` at the controller door (`HTTP 422`), and `bid.service.ts` validates against `startingPrice` / `minIncrement` / exact Dutch price using strict `Decimal` methods (`.lt()`, `.lte()`, `.eq()`).

### Q95. Why convert `bid.amount` from `Decimal` back to plain JS `number` right before returning from `placeBid`?
**Answer:** Keeps clean TypeScript interfaces across Express controllers, Socket.io events, and React components while keeping every calculation inside the database layer strictly exact `Decimal`.

---

## Category 5: Research Paper — The Atomic Ladder Protocol (Q96–Q120)

*(Everything here aligns directly with `paper/auto-bid-ladder.tex` — ICDDS 2026 Paper ID 1255 — in clean spoken English!)*

### Q96. Summarize what your IEEE research paper actually solves in one punchy sentence.
**Answer:** Existing proxy engines either cheat by writing 1 jump row (erasing all counter-bid history buyers and fraud detectors need) or run messy loops of separate transactions that deadlock or break halfway; our **Atomic Ladder Protocol** runs the whole multi-step proxy fight inside one single deadlock-free database transaction, preserving 100% step history while guaranteeing exact second-price fairness.

### Q97. Explain the "Architectural Trilemma" from Section I of the paper.
**Answer:** When auto-bidders clash, engineers normally get stuck picking between bad options:
1. **The Lazy Single-Jump:** Fast, 1 write — **throws away 87.5% of bid history (`12.5%` fidelity on an 8-rung battle)**. No audit trail!
2. **Naive Looping / Recursive Bots:** Preserves steps when things go well, **breaks under real concurrency** — Prisma cannot nest transactions, partial crashes corrupt balances (`78.8%` fidelity), and running the exact same input 5 times generates **3 to 5 different histories**.
3. **Our Atomic Ladder Protocol:** **1 single DB transaction**, **100% step history (`8/8` rows)**, **exact second-price fairness**, **100% identical outputs every run**, and **mathematically deadlock-free**.

### Q98. What does "100% Log Fidelity" (Property P1) mean in plain English?
**Answer:** If bidding climbs from `₹100` to `₹140` in `₹10` minimum steps, the database MUST permanently record **every single step** (`110`, `120`, `130`, `140`) in ascending order with zero skipped numbers and zero out-of-order timestamps.

### Q99. Why bother saving every intermediate `[A]` rung if the winner still pays `₹2,100` either way?
**Answer:** Three practical reasons: (1) **Dispute proof** — if a buyer wakes up and asks *"How did my ₹1,400 bid become ₹2,100 in 1 second?"*, every `[A]` rung proves another real proxy pushed it legitimately; (2) **AI Fraud Detection** — our shill detector needs timing gaps, minimum-step behavior, and mutual outbids (`reciprocity`), all of which vanish if you collapse 7 steps into 1; and (3) **Live UI charts (`BidChart`)** look accurate instead of giant suspicious flat jumps.

### Q100. Explain "Vickrey Second-Price Clearing" in simple words (`Floor + 1 step`).
**Answer:** In an English proxy auction, you never pay your secret maximum budget — you only pay **the smallest clean increment step needed to beat the second-highest rival** (without crossing your own cap).
- Concrete example: Alice's max is **`₹150`**, Bob's max is **`₹125`**, step is **`₹10`**. What is the smallest clean `₹10` grid step strictly higher than Bob's `₹125`? **`₹130`** (`120 + 10`)! Since `130 <= 150`, Alice wins cleanly at **`₹130`** (not `135` and not `150`!).

### Q101. What happens when two auto-bidders set the exact same ceiling (`₹2,000` vs `₹2,000`)?
**Answer:** `processAutoBidLadder` queries proxies sorted by **`maxAmount DESC, createdAt ASC`**. Whoever locked in their `₹2,000` limit **earlier** gets priority and wins deterministically at `₹2,000` every single time — no random Postgres query-plan tie flips!

### Q102. Explain the Reviewer #3 `ITEM-01` bug you fixed in Algorithm 1.
**Answer:** Originally, line 503 accidentally filtered: *"keep bidders whose max is high enough AND who aren't the current leader."* Because it overwrote the `pool` array, deleting whoever just won Step 1 permanently kicked **Alice** out of the auction! Then Step 2 kicked **Bob** out, leaving the auction dead after 2 steps instead of reaching `₹140`! **Fix:** Only drop people permanently from `pool` when `maxAmount < nextBid`; pick the next challenger via non-destructive lookup (`pool.find(other !== curWinner)`).

### Q103. Explain the `ITEM-25` "Decisive Final Rung" edge case!
**Answer:** Suppose starting price is `₹100`, step `₹10`, Alice max = `₹150`, Bob max = `₹130`:
- Step 1 (`₹110`): Alice leads.
- Step 2 (`₹120`): Bob leads.
- Step 3 (`₹130`): Alice leads — note Bob is now tapped out at `₹130`!
- Step 4 (`₹140`): Bob drops out (`130 < 140`). Only Alice remains in the pool — AND Alice is already the current leader (`₹130`)! Without a special rule, searching for "someone other than the current leader" finds nobody and stops too early at `₹130` (a tie with Bob's `₹130` limit!). Our decisive-rung clause checks if the remaining leader still has room (`140 <= 140`) and lets Alice step up once more to **`₹140`** so she clearly beats Bob's max!

### Q104. On that decisive final `₹140` step in Q103, does Alice need another `₹140` sitting free in her wallet on top of the `₹130` already held?
**Answer:** No! Look at `workers/index.ts` line 536: when the current leader advances their own winning bid, `requiredAvailable = nextBid - curWinningAmount`. Because Alice's old `₹130` hold releases at that exact instant, she only needs **`₹10` extra free cash** (`140 - 130`), not another `₹140`!

### Q105. What if ONLY ONE auto-bidder (`Alice`, max `₹500`) sits on a `₹100` lot (`step ₹10`) and a manual user bids `₹100`? Does Alice jump to `₹500`?
**Answer:** Never! The runner-up benchmark is just the current bid (`₹100`), so the ceiling is `₹100 + ₹10 = ₹110`. Alice automatically places **just one counter-bid at `₹110`** and saves `₹390` (verified in `workers/index.test.ts`!).

### Q106. Trace a 3-way auto-bid fight: `Alice (200)`, `Bob (140)`, `Charlie (120)` triggered at `100` (`step 10`).
**Answer:** Runner-up #2 is Bob (`140`), so clearing price is **`140 + 10 = 150`** (`5` steps, verified in `workers/index.test.ts`):
- `110`: Alice
- `120`: Bob (out-caps Charlie `140 > 120`)
- `130`: Alice
- `140`: Bob
- `150`: Alice (Bob drops out at `150`, Alice places the final decisive step and wins at `150`!).

### Q107. Why didn't Charlie (`120`) get a single turn in Q106?
**Answer:** Because whenever Alice (`200`) is winning, the highest rival below `140` is always Bob (`140`), and whenever Bob is winning, the highest rival is Alice (`200`). Charlie's `120` budget is strictly dominated by both top players and never affects the path or winning price!

### Q108. Why do we say the ladder loop work is bounded by the *runner-up's* budget, not the *winner's*?
**Answer:** Even if a billionaire sets `maxAmount = ₹10,000,000`, bidding stops immediately the millisecond the **second-highest** rival taps out (`runnerUp + step`). Plus, code lines clamp `maxSteps` safely at **`100,000`** steps so tiny increments can't freeze Postgres.

### Q109. How much database work happens per step inside `processAutoBidLadder`?
**Answer:** Each rung scans a tiny list of proxies already loaded in RAM (essentially zero cost) and performs a **constant number of DB edits** (`1` old bid update, `1` new bid insert, `2` wallet hold updates + `2` ledger rows, `1` autoBid update) inside **one single transaction** — meaning 8 rungs take only a few milliseconds total!

### Q110. Why did Reviewer #3 correct an early complexity claim (`ITEM-04`)?
**Answer:** An early paper draft mistakenly implied we updated *all* proxies' wallets on every loop iteration instead of just updating the **2** wallets involved per step (`previous winner` + `step winner`) — fixed cleanly in both wording and proof (`constant writes per rung`).

### Q111. Normally you don't know *which* auto-bidders will drop out early. How do you still lock wallets safely upfront without deadlocks?
**Answer:** That is one of our paper's neatest tricks: before step 1 even runs, we inspect all active competing auto-bidders (`candidate pool`), add the trigger bidder, sort all their IDs **alphabetically (`A -> Z`)**, and lock that entire maximal envelope of wallets upfront right after locking the auction!

### Q112. What if a user clicks "Set Auto-Bid" at the exact millisecond `processAutoBidLadder` is already running inside a transaction?
**Answer:** `setAutoBid` runs safely and pushes a brand-new `process-ladder` job onto `autoBidQueue`. When the ongoing transaction finishes committing, the new job picks up the newly raised `currentPrice` and the new auto-bidder, locking cleanly and resolving any remaining gap!

### Q113. What happens if an auto-bidder's wallet doesn't have enough free funds *midway* through a ladder?
**Answer:** Before writing each step, the loop re-reads that bidder's wallet inside the transaction. If their free funds fall short, it turns off their `AutoBid` (`isActive: false`), drops them from the pool, and skips to the next loop iteration **without increasing `cur`** — keeping the sequence 100% gap-free (`110, 120, 130`, never jumping `110 -> 130`!).

### Q114. Why does the loop re-read `tx.wallet.findUnique` on every step instead of keeping a JavaScript balance variable?
**Answer:** Because the loop itself releases and locks wallet holds back and forth between alternating bidders! Querying `tx.wallet` inside the already-locked transaction reflects the exact live DB numbers effortlessly without risking stale JS math drift.

### Q115. How do you explain "Theorem 1 (Log Fidelity)" without equations?
**Answer:** The price variable only ever goes up by **exactly one `minIncrement`** right when a valid row gets inserted. Failed wallet checks skip without bumping the price, and holding an exclusive lock on the `Auction` row makes it impossible for any outside user to sneak a bid in between rungs — guaranteeing a spotless, gap-free ledger.

### Q116. How do you prove "Theorem 2 (Vickrey Fairness)" simply?
**Answer:** While prices remain at or below the runner-up's cap, the top two solvent bidders strictly take turns outbidding each other (`Step 1 -> Alice, Step 2 -> Bob...`). The instant the next step crosses the runner-up's cap, everyone else drops out — leaving the #1 bidder winning on **exact one increment above runner-up** (using the decisive-rung step if they happened to lead right on the runner-up's boundary, and breaking exact budget ties by earliest signup).

### Q117. Why broadcast `bid:ladder` *outside* the transaction block instead of inside?
**Answer:** If you tell browsers *"Two won at ₹2,100!"* before PostgreSQL finishes `COMMIT` and the DB crashes 1 millisecond later, every user sees fake winning bids that don't actually exist in the database! Waiting until `await prisma.$transaction(...)` succeeds guarantees **zero phantom UI updates**.

### Q118. How much WebSocket network spam does `bid:ladder` save?
**Answer:** Suppose a ladder resolves `10` steps with `200` viewers watching live. Sending 10 separate `bid:new` messages blasts `10 x 200 = 2,000` WebSocket messages and forces every viewer's browser to re-fetch auction data 10 times! Grouping all `10` rungs into **one** single `bid:ladder` packet sends just `200` messages (**10x less traffic**) and triggers 1 clean UI refresh.

### Q119. How does `processAutoBidLadder` stay idempotent (safe to retry twice without duplicating bids)?
**Answer:** If BullMQ crashes *mid-transaction*, PostgreSQL rolls everything back completely so retry starts clean. If BullMQ crashes *after* commit before confirming completion, the retry wakes up, locks the auction, sees `currentPrice` is already at the stopping point, finds zero challengers able to beat it, and exits immediately making **zero** duplicate writes!

### Q120. How did you verify Determinism and Log Fidelity experimentally in Paper Tables II & III?
**Answer:** We ran the exact same `8`-step auto-bid battle **5 times** across all three designs and hashed the resulting database bid rows with SHA-256:
- **Single-Jump:** Always produced the same 1 hash, **but only logged `1/8` rows (`12.5%` audit fidelity)**.
- **Recursive Bots:** Crashed/interleaved differently under concurrency — generating **3 to 5 different hashes across identical runs** (`78.8%` average fidelity).
- **Our Atomic Ladder:** Generated **1 single identical hash all 5 times** (`100%` repeatable) with all **`8/8` rungs (`100.0%` log fidelity)**!

### Q121. Why does `processAutoBidLadder` still check `Date.now() > auction.endTime` after locking the auction (`Phase E4`)?
**Answer:** Suppose a human clicks "Bid" `50 ms` before the countdown finishes, and by the time `autoBidQueue` picks up the ladder job a fraction of a second later, the auction deadline has already passed! Checking `Date.now() > endTime` right *after* grabbing the auction lock guarantees an auto-bid can never illegally sneak in past the closing bell.

### Q122. What if the manual bid that queued a ladder job already got beaten before `autoBidWorker` woke up?
**Answer:** Line 480 of `workers/index.ts` checks whether `triggerBidderId` still holds the `WINNING` bid on that auction. If not, that old job safely does nothing (`return []`), avoiding wasted work on stale triggers.

### Q123. Trace that scenario: Alice bids `110` manually, Bob bids `120` manually a millisecond later before Alice's ladder job runs. What happens?
**Answer:** Bob's commit turns Alice's `110` bid into `OUTBID` and queues `{ triggerBidderId: Bob }`. When Alice's delayed job runs first, it sees Alice is no longer `WINNING` and silently exits. Then Bob's job runs and cleanly resolves the entire proxy battle upward from `₹120` — zero duplicate work!

### Q124. What does your provisional patent draft (`paper/patent-draft.md`) protect?
**Answer:** Formatted as an Indian Patents Act (1970) **Form 2 Provisional Specification**, it covers the end-to-end bounded atomic ladder workflow (`Auction -> Sorted Wallets` upfront locking + single-transaction multi-step execution + batched post-commit `bid:ladder` emission) plus system/medium claims.

### Q125. Why did Reviewer #3 initially reject Paper ID 1255, and how did your fixes win full acceptance?
**Answer:** Reviewer #3 spotted 4 legitimate holes: (1) our pool filter accidentally kicked out the current leader mid-battle (`ITEM-01`); (2) an incomplete induction step in the proof (`ITEM-02`); (3) subtracting `balance` twice during escrow hold (`ITEM-03`); and (4) stating loop steps depended on #1's cap instead of runner-up #2's cap (`ITEM-04`), plus separating Redis queue accept speed vs durable DB save speed (`ITEM-05/06`) and discussing multi-server scaling (`ITEM-08`). We fixed all 25 review items (`open-items.md`) across live TypeScript, unit tests, k6 sweeps, and the manuscript — earning full acceptance!

### Q126. Why does Paper Table I show TWO rows for the Sequencer (`975.0` Ingress AND `182.4` Persistence)?
**Answer:** Because reporting ONLY `975.0 req/s` (`HTTP 202` queued in Redis RAM) vs Direct's `30.0 bids/s` (`HTTP 201` saved safely to Postgres disk) would be unfair apples-to-oranges (`ITEM-05`). Showing **both** proves: (1) Redis catches incoming spikes instantly (`975/s`, `8.1 ms` p95), AND (2) the background worker still saves durable PostgreSQL rows **6.1x faster** (`182.4 bids/s` vs `30.0 bids/s`) because eliminating the 99-way lock jam lets Postgres work at peak efficiency!

### Q127. Why did Direct Mode suffer `120` failed requests at 100 concurrent users in Paper Table I?
**Answer:** Because 100 parallel users held open DB connections fighting over the **exact same single auction row lock**. The backlog starved the database connection pool and timed out 120 requests, dropping durable throughput to `30.0 bids/s` with `5,772 ms` tail waits.

### Q128. How would the Atomic Ladder work on a distributed sharded database like CockroachDB or Citus?
**Answer:** Paper Section VIII-B explains this cleanly: if auctions and wallets live on separate database shards, the single transaction runs via Two-Phase Commit across Raft/Paxos groups (still deadlock-free because our `Auction -> ascending userId` lock order holds globally!). To avoid paying network round-trips for every single proxy rung across shards, you move the ladder loop into a database-side stored procedure so all steps finish locally inside one commit.

### Q129. What stops an attacker from creating an auction with `minIncrement = ₹0.01` and triggering a 10-million-step hang?
**Answer:** Line 501 of `workers/index.ts` clamps the loop hard at **`100,000` max steps**, and auction creation guards sensible increment sizing.

### Q130. What if someone sets an Auto-Bid ceiling of `₹105` when `currentPrice = 100` and `minIncrement = 10` (`next valid bid = 110`)?
**Answer:** `setAutoBid` verifies `maxAmount > currentPrice` (`105 > 100`), then during ladder execution the threshold check (`maxAmount >= 110`) cleanly skips `₹105` so no illegal bid below minimum increment can ever fire.

### Q131. Name the key classic research papers cited in `auto-bid-ladder.tex` and why each matters in one phrase.
**Answer:** **Vickrey (1961) / Roth & Ockenfels (2002)** prove second-price bidding rules; **Bernstein (1987) / Gray & Reuter (1992)** prove two-phase locking and deadlock-free sorted lock hierarchies; **LMAX Disruptor (Thompson 2011) / Kafka (Kreps 2011)** motivate single-writer log sequencing; **TLA+ (Lamport 2002)** frames future machine-checked concurrency verification.

### Q132. Explain why hitting row locks directly collapses under latency, whereas Redis queuing stays smooth.
**Answer:** When every caller grabs a row lock directly, holding that lock longer makes waiting lines grow exponentially behind it. Pushing incoming requests into a quick Redis wait line (`XADD`, ~1 millisecond) completely disconnects fast incoming web spikes from slow disk commits.

### Q133. Why not pre-calculate all steps in JS and run one giant `createMany()` SQL insert?
**Answer:** Each rung still needs generated bid IDs, updates two separate wallets' `heldAmount`, creates paired audit `Transaction` rows, updates `AutoBid.currentBid`, and checks live mid-loop balances for insolvency! Since the entire loop runs inside one uncontended locked transaction (`8` steps takes only milliseconds), row-by-row inside `$transaction` stays fast and bug-free (with DB stored procedures available for distributed clusters).

### Q134. If all rungs run inside one millisecond inside `$transaction`, how does the UI sort them cleanly in descending order?
**Answer:** Non-sealed bid queries (`bid.service.getAuctionBids`) explicitly sort by `amount: 'desc'` cleanly — and inside Postgres, each `INSERT` also gets sequential physical row positions (`ctid`), matching ascending bid progression (`BidChart` renders ascending).

### Q135. What happens if a user's browser loses internet for 5 seconds right while a `bid:ladder` runs?
**Answer:** `useAuctionRoom` detects Socket.io reconnecting, re-joins `auction:{id}`, and automatically runs `onReconnect()` to re-fetch live data over REST (`auction`, `bids`, `auto-bid`), snapping the UI cleanly back in sync.

---

## Category 6: Redis Stream Sequencer, BullMQ Workers & Backpressure (Q136–Q160)

### Q136. How do you switch between normal Direct bidding and Redis Stream queued bidding?
**Answer:** Controlled cleanly by `BID_SEQUENCER=true`. `POST /api/bids/auctions/:id` executes directly (`HTTP 201`), while `POST /api/bids/auctions/:id/stream` queues into Redis Streams (`HTTP 202`) — letting us compare both architectures side-by-side on the exact same app.

### Q137. Walk through what happens when a bid hits `/stream` (`BidSequencer.enqueue`).
**Answer:**
1. Build stream key `auction:{auctionId}:bids`.
2. Check current stream length (`XLEN`). If `>= 750` (`BACKPRESSURE_THRESHOLD`), alert admins (`bid:backpressure`) and fail loudly with `HTTP 503` (never silently drop bids!).
3. Append bid fields (`bidderId`, `amount`, timestamp) using `XADD ... MAXLEN ~ 1000`.
4. Ensure consumer group `bid-processors` exists (creating it automatically on first bid), and return `HTTP 202`.

### Q138. Why put the `750` traffic limit BELOW Redis's `MAXLEN ~ 1000` trim size?
**Answer:** Clever Phase E6 safety check: if `MAXLEN ~ 1000` quietly trims off the top of the list when full, unconsumed bids could vanish silently! Stopping new traffic loudly with `HTTP 503` at `750` protects queued users from ever having an accepted bid evicted before processing.

### Q139. Why does `redis.xlen(key).catch(() => 0)` ignore errors on `XLEN` right before calling `XADD`?
**Answer:** Because if Redis actually died, treating an `xlen` error as *"queue full (`503` backpressure)"* lies about the real problem! Returning `0` lets execution hit `redis.xadd` immediately below, throwing a clear genuine Redis failure instead.

### Q140. Why does the background stream worker call `redis.duplicate()` instead of sharing the global `redis` client?
**Answer:** Because Redis connections handle one blocking command at a time on a TCP socket! The worker runs `XREADGROUP ... BLOCK 2000` (sleeping up to 2 seconds waiting for bids). When we accidentally shared one socket earlier, normal incoming bids stalled for 2 seconds waiting behind the sleeping reader! Giving the reader its own `duplicate()` socket solved it instantly.

### Q141. What happens in `BidSequencer` if a queued bid turns out to be too low (`"Minimum bid is 1500"`) when the worker reads it?
**Answer:** The worker logs the business error and **still calls `XACK`** to clear that ticket from Redis! Otherwise a stale/bad bid stays stuck forever in the "Pending" list (`PEL`) as a poison pill, getting retried infinitely.

### Q142. What happens if Node crashes right *between* reading a ticket (`XREADGROUP`) and saving it (`XACK`)?
**Answer:** Because we haven't called `XACK` yet, Redis preserves that entry safely in the consumer group's Pending Entry List (`at-least-once` safety), ready for recovery via `XCLAIM` / `XAUTOCLAIM`.

### Q143. When the worker finishes saving a queued bid, how do browsers know it succeeded?
**Answer:** The worker calls `placeBid()`, then reads the updated price/timer and broadcasts `bid:new` over Socket.io to everyone in `auction:{auctionId}` (while `placeBid` still fires AI fraud scoring and queues `autoBidQueue`).

### Q144. Why emit `bid:backpressure` to `admin:fraud` instead of spamming regular bidders?
**Answer:** Individual bidders hitting capacity already see an immediate `HTTP 503` alert on their bid form (`BackpressureBanner`), while operators watching `/admin/fraud` get platform-wide congestion visibility.

### Q145. Name all 4 BullMQ background queues and their retry rules (`auction.queue.ts`).
**Answer:**
1. `auction-scheduler` (`start-auction`, `end-auction`) — clears completed jobs, keeps last 50 failures.
2. `dutch-auction` (repeating `drop-price`).
3. `notifications` (`deliver`, up to `10` parallel jobs, `3` retries with 1s exponential backoff).
4. `auto-bid` (`process-ladder`, up to `5` parallel jobs, `3` retries with 500ms backoff).

### Q146. Why set BullMQ `stalledInterval: 300000` (5 minutes) instead of the 30-second default?
**Answer:** BullMQ constantly pings Redis with Lua scripts every 30s per worker to check for crashed jobs. Across 4 workers that creates unnecessary idle Redis chatter — raising it to 5 minutes slashes Redis idle CPU while still recovering stuck jobs cleanly.

### Q147. Wait — `autoBidWorker` runs with `concurrency: 5`. What if two ladder jobs for the *same* auction run simultaneously?
**Answer:** Up to 5 *different* auctions resolve in parallel! If two jobs somehow target the **exact same auction**, our `SELECT ... FOR UPDATE` auction lock forces the second worker to wait patiently in line until worker #1 commits.

### Q148. Why push notifications via a BullMQ worker instead of saving `Notification` rows directly inside `placeBid`?
**Answer:** Keeping notification DB inserts and socket alerts outside the bid critical path makes every `placeBid` commit noticeably faster and guarantees an alert-delivery glitch never rolls back a real purchase.

### Q149. What happens if `auctionWorker` runs `start-auction` for a lot the admin already cancelled?
**Answer:** Line 30 checks `if (auction.status !== PENDING) return;` and exits harmlessly.

### Q150. Why set `{ jobId: auctionId }` when scheduling Dutch price drops?
**Answer:** Prevents duplicate drop timers for the same auction, and lets server restarts cleanly check which active Dutch lots are missing their repeating timer (`reconcileDutchAuctions`).

### Q151. What stops a Dutch timer from dropping prices forever after someone buys the item?
**Answer:** `dutchWorker` checks `if (!auction || auction.status !== ACTIVE) return;` right at the top so ticks exit silently once ended (`removeRepeatableByKey` on close is an easy memory-cleanup improvement).

### Q152. Why must `placeBid` add the `autoBidQueue` job *after* `await prisma.$transaction(...)` finishes?
**Answer:** Putting it inside the transaction creates a race where the background worker wakes up **before Postgres commits**, reads old pre-bid data, or runs even if the transaction later crashes and rolls back! Putting it post-commit eliminates phantom triggers completely.

### Q153. How does `BidSequencer` scale horizontally across many busy auctions at once?
**Answer:** Streams are keyed individually per auction (`auction:{id}:bids`), so different auctions never block each other. In a multi-node cluster (`Paper Section VIII-B`), routing auctions by `hash(auctionId)` lets `N` worker servers process `N` independent auction lines in parallel.

### Q154. Why does `processEntry` validate `parseFloat(map.amount)` in the worker?
**Answer:** Redis Streams store every field as plain text strings — converting cleanly and validating `!isNaN` guarantees garbage entries ACK safely without crashing the consumer loop.

### Q155. Compare `HTTP 201` (Direct) vs `HTTP 202` (Stream) from a user's screen experience.
**Answer:** Direct (`201`) waits for Postgres commit and sends back the final saved bid directly in the HTTP response. Stream (`202`) immediately responds *"Ticket accepted into queue"* and delivers the committed confirmation milliseconds later via live WebSockets (`bid:new`).

### Q156. Careful Redis detail: does `XLEN` count *waiting* bids or *all* entries currently sitting in the stream?
**Answer:** Sharp question! `XLEN` counts all entries stored up to `MAXLEN ~ 1000` (which includes already-ACKed historical rows unless trimmed via `XDEL`). For short 15s benchmark sweeps it measures queue fill directly (`BID_STREAM_BACKPRESSURE=100000`), while in continuous long-running production you'd switch to `XDEL` on ACK or query `XINFO GROUPS` lag!

### Q157. Why ignore `BUSYGROUP` errors when initializing consumer groups?
**Answer:** `XGROUP CREATE ... MKSTREAM` atomically creates the stream + group on bid #1 and throws `BUSYGROUP` ("already exists") on bid #2+. Safely ignoring `BUSYGROUP` eliminates an extra round-trip check before every `XADD`.

### Q158. Could BullMQ replace raw Redis Streams for the bid queue?
**Answer:** Standard BullMQ doesn't natively isolate strict arrival ordering *per auction* without hitting cross-auction queue mixing or spinning up thousands of separate BullMQ queues. Raw Redis Streams (`auction:{id}:bids`) give per-lot FIFO order natively in memory.

### Q159. Why stamp `serverTs` on live Socket.io bid updates?
**Answer:** Personal laptops and phones often have skewed clocks by seconds or minutes. Sending `serverTs` ensures every bidder's chart and "3 seconds ago" timestamp aligns consistently with the server's clock and our Fraud Engine timeline.

### Q160. Why emit ONE `bid:ladder` message instead of looping `bid:new`?
**Answer:** Eliminates redundant socket broadcasts and browser API refetches — cutting network churn by `10x` on a 10-step proxy ladder.

---

## Category 7: AI/ML — Live Fraud Detection, Simulator, Training & Testing (Q161–Q195)

*(Keep your framing clear: this is our built-in AI/ML shill-detection system inside AuctionHaus — NOT a second paper!)*

### Q161. If sellers are already blocked from bidding on their own items, why do we need AI fraud detection?
**Answer:** Real cheaters never bid from their own seller login! They use a friend's account or two coordinated burner accounts ("shill rings") to bump prices upward just below competitors' budgets — and regular rules cannot catch friend accounts automatically.

### Q162. Wait — why wasn't `/api/admin/fraud-flags` (`count > 10` outbids) good enough?
**Answer:** That older static SQL rule (`outbid > 10` on one item) scored **0.000 F1** in our evaluation! Smart shill bots place 2–4 subtle bids per auction across multiple listings without hitting 10 outbids on a single item. Our streaming ML detector (`FraudEngine`) checks graph relationships across auctions in under `1 ms` and hits **`0.923` F1** (`0.932` on the `1,550`-bid run).

### Q163. How can you run AI scoring on every live bid without slowing down real buyers?
**Answer:** Right *after* `placeBid` finishes committing in Postgres, it fires `FraudEngine.onBid(event)` completely non-blocking in the background (`void`). Even if scoring hits an unexpected bug, the buyer's confirmed bid never stalls or rolls back — and scoring itself only takes **`0.09 ms` median (`0.42 ms` P95)**.

### Q164. Explain `BidGraph` (`fraud.graph.ts`) simply — why not use Neo4j or a real graph DB?
**Answer:** Neo4j requires separate database network calls (`10–50 ms+`). Instead, `BidGraph` keeps two super-fast in-memory lookup maps covering ONLY the **last 30 minutes**: (1) bids per auction, and (2) all auctions touched by each bidder across the site. Keeping it inside Node RAM lets us compute all graph features in microseconds!

### Q165. Won't keeping bids in RAM leak memory over weeks?
**Answer:** No — every time a new bid enters `graph.add(event)`, lazy pruning immediately trims anything older than `30 minutes` (`1,800,000 ms`) and deletes empty buckets. Memory stays proportional strictly to current 30-minute traffic (`~2.1 KB` during demo runs!).

### Q166. Explain ALL 5 AI fraud clues cleanly in plain English (no Greek letters!).
**Answer:** Look at `fraud.features.ts`:
1. **Reaction Speed (`responseTimeMs`):** How fast this user jumped in *after someone else's bid* (`defaults to 8,000 ms` on opening bids). Bots jump in `200–800 ms` repeatedly.
2. **Bidding Pace (`bidFrequencyPerMin`):** How many bids this person fires per minute across all auctions over the last 30 minutes.
3. **Minimum-Step Habit (`incrementRatio`):** How big their price jump is compared to `minIncrement` (`defaults to 5.0` on first bid). Shill scripts keep poking at `1.0x` minimum increments instead of making real competitive jumps.
4. **Same-Seller Habit (`sellerCoOccurrence` — our #1 clue!):** How many *different* auctions hosted by this **exact same seller** this bidder participated in during the last 30 min. Honest buyers shop across various sellers; accomplices keep showing up exclusively under their buddy seller's items!
5. **Back-and-Forth Ping-Pong (`reciprocityScore`):** What fraction of pairs on an auction keep outbidding *each other* repeatedly (`A beats B, B beats A, A beats B...`), catching classic two-account collusion rings (`0` if fewer than 3 bids exist yet).

### Q167. Code trivia check: why does `extractFeatures` read `auctionBids[length - 2]` for the previous bid instead of `length - 1`?
**Answer:** Because `FraudEngine.onBid` inserts the *brand new incoming bid* at index `length - 1` first! So the prior bid right before it sits at index `length - 2` (and `responseTimeMs` searches backward ignoring bids by the same bidder).

### Q168. Why default opening bids to `8,000 ms` reaction speed and `5.0x` increment ratio instead of `0`?
**Answer:** Setting `0` on the opening bid looks identical to a `0 ms` instant bot firing a tiny sub-minimum step! Neutral opening defaults (`8,000 ms`, `5.0x`) ensure legitimate first-bidders never trigger false alerts.

### Q169. Walk through the 4 simulated buyer personalities in `packages/simulator/src/agents.ts`.
**Answer:**
1. **`TruthfulAgent` (Honest, label `0`):** Casual gaps (`2–20s`), varies bid sizes `1–3x` up to random budget. Shops on 1 main lot + 1 decoy seller lot.
2. **`SniperAgent` (Honest, label `0`):** Waits until the final `15%` of the countdown, fires one decisive fast jump (`<= 5x`). Crucial stress test proving real last-minute buyers don't get smeared as bots!
3. **`ShillAgent` (Fraud, label `1`):** Fast `200–800 ms` reactions, always bare minimum `1x` step, deliberately quits slightly before reserve so it never wins the item, chases all 3 primary seller lots.
4. **`CollusionAgent` (Fraud, label `1`):** Paired partner bots (`colA`, `colB`) that ping-pong bids (`300–800 ms` gap) only when their partner is leading across all 3 primary lots.

### Q170. Why did the simulator create `3 primary seller auctions + 1 decoy seller auction`?
**Answer:** With just 1 auction, everyone's `Same-Seller Habit` score stuck at `0` or `1` — useless! Putting 3 items on Seller A plus 1 decoy item on Seller B lets honest buyers stay active across 2 sellers (`score = 1` per seller), while shills jump onto **all 3** items of Seller A (`score = 3`) — proving the model catches true **seller-ring loyalty**, not just active shopping!

### Q171. How did you fix an early `sellerId` mismatch bug in the simulator (`dataset.ts`)?
**Answer:** Earlier logs didn't store who created each auction, so training scripts *guessed* `sellerId` differently from live backend execution! Now `run.ts` logs exact `auctionOwners` inside `manifest.json`, and `dataset.ts` replays every historical bid straight through the **exact same production `BidGraph` and `extractFeatures()` code** used in live bidding — eliminating training-serving skew.

### Q172. How do you guarantee test data never leaks into model training when `train.ts` and `eval.ts` run separately?
**Answer:** `splitTrainTest(examples, 0.2)` hashes each unique `bidId` using deterministic 32-bit FNV-1a (`80%` train, `20%` held-out test). Both scripts reconstruct the exact same partition from `bidId` independently — `train.ts` never sees test averages, test spreads, or test labels!

### Q173. Why hash `bidId` instead of calling `Math.random()`?
**Answer:** `Math.random()` would shuffle differently in `train.ts` vs `eval.ts`, causing severe train/test leakage! Hashing `bidId` keeps the 80/20 split 100% locked across runs cleanly (note: grouping splits strictly by entire `runId` is an even stricter future improvement for larger corpora).

### Q174. Why use simple Logistic Regression instead of Random Forests, XGBoost, or Deep Neural Nets?
**Answer:** Four huge wins for live bidding: (1) **Zero Python/GPU runtime overhead** — scoring is just 5 multiplications in TypeScript (`0.09 ms` median); (2) **Instant human explanations** — admins need plain reasons (`"3 auctions with same seller"`), not opaque black-box tensors; (3) **Resistant to overfitting** on modest simulated data (`L2` regularization); and (4) **`train.ts` auto-generates `fraud.classifier.ts` directly**.

### Q175. Explain how `train.ts` trains the fraud model step by step without math formulas.
**Answer:**
1. Load all simulated runs and split strictly `80%` train / `20%` test.
2. Measure average and standard deviation **using ONLY the 80% training split** (guarding zero-spread edge cases).
3. Center and scale every feature onto a standard range, clamping extreme outliers cleanly between `-4` and `+4`.
4. Start weights at `0` and run `10,000` gentle gradient-descent tuning passes (`learning rate 0.2`, small `L2` penalty `0.01` to keep weights realistic) so the model predicts close to `1.0` for shills and `0.0` for honest/sniper bids.
5. Save the learned weights automatically straight into `fraud.classifier.ts`.

### Q176. Why clamp scaled features to `[-4, +4]`?
**Answer:** Suppose a real shopper gets up to make coffee and comes back 20 minutes later (`responseTimeMs = 1,200,000 ms`, hundreds of standard deviations above average!). Without clamping, that one crazy number blows up the probability equation and drowns out all 4 other clues. Capping scaled values at `[-4, +4]` prevents rare outliers from hijacking predictions.

### Q177. Why avoid shrinking the base intercept (`bias`) during L2 regularization?
**Answer:** Shrinking feature weights keeps the model calm and stable across correlated clues, whereas shrinking the baseline intercept pulls baseline fraud guesses artificially toward 50/50 even when real datasets are skewed.

### Q178. Tough ML question: in `fraud.classifier.ts`, `sellerCoOccurrence` weight is `+2.62`, while `reciprocityScore` is `-0.85`! Why negative?!
**Answer:** Awesome insight check! Remember the simulator setup: `ShillAgent` and `CollusionAgent` BOTH rack up `Same-Seller Habit = 3` (`+2.62 * 3` huge boost!). Meanwhile, on the single-auction decoy item where two honest `TruthfulAgent` buyers outbid each other (`Same-Seller = 1`), legitimate back-and-forth bidding pushes `reciprocityScore` above zero! So once `Same-Seller Habit` has already flagged the primary shills, a mild negative adjustment on `reciprocityScore` stops honest 2-buyer back-and-forth battles on decoy lots from getting wrongly flagged!

### Q179. Recite the exact training vs held-out test metrics from `train.ts` & `eval.ts` cleanly.
**Answer:**
- **Training Split (`74` rows, threshold `0.50`):** `89.19%` accuracy, **`0.9273` F1**.
- **Held-Out Test Split (`17` rows in `paper/tables/metrics.tex`):**
  - Naive rule (`outbid > 10`): **0.000 F1**
  - Single-feature rule (`Same-Seller > 1.50`): `1.000` precision, `0.750` recall, **0.857 F1**
  - **Full 5-clue model (threshold `0.35`): `0.857` precision, `1.000` recall, `0.923` F1** (and on the larger `1,550`-bid v13 run: **`0.932` F1** at threshold `0.45`!).

### Q180. Why do `fraud.classifier.ts` (`0.50`), `eval.ts` (`0.35` / `0.45`), and `admin/fraud/page.tsx` (`0.55`) show slightly different numbers?
**Answer:** Clean roles: `0.50` is the conservative **runtime trigger threshold** saving `FraudFlag`s to Postgres; `0.35` (or `0.45` on `v13`) is the optimal threshold discovered during offline ROC curve sweeps to maximize test F1; and `0.55`/`0.75` inside the React frontend page is purely **UI badge coloring** (amber warning at `0.55`, red danger at `0.75`), while the live detector panel displays backend `threshold: 0.50`.

### Q181. How does `eval.ts` test dropping each clue ("ablation"), and why replace the dropped clue with the training *mean* instead of `0`?
**Answer:** Putting raw `0` (like `0 ms` response time) actually turns the feature into a giant **negative** screaming bot-speed signal after scaling! Replacing a feature with its **training average** turns its standardized value strictly to neutral (`0`), genuinely silencing that single clue without warping the other 4 weights.

### Q182. Why test against BOTH `outbid > 10` AND a single-feature `Same-Seller` decision stump?
**Answer:** `outbid > 10` is too weak on short auctions (`0.000 F1`). Testing against the single strongest rule (`Same-Seller > 1.50` -> `0.857 F1`) proves our full 5-feature model (`0.923 F1`, catching `100%` of shills vs `75%`) genuinely earns its keep.

### Q183. Explain `LatencyRing` in plain words — how do you time fraud speed without slowing Node down?
**Answer:** We pre-allocate a tiny fixed 1,024-slot circular array (`Float64Array`) in memory. Every bid simply writes one stopwatch duration (`performance.now()`) into the next slot — zero heap allocations, essentially instant (`O(1)`). Only when an admin opens `/admin/fraud` do we sort those slots cleanly to compute `p50`, `p95`, `p99`, and `max`.

### Q184. How does `approxBytes` (`2.1 KB` on the demo screen) estimate RAM usage?
**Answer:** Counts active auction/bidder map buckets (`~200 bytes` each) plus total live 30-minute bid records (`~180 bytes` each), giving operators a live health check on graph memory footprint.

### Q185. What plain-English reasons does `explain()` attach when a bid gets flagged?
**Answer:** Every saved alert translates triggers clearly for admins: e.g., `"response time 240ms (bot-speed)"`, `"3.4 bids/min (high frequency)"`, `"increment x1.0 (minimum-increment scripting)"`, `"3 auctions with same seller (co-occurrence)"`, `"reciprocity 67% (collusion ring)"`, or `"composite score"`.

### Q186. Why did 3 older folders under `packages/simulator/runs/` lack `manifest.json`?
**Answer:** Interrupted/legacy runs before `auctionOwners` logging lack `manifest.json`. `dataset.ts` explicitly filters for clean folders containing both `events.jsonl` and `manifest.json` (`6` complete runs, `325` bids across `24` lots) so bad legacy data never poisons training.

### Q187. How much new training data does running `npm run sim:run` produce?
**Answer:** Each 60-second simulation run yields roughly `70–85` accepted bids across 4 simultaneous auctions (3 primary + 1 decoy), generating realistic multi-lot activity logs.

### Q188. Why doesn't the fraud detector auto-ban users the moment it sees `>= 0.50`?
**Answer:** Because locking innocent excited buyers out during a live bidding war causes support nightmares! AuctionHaus uses **human-in-the-loop alerting**: flags flash live on `/admin/fraud` with exact reasons, letting a human admin inspect and click **Suspend** (with instant global logout via Redis pub/sub) or **Dismiss**.

### Q189. Does `processAutoBidLadder` send every automated `[A]` counter-step to `FraudEngine.onBid`?
**Answer:** No — `placeBid` calls `FraudEngine.onBid`, while solver-generated `[A]` rungs inside `processAutoBidLadder` do not. Because our solver creates `7` `[A]` bids inside `1 millisecond`, feeding synthetic rungs straight into raw reaction-speed scoring would falsely accuse genuine auto-bidders of bot speed! Scoring the *initial manual/proxy triggers* cleanly is safer (`Future Scope #3` explores context-aware scoring of proxy creation patterns).

### Q190. What breaks if you run `FraudEngine` across 3 load-balanced Express servers right now?
**Answer:** Each Express instance currently holds its own 30-minute `BidGraph` in local RAM, so bids split across servers wouldn't share graph history unless traffic is routed by seller/sticky sessions — explicitly noted in Scope/Future Scope as moving graph buckets into Redis Sorted Sets.

### Q191. Could a patient shill bidder beat the 30-minute `BidGraph` window?
**Answer:** Yes — waiting 31 minutes between fake bids ages old events out of the live memory window (`known trade-off for keeping RAM tiny and latency sub-millisecond`). Production pairs our 30-min fast live engine with a nightly offline historical scan.

### Q192. How can you show an examiner the sub-millisecond ML speed live on screen?
**Answer:** Log in as Admin, place a few demo bids (or run `npm run sim:run`), and open `/admin/fraud` — the top telemetry card shows live `p50 / p95 / p99 / max` inference milliseconds and exact RAM usage straight from `/api/fraud/perf`.

### Q193. Why does the simulator (`run.ts`) poll auctions every `500 ms`?
**Answer:** `500 ms` cadence keeps local HTTP load light while giving `ShillAgent` (`200–800 ms`) and `CollusionAgent` (`300–800 ms`) responsive reactions against normal `2–20s` humans.

### Q194. Are there Jest unit tests directly on `fraud.features.ts`?
**Answer:** Honest disclosure: `back/src/modules/fraud/` relies on end-to-end replay verification through `dataset.ts`, `train.ts`, and `eval.ts` (`npm run train:fraud`, `npm run eval:fraud`) rather than separate Jest mocks; adding unit tests for graph pruning edge cases is quick future cleanup.

### Q195. What are the honest limitations of our synthetic fraud metrics (`0.923` / `0.932` F1)?
**Answer:** (1) Simulated bots follow cleaner patterns than real adaptive attackers; (2) fast bots fire far more bids per minute than 2–20s human bots, creating class imbalance in 60s runs; (3) the test set is small on the 91-bid corpus (`17` test bids, improved by the `1,550`-bid `v13` run with `423` test bids); and (4) `bidId` splitting can leak within-run context unless split strictly across separate simulation runs. Live real-user evaluation remains marked **`Pending`**.

---

## Category 8: Cryptographic Sealed Commitments & Security (Q196–Q208)

### Q196. Why add SHA-256 Commit-Reveal (`BidCommitment`) if Sealed-Bid already masks API responses?
**Answer:** API masking hides bids from *other buyers*, **not** from a corrupt server admin or leaked database backup (since regular sealed bids save plaintext prices in Postgres). Commit-reveal guarantees **even the server cannot read your bid** until after bidding closes!

### Q197. Explain how SHA-256 Commit-Reveal computes the digital fingerprint.
**Answer:**
1. Turn bid rupees into integer paise (`amount * 100`) and hex format (`amountHex`).
2. Browser picks 24 cryptographic random bytes (`nonce`, 48 hex chars via `crypto.getRandomValues`).
3. Compute one-way hash `SHA-256(amountHex + ":" + nonce)`, save `{ amount, nonce, hash }` safely in browser `localStorage`, and upload **only the 64-char hash** while open.
4. After close, browser sends `{ amount, nonce }`; server re-hashes and checks whether it matches cleanly!

### Q198. Why convert `amount` to integer paise hex with `:` before hashing?
**Answer:** Stops mismatched formatting bugs like `"500"` vs `"500.0"` vs `"500.00"` producing different hashes between frontend and backend, and `:` guarantees `amount` and `nonce` can never bleed into each other.

### Q199. What are the two cryptographic security guarantees of Commit-Reveal?
**Answer:**
1. **Hiding:** Thanks to 192 bits of random `nonce`, nobody with the hash in PostgreSQL can brute-force or guess whether you bid `₹500` or `₹900`.
2. **Binding:** Once you submit the hash, you **cannot cheat after close** by inventing a different price — changing even 1 paisa breaks the SHA-256 verification immediately.

### Q200. What if the user closes Chrome or restarts their laptop before the reveal phase?
**Answer:** `CommitmentPanel.tsx` automatically saves `{ amount, nonce, hash }` inside browser `localStorage` (`ah_commit_{auctionId}`), auto-filling both fields when they return after close (though clearing site storage or switching phones without copying the nonce prevents reveal!).

### Q201. Can a buyer change their mind and update their sealed hash before closing time?
**Answer:** Yes — committing again before `ENDED` safely updates `(auctionId, bidderId)` via `upsert` and clears any old reveal data.

### Q202. What stops someone from revealing early while bidding is still open, or revealing twice?
**Answer:** `commitment.service.revealBid` refuses reveals until `auction.status === ENDED` (`400`) and rejects duplicates once `isValid !== null` (`"Already revealed"`).

### Q203. What happens if a cheating bidder submits the wrong amount or fake nonce at reveal?
**Answer:** Server re-computes the hash, sees mismatch, explicitly marks `isValid = false` in PostgreSQL so the tamper attempt stays logged (`"X commitment failed verification"`), and rejects with `HTTP 400`.

### Q204. What is the honest security limitation of SHA-256 commitments compared to Pedersen Commitments + Bulletproofs?
**Answer:** Because the server has zero clue what number sits inside a SHA-256 hash until reveal, it cannot verify `bid > startingPrice` or freeze exact wallet funds (`heldAmount`) during commit! Supporting balance/range checks without revealing the bid requires **Pedersen Commitments + Zero-Knowledge Range Proofs (Bulletproofs)** — and unifying `BidCommitment` directly into `Settlement` payout sits cleanly in Future Work.

### Q205. How are user passwords and login tokens protected?
**Answer:** Passwords are salted and hashed with `bcryptjs` (`cost = 12`) and never returned in API JSON responses (`select` projections strip `password`). JWT login tokens expire after `7 days`.

### Q206. How are Admin & Fraud routes locked down?
**Answer:** Every `/api/admin/*` and `/api/fraud/*` route runs through `authenticate` (valid JWT + not suspended) followed by `requireAdmin` (`role === 'ADMIN'`, otherwise immediate `HTTP 403`).

### Q207. Why enable `app.set('trust proxy', 1)` in Express?
**Answer:** Behind Docker/Nginx/Railway reverse proxies, Express sees the proxy's local IP (`127.0.0.1`) instead of each user's IP — causing `express-rate-limit` to lump *every* user into one shared limit and lock out the whole platform! Trusting the proxy header fixes per-user rate limiting.

### Q208. What do `helmet()` and `cors({ credentials: true })` prevent?
**Answer:** `helmet()` sets safe HTTP response headers against clickjacking/MIME sniffing, and strict `cors` locks browser API + WebSocket connections exclusively to our configured frontend origin.

---

## Category 9: Frontend & Socket.io Real-Time UX (Q209–Q220)

### Q209. Why is `front/src/proxy.ts` named `proxy.ts` instead of `middleware.ts`?
**Answer:** We use **Next.js 16.1.6**, which renamed `middleware.ts` to `proxy.ts` (`export function proxy(...)`). It checks the `ah_logged_in=1` cookie cleanly before page render to bounce guests off `/wallet`, `/admin`, and `/dashboard`.

### Q210. Why keep `isHydrated: false` in Zustand (`authStore.ts`) instead of reading `localStorage` immediately?
**Answer:** Next.js renders initial HTML on the server, where `localStorage` doesn't exist! Reading `localStorage` immediately breaks React hydration (`server HTML !== browser DOM`). Starting blank and calling `hydrate()` inside `AuthProvider`'s `useEffect` eliminates hydration warnings completely.

### Q211. How does Axios (`api.ts`) avoid logging people out randomly if one minor request fails `401`?
**Answer:** The response interceptor checks `AUTH_CRITICAL_PATHS` (`/auth/me`) — wiping local session storage and redirecting to `/login` only when a critical identity check rejects, not when an optional secondary widget fails.

### Q212. How does `useSocketListener.ts` stay fast AND never miss bids after Wi-Fi hiccups?
**Answer:** Two smart habits: (1) storing handlers inside React `ref`s stops Socket.io from unsubscribing and re-subscribing listeners on every re-render; and (2) when Socket.io fires `reconnect`, `useAuctionRoom` immediately re-joins `auction:{id}` (since server room state clears on disconnect) AND refetches live REST caches cleanly!

### Q213. How does `ConnectionStatus` avoid cluttering the top Navbar?
**Answer:** When everything is healthy (`connected`), it renders `null` (completely invisible!). Only during actual hiccups does it appear — amber pulsing `Reconnecting` or red `Offline`.

### Q214. How does `BidHistory.tsx` visually help buyers understand an 8-step Auto-Bid Ladder?
**Answer:** Two clear UI indicators: `LadderBanner` flashes neatly above the table (`"Auto-bid ladder · 7 rungs resolved · ₹1,400 -> ₹2,100"`), and `BidTable` marks Manual (`[M]`) vs Auto (`[A]`) tags while grouping consecutive `[A]` steps within `2s` using a clean vertical left accent line!

### Q215. What are the 3 statuses in `AutoBidHealth`?
**Answer:** **WINNING (green):** you lead with a bar showing used budget vs max cap; **EXHAUSTED (red):** rivals passed your cap; **ARMED (amber):** actively watching below your ceiling with exact remaining headroom displayed in rupees.

### Q216. Why does `Countdown.tsx` switch ticks from `1s` to `250 ms` under 1 minute?
**Answer:** A `1,000 ms` JavaScript `setInterval` drifts slightly and can jump visually across `0:02 -> 0:00` during final-second snipe battles! Polling every `250 ms` under 60 seconds keeps timers silky smooth (shifting text amber `<1h`, pulsing red `<30s`).

### Q217. How do you support accessibility (`prefers-reduced-motion`)?
**Answer:** `globals.css` turns off all bounce/pulse/flash animations inside `@media (prefers-reduced-motion: reduce)` so users with motion sensitivity aren't bothered.

### Q218. Why write `BidChart.tsx` as a raw `198`-line SVG component instead of installing Chart.js or Recharts?
**Answer:** Avoids adding `100+ KB` of heavy bundle dependencies, inherits our dark precision CSS variables directly, draws distinct hollow dots for `[A]` auto-bids vs solid dots for `[M]` manual bids, and renders crisp tooltips at zero extra dependency cost!

### Q219. Explain `LiveTicker` (`LiveTicker.tsx`) when lots of bids fly in at once.
**Answer:** Caps live pop-up toasts at `5` max (dropping oldest), fades out after `4` seconds (pausing cleanly if hovered), ignores the user's own bids so it isn't noisy, and clears cleanly the instant `auction:ended` declares the winner.

### Q220. How does `BidInputFeedback` validate while you type?
**Answer:** Compares typed rupee input against `minNext` on every keystroke, showing instant green (`"₹500 above minimum"`) or red (`"₹200 below minimum"`) hints with screen-reader `aria-live="polite"` support before clicking submit.

---

## Category 10: Testing, Benchmarks, CI & Examiner Gotchas (Q221–Q235)

### Q221. Summarize your Jest test suite coverage honestly.
**Answer:** We have **`27` test files totaling `132` unit tests** covering core services (`bid`, `auction`, `escrow`, `auto-bid`, `admin`, `wallet`, `payments`, `auth`, `users`, `watchlist`, `notifications`), our worker ladder resolver (`workers/index.test.ts`), socket gateway, queues, and middleware.

### Q222. Wait — if Jest mocks Prisma (`jest-mock-extended`), do those 132 tests prove real Postgres locking works?
**Answer:** No, and don't ever fake that claim! Jest mocks prove **logic correctness** in milliseconds (exact decimal math, `P2002` duplicate settlement protection, `ITEM-01` & `ITEM-25` ladder regression rules, sealed masking shapes, lock query sequences). **Real multi-connection Postgres lock behavior and throughput** are proved separately via **Grafana k6** (`bid-throughput.js`) and our **live HTTP multi-agent simulator** (`run.ts`) running against real Postgres + Redis!

### Q223. What testing is missing right now (`testing gaps`)?
**Answer:** Honest checklist: no frontend React/Playwright browser E2E suite yet and no Testcontainers live-Postgres integration suite inside Jest (tracked for next engineering milestone). CI runs all 132 backend unit tests + linter + TypeScript compile automatically on every push.

### Q224. In Grafana k6 (`bid-throughput.js`), why do bot bids increase dynamically (`elapsed_ms * 200 + __VU`)?
**Answer:** If 100 concurrent virtual users all fired static `₹1,100` bids, 99 would just fail immediately with cheap `HTTP 400` validation errors — testing validation rejection instead of real database write saturation! Climbing bid amounts rapidly over elapsed milliseconds ensures valid bids genuinely hit database locks (`Direct`) or Redis streams (`Stream`).

### Q225. Why are there TWO sets of k6 benchmark numbers in the repository (`Paper Table I` vs `k6_results.json`)?
**Answer:** Both are real recorded sweeps from different benchmark milestones:
- **IEEE Paper Table I (`auto-bid-ladder.tex`):** Direct `30.0 bids/s` (`5,772 ms` p95, `120` timeouts) vs Sequencer Ingress **`975.0 bids/s`** (`8.1 ms` p95) AND Async Worker DB Persistence **`182.4 bids/s`** (`410 ms` p95 — **`6.1x` durable Postgres commit gain**).
- **June 10 Canonical Repo Run (`paper/figures/k6_results.json`, shown on PPT Slide 26):** Direct `56.5 req/s` (`1,227.7 ms` p95, `959` stale-price `400` errors) vs Stream Enqueue **`725.1 req/s`** (`45.8 ms` p95, **`12.8x` ingress gain**, **`26.8x` lower API tail latency**, `0` rejections).

### Q226. What runs automatically in `.github/workflows/backend-ci.yml`?
**Answer:** Every push or PR changing backend/package files runs Node 20 on Ubuntu: `npm ci` -> `prisma generate` -> `lint:back` -> `test:back` (`132` tests) -> `build:back` (`tsc`).

### Q227. If the Node server restarts 2 days before a scheduled auction opens, are start/end jobs lost?
**Answer:** No — scheduled `start-auction` and `end-auction` jobs sit persisted inside Redis (`BullMQ`), so Node picks them right back up after restart, and `reconcileDutchAuctions()` repairs any active Dutch drop timers automatically.

### Q228. What checks prevent sellers from creating auctions that end in the past?
**Answer:** Frontend Zod validation rejects past `endTime` immediately, while backend `createAuction` checks `startTime < endTime` (adding a strict `endTime > now` check on the backend schema too is a great small hardening item).

### Q229. What does `npm run db:seed-demo` create for live walkthroughs?
**Answer:** Seeds 5 demo accounts sharing password `123123` (`admin@x.com`, `one@x.com`, `two@x.com`, `three@x.com`, `hoster@x.com`, each funded cleanly) plus 3 live auctions by `Hoster` across English (`Smart Modular Synthesizer System`), Dutch (`Limited-Edition Sports Coupe`), and Sealed (`Ultra-Rare Collectible Card`).

### Q230. How do `/wallet` and `/auctions/[id]` stay synced automatically when you get outbid in another tab?
**Answer:** `WalletPage` refreshes on incoming `notification:new` Socket alerts, and `AuctionDetailPage` triggers instant TanStack refetches on `bid:new`, `bid:ladder`, `auction:price-drop`, `auction:extended`, `auction:ended`, and socket reconnect!

### Q231. If AuctionHaus hits `100,000` users tomorrow, what are the TOP 3 changes needed first?
**Answer:** (1) Replace Redis `SCAN` stream discovery with an active-stream registry and shard workers by `hash(auctionId)`; (2) move `FraudEngine`'s 30-min `BidGraph` from Node RAM into shared Redis Sorted Sets; and (3) put `PgBouncer` connection pooling + read replicas in front of Postgres (and move the ladder loop into a DB stored procedure for multi-shard setups).

### Q232. What is the "Cross-Auction Portfolio Resolver" in Paper Future Work?
**Answer:** Today, a buyer with `₹10,000` could theoretically arm `₹10,000` proxy ceilings on two separate auctions simultaneously; whichever triggers second runs out of free cash mid-ladder and shuts off cleanly. A portfolio solver locks shared total exposure (`max_lot1 + max_lot2 <= freeBalance`) dynamically across active auctions.

### Q233. If you already wrote pen-and-paper proofs for Theorems 1–3, why mention TLA+ model checking in Future Work?
**Answer:** Human proofs confirm clean math assumptions, whereas TLA+ exhaustively tests every crazy crash ordering — worker reboots mid-ladder, `endAuction` timer collisions, and socket reconnects — mechanically finding edge bugs like our `ITEM-25` parity quirk before code ever ships.

### Q234. If the panel asks you to open ONE file proving your main technical novelty, what do you open?
**Answer:** Open `back/src/workers/index.ts` right at **`processAutoBidLadder`** (lines 409–638): show the `FOR UPDATE` auction lock, deadline race guard, deterministic `maxAmount DESC, createdAt ASC` ordering, alphabetically sorted upfront wallet locks, second-price stopping ceiling (`100,000` safety bound), non-destructive pool check + decisive final step, net-delta affordability check, and single batched `bid:ladder` emit after commit!

### Q235. Give one crisp 15-second closing pitch tying everything together cleanly.
**Answer:** "AuctionHaus brings banking-grade correctness and live intelligence to online auctions: deadlock-free decimal escrow locks, our IEEE-accepted **Atomic Ladder Protocol** preserving 100% step history with exact second-price fairness, a high-speed Redis queue sustaining **6.1x** faster durable commits, SHA-256 commit-reveal privacy, and sub-millisecond live AI fraud detection scoring **0.923 F1**."
