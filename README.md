# Taskbridge

**Work. Learn. Grow.**

A front-end prototype of Taskbridge: a South African platform that connects small businesses
needing work done with people whose experience — formal, informal, volunteer or self-taught —
would otherwise go unrecognised.

The whole prototype is a single file, `index.html`. No build step, no dependencies, no server.

> **This is a demonstration, not a product.** Every record in it is fictional. There are no user
> accounts, no server, no database and no real payments. See [What is and is not
> built](#what-is-and-is-not-built).

## Running it

Open `index.html` in a browser. That is all.

For live reload while editing, open the folder in VS Code and use Live Server.

```
git clone https://github.com/Siya-psim/taskbridge.git
cd taskbridge
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

## What is in it

The prototype has four modes, switched from the control in the top bar (or the role buttons on
mobile, where that control is hidden).

| Mode | What it is |
| --- | --- |
| **Business** | Submit a project brief, track delivery, view quotations and invoices, pay a simulated invoice |
| **Individual** | Record experience in an Experience Passport, browse opportunities, track projects |
| **Admin** | Nine-module command centre: registrations, project lifecycle, matching, verification, finance, support, activity log |
| **Investor** | Overview of the proposition, a guided five-minute demo, a business model simulator, and a build-status page |

### The connected workflow

The four modes read and write one shared store, so an action in one is visible in the others.
This sequence is worth following, and is what the guided demo walks through:

1. **Business** → submit a project. It appears as `Submitted`.
2. **Admin → Projects** → open it, set the status to `Matching`.
3. **Admin → Matching** → candidates appear with scored reasons. Approve one.
4. **Business → Projects** → the project now reads `In progress`, with the assigned person named.
5. **Individual** → add an experience → **Admin → Verification** → it is in the queue. Mark it `Verified`.
6. **Business → Payments** → pay R 2 000 against the R 6 500 invoice. The balance becomes R 4 500
   and the original invoice amount is preserved.
7. **Admin → Activity log** → every one of those actions is recorded. Reset is in the same place.

### Matching

Candidates are scored on skills, province and count of verified experience entries, and the reason
for each score is shown. It is rules-based arithmetic, not machine learning, and **a person approves
every shortlist**. Nothing is decided by the score alone.

## What is and is not built

The **Investor → Build status** page lists every capability with one of three labels, and can
switch those labels on across the rest of the app.

🟢 **Working now** — workspaces and navigation, project submission, administrative review, support tickets

🟡 **Partly built** — business profile, talent matching, Experience Passport, invoicing, activity log

🔵 **Planned** — user accounts and sign-in, payments, server and database, notifications, reporting and export

The three gaps that separate this from a product are **accounts, payments and a server**.

## Data

All state lives in the browser's `localStorage` under the key `tb_db_v2`, on that device and
browser only. Nothing is sent anywhere. Clearing site data resets everything, as does
**Admin → Activity log → Reset demo data**.

Because the key changed when the shared store was introduced, data entered into earlier builds is
not carried over.

**Do not enter real personal, business, card or bank details.** Payment actions are simulations.

## Browser support

Modern Chrome, Safari, Firefox and Edge, on desktop and mobile. The layout restacks below 760px:
bottom navigation, modals as bottom sheets, tables as cards, and safe-area handling for notched
phones. `prefers-reduced-motion` is respected.

## Project structure

```
index.html                 the entire prototype — markup, styles and script
taskbridge-logo-mark.png   logo used in the top bar
README-START-HERE.txt      original notes shipped with the standalone ZIP
```

## Deployment

It is a static page, so any static host serves it: Vercel, Netlify, GitHub Pages, or a plain
web server. No build command and no output directory are needed — point the host at the repository
root.

Note that a host connected to this repository usually deploys from the default branch (`main`).
Work on a feature branch produces a preview deployment at best, and nothing at all until that
branch is merged.
