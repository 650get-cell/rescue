# Changelog

All notable changes to the MarTech Rescue Scheduler are listed here.

Version format: `MAJOR.MINOR.PATCH`
- **PATCH** — bug fix, no behavior change for the admin/crew
- **MINOR** — new feature, no breaking changes
- **MAJOR** — anything that changes existing behavior in a way people will notice

Bump the `version` field in `package.json` before each deploy, then add an entry
here describing what changed.

---

## 1.41.0 — 2026-12-17

- Rescue Documents: Edit opens on-screen forms for the Permit, JSA and Air / Entry
  Log, built from each printed layout. Job information fills in automatically
  and prints into the paper layout.
- Finger signatures on the Permit, JSA (8 employees) and Air / Entry Log.
- Each document tile on the job page has Edit and Print buttons.
- Employee name fields (lead, attendant, rescue team, supervisors, entrants, JSA
  signers) show a drop down of everyone on the availability roster; other names
  can still be typed.
- Entries are held only while the page is open until storage is set up with IT.

## 1.40.0 — 2026-12-17

- Rescue Documents opens on the active jobs from the scheduler, with a Blank job
  button for emergency jobs. New public `/api/jobs` returns client name, dates
  and times only.
- Each job has a job information section shared by every document, and an Add
  document menu (Rescue Plan, JSA, Permit, Air / Entry Log).
- Each document prints on its own, filled from the job information. Build book
  prints only the documents ticked.
- Rescue Plan: Collect signature takes finger signatures from the supervisor and
  rescuers named on the plan.
- Home button added to the Rescue Documents header.
- Jobs, documents and signatures are held only while the page is open until
  storage is set up with IT.

## 1.39.0 — 2026-12-09

- Print and Export > Excel now ask for a From and To date and include only the
  days in that range. The dates start out covering the active jobs.
- Print produces its own layout: one month per landscape page, each day listing
  every job's names in the job's colour, leads in bold, nights marked.
- The Excel file is named with the range.

## 1.38.0 — 2026-12-09

- Lead balancing rebuilt so it holds every time Auto-Assign is run. Each lead is
  aimed at an equal share of all the lead seats on the board, and whoever is
  furthest short of that share — relative to the chances he has left — goes
  next. It counts every active job, not just the ones ticked, so the result
  stays level whether jobs are run all at once, one at a time, in any order, or
  re-run after a Clear All.
- Crew days are counted across every active job too.
- "Ignore days worked on jobs that have already finished" renamed "Ignore days
  worked on inactive jobs", which is what it does.

## 1.37.0 — 2026-12-09

- Lead balancing now looks ahead. A lead is ranked by the days he has so far
  plus the days he could still work, so a lead whose availability is about to
  run out gets his turns while he is here instead of waiting in line and then
  being gone.

## 1.36.0 — 2026-12-09

- Lead days are now evened out across every job ticked for the run, not job by
  job.
- Ticked jobs are filled earliest start date first, whatever order they are
  listed in, so a later job sees the days already given out.
- "Keep a lead on one job" now only concerns jobs running at the same time.
  Jobs that follow one another can share a lead.

## 1.35.2 — 2026-12-09

- Fixed: Auto-Assign did nothing when Run was pressed. Removing the
  keep-a-man-on-one-job rule in 1.33.0 also removed two lines the Run button
  needs. Restored, along with the History copy taken before each run.

## 1.35.1 — 2026-12-09

- Assign menu reordered: Clear All moved to the bottom on its own, in red,
  below Lock Dates and History.

## 1.35.0 — 2026-12-09

- Top bar regrouped into one row: Assign (Auto-Assign, Consolidate, Clear All,
  Lock Dates, History), Jobs (Inactive Jobs), Crew (Manage Crew, Availability
  view, Shift Counts), Publish, Print, Export (Excel, Calendar subscription).
- New Print button.

## 1.34.0 — 2026-12-09

- New rule "Keep a lead on one job", on by default. A lead stays on the job he
  has been leading rather than moving between locations. Crew are not affected.

## 1.33.0 — 2026-12-09

- Removed "Keep a man on one job". It split the men between jobs before filling
  started, so what a man got depended entirely on which job he landed on — one
  crew member had 15 days and another 6. Men move between jobs again and the
  days level out.

