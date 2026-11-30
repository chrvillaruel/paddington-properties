# Paddington Properties CRM: clickable prototype

A front-end prototype of the CRM described in the project spec. All people, units and numbers are sample data. Changes are saved in the viewer's browser only (localStorage), and **Settings → Reset demo data** restores the original set.

## What's in it

| Page | What you can try |
| --- | --- |
| Dashboard | New leads, hot leads, tasks due, units sold, contracts awaiting signature |
| Contacts | Unified contact list, filters (project, stage, tag), sort by engagement, bulk text / email / tag / assign / add to drip, CSV import with duplicate matching, merge duplicates from Spark / GHL / AvesDo, CSV export |
| Contact profile | Full timeline, engagement score, stage and owner, consent (CASL), call (with outcome and recording), text, email, notes, log outside calls/texts, tasks, deals |
| Pipeline | Drag-and-drop board with their stages (New, A, B, C, D, Reserved, Purchased, Realtor, Industry, DND, Spam) |
| Live activity | Real-time feed of opens, clicks, site visits, replies, missed calls; hot lead alerts; filtered bot clicks shown greyed out |
| Campaigns | Email blasts with image-based builder and live preview, text blasts sent individually, audience counts with consent skips, stats |
| AI drips | AI-generated sequences, editable steps, stop rules, approval required before activation |
| Inventory | Units per project, status, price with history, bulk price changes, colour schemes and upgrades, export to CSV |
| Contracts | Deal sheet that auto-fills the contract, DocuSign flow (sent, viewed, signed by buyer, counter / mark-up, fully signed), deposits, bulk amendments |
| Reports | Leads by source and project, pipeline, sales by project, Meta campaign volume, team follow-ups |
| Settings | Integration status (Meta, Twilio, DocuSign, SES, tracking, AI), tracking script, users and roles, consent |

AI, DocuSign, Twilio and live activity are simulated in the browser. Nothing is sent to anyone.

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
