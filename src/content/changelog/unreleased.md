---
title: "Unreleased — heading toward v0.9.0"
version: null
date: null
unreleased: true
---

Nothing below is released yet. Debt payoff gains custom order, lump sums with a what-if, a page for each
debt and a balance estimated from your payments. A new bundled Reports plugin answers “where did the money go?”
and can save a card for sharing with no dollar amounts by default. Deleting a transaction now shows an Undo. Plugins can
ship themes, ask the host to save a file, and send notifications. There are six new migrations, 036 to 041, and
two plugins (Debt payoff and Reports) read more of your data than before. **Back up your database before
upgrading**, as for any release. This page mirrors the project’s CHANGELOG and will change until the release is tagged.

### Added

- **Reports: a Share view and a card to save.** A fifth view, "Share", turns the
  period into a picture sized for TikTok (1080 by 1920) and saves it as a PNG with
  a visible "Save image" button. It starts with no dollar amounts, no merchant
  names and no account names, only percentages (of income, and shares of spending)
  and a ranking of your top categories; you can show each of income, spending, debt
  payments, left over and saved as exact or rounded (to the nearest 10, 100 or 1,000),
  show the category amounts, and show your top merchants by name. What you hide is
  not on the page, in the picture, in its description or in its file name: the page,
  the picture and its description are all drawn from one redacted copy of the report
  that never held it. A period that went badly is told in words ("Spent 8% more than
  came in"). The picture is drawn when you change a setting, so Save only hands it over; a
  refused save says why in words ("Click Save again"). The settings live in the page
  only and are not stored. Percentages and rankings still say something about your
  money, and a shown amount lets anyone work out the others; the plugin README says so.
  No new grant, route or table; no SDK, protocol, sandbox or CSP change. The web app’s
  frame now passes the host’s existing `download` to a plugin page as a prop.
- **Reports: a new bundled plugin for period reports.** A "Reports" page that
  answers "where did the money go?" for last month (the default), this month, last
  or this quarter, last or this year, year to date, or a range you type. Summary
  shows income, spending, debt payments, what was left over and what was saved, each
  with the change against the period before in words, then months, spending by
  category, your Savings and Emergency fund accounts, Sinking funds, and how many
  months the emergency fund would last (the runway, which includes debt payments
  and says so when it rests on less than twelve months of history). Merchants
  groups spending by business, folding `SQ *BLUE BOTTLE #12` and `Blue Bottle
  Coffee` together, lets you add your own aliases, and suggests merges you accept
  one at a time (stored transactions are never changed). Largest purchases lists
  the biggest single purchases (split transactions by line), optionally without
  recurring ones. Setup says what each account and category is for: a savings
  account counts as Saved by default and a checking account does not until you say
  so. The page runs in a sandboxed frame, is usable from the keyboard alone, keeps
  focus where it was while a report loads, and announces each result. Redaction and
  a share view are not part of this change. **Widened grants:** the plugin reads
  `transactions`, `transaction_splits`, `categories`, `accounts` and
  `recurring_items` (read-only; the last brings its companion tables), the widest
  read surface of a bundled plugin; it can write nothing in `core`. **Migration
  040** (additive, has a `down`) adds `plugin_reports.report_account_roles`,
  `report_category_roles` and `report_merchant_aliases`, all under forced
  row-level security with ownership-checked keys. The API gains nine routes under
  `/api/v1/p/wickermoney.reports`; the data export includes the three tables
  (`accountRoles`, `categoryRoles`, `merchantAliases`) and erase removes them. An
  account or category with a report role is refused a plain delete with a message
  that names it. No SDK or protocol change.
- **Debt payoff: balance from payments.** Tell a debt where its payments are recorded
  (a category, optionally narrowed by a merchant, or a recurring bill) and its balance
  becomes an estimate: the balance you set, plus interest, less the payments since, shown
  with an "Estimated from <date>" tag, a list of the counted payments, and notes about
  overlaps, an old balance or a missing source. "Reconcile" sets the real balance from a
  statement. The plan starts from the estimate and agrees with it month by month. Debts with
  no source are unchanged. Cards are payoff-only (a new charge in the payment category would
  count as a payment), and mortgage escrow and extra principal paid elsewhere are for
  Reconcile. **Widened grants:** the plugin now reads transactions, splits, categories and
  recurring items (read-only); migration 041 adds five columns to its debts, which the export
  includes (there is no plugin-data import).
- **Debt payoff: a page for each debt.** Choose a debt’s name under "Your debts"
  to open its page: balance, rate and minimum, its place in the active strategy,
  its schedule and payoff date, and the lump sums that touch it, with Edit and
  Remove, and Previous and Next to walk the list. A "Put $X here" form shows the
  debt-free date and the interest saved against the current plan if you add that
  amount to this debt every month, or once on a date, without saving anything;
  the answer is announced in the page’s live region. The page is a second page of
  the plugin, reached from the list and not listed in the navigation. The API
  gains `POST /plan/put-here` (read-only). No migration, grant, SDK or protocol
  change.
- **Debt payoff: lump sums and a what-if.** Record a one-off payment (a bonus, a
  tax refund) with a date, an amount, an optional note, and optionally part of
  it aimed at particular debts. The plan pays it on the first payment date on or
  after its date, after that month’s interest and minimums: first the parts
  aimed at a debt, then the debt the strategy would pay next, for snowball,
  avalanche and Custom order alike. A lump sum dated before today is ignored by
  the plan, because the balances already include it; the page says so and offers
  to remove it. A "What if?" form shows the debt-free date and the interest a
  lump sum would save against the current plan, without saving anything, and the
  result is announced in the page’s live region. The API gains `GET/POST
  /lump-sums`, `PUT/DELETE /lump-sums/:id` and `POST /plan/what-if`; `GET /plan`
  reports what it did with each lump sum (`lumpSums`) when there are any, and the
  data export includes `lumpSums` (an older export without it is unaffected).
  Plans with no lump sums are byte-for-byte what they were. **Migration 037**
  (additive, has a `down`) adds `plugin_debt_payoff.lump_sums` and
  `lump_sum_allocations`, both under forced row-level security. No grant, SDK or
  protocol change.
- **Debt payoff: Custom order.** A third strategy beside snowball and avalanche:
  the extra money goes to your debts in an order you set, skipping any that are
  paid off or left out of the plan. Choose it under "Payoff plan" and a list
  appears with Move up and Move down on every debt (no drag, so it works from a
  keyboard and a screen reader says the new position). The order is saved, is
  the order "Your debts" is listed in, and is included in the data export
  (`sort_order`). The API gains `PUT /debts/order` (the whole list in one
  request) and accepts `custom` as a strategy. Snowball and avalanche plans are
  unchanged. **Migration 036** (additive, has a `down`) allows the new value in
  the strategy check; going back moves anyone on Custom order to avalanche.
- **Undo for a deleted transaction.** Deleting a transaction (or a transfer, both
  sides) now shows a toast with an Undo button. Undo puts it back as it was,
  including its splits, its link to a recurring occurrence and its dismissed
  suggestions, unless an account or category it uses has been deleted since. The
  deleted transaction is kept for `UNDO_TTL_SECONDS` (default 600, which is 10
  minutes; 30 to 3600; `0` turns Undo off). **Migration 039** (additive, has a
  `down`) adds `core.transaction_undo_snapshots`. The API gains
  `POST /api/v1/transaction-undos/:id/restore`. "Erase my data" removes the
  saved copies, and the data export does not include them.

### Changed

- `DELETE /api/v1/transactions/:id` still answers `204` and takes no body, but
  with `?undo=1` it answers `200` with `{ "undo": null | { "id", "expiresAt",
  "kind" } }`. A deleted transaction is now kept for the TTL (default 10 minutes)
  before it is gone for good. Plugin tokens cannot restore.
- **Plugin SDK: `contributes.themes` in the manifest.** A plugin manifest may
  declare colour themes (`id`, `label`, `mode`, and `tokens`). Only a fixed set
  of `--wm-` colour and length tokens is accepted, with plain colour and length
  values: no `url()`, `calc()`, named colour, `;`, braces or unknown field, at
  most 8 themes of at most 16 KiB together. The web app reads and offers them
  (see "Themes from plugins" below).
- **Themes from plugins.** A theme an enabled plugin declares in
  `contributes.themes` now appears in the account menu’s theme switcher, under
  "Plugin themes" beside Light, Dark and System, each marked "Plugin: <plugin
  name>". The app validates every theme again with the plugin SDK’s validator
  before listing it, so a manifest that skipped the API’s check cannot add one
  that does not pass; a bad theme costs only itself. A theme is applied by
  setting its `--wm-` tokens as custom properties on the page (no stylesheet, no
  `style` text, no `url()`), and the light or dark base it was written for. The
  choice is remembered in this browser apart from the Light, Dark or System
  choice, which stays as the previous choice: disabling or removing the plugin
  takes its themes off the open page and returns to that choice. A theme that
  fails a minimum-contrast rule (WCAG 4.5:1 for text pairs, 3:1 for the accent)
  is still listed, flagged "Low contrast", and the menu says which pairs fall
  short while it is in use. At most 24 plugin themes are listed. There is no
  bundled theme plugin and no way to write a theme in the app yet. No API,
  migration, grant, SDK or frame change; the frame’s policy and sandbox are
  untouched, and frames receive the theme as before.
- **Plugin protocol: a frame can ask the host to save a file.** A plugin that
  ships with the app (Wicker Money’s own, never one you add) can send a
  `download` message with a name, a type and the bytes, and the host starts the
  browser’s download and shows "Saved <name> from <plugin>". Only after a click
  or key press in that plugin; txt, csv, json, png, jpg or pdf, at most 5 MiB;
  the host checks the bytes, picks a safe name with the extension that matches
  the checked type, and allows one file per 5 seconds per plugin. Plugins that
  are not bundled are refused (`grant_denied`). The sandbox and the frame’s
  content security policy are unchanged. SDK: `host.download(...)`,
  `DOWNLOAD_TYPES`, `MAX_DOWNLOAD_BYTES` and five new error codes.
- **Plugin notifications: `ctx.notify` now works.** With the `notify`
  permission in its manifest, a plugin shows a short text toast in the host,
  prefixed with the plugin’s name (no callback, no link, no markup), at most 3
  per 10 seconds and 2 visible per plugin. The owner is told which plugins ask
  for it when switching one on.
- **Import CSV: a stage upload is released when you leave.** Starting a new
  upload now replaces your oldest unfinished one instead of refusing, and the
  uploader sends a best-effort `closing` message the frame can answer with
  `upload/abort`. Leaving the page still cannot be relied on to deliver it, so
  the replace-the-oldest rule is what frees the memory.
- **Database: the unused trigram index on transaction merchants is dropped.**
  `ix_transactions_merchant_trgm` (added in migration 015 for `ILIKE '%text%'`
  search) could never be used by the app: it runs under row-level security,
  where `ILIKE`, `LIKE` and `lower()` are not leakproof, so the search always
  read the person’s rows by `user_id` and filtered them. The index only cost
  space (about 46 MB per million transactions) and insert time (about 5%).
  Search results, their order and their speed are unchanged. **Migration 038**
  (has a `down`) drops it; `down` rebuilds it exactly as 015 did. The `pg_trgm`
  extension stays installed. A privileged role that is not subject to
  row-level security could use such an index, which is an option if search ever
  runs outside it.

### Fixed

- Budgets: a refusal on the window or allowance form that belongs to no one field now takes focus and is
  announced, as a field error already did.
- Budgets: categories and accounts are read again when the page becomes visible after being hidden, so a category
  or account added in another tab is offered without reopening the page.
- Budgets: the lines, allowances and "Spent with no budget" tables are named for screen readers (a hidden caption).
- **Import CSV: keyboard focus stays on the button while a request runs.** Check
  for duplicates, Show more, Import and Undo were `disabled` while their request
  ran, which dropped focus to the top of the page. They now use the ui-kit `busy`
  state: still focusable, `aria-disabled`, a second press does nothing and says
  "Still working". Import still really disables when there is nothing to import,
  and Check for duplicates while no account is chosen.
- Budgets: saving a window that starts on the same day as another line for the category now says it overlaps (a
  `409`, with the message beside the form) instead of failing with "Something went wrong." (a `500`).
- Keyboard focus no longer stops on a plugin frame that has nothing to focus (such as the Budget breakdown card): Tab and
  Shift+Tab go on past it.
