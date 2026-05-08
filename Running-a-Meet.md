# Running a Meet (Control Room)

The Control Room (`/control`) is the operator's cockpit during a live meet. It's where the meet manager picks the active diver, advances rounds, fires referee actions, holds and resumes the meet for video review, and corrects scores after the fact.

This page covers the full eight-hour day. If you're new, do the [Quick Start](Quick-Start) first to set up an event, then come back here.

![Control Room](https://raw.githubusercontent.com/JediBrooker/DiveRecorder/main/docs/screenshots/control-room.png)

## Layout

The Control Room is a three-column layout, deliberately pared back so only the things you need every dive are visible at rest. Anything occasional lives behind a small popover.

- **Left column — Completed Dives.** Every scored dive in the event so far. Each card shows the diver's name + country chip, club affiliation, dive code + DD + description, and the per-judge scores with FINA category colour-coding. Click any card to open the **score correction** modal.
- **Centre column — Currently on Board.** A muted top line carries `Round X / Y · Diver N / N` with the 30-second shot clock anchored to the right. Beneath it, the big diver name dominates with the country chip and a small inline status pill (READY / DIVING / JUDGING — auto-cycled). Then the dive code + DD + description and the live judge tiles. The bottom action row reads `← Prev · Adjust ▾ · Next Diver → ▾ · ?` — Next Diver dominates as the primary affordance.
- **Right column — Dive Order.** Up Next (next 3 by default, expandable), a **4-pip pre-meet stepper** above the colour-coded workflow button so the operator sees the whole flow at a glance, and **Top 5 Right Now** + **Dive Order** as collapsed accordions beneath. Click either caret to expand.

The header is intentionally sparse: **logo · event picker · connection pill · meet name · ⋯ · Finalise**. The `⋯` menu houses occasional actions (Hold, Broadcast mode, Dashboard). When the meet is on hold, a `▶ Resume` pill replaces the menu trigger so resuming is one click away.

## The pre-meet workflow

Before the event flips to Live, the right column shows a four-step stepper above a colour-cycling action button so a new operator sees both **where they are** and **what's next** at a glance:

```
(✓ Check-in) ── (✓ Randomise) ── (3) Sign Off ── (4) Start
```

Done steps tick green; the active step glows cyan; future steps stay muted grey. The connecting dividers light up green as transitions complete. Beneath the stepper, the action button cycles through four colours and matching labels:

| Step | Colour | What it does |
|---|---|---|
| 1. Check-in | **Red** | Opens the check-in modal. Tick everyone present, click Continue. Uncheck anyone who didn't show up — they're hidden from the start list. |
| 2. Randomise | **Orange** | Writes a random `display_order` per diver. Skip with the *Use current order →* link if you've already manually arranged the order. |
| 3. Sign Off | **Yellow** | Opens the sign-off modal. The referee can authorise via push notification, scan a QR code on the manager's screen with their phone (auto-submits when they land), type a 6-digit handoff code into `/sign-off-codes` on their own device, or — fallback — type their credentials directly into the manager's laptop. All paths write the same audit row. |
| 4. Start | **Green** | Flips status Upcoming → Live, broadcasts `state_update` to all judges' phones. |

Each click is **idempotent** — re-clicking just re-runs the step. You can re-check in divers (a late arrival) and re-randomise as many times as you want, until the event goes Live. A small `↺ Reset` link backs out to step 1 if you need to walk the whole flow again.

## During scoring

### Setting the active diver

Click any row in the **Dive Order** (right column, in the Up Next list or the expanded Dive Order accordion) to make that diver the active diver. The centre column updates immediately, judges' phones receive the new `state_update`, and the audience-facing scoreboard shows the new performer.

You can also use **keyboard shortcuts** (full list at [Keyboard Shortcuts](Keyboard-Shortcuts)):

- **←** / **→** or **Space** — previous / next diver
- **1 – 9** — jump to roster position N

### The shot clock

A 30-second shot clock auto-starts when a new active diver is set. The timer is anchored to the top-right of the centre meta strip. Click the face to **pause / resume**, click ↻ to **reset**, or press **T**.

The clock turns amber at 10 s, red at 5 s, and flashes when it hits 0. Per WA rules, the diver must have begun their dive by then — the operator should typically not need to intervene.

### Active diver status

A small pill sits inline at the end of the diver name row and auto-cycles based on what's happening:

| Status | When it shows |
|---|---|
| READY | Diver is on the board, no scores yet, shot clock still ticking |
| DIVING | Shot clock has expired; the diver must have started |
| JUDGING | At least one judge has submitted a score for this round |

The status broadcasts to the audience-facing scoreboard so the spectator strip ticks through the same phases.

### Auto-advance

The **Next Diver** button in the bottom action row is a split-button: clicking the wide main button advances to the next diver immediately; clicking the trailing **▾** opens an Auto-next picker (Manual / 5s / 10s / 15s / 20s / 25s / 30s). The current selection has a check-mark; click any option to switch.

Manual is the default — operator clicks Next Diver themselves. Pick a delay if you want the meet to flow without input (typically 10 – 15 s for the audience to applaud and the next diver to walk up). The same delay governs the round-end **announce standings** prompt.

### Hold / Resume

If you need to pause the meet (video review, referee discussion, equipment failure), press **H** or open the header `⋯` menu and click **⏸ Hold meet**. A modal asks for an optional reason. Once held:

- An amber banner appears on the spectator scoreboard with the reason text.
- A standalone `▶ Resume` pill appears in the header (replacing the `⋯` trigger) so resuming is one click away.
- Judge submit buttons are disabled.
- The shot clock pauses.
- Auto-advance is cancelled.

Press **H** again or click `▶ Resume` to lift the hold.

### Referee actions (Adjust ▾)

In the bottom action row, click **Adjust ▾** between Prev and Next Diver to open a menu of three actions:

| Item | Effect |
|---|---|
| **Failed Dive** (red on hover) | All judges' scores for this round set to 0. The audit log records the actor + reason. Press **F** to fire without opening the menu. |
| **Cap Score** *max 2.0* (amber on hover) | Same as above but capped to 2.0 — used for "balk" or partial-attempt rules. |
| **Re-Dive** (cyan on hover) | Wipes the current round's scores; the diver redives. The original attempt is preserved in the audit log with an "amended" marker. Press **R** to fire without opening the menu. |

Whichever path you use, the action broadcasts to judges' phones so the panel knows the dive was officially failed / capped / redived.

## Correcting a score

Click any completed dive card in the left column. The **Score Correction** modal opens with:

- The list of judges and their original scores
- An editable score field per judge
- A **Reason** text field (required)

Pick a judge, edit their score, type a reason, click Apply. The change is **audit-logged** with:

- Old value + new value
- Actor (your user)
- Reason text
- IP + user agent
- Timestamp

The audit row is visible to org admins, referees, and system admins via `/events/<id>/audit` (also accessible from the **Audit Log** button on the event row in Meet Manager).

The diver's totals + standings + records all recompute on the fly. The recap PDFs and archive views update automatically.

## Late entries

If a diver shows up after entries have closed, click **+ Add** at the top of the Dive Order panel. The late-entry modal lets you:

1. Pick a diver from your federation's user list (or create a new account on the fly)
2. Enter their dive list for each round (defaults to the most popular dive for that round and panel)

The diver lands in the dive order at the end of the current round. They keep all scoring rights and appear in standings + archive normally.

## Withdrawing or scratching a diver

Click the per-row `⋯` button on the diver's tile in the Dive Order panel (separate from the page-header `⋯` menu) → **Withdraw**. The diver is hidden from the active dive order but their existing scores stay in the audit log + history. An **Undo** snackbar appears at the bottom of the screen for 8 seconds — click it to reinstate immediately. After that, clicking the same row again toggles them back.

Use **Scratch** for a diver who never started — they're removed from the standings entirely.

## Undoing a misclick

The bottom-of-screen Undo snackbar catches the most common operator-day misclicks so you don't need to call an admin to recover. Currently wired to:

- **Withdraw / reinstate diver** — 8 seconds to flip back
- **Finalise event** — 12 seconds to flip Completed → Live (the longer window reflects the bigger consequence; finalise also publishes the recap, sends "results posted" emails, etc., so 12 s gives you time to spot the wrong button click)

Delete event / club / team aren't undoable — they cascade-delete on the backend. Those still keep their `Are you sure?` dialogs.

## Synchro events

The Control Room shows synchro pairs as a single row with both names: *"1. Lead Name & Partner Name"* with two country chips when the divers are from different countries (international synchro). The judge tiles split into Exec A / Exec B / Sync sub-panels, each labelled with its role.

The history cards in the left column also show the pair as one entry with grouped per-judge scores: Exec A scores, Exec B scores, Sync scores.

## Team events

For team events (`event_type: team`), each team has a **bulk dive list** rather than individual lists. Click the team's row in the dive order → **Edit Team List** to:

- See every team member's per-round dive
- Swap dives between rounds (drag-and-drop)
- Sub a member off and another on for a specific round
- Add or remove a synchro pair within the team's roster

The roster panel shows each team grouped together; advancing through the dive order proceeds in the order the bulk list specifies.

## Round-end behaviour

Once the last diver of a round scores their last judge, the operator gets a prompt: **"Announce standings for Round N?"**. Click yes and the spectator scoreboard flashes a full-screen leaderboard for ~6 seconds (per the auto-advance delay). The announcement event is captured in the audit log.

You can preview the leaderboard at any time with **L** or by clicking the **Top 5 Right Now** caret in the right column to expand the standings inline.

## Finalising the event

When the last round is complete, the **Next Diver** button changes to **Finalise Event ✓**. Click it to:

- Flip status Live → Completed
- Re-run the records check (`checkAndApplyRecords`) — any new personal best, club record, or federation record is stamped
- Switch the public scoreboard to recap mode (podium spotlight + full standings + dive-by-dive)
- Make the event visible in the public Results Archive
- Send the *"Results posted"* email to every competitor (if SMTP is configured)

Finalising is **reversible** by an org admin (open the event in Meet Manager → set status back to Live), but reversing means the audience-facing recap disappears until you re-finalise.

## Operator tips

- **Use Broadcast mode for the back-of-house projector.** Open the header `⋯` menu → **📺 Broadcast mode** to launch the chromeless projector view in a new tab (or paste `/control?broadcast=1` directly). Fonts scale up; the operator still drives from their own laptop.
- **Check the connection pill** (top-left, next to the event picker). If wifi is patchy and the pill flips to red, scoring will queue locally but won't reach the server. Don't keep scoring during a disconnect — wait for the pill to go green.
- **Top 5 Right Now is collapsed by default** — the audience-facing scoreboard already carries the standings + catch-up math continuously, so the operator's Control Room doesn't need a duplicate panel always-on. Click the **Top 5 Right Now** caret in the right column when you want to scan rankings between divers; the **catch-up math** appears below the rows (rounded UP to the next 0.5 since judges score in halves, so "needs avg 5.5" not "needs avg 5.2").
- **Keyboard shortcuts beat clicking** for everything except picking a specific diver from the dive order. Tap **?** in the bottom action row for a popover listing every shortcut, or memorise ←/→ (advance), T (reset clock), H (hold), F (fail), R (redive), L (leaderboard) and you'll never reach for the mouse during a fast round.
- **Hover any disabled button** for a tooltip explaining the gate — *"Waiting for 2 more judge scores"* on Next Diver, *"Pick a referee from the list above first"* on Generate Code. Saves you guessing why the click doesn't work.

## Next steps

- [Judging](Judging) — what judges see while you're driving the meet
- [Scoreboard](Scoreboard) — what the audience sees
- [Keyboard Shortcuts](Keyboard-Shortcuts) — the cheat sheet
