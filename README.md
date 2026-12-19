<div align="center">

<img src="docs/icons/icon-192.png" width="96" height="96" alt="">

# Budget

**A private, good-looking budget for the whole family.**
Enter your income and bills once, tick them off as you pay, and always know what's left.

[**Open the app**](https://davitos223.github.io/budget-app/)

<br>

<img src="screenshots/desktop-light.png" alt="Budget on a computer: Left after bills hero, Still to pay and Safe to spend metrics, Spending pace chart, Upcoming bills, Spending this month, Recent transactions, and active savings goal" width="100%">

<br><br>

<img src="screenshots/phone-home.png" width="23%" alt="Phone: Home dashboard">&nbsp;
<img src="screenshots/phone-bills.png" width="23%" alt="Phone: bills list">&nbsp;
<img src="screenshots/phone-add.png" width="23%" alt="Phone: adding spending">&nbsp;
<img src="screenshots/phone-goals.png" width="23%" alt="Phone: savings goals">

<sub>Screenshots use made-up demo data.</sub>

</div>

---

## Contents

- [Features](#features)
- [A tour of the app](#a-tour-of-the-app)
- [Getting the app](#getting-the-app)
- [Sharing a budget](#sharing-a-budget)
- [Updates](#updates)
- [Your data and privacy](#your-data-and-privacy)
- [How it works](#how-it-works)
- [For developers](#for-developers)

## Features

- **Left after bills, at a glance.** A clear hero balance with your income and bills totals, plus **Still to pay**, **Safe to spend** per day, and **Plan a purchase** to preview a purchase before your next payday without changing your budget.
- **Spending pace.** A cumulative spending curve for the month compared against last month (or your own optional monthly spending target).
- **Set up recurring bills, income and spending.** Choose every week, every 2 weeks, every month, every 2, 3 or 6 months, or every year. Weekly and every-two-weeks items use a first date and appear on each scheduled day. You can set a last month.
- **Tick bills off.** Direct debits (*Autopay*) tick themselves on their due day. Marking a bill paid shows a quick **Undo** toast.
- **Upcoming bills** show due dates and overdue warnings, with one-tap checkboxes right on Home and **All / Unpaid / Paid** filters in Month Details.
- **Recurring commitments audit.** See every active repeating bill and subscription annualized — fixed monthly baseline, yearly total, percentage of fixed income, and quick filters for **Subscriptions** and **Ending** commitments.
- **Insights & Month-end forecast** (in Month Details): plain-language observations led by where the month is heading, category changes vs. last month, and what's likely left on the last day.
- **Calendar & notes** (in Month Details): every bill, payday, purchase and savings move on its day. Overdue bills show in red; tap any day to inspect it.
- **Plan for next year's bills:** adds up every bill for next year (including irregular ones) and works out how much to put aside each month by a chosen date — or spread over the year. One tap turns it into a savings goal like "Bills 2027".
- **Activity history:** every change is recorded with who did it and when ("Sam added spending Weekly shop €128,40", "Mum ticked Rent as paid"). Shared budgets show recent activity in Month Details, and **Settings → Activity history** has the full append-only log.
- **Fill in earlier months:** started mid-year? One tap counts your current income (and bills) in the months before, so past months and the Year view are right. Past bills are ticked as paid.
- **Just this month:** change a repeating item's amount or skip it for one month without touching the others.
- **Spending limits** for each category, showing how much is left or over, with your 3-month average shown when setting limits.
- **Savings goals** with a target and optional date, "+€150 this month" on each card, a last-6-months chart inside, and a total breakdown gauge. Money put into goals counts in that month's budget.
- **The year at a glance:** a **Left over** split-bar hero (Going out vs. Saved vs. Left over + `% kept`), monthly Going out bar chart with completed-month average, **Recurring commitments**, **Next year's bills**, Categories, and Biggest bills.
- **Private budgets for everyone**, plus optional **shared** ones (e.g. "Household") that show who added what.
- **Make it yours:** Auto, Light or emerald-tinted Dark mode, 8 accent colours, 3 text sizes, a live appearance preview in Settings, bill order, hide-amounts mode (👁), currency and number style, editable categories, monthly spending target, and carry-over.
- **Backups:** download or restore a JSON backup, and export any year to Excel (CSV).
- Works on phone and PC, installs to the home screen, and keeps working offline.

## A tour of the app

### Home dashboard

<img src="screenshots/desktop-light.png" width="100%" alt="Home dashboard on a computer">

**Home** puts everything you need for the current month on one screen:

- **Left after bills** hero card with **Income** and **Bills** totals and a quick **View month details →** button.
- **Still to pay** (jumps straight to unpaid bills) and **Safe to spend** per day, with **Plan a purchase ›** to test whether a purchase fits before your next payday.
- **Spending pace** compares your dated spending through the month against last month or your monthly target.
- **Upcoming bills** with one-tap paid checkboxes, **Spending this month** by top category (with **All categories & limits ›**), **Recent transactions**, and your next **Savings goal**.

On desktop, the left sidebar switches between **Home**, **Year**, **Savings**, and **Settings**; on phones, the same tabs sit in a bottom bar with a **+ Add** button.

### Month details & bills

<img src="screenshots/phone-bills.png" width="32%" alt="Phone: bills list">&nbsp;
<img src="screenshots/desktop-month.png" width="66%" alt="Month details: calendar, month at a glance, notes, bills, spending, income, forecast and insights">

Tap **View month details** from Home for the full month breakdown: a month-at-a-glance summary, interactive **Calendar**, monthly **Notes**, filterable **Bills** (*All / Unpaid / Paid*), **Spending**, **Income**, **Month-end forecast**, **Insights**, and **Categories and limits**. Tap any item to edit it, change it just for this month, skip it, or stop it from a month on while keeping its history.

### Categories & spending limits

<img src="screenshots/phone-cats.png" width="32%" alt="Phone: categories and limits">&nbsp;
<img src="screenshots/phone-limits.png" width="32%" alt="Phone: all categories and limits sheet">

Give categories such as Groceries or Eating out a monthly limit. **All categories & limits** shows every category's progress at a glance, and the limits editor shows your last-3-months average so you can pick a realistic cap.

### Adding entries

<img src="screenshots/phone-add.png" width="32%" alt="Phone: add spending">

**+ Add entry** adds spending, a bill or income: a large amount field, name, category chips (recently used first), date dropdowns, and repeat frequency. Repeat-until and notes sit under *More options*. Amounts accept either a comma or a dot, and dates are optional (except for weekly and every-two-weeks rules).

### The year & recurring commitments

<img src="screenshots/desktop-year.png" width="100%" alt="Year view: Left over split-bar hero, Going out monthly chart, Recurring commitments, Next year's bills, Categories and Biggest bills">

<br>

<img src="screenshots/desktop-recurring.png" width="100%" alt="Recurring commitments audit sheet">

**Year** opens with a **Left over** split-bar hero showing how your year's income divided between going out, savings, and what's left, followed by **Average income**, **Into savings**, the monthly **Going out** bar chart (tap any month to open it), **Recurring commitments**, **Next year's bills**, **Categories**, and **Biggest bills**. Tapping **Recurring commitments** opens the audit sheet with your fixed monthly/yearly baseline, share of fixed income, and filters for **Subscriptions** and **Ending** commitments.

### Savings goals

<img src="screenshots/phone-goals.png" width="32%" alt="Phone: savings goals">

Make a goal for a holiday, a new sofa or an emergency fund. Each card shows your progress, monthly delta, and **+ Add money**. Tap a goal to take money out, view its 6-month history chart, see how much to put aside each month, or edit it.

### Settings and themes

<img src="screenshots/desktop-settings.png" width="66%" alt="Settings with live appearance preview">&nbsp;
<img src="screenshots/phone-dark.png" width="32%" alt="Phone in emerald dark mode">

<br>

<img src="screenshots/desktop-dark.png" width="100%" alt="Home dashboard in emerald dark mode">

- **Appearance & Behaviour** (saved per login): Auto, Light or emerald-tinted Dark mode, 8 accent colours, Normal / Large / Extra large text, a live **Appearance preview**, start page, bill order, and *hide amounts* (👁 blurs every number).
- **This budget & Management:** name and icon, currency, number style, optional monthly spending target, carry-over toggle, editable categories, spending limits, activity history, sharing, and JSON/CSV backups.

## Getting the app

### Phone

1. Open **https://davitos223.github.io/budget-app/** and sign in with the login you were given.
2. Add it to the home screen:
   - **iPhone (Safari):** Share button → *Add to Home Screen*.
   - **Android (Chrome):** ⋮ menu → *Add to Home screen* / *Install app*.

It then opens full screen like a normal app.

### Computer

Open the same link in any browser. In Edge or Chrome you can also use *Install app* in the address bar to give it its own window.

## Sharing a budget

Everyone gets a **private** budget the first time they sign in. Nobody else can ever be added to it.

To plan something together:

1. Tap the budget name in the sidebar/top bar → **New shared budget** (e.g. "Household").
2. The other person: **Settings → Your account → Copy code**, and send you the code.
3. You: **Settings → People** → paste the code and their name → **Add person**.

Only the person who created a shared budget can add or remove people or delete it. Anyone can leave a budget they were added to.

## Updates

The app is served straight from this repository, so every change goes live within a few minutes. Phones pick it up the next time the app is opened (sometimes it takes two openings). The version number is shown at the bottom of Settings.

## Your data and privacy

- **Logins only.** You can't create an account yourself; the owner adds each person.
- **Every budget has its own list of people**, and the database rules let only those people read or write it. Without a login, everything is refused.
- **Private stays private.** A personal budget can never get extra members.
- Your look settings belong to your login only.
- **No budget data is in this repository.** It only holds the app's code.
- The app has no ads, no analytics and no tracking.
- **Backups:** Settings → *Download backup* saves everything in a budget to a file, and *Restore backup* brings it back.

## How it works

```mermaid
flowchart LR
  P["Phone / PC browser"] -- "app files" --> G["GitHub Pages<br/>(this repo, docs/)"]
  P -- "sign in" --> A["Firebase Auth<br/>(email + password, no sign-up)"]
  P <-- "live sync + offline cache" --> F["Firestore<br/>(budgets the login is a member of)"]
  R["firestore.rules"] -. "who may read/write" .-> F
```

- `docs/index.html`: app screens and forms (one page, no build step).
- `docs/calculations.js`: shared budget calculations, including recurring bills, monthly totals, spending pace, purchase planning, recurring commitments audit, forecasts and savings.
- `docs/cloud.js`: sign-in and sync through Firebase, with an offline cache.
- `docs/config.js`: which Firebase project to use (set it to `null` for demo mode, where data stays in the browser).
- `docs/sw.js`: service worker. It always tries the newest version first and falls back to the saved copy when offline.
- `firestore.rules`: the access rules (members only, private budgets stay private, only the owner manages people).

Data layout: `budgets/{id}` (name, kind, owner, members, currency, categories, limits, spendingTarget) holds `entries` (income, bills, spending), `months/{YYYY-MM}` (paid ticks, one-month amounts, skips, notes), `goals`, and append-only `activity`. Each person's look settings live in `users/{uid}`.

## For developers

- **Run locally:** `py -3.12 -m http.server 5174 --bind 127.0.0.1 --directory docs`, then open <http://localhost:5174>. This uses the real project, so add **`?demo`** (<http://localhost:5174/?demo>) for a demo mode that never touches it. Demo mode only works on localhost.
- **Tests:** `node tools/test.mjs` runs the calculations, UI, and offline checks on a demo copy. `node tools/check-version.mjs` checks that the release versions match. In `tools/firebase`, run `npm ci` and `npm test` with Node 22+ and Java 21+ to check access rules using a local Firestore emulator and fake accounts. GitHub runs these checks on pull requests and pushes to `main`.
- **How it's built:** see [ARCHITECTURE.md](ARCHITECTURE.md) for the data, the calculation rules and the access rules.
- **Screenshots:** `node tools/screenshots.mjs` (Node 22+ and Edge or Chrome) rebuilds everything in `screenshots/` from a demo copy with invented data. Never use a real budget for screenshots.
- **Releases:** use the same version for `APP_VERSION` in `docs/index.html`, the `?v=` on the `config.js`, `cloud.js` and `calculations.js` script tags, and `version:` in `docs/cloud.js`.
- **Firebase setup** (only for a new project): Email/Password sign-in with *create (sign-up)* and *delete* turned off, Firestore in production mode with `firestore.rules` published, and the browser API key restricted to the site's addresses (`davitos223.github.io/*`, `localhost:5174/*`, `<project>.firebaseapp.com/*`).
