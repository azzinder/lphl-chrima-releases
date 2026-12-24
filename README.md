<!-- Made for LPHL - lphl.nekten.eu - by Nekten - lphl@nekten.eu - -->
<!--
SPDX-FileCopyrightText: 2026 azzinder
SPDX-License-Identifier: AGPL-3.0-or-later
Additional terms under AGPL-3.0 section 7 apply: see AUTHORS.md.
-->
<img src="assets/images/icon.png" width="96" alt="Fasouli">

# Fasouli

A private, full-featured personal finance app for Android, Linux (Arch Linux and an AppImage), macOS, SailfishOS and
the web, built with Expo (SDK 58) and React Native. There is no iPhone app. Every feature is free. Data lives on the
device in SQLite and syncs between your devices through your own cloud storage; an online version on your own
Nextcloud server reaches it from any browser.

Fasouli (formerly LPHL FASOULI, before that LPHL CHRIMA, and before that Money Dance) keeps all your money in one place: accounts in any
currency, including cryptocurrencies and gold; income and expenses with categories, payees and tags; transfers and
split transactions; scheduled payments; budgets and reports; receipt photos and scanning; and a book for each year. It
has its own design and works in Greek and English.

Renamed from LPHL CHRIMA, then from LPHL FASOULI: updates install over it and keep everything. The name shown changed
(the download files, `lphl-fasouli-…`, changed with the first rename and keep that name); the packages inside them
(Android, pacman, RPM), the data files, the sync folder (`LPHLChrima`), the releases repository and the online
version's path (`/lphl-chrima`) keep the first name, so installed apps, their data and sync carry on. The Mac
version, which nobody had installed yet, was renamed with it: its app file, menu, data folder and Keychain item say
Fasouli.

## Download

Every push to `main` builds the app for Android, Linux, macOS and SailfishOS on GitHub Actions and publishes it here,
open to everyone (the five newest versions), where the apps look for new versions themselves too (**Updates**, under
Features):

**https://github.com/azzinder/lphl-chrima-releases/releases**

Each build is numbered `3.0.<build>` and dated (`2.0.<build>` before version 3, which brought the release signing key
and the sturdier sync and lock, `1.0.<build>` before version 2, which brought the second amount; the build number simply
continues). The release page shows its version, date and the commit it was built from; the app
shows its version and date at the bottom of **More**, so you can tell whether a device has the latest.

The same files stay in the source's own repository, which is private: the release `lphl-chrima` of
https://github.com/azzinder/LPHL-FASOULI/releases.

**Betas**: a push to the `beta` branch builds the same files (all but the macOS disk image) as a beta,
`3.0.<build> beta`, published as a prerelease: `lphl-chrima-beta` here and `v3.0.<build>-beta` in the public repository
(the three newest stay). The apps offer betas only with **Beta versions** on (**Settings → Updates**; on by itself in a
beta build, off in a regular one); otherwise install one by hand where you want to try it. It installs over the regular
version and keeps the data (the database may change for good, as when updating). A beta build says "beta" next to its
version and, with **Beta versions** on, is offered the next betas; it moves on to the next regular version once that is
newer. To go back to the regular version, uninstall the beta, install the regular one and take the data back from sync
or a backup.

1. Open that link on your Android phone.
2. Tap **lphl-fasouli-3.0.41.apk** to download it (the version is in the name; `lphl-fasouli.apk` is the same file).
3. Open the downloaded file. Android asks once to allow installing apps from your browser or file manager; allow it.
4. Tap **Install**. Newer builds install over the old one and keep your data.

Since build 40 (2.0.40 beta, 3.0.41 regular) the APK is signed with the project's own release key. An app installed
from an earlier build (signed with the Android debug key) cannot be updated over: back it up or sync it, uninstall it
once, install the new APK and take the data back. From then on updates install over it again, betas and regular
versions alike.

**Arch Linux** (x86_64): download `lphl-fasouli-x86_64.pacman` and install it with
`sudo pacman -U lphl-fasouli-x86_64.pacman`. It appears as Fasouli in the applications menu.

**Other Linux** (x86_64): `lphl-fasouli-x86_64.AppImage` runs without installing: make it executable
(`chmod +x`) and start it. It needs FUSE 2 (`fuse2` on Arch).

**macOS** 13 (Ventura) or newer, Apple silicon and Intel: open `lphl-fasouli-macos.dmg` and drag Fasouli to
Applications (a newer one dragged over it keeps the data). It has no paid Apple signature (signed ad hoc, not notarized),
so the first time macOS does not open it: close the message, go to System Settings → Privacy & Security, choose
**Open Anyway** (offered for about an hour after the try) and confirm with your password. Its keys live in the Keychain
as "Fasouli Safe Storage"; after each update macOS asks both again (Open Anyway, then the Keychain password):
choose **Always Allow**. Regular versions only; betas have no disk image.

**SailfishOS** 4.6 or newer: install `lphl-fasouli-sailfish-aarch64.rpm` (current phones) or
`lphl-fasouli-sailfish-armv7hl.rpm` (older 32-bit ones), e.g. from the file manager, with "Allow untrusted software"
on in Settings.

The Linux, macOS and SailfishOS versions have everything except receipt photos and scanning and the home-screen widget.
Their data stays on the computer or phone, in the app's own storage, and syncs with the other devices as usual.
On SailfishOS, swiping right anywhere goes back, as in the system's own apps: an arrow follows the finger, and
whatever is open on top (a dialog, a sheet, a picture) closes first.

