# PLAN — Quotation Machine

A granular, build-order checklist taking this project from PRD to a usable Claude Code tool.

> **How to use this file.** Work top-to-bottom; phases are ordered by dependency. Each `[ ]` is a discrete, verifiable step. Boxes marked **🔒 BLOCKED** depend on a deferred input from the user (see `UNRESOLVED.md`) — do them when the input arrives. Boxes marked **🧪** have associated tests. Check items off as you complete them.

---

## Legend & conventions

- `[ ]` not started · `[~]` in progress · `[x]` done
- **🔒 BLOCKED** — waiting on a deferred user input (formula / templates / discount decision)
- **🧪** — has example-based tests (the high-value units per the PRD)
- **MCP** — touches the custom Google MCP boundary
- Naming locked by PRD: client folders `TwoThreeProjects/<Client Name>/`; quote files `TwoThree_<Client Name>_Quotation_<Iteration#>_<UpdateDate>`.

---

## Phase 0 — Decisions & deferred inputs to unblock (do first / in parallel)

These gate later phases. Chase them early so nothing stalls.

- [ ] **Resolve discount granularity** (UNRESOLVED.md #1): choose (A) whole-quote only / (B) per-line only / (C) both. Record the decision in PRD.md. → gates calculation core layout & templates.
- [ ] **Obtain the selling-price formula** (UNRESOLVED.md #2): exact `cost → selling price` transform, including any per-contractor `default_markup` interaction. → gates pricing core & skills 2/3/4.
- [ ] **Obtain the three page templates** (UNRESOLVED.md #3): Front / Middle / Last Google Sheets, each defining writing-space row capacity, anchor cells, column order, `expected_sell` placement, private-column placement, terms block. → gates PDF assembly & master layout.
- [ ] **Confirm rounding rules** (UNRESOLVED.md notes): rounding for selling prices / subtotals / totals (e.g. round to nearest cent / dollar; round at line vs total).
- [ ] **Confirm currency assumption**: single currency (SGD) via contractor `currency`; no multi-currency quotes.
- [ ] **Confirm Whisper model target**: default local `faster-whisper` model size & hosted-API fallback trigger.
- [ ] Capture all answers back into `PRD.md` / `UNRESOLVED.md` so the source of truth stays current.

---

## Phase 1 — Repository & project scaffolding

- [x] Run `git init` (repo is currently not a git repository) and make an initial commit.
- [~] Add `.gitignore` (secrets, `token.json`, OAuth client secret, `__pycache__/`, `.venv/`, `*.pyc`, local audio temp files, `.env`).
- [x] Choose implementation language/runtime for the MCP & core (recommend **Python** — faster-whisper, Google client libs, simple pure-function testing). Record in README.
- [ ] Create directory structure:
  - [ ] `mcp/` — custom Google MCP server
  - [ ] `core/` — pure logic (pricing, pagination, naming, registry rules)
  - [ ] `core/tests/` — example-based unit tests
  - [ ] `.claude/skills/` — the six Agent Skills
  - [ ] `templates/` — local copies / references of Front/Middle/Last
  - [ ] `voice/` — push-to-talk record→transcribe utility
  - [ ] `docs/` — setup, OAuth, schema references
- [ ] Set up dependency management (`pyproject.toml` / `requirements.txt`, virtualenv).
- [ ] Add `CLAUDE.md` describing the project, the six skills, the MCP, and build conventions (so future Claude Code sessions have context).
- [ ] Add `README.md` with a one-paragraph overview + pointer to `docs/setup.md`.
- [ ] Set up test runner (`pytest`) + a `make test` / task script.
- [ ] Set up linting/formatting (ruff + black or equivalent) and a pre-commit hook.

---

## Phase 2 — Google Cloud / OAuth foundation (MCP prerequisite)

Per PRD: **OAuth-as-the-user**, free GCP project, Sheets + Drive scopes. No service account.

- [ ] Create a free GCP project for the OAuth client.
- [ ] Enable **Google Sheets API** and **Google Drive API**.
- [ ] Configure OAuth consent screen (External, single test user = the designer's Gmail).
- [ ] Create an **OAuth Client ID** (Desktop app type) and download client secret JSON.
- [ ] Decide scopes: `drive` (file create/read/move/rename) + `spreadsheets`. Document why full Drive scope is needed (folder creation, file moves, PDF export).
- [ ] Implement the OAuth installed-app flow: browser consent → token exchange → persist refresh token locally (`token.json`, gitignored).
- [ ] Implement token refresh + re-auth path (handle expired/revoked tokens gracefully).
- [ ] Write `docs/setup.md`: step-by-step GCP + OAuth setup the user can reproduce.
- [ ] Smoke test: authenticate and make one trivial Drive call (list files) to confirm the flow works end-to-end.

---

## Phase 3 — Admin spreadsheet & Price Book scaffolding (data layer)

Per PRD: central **Admin** spreadsheet (two registries) + separate **Price Book** spreadsheet. MCP is configured with their fixed IDs.

### 3a. Price Book spreadsheet
- [ ] Create the Price Book Google Sheet.
- [ ] Define the **trade-tab schema** (identical across contractor tabs): `item_code`, `description`, `unit`, `unit_price` (GST-incl cost), `min_charge`, `active` (Y/N), `last_updated`, `notes`, `category`, plus optional `requires_measurement` override column.
- [ ] Define the **controlled vocabulary for `unit`** and tag each unit as area/length (⇒ needs measurement) vs pc/lot/day (⇒ countable). Document it (this powers the "derive measurement-required from unit" rule).
- [ ] Create the `Contractors` tab: `contractor_id`, `name`, `trade`, `currency`, `contact`, `lead_time`, `preferred` (flag), `default_markup`.
- [ ] Seed one or two real contractor tabs with real items (enough to build & test against).
- [ ] Document the `item_code` minting convention (stable, unique, never reused/renumbered).

### 3b. Admin spreadsheet (registries)
- [ ] Create the Admin Google Sheet.
- [ ] Create **Price List Registry** tab: `version #`, `effective_from`, `file_id/URL`, `notes`. Add the current Price Book as version 1.
- [ ] Create **Client Registry** tab: `client name`, `folder`, `start_date`, `pinned_price_list_version`, `status`.
- [ ] Create the root Drive folder `TwoThreeProjects/`.
- [ ] Record the Admin spreadsheet ID, Price Book spreadsheet ID, and root folder ID in MCP config.

---

## Phase 4 — Core logic (pure functions, heavily tested) 🧪

Built as pure functions over plain data so they're testable without Google calls (PRD testing seam a & b). **Do this before the MCP write paths and skills** — skills orchestrate these.

### 4a. Pricing / calculation core 🧪 🔒 (formula deferred)
- [ ] Define internal line-item data structure (item_code, description, unit, qty, cost, category, contractor, flags).
- [ ] Implement **measurement-required derivation** from `unit` (+ honor `requires_measurement` override). 🧪
- [ ] Implement **line amount** calc (qty × price, honoring `min_charge`). 🧪
- [ ] Implement **per-category subtotals**. 🧪
- [ ] Implement **quote subtotal → minus discount → grand total** (no GST line). 🧪
- [ ] **🔒** Implement `expected_sell` computation from cost (the deferred formula).
- [ ] Implement **override detection**: visible `selling price` ≠ `expected_sell` ⇒ flag as manual override (highlight + note), never overwrite. 🧪
- [ ] Implement **profit margin %** (internal master only). 🧪
- [ ] Apply confirmed **rounding rules** consistently. 🧪
- [ ] **🔒** Implement chosen **discount model** (whole-quote / per-line / both) once decided. 🧪
- [ ] Tests for edge cases: all-blank measurement quote; discount applied; `min_charge` floor hit; quantity-pending line; manual override present. 🧪

### 4b. Pagination engine 🧪 🔒 (template capacities deferred)
- [ ] Define inputs: categorized line-item list + per-template writing-space row capacities (Front/Middle/Last).
- [ ] Implement **deterministic page assignment**: always Front first, Last last, any number of Middles. 🧪
- [ ] Implement **category integrity**: keep a category on one page; if it won't fit remaining space, push to a new page. 🧪
- [ ] Implement **category spanning** only when a category exceeds a full page. 🧪
- [ ] Account for per-category subtotal rows and the totals/terms block consuming capacity.
- [ ] Tests for edge cases: category larger than one page; category that *just barely* doesn't fit; single-category quote; empty middle. 🧪

### 4c. Registry & naming logic 🧪
- [ ] Implement **folder-name dedup**: `<Client Name>`, `<Client Name> 2`, `3`, … on collision. 🧪
- [ ] Implement **client pin defaulting**: new client pinned to latest registered price-list version at onboarding. 🧪
- [ ] Implement **per-quotation-iteration price-list override** (recorded on the quote). 🧪
- [ ] Implement **price-list version registration**: assign next version #, effective date defaults to today. 🧪
- [ ] Implement **iteration vs revision** filename logic: iteration → new file, increment `<Iteration#>`; revision → in-place, refresh `<UpdateDate>` suffix. 🧪
- [ ] Tests: dedup chains, pin defaulting + override, iteration increment vs revision date refresh. 🧪

---

## Phase 5 — Custom Google MCP (the boundary) 🧪 MCP

Per PRD testing seam (c): test against a **fake/mocked Sheets+Drive** so dedup, registry writes, and column/print-bound placement are verifiable without live calls.

### 5a. MCP server skeleton
- [ ] Scaffold the MCP server (stdio) and register it in Claude Code config.
- [ ] Wire OAuth credentials + fixed spreadsheet/folder IDs into MCP config.
- [ ] Implement a thin Google client wrapper (Sheets + Drive) with ret/backoff and error surfacing.
- [ ] Build a **fake Sheets+Drive** test double mirroring the wrapper interface. 🧪

### 5b. Drive tools
- [ ] `create_client_folder(name)` → applies dedup, returns folder id + final name. 🧪 MCP
- [ ] `create_spreadsheet(name, parent_folder)` / `copy_template(template_id, name, parent)`. MCP
- [ ] `rename_file(file_id, new_name)` (for revision date-suffix refresh). MCP
- [ ] `export_pdf(file_id / sheet range)` → PDF bytes (single page). MCP
- [ ] `merge_pdfs(list_of_pdf_bytes)` → single merged PDF, upload to client folder. MCP
- [ ] `list_folder` / `find_file` helpers.

### 5c. Sheets tools
- [ ] `read_range` / `write_range` / `append_row`. MCP
- [ ] `read_price_book(tab)` and `read_contractors`. MCP
- [ ] `append_registry_row` (Price List Registry / Client Registry). 🧪 MCP
- [ ] `apply_formatting` (styling, highlight overrides, column placement). MCP
- [ ] `set_print_bounds` / column ordering so **private columns sit right of the print area**. 🧪 MCP
- [ ] `set_hidden_column` for `expected_sell`. MCP

### 5d. MCP tests 🧪
- [ ] Folder dedup verified against fake Drive.
- [ ] Registry append (both registries) writes correct rows.
- [ ] Private-column placement lands outside print bounds; client columns inside.
- [ ] PDF export + merge produces expected page count/order.

---

## Phase 6 — Internal master sheet builder 🔒 (template/layout deferred)

The styled Google Sheet that is the source of truth.

- [ ] Define the master column layout: client-facing columns inside print bounds (ordered first); private columns (`cost price`, `profit margin`, hidden `expected_sell`) ordered to the right, **outside page bounds**, same rows.
- [ ] Implement master generation: header/metadata anchors, grouped-by-category rows, subtotals, discount line, grand total.
- [ ] Store each line's **selling price as a static value** with the **hidden `expected_sell`** alongside (enables override detection).
- [ ] Apply quotation-grade **styling/branding** (vet visuals before client export).
- [ ] Flag/highlight: quantity-pending lines, blank measurement lines, `TBD` placeholders, manual overrides.
- [ ] **🔒** Finalize exact layout once real templates arrive (column order must match templates).

---

## Phase 7 — The six skills (Claude Code interface)

Built on the core + MCP. Use `write-a-skill` conventions. Order follows PRD build order (text skills 1–4 → PDF → voice).

### Skill 1 — New client onboarding
- [ ] `SKILL.md`: trigger, inputs (client name), steps.
- [ ] Create client folder (with dedup suffix) via MCP.
- [ ] Append Client Registry row: name, folder, `start_date`=today, `pinned_price_list_version`=latest, `status`.
- [ ] Confirm back to user with folder link + pinned version.
- [ ] Acceptance: duplicate name → auto-suffixed folder; registry row correct.

### Skill 2 — Create quotation (the core flow) 🔒 (formula)
- [ ] `SKILL.md`: iterative propose-and-confirm contract.
- [ ] Parse natural-language works into candidate works (every described work represented — nothing silently dropped).
- [ ] Resolve contractor: default to trade's `preferred`; surface alternatives (contractor + price) when ambiguous/unavailable; **never auto-pick cheapest**.
- [ ] **Propose each mapping** (phrase → item_code, description, unit, price) for approval before writing anything.
- [ ] **Iterate**: accept corrections, re-propose until user explicitly approves.
- [ ] Price **countable** works immediately; ask for missing quantity, flag line **"quantity pending"** until answered.
- [ ] Leave **measurement-required** works (by unit) with **blank price**.
- [ ] **No match** → offer to capture unit + cost and **mint a new `item_code`** (write to Price Book); else insert flagged **`TBD`** placeholder.
- [ ] Apply price-list version: client's pinned version by default; allow **per-iteration override** (record on quote).
- [ ] On approval: build the internal master (Phase 6), save as a **new iteration file**, increment iteration #.
- [ ] Acceptance: nothing dropped; countable priced; measurement blank; quantity-pending flagged; no-match handled; finalize only on explicit approval.

### Skill 3 — Fill / update measurements 🔒 (formula)
- [ ] `SKILL.md`: accept measurement values for blank/`TBD` lines.
- [ ] Recalculate affected line amounts + dependent subtotals/totals.
- [ ] **Do not** overwrite manual selling-price overrides during recalc (respect `expected_sell` mismatch).
- [ ] Edit master **in place** (revision): refresh filename `<UpdateDate>`, no new file.
- [ ] Acceptance: blank line filled → totals update; overrides untouched.

### Skill 4 — Selling-price change handling 🔒 (formula)
- [ ] `SKILL.md`: detect manual overrides via `selling price ≠ expected_sell`.
- [ ] Highlight + add note; **never alter** the user's value.
- [ ] Ensure recalculation flows never clobber overrides.
- [ ] Acceptance: changed sell price persists, highlighted + noted, survives recompute.

### Skill 6 — Register price list
> (Skill 5 is voice, built last — see Phase 9.)
- [ ] `SKILL.md`: user has manually duplicated/edited a price-list file; command registers it.
- [ ] Assign next version #; `effective_from` defaults to today (overridable); write Price List Registry row with file id/URL + notes.
- [ ] Confirm new version is now the "latest" used for new clients.
- [ ] Acceptance: new version registered; new clients pin to it; existing clients unchanged.

---

## Phase 8 — Client-facing PDF assembly + merge 🔒 (templates deferred)

Per PRD: native single-sheet export is insufficient (uniform header/footer) → assemble + merge.

- [ ] **🔒** Import the three templates (Front / Middle / Last) and record per-template writing-space capacities into the pagination engine config.
- [ ] Run pagination engine (Phase 4b) over the master's **non-sensitive** lines to get page assignment.
- [ ] For each page: copy the right template, fill metadata anchor cells (client, date, iteration #), flow line-item rows (client columns only — **no cost/margin**), per-category subtotals.
- [ ] Render totals block + discount line; render **static terms/payment block** on the Last page.
- [ ] Export each filled page to PDF (Phase 5b).
- [ ] **Merge** pages into one branded PDF in the client folder.
- [ ] Verify: Front first, Last last, category integrity honored, no private columns present, page headers/footers correct.
- [ ] Acceptance against edge cases: multi-page category; barely-doesn't-fit category; single-category quote.

---

## Phase 9 — Voice input (Skill 5, built last)

Per PRD: local push-to-talk, faster-whisper, hosted fallback only if too slow; voice is a general input method that can drive any skill.

- [ ] Build push-to-talk record utility (start/stop capture to temp audio).
- [ ] Integrate **faster-whisper** local transcription (chosen model size).
- [ ] Feed transcribed text to the agent as a normal prompt (can trigger any skill).
- [ ] Implement **hosted-API fallback** path, used only when local is too slow; keep data local by default (privacy).
- [ ] `SKILL.md` for voice as a general input method.
- [ ] Clean up temp audio after transcription.
- [ ] Acceptance: spoken description of works drives Skill 2 end-to-end.

---

## Phase 10 — End-to-end integration & hardening

- [ ] **Full happy-path E2E**: onboard client → create quotation (mixed countable + measurement + no-match) → fill measurements → generate client PDF.
- [ ] **Existing-client E2E**: re-quote a pinned client; verify pinned prices; exercise per-iteration override.
- [ ] **Price-list lifecycle E2E**: register v2 → new client gets v2 → existing client stays v1.
- [ ] **Override E2E**: manual sell-price edit survives a measurement recalculation.
- [ ] Verify **iteration vs revision** on disk: iterations accumulate as files; revisions edit in place + refresh date; confirm Drive version history covers rollback.
- [ ] Verify private data never leaks into any client PDF (cost/margin/expected_sell absent).
- [ ] Error handling: OAuth token expiry mid-session; Google API rate limits; partial-write recovery.
- [ ] Performance pass: large quote (many categories/pages) paginates and merges in acceptable time.

---

## Phase 11 — Documentation & handoff

- [ ] `docs/setup.md`: GCP/OAuth, spreadsheet IDs, MCP install in Claude Code.
- [ ] `docs/price-book.md`: tab schema, unit vocabulary, item_code conventions, contractor metadata.
- [ ] `docs/workflows.md`: how to run each of the six skills (typed + spoken examples).
- [ ] `docs/templates.md`: how to update Front/Middle/Last and re-sync capacities.
- [ ] Update `CLAUDE.md` with final architecture + skill catalog.
- [ ] Backfill/triage `UNRESOLVED.md` — close resolved items, carry forward any remaining.
- [ ] Final dry run by the user; capture feedback; iterate.

---

## Dependency map (quick reference)

| Phase | Depends on | Blocked by deferred input |
|---|---|---|
| 1 Scaffolding | — | — |
| 2 OAuth | 1 | — |
| 3 Data layer | 2 | — |
| 4 Core logic | 1 | formula (4a), capacities (4b), discount decision |
| 5 MCP | 2, 3, 4c | — |
| 6 Master builder | 4, 5 | templates/layout |
| 7 Skills 1–4,6 | 4, 5, 6 | formula (2/3/4) |
| 8 PDF assembly | 4b, 5, 6 | templates |
| 9 Voice | 7 | whisper model choice |
| 10 E2E | all | — |
| 11 Docs | all | — |

## Deferred-input watchlist (from UNRESOLVED.md)

- [ ] Discount granularity decision → unblocks 4a discount, 6, 8.
- [ ] Selling-price formula → unblocks 4a `expected_sell`, skills 2/3/4.
- [ ] Three page templates (+ capacities) → unblocks 4b finalization, 6, 8.
- [ ] Rounding rules → unblocks 4a.
- [ ] Whisper model/hardware choice → unblocks 9.
