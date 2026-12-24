# Subscriptions Space

**Version 1.0.0** · A shareable prompt and spec for building a personal subscription tracker space with your AI assistant.

A clean, minimal, iOS-style tracker that answers three questions at a glance:

1. **How much is due this month?**
2. **When does each subscription renew?**
3. **Where is the money withdrawn from** — which card, or paid in-app?

## Screenshots

Mockup data only — generic services and sample amounts, no real subscriptions.

| Calendar & monthly total | Upcoming, Needs checking & totals |
| --- | --- |
| ![Calendar view](assets/screenshot-calendar.png) | ![Upcoming view](assets/screenshot-upcoming.png) |

## How to use

1. Open [`PROMPT.md`](PROMPT.md) and copy the prompt.
2. Paste it to your AI assistant (built and tested with Muse) and ask it to create the space.
3. Add your subscriptions in the space, or just tell your assistant in chat:
   *"add Netflix 79 SAR on the 17th, paid from my Visa"*.

No sample data is included — your space starts empty and only ever holds your own subscriptions.

## Design

- Clean minimal iOS look: white/off-white background, rounded cards, lots of whitespace, black primary text, gray secondary text, mobile-first.
- **Hero total:** a large bold amount due in the displayed month, with a subtitle like "Due in January", computed live from real subscriptions.
- **Spiral calendar:** a notebook-style monthly calendar card with binder rings along the top edge, previous/next month chevrons, Mon–Sun header, and adjacent-month days grayed out. Renewal days show a small rounded app-icon-style colored tile for the service, with the day number as a tiny badge. Tapping a day filters to that day's renewals.
- **Upcoming list:** sortable by date, amount, or name. Each row shows the icon tile, service name, renewal date (e.g. "Monday, Jan 18"), and amount right-aligned. Tapping a row opens edit.

## Features (v1)

- Add / edit / delete subscriptions, saved permanently.
- Fields: name, amount, currency (USD, SAR, and others), billing cycle (weekly / monthly / quarterly / yearly), next renewal date, category, notes, tile color/letter.
- Popular-service presets (Netflix, Spotify, Shahid, …) for quick adding.
- **"Paid from" tracking:** every subscription records where it is withdrawn from — a named card (e.g. "Visa ••1234"), Apple / in-app purchase, PayPal, bank account, or "To check" (the default). Rows show a "Payment source to check" badge until verified, with a count of how many still need checking and filter chips by payment source.
- **Needs checking:** subscriptions with no confirmed renewal date yet sit in a separate section, off the calendar and out of all totals, until a date is set.
- Renewal dates roll forward automatically by billing cycle; the calendar, hero total, and Upcoming list always reflect real occurrences in the displayed month.
- Monthly-equivalent and yearly totals.
- Add or update subscriptions from chat, not only in the space UI.
- Glanceable widget view: this month's total and the next upcoming renewal.

## Data model

Each subscription:

| Field | Type | Notes |
| --- | --- | --- |
| `name` | string | e.g. "Netflix" |
| `amount` | number | e.g. `79` |
| `currency` | string | ISO code, e.g. `SAR`, `USD` |
| `cycle` | enum | `weekly` · `monthly` · `quarterly` · `yearly` |
| `nextRenewal` | date \| null | `null` = date still to confirm (Needs checking) |
| `paymentSource` | string | Named card, `Apple / in-app purchase`, `PayPal`, `Bank account`, or `To check` |
| `category` | string? | e.g. "Entertainment", "Telecom" |
| `notes` | string? | Free text |
| `color` / `icon` | string | Tile color (`#rrggbb`) and 1–2 character letter |

## Versioning

This repo is versioned so the prompt can improve over time without breaking what already works:

- **v1.0.0** — first public version (see [`CHANGELOG.md`](CHANGELOG.md)).
- Future changes bump the version in this README and add a changelog entry describing what changed, so anyone who built from an earlier version can ask their assistant to apply just the update.

## Sharing

Share this repo link with friends; they copy the prompt from [`PROMPT.md`](PROMPT.md) and build their own private space. Nothing personal is stored here.
