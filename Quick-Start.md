# Quick Start

This walks you from a fresh DiveRecorder install to running your first meet end-to-end. About **ten minutes** if you have a database ready and an SMTP account for outbound email (the email steps degrade gracefully if you don't, so you can skip SMTP for a local trial).

## 0. Prerequisites

You need a running DiveRecorder server — see the main [README](https://github.com/JediBrooker/DiveRecorder/blob/main/README.md) for installation. From here on we assume the app is reachable at `https://your-domain.example.com` (or `http://localhost:3000` locally).

## 1. Sign in or register your federation

![Login](https://raw.githubusercontent.com/JediBrooker/DiveRecorder/main/docs/screenshots/login.png)

Go to `/login`. You have three options:

- **Sign in** — if your federation is already set up and an admin has given you an account.
- **Register here** — create a personal account inside an existing federation.
- **Register your org** — create a brand-new federation. Most first-time admins start here.

The system administrator (the person who set up the DiveRecorder server) needs to **approve the federation** before you can sign in. New federations land in `pending` status until then. If you self-host, the bootstrap `admin` account (created by `init.sql`, password `admin`) can approve it from `/users` → org filter.

> **Change the bootstrap admin password the moment you log in.** It's `admin / admin` by default and that's a strong invitation for anyone who knows the project.

## 2. Open the dashboard

![Dashboard](https://raw.githubusercontent.com/JediBrooker/DiveRecorder/main/docs/screenshots/dashboard.png)

After signing in you land on `/dashboard`. The dashboard is a **role-aware home with a tabbed layout** — every part of it adapts to which roles your account holds.

The header carries your name + roles on the left. The top-right account row carries the diver-search box (type a name to jump to that diver's profile), an **Inbox** link (every push notification + in-app banner sent to your account, kept so a missed phone push isn't lost), a **My Profile** link, and Sign Out.

> **On a phone or tablet?** The dashboard adapts. The account row stacks under the welcome name, the tab strip becomes horizontally swipeable (no wrap), and the pulse strip turns into a single-line scrollable bar. Pulse popovers open on tap rather than hover.

Below the header sits the **Pulse strip** — a single line that reads cross-role activity at a glance:

```
🔴 3 LIVE · 📅 2 UPCOMING · 👥 5 PENDING · 🤿 14 days until entries close · ⚖️ 1 judging assignment · 🎓 8 divers coaching · ⚡ Cameron Costa scored 7.5 in 2024 NZL Cup · 4s ago
```

Whatever combination of those signals applies to your roles renders here, always visible regardless of which tab you're on. So a multi-role user (say, an org admin who's also a diver) sees their next meet's entries-close countdown even when looking at the Org Admin tab.

The strip isn't just a static digest — it's interactive in three ways:

- **Click a chip** → switches to that role's tab. `🔴 5 LIVE` jumps to Org Admin, `🤿 14 days` to Diver, `⚖️ 1` to Judge, etc.
- **Hover (or keyboard-focus) a chip** → drops a popover listing the actual items behind the count. Each item is a clickable deep-link — hover `🔴 5 LIVE` and click any of the 5 event names to drop straight into the Control Room with that event preselected. Hover `👥 60 PENDING` to see who's requesting which role; click any one to land in User Manager.
- **Urgency markers in popovers** — items closing within 24 h get an amber "closing soon" pill; role requests older than 7 days get a red "overdue" pill; live judge events get a red "live" pill. Lets you scan a 60-row popover and spot the 2 items that actually need attention now.

The strip is **live** — counts update in real time via socket events when an event flips Live or finalises, when a new role request lands, when a score is corrected. Counts that change *flash cyan* so your eye lands on the change. The 🔴 LIVE chip *breathes* gently while there are live events. A 30-second poll keeps everything in sync as a fallback.

The right edge carries an **activity ticker** (org admins) — a single auto-cycling chip showing the most recent audit row across the federation. Hover pauses the cycle; click jumps to the full Audit Log.

Below the pulse strip, the **Tab strip** has one tab per role you hold plus a permanent **Other** tab for utility surfaces (Scoreboard & Results, Dive Directory, Compare Divers). Each tab badge-counts pending work in that role — `Judge 1`, `Coach 8`, etc.

Each tab renders content scoped to that role:

- **Org Admin** — *What needs your attention* cards (live events 🔴, upcoming events 📅 sorted by entries-close, pending role requests 👥) plus a 7-day **recent activity** feed (score corrections + role changes + event lifecycle events) plus a go-to grid of operator surfaces (Meet Manager, Control Room, User Manager, Audit Log, Clubs, Teams, Assign Judges).
- **Meet Manager** — your events list (live first, then upcoming by entries-close, then 3 most-recent completed) plus a focused go-to grid (Meet Manager, Control Room, Assign Judges).
- **Diver** — *Your next meet* hero card with the entries-close countdown and the dive-list-submitted state, plus a go-to grid (Submit Dive Sheets, My Profile, Compare Divers).
- **Coach** — linked-divers count and a go-to into the Coach Dashboard.
- **Judge** — your assigned events with status + judge slot.
- **Referee** — link to the Sign-Off Codes page.
- **Other** — Scoreboard & Results, Dive Directory, Compare Divers (always available).

**Smart-pick** auto-selects the initial tab on first visit, in priority order:
1. Any LIVE event AND you have an operator role → that operator tab.
2. You're a diver with entries-close in less than 7 days → Diver tab.
3. Pending governance work for an org admin → Org Admin tab.
4. localStorage stamp from a prior visit (if still a valid tab for you).
5. Fallback: most-privileged role you hold.

> **Brand-new federation?** A first-run wizard kicks in automatically — see [§ 2a. First-run setup wizard](#2a-first-run-setup-wizard) below. If you've already created a club + an event (or dismissed it), you'll skip straight to the dashboard.

### 2a. First-run setup wizard

The very first time an org admin lands on the dashboard with zero events and zero clubs, DiveRecorder redirects to `/setup` — a four-step wizard that gets a fresh federation productive in about five minutes:

1. **Welcome** — what's coming next.
2. **Create your first club** — name + an optional 3 – 6 char short code. Clicks through to a one-row club. (You can add more from the Clubs page later.)
3. **Invite your people** — copy a registration link to share in Slack / email / WhatsApp. Anyone who follows it signs up under your federation; you approve their role from User Manager.
4. **Build your first event** — opens Meet Manager with the New Event form ready.

Each step is skip-able. A `Skip setup →` link at the top bails out entirely. The wizard persists a localStorage stamp so it doesn't redirect you again on the next visit, even if you skipped without completing.

## 3. Add a few clubs (optional but realistic)

From the dashboard click **Clubs**. Create one or two clubs (e.g. "Capital Diving Club", "Coastal Aquatics"). Each gets a short code (3–6 chars, e.g. `NZL-1`) that surfaces as a cyan pill next to the club name on the scoreboard.

Clubs are optional — a federation can run a meet without any. They mostly matter for results archives and printed programs where the audience expects to see "who's representing whom".

## 4. Invite users (or let them self-register)

Two paths:

1. **Self-registration.** Send your federation's `/register` link to your divers and judges. They sign up; an admin approves their role from **User Manager**.
2. **Direct creation.** From `/users` click **+ New User**, fill in name + role + (optional) club. Send them their username + a temporary password.

For a quick trial, create at least:

- **5 judges** (panel size for a standard event)
- **3 – 4 divers**
- **1 referee** (used for the pre-meet sign-off)

See [Roles & Permissions](Roles-and-Permissions) for what each role can do.

## 5. Build your first event

![Meet Manager](https://raw.githubusercontent.com/JediBrooker/DiveRecorder/main/docs/screenshots/meet-manager.png)

Click **Meet Manager** from the dashboard. The left column is the **New Event** form; the right column lists your existing events.

Minimum to get an event running:

- **Event Name** — e.g. "Women 3 m Springboard"
- **Event Type** — Individual / Synchro Pair / Team
- **Gender** — Male / Female / Mixed (used for filters and headings)
- **Board / Platform Height** — 1 m, 3 m, 5 m, 7.5 m, 10 m
- **Judge Panel Size** — 5 for individual; **9 or 11** for synchro (World Aquatics rule)
- **Number of Rounds** — typically 5 or 6 for a final, 3 for a trial

Optional but useful:

- **Meet** — bundle this event into a multi-event meet so they share a landing page and printable program.
- **Age Group** — free text (`U14`, `Open`, `Masters 30 – 34`).
- **Per-round DD limits** — common in junior events (rounds 1 – N capped to a max DD).
- **Save as Template** — once you've built a configuration you'll reuse, save it. Future events apply it with one click.

Click **Create Event**. The event lands in your Your Events list with status **Upcoming**.

## 6. Build the roster

From the event's row, click **Edit** and scroll down to the roster panel. Two ways to populate it:

- **Add divers individually** from your federation's user list.
- **Import from CSV** — paste a plain CSV (`username,round_number,dive_code,position`) and the server creates all the dive list rows in one transaction. Per-row errors are reported without failing the whole import.

Divers can also self-submit their lists from `/competitor` while the event is **Upcoming** and `entries_close_at` hasn't passed. See [Diver Portal](Diver-Portal).

## 7. Assign the judging panel

From the event row click **Assign Judges**. Pick a panel from your federation's `judge` users — order matters because judge_number is assigned by position (Judge 1 = panel slot 1).

For synchro events, the panel positions map to roles:

| Panel size | Exec A | Exec B | Sync |
|---|---|---|---|
| 9 | 1 – 2 | 3 – 4 | 5 – 9 |
| 11 | 1 – 3 | 4 – 6 | 7 – 11 |

Judges see their assigned role on the JudgeView so they know which slot they're filling.

## 8. Pick a referee

Add at least one referee to your federation (`User Manager` → grant `referee` role). They don't need to do anything pre-meet, but they're required for the **Sign Off** step in the Control Room before the event can flip to Live.

## 9. Open the Control Room

From the dashboard's "What needs your attention" panel, click your event's `Open Control Room →` card. (Alternatively, open Meet Manager and click the same primary button on the event's row, or navigate directly to `/control` and pick the event from the dropdown.) This is the operator's cockpit during the meet.

Pre-meet, the right column shows a four-step **stepper** above a colour-cycling button so you see the whole flow at a glance:

```
(1) Check-in ─── (2) Randomise ─── (3) Sign Off ─── (4) Start
```

Each step has a matching coloured action button beneath:

1. **Red — Check In Divers.** Opens the check-in modal; tick everyone present, click Continue.
2. **Orange — Randomise Dive Order.** Or skip with the *Use current order →* link if you've already manually arranged the order. Click opens a confirm dialog spelling out what'll happen.
3. **Yellow — Referee Sign Off.** A referee scans a QR code on the manager's screen with their phone (or taps a push notification, types a 6-digit handoff code, or enters credentials directly) to confirm the panel is valid.
4. **Green — Start Event.** Opens the **Pre-Flight Review modal** — a last-chance summary of the event you're about to broadcast: roster size, judge panel composition, referee status, and any warnings (synchro on a 5-judge panel, divers with incomplete dive lists, partial panel, missing referee). Click `▶ Go Live` to flip status Upcoming → Live; the spectator scoreboards start broadcasting immediately.

Done steps tick green in the stepper as you progress, so a new operator never has to remember "what colour came after orange?".

See [Running a Meet](Running-a-Meet) for the full operator playbook including hold/resume, score correction with live preview, late entries, the auto-advance timer, the toast feedback strip (success / error notifications for every async action), and the undo snackbar that catches misclicks (withdraw / finalise).

## 10. Watch the scoreboard

Open `/scoreboard/<event-id>` in another browser window (or another machine on the same network). This is the audience-facing live scoreboard — current performer, live judge scores, standings, catch-up math, Up Next list. Add `?broadcast=1` (or use the **Broadcast** button in the header) for a kiosk-style version that hides the chrome and scales fonts up for a venue projector.

For a phone-friendly spectator URL, the same `/scoreboard/<event-id>` route is responsive — it collapses to a single column on narrow screens.

## 11. After the meet

When the last dive of the last round is scored, the operator clicks **Finalise Event**. Status flips to Completed and:

- The scoreboard switches to a recap layout (podium spotlight, full standings, dive-by-dive breakdown).
- The event appears in the public **Results Archive** (`/scoreboard` with no event id).
- PDFs (program, start list, score sheet, results) are one click away.
- Per-diver profiles update with new PBs, score-trend sparklines, and any new records.

## Next steps

- [Setting Up a Meet](Setting-Up-a-Meet) — deeper dive on event configuration: synchro events, team events, multi-stage progression (prelim → semi → final), event templates, multi-event meet bundles.
- [Running a Meet](Running-a-Meet) — the full operator playbook.
- [Admin Tasks](Admin-Tasks) — managing users, clubs, teams, audit logs.
