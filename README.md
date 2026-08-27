# daily-checkin

A collaborative, standing start-of-workday ritual for Claude Code: a live
checkbox list you and Claude build together each day, with a same-day
archive of completed items and a lightweight cross-day tally for
record-keeping. See `SKILL.md` for the full mechanics.

This repo is the **template** — the reusable tooling with no personal data
in it. Your actual day-to-day notes live in a **private fork** of this repo
(see "Using it" below).

## Setup

1. Fork this repo privately (see below), then clone it as `~/daily-checkin`
   (or clone it anywhere and symlink `~/daily-checkin` to it).
2. Copy `SKILL.md` into `~/.claude/skills/daily-checkin/SKILL.md` so
   Claude Code can invoke it as `/daily-checkin` from any project directory.
3. Optionally keep a local `CLAUDE.md` mirror of the same conventions in
   this folder so Claude picks them up automatically when working directly
   here — not tracked in this repo if your global `.gitignore` excludes
   `CLAUDE.md` (a common convention), but that's fine, it's just a local
   copy of what's already in `SKILL.md`.

## Using it

Run `/daily-checkin` at the start of your workday. Claude will recap what
you worked on last time (from `LATEST.md`) and ask what you want to work on
today. Throughout the day it adds/checks off items collaboratively; at the
end of a day it archives completed items, refreshes the summary, and logs a
tally line.

## Why a public template + private fork

`LATEST.md` and the dated `YYYY-MM-DD.md` files hold your actual task
content, which can include employer-specific details — they're gitignored
here and never pushed to this public repo. Instead:

1. This public repo holds only the reusable skill/template.
2. Fork it privately (`gh repo fork <this-repo> --fork-name daily-checkin-private`,
   then set the fork to private) — that private fork is your real,
   day-to-day instance, with personal files force-added and tracked there.
3. When you change companies, just fork this template again into a fresh
   private repo rather than carrying old employer's task history forward.
