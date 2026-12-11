# Antigone — design

A static PWA, hosted on GitHub Pages, that lists appointments from one or more Google Calendars and tracks each one through four stages.

## Stages

| Colour | Meaning |
| --- | --- |
| Red | Not started |
| Orange | Notes written |
| Yellow | Invoiced |
| Green | Complete: rebooked, or finished without rebooking |

The colour is the furthest stage reached **in order**. An entry that is rebooked but not invoiced stays orange; as soon as it is invoiced it goes straight to green. An entry with open tasks can't go green: it stays yellow until every task is ticked.

## Storage

All state lives on the Google Calendar event, in `extendedProperties.private`. There is no backend. The only local storage is an IndexedDB cache of events and a queue of edits made while disconnected.

| Key | Value |
| --- | --- |
| `ag_notes` | `"1"` once notes are written (the notes themselves live in a separate app) |
| `ag_invoiced` | ISO timestamp when invoiced or marked paid |
| `ag_rebooked` | ID of the follow-up event |
| `ag_done` | `"1"` if completed without rebooking |
| `ag_hidden` | `"1"` if dismissed from the list |
| `ag_client` | Client key (normalised event title) |
| `ag_payLink` | The client's reusable SumUp payment link |
| `ag_task_<id>` | One per task: `"0"` or `"1"` (done) then the text, up to 1000 characters. `<id>` is the base-36 time it was added |
| `ag_paidBy` | `link`, `cash` or `transfer` |
| `ag_cash` | Legacy `"1"` for cash, from before `ag_paidBy`; still read |

Google rejects a `null` value in a patch with 400 "Required", and a patch can't remove a key, so clearing a property writes an empty string, which the app reads as absent.

Queued edits upload before each refresh. An edit Google refuses with a 400 can never succeed, so it is discarded and the reason shown, rather than blocking every sync behind it.

## Clients and payment links

SumUp's API has no payment-link or invoice endpoints, and its hosted checkouts expire after 30 minutes. So each client gets a reusable payment link created in the SumUp app, pasted into Antigone once.

A client is identified by event title. When invoicing, the link is taken from the event, or from any other event with the same client key. Rebooking copies it onto the new event.

The invoice dialog offers three methods: SumUp, Cash and Bank transfer. It opens on the method used for the client's most recently invoiced appointment, or SumUp for a new client. The link field shows only for SumUp. A SumUp invoice opens the device share sheet with the link and marks the event invoiced once shared. Cash and transfer mark it invoiced straight away, and the card's step reads "Cash" or "Transfer". Payment itself is not tracked.

## Rebooking

Creates a new event on the same calendar with the same title and duration at a chosen date and time. The original records the new event's ID. Rebooking needs a live connection; other edits queue offline.

The rebook dialog can instead **complete without rebooking**, which counts as green and works offline. The card's step then reads "Done".

## Connection

Google's browser-only sign-in gives one-hour tokens with no refresh. Sign-in is a full-page redirect rather than a popup, because popups don't return reliably from iOS Home Screen apps. Targets are iPhone, iPad and laptop. A banner shows the connection state:

- **Green** — connected and live. Shown for two seconds, then it collapses away; no banner means connected. It stays up while edits are queued or after an error.
- **Amber** — offline; showing cached data, last sync time, and queued edits.
- **Red** — signed out or token expired; a Reconnect button.

Refresh lives in the app bar, beside Settings, while connected.

## Tasks

Any entry can carry a checklist of tasks, added and ticked on the card. Tasks belong to that appointment only: rebooking doesn't copy them. Each task is its own key, so edits from two devices merge, and no single value nears Google's 1024-character limit. Removing a task asks first.

## Reports

The chart button in the app bar opens a report for a period: the UK tax year (6 April to 5 April) by default, or a calendar month, stepping back with arrows. It shows clients seen (distinct) and appointments, payment method, and rebooked versus not. Only appointments that have already started count, and hidden ones are left out.

A tax year reaches past the 90-day cache, so the report fetches its period from Google when opened, with queued edits applied. Offline it falls back to saved appointments and says so.

## Entries

All entries in the window (90 days back, 90 days ahead) from the selected calendars are shown in date order. Completed (green) entries are hidden by default, and any entry can be dismissed; a Settings toggle reveals both. Status filter chips narrow the list further. Settings also holds calendar selection.

## Look

iOS-style, since it runs on iPhone, iPad and Mac: system font, grouped grey background, tint-blue controls. Cards are neutral; each stage shows as a thick left edge in the system red, orange, yellow or green, plus a tinted label and done-step buttons. Full colour fills were tried and were too loud, especially in dark mode. Material 3 was tried too and felt out of place on Apple devices.

Light and dark follow the device, or can be forced in Settings.
