# Subscription Tracker Web App - Build Sequence (AI Agent)

## Execution Rules (Apply to All Milestones)

1. Build milestones in the order listed (Milestone 1 → 6).
2. Complete and validate all tasks in the current milestone before starting the next.
3. Complete and validate tasks and sub-tasks in numerical order.
4. Keep derived logic separate from UI and storage layers.
5. Persist only source-of-truth state (never persist derived values).
6. Store dates as ISO strings only.
7. Validate and normalize all loaded, migrated, or external data before use.
8. Prefer pure functions for all computed values.

---

## Milestone 1: Data Layer (Models, Storage, Migration)

### Objective
Implement a reliable persistence layer for `AppState` in `localStorage`, including schema defaults and migration support.

### Tasks

1. **Define data contracts**
   1.1 Create types/interfaces for `Subscription`, `UserSettings`, and `AppState`.
   1.2 Ensure all date fields are strings in ISO format.
   1.3 Ensure persisted fields include only source-of-truth data.

2. **Implement storage module**
   2.1 Create `getDefaultAppState()`.
   2.2 Create `loadAppState()`.
   2.3 Create `saveAppState(state)`.
   2.4 Persist to `localStorage` key `subtracker_v2`.
   2.5 Debounce writes (300ms).

3. **Implement migration from legacy storage**
   3.1 Detect legacy storage key(s).
   3.2 Convert legacy date fields to ISO strings.
   3.3 Infer subscription `type` (`trial` / `fixed` / `recurring`).
   3.4 Normalize exchange-rate cache fields (`exchangeRatesBase`, `exchangeRates`).
   3.5 Backfill missing fields with defaults.
   3.6 Save migrated result into v2 storage key.

4. **Implement runtime normalization and validation**
   4.1 Validate required fields on load.
   4.2 Validate arrays and object shapes.
   4.3 Repair invalid values when safe.
   4.4 Skip irreparable records without crashing app load.
   4.5 Ensure no raw `Date` objects are persisted.

### Done Means
- [ ] Default state loads correctly when storage is empty
- [ ] Persisted state reloads without data loss
- [ ] Stored data is JSON-safe only
- [ ] Legacy v1 data migrates to valid v2 shape
- [ ] Invalid records do not crash app load
- [ ] Writes are debounced

---

## Milestone 2: Derived Logic (Status, Dates, Countdowns, Dashboard Math)

### Objective
Implement all computed business logic as pure functions.

### Tasks

1. **Create derived logic module**
   1.1 Create a domain module (for example `domain/derived.ts`).
   1.2 Keep all functions pure (no storage/UI side effects).

2. **Implement subscription lifecycle logic**
   2.1 Implement `getSubscriptionStatus(sub, now)`.
   2.2 Implement `getNextBillingDate(sub, now)` for recurring subscriptions.
   2.3 Implement `getFinalPaidThroughDate(sub)` for cancelled recurring subscriptions.
   2.4 Implement `getTargetDate(sub, now)` for countdowns and notifications.

3. **Implement date behavior**
   3.1 Parse ISO date-only and ISO datetime values correctly.
   3.2 Apply local end-of-day expiry for `endDateISO`.
   3.3 Implement interval roll-forward for:
   - weekly
   - monthly
   - quarterly
   - biannual
   - annual
   - custom (`intervalDays`)
   3.4 Use consistent month-end behavior from the selected date library.

4. **Implement countdown formatting**
   4.1 Implement `formatCountdown(targetDate, now)`.
   4.2 Support required outputs:
   - `>30 days`: months + days
   - `1-30 days`: days + hours
   - `<24h`: `Xh Ym`
   - expired: `EXPIRED`

5. **Implement dashboard calculations**
   5.1 Implement `getMonthlyEquivalent(sub)`.
   5.2 Implement `getMonthlyBurnRate(subs)` (recurring only).
   5.3 Implement `getYearlyProjection(subs)` (recurring only).
   5.4 Implement active/expired counts.

### Done Means
- [ ] Trial/fixed subscriptions expire at local end-of-day of `endDateISO`
- [ ] Recurring subscriptions compute next billing date correctly
- [ ] Cancelled recurring remains active through current paid cycle, then expires
- [ ] Countdown formatting matches all required states
- [ ] Monthly burn excludes trial/fixed subscriptions
- [ ] Yearly projection equals monthly burn × 12
- [ ] All logic functions are pure (no UI/state side effects)

---

## Milestone 3: CRUD UI (Create, Edit, Delete, Display)

### Objective
Build the single-page UI for subscription management using the data and derived logic layers.

### Tasks

1. **Build core layout**
   1.1 Add header with app name/logo.
   1.2 Add total spend display (converted total placeholder allowed initially).
   1.3 Add settings button.
   1.4 Add dashboard summary cards.
   1.5 Add scrollable subscription list container.
   1.6 Add floating action button to open create modal.
   1.7 Add empty state (no emojis).

2. **Build subscription card UI**
   2.1 Render drag handle placeholder.
   2.2 Render order number.
   2.3 Render subscription name.
   2.4 Render countdown or `EXPIRED`.
   2.5 Render original cost (converted cost may be placeholder until Milestone 5).
   2.6 Render start date.
   2.7 Render end date or next billing date.
   2.8 Render notification summary.
   2.9 Render Edit/Delete actions.

