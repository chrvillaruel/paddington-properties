# Paddington Properties CRM: clickable prototype

A front-end prototype of the CRM in the project spec, laid out like Zoho CRM.

## What's real and what's sample

- **Real (from paddingtonproperties.ca, the project sites and public listings):** company details; Cameron (Albion, Maple Ridge, 37 single-family homes, 6 to 7 bed with a legal suite, 2 or 3 car garage, lots about 6,000 sq ft, show home at 11018 243B Street, move-in ready); Gordon Square (Willoughby Heights, Langley, 32 homes: 21 townhomes and 11 duplexes, 3 and 4 bed, move-in ready); Regent Place (West Clayton, Surrey, 79 townhomes, 3 and 4 bed, coming soon); Fletcher (12229 228th Street, Maple Ridge, 17 townhomes, 3 bed, coming soon).
- **Realistic but not confirmed:** prices for each home (Cameron uses the public $1.85M to $2.0M range; the others are estimates), sizes per unit, which homes are sold, and the deposit structure (5% after the 7-day rescission period for move-in ready homes).
- **Fictional:** every person, phone number and email, so the demo is safe to share. Burke Mountain is listed on Paddington's site without details, so it isn't in the prototype yet.

## Lead stages

Four things used to share one Stage field (Spark style). They are now separate:

| Field | Values | Meaning |
| --- | --- | --- |
| **Stage** (buyer journey) | New, Contacted, Engaged, Appointment set, Toured, Worksheet or offer, Under contract, Firm, Closed, Lost | Where the buyer is. Under contract, Firm and Closed follow the DocuSign contract automatically. Lost always records a reason. |
| **Rating** (how soon) | A 0 to 30 days, B 1 to 3 months, C 3 to 12 months, D 12+ months | The old A to D grades, kept as their own field so a buyer can be "Toured, B". |
| **Contact type** | Buyer, Realtor, Industry | Realtors and industry contacts are not in the buyer pipeline. |
| **Do not contact / Spam** | flags | Never get blasts, texts or drips (CASL). |

Old Spark, GHL and AvesDo stages map over on import: A to D become ratings, Reserved and Purchased come from the contract, Realtor and Industry become contact types, DND and Spam become flags.

## Automations: a workflow builder like Zapier

**Automations → Workflows** lists every workflow, with its apps, runs and an on/off switch. You can start from a template, describe what you want in plain words ("When a purchaser signs, tell Riley and post to Slack"), or build from scratch.

The builder follows HoneyBook's layout: a vertical column of step cards with + between them, and a side panel with Setup, Configure and Test tabs. A workflow is:

- **One trigger:** 20 CRM events, including new lead, Meta lead, walk-in check-in, stage or rating change, text received, missed call, appointment booked, envelope sent, purchaser signed, contract executed, rescission ended, deposit due and no activity.
- **Steps:** actions (send a text or email, create a task, change stage or rating, assign an owner, tag, add to a drip, notify the team, AI draft, Slack, webhook), delays (with "wait for business hours"), filters, and if/else Paths.
- **Draft, then publish:** a workflow publishes as a version; it can then be paused or edited, and the edits go live when you publish again.
- **Run history:** every step result is logged, including filters that stopped the run and texts skipped for missing consent.

Six workflows are included: speed-to-lead for Meta leads, walk-in follow-up, countersign today, deposit instructions after rescission, missed-call text-back, and re-engaging quiet buyers. Triggers fire from real actions in the prototype; for example, a kiosk check-in starts the walk-in workflow. Slack, webhooks and the AI step are simulated.

## Integrations

**Setup → Integrations** lists every outside service in two groups, Connected and Available, and filters by category. A banner flags anything waiting on an outside approval.

| Category | Integrations |
| --- | --- |
| Lead sources | Meta Lead Ads (forms mapped to projects, campaign tags, consent), Google Ads lead forms, website forms |
| Messaging and calls | Twilio (numbers, recording, voicemail, STOP handling, quiet hours), WhatsApp Business (number, display name, message templates, 24-hour window) |
| Email | Gmail and Microsoft 365 inbox sync, Amazon SES sending (domain records, bounce and complaint rates) |
| Email marketing | Mailchimp and Constant Contact (project audiences, stage and rating as tags, two-way unsubscribes, consent-only sync) |
| Calendar and meetings | Google Calendar, Calendly, Zoom |
| Contracts and money | DocuSign (templates, go-live review), QuickBooks |
| Team and developers | Slack, signed webhooks, API keys for Zapier |

