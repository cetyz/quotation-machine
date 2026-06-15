# PRD — Quotation Machine

A configured Claude Code project that lets an interior designer generate formatted Google Sheets quotations and client-facing PDFs from natural-language (or spoken) descriptions of works, priced against a versioned local Price Book.

## Problem Statement

As an interior designer, producing quotations is slow and error-prone. For every project I must: look up each contractor's prices and units of measurement (which differ per contractor), match the works a client wants to the right priced line items, calculate selling prices and margins, lay everything out in a branded, multi-page document, and produce both an internal version (with my costs and margins) and a clean client-facing version (without them). Prices change over time, but existing clients must keep the prices they started with. Doing this by hand in Google Sheets is repetitive, easy to get wrong, and hard to keep consistent across iterations and revisions.

## Solution

A Claude Code project — skills + a custom Google MCP + templates + registries — that acts as my quotation assistant. I describe the works (by typing or speaking); the agent maps them to my Price Book line items (showing its work for my approval, iterating until I'm satisfied), fills in prices, calculates selling prices and margins, and produces a styled internal master Google Sheet plus a paginated, branded client PDF. It manages client folders, versioned price lists, and the bindings between them, so new clients get current prices while existing clients stay pinned to theirs. No separate app UI — Claude Code itself is the interface.

## User Stories

1. As an interior designer, I want Claude Code itself to be the interface, so that I don't have to build or maintain a separate app.
2. As an interior designer, I want to interact by typing or speaking, so that I can work hands-free when convenient.
3. As an interior designer, I want to onboard a new client by name, so that a client folder and a registry record are created in one step.
4. As an interior designer, I want duplicate client names to be auto-suffixed (`2`, `3`, …), so that folders never collide.
5. As an interior designer, I want each new client recorded in a Client Registry with their start date and pinned price-list version, so that I always know which prices apply to them.
6. As an interior designer, I want to create a quotation from a natural-language description of works, so that I don't have to hand-build the document.
7. As an interior designer, I want every described work listed in the quotation, so that nothing is silently dropped.
8. As an interior designer, I want works that don't need advanced measurement (e.g. "remove 3 doors", "install water heater") priced immediately, so that I get instant partial totals.
9. As an interior designer, I want works that need advanced measurement (e.g. carpentry per ft-run / sq ft) listed with prices left blank, so that I can fill them after site measurement.
10. As an interior designer, I want the agent to derive "needs measurement" from the item's unit, so that I don't maintain a separate flag for the common case.
11. As an interior designer, I want the agent to ask for a missing quantity on a countable work and flag the line as "quantity pending" until I answer, so that the quote is still buildable.
12. As an interior designer, I want the agent to propose each work→item mapping (my phrase → item code, description, unit, price) for my approval before writing anything, so that wrong prices don't slip in silently.
13. As an interior designer, I want to keep correcting the proposed mappings and have the agent re-propose until I'm satisfied, so that a quote is only finalized when I say so.
14. As an interior designer, I want a described work with no Price Book match to trigger an offer to capture its unit and cost and mint a new item code, so that my catalog grows correctly while I work.
15. As an interior designer, I want a `TBD` placeholder line as a fallback when I don't want to commit a price yet, so that the quote can proceed with a clearly flagged hole.
16. As an interior designer, I want to provide or update measurement values later and have the agent recalculate the affected lines, so that the quote completes after site measurement.
17. As an interior designer, I want to manually change a selling price and have the agent never overwrite it, only highlight and note it, so that my deliberate overrides are respected.
18. As an interior designer, I want each quote line's selling price stored as a static value with a hidden expected value alongside, so that manual overrides are reliably detected (visible ≠ expected).
19. As an interior designer, I want an internal master sheet containing cost price and profit margin, so that I can see my economics.
20. As an interior designer, I want the internal master styled like the quotation, so that I can vet the branding and visuals before anything reaches a client.
21. As an interior designer, I want the private columns (cost, margin, hidden expected-sell) ordered to the right, outside the page bounds, so that they're present for me but never exported to the client.
22. As an interior designer, I want a client-facing PDF without cost or margin, so that clients only see works and prices.
23. As an interior designer, I want the client PDF assembled from Front / Middle / Last page templates with distinct headers and footers, so that the document is properly branded across pages.
24. As an interior designer, I want every quotation to start with the Front page and end with the Last page, with any number of Middle pages, so that the structure is always correct.
25. As an interior designer, I want categories kept intact across page breaks — pushed to a new page rather than split, spanning multiple pages only when too large to fit one — so that the document reads cleanly.
26. As an interior designer, I want quote lines grouped and paginated by category (carpentry, wetworks, …), so that the client sees work organized by type.
27. As an interior designer, I want category to be its own field independent of contractor, so that a category can span multiple contractors and vice versa.
28. As an interior designer, I want per-category subtotals, an optional whole-quote discount line, and a grand total, so that the quote totals the way clients expect.
29. As an interior designer, I want prices treated as GST-inclusive with no separate GST line, so that the quote matches how I price.
30. As an interior designer, I want a static terms / payment block on the Last page, so that standard conditions always appear.
31. As an interior designer, I want contractors hidden from the client document, so that my subcontracting stays private.
32. As an interior designer, I want a preferred contractor per trade used by default, with alternatives surfaced when ambiguous or unavailable, so that I move fast but keep control.
33. As an interior designer, I want my Price Book to live in a separate Google Sheet with one tab per contractor plus a Contractors tab, so that it's organized and maintainable.
34. As an interior designer, I want stable unique item codes that the agent matches against (never fuzzy-matching descriptions for the final price), so that prices are correct.
35. As an interior designer, I want to duplicate and edit price lists manually and then tell the agent to register the new version, so that I control when prices change.
36. As an interior designer, I want a Price List Registry tracking each version's effective date and file, so that I have an auditable history.
37. As an interior designer, I want new clients to use the latest price list automatically, so that fresh quotes reflect current prices.
38. As an interior designer, I want existing clients pinned to the price list they started with, so that their pricing is stable.
39. As an interior designer, I want to override the pinned price-list version for a specific quotation iteration at my discretion, so that I can quote an existing client on newer prices when I choose.
40. As an interior designer, I want each client-facing version saved as a new iteration file (never overwritten) with an incrementing iteration number, so that client history is preserved.
41. As an interior designer, I want internal revisions edited in place (no new files), with the filename's update date refreshed, so that working changes don't clutter the folder.
42. As an interior designer, I want Google Drive's built-in version history to cover rollback of in-place revisions, so that I don't need manual version copies.
43. As an interior designer, I want the agent to act as me via OAuth so that all folders and sheets are owned by me in my own Drive, so that there are no storage-quota problems.
44. As an interior designer, I want voice input transcribed locally by default (falling back to a hosted API only if too slow), so that sensitive client and pricing data stays private and free.
45. As an interior designer, I want voice to be a general input method that can drive any skill, so that speaking is just an alternative to typing.

## Implementation Decisions

**Platform & interface**
- The product is a configured Claude Code project (Agent Skills + a custom MCP + templates + registries), not a standalone app. Single user (the designer).

**Google access**
- A custom MCP wraps the official Google **Sheets** and **Drive** APIs.
- Auth is **OAuth-as-the-user** (a free GCP project provides the OAuth client; Sheets + Drive scopes enabled). No service account and no Google Workspace — on a consumer Gmail a service account hits a zero-storage-quota wall when creating files, so OAuth-as-user is required so that all created files are owned by the user.
- The MCP is configured with the fixed spreadsheet IDs of the Admin registry and the active Price Book so the agent never has to hunt for them.

**Price Book (separate Google Sheet)**
- One tab per contractor/trade, plus a `Contractors` metadata tab. Identical column schema across trade tabs.
- Item columns: `item_code` (stable, unique, never reused/renumbered — the key the agent prices against), `description`, `unit` (controlled vocabulary), `unit_price` (GST-inclusive cost), `min_charge`, `active` (Y/N), `last_updated`, `notes`, `category`.
- `Contractors` columns: `contractor_id`, `name`, `trade`, `currency`, `contact`, `lead_time`, `preferred` (flag), `default_markup`.
- One currency per contractor (no mixing). Per-job pricing modeled as `unit = lot`, `qty = 1`. `min_charge` + `notes` cover minimums and tiered/conditional pricing for now.
- **Measurement-required is derived from `unit`** (area/length units ⇒ needs measurement; pc/lot/day ⇒ countable). An optional `requires_measurement` override column exists for the rare item whose unit lies.
- **`category` is an explicit field independent of contractor** — a category may draw from multiple contractors and a contractor may supply multiple categories.

**Pricing & calculation**
- Cost = Price Book `unit_price` (GST-inclusive). Selling price is computed from cost via a **formula to be provided later**.
- Selling price is stored as a **static value** in the visible `selling price` column; a **hidden `expected_sell` column** holds the formula-computed value. Override detection: if `selling price ≠ expected_sell`, treat as a deliberate manual override — highlight + note, never overwrite (this is the mechanism that satisfies the "selling-price change" task without clobbering edits during recalculation).
- Profit margin shown as a percentage on the internal master.
- Totals: line amounts → per-category subtotals → quote subtotal → minus optional whole-quote discount → grand total. **No GST line** (prices already GST-inclusive).
- Contractor selection: default to the trade's `preferred` contractor; surface alternatives (contractor + price) for confirmation when multiple match or the preferred one lacks a matching item. Never auto-pick cheapest.

**Versioning & registries (central Admin spreadsheet)**
- *Price List Registry*: `version #`, `effective_from`, `file_id/URL`, `notes`. The user manually duplicates/edits price lists; the agent registers a new version on command (assigns next version #, records effective date defaulting to today, writes the row).
- *Client Registry*: `client name`, `folder`, `start_date`, `pinned_price_list_version`, `status`.
- Client pin defaults to the version current at onboarding and applies to all that client's quotes; a **per-quotation-iteration override** is available at the user's discretion and recorded on the quote.

**Files & naming (Drive)**
- Client folders: `TwoThreeProjects/<Client Name>/`, with `2`/`3`… suffixes for name collisions.
- Quotation files: `TwoThree_<Client Name>_Quotation_<Iteration#>_<UpdateDate>`.
- **Iteration** = a client-facing snapshot → a new file each time, incrementing the iteration number, never overwriting prior iterations.
- **Revision** = an internal change → edited in place, no new file, refreshing the filename's update-date suffix. Rollback relies on Drive's native version history.

**Internal master vs client PDF**
- Internal master: a single **styled** Google Sheet (source of truth) carrying all columns. Client-facing columns are ordered first, inside the print bounds; private columns (`cost price`, `profit margin`, hidden `expected_sell`) are ordered to the right, **outside the page bounds**, on the same rows — present for the user, naturally excluded from any client export.
- Client PDF: a separate rendered artifact. The agent flows the master's non-sensitive data into copies of three page templates — **Front / Middle / Last** (differing mainly in headers/footers, each with a central writing space) — computes pagination in code, exports each page to PDF, and **merges** them into a single file. Native single-sheet Sheets PDF export is insufficient because it applies one uniform header/footer; assembly+merge is therefore required.
- Pagination rules: always Front first and Last last; any number of Middle pages; keep a category intact on a page; if a category won't fit the remaining space, start it on a new page; allow a category to span pages only when it cannot fit on one. A `terms / payment` block is static content in the Last template.

**The six skills**
1. **New client onboarding** — create the client folder (with dedup suffix) + append a Client Registry row.
2. **Create quotation** — iterative propose-and-confirm mapping; price countable works immediately (asking for missing quantities, flagging "quantity pending"); leave measurement works blank; on no-match, offer to capture unit + cost and mint a new `item_code`, else insert a flagged `TBD` placeholder; finalize only on explicit approval.
3. **Fill / update measurements** — accept measurement values for blank lines and recalculate affected lines (and dependent subtotals/totals).
4. **Selling-price change handling** — detect manual overrides via `expected_sell` mismatch; highlight + note; never alter.
5. **Voice input** — a local push-to-talk record→transcribe utility (faster-whisper) that feeds transcribed text to the agent as a normal prompt; can trigger any skill.
6. **Register price list** — on command, register a manually-created new price-list file in the Price List Registry.

## Testing Decisions

This is a greenfield project, so there is no existing test prior art; tests and seams will be established as the project is built.

- **Test external behavior, not implementation.** Tests should assert on observable outcomes (the values/flags written into a sheet, the registry rows produced, the pages/structure of the generated PDF, the mapping proposals surfaced) rather than internal function calls.
- **Highest-level seams preferred.** The natural seams are: (a) the **pricing/calculation core** — pure functions over Price Book data producing line amounts, subtotals, discount, grand total, and `expected_sell` vs `selling price` override detection; (b) the **pagination engine** — given a list of categorized line items and per-template capacities, produce a deterministic page assignment honoring the category-integrity rules; (c) the **MCP boundary** — Google API interactions tested against a fake/mocked Sheets+Drive so folder dedup, registry writes, and column/print-bound placement can be verified without live calls.
- **Modules to test:** pricing/calculation core; override detection; pagination engine; registry-update logic (price list + client, including pin defaulting and per-quotation override); filename/iteration-vs-revision logic; folder-name dedup.
- **Pagination and calculation are the highest-value units** to cover with example-based tests (including edge cases: a category larger than one page, a category that just barely doesn't fit, an all-blank measurement quote, a discount applied).

## Out of Scope

- A standalone graphical app / UI (Claude Code is the interface).
- Multi-user access, roles, or auth beyond the single owner's OAuth.
- Google Workspace, Shared Drives, and service-account ownership models.
- An HTML/CSS PDF rendering pipeline (assemble-and-merge from Sheet templates was chosen instead; HTML/CSS remains a possible future pivot if Sheets print fidelity becomes limiting).
- Automatic detection of new price-list files (the user explicitly triggers registration).
- Tiered/conditional pricing beyond `min_charge` + `notes`.
- Unit-of-measure conversion logic (units do not change; only measurement values change).
- A separate GST line (prices are GST-inclusive).

## Further Notes

**Deferred — to be provided by the user before the relevant skills can be completed:**
- The **selling-price formula** (cost → selling price).
- The **three page templates** (Front / Middle / Last). Each must define: the **writing-space row capacity** (for pagination math), stable **anchor cells** for metadata (client name, date, iteration #), the **line-item column order** matching the internal master, and the hidden `expected_sell` column placement.

**Suggested build order:** custom MCP + OAuth → Price Book + Admin registries → text skills 1–4 → client-PDF assembly + merge → voice input (5) last.

**Open item:** discount granularity — see UNRESOLVED.md.
