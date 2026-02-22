# Subscription Tracker Web App Requirements

## Build Execution Protocol (Required)

1. The agent must build the project in sequential milestone order:
   1. Data Layer
   2. Derived Logic
   3. CRUD UI
   4. Ordering
   5. Currency
   6. Notifications
2. The agent must complete the current milestone before starting the next milestone.
3. The agent must complete each task and sub-task in order within the current milestone.
4. The agent must validate each completed task and sub-task before proceeding.
5. The agent must verify the milestone "Done Means" checklist before moving to the next milestone.
6. The agent must not skip validation, combine milestones, or defer required checks.
7. If a task or milestone fails validation, the agent must fix it and re-validate before continuing.


## 1. Goal
Build a single-page web app to track subscriptions across three lifecycle types:
- **Trial**: non-recurring, auto-expires
- **Fixed-term**: non-recurring, explicit end date
- **Recurring**: renews on interval until cancelled

The app must support countdowns, dual-currency display, browser notifications, drag-and-drop ordering, and local persistence.

## 2. Non-Negotiables
- Single-page app (no page navigation for core flows)
- No emojis anywhere in UI
- Use Lucide icons only
- Expired items stay visible until manually deleted
- Persist JSON-safe values only (no raw `Date` objects)
- Derive status/countdowns at runtime (do not persist derived values)

## 3. Data Model (Persisted)

```ts
type SubscriptionType = "trial" | "fixed" | "recurring";
type BillingInterval = "weekly" | "monthly" | "quarterly" | "biannual" | "annual" | "custom";

type ISODate = string;      // YYYY-MM-DD
type ISODateTime = string;  // ISO timestamp

interface Subscription {
  id: string; // UUID v4

  // Identity
  name: string;
  notes?: string;

  // Cost
  cost: number; // >= 0
  originalCurrency: string; // ISO 4217

  // Lifecycle
  type: SubscriptionType;
  isRecurring: boolean; // must match type
  billingInterval?: BillingInterval; // required for recurring
  intervalDays?: number; // required if billingInterval === "custom"

  // Dates
  startDateISO: ISODate;
  endDateISO?: ISODate; // required for trial/fixed
  cancelledAtISO?: ISODateTime; // recurring only; stops future renewals after current paid cycle

  // Notifications
  notificationDays: number[]; // e.g. [0,1,3,7]
  notificationDismissals?: Record<string, boolean>; // triggerKey -> dismissed/fired

  // Ordering + metadata
  orderIndex: number;
  createdAtISO: ISODateTime;
  updatedAtISO: ISODateTime;
  schemaVersion: number;
}

interface UserSettings {
  displayCurrency: string; // ISO 4217
  supportedCurrencies: string[];

  // Exchange rate cache
  exchangeRatesBase: string; // e.g. "USD"
  exchangeRates: Record<string, number>; // rates relative to base
  ratesUpdatedAtISO?: ISODateTime;

  // UI/notifications
  notificationPermission: "default" | "granted" | "denied";
  showExpiredAtTop: boolean;
  staleRatesWarningDismissedAtISO?: ISODateTime;

  schemaVersion: number;
}

interface AppState {
  subscriptions: Subscription[];
  settings: UserSettings;
  ui: {
    lastOpenedModal?: "create" | "edit" | "settings" | null;
  };
  schemaVersion: number;
}
```

## 4. Derived Logic (Do Not Persist)
Compute at runtime only:
- `status` (`active` | `expired`)
- `nextBillingDate`
- `countdownDisplay`
- `convertedCost`
- `monthlyEquivalent`
- `yearlyEquivalent`
- `isRateStale`
- `isDueForNotification`

### 4.1 Status Rules
1. **Recurring**
   - If `cancelledAtISO` is not set: `active`
   - If `cancelledAtISO` is set: remain `active` until current paid cycle ends, then `expired`
2. **Trial / Fixed**
   - `endDateISO` is required
   - Expire at **end of local day** on `endDateISO`
3. Manual cancel on recurring means **do not renew next cycle**, not immediate expiry

## 5. Date and Billing Calculations
Use a single date library (recommended: `date-fns`) and local timezone for display.

### 5.1 Persistence Rules
- Persist date-only fields as `YYYY-MM-DD`
- Persist timestamps as ISO datetime strings
- Parse on load, never store JS `Date` instances in localStorage

### 5.2 Next Billing Date (Recurring)
Roll forward from `startDateISO` by interval until date is in the future.

Interval mapping:
- weekly: +1 week
- monthly: +1 month
- quarterly: +3 months
- biannual: +6 months
- annual: +1 year
- custom: +`intervalDays` days

### 5.3 Final Paid-Through Date (Cancelled Recurring)
When `cancelledAtISO` exists:
- Generate recurrence dates
- Find first occurrence strictly after `cancelledAtISO`
- That is the final paid-through boundary
- Expire after that boundary

### 5.4 Countdown Format
- `>30 days`: months + days
- `1-30 days`: days + hours
- `<24h`: `Xh Ym`
- Expired: `EXPIRED`

## 6. Currency Conversion
### 6.1 Card Display
Show both:
- Original amount (primary)
- Converted amount in selected display currency (secondary)

### 6.2 Conversion Rules
Use one cached base currency (recommended `USD`).

If original currency differs from display currency:
1. Convert original -> base (if needed)
2. Convert base -> display

