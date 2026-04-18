---
name: Recurring patterns and issues
description: Code patterns, bugs, and conventions observed in the first full review of all components
type: project
---

## Positive patterns
- CSS custom properties (`--income`, `--expense`, `--accent`, etc.) used consistently in App.css. SpendingChart and SpendingChart's `tooltipStyle` are the exception — they use hardcoded hex values instead of CSS variables.
- Controlled components done correctly in TransactionForm.
- Stable, unique list keys (`t.id`) used in TransactionList. SpendingChart uses array index as Cell key — acceptable since order is stable, but worth noting.
- Prop drilling is minimal and appropriate for this app's scale.
- Filter logic in TransactionList is correctly derived at render time, not stored in extra state.

## Issues found (first review, 2026-04-18)

### Bugs / correctness
- **Amount display formatting**: `t.amount` and computed totals are rendered as raw JS numbers (e.g., `$5000`, `$215.5`). No `toFixed(2)` or `toLocaleString()`, so fractional amounts like `$215.5` display instead of `$215.50`. Affects Summary, TransactionList amount column.
- **Amount input allows negative numbers**: `<input type="number">` in TransactionForm has no `min="0"` attribute. User can submit negative amounts, corrupting totals.
- **`Date.now()` id collision risk**: Extremely unlikely in practice for a single user, but worth noting as a pattern.

### Performance
- `handleAdd` and `handleDelete` in App.jsx are recreated every render with no `useCallback`. Acceptable at this scale, but a pattern to address as complexity grows.
- Summary.jsx iterates `transactions` twice (two separate filter+reduce chains). Could be a single `.reduce()`. Minor at this data size.
- SpendingChart derives `expensesByCategory` inline with no `useMemo`. Fine now, but chart will recompute on every parent re-render including unrelated state changes.

### Maintainability
- `categories` array is defined independently in both TransactionForm.jsx (line 9) and TransactionList.jsx (line 7). Should be extracted to a shared constants file (e.g., `src/constants.js`).
- `tooltipStyle` object in SpendingChart.jsx uses hardcoded hex values (`#1c1c24`, `#e8e8f0`, `#52526a`) and hardcoded font strings instead of referencing CSS custom properties or a shared theme token. This breaks the single source of truth for the design system.
- `index.css` sets `background-color: #0d0d10` directly on `body` instead of using `var(--bg)`, which is defined in App.css. The variable and its hardcoded equivalent are not co-located.

### Accessibility
- The `×` delete button in TransactionList has no `aria-label`. Screen readers will announce "times" or the raw character. Should be `aria-label="Delete transaction"` or similar.
- The `<th>` for the delete column (line 41, TransactionList) is empty — should have `<th scope="col"><span className="sr-only">Actions</span></th>` for table accessibility.
- Form inputs have no `<label>` elements — only `placeholder`. Placeholders disappear on focus and are not read by all screen readers as field labels.
- No `inputMode="decimal"` on the amount input, which would trigger a numeric keyboard on mobile.

### CSS
- `body` in `index.css` hardcodes `background-color: #0d0d10` and `color: #e8e8f0` — these duplicate `--bg` and `--text` from App.css `:root`. If the theme color changes, two files need updating.
- `SpendingChart` `tooltipStyle` object hardcodes colors that exist as CSS variables, breaking the theme's single source of truth.
- `.income-amount` and `.expense-amount` are defined twice in App.css — once for summary cards (font-size: 30px) and once overriding for table context (font-size: 14px, lines 315–331). The dual-context override works but is fragile; a dedicated table class would be cleaner.
