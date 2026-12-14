# META-2026-12 — backlog-sync-and-lock-scope

- **Meta-loop run:** cycle 6, 2026-12-14 (second meta-loop review — completed_cycles reached 6)
- **Status:** PROPOSED (Diffs C and D) and SCORED (Diffs A and B from cycle 3) — awaiting human
  approval before anything here is applied to the SOP file itself.

## Scoring META-2026-09's Diff A and Diff B (due this review)

**Diff A (pre-edit experiment lock on title/meta/H1) — PARTIAL WIN, scope was too narrow.**
No title/meta/H1 was overwritten on a page with an un-expired open experiment since cycle 3 —
zero new INCONCLUSIVE-superseded scorings caused by that specific collision type, which was
the target. But real confounding still happened via a gap Diff A's literal wording didn't
cover: EXP-NEXT-STEP-BOXES shipped body-only "next step" boxes on 2026-11-02 to 4 pages,
including what-is-cambridge-lower-secondary-checkpoint.html and
cambridge-lower-secondary-vs-igcse.html, both of which had an open experiment at the time
(EXP-WHATIS-CHECKPOINT-FACTS, review 2026-11-20; EXP-VS-IGCSE, review 2026-10-05 but not
actually scored until 2026-11-09). Both experiments' own score notes explicitly call out the
11-02 body edit as a confound. Diff A only locked title/meta/H1; it said nothing about adding
new body sections to a page with an open experiment, so this wasn't technically a violation —
but it produced exactly the kind of lost-signal outcome Diff A was meant to prevent.

**Diff B (same-session registration) — WIN, held up fully.** Every experiment shipped since
cycle 3 (EXP-STAGES-CURRICULUM-TITLE, EXP-STAGE7-TITLE, EXP-PAST-PAPERS-ALT-REFRESH,
EXP-WHATIS-CHECKPOINT-FACTS, EXP-IGCSE-CHECKPOINT-POST, EXP-NEXT-STEP-BOXES) has a full
run-state.json entry with hypothesis, baseline numbers and review date, created in the same
session that shipped the change — this run needed zero backfilling from git history, unlike
cycle 3's own experience. Keep Diff B as written; no changes proposed.

## New diagnosis this cycle

**Finding — the self-feeding backlog is not self-feeding.** BL-051 (filed cycle 5,
2026-11-14) found BACKLOG.md stale since 2026-09-24. This cycle (2026-12-14, one month later)
found it had drifted again: 6 more experiments shipped and scored (2026-10-23 to 2026-12-13)
with zero corresponding BACKLOG.md rows, despite every one of them being fully logged in
run-state.json and SEO-MEMORY.md per Diff B. The pattern is consistent: out-of-band sessions
reliably update run-state.json (the experiment ledger) but not BACKLOG.md (the work queue),
probably because nothing in the SOP tells them to, and BACKLOG.md isn't the file a session
touching one page naturally thinks to open. Two formal-loop cycles in a row have now had to
spend real effort on a catch-up pass instead of fresh discovery.

## Proposed SOP diffs (NOT yet applied)

**Diff C — BACKLOG.md sync is mandatory in the same commit as any experiment registration.**
Whatever session creates or updates a run-state.json `open_experiments` entry (per Diff B)
must add or move the matching BACKLOG.md row (new finding → Queued; picked up → Active;
scored → Done) in the same commit. This turns Diff B's existing discipline into two files
instead of one, rather than asking for new discipline from scratch — the session is already
stopping to write the experiment file; this adds one more edit to the same stop.

**Diff D — widen the experiment lock (Diff A) from "title/meta/H1" to "any content edit that
touches the page's primary subject matter."** EXP-NEXT-STEP-BOXES showed that a body-only
change can confound a running experiment just as badly as a title rewrite, if it's confirmed
to be read by the same people whose behaviour the experiment is measuring (which it was —
3,293 to 12,736 impressions a page, all exposed to the new box). Reword Diff A's trigger
condition from "editing title, meta description, or H1" to "editing any visible content on
a page with an open experiment and an un-expired review date" — still allow proceeding with
a documented reason (new evidence, same carve-out Diff A already has), but make the grep-check
step itself broader so it actually catches cases like this one.

## Backlog health (requested by SOP §10.2 — "are any tactics never getting backlog items?")

Checked against the Tactic Scoreboard in SEO-MEMORY.md: the §4.4 "net-new content for an
uncovered query/topic-map gap" tactic (EXP-IGCSE-CHECKPOINT-POST) now has its first WIN since
META-2026-09 flagged this exact tactic family as under-fed (Finding 3, cycle 3: 6+ "H impact"
content-gap items sitting in Queued since 2026-07-20, never picked up because CTR fixes have
faster-reading evidence). This one data point doesn't resolve that imbalance on its own, but
it's a useful counter-example: a topic-map-gap page can produce as clean a WIN as a title
rewrite when the query genuinely has no good existing page (pos 23.6 → 8.5). Worth revisiting
BL-009/BL-010/BL-011/BL-012/BL-013/BL-019 (the original Finding-3 list) with this result in
mind at the next full backlog grooming pass, not as an automatic pull into Phase 5.

## Expected effect

Diff C: BACKLOG.md stops drifting from run-state.json between formal-loop cycles — the next
cycle's Phase 1 (Recall) starts from a complete work queue instead of needing its own
reconciliation pass.

Diff D: fewer experiments lost to body-content confounds specifically (target: the next
meta-loop review, cycle 9, finds zero new instances of an open experiment's own score note
citing an unrelated same-page body edit as a confound).

## Review date

Score at the next meta-loop review (cycle 9, per `meta_loop_due_at_cycle` in run-state.json).

## Human approval required

Per SOP: meta-loop diffs require explicit human approval before being applied to the SOP
file itself. This file and the cycle report are the proposal; SOP-CHANGELOG.md gets an entry
and SEO-LOOP-SOP-v3.md gets edited only after Snehal approves.
