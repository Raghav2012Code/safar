<h1 align="center">Safar</h1>

<p align="center"><strong>A calm, single-file trip expense splitter with UPI settlement.</strong></p>

<p align="center">Log what was spent, see where everyone stands, and settle up in the fewest possible payments.</p>

<p align="center">
  <a href="https://developer.mozilla.org/en-US/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&amp;logo=html5&amp;logoColor=white" alt="HTML5"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&amp;logo=css3&amp;logoColor=white" alt="CSS3"></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Raghav2012Code/safar?style=for-the-badge&amp;color=173D34" alt="MIT License"></a>
</p>

<p align="center">
  <a href="#upi-deep-links"><img src="https://img.shields.io/badge/UPI-One--tap%20settlement-D95C3A?style=for-the-badge" alt="UPI one-tap settlement"></a>
  <a href="#project-structure"><img src="https://img.shields.io/badge/Single%20File-index.html-E5AE48?style=for-the-badge&amp;logo=html5&amp;logoColor=black" alt="Single file: index.html"></a>
  <img src="https://img.shields.io/badge/Zero-Dependencies-173D34?style=for-the-badge" alt="Zero dependencies">
  <img src="https://img.shields.io/badge/Offline-First-0C4A56?style=for-the-badge" alt="Offline first">
  <img src="https://img.shields.io/badge/Responsive-320px%20to%201440px-173D34?style=for-the-badge" alt="Responsive from 320px to 1440px">
  <a href="#contributing"><img src="https://img.shields.io/badge/PRs-Welcome-E5AE48?style=for-the-badge&amp;logo=git&amp;logoColor=black" alt="PRs welcome"></a>
</p>

<p align="center">
  <a href="https://github.com/Raghav2012Code/safar/stargazers"><img src="https://img.shields.io/github/stars/Raghav2012Code/safar?style=for-the-badge&amp;logo=github&amp;color=173D34" alt="GitHub stars"></a>
  <a href="https://github.com/Raghav2012Code/safar/network/members"><img src="https://img.shields.io/github/forks/Raghav2012Code/safar?style=for-the-badge&amp;logo=github&amp;color=173D34" alt="GitHub forks"></a>
  <a href="https://github.com/Raghav2012Code/safar/issues"><img src="https://img.shields.io/github/issues/Raghav2012Code/safar?style=for-the-badge&amp;logo=github&amp;color=D95C3A" alt="Open issues"></a>
  <a href="https://github.com/Raghav2012Code/safar/commits/main"><img src="https://img.shields.io/github/last-commit/Raghav2012Code/safar?style=for-the-badge&amp;logo=git&amp;color=173D34" alt="Last commit"></a>
  <a href="https://github.com/Raghav2012Code/safar"><img src="https://img.shields.io/github/repo-size/Raghav2012Code/safar?style=for-the-badge&amp;color=173D34" alt="Repository size"></a>
</p>

<p align="center">
  <a href="#preview">Preview</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#quick-start">Quick start</a> &nbsp;·&nbsp;
  <a href="#how-settlement-works">How it works</a> &nbsp;·&nbsp;
  <a href="#faq">FAQ</a> &nbsp;·&nbsp;
  <a href="#contributing">Contributing</a>
</p>

---

## Preview

![Safar desktop interface showing the trip pot, settlement suggestions, balances and expense feed](assets/preview-desktop.png)

<p align="center">
  <img src="assets/preview-mobile.png" alt="Safar mobile interface" width="300">
</p>

## Why Safar?

Splitting trip costs should take less time than the trip itself. Safar gives a group one shared ledger, works out the cleanest way to settle up, and turns every remaining payout into a UPI link. No sign-up, no spreadsheet, no awkward "you owe me" messages.

- **Zero setup.** Open `index.html` and a realistic Goa weekend is already loaded.
- **Zero dependencies.** No frameworks, build tools, icon packs, fonts or CDN calls.
- **Zero tracking.** Your ledger stays in your browser's local storage.
- **Made for India.** Rupee amounts use Indian digit grouping, UPI links use the standard `upi://pay` format, and the sample trip feels like home.