## 1.32.0 — 2026-12-09

- Lock Dates. Pick a date and everything on or before it is frozen — Auto-Assign
  skips it, Clear All leaves it alone, and the Clear buttons and open slots on
  those days stop responding. Locked days are dimmed and tagged. Change or
  remove the lock from the same box.
- History. A copy of the whole schedule is kept before every Auto-Assign and
  every Clear All, with what caused it and when. Restore puts one back, and
  saves the current state first so a restore can itself be undone. The last 20
  are kept.

## 1.31.0 — 2026-12-09

- Night shifts. A job can be set to run nights in its panel, with its own number
  of men per night (blank uses the day team size).
- The calendar shows a Nights block under the day crew on those jobs, with its
  own lead in bold and its own open slots.
- Auto-assign fills days then nights for each job it is given. Nobody is put on
  both shifts the same day.
- Clear All and Shift Counts both account for night assignments and night leads.

## 1.30.0 — 2026-12-09

- Each calendar day now shows how many men are still free at the bottom of the
  cell — men who marked that day available, are not excluded for the month, and
  are not already working anything that day.
- New "Who is free" button beside Show all, which lists those names under every
  day at once.

## 1.29.0 — 2026-12-09

- New Shift Counts button. Tick any active jobs and it lists every man with his
  days on each of those jobs and his total, most to least, leads in bold.
  Untick a job and the table redraws.

## 1.28.0 — 2026-12-09

- "Keep a man on one job" now only splits the men between jobs whose dates
  actually overlap. Ticking five jobs used to give each one a single lead, so
  one man covered a whole job on his own. Jobs that never run at the same time
  share the same people.
- Job leads show in bold on the calendar.

## 1.27.0 — 2026-12-09

- New rule "Keep a man on one job". With more than one job ticked, the men are
  split between those jobs before filling starts, so each job draws from its own
  set and nobody is moved between locations. It widens to the full roster only
  when none of a job's own men can work a day.
- Added a "Both" choice beside Job leads and Crew. Leads go on every ticked job
  first, then crew, in one run.

## 1.26.1 — 2026-12-09

- "Spread days evenly" now counts a lead's turns on the job being filled, not
  his days everywhere. Work he does on other jobs no longer pushes him to the
  back of the queue, so the leads take turns evenly on each job.

## 1.26.0 — 2026-12-09

- Fairness no longer counts a lead's total days against him the way it does for
  crew. Filling BOP and Tower first left Magnuson with no days on the books, so
  February was handed to him until he caught up.

## 1.25.1 — 2026-12-09

- Fixed: the handover man only appeared when crew were being filled, so a
  leads-only run never showed the overlap. He is now placed on either run, and
  not twice when both are used.

## 1.25.0 — 2026-12-09

- Auto-Assign takes several jobs at once. The job dropdown is now a tick list of
  active jobs with All / None buttons, plus a Job leads / Crew choice. Ticked
  jobs are filled in the order they are listed, each one seeing the men already
  placed by the ones before it.
- The result names each job and what it placed, with any days it came up short.

## 1.24.0 — 2026-12-09

- The handover now runs the other way round: on the outgoing lead's LAST day the
  man taking over works beside him as crew, learning the job, and takes the spot
  the next day. Renamed that rule "Next lead works the last day as crew".
- Fixed: a run was counted in calendar days, so on a Mon-Fri job every weekend
  reset the count and a limit of 7 was never reached. Runs are now counted in
  the job's own working days.
- With Maximum left blank the Minimum is now the whole run: set 7 and a lead
  works 7 days, not 7-and-onwards.
- Fixed: the handover man was worked out while filling the lead spot but placed
  while filling crew, so running Lead and Crew separately never produced one.
  It is now read off the leads already on the calendar and works either way.

## 1.23.0 — 2026-12-09

- Every rule now carries a line underneath saying what happens when it is ticked.
- "Days off after a lead comes off" renamed "Days off before a lead works again".
- "On handover..." renamed "On a lead change the old lead works one more day as crew".

## 1.22.0 — 2026-12-09

- Rewrote the rule list in plain wording and gave every row the same layout, so
  labels no longer run into the boxes beside them.
