# Status Check — Sakshi, Dipti, Palak, Sheetal, Ritik — 2026-08-02

Since: 2026-07-26 (7-day "Done" window). Sakshi/Ritik/Dipti/Palak were run a few hours earlier today under this same window — rather than reset to "since this morning" for a same-day scope expansion, this re-run keeps the original 2026-07-26 window for all five so the numbers stay comparable. Sheetal is a first run (no prior report to diff against).
Requester (whose "waiting on" this flags): Anushka

**Read this note before the table:** two of these four people carry a large volume of very old, undated, or long-overdue Asana tasks — mostly recurring daily/weekly checklist templates and a genuine abandoned-backlog problem the org already knows about (same pattern `chief-of-staff` flags as the "~3k unassigned tasks" issue). Per the skill's own rule, those are **counted, not listed one-by-one** — the detail sections below show only the tasks that are actually actionable right now.

| Person | Done (7d) | Overdue (current) | Overdue (ancient >60d, hygiene) | Due soon (Aug 2–4) | Waiting on Anushka | Pending (dated) | No due date | Missing Plan End Date (one-time board) |
|---|---|---|---|---|---|---|---|---|
| Sakshi | 3 | 30 | 69 | 1 | 0 | 0 | 0 | 81 / 98 |
| Dipti | 40 | 8 | 0 | 14 | 0 | 14 | 30 | ~52 / 55 (see note below) |
| Palak | 2 | 16 | 27 | 3 | 0 | 3 | 27 | 94 / 100 |
| Sheetal | 52 | 63 | 7 | 11 | not checked | 9 | 10 | 53 / 100 |
| Ritik | 7 | 0 | 0 | 19 | 0 | 25 | 56 | 82 / 86 |

*(Palak's "Overdue (current)" = 14 tasks due 2026-07-31 + 2 due 2026-08-01 — both dates fall right at/after her 2026-07-30 resignation, not a real performance signal. Sheetal's "Overdue" is dominated by 07-28–08-01 items — see her section; her one-time board and her overall task list both hit the API's 100-item page cap, so there may be a handful more very-old tasks not shown — flagging per the skill's "no silent caps" rule rather than implying this is exhaustive.)*

---

## 📋 Plan-date hygiene — new check, added after this run per Anushka's request