## Features

| | |
| --- | --- |
| **Three split methods** | Split equally, enter exact rupee amounts, or use custom shares and percentages. Every field is validated before saving. |
| **Smart validation** | Exact splits must add up to the total, percentages must total 100%, negative values are rejected, and you cannot split among zero people. |
| **Chronological expense feed** | Expenses are grouped by day with a daily total. Each entry shows the payer, category, split rule, per-person shares and amount. |
| **Edit and delete with undo** | Change any expense or remove it. Destructive actions ask for confirmation and can be undone straight from the toast. |
| **Live balances** | Every traveller gets a running total paid, fair share and net balance. Recorded payouts adjust balances immediately. |
| **Fewest-transfer settlement** | Safar reduces the group to the minimum number of payments instead of a messy web of IOUs. |
| **UPI-ready payouts** | Each transfer includes a real, clickable `upi://pay` deep link with payee name, amount, currency and note. |
| **Mark as paid, or undo** | Record a settlement to update balances, view it under recorded payouts, and undo it at any time. |
| **WhatsApp-ready summary** | Copy remaining payouts as clean, formatted text for the group chat. |
| **Traveller management** | Add or edit travellers with optional UPI IDs. Removing a traveller shows exactly what will change and can be undone. |
| **Graceful edge cases** | Clear states for no expenses, everyone settled, solo trips and missing UPI IDs. |
| **Responsive and accessible** | Built and checked from 320px to 1440px with keyboard navigation, focus rings, readable contrast and reduced-motion support. |

## Quick start

There is no build step and nothing to install.

```bash
git clone https://github.com/Raghav2012Code/safar.git
cd safar
python3 -m http.server 4173
```