- Lead and crew rules now both read Minimum days in a row / Maximum days in a
  row. Leave a box blank and that limit does not apply — anyone available can
  be used. A line under the list says so.
- "Count only jobs running in the same window" now reads "Ignore days worked on
  jobs that have already finished".
- Removed the "Configuring month — across the full job range" line. It said
  nothing and could not be changed.

## 1.21.0 — 2026-12-09

- Added "Crew work at most N days in a row", set to 3 and switched on, matching
  the 3-day run asked for. Crew now work 3 days and rotate off instead of 3
  being only a floor.
- Added "Lead works at most N days in a row", blank and switched off. Lead
  changeovers are driven by the swap-day rule.
- Nothing previously capped a run. Rules only set a minimum, so once a pair
  started on a job they stayed on it until their availability ran out and the
  rest of the roster got no work. On High Angle Start that was two men working
  every day from 3 to 26 February.
- Tested with both caps at 7: the same job spread across 13 men.

## 1.20.0 — 2026-12-08

Smoke tested against the real crew and the real BOP Spring Outage dates.

- Crew seats now go to crew. Leads were winning the crew seat too and holding it,
  so most of the roster got no work at all. A lead only sits in a crew seat for
  the one handover day now.
- "Crew work at least N days in a row" now actually holds a man in the crew seat
  for his run instead of being ignored.

## 1.19.3 — 2026-12-08

- Fixed: with a swap day set, the changeover never happened. On the swap day the
  rule still favoured whoever was already in the lead spot, so one man held it
  for the whole job. The spot now passes to someone else on that day.

## 1.19.2 — 2026-12-08

- Removed "Only swap crew on ___". The swap-day rule is leads only.

## 1.19.1 — 2026-12-08

- Split the swap-day rule in two: "Only swap leads on ___" under Leads and
  "Only swap crew on ___" under Crew. Each has its own tick box and day picker,
  both off to start.

## 1.19.0 — 2026-12-08

- New rule: "Only swap people on ___" with a day-of-the-week picker. Starts
  blank and off. With a day chosen, whoever is on a job stays on it every other
  day of the week; changeovers can only land on that day. Applies to the lead
  spot and to crew.

## 1.18.0 — 2026-12-08

- Added "Lead works at least N days in a row" to the rule list. It starts blank
  and switched off; it does nothing until a number is entered.
- Rule list split under Leads / Crew / Both headings.
- Fixed: a man who worked yesterday was being treated as owing days off, so
  leads came off after a single day and the job churned through a different
  pair every day. Days off now apply only when bringing someone back after he
  has actually come off.

## 1.17.0 — 2026-12-08

- Lead tick box moved to the first column in Manage Crew, left of the name.
- Auto-Assign job list grouped by job, with Lead and Crew under each. The
  "everything" option is gone.
- Job dates in that list now read month/day/year.
- Each name on the calendar has a labelled Clear button instead of a small ✕.
- New Clear All button wipes every name off the selected job, across its whole
  date range, after a confirmation.

## 1.16.1 — 2026-12-08

- Removed three settings from the Auto-Assign rule list that weren't asked for:
  how many days a lead holds the lead spot, days off after crew finish, and the
  day-off-within-N-days rule.
- Days off after a lead finishes now accepts 0.

## 1.16.0 — 2026-12-08

Auto-assign rebuilt around job leads and selectable rules.

- Every job now has a **lead slot** (slot 1) and crew slots. Leads are set with a
  Lead checkbox in Manage Crew.
- Auto-assign fills day by day instead of one slot at a time across the whole range,
  so per-day rules are possible. You can run it for the lead slot, the crew slots,
  or everything.
- **Rules to apply** checklist in the Auto-Assign box, each with its own number where
  it has one: lead on site each day, fill the slot anyway if no lead is free, lead
  carryover on handover, minimum lead stint, minimum crew stint, days off after a
  lead stint, days off after a crew stint, day off within N days, leads work more
  shifts, even out crew day counts, count only concurrent jobs. Settings are saved
  and reused, and can be changed per run.
- Auto-assign no longer refuses to run when crew haven't submitted availability. It
  fills what it can and lists where it had to compromise.
- Manual assignment ignores every rule — the fill popup now shows everyone except
  people already working that day.
- Assigning someone by hand marks that day available for them, so the schedule and
  their submitted availability no longer disagree.
