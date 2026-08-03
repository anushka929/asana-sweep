---
name: status-check
description: >-
  On-demand per-person Asana status snapshot — pulls everything assigned to a named
  person (their one-time tasks board + their to-do/recurring board + any other project
  they carry tasks on) and sorts it into done, due, pending, and waiting-on-you. Built
  so any leader can run it on themselves or a reportee before a 1:1 or check-in, and so
  Anushka can run it across multiple leaders before the leadership check-in to see how
  everyone is tracking at a glance. Triggers on "status check for <name>", "how is
  <name> doing on Asana", "pull <name>'s tasks", "what's pending for <name>", "check-in
  prep for <name>", "leadership status check", "is everything on track for <name>".
  Read-only — never creates, edits, or nudges anything in Asana. Disambiguation: this is
  a snapshot of EXISTING assigned work for a named person; drafting NEW work for the
  whole growth team is daily-queue; the weekly team-wide pending-item chase list is
  chief-of-staff; Friday scoring against KPI targets is week-close. This skill has no
  KPI-band or ₹-impact logic — it only answers "is Asana on track", nothing else.
---

# Status Check

A pre-check-in Asana snapshot. One or more named people in, one report out: what's
**done**, what's **due**, what's **pending**, and what's **waiting on the requester's
input**. Nothing here scores anyone or drafts new work — those are `week-close` and
`daily-queue`. This is purely "is Asana on track for this person, yes or no, and here's
the specific list."

Read `CLAUDE.md` first. This skill has no live/shadow distinction — it never writes to
Asana, so it always runs the same way.

## Step 0. Confirm scope

```
Status check for: <name(s) given>
Requester (whose "waiting on you" this flags): <the person running this — you, unless said otherwise>

Since-date for the "Done" bucket:
  - If a prior status-check report exists for this person (my-work/status-check/), use
    its date as the since-date and say so ("since your last check on <date>").
  - Otherwise ask once: "daily or weekly check-in?" → daily = last 1 day, weekly = last 7
    days. Default weekly if unclear.

If checking multiple people in one run, confirm whether this is a leadership rollup
(one combined comparative report) — that is the default whenever 2+ names are given.
```

## Step 1. Resolve the person(s) → their Asana surfaces

For each named person, resolve their assignee GID and their boards by name via the
Asana MCP (`get_projects`/`search_tasks` with `assignee_any=<gid>`) — **re-resolve by
name every run, do not cache GIDs** (they drift; this is the same lesson chief-of-staff
already learned). Expect two board shapes per person, per this org's convention:

- **One-time board** — e.g. "Sakshi's one time tasks", "Anushka's one time tasks" — ad
  hoc tasks with a real due date.
- **To-do / recurring board** — e.g. "Sakshi's To-do (main)", "Dhairya To Do Board" —
  standing/recurring work.

Also sweep any other project where `search_tasks` returns tasks assigned to them
(department boards like "All Marketplaces To do" carry tasks for people across
channels, same caveat daily-queue notes) — the point is **everything assigned to this
person**, not just their personal boards.

Exclude: records/repositories, never task boards — Important Documents / SOP boards,
Employee Details, Leaves/Attendance, Reimbursement, Margins & Sales Numbers. Same
exclusion list as chief-of-staff's Collector A.

Every board in this org carries the same shape of custom fields on each task: **Start
date**, **Planned end date**, **Actual End date** (all plain date fields, manually set)
and **Time Delay** (a read-only formula field — Asana computes it, this skill never
touches or checks it). When pulling tasks, request `custom_fields` scoped tight —
`opt_fields=...,custom_fields.name,custom_fields.date_value,custom_fields.resource_subtype`
— never the bare `custom_fields` field, which drags in every enum field's full option
list (some run 70+ options) and bloats the response for no reason. Also pull `created_at`
for every task — Step 2b needs it.

**Field-name reality check (confirmed by live inspection, not assumed):** several boards
carry more than one custom field that all mean "planned end date" — literal duplicates
named "Planned End Date" (different GIDs, same board template merged twice), plus
variants "Planned Completion Date" and "Planned Planning End date". Do not match a single
field GID. Instead, treat a task as having a plan date if **any** of its custom fields
whose name (lowercased, trimmed) matches `planned.*(end|completion).*date` has a non-null
`date_value` — and if more than one matches with different values, use the **earliest**
one (that's the original commitment; later ones are usually the field getting re-created
by a newer board template, not a real re-plan).

## Step 2. Bucket every task

For each task assigned to the person, pull: name, project/board, due date, created date,
completed status, last-modified date, the four custom-field date values above, and (for
the blocked check) its dependencies and its most recent 2-3 comments.

Sort into exactly one bucket:

1. **✅ Done** — completed, completion date within the since-date window. Outside the
   window, don't list it (that's `week-close`'s job, not this skill's).