**Online**, from any browser: `lphl-fasouli-web.zip` goes on your own Nextcloud server; see
[Online version](#online-version-on-your-nextcloud-server).

Every package is in the release twice: with the version in its name (`lphl-fasouli-3.0.41.apk`,
`lphl-fasouli-3.0.41-x86_64.pacman`, …) and under a fixed name without it (`lphl-fasouli.apk`, …). They are the same
file; the fixed name keeps links such as `…/releases/latest/download/lphl-fasouli.apk` working, and the app's own
update check uses the versioned one. The Mac is the exception: its check reads the release `macos`, which holds the
newest disk image under its fixed name and a `version.json` pointing to that copy.

These links always lead to the latest regular version (betas never become "latest"), for web pages and scripts. The
macOS one leads to the newest disk image instead, which stays on the last good one if a version's macOS build failed
or was switched off:

| Package | Link |
|---|---|
| Android | https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/lphl-fasouli.apk |
| Arch Linux (x86_64) | https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/lphl-fasouli-x86_64.pacman |
| Other Linux (x86_64) | https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/lphl-fasouli-x86_64.AppImage |
| macOS 13+ (Apple silicon and Intel) | https://github.com/azzinder/lphl-chrima-releases/releases/download/macos/lphl-fasouli-macos.dmg |
| SailfishOS (aarch64) | https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/lphl-fasouli-sailfish-aarch64.rpm |
| SailfishOS (armv7hl) | https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/lphl-fasouli-sailfish-armv7hl.rpm |
| Online | https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/lphl-fasouli-web.zip |
| Online, every file's SHA-256 | https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/lphl-fasouli-web.SHA256SUMS |
| Every file's SHA-256 | https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/SHA256SUMS |
| Version details | https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/version.json |

The release page itself: https://github.com/azzinder/lphl-chrima-releases/releases/latest

Coming from Money Dance: Fasouli installs as a separate app. In Money Dance, open **More → Backup & data →
Back up** and save the file; in Fasouli use **Restore backup** with that file, then uninstall Money Dance.
To sync again, connect each device to a new, empty WebDAV folder (the sync folder is now `LPHLChrima/`).

The build history is under **Actions → Build**. Its jobs hand their files to the publishing job through a draft release (`build-<number>`, deleted once published), not artifacts, so builds do not fill the account's Actions storage; a build also deletes the draft releases older builds left. What the publishing job takes from the draft is checked against the SHA-256 each job said of its own files. A push does not stop a build that is running: it waits for it.

<p>
  <img src="docs/screenshots/home.png" width="200" alt="Accounts">
  <img src="docs/screenshots/transactions.png" width="200" alt="Transactions">
  <img src="docs/screenshots/split.png" width="200" alt="Split transaction">
  <img src="docs/screenshots/budget.png" width="200" alt="Budget">
  <img src="docs/screenshots/reports-dark.png" width="200" alt="Reports in dark mode">
  <img src="docs/screenshots/transfer.png" width="200" alt="Transfer between currencies">
</p>

## Features

**Accounts**
- Cash, bank, credit card, savings, investment, cryptocurrency, work, asset and loan/liability accounts
- Each account has its own currency, opening balance and color
- Accounts can be excluded from totals or archived
- The home screen groups accounts by type. **Account order** (below the accounts, or long-press an account) moves
  whole groups and the accounts within each group; the order syncs between devices
- Net worth across all accounts, converted to your main currency
- **Hide amounts**: the eye next to the net worth (or an account's balance) turns every amount into blurred dots, on
  every screen and the widget, until tapped again; percentages, progress bars and charts are hidden with them. What you
  type in, and PDF reports, still show in full
- **Privacy PIN** (Settings, 4 to 8 digits): showing what is blurred or hidden asks for it; hiding never does.
  While amounts are blurred, it is also asked before a saved transaction, account, plan or budget opens (their amounts
  show in full there), and before a backup, CSV, QIF or PDF is made; then not again for five minutes, unless something
  is hidden again or the app is left. Until then nothing gives the amounts away: a search for a number looks in the
  text only, the amount range filter waits for the PIN, and a known payee fills in its category but not its last
  amount. The Collected settings sit behind it (**Locked settings**). Setting it shows a
  **recovery code** once (e.g. `K7QM-2XPA-9TWE`): write it down, it is the only way to set a new PIN if this one is
  forgotten. After five wrong tries it waits, longer each time; after ten only the recovery code helps. The PIN and the code are kept as hashes only, on that
  device, for that space; they are never in a backup, and restoring one leaves what is hidden on the device as it is
- Accounts in another currency (e.g. a bitcoin wallet) also show their value in the main currency and the rate used;
  their transactions in a cryptocurrency show it too
- Cleared and reconciled balances, with one-tap reconciliation

**Second amount: Collected**
- Switch it on in **Settings → Second amount: Collected**: every transaction gets a second amount, **Collected**,
  beside its amount, like a second version of the accounts kept in parallel (e.g. invoiced 300 €, collected 250 €).
  Accounts get a second opening balance too
- Left empty, a second amount counts as nothing in the second version, and the transaction is marked
  **UNFINISHED** in red, like a tag, until it is filled in (0 is an amount like any other). The filters find
  unfinished transactions, or leave them out
- Transfers carry it to the other account (at the transfer's own rate between currencies); split parts have one each,
  and they must add up to the collected total as well as to the amount. Plans can have one for the transactions they
  make
- Both versions side by side: account balances, net worth, the month's and the list's totals, each transaction, day
  totals and budgets show the collected amount next to the amount (marked with a hand and coin). The button next to
  the eye hides it at once; **Settings → Show the collected amounts** shows it again (with the privacy PIN, if set).
  Hidden, it leaves no trace: no field on the forms, no UNFINISHED mark or filter, no version in reports, no column
  in the PDF or CSV, no button. What it holds is kept as it is
- Reports and the PDF report can be made from either version; the PDF's transaction list shows both
- Turning it on with transactions already recorded offers to give them their own amount as collected, or to leave
  them unfinished
- Synced, backed up and exported to CSV (a last `Collected` column, which the CSV import reads too). The eye hides it
  like every amount, and the widget shows the collected net worth while the app shows it

**Books**
- Transactions and balances are kept in books, e.g. one book per year. Everything recorded before books came in is in
  one book named after the year (e.g. 2026)
- **More → Books → New book** opens the next one (the name suggests the next year). For each account choose whether it
  continues, and whether it keeps its balance from the previous book or starts from zero (work and income accounts
  start from zero by default)
- The book button at the top of Home, Activity and Reports switches books, or shows **All books** together (every
  account, across all books). The home-screen widget follows the book shown
- New transactions go into the book shown; the **Book** field on a transaction moves it (with its transfer or split
  parts) to another book later. An account's books and how it starts in each are in its settings
- Categories, payees, tags, currencies, plans and budgets are shared by all books; budgets follow dates, not books
- Books sync between devices and are included in backups

**Transactions**
- Expenses, income and transfers between accounts, including transfers between currencies with the received amount and rate
- Split transactions: one payment across several categories, with a live "remaining" check
- Payees with suggestions; picking a known payee fills in its last category
- Tags, reference or cheque numbers, notes, and statuses (not cleared, cleared, reconciled, void). Lists show each
  transaction's tags as labels in the tag's color next to the payee.
- The amount field is a calculator: type `12,50+3*2`. Both `,` and `.` work as the decimal separator.
- Duplicate, quick status toggle and delete from a menu (long press, the ⋮ of the row, or a right click on a computer);
  a deleted transaction can be brought back with **Undo** for a few seconds
- Leaving a form with unsaved changes asks first
- Search that ignores accents (e.g. `ΚΑΦΕΣ` finds `καφές`), in notes, payee, category, tags, account, reference /
  cheque number and amounts: `45` finds 45.00 to 45.99, `45,50` exactly 45.50 (split parts too)
- Filters by account, type, category (including subcategories and split parts), payee, tag, status, reference /
  cheque number, amount from–to (without sign, in each transaction's currency) and "with attachments"
- Exclude filters: leave out transactions with some tags (e.g. all but `#UNPAID`), categories (with their
  subcategories and split parts) or payees
- Periods by day, week, month, quarter, year or all time, with income, expense and net totals
- Every transaction in a list is numbered 1…N, top to bottom, over what is shown: a new period, account, search or
  filter numbers them again

**Receipts and attachments (Android)**
- Attach receipt photos (camera or gallery) and any other file (PDF, invoice, …) to a transaction.
  Photos are kept at up to 1800 px; tap one to see it full screen, enlarge it (buttons or a double tap), or share it.
- Receipt scanning: photograph a receipt and the app fills in the total, the date and the store, in Greek or
  English. The text is read on the phone (Tesseract OCR); the photo is never uploaded for this.
- Attachments sync between devices, encrypted like the rest of the data, and are included in backups.

**Categories, payees, tags**
- Category tree with two levels of subcategories (e.g. Food › Restaurants › Sushi), icons and colors, and a Greek or English default set
- Create, edit, merge and delete categories; rename, merge and delete payees; manage tags

**Plans and templates**
- Templates for frequent entries
- Recurring plans (daily, weekly, monthly or yearly, every N periods, optional end date)
- Plans wait for you to record or skip each one (a skip can be undone), or are recorded automatically if you say so;
  one whose first date has already passed asks whether the ones before today count too
- With sync, an automatic plan is recorded once however many devices open that day, once they all run this version:
  each waits for its sync pass first, and an occurrence has the same ids on every device. A device with no connection
  records it from the plan as it knows it, and never undoes an edit or deletion made elsewhere, of it or of the plan;
  a deleted one is not recorded again unless a change to the plan makes it due again (as restoring a backup does). A
  device that has not heard yet that the plan's day or repetition changed, or that it changed between a transfer and
  an expense or income, records it as it knew it, so both may stay: delete the one you do not want
- Doubles that devices on older versions record are merged after the next sync pass: of exact copies nobody changed,
  one is kept (written again under new ids) and the others deleted. A changed one stays, and so may its double and
  copies that cannot be told from real transactions. What was changed or deleted by hand on a device that had not
  synced yet counts over the merge, except a status an older version set on one side of a transfer. Rarely, after two
  devices merged in turn, a device that had heard of neither records it late: it may then stay beside one changed on
  another device, or come back after one was deleted there; delete it
- Plans waiting for you are shown on the home screen
- Reminders (Android): a notification on the day a plan falls due, or 1 or 3 days before, at the hour you choose,
  and for manual plans still waiting to be recorded; tapping it opens the plans. Turn them on in **Settings**.
  While a lock is on, with a password or a fingerprint, they show no names or amounts

**Budgets**
- Weekly, monthly, quarterly or yearly budgets, for all accounts or one account, in any currency
- An overall limit plus per-category limits, with progress, overspending and "other spending" lines
- Browse earlier periods

**Reports**
- PDF report of a month, quarter, year or everything (in the book shown, for all accounts or one): totals, expenses
  and income by category, month by month, and optionally every transaction. On Android share it as PDF or print it;
  on Linux and macOS the print dialog prints it or saves it as PDF; on SailfishOS it is saved as a page to print elsewhere.
  Open it from the PDF button on Reports, or from an account's menu
- Accounts in a currency without a rate are left out of totals, reports and budgets, and a note names the currency
- Spending or income by category as a ring chart and ranked list, with drill-down through both levels of subcategories
- Income vs expenses per month or year, with averages and savings rate

**Currencies**
- 57 currencies with correct minor units (JPY 0 digits, BTC 8 digits, …), including gold in troy ounces (XAU),
  British gold sovereigns (XGS, valued by the 7.32 g of gold they contain) and the cryptocurrencies BTC, ETH, SOL,
  XRP, USDT and USDC
- Manual exchange rates, or online updates: currencies from European Central Bank data, gold and cryptocurrencies
  (which the ECB does not publish) from market prices, asked for only if an account has them. The screen names the
  services asked; a new rate more than twice, or less than half, the kept one is used only after a question. Each rate
  is kept with the main currency it is in, so devices with different main currencies read it right
- A new account in a currency without a rate gets it online right away; without one, the app says so instead of
  guessing. (The online version gets its rates from the phone through sync instead.)

**Data**
- Full JSON backup and restore
- Export to CSV (for spreadsheets, UTF-8 with BOM so Excel shows Greek correctly) and QIF (for other finance apps), for all accounts or a single one
- CSV import from banks or other apps: guesses Greek and English column names and the date format, supports separate
  debit/credit columns and a decimal-separator hint, and leaves out rows already recorded (same account, day, amount,
  payee and reference) unless told otherwise
- Restoring a backup keeps this device's sync folder, sign-in and privacy state; with sync on, a restore or **Delete
  all data** reaches every synced device, and the confirmations say so
- Import a full backup from another Android finance app (`.zip`, or encrypted `.enc` with its password) under
  **More → Backup & data**. Accounts, categories, payees, tags, transfers, splits and archived transactions come
  across and are added to what is already there. The file is opened on the device; nothing is uploaded.

**Sync between devices**
- Keeps phones and tablets in step, including a partner's phone, through a folder in your own cloud storage.
  Any WebDAV service works: Nextcloud, Koofr, pCloud, a NAS. There is no Fasouli server.
- With Nextcloud: type its address and choose **Sign in with Nextcloud**. Its sign-in opens in the browser (through
  Authentik or whatever else Nextcloud signs in with); choose **Grant access** and come back. The app gets an app
  password of its own and looks for the folder your other devices sync with anywhere in your Nextcloud (e.g.
  `Documents/Fasouli/2026`); if it finds several you choose one, and you can always type another. It withdraws
  that password when you stop syncing on the device (and if you leave the setup before connecting). Other services,
  or a typed username and app password, work as before.
- If the server stops accepting a device's password ("Wrong username or password", e.g. its app password was removed
  in Nextcloud), **Sign in again** on the sync screen gives it new sign-in details, with Nextcloud or typed in. They
  must reach the same folder (checked with the device's encryption key); the folder, the encryption and the data stay.
  Until then the device does not send the rejected password again by itself (each try is a failed login at the
  server, and servers that count them, e.g. with fail2ban, block the address after a few), nor uses it to withdraw
  it when sync stops; **Sync now** tries once more.
- When sync fails (a rejected password, a missing folder, or no connection for more than a day), the home screen,
  the transactions and every account say so, and open the sync screen to put it right.
- Each sync asks the server once for the devices' folders with their fingerprints (WebDAV ETags) and, once this device
  has uploaded a couple of times and the server has shown on its own folder that an upload changes the folder's
  fingerprint (Nextcloud does; a server that does not, or gives weak ones, is never trusted for this), reads only the
  folders whose fingerprint changed since it last read them. Everything is read again once a day and on **Sync now**,
  so the many one-session folders the online version leaves cost the other devices little
- Syncs automatically when the app opens, about two seconds after each change, and when the app goes to the
  background, or on demand
- Besides its change batches, each device keeps a compact snapshot of its rows in the folder, so a new device (or an
  online session) reads the snapshot instead of every batch ever written
- Only changes are sent. If the same item was edited on two devices, the most recent edit wins.
  Items deleted on one device and used on another are cleaned up safely.
- A new device can take the cloud copy, or merge its own data. Default categories, payees and tags with the
  same name become one item, even across Greek and English. A device that stops syncing keeps noting what changes,
  so connecting it again to the same folder works both ways: "Use the cloud data" also brings back what it uploaded
  earlier, "Combine" keeps what was changed (and deleted) meanwhile.
- A split transaction or a transfer edited on two devices at once stays whole: one device's edit wins entirely.
  Two devices starting the same empty folder at the same moment end up sharing one encryption key.
- A sync file that cannot be read stops only the device it came from: the sync screen names it (not a wrong password),
  the others go on as usual, and this device asks for what the file held. Once that device runs a version after 3.0.81
  too, it sends it again at its next sync. A change this device cannot apply is skipped and counted on the sync screen
  instead of blocking every later one. Changes to parts of the
  data an older app version does not know are kept and applied after the app is updated.
- Devices on different versions are pointed out on the sync screen (and in the notice on the main screens, except a
  newer version outside the online version, whose update the apps offer anyway): **Changes from an older version**
  when changes of the last 30 days from another device left out what this version has (they can look incomplete here;
  each device on a line of its own, named by what its `head.json` says: system, model, the online version's browser, a
  computer's name (Linux, Mac), and version, the online version's sign-ins that say the same on one line; devices from before
  3.0.47 say nothing, so they are named by the first characters of their folder and, where the columns they lack tell,
  as 1.0.x; **Hide** until it happens again; while Collected is hidden, a device that lacks only its columns is not
  pointed out), and **Newer version on another device** when another device's changes carry what this one lacks
  (update this one; online, install the newer version on the server).
- The sync screen also lists the folder's devices (**Devices of the folder**): this one first, then every other device
  that uploaded changes, latest first, named by what its `head.json` says, with its version and its latest upload (the
  head's `updatedAt`, by that device's clock). A device gets a new folder each time it connects (the online version at
  each sign-in), and after 3.0.51 its head says when (`joined`). Folders that name the same device (system and browser
  without their version numbers, model, name) share a line, with the latest one's version, when one ended before the
  next began; two that overlap are two devices (two phones of one model) and show apart by their folder's name; from
  before `joined`, only the online version's sign-ins share a line. This device's earlier folders (its former ids, kept
  across connections, and those that name it and ended before it connected) count on its own line. Those that do not
  name their device (before 3.0.51) have a line each, by their folder's name, except the online version's sign-ins;
  devices from before 3.0.47 also give, where the columns their changes lacked tell, 1.0.x, which Hide on the version
  notice does not forget. Folded under **Older**: lines without changes in the last 30 days, and those that do not
  name their device whose last upload came before a device of their kind that names itself (any kind for those from
  before 3.0.47; this device too) connected. A device with nothing to upload still rewrites its `head.json` once when
  what it says has changed (an update), keeping its batches and its last upload's time; one connected before `joined`
  stands its first sync since in for it, which it neither writes nor uses to claim folders as its own. Each sync notes what the `head.json` files it reads say (a folder deleted
  on the server drops off), and a device updated from a version without the list reads every folder once; until then
  the card says the list follows the next sync.
- Before **Use the cloud data** replaces what this device has, and before another device's changes delete a large part
  of the transactions (at least 50, and 30% of them), a copy goes to the automatic backups (**Backup & data**); the
  sync screen says so. The online version keeps no copies.
- End-to-end encrypted: everything is encrypted on the device (AES-256-GCM) before it is uploaded, with an
  encryption password of at least 12 characters you choose when you start the folder (a folder started earlier with a
  shorter one keeps it). Other devices need that password to join; the cloud service can read none of it: it
  sees that the folder is Fasouli's, how many devices write to it, when they upload, how many attachments there are and
  how large the files are. The password is not stored anywhere else, so it
  cannot be recovered. A device that has once joined keeps the key: to shut a lost one out, stop syncing everywhere and
  start a new folder with a new password.
- Addresses begin with `https://`. Plain `http://` works only inside the local network (a NAS), after a warning.
- Receipt photos and other attachments travel the same way, encrypted.
- The login and the encryption key are kept in the phone's secure storage. Data travels over HTTPS.
- The same data from any browser, through the [online version](#online-version-on-your-nextcloud-server) on your own
  Nextcloud server.

**Home-screen widget (Android)**
- Net worth, this month's income and expenses (hidden while amounts are hidden in the app), and quick **− Expense** /
  **+ Income** buttons that open the form. With second amounts shown in the app, the collected net worth too
- Drawn natively with plain Android views; updates right after changes in the app

**App**
- Greek and English (follows the device language by default)
- A full user guide in the app, in Greek and English (**More → User guide**): every feature, step by step, with a
  search through all of it, links between its sections, and questions and answers. It works offline
- **More → Support Fasouli**: four ways to help with the cost of making it, the same as the LPHL site's support page:
  Liberapay, PayPal, Monero and Bitcoin. Nothing is sent when the page opens: each way opens only when tapped, in
  the browser or a wallet app (`src/lib/support.ts` holds the link and the addresses). **Open in a wallet** is on
  phones only: the computer and SailfishOS versions pass on only web links, and the online page has no wallet app to
  hand one to, so there the address is selected and copied. Each way also shows a QR code, the same as on the site's
  support page, drawn ahead of time (`src/lib/support-qr.ts`). Giving changes nothing in the app, which does not know
  who gave
- Three styles: Classic (teal, rounded), Modernist (red accent, square, Archivo type; Greek text uses
  Inter Tight because Archivo has no Greek letters) and Nocturne (the LPHL site's: always dark, deep blue with a
  lilac accent and a glow, Inter type). Classic and Modernist in light, dark or system theme.
- Two looks, as on the LPHL site: Flat, or Glass in two kinds: Panes (cards as panes of glass over a wallpaper
  tinted with the chosen color) or One pane (each screen on one frosted pane over
  that wallpaper, as on the site, its cards lighter wells in it). Text colors that would not read somewhere on their
  ground take a deeper or lighter shade throughout; browsers also blur what lies under the bars and sheets, elsewhere
  sheets and dialogs are nearly opaque
- Colors: the style's own colors or one of 12 LPHL palettes (LPHL House, Thermaikos, Vardaris, Garden,
  Terracotta, Oil lamp, Vesper, Modernist, Peach, Pistachio, Sky blue, Lilac), each with a light and dark version.
  The lock screen and the home-screen widget follow the chosen colors.
- Text on colored areas (the net-worth card, main buttons): white, as in the palette, or a color of your own
- Whatever the colors, small text keeps a contrast of at least 4.5:1 with its ground and buttons and marks 3:1: a color
  that would not is shown deeper or lighter (`src/theme/colors.ts`). A selected chip also carries a tick, and icons,
  switches, progress bars and charts have names for screen readers
- The week can start on Monday or Sunday
- App lock with Face ID, fingerprint or the device PIN, or with a password of at least 8 characters (600,000 PBKDF2
  rounds; a lock an earlier version made is brought up to that the next time its password is typed). Wrong passwords
  are counted across restarts: after five, each further one makes the next try wait (30 s, doubling up to an hour), on
  the lock screen and in the Security sheets alike; on Android the wait follows the time since the phone started, so
  changing the clock does not shorten it. Every change of a password, and turning the lock off, asks for the current one;
  the fingerprint lock asks for the fingerprint before it goes on or off
- Both locks close the app after 30 seconds in the background (five minutes at most while Fasouli itself sent the user
  to the camera, a file or a sign-in page); on Linux, macOS and SailfishOS the password lock also closes it after 10
  minutes without use. The password lock takes the screens down, closes the database and wipes its key from memory
- While a lock is on, Android keeps the app out of screenshots, recordings and the recent apps (**Allow screenshots** in
  **Security & lock** undoes it)
- The data on the device is encrypted (receipt photos and other attached files are not: only the phone's or the
  computer's own encryption covers them); with the password lock on, it cannot be read without the password, and neither
  can the sync sign-in (the Nextcloud password and the encryption key are sealed with the space's database key, which
  only the password opens; a space's sign-in kept by an earlier version is sealed at that space's first sync after
  updating). On Linux the keys live in the computer's keyring, on a Mac in the Keychain ("Fasouli Safe Storage";
  if macOS is refused access, the app says to reopen it and choose Always Allow, and keeps nothing unprotected); without
  a keyring (and always on SailfishOS) they are kept in
  the app's data folder, so without the password lock **Settings → Security & lock** warns that they are unprotected.
  That screen also keeps **Diagnostics** there: the last starts of the app (how they came about and how long they
  took), when it was hidden or closed, and uncaught errors, for finding problems; nothing in it leaves the device.
  While the password lock is on it notes only what kind of error it was, never its words
- A second password: typing it opens a separate space instead of your data, empty at first. Nothing in the app tells whether one is
  set: every space shows the same lock settings (they never say whether a second password is set), a second password
  set inside the second space opens yet another space, the stored lock settings look the same either way, and
  unlocking takes the same time whichever password is typed. The second space never syncs with or reveals the first:
  it stays on the device unless you set up sync inside it, and then it cannot use the folder another space on the
  device syncs with (the app says so only after that folder's encryption password was typed correctly, so it tells
  nothing to someone without it). For full deniability keep it unsynced: another sync folder is visible, though
  unreadable, to whoever can open the Nextcloud account.
  If the lock is turned off inside the second space, that space opens directly and your data stays locked: to get
  back to it, choose **Password** there and type your real password as the new one.
  The keystore and the file system look the same whether or not a second password exists: the sync entries exist
  from the first start, and every slot's secrets, database file and attachment folder from the moment the lock is
  turned on (a file that has been used is larger and newer than one that has not: that much shows to whoever holds the
  files). The second space starts with only
  the real one's language, currency and look, never its sync or privacy settings; the look stays common to all of them.
  Replacing or removing a second password, and turning the lock off in the real space, deletes what was entered with it
  and ends that space's sync (its sign-in and encryption key go; its Nextcloud app password, sealed with
  that space's key, usually cannot be read to be withdrawn, so nobody holds it any more, and it stays listed in
  Nextcloud's Devices & sessions until removed there).
  While a lock is on, with a password or a fingerprint, the widget hides amounts.
- Guided first-run setup, including "I already use Fasouli on another device" and "I have a backup file"
- At start, after the logo: **Fasouli** and its saying ("Φασούλι το φασούλι γεμίζει το σακούλι" / "Bean by bean, the
  sack fills up.") on your chosen color, for a moment

**Updates**
- The app looks for a new version shortly after it opens and when it comes back, at most twice a day (switch it off,
  or check now, under **Settings → Updates**, also opened by tapping the version at the bottom of **More**)
- When there is one, a card on the first screen says so (**See it**, or **Skip this version**). Once the user agrees,
  the data is backed up on the device; then Android downloads it (the size is shown, with progress and Cancel), checks
  it and opens the installer, which installs it over the current version and keeps the
  data (the first time Android asks to allow installing apps from Fasouli); the Linux and SailfishOS versions
  open the download page, the Mac version downloads the new disk image in the browser (`dmg` in `version.json`; it
  reads only the release `macos`, which each regular version with a disk image refreshes, so a version whose macOS
  build failed leaves Macs on the last image and its link never breaks)
- **Beta versions** (on the same screen) offers the betas too (see **Betas** under Download): on by itself in a beta
  build, off in a regular one; off, a beta build is offered only the next regular version. The Mac has no betas and
  no such switch
- `version.json` carries the APK's SHA-256: the app installs only a download that matches it and is this app, signed
  with the same key as the installed one (`modules/lphl-package`); without a SHA-256 it installs nothing. The Mac
  version shows the disk image's, to compare in Terminal
- An automatic backup is also made before a backup is restored, before everything is deleted (which asks for a typed
  word) and before sync takes a large part of the data away. They hold no receipt photos
- The automatic backups are encrypted with the key of the space they come from (as unreadable as the database without
  the password, and nothing in them tells the spaces apart); **Backup & data → Automatic backups** lists this space's
  and restores one. The six newest of each space are kept. The online version is updated on its server instead

**Erevos** (the private messenger by the same maker)
- The bottom of **More** links to Erevos's download page (`src/lib/erevos.ts`), and so does the guide
- **Remind me in Erevos** (Android): the bell beside a scheduled transaction in **Plans & templates** opens
  `erevos://myself?note=…&due=…`, the plan's next reminder at the reminder time and days before; Erevos asks before
  keeping it in its Chat with myself. The amount stays out while amounts are hidden behind the privacy PIN. For a plan
  with no end date the link adds `&every=1m` (as the plan repeats, `planEvery`), so Erevos reminds again each time, and
  the note has no date
- **Ask for it in Erevos** (Android): an income transaction opens `erevos://pay?a=…&d=…&c=…&w=…&r=t<id>`, a payment
  request Erevos sends to a contact as a card. When they mark it paid, the card's **Mark in Fasouli** opens
  `lphlchrima://paid?r=t<id>` (`src/app/paid.tsx`): **Mark as paid** fills in the Collected amount, or clears the
  transaction without second amounts (`markPaid`, `src/db/repo/transactions.ts`). Only the id is taken from the link
- **Panic app** (Android, `modules/lphl-panic`): Fasouli is a PanicKit responder. A panic app, as Erevos (its **Tell
  other apps**), asks with CONNECT, which opens `lphlchrima://panic` (`src/app/panic.tsx`) for the owner to allow it;
  then its TRIGGER, from that app only (as Android names it, signed as when allowed), closes Fasouli so it opens again
  only through its lock. Nothing is deleted but the cache, where exports wait in the clear, and the home-screen widget
  hides its amounts until Fasouli is opened again (`Panic.close`). Without a lock it only closes: the screen says so.
  An app that asks more than three times in five minutes is not listened to

## Online version (on your Nextcloud server)

For when your own device is not at hand: open `https://your-site/lphl-chrima/` in any browser, sign in with Authentik, then
type the sync encryption password. The page looks the way the site's **Appearance ◐** menu says (style, look,
theme, palette; own colors give their accent) and follows it when it changes there; with nothing chosen there it is
bright orange (#FF6200, the Dutch national team's). Changes in Settings last for the session. Your data appears as on
your other devices, and every change goes back to the server right away, so they have it at their next sync.

- **Sign in with Authentik** opens Nextcloud's own sign-in in a new window (Nextcloud's Login Flow v2): sign in with
  Authentik, then **Grant access**. The page finds the folder your devices
  sync with (or lets you choose or type it), gets an app password of its own and withdraws it when you sign out, are
  signed out after 15 minutes, or close the page (sent as the page starts closing, which Firefox needs). Nextcloud
  names it after the browser; one left behind by a browser that shut down first can be removed under **Settings →
  Security → Devices & sessions**. The Nextcloud window is cut off from the page, and the flow must stay on the same
  site.
- Or sign in with your Nextcloud username and an app password, which stays yours.

- It works with the data your phone already syncs to that Nextcloud (**More → Sync between devices**, address
  `https://your-site/remote.php/dav/files/USERNAME`, or `https://your-site/nextcloud/remote.php/…` when Nextcloud is
  under a path). The sign-in page fills that address in (see `config.json` below).
- Nothing is kept in the browser: the data is downloaded into the page's memory, and the login and keys live only
  there. **More → Sign out** (or closing or reloading the page) leaves nothing behind. After 15 minutes without use it
  signs out by itself, first hiding the data and uploading anything still waiting (measured by the clock, so time asleep
  or in the background counts too). If the server takes nothing for another 10 minutes, it signs out all the same and says
  how many changes were lost. The browser asks before the page is closed with changes not yet uploaded.
- Decryption happens in the browser: the server still only stores and sends encrypted files. Use a Nextcloud app
  password (**Settings → Security → Devices & sessions**), which you can revoke at any time.
- The page talks only to its own site: exchange rates arrive from the other devices through sync (or are typed in), never from
  the rate services.
- Not there: receipt photos, reminders, the widget, updates and the password lock (there is nothing stored to lock).
  Each browser session that changes something appears to the other devices as one more device (a small folder under
  `LPHLChrima/devices/`).
- **As an app (PWA).** The page can be installed with its own icon and window: Chrome or Edge (**Install app**, or the
  install icon in the address bar), an iPhone or iPad (**Share → Add to Home Screen**), Safari on a Mac (**File → Add
  to Dock**). The build adds a web app manifest (`manifest.json`, scope `/lphl-chrima/`, standalone) and its icons
  (`online/pwa/`, named in the page by `online/add-pwa.sh`), and no service worker: none is needed to install, and it
  would keep the app in the browser. The manifest is fetched with the site's cookies (`crossorigin="use-credentials"`),
  so it also loads behind a sign-in gate. The browser keeps only the name, icon and address; the SailfishOS browser
  cannot install it. Where an app of the same site already covers `/lphl-chrima/` (the LPHL portal's, scope `/`),
  Chrome and Edge offer to open the page in that app instead of installing it; Safari is not affected.

### Installing it on the server

`lphl-fasouli-web.zip` (in every release) holds the folder `lphl-chrima/`, `SHA256SUMS` (every file's SHA-256, also in
the release as `lphl-fasouli-web.SHA256SUMS`) and two example configurations. The page must be served at `/lphl-chrima/`
on the **same site** as Nextcloud (browsers only let a page use the WebDAV of its own site). Install it once, and again
for each new version:

- **Apache, a web root with `AllowOverride All`** (e.g. `/srv/http`): copy `lphl-chrima/` there, keeping its hidden
  `.htaccess`, which does the rest (every address inside the app answers with its page; Nextcloud's own rewrite rules
  are switched off for the folder). Nothing else to configure.
- **Apache, the folder elsewhere** (e.g. `/var/www/lphl-chrima`): add the lines of `apache.conf` (an `Alias`) to the
  site's `<VirtualHost>`.
- **nginx**: add the `location` blocks of `nginx.conf` (the folder, and the address typed without its slash) to the
  site's `server { }`, before its other `location`s.

All three also compress the bundle, the WebAssembly and the fonts on the way out (Brotli or gzip on Apache, gzip on
nginx: a first load is 2 to 2.5 MB instead of 6; inside the folder these lists replace the site's own, which seldom
names these types) and tell browsers what to keep: the page is never cached, so a new version shows at once; the hashed
files it names carry a hash of their content in their names and are kept for a year; `sql-wasm-browser.js` and `.wasm`,
which have no hash, are checked with the server at every load (a 304 when unchanged, by the file's date: Apache's
compressors mark ETags with their name, so those are switched off), so the database loader and its WebAssembly are
always of one version; so is every other file, as the app manifest and its icons, so an installed app takes a new one.
Folders are never listed. The desktop
(Linux, macOS) and SailfishOS shells keep the hashed files of their own copy the same way and read the rest afresh
every time; served from the device, they neither compress nor revalidate.

Avoid copying it into Nextcloud's own folder: Nextcloud's integrity check reports it as an extra file and its updates
may remove it. If Nextcloud runs in Docker, add the same `location` or `Alias` to the web server or proxy in front of it.

**Nextcloud under a path.** If Nextcloud is not at the root of the site (e.g. `https://your-site/nextcloud/`), put a
`config.json` next to `index.html`:

```json
{ "nextcloud": "/nextcloud" }
```

It is read once when the page opens (with the site's cookies, so it also works behind a sign-in gate such as
Authentik's forward auth on `/lphl-chrima/`); only a path on the same site is accepted, and without the file Nextcloud
is taken to be at the root. It is the only file the server should add to the folder. Nextcloud's own paths
(`/remote.php`, `/index.php/login/v2`, `/login/v2/…`, `/ocs/…`) must stay outside any such gate.

**Content-Security-Policy.** `.htaccess`, `apache.conf` and `nginx.conf` send this policy; the page loads nothing from
other sites and has been checked, with no violations, under it:

```
default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self';
font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'self'
```

`'wasm-unsafe-eval'` (or the broader `'unsafe-eval'`) lets the database (SQLite in WebAssembly) start; `style-src`
needs `'unsafe-inline'` because the interface sets its styles from script (React Native Web), and without it the
layout falls apart.

They also send `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, a `Permissions-Policy` that turns off
the camera, the microphone, the location and payments, and `Cross-Origin-Opener-Policy: same-origin-allow-popups`. Not
the stricter `same-origin`: the page could then no longer close the Nextcloud window it opens for signing in.

**Keep watching the folder.** A changed file in `lphl-chrima/` would see every user's Nextcloud password and
encryption password as they are typed. Check it against the release with
`cd /srv/http && sha256sum --quiet -c lphl-fasouli-web.SHA256SUMS` (any output means a changed or missing file), and
treat any file not in the list, other than `config.json`, as foreign.

**Installing updates by script.** The latest release's `version.json`
(`https://github.com/azzinder/lphl-chrima-releases/releases/latest/download/version.json`) names the online version
under `web`: `url` (the versioned zip), `size` and `sha256` (of the zip itself). A script can take the zip from there,
check it with `sha256sum`, and only then unzip it and check the files with its `SHA256SUMS`. Going through
`web.url` rather than fetching `…/latest/download/lphl-fasouli-web.zip` beside it keeps the zip and its hash from the
same version, even if a new one is published in between. Take the version from
`release` (`3.0.<build>`) or `build`, not from `version`, which stays `1.0.<build>` for old apps. Install a new
online version together with the apps: devices on an older version than the one that wrote the data leave out what
they do not know (the sync screen of the newer devices says which device it is).

## Website

Fasouli's website (a home page and the user guide, in English and Greek) is built from the app itself: the guide is
the one under **More → User guide** (`src/i18n/guide/`), the donation links, addresses and QR codes are those of
**More → Support Fasouli** (`src/lib/support.ts`, `src/lib/support-qr.ts`). The home pages, the style and the
pictures are in `docs/site/`. One command builds it into a folder:

```bash
python3 docs/site/build.py /path/to/fasouli-site
```

Only Python's standard library is needed. Every link inside the folder is relative and the pages run no script and load
nothing from other sites, so the folder works at an address of its own or inside another site (as `/fasouli/` on the
LPHL site). The links that leave the folder are absolute, as the download links are and as **Open online** is
(`ONLINE_URL` in `build.py`: the online version on LPHL's own server). English is at the top of the folder, Greek under
`el/`. The folder is made anew each time: it must be new, empty or an earlier build of the site, else the script stops
and changes nothing. The buttons of **Download** use the fixed names of the table above, so they always lead to the newest files.
Build it again after a change to the guide or to the support page. `docs/` is outside the app builds, so a change there alone starts none.

For an address of its own, add the address with `--base`: search engines and link previews then get full addresses
(the page's own, its other language, the picture). The LPHL site adds those itself, so its copy is built without it:

```bash
python3 docs/site/build.py /path/to/fasouli-site --base https://fasouli.example.org/
```

## Run it

```bash
npm install
npx expo start
```

Then open the app on your phone with **Expo Go** (scan the QR code), or press `a` for an Android emulator or `w` for the browser.
The home-screen widget needs a real build (the APK above, or `npx expo run:android`), not Expo Go.

To build the APK yourself, as the GitHub workflow does (needs JDK 17 and the Android SDK):

```bash
npx expo prebuild --platform android
cd android && ./gradlew assembleRelease   # → android/app/build/outputs/apk/release/app-release.apk
```

A local build without `android/app/release.keystore` is signed with the debug key. The GitHub build signs with the
project's release key: create it once with `scripts/make-release-keystore.sh` and add the four Actions secrets it
names (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`); without
them the build fails, and it also fails if the APK turns out debug-signed. Keep the keystore and its password in two
safe places outside GitHub, whose secrets cannot be read back: a lost key means every installed app must be uninstalled
once more.

The build also stops if the APK asks for a permission that is not listed (`.github/scripts/check-apk-permissions.sh`;
`app.json` and `plugins/with-permissions.js` take out the ones libraries bring and the app does not need) or if one of
the ready-made native libraries (OpenSSL, Tesseract) is not the file whose SHA-256 is written in
`.github/scripts/check-native-libs.sh`. Once a month the **Pins** workflow (`.github/workflows/pins.yml`) looks for newer
versions of Electron, electron-builder and the actions the builds are pinned to, and fails, so GitHub sends a mail, when
one has aged.

For Play Store builds, use EAS: `npx eas-cli@latest build`.

### Linux, macOS and SailfishOS versions

They run the web build inside a small shell, with `EXPO_PUBLIC_SHELL` telling the app which one (see
`src/lib/shell.ts`). The database is SQLite in WebAssembly ([sql.js](https://github.com/sql-js/sql.js)), kept in the
page's IndexedDB.

- Closing the computer version's window saves what is not saved yet; it asks first when a form has changes or when the
  save failed. SailfishOS ends an app with its window, so there a change is on the disk within a quarter of a second.
- The computer version contacts no one by itself: Chromium's spelling dictionaries, which it would fetch from Google,
  are off on Linux (a Mac uses its own speller).
- SailfishOS keeps saved files in `Documents/Fasouli/`. A name that is taken gets a number: nothing is overwritten.
- The SailfishOS version's local server has its own tests, `sailfish/tests/run.sh` (needs g++, Python and Qt 5's
  development files), which the workflow runs before every build.

```bash
# Desktop (Arch Linux package and AppImage), with Electron
EXPO_PUBLIC_SHELL=electron npx expo export --platform web --output-dir desktop/web
cp node_modules/sql.js/dist/sql-wasm-browser.* desktop/web/
cd desktop && npm ci && npx electron-builder --linux pacman AppImage --x64   # → desktop/dist/

# macOS (.dmg, Apple silicon and Intel): the same desktop/web, on a Mac (the workflow uses GitHub's macOS runner)
cd desktop && npm ci && npx electron-builder --mac dmg --universal   # → desktop/dist/

# SailfishOS (RPM), with the Sailfish SDK (or its Docker image, as the GitHub workflow does)
EXPO_PUBLIC_SHELL=sailfish npx expo export --platform web --output-dir sailfish/web
cp node_modules/sql.js/dist/sql-wasm-browser.* sailfish/web/
cd sailfish && mb2 -t SailfishOS-4.6.0.13-aarch64 build                     # → sailfish/RPMS/
```

The workflow builds the disk image only for regular versions (from `main`), and not at all while the repository
variable `LPHL_MACOS` is `off` (Settings → Secrets and variables → Actions → Variables): macOS runner minutes cost
several times Linux ones. Its check (`.github/scripts/check-mac-dmg.sh`) mounts the image and starts the app on the
runner; the screenshot of its first screen is kept for a week as the run's `mac-check` artifact.

### Online version

The web build with `EXPO_PUBLIC_SHELL=web`, served under `/lphl-chrima` (`LPHL_WEB_BASE`, see `app.config.ts`).
`src/lib/online.ts` keeps its database (sql.js) and secrets in memory only and reads the optional `config.json`;
`online/` has the server configuration; `online/add-pwa.sh` adds the web app manifest and its icons. The build also
writes `SHA256SUMS` for the folder.

```bash
LPHL_WEB_BASE=/lphl-chrima EXPO_PUBLIC_SHELL=web npx expo export --platform web --output-dir online-build/lphl-chrima
cp node_modules/sql.js/dist/sql-wasm-browser.* online/.htaccess online-build/lphl-chrima/
online/add-pwa.sh online-build/lphl-chrima /lphl-chrima
```

## Develop

```bash
npm test            # unit tests: money, dates, recurrence, CSV, receipts, every repository, sync between two devices
                    # (with attachments, snapshots, reconnecting, corrupt files), the lock's keystore shape, and the
                    # Linux versions' database
npm run typecheck   # TypeScript
npm run lint        # ESLint (expo lint)
```

The repository tests run on Node's built-in SQLite (`node:sqlite`), so they need Node 22.13 or newer. The GitHub
workflow runs them, the typecheck and the lint first (on pull requests only those), builds from `main` and `beta` only,
and pins its actions and the SailfishOS SDK image to exact versions.

### Structure

```
src/
  app/            screens (Expo Router: every file is a route)
    (tabs)/       Accounts, Transactions, Reports, Budgets, More
  components/     UI kit, sheets, dialogs, charts, pickers, transaction list, second amount and UNFINISHED mark
  db/
    schema.ts     migrations (PRAGMA user_version)
    sync-schema.ts  change-tracking tables and triggers used by sync
    ids.ts        ids that are unique across devices
    values.ts     what a column takes: values from a file or another device are checked against it
    repo/         data access: accounts, books, transactions, categories, payees & tags,
                  plans, budgets, rates, reports, backup, CSV/QIF import & export
  lib/            pure logic: money, dates, recurrence, CSV, reports, crypto, the transaction form's rules
  lock/           password lock: config, lock screen, second (empty) space, padded keystore slots, counted wrong tries
  sync/           sync engine (transport-agnostic, snapshots, deferred and failed changes, devices on other
                  versions), WebDAV transport, encryption, provider and credentials, finding the sync folder in a
                  Nextcloud account, forgetting a space's sync
  widget/         summary for the Android home-screen widget (*.android.ts; no-ops elsewhere)
  i18n/           Greek and English strings; guide/ holds the user guide (a small Markdown, read by src/lib/guide.ts)
  state/          app context: database, settings, rates, queries
  theme/          colors, spacing and the looks (flat, glass)
modules/
  lphl-widget/    the native Android widget (Kotlin, plain RemoteViews) that draws that summary
  lphl-ocr/       on-device OCR for receipts (Kotlin, Tesseract with Greek and English data)
  lphl-package/   what a downloaded update is: its SHA-256, and whether it is this app with this signature (Kotlin)
  lphl-panic/     answers a panic app: closes the app and empties its cache (Kotlin)
  lphl-window/    the window kept out of screenshots, and the phone's uptime (Kotlin)
desktop/          desktop version for Linux and macOS: Electron around the web build (Arch package, AppImage and the
                  macOS disk image, signed ad hoc); on Linux its windows identify as lphl-chrima (desktopName), like
                  its menu entry, so docks and panels show its icon
sailfish/         SailfishOS version: Qt/QML app with a WebView and a small local server (RPM); tests/ tries the server
online/           the online version's Apache (.htaccess, Alias) and nginx configuration, and its web app manifest
                  and icons (pwa/, added by add-pwa.sh)
assets/images/    icon.svg is the logo; every icon (app, Android layers, notification, splash, favicon, desktop and
                  its Mac icon, online app, SailfishOS, the PDF logo in src/lib/logo.ts) is a PNG made from it
.github/workflows/build.yml   builds all of the above on every push to main and publishes the release
.github/workflows/pins.yml    says once a month which pinned versions have aged
plugins/          config plugins (OpenSSL for the encrypted database, release signing, permissions)
scripts/          make-release-keystore.sh: the release key and the Actions secrets for it
app.config.ts     app.json plus the release build's version (3.0.<build>, Android versionCode) and date
```

Money is stored as integers in minor units (cents). Transfers are two linked rows, one per account; a void one is void on both. Split transactions are a parent row plus one child row per part, and balances only count parent rows.
The second amount is a column beside the amount (`transactions.amount2`, `accounts.opening_balance2`, `plans.amount2`,
schema v7), signed like it; NULL is an empty field (0 in the second version, and the transaction unfinished). Older
versions of the app ignore it when syncing and leave it as it is.

Sync: SQLite triggers record each changed row. On sync, a device lists the other devices' folders under
`LPHLChrima/devices/` (one PROPFIND, with each folder's ETag), downloads the change batches of those whose ETag
changed since it last read them (eight files at a time; every folder once a day, on **Sync now**, and until the server
has proved on the device's own folder that an upload changes the folder's ETag), applies them (the newest version of
each row wins), repairs references to rows deleted elsewhere, and uploads its own changes as a new batch. Each device
only writes its own folder, made with its first upload.
Attachment files are uploaded once to `LPHLChrima/files/<id>` and fetched by the devices that lack them.
Each device's `head.json` also says which app wrote it (`app`: schema, version, kind, from 3.0.47; from 3.0.51 also
its system, model, the online version's browser and a computer's name, which the shells give at `/__about`; the
desktop version on a Mac is the kind `macos`, with macOS's version, the model and chip system_profiler names and the
computer's name); a row that lacks columns this version has comes from an older app, one with columns it lacks from a newer
one (`devicesBehind`, `newerElsewhere`). What each `head.json` read says, with when it was written (`updatedAt`) and when
its device connected (`joined`), is noted for the sync screen's device list (`devicesSeen`).
Every file except `keycheck.json` is encrypted with a key derived from the encryption password (PBKDF2-SHA256,
600,000 rounds, 150,000 in a folder started with 3.0.81 or earlier; native on phones). `keycheck.json` holds the
salt, the rounds and a small encrypted marker used to tell a wrong password.

Encryption at rest: every database is encrypted with its own random 256-bit key: SQLCipher on phones (expo-sqlite
built with SQLCipher; `plugins/with-sqlcipher-openssl.js` ships the OpenSSL library it needs), AES-256-GCM over the
whole file in the Linux, macOS and SailfishOS versions (sql.js keeps the working copy in memory). Databases from earlier versions are
encrypted the first time they are opened (on phones through a copy that replaces the original only when complete).
Without a password lock the key is kept in the device's keystore (Android Keystore; on Linux and macOS the shell's
secret store: the keyring, the Keychain). With the lock, the key exists only sealed by the password (AES-256-GCM with a PBKDF2-SHA256 key), so the data
cannot be read without it. Android's own app backup is off, since a restored database could not be opened without its
key: use **Backup & data** or sync. Attachment files (receipt photos) are not encrypted.

Updates: every release is also published to the public `azzinder/lphl-chrima-releases` as `v3.0.<build>`, with a
`version.json` (version, build, date, the APK's address, size and SHA-256, the same for the online version's zip
under `web`, for installers on the server, and for the macOS disk image under `dmg`, and every file's size and SHA-256
under `files`, which the release also holds as `SHA256SUMS`) that the apps read
from its latest release (`src/lib/updates.ts`); a newer build number is offered. The Mac version reads only the release
`macos` (`MAC_URL`): the last step of each regular build that made a disk image puts that image there under its fixed
name, with a `version.json` pointing to it (both uploaded under temporary names first and then renamed, the image
first, so a failed upload leaves the previous pair). Its `version` stays `1.0.<build>`, the only form versions
before 2 accept, so they still update (version 2 apps read only 1.0 and 2.0, so they show it too); `release`
(`3.0.<build>`) is the version apps from version 3 on show. Betas are
prereleases (`v3.0.<build>-beta`, never "latest"); each also replaces the `version.json` of the release `beta`
there, which beta builds (`LPHL_CHANNEL=beta`, `extra.channel` in `app.config.ts`) read besides the latest. Downloads are taken only from that repository's releases.
Publishing there needs, once: the public repository `azzinder/lphl-chrima-releases` (created with a README), a
fine-grained personal access token with **Contents: Read and write** on that repository only, and that token as the
Actions secret `RELEASES_TOKEN` of this repository (Settings → Secrets and variables → Actions). Without the secret the
step is skipped. Each build also keeps that repository's README, `LICENSE`, `AUTHORS.md`, `CREDITS.md` and the README's pictures the same as here
(`.github/scripts/sync-public-repo.sh`, only what changed), so its page and license stay current. Automatic backups (`src/lib/auto-backup.ts`): `auto-<time>-<random>-<slot>.bak` in the app's private
`backups/` folder (the Linux, macOS and SailfishOS versions: the page's IndexedDB), a header and the backup JSON each sealed with AES-256-GCM
under the space's database key, the second only readable behind the first. Each password slot has its own six; with a password lock on, the
slots without any get files of noise, so the files never show how many spaces are in use.

Sync folders per space: the device keeps one mark per space, in the same positions as the password slots and always
at least four (the unused ones random): an HMAC, under a secret of the device, of the folder's own salt from
`keycheck.json`, so the same folder is recognised whatever address reaches it (`src/sync/folder-marks.ts`).

Lock: the password slots live in the device's secure storage, outside the databases, at least four of them; each holds
a check of its password and its space's sealed database key, unused slots hold random values of the same shape, and
every slot is checked on each unlock. One salt is common to all the slots, so an unlock derives one key (600,000 rounds
of PBKDF2-SHA256) whatever their number. The first password opens `lphl-chrima.db`, the second `lphl-chrima-2.db`
(created as soon as the lock is on), a second password set there `lphl-chrima-3.db`; nothing is opened until one
matches.

## License

Fasouli is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General
Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any
later version. It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; see [LICENSE](LICENSE).
Who makes Fasouli, the role of AI tools and the additional terms of section 7 of the licence (author attribution, marking
changed versions, the name and logo) are in [AUTHORS.md](AUTHORS.md). The About text at the bottom of the More tab
names the licence and opens AUTHORS.md and CREDITS.md in the public repository, **https://github.com/azzinder/lphl-chrima-releases**.
Whoever runs a modified version for others over a network, such as the online version, must offer those users its
source code.

## Third-party components

Every library in the app, and every package used to build it, is listed with its licence in [CREDITS.md](CREDITS.md).
In short:

Receipt scanning uses [Tesseract4Android](https://github.com/adaptech-cz/Tesseract4Android) and the Greek and
English models from [tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast), both under the Apache
License 2.0. The Linux, macOS and SailfishOS versions use [sql.js](https://github.com/sql-js/sql.js) (MIT), the desktop
one (Linux, macOS) [Electron](https://www.electronjs.org/) (MIT) and the SailfishOS one Qt and the Sailfish WebView. The typefaces
[Archivo](https://github.com/Omnibus-Type/Archivo), [Inter Tight](https://github.com/rsms/inter-tight) and
[Inter](https://github.com/rsms/inter) are under the SIL Open Font License 1.1 (from
[@expo-google-fonts](https://github.com/expo/google-fonts), MIT).

## Roadmap

These are not built yet:
- Sync through Google Drive or Dropbox (the engine is ready; each needs an app registration with that provider)
- An iPhone app: the code would run there, but nothing is built or tried
- Split templates
