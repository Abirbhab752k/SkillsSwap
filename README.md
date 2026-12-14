# SkillSwap — Peer Skill Exchange & Time-Credit Platform

Built with **React + Vite + Tailwind CSS** and a centralized atomic state & ledger engine (`src/store/skillSwapStore.js`) persisted to `localStorage`.

- **Builder:** Abirbhab Basak (`2601010028`)

## Architecture & Key Guarantees

- **Centralized Atomic Store (`src/store/skillSwapStore.js`):** All mutations (`BOOK_SESSION`, `CANCEL_SESSION`, `COMPLETE_SESSION`, `RATE_SESSION`, `CREATE_OFFER`, `SWITCH_MEMBER`, `RESET_DEMO_DATA`) execute through a single pure reducer synced to `localStorage`.
- **Credit Conservation Invariant:** Every member starts with `10` credits, and `member.balance === 10 + sum(ledger entries for member)` is continuously verified in real time.
- **5 Strict Session Booking Guardrails:** Enforces self-booking prevention, unavailable/past slot blocking, insufficient credit checks, 3 active booking cap, and interval overlap detection.
- **2-Tier Cancellation & Escrow Release:** Cancelling `>= 2h` before start yields a `100%` refund; `< 2h` yields a `50%` rounded-down refund (`Math.floor(creditsPaid * 0.5)`). Mentors earn credits only when marking a session `Completed` at or after `startTime`.

## Scripts

```bash
npm install
npm run dev
npm test
npm run build
```
# SkillsSwap
