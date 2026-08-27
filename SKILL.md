---
name: daily-checkin
description: Start-of-workday check-in ritual — reviews/creates today's checklist in ~/daily-checkin/, carries over unfinished items, and updates the tally. Use at the start of a workday or when asked to check off/add tasks to the daily list.
---

## Goal

A collaborative, standing start-of-workday ritual: a live checkbox list the
user and Claude build and update together, with a same-day archive of
completed items and a lightweight cross-day tally for record-keeping. This
skill is global (not tied to any project) — the daily-checkin folder always
lives at the **absolute path** `~/daily-checkin/`, never relative to the
current working directory.

## Files

- `~/daily-checkin/LATEST.md` — a small pointer file, always **overwritten**
  (never appended) when a day is finalized. Holds only the last finalized
  date, current carry-over items, and the latest summary. This is what gets
  read to resume context — see "Token-saving conventions" below.
- `~/daily-checkin/TALLY.md` — one line per day, appended when that day is
  finalized: `YYYY-MM-DD: X/Y completed`.
- `~/daily-checkin/YYYY-MM-DD.md` — one file per calendar day. Template:

```markdown
# Workday Check-in — YYYY-MM-DD

## Carried over
- [ ] (unfinished items from the prior day, if any)

## Today
- [ ] (items added collaboratively through the day)

## Archive (completed)
- [x] ~~(items get moved/struck through here as they're checked off)~~

## Summary (read this first)
(2-4 sentences: what we worked on/discussed, open threads, anything needed to
pick up tomorrow with no other context. Written/updated at end of day.)
```

## Step 1 — Resolve today's file

1. Determine today's date and the expected path `~/daily-checkin/YYYY-MM-DD.md`.
2. If it exists, read it and present the current `Today` / `Carried over`
   state to the user for review before proceeding.
3. If it does not exist, create it:
   - Read `LATEST.md` (small, constant size) to get the carry-over items and
     summary — do **not** hunt for or read the previous dated file; `LATEST.md`
     is kept authoritative for exactly this purpose.
   - Seed the new file's `Carried over` section with those unfinished items,
     leave `Today` with a blank checkbox, and go through the list with the
     user together — don't just silently populate it.
   - If `LATEST.md` doesn't exist yet (first-ever run), seed with empty
     `Carried over`/`Today` sections.
   - Only fall back to reading an old dated `YYYY-MM-DD.md` file directly if
     the user asks for detail beyond what the summary covers (e.g. "what
     exactly did we decide about X two days ago").

## Step 2 — Open with context, then ask

Every time this skill is invoked, open the conversation with two things, in
order — don't skip straight to "what's up":
1. A brief recap of last time, drawn from `LATEST.md` (or today's own file if
   it already exists and has a summary/carry-over) — a short "here's what we
   did last time" list: the gist of the prior summary plus any carry-over
   items, not a full dump of the old file.
2. Then ask: "What do you want to work on today?"

Keep the recap tight (a few lines/bullets) — it's context to jog memory, not
a re-read of the whole prior day.

## Step 3 — Work the list collaboratively

Throughout the conversation:
- When the user names a task, add it as a new `- [ ]` line under `Today`
  (or `Carried over` if it's a holdover being re-added).
- When a task is done, check it off (`- [x]`) and move the line into
  `Archive (completed)` with a strikethrough (`~~text~~`).
- Never remove or silently drop an item — if something is no longer
  relevant, ask before deleting it, or move it to Archive noting it was
  dropped rather than completed.
- Keep edits incremental (Edit tool), not full-file rewrites, so the
  document stays a reliable shared record.

## Step 4 — Finalize a day

Trigger this when the user signals they're wrapping up, or automatically the
first time a *new* day's file is created (finalize the previous day first):
1. Confirm every `- [x]` item is reflected in `Archive (completed)`.
2. Write or refresh the `Summary` section — short, written so a fresh
   conversation with no other context can pick up the thread tomorrow.
3. Count completed vs. total items for the day and append one line to
   `~/daily-checkin/TALLY.md`: `YYYY-MM-DD: X/Y completed`.
4. Overwrite `~/daily-checkin/LATEST.md` (full rewrite is fine — it's a tiny,
   always-current pointer, not a growing log) with the last-finalized date,
   the still-unfinished carry-over items, and the fresh summary.

## Token-saving conventions

- **Resume from `LATEST.md`, not history.** It's the one file that always
  answers "where did we leave off" in a handful of lines — read it instead of
  scanning the directory or opening a prior dated file.
- **Dated files and `TALLY.md` are archival.** Don't read them unless the
  user explicitly asks about past detail or the record/tally itself — they
  exist for the user's record-keeping, not for Claude's routine context.
- **Overwrite vs. append matches file role.** `LATEST.md` is small and always
  fully replaced (Write). Today's dated file and `TALLY.md` grow by small
  incremental edits (Edit), never full rewrites, so you're not resending
  content that didn't change.
- **Don't re-read a file you just wrote/edited in this session** — trust the
  tool result; only re-read if the user reports something looks wrong.
