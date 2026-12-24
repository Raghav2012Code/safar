# Safar

**A calm, single-file trip expense splitter with UPI settlement.**

Safar keeps group trip maths out of the group chat. Log what was spent, see where everyone stands, and settle up in the fewest payments possible with one-tap UPI links.

[Preview](#preview) · [Run locally](#run-locally) · [Features](#features) · [How it works](#how-it-works) · [Privacy](#privacy)

## Preview

![Safar desktop preview](assets/preview-desktop.png)

<img src="assets/preview-mobile.png" alt="Safar mobile preview" width="300">

## Run locally

There is no build step and nothing to install.

```bash
git clone https://github.com/Raghav2012Code/safar.git
cd safar
python3 -m http.server 4173
```

Open [http://localhost:4173](http://localhost:4173). Opening `index.html` directly in a browser also works.

## Features

- **Live from the first load.** A four-person Goa weekend comes preloaded with eight realistic expenses, rupee amounts, and Stay, Food, Transit and Activities categories.
- **Three ways to split.** Split equally, enter exact rupee amounts, or use custom shares and percentages. Exact splits must add up, percentages must total 100%, and negative amounts, empty fields and zero-person splits are rejected with clear inline messages.
- **Expense feed.** Expenses are grouped chronologically by day. Every entry shows who paid, how it was split, the category and the amount, with edit and delete actions.
- **Live balances.** Each traveller gets a running total paid, fair share and net balance.
- **Fewest-transfer settlement.** Safar pairs creditors and debtors with the minimum number of payments, so four people clear up in three transfers instead of six.
- **UPI-first payouts.** Each suggested transfer has a real `upi://pay` link. Mark it as paid to update balances immediately, or undo the payout later.
- **WhatsApp-ready summary.** Copy the remaining payouts as formatted text for the group chat.
- **Traveller management.** Add, edit and remove travellers with optional UPI IDs. Removing someone updates their expenses and asks for confirmation first.
- **Thoughtful empty and error states.** Missing UPI IDs, no expenses, all-settled groups and a single traveller are all handled without dead ends.
- **Stays on your device.** Everything is stored in `localStorage`. No account, backend, analytics or network requests.

## How it works

1. Each expense adds its full amount to the payer's net balance and subtracts each participant's share.
2. A recorded payout adds the amount back to the payer's net and reduces the payee's net.
3. Safar calculates who is owed money and who owes money, then settles them in the fewest transfers.

- **Exact settlement search.** For up to 13 unsettled balances, Safar uses a backtracking search with memoisation and pruning to find the true minimum number of payments. For larger groups it falls back to a fastest-path greedy settle.
- **Integer paise.** Every amount is stored in paise, so there is no floating-point drift. Equal and proportional splits distribute leftover paise in a fixed order, and balances always sum to zero.
- **Indian formatting.** Currency uses `Intl.NumberFormat('en-IN')`, so values appear as ₹1,25,000 and tabular figures keep columns easy to scan.
- **Resilient storage.** Saved data is validated on load; malformed or missing data falls back to the sample trip.

## UPI deep link format

Every payout points to the payee's UPI ID:

```text
upi://pay?pa=<UPI_ID>&pn=<NAME>&am=<AMOUNT>&cu=INR&tn=<NOTE>
```

Example from the sample trip:

```text
upi://pay?pa=aarav@okaxis&pn=Aarav%20Sharma&am=8160.00&cu=INR&tn=Settle%20up%20-%20Goa%2C%20unhurried.
```

UPI IDs are optional. If a payee has not added one, their payout is shown with a warning and a shortcut to add it; the other payouts stay usable.

## WhatsApp summary

**Copy settlement summary** copies a plain-text message in this shape:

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

If everyone is settled up, the copied message says so instead.

## Design and accessibility

- **Palette.** Warm paper (`#F3EFE5`), deep pine (`#173D34`), terracotta (`#D95C3A`) and marigold (`#E5AE48`), with soft category pastels.
- **Trip pot.** The trip summary is one deep-pine slab. Total spent and the category bar sit on the left; average per person, amount still to settle and open payouts sit in a hairline ledger column on the right.
- **Type and numbers.** Serif display headings pair with a system sans-serif UI stack. Important figures use tabular numerals.
- **Accessibility.** Semantic landmarks and headings, labelled forms, visible `:focus-visible` rings, native `<dialog>` focus management, a skip link, reduced-motion support and AA-level text contrast.
- **Responsive.** Built and checked from 320px to 1440px with no horizontal overflow and comfortable tap targets.
- **Dependencies.** HTML, CSS and vanilla JavaScript only. No frameworks, libraries, icon packs, fonts or CDN requests.

## Project structure

```text
.
├── index.html                  # Complete app: markup, styles and vanilla JS
├── assets/
│   ├── preview-desktop.png
│   └── preview-mobile.png
├── .editorconfig
├── .gitignore
├── LICENSE
└── README.md
```

## Privacy

Everything you enter stays in your browser under the local storage key `safar.trip-ledger.v1`. Clearing site data or using **Reset to sample data** replaces the ledger. Nothing is uploaded.

## Browser support

Modern evergreen browsers: Chrome, Edge, Firefox and Safari. Safar relies on `<dialog>`, `:has()` and `Intl.NumberFormat('en-IN')`; older browsers may lose modal or styling refinements.

## License

[MIT](LICENSE) © 2026 Raghav Krishna
