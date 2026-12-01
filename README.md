# Paddington Properties CRM: clickable prototype

A front-end prototype of the CRM in the project spec, laid out like Zoho CRM. It uses Paddington's real company details and project names (Cameron, Gordon Square, Regent Place, Fletcher). Everything else, including people, units, prices and activity, is sample data. Changes are saved in the viewer's browser only, and **Settings → Reset demo data** restores the original set.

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
