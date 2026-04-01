# Access Signs — Software Subscription Tracker

A standalone, browser-based subscription management dashboard for Access Signs Inc. No backend, no database, no dependencies — just open `index.html`.

**Live site:** `https://zackaccess.github.io/access-signs-subscriptions/`

---

## Features

| Tab | Description |
|-----|-------------|
| 📅 **Week View** | All payments due in any selected week, projected forward by billing cycle |
| 📋 **All Subscriptions** | Full list with search, sort, and filter |
| 🗓 **Month Calendar** | Visual calendar showing recurring charges per day |
| 💳 **By Credit Card** | Spend split by CC ···2030 and CC ···7010 |
| ⚙ **Manage Data** | Add, edit, and delete subscriptions — persists in browser localStorage |
| 📊 **12-Month Schedule** | Rolling 6/12/18/24-month payment forecast with sparkline chart |

### How the Schedule Engine Works

Subscriptions are projected forward from their `Next Renewal` date using their billing cycle:
- **Monthly** → same day of month, every month
- **Quarterly** → same day, every 3 months  
- **Annual** → same day, every 12 months

All views (Week, Month Calendar, 12-Month Schedule) use this engine, so navigating to any future month shows the correct projected charges — not just the first renewal date.

---

## Deployment (GitHub Pages)

### First time setup

1. Create a new repo on GitHub named `access-signs-subscriptions` under the `zackaccess` account
2. Clone it locally:
   ```bash
   git clone https://github.com/zackaccess/access-signs-subscriptions.git
   cd access-signs-subscriptions
   ```
3. Copy `index.html` into the repo root
4. Push:
   ```bash
   git add index.html README.md
   git commit -m "Initial deploy"
   git push origin main
   ```
5. In GitHub → Settings → Pages → Source: **Deploy from branch** → `main` → `/ (root)`
6. Your site will be live at: `https://zackaccess.github.io/access-signs-subscriptions/`

### Updating subscription data

The subscription data is embedded directly in `index.html` inside the `DEFAULT_SUBS` array (around line 460). To update the master default dataset:

1. Open `index.html` in any text editor
2. Find `const DEFAULT_SUBS = [` 
3. Edit the entries — each subscription is a JavaScript object with these fields:

```js
{
  id: 1,                              // Unique integer — increment for new entries
  tool: "Monday.com",                 // Tool name (required)
  vendor: "Monday.com",               // Vendor name (required)
  category: "Project Management",     // See category list below
  seats: 1,                           // Number of seats (or "TBD")
  cycle: "Monthly",                   // "Monthly" | "Annual" | "Quarterly"
  currency: "CAD",                    // "CAD" | "USD" | "EUR"
  unit: 919.80,                       // Cost per billing period
  annual: 11037.60,                   // Annual cost in CAD (or 0 to auto-calc)
  cc: 2030,                           // Credit card last 4 digits (2030 | 7010 | null)
  renewal: "2026-04-30",              // Next renewal date "YYYY-MM-DD" (or null)
  dept: "Operations / All",           // Department
  admin: "Sylvain Codère",            // Assigned admin
  status: "Active",                   // "Active" | "Under Review" | "Cancelled"
  autoRenew: "Yes",                   // "Yes" | "No" | "Unknown"
  notes: "Squad subdomain."           // Free text notes
}
```

4. Save the file and push:
   ```bash
   git add index.html
   git commit -m "Update subscriptions — $(date +%Y-%m-%d)"
   git push
   ```

GitHub Pages auto-deploys within ~60 seconds of a push.

---

## Data Persistence

- Changes made via the **Manage Data** tab are saved to **browser `localStorage`** under the key `as_subs_v2`
- This means edits persist across page refreshes on the same device/browser
- The `DEFAULT_SUBS` array in `index.html` is the authoritative source — it's what loads when localStorage is empty or "Reset to Defaults" is clicked
- **To share updates team-wide:** edit `DEFAULT_SUBS` in `index.html` and push — everyone gets the update on next load (if they haven't overridden locally)
- **Export CSV** button in the header exports current data (including local edits) as a dated `.csv` file

---

## Categories

```
Project Management · Productivity Suite · Accounting / Finance
HR / Payroll · Automation · Field / Production · Field Documentation
AI / Productivity · Financial Reporting · Dev / IT · CRM · Other
```

---

## File Structure

```
access-signs-subscriptions/
├── index.html      ← Entire application (self-contained)
└── README.md       ← This file
```

No `node_modules`, no build step, no server required. The app loads two Google Fonts (DM Mono + Syne) from the CDN — it works offline except the fonts will fall back to system monospace/sans-serif.

---

## Owner

**Finance SharePoint** · Access Signs Inc.  
Primary: Anat Mordehay · Backup: Zack Colavecchio  
Repo: [github.com/zackaccess/access-signs-subscriptions](https://github.com/zackaccess/access-signs-subscriptions)
