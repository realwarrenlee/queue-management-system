# beans&beats at Christmas Together

This is a browser-based coffee order and pickup system for beans&beats at Christmas Together on **26–29 November 2026, Marina Bay Sands, Singapore**. The event expects 40,000+ visitors; booth profits support Singapore Red Cross Young Hearts.

Requirements: tablet/phone browsers, offline saving and later sync, first names with PDPA handling, and payments through the organiser's separate POS. The brief allows optional mobile contact; this build collects no phone numbers.

All six modules are deployed on Render with Turso. Live checks on 22 October 2026 covered both staff roles, order → QR → Ready → Collected, menu availability, reports/CSV, offline reload/recovery, corrections and cancellation. Physical-device, peak-load and server-restart recovery checks remain pending.

| Module | Current experience |
| --- | --- |
| Order | Baristas enter drinks, milk, hot/iced, quantity and first name; server confirmation supplies a number and private guest QR. |
| Queue | Oldest first: Waiting → Making → Ready → Collected; recent tickets remain available. |
| Guest status | QR opens live status, drinks and optional page sound when ready. |
| Ready board | Public screen shows ready first names and numbers until collection. |
| Menu | Booth leads edit names/prices and sold-out availability. |
| Daily reports | Booth leads view Singapore-day cups/value and export CSV for POS comparison. |

**Live app:**

