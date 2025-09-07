
# DateWrapper

DateWrapper — a tiny, human-friendly, dependency-free wrapper around the native `Date` object.

Adds parsing, formatting, arithmetic, timezone helpers, RFC5545-lite recurrence, business-day calendars, durations, ranges, humanized diffs, ISO week helpers, Temporal interop (when available), and a plugin system — designed for both browser & Node.js (ES2020+ / Node v20+).

---

Why use DateWrapper?

JavaScript `Date` is powerful but awkward: inconsistent parsing, limited formatting, timezone pitfalls, and no built-in recurrence/calendar utilities. DateWrapper keeps the native `Date` under the hood while giving you a compact, chainable, pragmatic API that covers common and advanced date tasks — with no external dependencies.

* Zero external dependencies
* Chainable, ergonomic API
* Works in modern browsers & Node.js v20+
* Small core, extensible via plugins

---

Highlights

* **Flexible parsing:** ISO, strict RFC3339, common formats, and handy natural-language shortcuts (`"now"`, `"today"`, `"tomorrow"`, `"in 3 days"`, `"next monday"`, `"third tuesday of next month"`).
* **Token formatting:** `format('YYYY-MM-DD HH:mm:ss')`.
* **Intl timezone formatting:** `formatWithTimeZone(...)`.
* **Arithmetic & helpers:** `add()`, `subtract()`, `addDays()`, `addMonths()`, `startOf()`, `endOf()`.
* **Recurrence (RFC5545-lite):** `rrule('FREQ=WEEKLY;BYDAY=MO,WE;COUNT=5')`.
* **Business calendar:** `BusinessCalendar`, `addBusinessDays()`, `isBusinessDay()`.
* **Duration & ranges:** `Duration`, `DateRange` (iterate, contains, intersect).
* **Humanized diffs:** `humanizeDiff()` (Intl.RelativeTimeFormat when available).
* **ISO week helpers:** `isoWeek()`, `isoWeekYear()`, `fromIsoWeek()`.
* **Temporal interop:** helpers if `Temporal` exists in the runtime.
* **Plugin system:** `DateWrapper.use()` to extend functionality.
* **Small astronomy helpers:** `moonPhase()`, simple `sunrise()`/`sunset()` stubs.

---

Installation

Browser

<script src="date-wrapper.js"></script>

<!-- Exposes: window.DateWrapper, window.Duration, window.DateRange, window.BusinessCalendar -->

Node (CommonJS)

// If distributed with named exports
const { DateWrapper, Duration, DateRange, BusinessCalendar } = require('./date-wrapper');
// If default export is DateWrapper:
const DateWrapper = require('./date-wrapper');

---

Quick Examples

```js
// Create + format
const d = new DateWrapper('2025-01-01T10:30:00Z');
console.log(d.format('YYYY-MM-DD HH:mm:ss')); // 2025-01-01 10:30:00

// Chainable arithmetic
const next = new DateWrapper('2025-01-01').addDays(5).addMonths(1).startOf('day');
console.log(next.format('YYYY-MM-DD')); // 2025-02-06

// Timezone formatting (Intl)
console.log(d.formatWithTimeZone('en-US', { timeZone: 'America/New_York', dateStyle:'full', timeStyle:'short' }));

// RRULE (RFC5545-lite)
const occ = new DateWrapper('2025-01-01').rrule('FREQ=WEEKLY;BYDAY=MO,WE;COUNT=5').all();

// Business calendar
const cal = DateWrapper.businessCalendar({ holidays: ['2025-12-25'], workweek: [1,2,3,4,5] });
new DateWrapper('2025-12-24').addBusinessDays(2, cal).format('YYYY-MM-DD');

// Duration
const dur = new Duration({ months: 1, days: 3 });
new DateWrapper('2025-01-01').addDuration(dur).format('YYYY-MM-DD');
```

---

API Snapshot

Constructor

* `new DateWrapper(input)` — accepts `Date | number | string | {value:string}`.

Format

* `format(fmt = 'YYYY-MM-DD')`
* `formatWithTimeZone(locale, options)`

Arithmetic

* `add(n, unit)` / `subtract(n, unit)` — units: `millisecond|second|minute|hour|day|week|month|year`
* `addDays`, `addMonths`, `addYears`
* `startOf(unit)` / `endOf(unit)`

Recurrence

* `rrule(rule)` → returns `{ all(cap), next(n) }`

  * Supported RRULE fields (subset): `FREQ, INTERVAL, COUNT, BYDAY, BYMONTHDAY`.

Business Calendar

* `DateWrapper.businessCalendar(opts)` → `BusinessCalendar`
* `addBusinessDays(n, calendar)`, `isBusinessDay(calendar)`

Durations & Ranges

* `Duration` — `new Duration({...})`, `Duration.fromISO('P1M3D')`
* `DateRange` — `new DateRange(start, end)` → `contains()`, `intersect()`, `toArray(step)`

Utilities

* `humanizeDiff(other, opts)`
* `isoWeek()`, `isoWeekYear()`, `DateWrapper.fromIsoWeek(y,w,weekday)`
* `moonPhase()`, `sunrise(lat, lon)`, `sunset(lat, lon)`

---

Caveats & Recommendations

* The RRULE implementation is intentionally lightweight (RFC5545-lite). For full RFC5545 coverage and complex rules, use a dedicated rrule library or a plugin adapter.
* Timezone handling uses `Intl` — good for display and common conversions but not a full tzdb historical engine. For historical timezone accuracy, integrate a timezone database or `Temporal` + tz data.
* Sunrise/sunset and moon calculations are approximations — suitable for casual use, not navigation or astronomy-grade applications.
* Parsing aims to be convenient, not omniscient. For ambiguous formats prefer explicit format strings or standardized ISO/RFC inputs.

---

Contributing

Contributions are welcome! A few guidelines:

1. Open an issue outlining the problem/feature.
2. Create focused pull requests with tests & docs.
3. Keep core small — prefer plugins for niche features (holidays, astronomy, heavy tzdb).
4. Follow existing JSDoc style and write tests for edge cases (leap years, DST boundaries, month-end arithmetic).

---

Support & Contact

Found a bug? Please open an issue with a minimal reproduction. Want a custom plugin or integration? Ping maintainers in the repo.

---

Happy date wrangling! 🗓️💫