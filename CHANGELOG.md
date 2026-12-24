# Changelog

All notable changes to the Subscriptions Space prompt and spec are recorded here.
Versions follow [Semantic Versioning](https://semver.org/): breaking changes bump
the major version, new features the minor, fixes the patch.

## [1.0.0] — 2026-12-24

First public version, shared so friends can build their own space from the prompt.

### Included

- Minimal iOS-style layout: hero total due in the displayed month, spiral-notebook
  calendar with service tiles on renewal days, and a sortable Upcoming list.
- Add / edit / delete with permanent storage; popular-service presets; starts empty.
- Amount, currency (incl. SAR and USD), weekly/monthly/quarterly/yearly cycles,
  category, notes, tile color/letter.
- "Paid from" payment-source tracking (named card, Apple / in-app purchase, PayPal,
  bank account, or "To check") with badges, a to-check count, and filter chips.
- "Needs checking" section for subscriptions without a confirmed renewal date,
  excluded from the calendar and totals until a date is set.
- Automatic renewal roll-forward, monthly-equivalent and yearly totals.
- Chat actions to add/update subscriptions by message, and a glanceable widget view.

### Updating from v1

When a newer version is published, copy the new prompt (or just the changelog
entry) to your assistant and ask it to update your existing space — your saved
subscriptions stay untouched.
