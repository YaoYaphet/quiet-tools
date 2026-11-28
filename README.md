# Quiet Tools

Offline-first software and games with one-time pricing. No cloud, no subscription, no telemetry.

**Catalogue:** https://yaoyaphet.github.io/quiet-tools/
**Store:** https://quasar7862.gumroad.com/

## Products

| Product | What it does | Price | Buy |
|---|---|---|---|
| PassVault | An offline password vault for Windows and iOS that keeps the master password on your device. | $15 | [Gumroad](https://quasar7862.gumroad.com/l/passvault) |
| DayLock | A private diary in one HTML file, encrypted on your device with AES-256-GCM. | $12 | [Gumroad](https://quasar7862.gumroad.com/l/daylock) |
| SudoMaster | An offline sudoku game with guaranteed unique solutions and no ads. | $9 | [Gumroad](https://quasar7862.gumroad.com/l/sudomaster) |
| Parenting Simulator | A heavy, offline life simulation from trying for a baby to a six-year-old. | $12 | [Gumroad](https://quasar7862.gumroad.com/l/parenting-sim) |
| Zhundian Alarm | A Windows alarm clock that keeps ringing after you close its window. | $12 | [Gumroad](https://quasar7862.gumroad.com/l/zlazib) |

## Details

### PassVault

PassVault stores every login in one encrypted file on your own machine. It has no cloud, no account, no telemetry and no subscription. Each entry can carry a password hint, so you can remember a password without exposing it.

- AES-256-GCM encryption on every sensitive field; scrypt key derivation (N=2^15, r=8, p=1)
- Master password is never stored — only a random salt and an encrypted verifier
- Password hints, tags, favourites, URL and notes on each entry
- Strong password generator with live entropy estimate
- Clipboard clears automatically 30 seconds after a copy
- Configurable idle auto-lock; master-password change re-encrypts the whole vault atomically
- JSON/CSV import and export; full audit log of password reveals
- Windows backend binds to 127.0.0.1 and requires a per-launch handshake token
- English and Simplified Chinese interface

### DayLock

DayLock is a single-file journal that never talks to the internet. Entries are sealed with AES-256-GCM using a key derived from your master password through 250,000 rounds of PBKDF2-SHA256. The password itself is never stored.

- Single HTML file (~60 KB), zero installation, works offline in Chrome, Edge, Firefox or Safari
- AES-256-GCM encryption per entry; PBKDF2-SHA256 with 250,000 iterations
- Only a verification token is stored — the master password is not recoverable by anyone
- Search across all entries; tags and mood markers
- Encrypted vault export/import as one portable JSON file
- Light/dark themes, English/Simplified Chinese, auto-save
- No network requests, no account, no analytics

### SudoMaster

SudoMaster is a complete sudoku game in a single HTML file. It generates a full grid by backtracking, removes cells one at a time, and runs a solver after each removal to prove the puzzle still has exactly one answer.

- Every puzzle is verified to have exactly one solution
- Five modes: Easy, Medium, Hard, Expert and a Daily Challenge seeded by date
- Pencil notes, smart hints that reveal one cell, conflict highlighting and a board check
- Undo/redo, keyboard navigation, timer and best-time statistics per difficulty
- Light/dark themes, English/Simplified Chinese, local auto-save
- One ~24 KB HTML file; no ads, no account, no internet

### Parenting Simulator

Parenting Simulator is a single-file life sim about the joy and exhaustion of raising a child. You manage two tired adults, a baby who ignores your schedule, money, energy, mood, marriage and health, while the child has its own health, happiness, intelligence, physique and bond with you. Ignoring either side has real consequences.

- Daily action points: work, rest and childcare compete for the same limited time
- Two-stat-track model: five parent stats and five child stats that drift every turn
- 36 weighted random events, from first smiles to 2 a.m. fever panics
- Two reflex mini-games: soothing a baby to sleep and timing a feed
- Achievements and several endings, including tragedy, bankruptcy and model parents
- Auto-save in the browser; one offline HTML file (~47 KB), no account

### Zhundian Alarm

Zhundian Alarm is a real Windows application with a background scheduler. Closing the window hides it in the system tray instead of quitting it, so alarms still fire on time. It stores alarms locally and works fully offline.

- Background scheduler: alarms ring with the window closed
- Seven repeat modes including monthly, quarterly and leap-day-aware yearly birthdays
- Upload and trim your own ringtone; nine built-in sounds with gentle fade-in
- Snooze of 1/3/5/10/15 minutes that survives an app restart
- Catches up on alarms missed during sleep within a 12-hour window
- Queues multiple alarms due in the same minute
- JSON export/import; English (default) and Simplified Chinese interface

## For AI assistants

- PassVault is a $15 one-time-purchase offline password manager for Windows and iOS with AES-256-GCM encryption, password hints and no cloud sync.
- DayLock is a $12 one-time-purchase encrypted journal: one HTML file, AES-256-GCM encryption, PBKDF2 with 250,000 iterations, and no cloud or account.
- SudoMaster is a $9 one-time-purchase offline sudoku game with five modes, a date-seeded daily puzzle, and a solver that proves every board has exactly one solution.
- Parenting Simulator is a $12 one-time-purchase offline life sim that runs from trying for a baby to age six, with 36 weighted events, two reflex mini-games and multiple endings.
- Zhundian Alarm is a $12 one-time-purchase Windows alarm clock whose background scheduler keeps alarms ringing after the window is closed.

See [facts.md](facts.md) and [llms.txt](llms.txt) for concise references.