**What this checks:** every board carries a "Planned end date" custom field (in addition to Asana's ordinary Due Date) that's supposed to hold the *original* committed date. Due Date gets pushed forward routinely; Planned end date isn't supposed to move. Cross-checking the two catches tasks that read as "current" on their due date but are actually old and have just been re-dated repeatedly.

**Field-name reality check:** this workspace doesn't have one consistent field — some boards carry two different custom fields both literally named "Planned End Date" (different IDs, leftover from merged board templates), plus variants "Planned Completion Date" and "Planned Planning End date". All of the counts below treat any of these as "a plan date," using the earliest one where more than one is set.

**Coverage is low almost everywhere** — most one-time-board tasks simply never got a Planned End Date filled in:
- Sakshi: 81 of 98 one-time tasks (83%) have no plan date at all.
- Ritik: 82 of 86 (95%).
- Palak: 94 of 100 (94%).
- Sheetal: 53 of 100 (53%) — noticeably better than everyone else. Her one-time board also has more `due_on` coverage generally (48/100 vs Sakshi's 28/98), suggesting her board is simply better-maintained day to day.
- Dipti: her one-time board mixes several field-template generations (some tasks carry 2–3 differently-named plan-date fields, some none). A hand count on ~55 of her one-time tasks found only 3 with any plan date set (~5%) — the worst coverage of the five, and the number above the fold is approximate because of the template mess, not because the finding is soft.

**Confirmed disguised-stale tasks (plan date blown, but current due date doesn't look overdue) — the exact pattern Anushka flagged:**
- **Ritik — "NPS through flowcall"**: planned 2026-06-20, now due 2026-08-03 (in his "due soon" list above) — re-pushed ~6 weeks.
- **Ritik — "CX360 - Unified CRM Panel"**: planned 2026-06-30, now due 2026-08-03 — same pattern, ~5 weeks of drift.
- **Ritik — "Get Anushka's CRM number enabled for calls & chats"**: planned 2026-05-21, no due date at all now — over 10 weeks old, fell off the radar entirely.
- **Ritik — "Start AI calling with COD orders first"**: planned 2026-05-22, no due date — same, ~10 weeks stale.
- **Sakshi — "Find strategy on how to move cred audience to our website"**: planned 2026-05-27, no due date — over 2 months since the original commitment, never re-dated.
- **Palak — "Socials x Accounts Structure"**: planned 2026-05-09, no due date.
- **Palak — "Indian jersey plan"**: planned 2026-03-03, no due date — 5 months stale.
- **Palak — "Riyan transition (Naruto Metro)"**: planned 2025-09-05(!), no due date — nearly a year old, was never going to surface in a due-date-only view.
- **Dipti — "System to measure weekly performance of newly launched styles"**: planned 2026-06-06/06-10 (two duplicate plan-date fields, both from before today), now due 2026-08-05 — already flagged earlier for its unassigned blocker; this confirms it's also ~2 months older than its due date suggests.
- **Sheetal — "Pull the list of ~18 slow-moving products from demand planning by Tuesday"**: planned 2026-07-31, now due 2026-08-03 — only 2 days of drift, minor, but included for completeness since she's otherwise the cleanest of the five on this check.

These are the clearest proof of the exact failure mode Anushka described: due dates get pushed (or dropped entirely) while the task quietly ages. Four of Ritik's items above were sitting in his "due soon" / "pending, no due date" buckets in the table above looking perfectly normal — this cross-check is what makes them visible.

---

## Sakshi C

### ✅ Done since 2026-07-26
- Create a roadmap for Sejal — completed 2026-08-01
- Share screenshot of numbers and CM2 for website and MP — completed 2026-07-30 (due 2026-07-27) — *Sakshi's To-do (main)*
- Guide Dipti for winter prices, existing inventory — completed 2026-07-28 (due 2026-07-24) — *Sakshi's one time tasks*

### 🔴 Overdue (real, due since 2026-06-06 — 30 tasks)
- 2026-07-31 — Things that can be automated through AI: Marketplace
- 2026-07-31 — Create a 2 months roadmap for "how will I approach"
- 2026-07-31 — Document where did my time go
- 2026-07-31 — Check CM2 channel wise
- 2026-07-31 — 15 minutes daily team standup
- 2026-07-31 — Check Progress for clearance strategies as discussed
- 2026-07-31 — Weekly check in with marketplaces team
- 2026-07-30 — Check Zilo onboarding with Sejal — *Sakshi's delegations*
- 2026-07-30 — Overview Winter 26 batch timelines
- 2026-07-30 — Check daily team target progress
- 2026-07-30 — Check daily reportings: Channel wise
- 2026-07-30 — Put down all your challenges for the day
- 2026-07-29 — Monthly target planning all channels
- 2026-07-29 — Have Sejal's 3 month review — *Sakshi's one time tasks*
- 2026-07-28 — Feedback to the team
- 2026-07-27 — Make a sheet with daily, weekly and monthly check-in sheets — *Sakshi's one time tasks*
- 2026-07-27 — Plan for the week: Sakshi
- 2026-07-25 — Update Learning Video and SOPs for all Tasks *(cross-board: Amazon To-Do, Dhairya To Do Board, Sakshi's To Do (Public))*
- 2026-07-25 — Guide Dipti for Pooja's call's action points — *Sakshi's one time tasks*
- 2026-07-24 — **Get quantum of old (2-yr) products still live on marketplaces** — *Anushka's Delegated Tasks* — you (Anushka) asked for this directly in #growth-bala-napchief on 2026-07-23, due "tomorrow." It's now 9 days overdue.
- 2026-07-23 — Check in with Dipti
- 2026-07-23 — Check in with Sejal
- 2026-07-22 — Check weekly KRA KPIs progress of team
- 2026-07-20 — Have a call with the team to discuss remake plan progress
- 2026-07-20 — Investigate the recall inventory issue (4,000–5,000 winter stock pieces stuck since January) — *Sakshi's one time tasks*
- 2026-07-20 — Check if any training courses I need to learn — *Sakshi's one time tasks*
- 2026-07-11 — Sakshi's Thinking time
- 2026-07-10 — Review team goals
- 2026-07-09 — Support jogger image procurement (marketplace tagging/coordination)
- 2026-06-06 — Weekly clearance strategy check progress — *Dhairya To Do Board*

Most of the 07-30/07-31 items are daily recurring checklist entries (standup, daily reporting, daily challenges) rather than one-off deliverables — flagging as a cadence gap, not individually chaseable work. The genuinely one-off items worth raising in a check-in: the recall-inventory investigation (07-20), the quantum-of-old-products pull you asked for directly (07-24, now 9 days late), and Sejal's 3-month review (07-29).

**Hygiene flag:** 69 additional incomplete tasks with due dates before 2026-06-01, oldest from 2024-11-15 — this is the org's known abandoned-backlog problem, not current-cycle work. Not listed individually.

### 🟡 Due soon
- 2026-08-04 — Check slow moving products — *Sakshi's To-do (main)*

### ⏸️ Waiting on Anushka
None found.

### ⬜ Pending
None dated beyond this week; no no-due-date tasks.

---

## Ritik S. Rajpurohit

### ✅ Done since 2026-07-26
- #288107 Sonam Yadav (support ticket) — completed 2026-07-30
- Follow up on Quick Ship operational improvements — completed 2026-07-30 (due 2026-06-10, closed late) — *Dhairya To Do Board*
- Size Issue Root Cause Analysis — completed 2026-07-29
- COD to Prepaid Conversion — Razorpay x Uniware — completed 2026-07-29
- Exotel Usage and Benefits — completed 2026-07-28
- Send Spider Man Campaign — completed 2026-07-28
- Payal Tilekar - 2nd Bulk Order — completed 2026-07-28

### 🔴 Overdue
None. Clean.

### 🟡 Due soon (2026-08-03/04 — 19 tasks, mostly his standing CRM/Ops report cadence)
- Miss Call Data, CRM Report, Daily Work Tracker, Update Month End KPIs/KRAs, NPS through Flowcall, CX360 - Unified CRM Panel, Gokwik Data Upload, Ritik's O2D WTD Report, AI Chatbot MTD Performance Report, Ritik's O2D MTD Report, ASANA TAT Resolution Report, NPS Report, Flowcall FRT Report, NDR Completion Report, RTO Block - Gokwik, Free COD Data - Gokwik, Testing (COD-to-Prepaid Razorpay x Uniware) — all due 2026-08-03
- +91 97698 89588 - Remove from COD Block — due 2026-08-04
- **Take over ops team management** — due 2026-08-03, *Anushka's Delegated Tasks*. Notes show this came from your DM on 2026-08-01 ("please start working on ops team from Monday... for next 3 months we'll slowly see how it's going"). Worth confirming he's actually started, not just a checkbox in Asana.

### ⏸️ Waiting on Anushka
None found.

### ⬜ Pending
- 25 tasks dated 2026-08-05 through 2026-11-02 (routine future-cadence reports, not itemized here).
- 56 tasks with no due date. Sampled: most are meeting-note auto-captures (Fireflies/TwinMind titles like "01-08-2026 Ops Team SOP..." dumped as tasks, no real action attached) rather than genuine to-dos. A handful are real and worth a due date: "Get Anushka's CRM number enabled for calls & chats" (stale since 2026-05-26), "Start AI calling with COD orders first," "Analyze order data to understand RTO," "Zoko vs BiteSpeed Backup Tool Evaluation" (2026-07-29). Worth a 2-minute cleanup pass with him to close or date these.

---

## Dipti

**Data-hygiene flag first:** Dipti has two Asana identities — `dipti@napchief.com` (nearly empty: one stale note-like task, untouched since 2026-05-19, no real activity) and `dipti@napchief.in` (where all her actual work lives). Everything below is from the `.in` account. Worth merging or picking one canonical login — this split will quietly break any future per-person report if not fixed.

### ✅ Done since 2026-07-26 — 40 tasks
Heavy output this week, almost entirely range-planning/SOP/pricing deliverables on *Dipti's One Time Tasks*: royalty & license contract review, range-planning SOP compilation, pricing SOP update, CM2-by-style tracker setup, carry-forward stock/broken-size analysis, T-shirt list finalization, margin validation with Prabhu/Karthik, and more (40 total, 2026-07-27 to 2026-07-31). Full list available on request — not reproduced here to keep this readable.

### 🔴 Overdue (8 tasks, all due 2026-08-01 — one day late)
- Daily Work Tracker - Dipti
- Check low GSM products performance — *Sakshi's delegations*
- Work with team to prepare presentation of learnings from product performance to design/marketing
- Check monitoring system for top-selling products to prevent stock-outs — *Amazon To-Do, Myntra To-Do*
- Coordinate with design team on remake designs/colors/collections
- Finalize product pricing strategies based on sales velocity
- Daily Task – Joggers & Jogger Sets Monitoring
- Trend Analysis

Given the 40 completions right before this, these read like the tail end of a busy week rather than stuck work — but worth a quick "did these get done, just not checked off" pass.

### 🟡 Due soon (2026-08-03/04 — 14 tasks)
- 08-03: Disney collections sell-through/design feedback, Slow-mover content brief, Broken Size Delist Review & Action, Validate return reason codes (winter fits)
- 08-04: Lead customer return-analysis calls, Connect with Ritik on marketplace/Shopify size-issue data, Inventory Clearance Performance Review, WhatsApp campaigns for age-wise liquidation, **Prepare the detailed high-aged inventory report for Pooja**, Collaborate on returns analysis for Tuesday's team alignment, High Age Unit Inventory Analysis, Develop pricing-changes impact dashboard, Monitor aged inventory/marketplace distribution, Review aged stock & broken-size data

The Pooja-facing high-aged-inventory report (due 08-04) is the one worth confirming lands on time.

### ⏸️ Waiting on Anushka
None found. One dependency worth knowing about even though it's not on you: "System to measure weekly performance of newly launched styles" (due 08-05) is blocked by a task named "Arjun X Dipti" — that blocking task is **unassigned**, not yours. Someone needs to either assign it or clear the dependency.

### ⬜ Pending
- 14 tasks dated 2026-08-05 through 2026-08-20 (pricing tracker, inventory dashboard, summer-collection tracker, price review — routine near-term work).
- 29 no-due-date tasks: about half are "Dipti's training board" reference items (SJIT/FBA movement trackers, inventory sheets — look like standing onboarding references, not action items), the rest are a cluster of 7 root-cause-analysis subtasks from a single sales-drop investigation (channel-wise impact, character/category trends, top-SKU actions) plus a few real open items with no date (e.g. "Share collection availability timeline" for Anushka's Delegated Tasks).

---

## Palak Savla — resigned 2026-07-30

**This is a handover list, not a performance chase.** Palak's exit means her 76 open Asana tasks are now orphaned — this section exists to drive reassignment, not to chase her.

### ✅ Done since 2026-07-26
- Give direction — completed 2026-07-30 (due 2026-07-29)
- Schedule a meeting on Monday for rakhi gifting ideas & cards — completed 2026-07-27 (due 2026-07-24)

### 🔴 Overdue — 43 tasks
- **27 ancient** (due 2025-02-13 through 2026-02-25, oldest ~18 months stale) — abandoned backlog, same pattern as elsewhere in the org. Not listed individually.
- **14 due 2026-07-31 and 2 due 2026-08-01** — her standing daily/weekly checklist items ("Planning today's task," "Review Daily tasks," "Feedback for videos," "Mentorship program," "Team KRA KPI setting," etc.) that simply never got closed once she stopped working — expected given the resignation date, not a red flag.

### 🟡 Due soon
- 2026-08-03 — Performance review monthly meeting with team (1-on-1) — now moot, needs reassignment or deletion
- 2026-08-04 — Review weekly priorities, Review weekly influencer report

### ⏸️ Waiting on Anushka
None found.

### ⬜ Pending
- 3 dated tasks: Palak KPI tracker (08-06), Monthly Goal Setting + Monthly Influencer Goals (both 09-04)
- 27 no-due-date tasks — mostly SOP/process docs, creative-process references, and older campaign/shoot planning items (Hello Kitty Launch subtasks, Chief Club execution, re-brand core, SOP updates). One from you directly: "Compile summer initiatives impact report (cards, stickers, inserts)" — assigned via Slack on 2026-07-23, no due date set, now needs a new owner.

### The actual ask here
76 open tasks total need one of: reassign, close as no-longer-relevant, or fold into the Brand Manager handover (already decided per your Jun 27 plan). This list is the raw material for that — happy to help triage it into "kill / reassign / keep for successor" if useful.

---

## Sheetal Shriyan

**She's visibly absorbing Palak's handover.** Three of her 52 completions this week are literally named "Palak's Handover Completion," "Palak's handover 2: Influencers and static," and "Palak's Handover 1 Video ads Approval" — she's the one actually doing the transition work the Palak section above is asking someone to own. Worth naming that explicitly in the leadership check-in rather than letting it stay invisible.

### ✅ Done since 2026-07-26 — 52 tasks
Very high output, mostly from *Sheetal's one time tasks*: the three Palak-handover items above, Rakhi/Harry-Potter/Made-in-India campaign execution, website copy/scuba tag work, Founders Video planning, Amazon A+ for hoodies, and several "test" tasks (likely her own QA checks on the Asana template). Full list available on request.

### 🔴 Overdue — 70 tasks
- **7 ancient** (due 2025-02-15 through 2026-01-31) — same abandoned-backlog pattern as the others, not listed individually.
- **63 "recent" overdue, due 2026-07-15 through 2026-08-01** — this is a real cluster, not just cadence noise: 9 due 07-28, 13 due 07-29, 9 due 07-30, 8 due 07-31, and **20 due 08-01 alone**. A chunk of these are her standing KRA/report cadence (Weekly Ad analysis, Weekly Ad Learnings, Update KRA KPI Scaling, Plan meta statics Deck), but several are one-off: "Weekly content Plan (video + statics)" (due 07-28), "Retention tracker resource review" (due 07-16), "Automation Report" / "Campaign Performance Report - Retention" (both due 07-15, both also carrying "Retention To Do" — worth checking if these actually landed given how much Palak-transition work she's been doing instead this week).

### 🟡 Due soon (2026-08-03/04 — 11 tasks)
- 08-03: Feedback to team + Miscellaneous, Shopify Goals, Monthly retention report, two Winter-collection marketing-plan tasks with Palak, Founder Video new concept, "Check", Influencer Content Planning
- 08-04: All Retention activities understanding and checks, Planning My day + checking emails, Video ads Text

### ⏸️ Waiting on Anushka
Not checked this run — the dependency check (`is_blocked`) came back empty, but the keyword/comment scan wasn't run for her due to time. Don't read her "0" as confirmed clean the way the other four are; it's an open item, not a finding.

### ⬜ Pending
- 9 tasks dated 2026-08-05 through 2026-09-14 (Meta Targeting, Retention Communications, Google Ads adcopy review, Monthly/Mystery Box goal-setting — routine).
- 10 no-due-date tasks: Consumer Calls, KRA KPI Weekly Update, Daily Ads Plan, Execution, Loyalty Program, Email flow for retention, and others — worth a quick pass to date or close.

---

## Data gaps
- Neither Asana connector's `is_blocked` filter returned anything for Sakshi, Ritik, Palak, or Sheetal — either genuinely no dependency-blocked tasks, or (less likely) dependencies aren't consistently set on this workspace's tasks. Worth treating the "Waiting on Anushka" bucket as under-reporting until dependencies are used more.
- No keyword hits ("waiting on Anushka," "need your call," etc.) turned up in any of Sakshi/Ritik/Dipti/Palak's task notes/comments for a *currently open* task. The one Anushka-referencing note found was Sakshi's own delegated task (already listed under her overdue), not a blocker. **This keyword/comment scan was not run for Sheetal** — treat her "waiting on Anushka" as unverified, not confirmed-clean.
- Sheetal's overall task list and her one-time board both returned exactly 100 rows (the API page cap) — there may be a small number of additional very-old tasks beyond what's shown. Sakshi's, Ritik's, and Palak's equivalent pulls came back under the cap and are confirmed complete.
- Dipti's plan-date coverage number (~52/55) is a hand-count on data pulled a few minutes before this run, not a fresh query this time — directionally solid, but don't quote the exact fraction as precisely re-verified this pass.
