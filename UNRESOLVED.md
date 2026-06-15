# Unresolved Items

Open questions and deferred inputs from the design interview. These must be settled before the affected work can be fully built. See `PRD.md` for the locked decisions.

## Open questions (need a decision)

### 1. Discount granularity
**Status:** Open — assumption made, not confirmed.

The PRD assumes a single **whole-quote discount line** (applied between the quote subtotal and the grand total). It is not yet decided whether you also need **per-line discounts** (discounting individual works), or per-line *instead of* whole-quote.

- **Affects:** the calculation core, the internal master layout, and the client templates (a per-line discount needs a discount column on each line; a whole-quote discount needs one line near the totals).
- **Options:**
  - (A) Whole-quote discount only *(current assumption)*.
  - (B) Per-line discounts only.
  - (C) Both — a per-line discount column **and** a whole-quote discount line.
- **Decision needed before:** building skill 2 (create quotation) calculation + designing the three templates.

## Deferred inputs (you will provide later)

These are not disagreements — they are artifacts/values you said you'd supply. Work that depends on them is blocked until they arrive.

### 2. Selling-price formula
The exact formula converting **cost price → selling price**. Drives the `selling price` value and the hidden `expected_sell` column (and therefore override detection).
- **Blocks:** pricing/calculation core; skills 2, 3, 4.

### 3. The three page templates (Front / Middle / Last)
Real Google Sheet templates. Each must define:
- **Writing-space row capacity** (how many line-item rows fit per page) — required for the pagination engine's math.
- Stable **anchor cells** for metadata (client name, date, iteration #).
- **Line-item column order** matching the internal master's client-facing columns.
- Placement of the hidden **`expected_sell`** column and the right-of-print-bounds private columns (`cost price`, `profit margin`).
- The static **terms / payment block** on the Last page.
- **Blocks:** client-PDF assembly + merge; final layout of the internal master.

## Notes / smaller assumptions to confirm later

- **Currency:** assumed a single currency (SGD), shown via the contractor's `currency` field. Multi-currency quotes are not designed for.
- **Rounding:** rounding behavior for selling prices / subtotals / totals not yet specified.
- **Whisper model size / hardware:** local `faster-whisper` model choice (accuracy vs speed on your machine) to be tuned during the voice build; fall back to a hosted API only if local performance is too poor.
