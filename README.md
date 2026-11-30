# Paddington Properties CRM: clickable prototype

A front-end prototype of the CRM in the project spec, laid out like Zoho CRM. It uses Paddington's real company details and project names (Cameron, Gordon Square, Regent Place, Fletcher). Everything else, including people, units, prices and activity, is sample data. Changes are saved in the viewer's browser only, and **Settings → Reset demo data** restores the original set.

## What's in it, by spec phase

| Spec phase | Where to see it |
| --- | --- |
| 1. Core CRM | **Leads & contacts**: Zoho-style list with filter panel (stage, project, source, owner, tags, hot), saved views, bulk text / email / tag / assign / add to drip, CSV import with duplicate matching, merge duplicates from Spark / GHL / AvesDo, export. **Lead record**: Overview and Timeline tabs, related list, AI summary, stage and owner, consent (CASL), notes, tasks, deals. **Pipeline**: kanban with their stages (New, A, B, C, D, Reserved, Purchased, Realtor, Industry, DND, Spam). **Campaigns**: image-based email builder with live preview and audience counts that skip anyone without consent |
| 2. Texting, calling and AI | **Inbox**: two-way texting with AI-suggested replies, call log, missed-call text-back with voicemail transcript. Calling from any record with outcome and recording. Text campaigns sent to each person individually. **AI drips**: AI drafts the sequence, staff edit and must approve before it runs |
| 3. Inventory and contracts | **Units & pricing**: units per project, status (Not released, Available, Held, Reserved, Sold), price changes with history, bulk price change and release, colour schemes and upgrades, CSV export. **Contracts**: deal sheet that auto-fills the contract, DocuSign steps including the counter / mark-up after the buyer signs, deposit tracking, bulk amendments |
| 4. Engagement, reporting, go-live | **Live activity**: real-time feed of opens, clicks, site visits, replies and missed calls, engagement score, hot lead alerts and notifications, filtered bot clicks. **Home** and **Reports**: Zoho-style analytics. **Settings**: company details, integration status, tracking script, users and roles |

AI, DocuSign, Twilio, Meta and live activity are simulated in the browser. Nothing is sent to anyone.

## Brand colours

The colours are placeholders until we have Paddington's logo. All of them are CSS variables at the top of `public/index.html`:

```css
--brand:   #1f2f3d;  /* sidebar */
--primary: #2b5f8a;  /* buttons, links, selected states */
--accent:  #b8893a;  /* logo tile, active nav marker, email buttons */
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