- [Open the app](https://queue-management-system-ls56.onrender.com/)
- [Ready board](https://queue-management-system-ls56.onrender.com/board)

Submission test logins: select the role on the sign-in screen and enter its password.

| Role | Password |
| --- | --- |
| Barista | `barista-871356ce8e4792c9bf68` |
| Booth lead | `lead-e7ad2fa0418dc168bea7` |

These shared logins are for synthetic submission orders. Change the passwords before taking real event orders.

## Screenshot walkthrough

Follow one sample order from the counter to collection, then review the booth-lead tools. These screenshots use a separate local demo database and a fictional guest, Alex. The QR shown is for localhost; use the live app for cross-device testing.

### 1. Sign in for your shift

Choose **Barista** to take and prepare orders, or **Booth lead** to also manage the menu and reports. Enter the role's shift password and select **Start the shift**. Use the submission credentials above for the live demo or the development credentials under [Setup](#setup) for a local run.

![Sign-in screen with Barista and Booth lead roles and a shift password field](.github/screenshots/01-sign-in.png)

### 2. Build the order

On **Order**, select a drink, choose **Hot** or **Iced**, and set the quantity. Dairy and oat milk drinks have separate buttons. Here, Alex chooses one iced oat milk latte: the S$8 latte plus S$1 for oat milk and S$1 for iced totals **S$10**. Select **Add Latte (oat milk)**, repeat for any other drinks, then open **Review order**.

![Order screen with an iced oat milk latte selected and a S$10 add button](.github/screenshots/02-order.png)

### 3. Review and place the order

Check the drinks and total, enter the guest's **first name**, then select **Place order**. Take payment separately through the organiser's POS.

![Order review showing Alex, one iced oat milk latte and a S$10 total](.github/screenshots/03-review.png)

### 4. Share the guest's tracking QR

After server confirmation, the app assigns a ticket number and opens the handoff dialog. Ask the guest to scan the private QR, or use **Copy link** / **View order**. You can reopen this dialog later by selecting the ticket number in **Queue**.

![Confirmed order 001 with its private guest tracking QR and link controls](.github/screenshots/04-handoff.png)

### 5. Let the guest follow their coffee

The guest page shows their name, ticket, drinks and current progress without a staff login. They can select **Enable page sound** for an alert when the order becomes ready. Keep the page open and the phone awake; sound does not alert them after they close the page or lock the phone.

![Mobile guest page showing Alex's order 001 waiting in the queue and the Enable page sound button](.github/screenshots/05-guest-waiting.png)

### 6. Prepare the order in Queue

Open **Queue** to see confirmed active orders, oldest first. Select **Start** when preparation begins, changing **Waiting → Making**, then **Ready** when the drinks can be picked up. The overview shows waiting, making and ready counts, the longest wait, and pending changes.

![Staff queue showing Alex's waiting order, drink details and the Start action](.github/screenshots/06-queue.png)

### 7. Call the guest to collect

Once **Ready** is confirmed, the guest page updates with pickup instructions. The public **Display** at `/board` shows the guest's first name and ticket number. Open it on the booth's pickup screen; it does not require a staff login.

![Mobile guest page telling Alex that order 001 is ready to collect at the counter](.github/screenshots/08-guest-ready.png)

![Public ready board displaying ticket 001 and the first name Alex](.github/screenshots/07-ready-board.png)

### 8. Complete the handoff

Check the guest's ticket and select **Collected** in **Queue** after handing over the drinks. The ticket leaves the active queue and ready board. Open **Recent** and select **Edit** to review it. Booth leads can correct active orders or cancel orders with a reason while connected.

![Recent orders showing Alex's order 001 marked Collected with its recorded value](.github/screenshots/09-collected.png)

### 9. Manage the menu and daily reports

Sign in as **Booth lead** and open **Menu**. Use an availability switch to mark a drink sold out, or **Edit** to change its name or price. Regular and oat versions share availability and stay S$1 apart; existing orders retain their accepted prices. Menu changes require connectivity.

![Booth-lead menu showing seven drink choices, prices, availability switches and Edit controls](.github/screenshots/10-menu.png)

Open **Reports**, choose the Singapore date, and select **Export CSV** for POS comparison. The sample order contributes one cup, one order and S$10 recorded value. Totals exclude cancelled and pending orders; the CSV includes cancelled rows for review. Payments and refunds stay on the organiser's POS.

![Daily report showing one cup, one recorded order, S$10 value, a date selector and Export CSV](.github/screenshots/11-reports.png)

To rehearse a connection loss after this walkthrough, follow [Offline operation and alerts](#offline-operation-and-alerts). New disconnected orders receive their ticket and QR only after reconnection and server confirmation.

## Setup

Install Node **24+** and npm (checked locally with Node 24.22.1 and 26.2). From the project folder:

```powershell
npm ci
npm run build
npm start
```

Open [the local app](http://127.0.0.1:3001). Development defaults are **Barista** (`barista-demo`) and **Booth lead** (`lead-demo`), unless overridden in your environment. Localhost QR links work only on this computer.

Commands load the private `.env` automatically. With both `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` set, the app uses Turso even when running locally. Omit both to use local SQLite at `data/beans.sqlite`, or set `DB_PATH` to another local file. Use synthetic orders for development and submission.

Development: stop `npm start`, then run `npm run dev` (UI 5173, API 3001). Tests: `npm test`. Offline shell caching requires the built app served by `npm start`.

## Deployment

The live demo uses **Render Free + Turso Free**, within their usage limits. Render serves the React build and Express API at one HTTPS address; Turso stores the database. Public deployment and the main online/offline workflows are verified. Server-restart persistence, hosted backup/restore and event capacity still need rehearsal.

For a new deployment:

1. Push the repository to GitHub. The existing Turso submission database is ready; keep its orders synthetic.
2. Create a Render Blueprint from [render.yaml](render.yaml).
3. Enter private `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`, `SESSION_SECRET` (32+ characters), and distinct `BARISTA_PASSWORD` / `LEAD_PASSWORD` values (12+ characters) in Render. The local `.env` is not uploaded. The Blueprint selects Node 24 and production mode; startup requires both Turso settings and rejects default demo credentials.
4. Deploy, then verify login, order → QR → Ready → Collected, menu, reports and offline recovery at the public URL. Restart the service to check persistence and continued numbering. Update the live URL and submission test logins above if they change.

See [DEPLOYMENT.md](DEPLOYMENT.md) for setup, backups, restore/import and privacy cleanup, and [ARCHITECTURE.md](ARCHITECTURE.md) for the current design. Render Free sleeps after idle periods; document its cold start for judges and agree event hosting during hardening. A persistent Node server with local SQLite remains an alternative.

## Offline operation and alerts

- Sign in online and cache the built app/menu first. Saved orders and status changes survive reloads and sync after reconnection; rejected work remains visible.
- **New disconnected orders get their number and QR after server confirmation.** Existing tickets can advance locally; other devices, guests and the board see changes after sync. This limitation is accepted.
- Unsaved drafts survive staff navigation but can be lost on reload. Do not clear browser data with pending work.
- Guest alerts use the **current page plus optional sound**. Keep the page open and phone awake. Telegram and WhatsApp are roadmap items; neither is implemented.

Devices need a working network path to the Render service for shared updates. Fresh login, lead edits, report refresh and CSV exports require connectivity. Physical booth networking and device behavior still need rehearsal.

## Resetting between event days

**Keep the same database and increasing ticket sequence for all four days. There is no destructive day reset.**

1. **Close:** connect every staff device and resolve pending/rejected work. Export Reports CSV for that Singapore date.
2. **Reconcile:** compare with the organiser's POS. Reports show recorded value, not paid sales. Exclude cancelled CSV rows when matching totals; payments/refunds stay on the POS.
3. **Back up:** run these commands on a trusted computer configured for the active database. They select Turso when its credentials are set; otherwise they use local `DB_PATH` or `data/beans.sqlite`. Protect a backup copy off the server disk.

   ```powershell
   npm run db:check
   npm run db:backup
   ```

4. **Reopen:** check the clock, new Singapore report date, device sync, prices and stock. Test an order through QR, sound and collection. Select the new date in Reports; retain previous orders.

Backups default to `backups/` and contain personal data. Restore needs writes stopped, device reconciliation and the highest issued ticket; remote restore requires `--remote` and an empty destination database. Agree retention before real use; cleanup is manual and PDPA compliance is unassessed.

## Timeline and submission

| Milestone | Date |
| --- | --- |
| Stage 1 build | 14 October–8 November 2026 |
| Submission and pitches | 8 November, submit before pitches start |
| Winner hardening | 9–13 November |
| Barista dry run | Week of 16 November |
| Live booth, team on call | 26–29 November |

Submit the repository link at [MyProjet](https://myprojet.co/home). Required artifacts:

- Live link to all six modules with barista and booth-lead test logins.
- Repository with this README covering setup, deployment and between-day operation.
- Three-minute demo: order → guest alert → ready board, including Wi-Fi loss and recovery.
- One-page technical PDF: stack/architecture, offline sync, personal data and PDPA handling, known limits.

## License

The platform is open source under the [MIT License](LICENSE).
