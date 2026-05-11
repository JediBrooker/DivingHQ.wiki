# Scoreboard

The scoreboard is the audience-facing view. It works **anonymously** — no login, no token — so a spectator can open the URL on their phone, drop in halfway through a meet, and immediately see what's happening. It also drives the back-of-house projector via Broadcast mode and overlays an OBS feed via Stream mode.

![Completed meet recap](https://raw.githubusercontent.com/JediBrooker/DiveRecorder/main/docs/screenshots/scoreboard.png)

## Two URLs

| Path | What you get |
|---|---|
| `/scoreboard` | Federation index. Live + Upcoming + Completed events listed; click into any. |
| `/scoreboard/<event-id>` | The live broadcast for one event. |

For a multi-event meet, the **meet landing page** at `/meet/<id>` is a better entry point — it lists every event in the meet with its status, and clicks through to the per-event scoreboard.

## Live broadcast layout

![Live broadcast layout](https://raw.githubusercontent.com/JediBrooker/DiveRecorder/main/docs/screenshots/scoreboard-live.png)

A three-column layout while the event is `Live`:

- **Left column — Completed Dives.** Every scored dive in the event so far. Each card shows the diver, country chip, club affiliation (with team chip when in a team event), dive code + DD + description, and the per-judge scores with World Aquatics category colour-coding. Synchro events show role-grouped panels (Exec A / Exec B / Sync). Filter by diver or round at the top.
- **Centre column — Current Performer.** The active diver. Big diver name, country chip, dive code + DD + description, the live judge tile strip (each judge's score appears as it lands), the dive total when the panel completes, the **catch-up projection** (what the diver needs to overtake the leaders), and the Up Next list.
- **Right column — Standings.** Live rankings; tabs to switch between **Final** (running totals) and **By Round** (per-round leader, with up/down movement arrows between rounds).

When no diver is on the board (between divers, pre-meet) the centre flips to an **On Deck** preview showing the next-up performer with the same shape.

## Recap layout (completed events)

Once the meet manager finalises the event, the layout switches to a recap:

- **Podium spotlight** — top three with diver name, club, total score, country chip
- **Full standings** — every diver, their final total, club, podium medals
- **Dive-by-dive breakdown** — grouped by diver, every dive with all judge scores, World Aquatics-category coloured, dropped scores struck through

PDFs (program, start list, score sheet, results) and a CSV export are one click away from the recap header.

## Judge Ranking Analysis (Completed events)

A card sits between the standings and the highlights panel on every Completed event — **individual, synchro pair, and team alike**. It answers the question: **"What would the standings have been if every judge on the panel had scored unanimously like this one judge?"**

For each judge on the panel and each competing entity (diver, pair, or team — depending on event type) the table shows:

- The entity's **actual** rank + panel-trimmed total (the official result)
- The rank that entity would hold in a hypothetical scenario where the whole panel scored exactly like one judge — one such column per judge on the panel, with the hypothetical total shown beneath the rank on a second line so the magnitude is visible without hovering

Cells where a judge's hypothetical rank disagrees with the official rank are tinted cyan — **pale for a single-position swap** (a normal disagreement in a tight field), **brighter for two or more positions** (the kind that would have re-shuffled the podium). Hovering a cell shows the underlying hypothetical total and the rank delta; hovering a column header shows that judge's identity (`J3 — Maria Schmidt · GER`).

For synchro events each row is a pair (`Lead & Partner`); for team events each row is a team (named, no individual /profile link). For individual events the row label links straight through to the lead diver's `/profile`.

The card is **expanded by default** so spectators see the matrix on first paint; the header still acts as a collapse toggle for anyone who wants a tighter view. The same payload that backs the table also feeds the score-chip tooltip enhancement elsewhere on the page (the "Ranked this dive Nth of M in round R" line).

**CSV / PDF export** buttons at the top of the section produce a federation-reporting-friendly artefact. The CSV carries one row per entity with `actual_rank`, `actual_total`, and `(rank, total)` columns for each judge; the PDF mirrors the on-screen matrix in landscape A4 form. Both endpoints are public — same transparency stance as the rest of the scoreboard.

Loading the section the first time also enhances every score-chip tooltip elsewhere on the recap with the per-round rank that judge gave the diver (see "Click any judge score" below).

## Click any judge score to see the judge's analysis

Every per-judge score chip on the scoreboard — live or recap, individual or synchro, current performer or completed-dives panel — is a clickable link to that judge's public analysis page.

- **Hover** the chip and the tooltip shows the judge's identity: `J3 — Maria Schmidt · GER · Munich Diving Club`. On Completed events the next line tells you where that judge ranked the diver in the round (e.g. `Ranked this dive 2nd of 12 in round 1`). If the chip's score was trimmed off the panel by the World Aquatics rule, that's noted on the next line. The final line tells you "Click to open judge analysis."
- **Click** the chip and you land on `/judge-profile/<judge-id>` — the same public Judge Analysis page covered in [Judging](Judging#judge-analysis--how-am-i-tracking).

The link works for anonymous spectators too — judge profiles are public by design ([Judging](Judging#judge-analysis--how-am-i-tracking) explains the transparency stance). It's the fastest way for a curious viewer to dig into a panel call: tap the chip, see whether the judge has a track record of scoring divers from country X higher than the panel kept-mean, or check their per-board-height bias.

## Catch-up projection

The cyan-tinted block in the centre column tells the audience and the diver themselves what they need to overtake the leaders.

- **Chasing** — `Catch-up — N dives left · currently 3rd` with a row per podium target: `1st  Lead Name  avg 7.5`. The "avg" is the **average judge score** the diver needs across the remaining dives to close the gap, **rounded up to the next achievable half-point** (judges only score in halves, so 5.2 isn't a possible target — 5.5 is). When the math is impossible (would need straight 10s and still come up short), the row reads "not possible".
- **Leading** — `Leading by +X.X` with the runner-up's catch-up math: what they'd need to overtake.
- **Pre** — `No completed dives yet. Lead Diver leads at X.X` — shown for the first diver of the meet.

## Per-round leaderboard pop

When the last diver of a round finishes, the operator can fire an **announce standings** prompt. The scoreboard flashes a full-screen overlay with the per-round leader, top 5, and movement arrows from the previous round. About 6 seconds, then back to the normal layout.

## Hold / Resume banner

If the operator holds the meet (video review, equipment failure, judge discussion), an amber banner spans the top with the reason text. The judge tiles dim slightly. The banner clears automatically when the operator resumes.

## Connection-lost banner

The scoreboard subscribes to the live socket; if your wifi or 4G drops, a red banner appears at the top: *"Connection lost — reconnecting…"*. It clears automatically when the socket comes back. The view freezes on the last-known state during a disconnect — you won't see incremental updates, but you also won't see stale data go silently wrong.

## Broadcast mode (venue projector)

For a back-of-house projector, append `?mode=broadcast` to the scoreboard URL or click **Broadcast** in the header. This:

- Hides the page chrome (header, footer, navigation)
- Scales fonts up so a back-row spectator can read everything
- Tints the background a deeper black for high-contrast projection

Same content, optimised for distance viewing.

### Multi-event broadcast (`/broadcast/all`)

When a venue has **one projector but two pools running concurrently**, point the projector at `/broadcast/all` instead of a single event URL. The view auto-grids every currently-Live event:

| Live events | Layout |
|---|---|
| 1 | Full screen |
| 2 | 50/50 horizontal split |
| 3 – 4 | 2 × 2 grid |
| 5 – 6 | 3 × 2 grid |
| 7+ | 4-column scroll |

The list refreshes every 30 s so events that flip Live → Completed drop out and freshly-flipped events drop in automatically — no operator action required to re-arrange the grid.

Each pane is the same `/scoreboard/<id>/broadcast` view we already ship, running in its own iframe with its own socket connection. Score updates flow live and independently per pane.

#### Picking which events to broadcast

`/broadcast/all` defaults to "everything Live right now." When the venue is running 3+ events but only 2 belong on the projector, the Control Room's **📺 Broadcast…** chooser opens an in-modal sub-picker that lists every Live event with a checkbox. Every Live event is ticked by default; untick what you don't want, then click **Open broadcast (N)** to launch the projector window. The chooser builds a URL of the form:

```
/broadcast/all?ids=evt-2,evt-4
```

The view intersects `?ids=` with the polled Live list, so:

- Events outside the picked set never appear (even if Live)
- Selected events that finish drop out naturally on the next 30 s poll
- Newly-Live events do **not** auto-join the grid — the operator made an explicit choice; we respect it

If every event in the picked subset finishes, the grid swaps to an "All selected events have finished" panel with a one-click **Show all Live events** rescue that strips the `?ids=` filter (newly-Live events will then join the grid as they appear).

A small `operator-selected subset` badge sits next to the event count in the floating chrome whenever a subset filter is active, so a back-of-house viewer can tell at a glance whether they're looking at "everything" or a curated pick.

If the operator ticks *every* Live event, the chooser drops the `?ids=` filter entirely so the resulting URL is the canonical `/broadcast/all` (newly-Live events still auto-join). The picker is skipped when there are 0 or 1 Live events — there's nothing to pick between.

The Control Room also has its own kiosk toggle (`/control?broadcast=1`) for the operator's own laptop, if the laptop IS the projector.

## Stream Overlay (for OBS)

The header's **Stream Overlay** button gives you a transparent-background overlay perfect for compositing into a video feed:

- Lower-third strip with current performer + dive code + live judge scores
- Auto-fades when no performer is on the board
- Full-screen transitions for podium announcements

Drop the URL into an OBS Browser Source layer and key out the transparent regions.

## Public meet landing page

If the event is part of a multi-event meet, the meet's public page at `/meet/<id>` shows:

- **Meet hero** — name, dates, venue, federation logo, optional sponsor branding
- **Live / Upcoming / Completed counts** — at-a-glance status of how the meet is progressing
- **Event grid** — every event in the meet, status pill, click-through to its scoreboard
- **📄 Program export…** — opens a chooser modal for a printable / spreadsheet-friendly meet program (see below)

### Program export

The **📄 Program export…** button at the top of the meet landing page builds a customisable program. The event schedule (name, format, age group, gender, height, rounds, judges, scheduled time, competitor count, status) is always included; tick which optional sections to add, then download as **PDF** or **CSV**:

| Optional section | What it adds |
|---|---|
| **Dive lists** | Every diver in start-order with their per-round dives (code · position · DD · description, with the board height surfaced on mixed-board events). Withdrawn divers and reserves are listed too so the printed program matches the live scoreboard's start list. |
| **Judge panels** | Per-event panel — J-number, name, country. |
| **Estimated event duration** | A per-event ETA + a meet-total summary at the end of the document. Pairs with a cadence picker — **30 s / 45 s / 60 s per dive** — to suit different federation pacing (tight 30 s for a shot-clocked meet, 60 s for a junior meet with deliberate warm-ups). The math is `competitor_count × total_rounds × seconds_per_dive` (synchro pairs counted as one dive); the document notes the figure excludes warm-ups, between-event resets, and ceremonies. |

The **CSV** mirrors the PDF — same data, flat shape. Each row carries a `section` column (`event` / `judge` / `dive`) so a federation analyst can filter to just the rows they want and pivot. Backend endpoints:

```
GET /api/meets/:id/program.pdf?include=dive_lists,judges,timing&seconds_per_dive=45
GET /api/meets/:id/program.csv?include=dive_lists,judges,timing&seconds_per_dive=45
```

Both endpoints are public — same transparency stance as the rest of the meet page. Omit `?include=` for the legacy schedule-only program.

## Results Archive

`/scoreboard` (with no event id) is also the **Results Archive** — a browseable index of every completed meet across the entire DiveRecorder install. Filters at the top:

![Results Archive](https://raw.githubusercontent.com/JediBrooker/DiveRecorder/main/docs/screenshots/results-archive.png)

- **Search** — across event name, org name, country
- **Country** — list of every federation that's run a meet
- **Year** — chronological filter
- **Height** — 1 m / 3 m / 5 m / 7.5 m / 10 m
- **Club** — every club that's had a diver in any meet
- **Status** — Completed (default) / Live / Upcoming

Each event card shows the **competitor count** and **club count** so you can see meet size at a glance. PDFs are one click away.

A CSV export of the filtered list is available too — useful for federation reporting.

## Spectator-side performance

The scoreboard is **PWA-installable**. On iOS / Android / desktop Chrome, look for "Add to Home Screen" / "Install" — the page becomes a standalone app with a service-worker cache. Effects:

- **Faster reloads.** Cached assets serve instantly while the network update fetches in the background.
- **Resilient on flaky 4G.** A drop doesn't blank the page — the last good state stays painted.
- **No browser chrome.** Full-screen scoreboard on phones.

The scoreboard intentionally never asks for location, contacts, camera, or any other permission — installation is purely about caching and the chromeless launch experience.

## What spectators can NOT see

- Dive lists for events that aren't yet Live (locked to authenticated users — divers don't want their game plan public the day before)
- The score audit log (visible to org admins, referees, system admins via the Audit Log button)
- Pending records still under federation review
- Any data from a meet whose org status is `pending` or `suspended`

Everything else — every score, every standing, every PDF — is openly viewable without an account.
