# ExpenseLedger

A lightweight, mobile-first web app for tracking daily expenses, income, and friend lending/repayments—backed by **Google Sheets** via **Google Apps Script**.

## Features

- **Bank-Style Dashboard:** View your **Net Balance**, **Total Credit** (`Credit + Settled`), **Total Debit** (`Debit + Lent`), and **Pending from Friends**.
- **Quick Entry:** Log transactions as **Expense** (`Debit`), **Income** (`Credit`), **Lent to Friend** (`Lent`), or **Friend Paid Back** (`Settled`).
- **Friends Settlement:** Tracks who owes you what, with a one-tap **Mark Paid** button that logs the repayment into your passbook.
- **Google Sheets Cloud Sync:** Stores all entries in a Google Sheet (`Transactions` tab) using a Google Apps Script Web App URL.
- **Offline Fallback & CSV Export:** Works locally via `localStorage` when offline and lets you export your ledger to CSV anytime.

## Screenshots

| Dashboard (Home) | Add Entry | Friends Settlement |
| :---: | :---: | :---: |
| ![Dashboard](screenshots/dashboard.png) | ![Add Entry](screenshots/add-entry.png) | ![Friends](screenshots/friends.png) |

## Google Sheet Schema

Create a sheet tab named **`Transactions`** with these headers in Row 1 (`A1:G1`):

| ID | Date | Type | Amount | Category | FriendName | Note |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

## Setup

1. Open your Google Sheet → **Extensions → Apps Script**.
2. Paste the `doGet` / `doPost` script, save, and deploy as a **Web app**:
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
3. Copy the generated `/exec` URL.
4. Open the app, tap **Settings**, paste the URL, and tap **Save & Sync**.

## Install on Phone

Open the deployed app link in **Chrome** (Android) or **Safari** (iPhone) and select **Add to Home Screen** to use it like a native app.

## Tech Stack

- HTML, CSS, JavaScript (single-file `index.html`)
- Google Sheets + Google Apps Script (backend)
- `localStorage` (local cache & demo mode)

## Contact

Have questions, feedback, or suggestions? Feel free to reach out:

- **Name:** Abhimanyu Kumar
- **Email:** [abhimanyusansarpur@gmail.com](mailto:abhimanyusansarpur@gmail.com)
- **GitHub:** Open an issue directly in this repository for bugs or feature requests.