### 6.3 Rate Refresh and Fallback
- Refresh on first app load of each local calendar day
- If fetch fails and cache exists: use cache + show stale-rate warning
- If fetch fails and no cache: show original amounts only; disable converted totals
- Rates provider must be configurable (do not hardcode a single API)

## 7. Notification System (Browser, MVP)
### 7.1 Permission Flow
Request notification permission only when:
- User enables notifications, or
- User saves a subscription with notification offsets

Do not prompt on first app visit.

### 7.2 Trigger Logic
For each active subscription, target date is:
- Recurring: next billing date
- Trial/Fixed: end date

For each offset `N` in `notificationDays`:
- Trigger date = target date minus `N` days
- Default trigger time = 9:00 AM local
- If same day and 9:00 AM already passed, trigger on next periodic check

### 7.3 Dedupe Keys
Use deterministic key per event:
`{subId}:{targetDate}:{daysBefore}`

Store fired/dismissed state in `notificationDismissals`.

### 7.4 Delivery Behavior
- App open: in-app toast + browser notification (if granted)
- PWA/service worker: best-effort periodic checks only
- No guaranteed delivery when browser is fully closed without backend push

## 8. UI Requirements
## 8.1 Layout (SPA)
- Header: app name/logo, converted total, Settings button
- Dashboard summary: monthly burn, yearly projection, active count, expired count
- Scrollable subscription list
- Floating action button (Lucide `Plus`)

## 8.2 Empty State
- Lucide `PlusCircle`
- Title: `Track your first subscription`
- Subtitle: `Manage trials, monthly tools, and annual renewals in one place`
- Subtle accent background
- No emojis

## 8.3 Subscription Card Fields
Each card must show:
- Drag handle (Lucide `GripVertical`)
- Order number
- Name
- Countdown / `EXPIRED`
- Cost (original + converted)
- Start date
- End date or next billing date
- Notification summary
- Edit and Delete actions
- Optional action for expired trial/fixed: Renew or Convert to Paid

## 8.4 Expired Styling
- Muted/grayscale styling
- Readable text
- Neutral `EXPIRED` badge (not aggressive red)

## 8.5 Modal Form
Required fields:
- Name
- Cost (`>= 0`)
- Original currency
- Start date
- Type (`trial` / `fixed` / `recurring`)

Conditional fields:
- Recurring: billing interval; `intervalDays` if custom
- Trial/Fixed: `endDateISO` or duration (duration converts to end date)

Other fields:
- Notification offsets (multi-select)
- Save / Cancel

Validation:
- End date must be after start date (trial/fixed)
- `intervalDays > 0` when custom interval
- `isRecurring` must match `type`
- Warn on likely duplicates, but allow save

## 9. Sorting and Ordering
### 9.1 Default Sort
Sort by tuple: `(statusBucket, orderIndex)`

- `statusBucket = 0` for active, `1` for expired by default
- If `showExpiredAtTop = true`, reverse bucket priority

### 9.2 Ordering Rule
Never overwrite `orderIndex` when status changes. Status bucketing is visual only.

## 10. Dashboard Calculations
### 10.1 Monthly Burn Rate (Recurring Only)
Compute recurring subscriptions as monthly equivalents:
- weekly: `cost * 52 / 12`
- monthly: `cost`
- quarterly: `cost / 3`
- biannual: `cost / 6`
- annual: `cost / 12`
- custom: `cost * 30.4375 / intervalDays`

**Do not include trial/fixed items** in monthly burn rate.

### 10.2 Yearly Projection
- `monthlyBurnRate * 12` (recurring only)
- Optional separate metric: `Scheduled non-recurring total`

## 11. Persistence and Migration
### 11.1 localStorage
- Key: `subtracker_v2`
- Persist whole `AppState` JSON
- Debounce writes (recommended 300ms)

### 11.2 Migration (v1 -> v2)
If legacy data exists:
- Convert all date fields to ISO strings
- Infer `type`
  - `isRecurring=true` -> `recurring`
  - else -> `fixed` (default) unless explicitly trial
- Move old rate cache into `exchangeRatesBase` + `exchangeRates`
- Add missing fields with defaults
- Save into `subtracker_v2`

## 12. Edge Cases
1. **Month-end recurrence**
   - Accept date library behavior (e.g., Jan 31 -> Feb 28/29)
2. **Zero-cost subscriptions**
   - Allowed
3. **Missing conversion rate for one currency**
   - Show original amount only for that item
   - Exclude that item from converted dashboard totals and show warning count
4. **Cost edited mid-cycle**
   - Applies to future projections only (no billing history in MVP)
5. **Duplicates**
   - Warn on exact match of normalized name + start date + cost + currency
6. **Timezone boundaries**
   - End dates expire at local end-of-day
   - Notifications evaluated in local timezone

## 13. Tech Stack (MVP)
Recommended:
- React
- Tailwind CSS
- Lucide icons
- date-fns
- localStorage
- Drag-and-drop (native HTML5 API or sortable library)
- PWA manifest + service worker (best-effort notification support)

Vanilla JS is allowed, but React is preferred for state and derived UI logic.

## 14. Build Acceptance Criteria (High-Level)
The MVP is complete when it can:
1. Create, edit, delete, and reorder subscriptions
2. Correctly handle trial/fixed/recurring lifecycle logic
3. Derive countdowns and expired states correctly across reloads
4. Persist data to localStorage and reload without corruption
5. Show dual-currency amounts with cached rate fallback behavior
6. Trigger deduplicated reminders while app is open (and best-effort via PWA checks)