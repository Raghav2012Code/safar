# Safar

**A calm, single-file trip expense splitter with UPI settlement.**

Safar keeps group trip maths out of the group chat: log what was spent, see where everyone stands, and settle up in the fewest possible payments with one-tap UPI links.

![Safar desktop preview](assets/preview-desktop.png)

## Highlights

- **Ready on first load** — a four-person Goa weekend with eight realistic expenses, Indian rupee amounts, and Stay / Food / Transit / Activities categories.
- **Three ways to split** — equally, exact rupee amounts, or custom shares and percentages. Exact splits must add up, percentages must total 100%, and every input is validated.
- **Chronological expense feed** — every entry shows who paid and how it was split, with edit and delete (plus undo).
- **Live balances** — total paid, fair share, and net balance for every traveller.
- **Fewest-transfer settlement** — an exact backtracking search (with pruning and memoisation) finds the minimum number of payments for up to 13 unsettled balances, with a greedy fallback for very large groups.
- **UPI-first payouts** — each suggested transfer generates a real `upi://pay` deep link. Record a payment as paid, undo it at any time, or copy a WhatsApp-ready summary.
- **Traveller management** — add, edit, and remove travellers with optional UPI IDs. Missing UPI IDs are flagged clearly instead of breaking the payout flow.
- **Stays on your device** — the ledger is saved in `localStorage`. No account, backend, analytics, or network calls.
- **Built for every screen** — responsive from 320px to 1440px, keyboard friendly, reduced-motion aware, and tuned for readable contrast.

| Mobile preview |
| --- |
| <img src="assets/preview-mobile.png" alt="Safar mobile preview" width="320"> |

## Run locally

There is no build step and nothing to install.

```bash
git clone https://github.com/Raghav2012Code/safar.git
cd safar
python3 -m http.server 4173
```

Open [http://localhost:4173](http://localhost:4173). Opening `index.html` directly in a browser also works.

## UPI deep link format

Every payout points to the payee's UPI ID:

```text
upi://pay?pa=<UPI_ID>&pn=<NAME>&am=<AMOUNT>&cu=INR&tn=<NOTE>
```

Example:

```text
upi://pay?pa=aarav@okaxis&pn=Aarav%20Sharma&am=8160.00&cu=INR&tn=Settle%20up%20-%20Goa%2C%20unhurried.
```

UPI IDs are optional. If a payee has not added one, their payout is shown with a warning and a shortcut to add it.

## How settlement works

1. Each expense adds to the payer's net balance and subtracts each participant's share.
2. Recorded payouts adjust both sides immediately.
3. Safar matches creditors and debtors with the smallest number of transactions, then generates a UPI link for each remaining transfer.

Amounts are stored as integer paise throughout. Equal and proportional splits distribute leftover paise deterministically so balances always sum to zero. All currency is formatted with the Indian numbering system via `Intl.NumberFormat('en-IN')`.

## WhatsApp summary

The **Copy settlement summary** button copies a plain-text message in this shape:

```text
*Goa, unhurried.* — settle-up
4–6 Dec 2026 · 4 travellers · Pot ₹46,160

1. Kabir Mehta → Aarav Sharma: ₹8,160
   UPI: aarav@okaxis
2. Diya Patel → Aarav Sharma: ₹340
   UPI: aarav@okaxis
3. Diya Patel → Isha Nair: ₹1,820
   UPI: isha.nair@okicici

Still to settle: ₹10,320 in 3 payouts.
```

## Project structure

```text
.
├── index.html                  # Complete app: markup, styles, and vanilla JS
├── assets/
│   ├── preview-desktop.png
│   └── preview-mobile.png
├── .editorconfig
├── .gitignore
├── LICENSE
└── README.md
```

## Tech and browser support

- HTML5, CSS, and vanilla JavaScript — no frameworks, libraries, fonts, or CDN requests.
- Modern evergreen browsers (Chrome, Edge, Firefox, Safari) with support for `<dialog>`, `:has()`, and `Intl.NumberFormat('en-IN')`.

## Privacy

Everything you enter stays in your browser's local storage under `safar.trip-ledger.v1`. Clearing site data or using **Reset to sample data** replaces the ledger; nothing is uploaded.

## License

[MIT](LICENSE) © 2026 Raghav Krishna