- Hand-made assignments are pinned so a re-run fills around them.

## 1.15.0 — 2026-11-19

- **Change:** the full published schedule now needs the admin password. `/schedule_view.html` asks for it, and `/api/published` returns 401 without it.
- **New:** `POST /api/availability/my-published` (phone match) returns only that crew member's own days, with partners on the same job and shift. The Availability page's "See my schedule" button uses it.

## 1.14.0 — 2026-11-19

- **New:** landing page at `/` (`public/index.html`) with links to Availability, Ventilation Calculator and Admin Dashboard. The other admin pages are reached through Admin Dashboard. `/` used to go straight to the availability page.

## 1.13.0 — 2026-11-18

- **Change (Estimates):** simplified the estimator. One schedule line instead of a row per shift: start date, number of days, shift start time, hours per shift, rescuers, trucks per day. The page counts weekdays, Saturdays and Sundays and applies the pay rules to each day. Added travel hours per rescuer (whole job, billed at the travel rate) and lodging (qty × cost with a markup picked from the worksheet list; lodging stays out of the total until a markup is picked). Added job details (quote #, customer, contact, project/area, site address). Removed other labor lines, tooling and the rest of the materials list.
- **New (Estimates):** daily calendar under the estimate, weeks starting Sunday, showing hours and charges per rescuer, truck, admin, day total and week totals. Print prints the estimate and calendar.

## 1.12.0 — 2026-11-18

- Ventilation Calculator also served at the short URL `/ventilation` (public, no login) for sharing with customers.
- Added a Ventilation Calculator link to the availability page header.
- IT handoff refreshed: `HANDOFF.md` rewritten for PostgreSQL storage and current pages/endpoints, `DATABASE_URL` added to `.env.example`, new `db/schema.sql`. `package-lock.json` now points at the public npm registry (14 entries pointed at Replit's internal mirror, which breaks `npm ci` outside Replit).

## 1.11.0 — 2026-11-18

- Added Ventilation Calculator page at `/ventilation.html` (Cube/Cylinder, Radius/Diameter, ventilation time at 7.5x and 10x air exchanges, rounded up to whole minutes).

## 1.10.0 — 2026-11-18

- **New (admin):** Estimates page (`/estimator.html`), linked from a new card on the admin hub. Builds job quotes from shifts (date, start time, rescuers, on-site hours, travel, trucks) using the MarTech pay rules: Mon–Fri 8 ST / 8–12 OT / 12+ DT; weekday shift starting 5 PM or later 8 OT then DT; Saturday 8 OT then DT; Saturday 5 PM start all DT; Sunday all DT. Travel billed flat at the travel rate and does not count toward the 8/12 marks. Admin and trucks per day, no markup. Other labor lines and materials with markup carried over from the Job Estimate Worksheet.
- **New (server):** `GET /api/quotes`, `PUT /api/quotes/:id`, `DELETE /api/quotes/:id` (admin password). Quotes are stored in the database under the `quotes` key.

## 1.9.2 — 2026-08-07

- **Style (scheduler):** version indicator moved from a floating chip in the bottom-left to a small grey line under the "MarTech Rescue" logo in the header. Shows just the version number (e.g. `v1.9.2`). The commit hash is available on hover if anyone needs it.

## 1.9.1 — 2026-08-07

- **Style (scheduler):** squared off the "+ Add job" button, job pills, and legend items on the desktop scheduler (were border-radius 18-20px, now 6px). Consistent with the header buttons and the rest of the app.

## 1.9.0 — 2026-08-07

- **Style (all pages):** removed the round-pill shape from all buttons and chips. Corners are now 6px rounded (same as the header buttons on the scheduler), giving the whole app a squared, uniform look. Applies to Subscribe, Add-to-calendar, Back-to-form, crew pills, mobile Add Job, Publish, add-crew, and all "unassigned" pills.

## 1.8.9 — 2026-08-07

- **Style (scheduler):** month-nav arrow buttons (← →) now match the other header buttons — solid grey with white text instead of transparent.

## 1.8.8 — 2026-08-07

- **Style (scheduler):** all secondary buttons in the header bar (Consolidate, Inactive Jobs, Manage Crew, Availability view, Subscribe, Export Excel) are now solid grey with white text — no longer transparent/faint. Red accent stays on Auto-Assign and Publish for the two main actions.

## 1.8.7 — 2026-08-07

- **Style (scheduler):** Publish button restored to the red brand accent (same style as Auto-Assign). Was previously overridden to black and disappeared into the header background.

## 1.8.6 — 2026-08-07

- **Style (scheduler):** open-shifts chip made bigger and easier to read — number bumped from 18px to 28px, label bumped to 14px stacked on two lines ("OPEN / SHIFTS"), lighter grey for label contrast, more padding.

## 1.8.5 — 2026-08-07

- **Style (scheduler):** open-shifts counter number switched from Syne (display font) to Inter (body font). Cleaner numerals, easier to read.

## 1.8.4 — 2026-08-07

- **Style (scheduler):** open-shifts counter number is now white on the black chip (dropped the semantic red/amber/green color-cycling).

## 1.8.3 — 2026-08-07

- **Style (scheduler):** open-shifts counter red now uses brand red `#c01010` (same as "Mar" in the header logo).

## 1.8.2 — 2026-08-07

- **Style (scheduler):** open-shifts counter red is now pure/saturated (#ff2020) instead of coral/pink. Amber deeper, green cleaner.

## 1.8.1 — 2026-08-07

- **Style (scheduler):** open-shifts counter uses higher-contrast colors against the black chip background — brighter red for "many open," warmer amber for "few," clean green for zero.

## 1.8.0 — 2026-08-07

- **New (scheduler):** open-shifts counter in the header shows how many crew slots across all active jobs still need to be filled. Black chip with big number — red when many open, amber when few, green at zero. Updates automatically.

## 1.7.1 — 2026-08-07

- **Style (scheduler):** Notes pill button now spans the full width of the job config pane, with larger padding and font for easier clicking. Still highlights when notes are attached.

## 1.7.0 — 2026-08-07

- **Style (all pages):** removed all green from the UI. Buttons, pills, badges, and highlights that used to be green are now black or dark grey. The only non-red/black/grey colors left in the app are the pastel job palette on the scheduler and calendar. Affects Subscribe / Copy / See my schedule / crew pills / scheduled-day highlights / success toasts / etc.

## 1.6.2 — 2026-08-07

- **Style (mobile):** job color palette now matches the desktop scheduler exactly — same pastel colors in the same order (Pastel Blue, Mint, Pink, Yellow, Lavender, Peach, Sky, Lilac, Sand, Seafoam, Lemon, LtBlue, Coral, Grey). A given job shows the same color on both mobile and desktop.

## 1.6.1 — 2026-08-07

- **Fix (mobile):** timezone bug where job dates shifted back one day (e.g. an Aug 3 job showed as Aug 2 in the pill, and calendar day-taps found "no jobs" on days that actually had jobs). Root cause: `new Date('YYYY-MM-DD')` parses as UTC midnight, which becomes the previous day in western timezones. Fixed by parsing all date-only strings as local dates.

## 1.6.0 — 2026-08-07

- **New (mobile):** tapping a day on the calendar now opens the day's job detail INLINE between the week rows (Google-Calendar style), instead of scrolling down to a list below. Shows each job on that day with times, filled/needed count, and green pills for assigned crew (dashed red "Unassigned" pills for empty slots). Tap the ✕ or the day again to close. Tap any job in the detail to open the assign modal.

## 1.5.5 — 2026-08-07

- **Style (mobile):** simplified version chip to show only the version number (e.g. `v1.5.5`). Dropped the commit hash from the visible text — the hash is still returned by `/api/version` for anyone who needs it, just not shown in the header.

## 1.5.4 — 2026-08-06

- **Style (mobile):** version indicator changed from red pill to plain grey uppercase text matching the "MOBILE SCHEDULER" subtitle. Sits inline right after it in the header.

## 1.5.3 — 2026-08-06

- **Style (mobile):** version chip moved to the top header, inline next to "MOBILE SCHEDULER" text — red pill with white text, always visible in the sticky header while scrolling.

## 1.5.2 — 2026-08-06

- **Fix (mobile):** version chip was hidden behind the sticky Publish bar. Moved it inline with the "Last published" text at the bottom so it's always visible. Now you can verify at a glance which version is running on your phone.

## 1.5.1 — 2026-08-06

- **Mobile:** tapping a day on the calendar now shows the full assignment for that day inline — each job on that day lists the assigned crew (green pills) plus any unfilled slots (dashed red "Unassigned" pills). No need to open the assign modal just to check who's on what. Tap the job card to open the modal if you want to change anything.

## 1.5.0 — 2026-08-06

- **Mobile scheduler rebuilt around a sticky header:** (1) horizontal-scroll row of pills for jobs in the current month — tap a pill to open that job's assign-crew modal; (2) collapsible + Add Job button that expands the form when tapped and collapses back on save/cancel. Body area (below the sticky header) shows the month calendar grid and a jobs list, with more scroll room than before.

## 1.4.0 — 2026-08-06

- **Redesign (mobile scheduler):** now uses the same card + form layout as the crew availability page — dark header, uppercase field labels, red focus borders. Top: job creation form. Middle: month calendar grid with colored bars per job (tap a day to filter). Bottom: jobs list. Sticky Publish button. Tap a job in the list to open the assign-crew modal, or hit "Edit job" to load it back into the form at the top.

## 1.3.1 — 2026-08-06

- **New (mobile):** compact calendar grid at the top of the mobile scheduler. Each day shows colored bars per job. Tap a day to filter the list below to just that day's jobs. Tap again to clear.

## 1.3.0 — 2026-08-06

- **New:** mobile-friendly scheduler at `/scheduler-mobile.html`. Purpose-built for field use on a phone: sticky top bar with month navigation + big "+ Add Job" button; vertical scrollable job list; tap a job to assign crew day-by-day; sticky Publish button at the bottom. Uses the same data as the desktop scheduler — any change syncs both ways. Also linked as a new tile on the admin hub.

## 1.2.0 — 2026-08-06

- **New:** admin can subscribe to the full schedule (every job, every crew) via a live calendar feed. Click "Subscribe (calendar)" in the scheduler header → modal shows webcal:// and https:// URLs. Works with iOS, Google Calendar, Outlook. Feed auto-refreshes hourly.
- Rotate button revokes the current link and issues a fresh one.

## 1.1.4 — 2026-08-06

- **Style:** "My Schedule" heading larger (22px → 30px). All three top buttons (Subscribe, Add to calendar, Back to form) now the same pill shape and size, in larger 17px font.

## 1.1.3 — 2026-08-06

- **Style:** version chip font bumped from 12px to 14px. Back-to-form pill on See my schedule popup bumped from 14px to 16px. Both easier to read.

## 1.1.2 — 2026-08-06

- **Style:** version chip on admin pages now uses black background with white text (matches the app header). Easier to read against the light page background.

## 1.1.1 — 2026-08-06

- **Fix:** "See my schedule" popup now has a **← Back to form** button in the header. Previously crew had no way to close the popup other than closing the browser tab.

## 1.1.0 — 2026-07-13

- **New:** admin landing page at `/admin.html`. Big button cards linking to Scheduler, Availability View, and the Crew Availability Form. Password-gated. Bookmark it as your admin homepage.
- Same version + commit-hash footer as the other admin pages.
- **Fix:** admin password comparison now trims leading/trailing whitespace so accidental spaces from paste or autofill don't cause "Wrong password."

## 1.0.0 — 2026-07-10

Baseline version. Includes everything currently in production:

- Crew-facing monthly availability form with phone-gated auth
- Admin scheduler with job management, drag-to-assign, per-job notes pill
- "See my schedule" personal calendar view for crew (green button on availability page)
- `/api/myschedule.ics` live calendar subscription feed — auto-updates hourly on subscribed phones
- Per-job notes flow through to the crew's day-detail dialog and calendar event descriptions
- Admin availability view with month-grid calendar showing everyone's submitted days
- Show All Crew toggle on scheduler pickers (assign someone who didn't submit availability)
- Excel calendar export from scheduler with pastel job palette
- Hardened admin auth: `crypto.timingSafeEqual` password check + per-IP rate limiting
- Leading-1 US country code normalization on phone match
- Atomic state.json writes + auto-rotated backups in `data/backups/`
- Version + commit-hash footer on admin pages (this feature)
- `/api/version` public endpoint returning `{version, commit, startedAt}`
