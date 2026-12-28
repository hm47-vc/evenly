# Evenly — Tip & Bill Splitter

**Split the bill, not the vibe.** A friendly tip and bill splitter that shows everyone what they owe — down to the last cent.

One self-contained HTML file. No build step, no dependencies, no backend, and no data leaves the browser.

**Live demo:** https://hm47-vc.github.io/evenly/

![Evenly — tip and bill splitter preview](assets/preview.png)

## Highlights

- **Live results** — enter the bill, tip, and number of people; the receipt updates as you type.
- **Tip presets or your own number** — 10%, 15%, 18%, 20%, 25%, or any percentage from 0% to 100%.
- **Leftover cents handled fairly** — when the total does not divide evenly, the first few people pay one cent more so the shares always add up to the total.
- **Plain-English explanation** — the "How it works" section walks through the three math steps with your current numbers.
- **Forgiving input** — accepts `$`, commas, and extra decimals; invalid entries get a clear inline message instead of a wrong answer.
- **Works offline** — fonts (Fraunces and Manrope) are embedded directly in the file, so it renders the same with or without internet.
- **Responsive and accessible** — single-column phone layout with a sticky result bar, keyboard-friendly controls, a screen-reader summary, reduced-motion support, and WCAG AA contrast.

## Use it

Open `index.html` in any modern browser, or double-click it from your file manager. That's it.

It is also published with GitHub Pages at **https://hm47-vc.github.io/evenly/**. To host it elsewhere, drop `index.html` on any static host (Netlify, Cloudflare Pages, S3, and so on).

Try the defaults: `$86.40` bill, `20%` tip, `4` people → `$17.28` tip, `$103.68` total, `$25.92` each.

## How the math works

1. **Tip** = bill × (tip percentage ÷ 100)
2. **Total** = bill + tip
3. **Each person pays** = total ÷ people

Using the defaults:

```text
$86.40 × 0.20 = $17.28   (tip)
$86.40 + $17.28 = $103.68   (total)
$103.68 ÷ 4 = $25.92   (each)
```

All arithmetic is done in whole cents, so the receipt always adds up to the penny.

### What about leftover cents?

Sometimes the total does not divide evenly. For example, `$10.00` split three ways is `$3.33` each, which only adds up to `$9.99`. Evenly gives the first people one extra cent so the shares cover the whole total: two people pay `$3.33` and one person pays `$3.34`. Nobody overpays by more than a penny.

In general, with a total of `T` cents and `P` people:

- `T ÷ P` gives the base share in whole cents (rounded down).
- The remainder `T mod P` people each pay one cent more.

## Input rules

| Field | Accepts | Limit |
| --- | --- | --- |
| Bill total | Dollars and cents; `$`, commas, and spaces are fine; extra decimals round to the nearest cent | `$0.01` – `$1,000,000` |
| Tip | Any percentage, including decimals | `0%` – `100%` |
| People | Whole numbers | `1` – `100` |

A bill of `$0.00` or an empty field is not treated as an error — the receipt shows `$0.00` with a hint about what to enter next.

Invalid entries (letters, negative bills, zero people, more than `$1,000,000`, more than `100` people, and so on) highlight the field, explain the problem under it, and show a dash on the receipt instead of calculating a wrong answer. The receipt starts calculating again as soon as the field is fixed.

## Tech

- **One `index.html`** with inline CSS, JavaScript, and fonts — no frameworks, no build step, no network requests.
- **Fonts:** [Fraunces](https://fonts.google.com/specimen/Fraunces) and [Manrope](https://fonts.google.com/specimen/Manrope), embedded as WOFF2 (SIL Open Font License 1.1).
- **Money math** in integer cents; layout tested in Microsoft Edge (Chromium) from 320 px phones to 1440 px desktops.

## Project structure

```text
evenly/
├── index.html          # the whole app: markup, styles, script, and fonts
├── assets/
│   └── preview.png     # screenshot used in this README
├── LICENSE             # MIT License
└── README.md
```

## License

Released under the [MIT License](LICENSE) © 2026 hm47-vc. You are free to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of this software, provided the copyright and permission notice are included in all copies.
