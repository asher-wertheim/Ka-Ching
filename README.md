<img src="docs/icon.png" width="72" align="right" alt="Ka-Ching! icon">

# Ka-Ching!

A Hebrew household-expense app for two people. Log an expense in seconds, see how much is left this month, and keep both partners on the same page. It is an installable web app (PWA) that works offline, with a Google Sheet as its database.

**[Try the live demo](https://ka-ching-demo.vercel.app/)** · made-up data, nothing is sent anywhere, and it installs on a phone like a real app.

> This repository is a showcase. Ka-Ching! runs my own household, so its source code and data stay private. Everything below comes from the demo build, with made-up names and numbers.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01-quick-entry.png" width="220" alt="Quick entry"><br><sub>Quick entry: the screen the app opens on</sub></td>
    <td align="center"><img src="docs/screenshots/03-home.png" width="220" alt="Home"><br><sub>Home: what is left this cycle</sub></td>
    <td align="center"><img src="docs/screenshots/05-category-filter.png" width="220" alt="Category filter"><br><sub>Tap categories to filter</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/07-add-sheet.png" width="220" alt="Add sheet"><br><sub>Fast keypad with smart chips</sub></td>
    <td align="center"><img src="docs/screenshots/06-approvals.png" width="220" alt="Approvals"><br><sub>Items waiting for approval</sub></td>
    <td align="center"><img src="docs/screenshots/08-summary-cycle.png" width="220" alt="Cycle summary"><br><sub>Cycle summary</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/09-trends.png" width="220" alt="Trends"><br><sub>Trends over 12 months and more</sub></td>
    <td align="center"><img src="docs/screenshots/11-categories.png" width="220" alt="Categories"><br><sub>Categories and budgets</sub></td>
    <td align="center"><img src="docs/screenshots/10-settings.png" width="220" alt="Settings"><br><sub>Settings</sub></td>
  </tr>
</table>

## The problem

My partner and I tracked our shared expenses in a Google Sheet. It worked, but logging from a phone was slow, and "how much is left this month" took a look at the spreadsheet.

Ka-Ching! keeps the Sheet (it is the history, the backup and the place for deep dives) and puts a fast, friendly app in front of it.

## What it does

**Two screens, one swipe apart**
- **Quick entry** opens first: amount, category, details, date and one save button. It celebrates every save, then clears for the next one.
- **Home** shows what is left this cycle and the daily pace, a bar per category against its budget, the fixed expenses, monthly savings, items waiting for approval and the cycle's list of days.

**Logging**
- "Yesterday" and "other date" shortcuts, recent-merchant chips, and a smart category: a known merchant picks its usual category.
- **Receipt photo:** snap a receipt, and Claude reads the amount, store, date and a suggested category into the form.
- **Surprise expenses:** a gift can hide until a reveal date you pick, then it joins the month it was bought in.
- Edit, delete and undo, for the current and the previous cycle.

**Money tracking**
- **The cycle:** the household month runs from the 14th to the 13th, like the credit card bill.
- **Budgets and categories:** rename, recolor, pick an emoji, and change a budget from a chosen cycle on. Old months never change.
- **Fixed expenses and income** are added automatically every cycle.
- **Approvals:** an expense waiting to be charged, or income that is expected, waits until someone confirms it.
- **Summaries and trends:** a donut by category, 12-month, 3-year and all-time lines, and savings bars.

**Feel**
- Instant: the phone keeps its own copy of the data. Changes wait in a queue when offline and sync later.
- A first-run tour, confetti on save, press-and-spring buttons, optional haptics and sound.

## How it works

```
 phone (React PWA)                     Google Apps Script               Google Sheet
 ┌───────────────────────┐   sync     ┌────────────────────┐          ┌──────────────────┐
 │ IndexedDB copy + queue│ ─────────► │ web app (actions)  │ ───────► │ expenses, income │
 │ instant UI, offline   │ ◄───────── │ nightly job        │          │ budgets, history │
 └───────────────────────┘  snapshot  └────────────────────┘          └──────────────────┘
```

- **Offline-first:** every change gets an id and goes into a queue on the phone. The server replays the queue in order under a lock and answers with a fresh snapshot, or "unchanged". Nothing is lost if the phone is offline or the app is closed.
- **No server to run:** the backend is a Google Apps Script web app over the family's own Google Sheet. A nightly job adds the cycle's fixed rows and reveals surprises that are due.
- **Security:** each phone pairs once with a household passphrase. The script stores only a hash of it and gives each phone its own token. Repeated wrong guesses lock pairing for a while.
- **Receipts:** a Claude model reads the photo, with a daily cap. The API key lives only in the script's settings.
- **Demo mode:** a separate build with its own storage and a stand-in for the server, so nothing real can appear in it.

**Tech:** React 19, TypeScript, Vite, Tailwind CSS v4, IndexedDB, Vitest, Google Apps Script, Google Sheets, Vercel.

## Try the demo in 5 minutes

1. Open the [live demo](https://ka-ching-demo.vercel.app/) and pick two names.
2. Log an expense on the quick-entry screen and enjoy the success card. Switch to income, and open the advanced options.
3. Add a receipt photo (any picture) and watch it fill the form. Then add a surprise with a reveal date.
4. Swipe to Home: what is left this cycle, the pace line, the category bars. Tap two bars to filter the list.
5. Open the approvals line and approve an item, then undo it.
6. Open the summaries: tap a color in the donut, then look at the trends over time.
7. In Settings, change a budget and pick an emoji. "Reset demo data" starts it all over.

## How it was built

I planned Ka-Ching! like a product manager: a brief, a PRD, a clear v1 scope, then v2 with budgets, approvals and trends. I made the product and design calls and tested every release on our phones. The code was written with [Claude Code](https://claude.com/claude-code), an AI coding assistant, working from the spec.

It went live for our household in July 2026 (v1) and November 2026 (v2), and replaced the spreadsheet as our daily tool.

---

© 2026 Asher Wertheim. All rights reserved.
