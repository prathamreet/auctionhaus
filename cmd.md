# AuctionHaus Commands

## 1. Demo Setup & Run

```bash
docker compose up -d
```
Starts PostgreSQL 16 (port 5432) and Redis 7 (port 6379).

```bash
npm run prisma:migrate
```
Applies database migrations to PostgreSQL.

```bash
npm run db:seed-demo
```
Seeds 5 demo accounts (password: 123123) and creates 3 live auctions (English, Dutch, Sealed-Bid).

```bash
npm run dev:back
```
Starts backend API, Socket.io, and BullMQ workers on port 5000.

```bash
npm run dev:front
```
Starts Next.js frontend on port 3000 (http://localhost:3000).

---

## 2. Demo Credentials

Password for all accounts: `123123`

* `admin@x.com` - Admin dashboard and fraud monitoring (`/admin/fraud`)
* `hoster@x.com` - Seller owning the pre-seeded auctions
* `one@x.com` - Bidder 1 (wallet balance: 1,000,000)
* `two@x.com` - Bidder 2 (wallet balance: 1,000,000)
* `three@x.com` - Bidder 3 (wallet balance: 1,000,000)

---

## 3. Pre-Demo Full Check

```bash
npm run build:front; npm run build:back; npm run test; npm run lint:front; npm run lint:back;
```
Runs builds, type-checks, all 27 test suites (133 tests), and linters.

---

## 4. Database Tools & Reset

```bash
npm run prisma:studio
```
Opens browser database viewer at http://localhost:5555.

```bash
npm run db:reset-auctions
```
Clears all auctions, bids, and notifications (keeps users and wallets).

```bash
npm run prisma:generate
```
Regenerates Prisma Client TypeScript types after schema changes.

---

## 5. Research & Benchmarks

```bash
npm run sim:run
```
Runs multi-agent bidding simulator with synthetic personas (truthful, sniper, shill).

```bash
npm run train:fraud
```
Trains logistic regression fraud classifier on simulated bid features.

```bash
npm run eval:fraud
```
Evaluates classifier on test partition and generates ROC and ablation data.

```bash
npm run db:prepare-bench
```
Creates benchmark auction and test user with JWT token for k6.

```bash
npm run sim:ladder
```
Runs k6 load test measuring Direct vs Sequencer bid throughput.

---

## 6. Paper PDF Compilation

```bash
cd paper; pdflatex auto-bid-ladder; bibtex auto-bid-ladder; pdflatex auto-bid-ladder; pdflatex auto-bid-ladder; pdflatex cover-letter; cd ..
```
Compiles Atomic Ladder research paper (Paper ID 1255) and cover letter to PDF.

```bash
cd paper; pdflatex main; bibtex main; pdflatex main; pdflatex main; cd ..
```
Compiles Shill Bidding Detection paper to PDF.