Open [http://localhost:4173](http://localhost:4173) and start splitting. Opening `index.html` directly in a browser also works.

> Prefer a different port? Run `python3 -m http.server 8080` and open `http://localhost:8080`.

## How settlement works

1. Each expense adds its full amount to the payer's net balance and subtracts each participant's share.
2. Each recorded payout adds the amount back to the payer's net and reduces the payee's net.
3. Safar separates creditors from debtors and settles them in the fewest possible transfers.
4. Every remaining transfer becomes a payout card with a UPI link and a **Mark as paid** action.

A few details that keep the numbers honest:

- **Integer paise.** Every amount is stored in paise, so there is no floating-point drift.
- **Deterministic remainders.** When an amount does not divide evenly, leftover paise are distributed in a fixed order and net balances always sum to zero.
- **Exact settlement search.** For up to 13 unsettled balances, Safar uses a backtracking search with memoisation and pruning to find the true minimum number of payments. Larger groups fall back to a fastest-path greedy settle.
- **Indian number formatting.** Every amount is displayed with `Intl.NumberFormat('en-IN')`, so large values read as ₹1,25,000.
- **Resilient storage.** Saved data is validated on load; missing or malformed data falls back to the sample trip.

## UPI deep links

Every payout uses the standard UPI deep-link format:

```text
upi://pay?pa=<UPI_ID>&pn=<NAME>&am=<AMOUNT>&cu=INR&tn=<NOTE>
```

Example from the sample trip:

```text
upi://pay?pa=aarav@okaxis&pn=Aarav%20Sharma&am=8160.00&cu=INR&tn=Settle%20up%20-%20Goa%2C%20unhurried.
```

- `pa` is the payee's UPI ID.
- `pn` is the payee's name.
- `am` is the amount in rupees with two decimal places.
- `cu=INR` locks the currency to Indian rupees.
- `tn` is the note shown in the payment app.

UPI IDs are optional. If a payee has not added one, their payout shows a warning and an **Add UPI ID** shortcut, and the **Pay via UPI** button stays disabled until an ID is saved. Other payouts remain usable.

## WhatsApp summary

Click **Copy settlement summary** to copy a ready-to-paste message:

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

If everyone is settled up, the copied message says so instead. Missing UPI IDs are called out in the message so nobody gets chased for a payout link that does not exist.

## Design and accessibility

- **Palette.** Warm paper `#F3EFE5`, deep pine `#173D34`, terracotta `#D95C3A` and marigold `#E5AE48`, plus soft pastel category colours.
- **Trip pot.** The summary is one deep-pine slab: total spent and the category bar on the left, with a ledger-style column for average per person, amount still to settle and open payouts on the right.
- **Typography.** Serif display headings pair with a system sans-serif UI stack. Every prominent figure uses tabular numerals.
- **Accessibility.** Semantic landmarks and headings, labelled form controls, visible keyboard focus, native `<dialog>` focus management, a skip link, reduced-motion support and AA-level text contrast.
- **Responsive.** Fluid from 320px to 1440px with no horizontal overflow and comfortable tap targets.
- **No external requests.** Icons are inline SVG; fonts are system stacks; nothing loads from a CDN.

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

## FAQ

<details>
<summary><strong>Does Safar move my money?</strong></summary>
<br>
No. Safar never touches payments. A UPI link opens your preferred payment app with the payee, amount and note pre-filled, and you approve the payment there.
</details>

<details>
<summary><strong>Where is my data stored?</strong></summary>
<br>
Only in your browser's local storage under the key <code>safar.trip-ledger.v1</code>. Nothing is uploaded or sent anywhere.
</details>

<details>
<summary><strong>Does it work offline?</strong></summary>
<br>
Yes, after you clone the repo or download <code>index.html</code>. The app makes no network requests at runtime.
</details>

<details>
<summary><strong>Can I use it for a different trip?</strong></summary>
<br>
Absolutely. Use <strong>Edit trip</strong> to rename the trip and change its destination and dates, add or remove travellers, and edit or delete expenses. <strong>Reset to sample data</strong> brings the Goa demo back at any time.
</details>

<details>
<summary><strong>Are the sample names and UPI IDs real?</strong></summary>
<br>
No. The travellers, expenses and UPI IDs are fictional and included only to demonstrate the app.
</details>

<details>
<summary><strong>Why do balances include payouts marked as paid?</strong></summary>
<br>
Marking a payout as paid reduces the payer's debt and the payee's credit immediately, so the balances always reflect the current state of the trip. Undo the payout to restore the previous balances.
</details>

## Roadmap ideas

- [ ] Save and switch between multiple trips
- [ ] Export and import a trip as JSON or CSV
- [ ] Receipt attachments stored locally
- [ ] Installable PWA with offline caching
- [ ] Hindi interface

Have a better idea? [Open an issue](https://github.com/Raghav2012Code/safar/issues) and describe the trip problem it solves.

## Contributing

Contributions are welcome, especially small, focused ones that keep Safar dependency-free.

1. Fork the repo and create a branch: `git checkout -b feat/your-idea`
2. Make your change in `index.html` and test it locally in a browser.
3. Keep the app single-file with no external libraries.
4. Commit, push and open a pull request describing what changed and how you tested it.

If you find a bug, include your browser, steps to reproduce it and what you expected to happen.

## Privacy

Everything you enter stays in your browser. Clearing site data or clicking **Reset to sample data** replaces the ledger. There are no accounts, cookies, analytics or server-side components. Nothing is uploaded.

## Browser support

Modern evergreen browsers: Chrome, Edge, Firefox and Safari. Safar uses `<dialog>`, `:has()` and `Intl.NumberFormat('en-IN')`; older browsers may miss modal and visual refinements.

## Show your support

If Safar saves your group from one awkward money conversation, consider giving the repo a star. It helps other travellers find it.

<p align="center">
  <a href="https://github.com/Raghav2012Code/safar/stargazers"><img src="https://img.shields.io/badge/Star%20Safar-173D34?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Star Safar on GitHub"></a>
</p>

## License

[MIT](LICENSE) © 2026 Raghav Krishna