3. **Build modal form (create/edit)**
   3.1 Implement create mode.
   3.2 Implement edit mode.
   3.3 Add required field validation.
   3.4 Validate `cost >= 0`.
   3.5 Validate `endDate > startDate` for trial/fixed.
   3.6 Validate `intervalDays > 0` for custom recurring.
   3.7 Validate field combinations for selected `type`.
   3.8 Add duplicate warning (warn only, do not block save).
   3.9 Add Save/Cancel actions.

4. **Wire state updates**
   4.1 Connect create action to app state.
   4.2 Connect edit action to app state.
   4.3 Connect delete action to app state.
   4.4 Persist changes through storage layer.
   4.5 Re-render list and dashboard using derived logic outputs.

### Done Means
- [ ] Can create `trial`, `fixed`, and `recurring` subscriptions
- [ ] Can edit any subscription
- [ ] Can delete any subscription
- [ ] Invalid saves are blocked by validation
- [ ] Duplicate warning is shown but save is allowed
- [ ] UI updates immediately after CRUD actions
- [ ] Empty state appears only when list is empty

---

## Milestone 4: Ordering (Sorting + Drag and Drop)

### Objective
Implement stable ordering with status buckets and drag-and-drop.

### Tasks

1. **Implement sorting**
   1.1 Render list sorted by `(statusBucket, orderIndex)`.
   1.2 Respect `showExpiredAtTop` setting.
   1.3 Do not overwrite `orderIndex` when status changes.

2. **Implement drag and drop**
   2.1 Add DnD support (native or library).
   2.2 Enable reordering in the visible list.
   2.3 Recalculate `orderIndex` deterministically after drop.
   2.4 Persist reordered state.

3. **Validate ordering stability**
   3.1 Preserve ordering across reloads.
   3.2 Preserve ordering intent when subscriptions move between active/expired buckets.
   3.3 Confirm ordering does not break CRUD or derived displays.

### Done Means
- [ ] List sorts by status bucket + `orderIndex`
- [ ] `showExpiredAtTop` changes bucket priority only
- [ ] Drag-and-drop updates `orderIndex` and persists
- [ ] Expiration status changes do not scramble ordering
- [ ] Ordering changes do not break CRUD or derived displays

---

## Milestone 5: Currency (Rates Cache, Conversion, Fallbacks)

### Objective
Implement dual-currency display with cached exchange rates and fallback behavior.

### Tasks

1. **Implement settings and rate cache**
   1.1 Support settings fields:
   - `displayCurrency`
   - `supportedCurrencies`
   - `exchangeRatesBase`
   - `exchangeRates`
   - `ratesUpdatedAtISO`
   1.2 Build rate service with configurable provider endpoint.
   1.3 Refresh rates on first app load of each local calendar day.

2. **Implement conversion logic**
   2.1 Convert original currency to base (if needed).
   2.2 Convert base currency to display currency.
   2.3 Bypass conversion when original currency equals display currency.
   2.4 Handle missing rates per item without failing unrelated items.

3. **Integrate currency UI**
   3.1 Show original and converted amount on each card.
   3.2 Use converted amounts in dashboard totals where available.
   3.3 Show stale-rates warning when using old cache.
   3.4 If no cache and fetch fails, show original amounts only.
   3.5 If no cache and fetch fails, disable converted totals.

### Done Means
- [ ] Rates cache includes explicit `exchangeRatesBase`
- [ ] Rates refresh once per local calendar day
- [ ] Card displays dual-currency amounts when rates are available
- [ ] Same-currency items bypass conversion
- [ ] Missing rate affects only the impacted item
- [ ] Stale cache is used with warning when refresh fails
- [ ] Converted totals are disabled cleanly when no rates are available

---

## Milestone 6: Notifications (Permissions, Trigger Checks, Dedupe)

### Objective
Implement browser-based reminders with deterministic trigger checks and deduplication.

### Tasks

1. **Implement permission flow**
   1.1 Request notification permission only when user enables notifications, or when a subscription is saved with notification offsets.
   1.2 Persist notification permission state in settings.
   1.3 Do not request permission on first app visit.

2. **Implement trigger engine**
   2.1 Determine target date per active subscription:
   - recurring: next billing date
   - trial/fixed: end date
   2.2 For each `notificationDays` offset, compute trigger date/time (default 9:00 AM local).
   2.3 If same-day 9:00 AM has passed, trigger on next periodic check.
   2.4 Generate dedupe key: `{subId}:{targetDate}:{daysBefore}`.

3. **Implement delivery and persistence**
   3.1 Run periodic trigger checks while app is open.
   3.2 Show in-app toast on trigger.
   3.3 Show browser notification on trigger when permission is granted.
   3.4 Persist fired/dismissed state in `notificationDismissals`.
   3.5 Optionally add best-effort PWA/service-worker support.

### Done Means
- [ ] Permission prompt is not shown on first visit
- [ ] Triggers use recurring next billing date or trial/fixed end date correctly
- [ ] Notification offsets generate correct trigger dates
- [ ] Dedupe keys prevent duplicate notifications for same event instance
- [ ] Fired/dismissed state persists across reloads
- [ ] In-app toast works while app is open
- [ ] Browser notifications work when permission is granted
- [ ] Notification behavior remains best-effort only