2. **🔴 Overdue** — not completed, due date has passed. Report days overdue.
3. **🟡 Due** — not completed, due date within the next 3 days (today/tomorrow/day after).
4. **⏸️ Waiting on [requester]** — not completed, and EITHER:
   - it has an Asana dependency (`blocked_by`) that is itself an incomplete task
     assigned to the requester, OR
   - its name or one of its last 2-3 comments matches blocking language referencing the
     requester — "waiting on <requester>", "need <requester>'s call/approval/input",
     "@<requester>" followed by a question.
   Quote the matched line so the person can see why it landed here. **Label this bucket
   a heuristic** (same convention as daily-queue's ₹-impact heuristics) — it is a best
   guess from dependency + keyword signals, not a certainty. If Step 0's requester
   doesn't match anyone plausible for a task, don't force it into this bucket.
5. **⬜ Pending** — everything else not completed: due date more than 3 days out, or no
   due date at all. Flag no-due-date tasks separately inside this bucket — a task with
   no due date is itself a hygiene gap worth a leader's attention.

A task can only ever land in one bucket — check 4 (waiting-on) before check 5
(pending), so a blocked task doesn't also get listed as plain pending.

## Step 2b. Plan-date hygiene + true-age check

This is orthogonal to Step 2's buckets — every task keeps its bucket from Step 2, but
also picks up zero or more of these flags. The reason this exists: Asana's built-in Due
Date gets pushed forward routinely (a task looks "current" every time someone bumps it),
so **due-date-based overdue counts alone understate how old a task actually is.** The
**Planned end date** custom field is supposed to be the fixed original commitment that
doesn't move — when it's filled in, it's the reliable signal; when it's missing, fall
back to a weaker proxy.

For each incomplete task:

1. **📋 No Planned end date set** — the custom field's `date_value` is null. Flag it,
   don't skip it. This is itself the thing to fix: without it, nobody (including this
   skill) can tell a genuinely fresh task from a due-date-shuffled old one. Tally a count
   per person and call it out specifically for one-time-board tasks — that's the board
   type this field matters most for.
2. **🕰️ Plan date blown, due date re-pushed** (strong signal, only possible when #1
   doesn't apply) — Planned end date is in the past AND the task is still incomplete AND
   current due date is later than the Planned end date (or due date is not overdue at
   all despite the plan date having passed). State both dates side by side: "Planned
   06-15, now due 08-20" — that gap *is* the finding, no need to editorialize further.
3. **🕰️ Old but reads current** (weak fallback, only when Planned end date is missing)
   — task `created_at` is more than ~30 days ago AND current due date is not overdue
   (today or later). This is a heuristic proxy, not proof the due date was literally
   edited — label it exactly that. If you want to confirm rather than guess for a
   specific task, pull `get_task_stories` for it and look for `due_on` change events in
   the activity feed; don't do this for every task, only ones worth a second look before
   flagging them hard.

A task can carry a Step 2 bucket AND one of these flags simultaneously — e.g. a task can
be "🟡 Due soon" per its current due date while also being "🕰️ Old but reads current"
because it's actually been open since March. Show both; that combination is exactly the
disguised-stale pattern this step exists to catch.

## Step 3. Output

**Single person** → `my-work/status-check/<person>-<YYYY-MM-DD>.md`:

```markdown
# Status Check — <Person> — <date>
Since: <since-date> (<source: last report on <date> | daily default | weekly default>)

**At a glance:** <N> done · <N> overdue · <N> due soon · <N> waiting on <requester> · <N> pending (<N> with no due date) · <N> missing Planned end date · <N> flagged old-but-reads-current

## ✅ Done since <since-date>
- <task> — completed <date> — <board>

## 🔴 Overdue
- <task> — due <date>, <D>d overdue — <board> [+ 🕰️/📋 flag if present]

## 🟡 Due soon
- <task> — due <date> — <board> [+ 🕰️/📋 flag if present]

## ⏸️ Waiting on <requester>
- <task> — <board> — why: "<quoted signal>" (heuristic — confirm before assuming it's really stuck)

## ⬜ Pending
- <task> — due <date or "no due date — flag"> — <board> [+ 🕰️/📋 flag if present]

## 📋 Plan-date hygiene (one-time boards especially)
- <count> tasks with no Planned end date set — <list, or "too many to list, see board X">
- <count> tasks where the plan date has blown and the due date got re-pushed — <task> (planned <date>, now due <date>)
- <count> tasks flagged old-but-reads-current (heuristic, no plan date to confirm against) — <task> (created <date>, due <date>)

## Data gaps
<any board that failed to resolve, or connector that errored — say so, don't silently drop it>
```

**Multiple people** (leadership rollup, default whenever 2+ names given) →
`my-work/status-check/leadership-<YYYY-MM-DD>.md`:

```markdown
# Status Check — Leadership Rollup — <date>

| Person | Done | Overdue | Due soon | Waiting on <requester> | Pending | No-due-date |
|---|---|---|---|---|---|---|
| <name> | N | N | N | N | N | N |

(then each person's full section as above, in the same file, same order as the table)
```

## Step 4. Hand back

```
Status check complete: <name(s)>.
File: my-work/status-check/<file>.md

Headline: <the one thing worth saying out loud before the check-in — e.g. "Abdul has
3 overdue + 2 waiting on you" or "Sakshi is clean, nothing overdue">
```

## Guardrails

- **Read-only, always.** Never create, edit, complete, or comment on any Asana task.
  If this skill later earns the right to nudge (Pooja's yes, same as chief-of-staff's
  Step 6), that is a separate change to this file, not a silent default.
- **The "waiting on you" bucket is a heuristic, said plainly.** Never present it as
  confirmed-blocked. Wrong guesses here erode trust in the whole report fast.
- **No score, no band, no verdict.** This skill answers "what's the list", not "is this
  person doing well" — that judgment stays with the leader reading it, or with
  week-close's scoring.
- **Honest about gaps.** A board that doesn't resolve, a connector that errors — say so
  in the report, don't imply all-clear.
- **Actual End date and Time Delay are out of scope.** Time Delay is a read-only formula
  field Asana computes itself; Actual End date is assumed to get set through the team's
  own completion habit. This skill only polices Planned end date, because that's the
  field silently going empty and the one that makes due-date-shuffling invisible.
- **This is new team-facing infrastructure.** Anushka and any leader can use it freely
  for their own check-in prep. Before it is handed to leaders as a standing tool
  everyone runs, it needs one real verification pass (run it on a real person, confirm
  the buckets and the "waiting on" heuristic actually hold up) and Pooja's yes, per the
  standing rule that no new skill/automation ships without it.
