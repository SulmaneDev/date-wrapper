# CHANGELOG

All notable changes to this project will be documented in this file.

> Format: \[semver] — date (YYYY-MM-DD).

---

\[Unreleased] — 2025-09-07

* ✨ Planning: roadmap items and API stability notes added for upcoming releases.
* 🧹 Minor docs & example expansions.

---

\[v0.3.1] — 2025-09-07

* 🐞 Fix: Defensive parsing improvements for ambiguous `DD/MM/YYYY` vs `MM/DD/YYYY` patterns.
* 📝 Docs: Clarified timezone caveats and added examples for `formatWithTimeZone`.
* 🧪 Tests: Added a few edge-case tests for month-end arithmetic (internal).

---

\[v0.3.0] — 2025-09-02

* ✨ New: `humanizeDiff()` — human friendly relative time strings (uses `Intl.RelativeTimeFormat` when available).
* ✨ New: `moonPhase()` — crude moon phase fraction (0..1).
* ✨ New: `sunrise(lat, lon)` / `sunset(lat, lon)` — simple approximate stubs.
* ✨ New: plugin system — `DateWrapper.use(plugin)` to extend the core safely.
* 🔁 Improved: `rrule()` expanded to support `BYDAY` & `BYMONTHDAY` cases more robustly.
* 🔧 Internal: Performance improvements to `Intl` usage and minor memoization.

---

\[v0.2.0] — 2025-08-25

* ✨ Major: Added RFC5545-lite recurrence generator (`rrule` subset).
* ✨ Major: Business calendar engine — `BusinessCalendar`, `addBusinessDays()`, `isBusinessDay()`.
* ✨ Major: `Duration` and `DateRange` objects — add, serialize, iterate ranges.
* ✨ Added ISO week helpers: `isoWeek()`, `isoWeekYear()`, `fromIsoWeek()`.
* 🧭 Timezone: Introduced `formatWithTimeZone()` wrapper for `Intl.DateTimeFormat`.
* 🧩 API: Chainable arithmetic preserved (`add`, `subtract`, `startOf`, `endOf`).

---

\[v0.1.0] — 2025-08-10

* 🚀 Initial release: `DateWrapper` core

  * Flexible parsing (ISO + light NL),
  * Token-based `format()` API,
  * Basic arithmetic helpers and chainability,
  * Defensive design and JSDoc types,
  * Cross-env support (browser & Node.js).

---

Notes & Migration

* `rrule` is intentionally a **light** subset. If you relied on full RFC5545 semantics (e.g. complex `BYSETPOS`, timezone-correct recurrences across DST changes), consider using a dedicated rrule library or writing a plugin adapter.
* Timezone conversions that require full historical tzdb support should rely on `Temporal` or external tz databases; `DateWrapper` focuses on pragmatic display & common conversions via `Intl`.
* Breaking changes: none expected in the `v0.3.x` maintenance line — API stabilization is ongoing; please pin the version or vendor the file for production use.

---

Thanks for using DateWrapper — if this saved you time, a star ⭐ in your repo is appreciated. If not, open an issue and we’ll try to help.