Each integration has a page with what it does, the permissions it asks for, a setup checklist (Meta app review, sender registration, WhatsApp template approval, DocuSign go-live), app-specific settings, an activity log, and the workflows that use it. Connecting uses a simulated OAuth sign-in or API keys. "Send a test lead" on Meta creates a real lead and runs the matching workflows. Workflow steps for an app that isn't connected are flagged and fail with a clear message.

## Contracts: the DocuSign flow

Each contract is a DocuSign envelope with a routing order (purchaser signs, then Paddington's signing officer countersigns, then copies go to the deposit trustee and the purchaser's realtor), the documents in the envelope, and a full envelope history. The flow is Draft, Sent, Opened, Purchaser signed, Countersigned, then a 7-day rescission period under REDMA section 21, then Firm and Completed. You can send, resend a reminder, void, correct before countersigning, countersign, record a rescission notice (the home goes back on sale) and mark deposits received in trust. DocuSign is simulated in the browser. Changes are saved in the viewer's browser only, and **Settings → Reset demo data** restores the original set.

## What's in it

| Area | Pages |
| --- | --- |
| Daily work | **Home** (AI morning briefing with one-click actions, KPIs with trend lines, today's appointments and tasks in one timeline, hot leads with call and text buttons, sales progress per project, deposits due, sources, latest activity), **Live activity**, **Inbox** (two-way texting and calls), **Tasks & calendar** (task views plus a week calendar of showings, consults and signings) |
| Sales | **Leads & contacts** (filter panel, saved views, bulk actions, import, duplicate merge), **Lead record** (Overview and Timeline, related list, email engagement per message, website visit journeys, appointments, drips, AI summary, edit, previous / next), **Pipeline** kanban, **Projects** (per-project funnel, sources, inventory, site plan, leads, campaigns), **Realtors** (brokerage, buyers referred, deals, commission), **Contracts** (deal sheet, DocuSign steps, counter / mark-up, bulk amendments), **Deposits** (everything due, overdue and received, reminders), **Worksheets** (Fletcher presale worksheets, allocation board, ranking rule, suggested allocations, send results to buyers and realtors) |
| Marketing | **Campaigns** (email builder with live preview, text campaigns), **AI drips** (AI drafts, staff approve), **Templates** (email, text and contract templates) |
| Inventory | **Units & pricing** (list or site plan view, price history, bulk price changes, release for sale, export) |
| Sales centre | **Check-in kiosk** (full-screen iPad check-in for walk-ins: creates or merges the lead, tags what they want, records CASL consent and notifies the assigned rep) |
| Analytics | **Reports** (3-month performance, sources, projects, pipeline, sales, Meta campaigns, team activity) |
| Setup | **Automations** (lead routing per project, speed-to-lead, hot lead alerts, stop drips, missed-call text-back, deposit reminders, scoring weights), **Data migration** (Spark, GoHighLevel, AvesDo test imports, field mapping, cutover checklist), **Settings** (company, users and permissions, phone and email, integrations, consent, audit log) |

The design uses Inter, line icons throughout, and **Ctrl K** (or Cmd K) jumps to search from any page.

Automations are live in the prototype: changing routing, the hot lead threshold or scoring weights changes how new leads are assigned and scored.

AI, DocuSign, Twilio, Meta and live activity are simulated in the browser. Nothing is sent to anyone.

## Brand colours

The colours are placeholders until we have Paddington's logo. All of them are CSS variables in `public/index.html` (the design refresh block near the end of the stylesheet sets the final values):

```css
--brand:   #1f2f3d;  /* sidebar */
--primary: #2b5f8a;  /* buttons, links, selected states */
--accent:  #c9a15a;  /* logo tile, active nav marker, email buttons */
```

Change those three values and the whole app recolours.

## Run locally

```bash
npm start
# open http://localhost:3000
```

Requires Node 18 or newer. There are no dependencies to install.

## Deploy on Railway

1. In Railway, choose **New Project → Deploy from GitHub repo** and pick this repository.
2. Railway detects Node and runs `npm start`. No build step is needed.
3. Under **Settings → Networking**, click **Generate Domain** to get a public URL.
4. Optional: to put a password on the demo, add these variables under **Variables**:
   - `DEMO_PASSWORD`: the password
   - `DEMO_USER`: the username (defaults to `paddington`)

`/health` returns `ok` for health checks.

## Files

```
public/index.html   the whole prototype (HTML, CSS, JS in one file)
server.js           tiny static server with optional password
package.json        start script for Railway
```
