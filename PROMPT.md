# Prompt — Create a Subscriptions tracker space

**Version 1.0.0**

Copy everything inside the code block and paste it to your AI assistant.

```text
Create a subscription tracker space for me called "Subscriptions", designed like a clean minimal iOS app: white/off-white background, rounded cards, lots of whitespace, black primary text, gray secondary text, mobile-first.

Layout, top to bottom:
1. Header with "Subscriptions" as a centered title.
2. Hero: a large bold total amount (e.g. $73.96) with a smaller gray subtitle "Due in January". This total is computed live from my actual subscriptions due in the displayed month.
3. A spiral-notebook style monthly calendar card, with small binder rings along the top edge. Month + year title with previous/next chevrons, Mon–Sun weekday header, adjacent-month days grayed out. On days with a renewal, show a small rounded app-icon-style colored tile for that service with the day number as a tiny badge. Tapping a day filters to that day's renewals.
4. An "Upcoming" section with a sort pill (by date, amount, or name). Each row: rounded icon tile, service name, renewal date like "Monday, Jan 18", and the amount right-aligned. Tapping a row opens edit.

Features:
- Start empty with a friendly empty state and an obvious + Add button, including popular-service presets (Netflix, Spotify, Shahid, etc.). No sample data.
- Add / edit / delete subscriptions, saved permanently. Fields: name, amount, currency (USD, SAR, and others), billing cycle (weekly / monthly / quarterly / yearly), next renewal date, category, notes, and tile color/letter.
- A "Paid from" field on every subscription showing where the money is withdrawn from: a named card (free text, e.g. "Visa ••1234"), Apple / in-app purchase, PayPal, bank account, or "To check" (the default). Show it on each row with a "Payment source to check" badge until verified, a count of how many still need checking, and filter chips by payment source.
- Allow subscriptions with no renewal date yet (date still to confirm). Those sit in a "Needs checking" section, off the calendar and out of all totals, until a date is set.
- Renewal dates roll forward automatically by billing cycle when they pass, and the calendar, hero total, and Upcoming list always reflect the real occurrences in the displayed month.
- Show a monthly-equivalent total and a yearly total.
- Let me also add or update subscriptions just by telling you in chat, e.g. "add Netflix 79 SAR on the 17th, paid from my Visa".
- Include a glanceable widget view showing this month's total and the next upcoming renewal.
```

## After it builds

Send your assistant your subscriptions, one per line, like:

```text
Netflix 79 SAR monthly on the 17th
Airtable $240 yearly on Jan 7
iCloud $29.99 monthly (date to check)
```

Anything without a confirmed date or payment source lands in "Needs checking" / "To check" until you verify it.
