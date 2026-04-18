# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # start dev server at http://localhost:5173
npm run build     # production build
npm run lint      # run ESLint (no test suite configured)
npm run preview   # preview production build locally
```

## Architecture

`App` is the single source of truth — it owns the `transactions` array in state and passes it down via props. No global state library is used.

**Component responsibilities:**
- `Summary` — derives and displays total income, expenses, and balance (balance is colored green/red by sign)
- `TransactionForm` — owns its own controlled form state; calls `onAdd(transaction)` on submit; resets itself after submit
- `TransactionList` — owns filter state (type + category); renders a filtered table with delete per row
- `SpendingChart` — derives expense totals grouped by category from `transactions`; renders a Recharts `BarChart`

**Transaction data shape:**
```js
{ id, description, amount, type: "income"|"expense", category, date }
```
- `amount` is always numeric (never a string)
- `id` is `Date.now()` for new entries
- `date` is an ISO string (`YYYY-MM-DD`)
- Categories: `food`, `housing`, `utilities`, `transport`, `entertainment`, `salary`, `other`

**Known intentional issue (course starter project):** `"Freelance Work"` is typed as `"expense"` but categorized as `"salary"` — data inconsistency left in place by design.

## Styling

Dark financial dashboard theme using CSS custom properties in `App.css`. Fonts are loaded from Google Fonts in `index.css`:
- `Cormorant Garamond` — display/title only
- `Outfit` — all UI text
- `JetBrains Mono` — all numeric values and dates

Key CSS variables: `--surface`, `--accent` (`#c9a84c` gold), `--income` (green), `--expense` (red).

## Custom Skills

`/deploy` — lints, builds, then attempts to push to staging (see `.claude/commands/deploy.md`). No staging deploy script is configured in `package.json` yet; the skill will report the `dist/` output location and prompt you to wire one up.
