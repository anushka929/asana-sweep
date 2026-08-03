# Status Check — Leadership Guide

A plain-English guide to the `status-check` skill. Share this with anyone on the leadership team who wants to run it themselves.

## What it does

Give it a name (or a few names), and it pulls everything assigned to that person in Asana — one-time tasks, standing to-do boards, everything — and sorts it into:

- ✅ **Done** — completed since your last check
- 🔴 **Overdue** — past due, still open
- 🟡 **Due soon** — due in the next few days
- ⏸️ **Waiting on you** — looks blocked pending your input (a best-guess flag, not a certainty — always sanity-check it)
- ⬜ **Pending** — everything else, with no-due-date tasks called out separately
- 📋 **Plan-date hygiene** — flags tasks that *look* current by their Asana due date but are actually old, because the due date kept getting pushed while the original "Planned end date" never changed

It's a pre-check-in cheat sheet — read it in two minutes before a 1:1 or team check-in and you walk in knowing exactly what's open, what's late, and what's quietly gone stale.

It is **read-only**. It never creates, edits, completes, or comments on anything in Asana. It also doesn't score anyone or compute KPI bands — that's a different tool (`week-close`). This one only answers "is Asana on track," nothing else.

## Before you can use it

1. **A Claude Code seat on this system.** If you don't have one yet, ask Anushka to run the `team-onboard` skill for you — a one-time, ~10-minute setup.
2. **Nothing special in Asana.** If you can already see your own tasks and your reportees' tasks in Asana today, you have everything this skill needs — it just reads through the same access you already have.
3. **Claude Code open in the `Nap-Chief-Strategy-main` project folder** — that's where this skill and everyone else's live.

## How to run it

Just type it in plain English — no slash command, no special syntax:

- "status check for Sakshi"
- "how is Ritik doing on Asana"
- "check-in prep for Dipti"
- "status check for me and my team" (name yourself plus your direct reports for one combined view before a group check-in)

If you name two or more people in one go, you get one combined comparison report instead of separate files — handy before a leadership check-in where you want to scan everyone at a glance.

## What you get

A markdown report saved to `my-work/status-check/<name-or-"leadership">-<date>.md`. It reads like a short memo, not a data dump — buckets first, then the specific tasks behind each number.

## Rough edges to know about (so you don't over-trust it)

- **"Waiting on you" is a heuristic.** It's built from Asana task dependencies plus a keyword scan for phrases like "waiting on X." It can miss real blockers and occasionally flag something that isn't really stuck. Treat it as a prompt to double-check, not a verdict.
- **Plan End Date coverage varies a lot by person** — in the first pass across five people it ranged from 53% missing (best) to 95% missing (worst). A low number there isn't this skill's fault; it means that person's board just isn't being kept up with that field.
- **Very large boards can hit a 100-task API limit per pull.** If someone has a huge backlog, there may be a handful more very-old tasks than what's shown — the report will say so explicitly when it happens, it won't pretend to be exhaustive.
- **First run for anyone uses a 7-day "Done" window.** After that, it uses the date of that person's last report so you're not re-reading the same completions every time.

## File locations (for reference)

- Skill definition (what Claude actually follows): `.claude/skills/status-check/SKILL.md`
- This guide: `.claude/skills/status-check/USAGE-GUIDE.md`
- All reports land in: `my-work/status-check/`

## Rollout status

Built and verified by Anushka against five people (2026-08-02/03) — the buckets and the plan-date check both held up against real data. Per the team's standing rule that no new skill goes out to the wider team without Pooja's sign-off, check with Anushka before treating this as an official standing tool everyone should be running.
