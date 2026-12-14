# SEO Memory — CoreMark (coremark.study)

---

## Baseline (set 2026-07-14 — do not edit this section)

GSC window: 2026-06-14 to 2026-07-11 (last 28d). Prior 28d (2026-05-17 to 2026-06-13) returned
zero rows — site had no recorded clicks/impressions before this window, consistent with a
newly-indexed site still ramping up.

- clicks_28d: 6
- impressions_28d: 36
- avg_ctr: 16.67%
- avg_position: 8.39
- top_queries (only 3 distinct queries surfaced by GSC at this volume; most impressions are
  too sparse per-query to be broken out — expect this to fill in as volume grows):
  - "math booster" — 0 clicks, 1 impression, position 36
  - "maths booster" — 0 clicks, 3 impressions, position 19.7
  - "maths boosters" — 0 clicks, 1 impression, position 45
- top_pages_by_clicks:
  - / — 4 clicks, 26 impressions, CTR 15.4%, position 1.19
  - /math — 1 click, 12 impressions, CTR 8.3%, position 19.5
  - /science — 1 click, 10 impressions, CTR 10%, position 10.9
  - /computing — 0 clicks, 11 impressions, CTR 0%, position 4.64

Note: sample size is extremely thin (single-digit clicks). Treat cycle-1 and cycle-2 decisions
as directional, not statistically confident. Revisit statistical rigor once clicks_28d > ~50.

---

## Scoreboard

| Run date | Cycle | Experiments shipped | Wins | Losses | Inconclusive | Clicks 28d | Δ vs baseline | Kill-switch? |
|----------|-------|---------------------|------|--------|--------------|------------|---------------|--------------|
| 2026-07-14 | 1 | 2 (canonical/sitemap fix; computing.html CTR) | 0 | 0 | 0 | 6 | baseline | OK |
| 2026-07-20 | out-of-band | 2 (EXP-3 math title/FAQ; EXP-4 science title/FAQ) | 0 | 0 | 0 | — | — | OK |
| 2026-08-03 | out-of-band ("Run 5") | 3 (EXP-KA-CURRICULUM, EXP-SME-TABLE, EXP-SCI-NAMED) + placeholder-text cleanup, mobile nav, /topics, /for-parents | 0 | 0 | 0 | — | — | OK |
| 2026-08-05 | out-of-band ("Run 6") | 0 registered (2 new blog posts, homepage GEO block, FAQPage→inline microdata migration sitewide) | — | — | — | — | — | OK |
| 2026-08-10/11/13 | out-of-band (unlogged in this file until now) | 0 registered (major GSC audit: 173 dead links removed, 143 dupe .html links fixed, 25 truncated meta descriptions rewritten, retired 0.0–6.0 scoring scale corrected on 16 pages, new baseline set — see SEO-BASELINE-2026-08-10.md; 1 new blog post) | — | — | — | 26 (3mo) | new baseline, re-measure 2026-08-24 | OK |
| 2026-08-15 | 2 (formal loop counter) | 2 (EXP-CKPT-MARKING, EXP-CKPT-SCORE) | 1 (EXP-1) | 0 | 4 (EXP-2, EXP-3, EXP-4, EXP-KA-CURRICULUM — all superseded by later out-of-band rewrites before a clean read) | 27 | ramping (see note) | OK |
| 2026-09-03 | out-of-band | 3 (EXP-GRADING-2026, EXP-KA-TITLE-V2, EXP-HTML-REDIRECTS) | 0 | 0 | 0 | — | — | OK |
| 2026-09-14 | 3 (formal loop counter; meta-loop due, ran) | 2 (EXP-VS-IGCSE, EXP-INDIA-RESOURCES) + 1 hygiene fix (PR #4, 3rd .html redirect) | 3 (EXP-CKPT-SCORE, EXP-SME-TABLE, EXP-SCI-NAMED) | 0 | 1 (EXP-CKPT-MARKING) | 170 | up sharply (34 prior 28d) | OK |
| 2026-10-12/14 | out-of-band (seo-weekly engine) | 6 (EXP-SUBJECTS-LIST, EXP-RESULTS-OCT, EXP-PRIMARY-GRADING-TITLE, EXP-INDEX-INFOGAIN, EXP-ROUNDUPS-TRUST, EXP-SCORE-CALC) | — | — | — | — | — | OK |
| 2026-10-14 | 4 (formal loop counter; meta-loop not due until cycle 6) | 0 (scoring + audit cycle only — see note) | 3 (EXP-HTML-REDIRECTS, EXP-BAND-TERMINOLOGY, EXP-GRADING-KEYWORDS) | 0 | 0 | 217 | up (184 prior 28d; no kill-switch) | OK |
| 2026-11-14 | 5 (formal loop counter; see Human Feedback Log for a repo-sync process finding that dominated this cycle) | 0 tracked (1 standalone accuracy fix, not experiment-tracked) | — | — | — | 225 | **down 14.5%** (263 prior 28d) | WARNING |
| 2026-12-14 | 6 (formal loop counter; meta-loop due, ran) | 0 (scoring already done out-of-band by 2026-12-13; audit + backlog-sync cycle) | 1 (EXP-IGCSE-CHECKPOINT-POST, scored 12-13 out-of-band) | 0 | 3 (EXP-STAGE7-TITLE, EXP-PAST-PAPERS-ALT-REFRESH, EXP-WHATIS-CHECKPOINT-FACTS — all CONFOUNDED by the Nov core update) | 358 | up 43.8% (249 prior 28d) | OK — warning reversed |

---

## Lessons Learned

*(dated bullets added after each cycle — this is the compounding asset)*

- 2026-12-14 — The Phase-0 git-sync check proposed after cycle 5's near-miss (mandatory
  `git fetch` + behind-check before reading any memory file) was applied this cycle for the
  first time and immediately caught exactly the problem it was designed for: the local clone
  was 12 commits behind origin/main, including a commit that had already scored 4 of this
  cycle's "open" experiments the day before. Without the check, this run would have
  re-measured and possibly re-scored stale state again, a second time in two cycles. One
  data point, but it validates the fix cheaply (one `git fetch`, no API calls) — formalising
  it as a mandatory Phase 0 step (not just a recommendation) is a clear candidate for the
  next SOP edit a human approves, independent of the meta-loop diffs below, since it already
  has two cycles of direct evidence behind it (the near-miss it was proposed from, and this
  cycle's actual catch).
- 2026-12-14 — A body-content change can confound a running experiment as badly as a title
  rewrite, and the existing experiment-lock proposal (META-2026-09 Diff A) didn't cover that
  case because it only named title/meta/H1. EXP-NEXT-STEP-BOXES added new sections to 2 pages
  that had open experiments at the time (EXP-WHATIS-CHECKPOINT-FACTS, EXP-VS-IGCSE); both
  experiments' own score notes had to cite it as a confound. See this cycle's meta-loop file
  (experiments/META-2026-12-backlog-sync-and-lock-scope.md, Diff D) for the proposed fix —
  widen the lock's trigger condition from specific HTML elements to "any visible content
  change" on a page with an open, un-expired experiment.
- 2026-12-14 — Checking brand-vs-non-brand click share (per the 2026-11-16 Reachlee
  case-study intake) before reading the kill-switch is cheap and worth doing every cycle:
  this site's brand terms ("coremark"/"core mark") return essentially 0 clicks in both the
  current and prior 28d windows, out of 358 and 249 total — confirming the site's growth is
  genuine non-brand organic demand, not a brand-search mirage inflating the top-line number.
  Worth keeping as a standing 2-query check (GSC filter on "coremark" and "core mark") each
  cycle, since it costs two API calls and rules out a real failure mode for a growing site.
- 2026-11-14 — This formal-loop run started from a local clone that was 20 commits behind
  origin/main (last synced 2026-09-24), and didn't discover this until *after* fully
  re-running Phase 1-6 on stale data — including re-scoring the same 7 experiments Snehal's
  own interactive session had already scored, better, on 2026-11-09 (it had access to
  intervening edits — e.g. the grading-system page's title was changed then reverted between
  the experiment's ship date and review date — that a stale clone has no way to know about).
  Caught it only at the `git push` step, via a routine `git status`/`fetch` check, before
  any damage was done — the conflicting scoring work was discarded (see backup branch
  `backup-cycle5-2026-11-14`, never pushed) rather than merged over the newer, better-informed
  version. Separately, BACKLOG.md itself turned out to be stale since 2026-09-24 even on
  origin/main — several out-of-band sessions update SEO-MEMORY.md/run-state.json but not the
  backlog, so "pull the top item from BACKLOG.md" (SOP §2 step 5) has been working off an
  incomplete picture for two months (see BL-051). Lesson: **Phase 0 (Resume check) must
  include `git fetch` + checking the local branch isn't behind origin before reading any
  memory file** — the current Phase 0 only checks `run-state.json`'s own `run_in_progress`
  flag, which says nothing about whether the clone itself is current. This is the single
  highest-value process fix this loop has surfaced; flagging for the cycle-6 meta-loop review
  as a mandatory (not just recommended) SOP addition to Phase 0, not something to leave to
  the agent's judgment.
- 2026-10-14 — When site-wide impressions are growing fast enough to mask a page-level
  effect (the recurring confound since 2026-09-14), check the *direction* of the
  site-wide trend over the exact same window, not just its magnitude. This cycle,
  site-wide CTR and position both got *worse* over the comparison window (CTR
  2.64%→1.67%, position 4.93→5.90) while grading-system.html's CTR and position both got
  *better* (1.97%→2.63%, 3.97→3.40). A page moving opposite to its own site's base rate
  is a stronger signal than a page moving in the same direction by a larger margin, even
  at identical sample sizes — it rules out "the whole site just got more visible" as the
  explanation. Used this to score EXP-BAND-TERMINOLOGY and EXP-GRADING-KEYWORDS as WIN
  despite both being confounded with each other (same page, same ship date).
- 2026-10-14 — A technical fix confirmed working can silently regress months later, and
  nothing in the loop's own cadence will notice unless the exact same PSI check is
  re-run on the exact same pages. BL-001 (homepage LCP) and the font-swap fix that
  resolved /math and /computing's LCP in July (7.1s→1.5s, 6.9s→2.9s, confirmed
  2026-07-17) were never re-measured since — this cycle's re-PSI found all three back in
  "poor" territory (home 7.7s, math 7.3s, computing 6.8s) despite the original fix's
  markup still being intact in the page source. The regression's cause isn't the
  original fix failing — it's something added since (PSI's insights point at image/cache
  bloat and 203 KiB of unused JS, consistent with 3 months of new pages and features
  shipping). Lesson: "fixed and confirmed" isn't a permanent state for a metric driven by
  total page weight — a CWV finding that was closed out needs an occasional re-check even
  when nothing prompted it, not just a one-time confirmation.
- 2026-09-24 — An external plan's recommendation is only as good as the data it was built
  on, and a plan that names its own blind spot should be taken at its word. An independently-
  produced consolidation plan (no GSC access) proposed merging 3 near-duplicate Checkpoint-
  scoring pages onto `score-explained` as canonical — but explicitly flagged "verify traffic
  first... if one page gets meaningfully more traffic, that page should become canonical
  instead" as a precondition before executing. Checking that precondition against real 3mo
  GSC data reversed the recommendation entirely: `grading-system` had 87 clicks/4105
  impressions vs `score-explained`'s 8/826 — 11x the clicks. Executing the plan as literally
  written (redirecting the site's #1 page away) would have been a serious self-inflicted
  loss. Lesson: when acting on an externally-produced audit or plan, look for the caveats
  the author already flagged as unverified, and verify those specifically before execution —
  they've already told you where the plan is weakest.
- 2026-09-24 — Bug sweeps that grep for a specific known pattern can still miss instances of
  the same underlying bug in a different phrasing. The band-terminology fix (BL-043,
  2026-09-22) grepped for "Exceeding/Meeting/Approaching/Below" and "fresh each series" and
  believed it was clean — but a "key facts" bullet and a stat-card on the same page still
  had the same fabricated claim in slightly different wording, only caught two days later
  while re-reading the page for an unrelated merge. Separately, a fourth page
  (how-to-improve-cambridge-checkpoint-score.html) had an entirely different instance of the
  retired-0.0-6.0-scale bug that no prior sweep had ever targeted, because no prior sweep's
  grep pattern happened to include that page. Lesson: after a "fix this bug sitewide" pass,
  don't treat a clean grep as proof of completeness — the absence of your search pattern
  isn't the same as the absence of the bug, especially for content bugs where the same
  underlying error can be phrased many different ways across many pages.

- 2026-09-22 — Content-accuracy bugs can hide behind their own plausibility, and one error
  tends to travel with a second one. "Four performance bands: Exceeding, Meeting,
  Approaching, Below" read as entirely credible generic-exam-board language and had been
  live on the site's #1 highest-impression page for weeks — but it isn't real Cambridge
  terminology (verified via WebSearch against Cambridge's own help-center docs; the actual
  system is six bands: Unclassified/Basic/Aspiring/Good/High/Outstanding with fixed
  0/1-10/11-20/21-30/31-40/41-50 thresholds). It came bundled with a second, related
  fabrication — "cut-scores are set fresh each series by a chief examiner and
  standardisation panel" — which sounded like a natural elaboration but was equally
  unverified and false (the six thresholds are fixed and published; only the raw-to-scaled
  statistical moderation varies by series). Once Google indexed and started surfacing
  CoreMark's own wrong content as an "alternative" system in its own AI search summaries,
  the error was actively self-reinforcing. Lesson: when auditing a factual claim, check
  every claim in its immediate vicinity too, not just the one that triggered the audit —
  and prefer WebSearch/WebFetch verification against the primary source over trusting
  internal site consistency, since multiple pages agreeing with each other is not evidence
  they're correct if they were all written from the same wrong assumption.

- 2026-09-21 — GSC's "Page Indexing" (Coverage) report can lag a live fix by weeks, and
  robots.txt can make it lag indefinitely for a specific reason. The crawl-loop bug fixed in
  commit 792090c (2026-09-04) generated garbage URLs under `/api/legal/legal/...` — all fixed
  and verified 404 live by 2026-09-21, but GSC's drilldown export still listed 34 of them
  under "Alternative page with proper canonical tag" with "last crawled 2026-08-12" (i.e.
  stale, pre-fix data). Worse: because robots.txt already disallows `/api/`, Google can't
  recrawl those URLs to confirm the fix, so Search Console's "Validate Fix" flow will likely
  keep failing or staying pending indefinitely for reasons that are robots.txt-disallowed —
  not because the fix didn't work. Lesson: when a Coverage/Page Indexing report flags an
  issue, check the URL's *live* behavior directly (curl/URL Inspection) before trusting the
  report's crawl-date-stamped status, and don't chase "Validate Fix" to a clean pass for
  URLs that are also robots.txt-blocked — check the declining trend line instead (this one
  went 39→35→34 over 6 weeks, which is the real signal that it's resolving on its own).

- 2026-07-14 — Cloudflare Pages serves clean (extensionless) URLs by default and 308-redirects
  every `.html` request to its extensionless form. But every canonical tag, og:url tag, and
  sitemap.xml entry sitewide declared the `.html` version. Google's own URL Inspection had
  already silently overridden the declared canonical on indexed pages (picked the extensionless
  URL instead) — a live signal conflict. Lesson: when a static-hosting platform does automatic
  clean-URL redirects, canonical/sitemap/social-meta URLs must be generated in the same
  extensionless form from day one, or Google will just override them anyway and waste a
  redirect hop per crawl. Check this on any future CoreMark property before first index.
- 2026-07-14 — Site is too new/low-volume (6 clicks/28d) for query-level striking-distance or
  CTR experiments to be evidence-based yet. Chose to spend cycle 1 on a structural fix
  (canonical/sitemap alignment) plus one directional CTR test on a page with impressions but
  zero clicks (computing.html, position 4.6, 0/11 CTR) rather than force 4 experiments out of
  noise. Lesson: don't pad a cycle with speculative experiments just to hit the playbook's
  suggested count — attribution discipline matters more than experiment count when data is thin.
- 2026-08-15 — Fresh GSC pull surfaced the single biggest CTR gap seen in this loop so far
  on a page (cambridge-checkpoint-marking-explained.html, 192 impressions/28d at position 5.0
  but 1.0% CTR) purely from a title/meta over-length bug: title 83 chars, meta description
  227 chars, both far past Google's SERP truncation limits. Lesson: add a length check to the
  writing-quality checklist enforcement, not just a static limit stated in the SOP — a page can
  ship with title/meta well past the stated 60/155 char limits without anyone catching it if no
  step actually counts characters. This run's verifier sub-agent caught it by literally counting
  chars in the diff; earlier cycles evidently did not.
- 2026-08-15 — Found a worse version of the same gap: cambridge-checkpoint-score-explained.html
  had its `<title>` and meta description correctly updated to describe the current Cambridge
  Checkpoint 0–50 scale (in commit a953317, 2026-08-10), but the page's H1, takeaway box,
  comparison table, strand section, and both FAQ blocks (inline HTML *and* a separate FAQPage
  JSON-LD block) still described the retired 0.0–6.0 scale in detail, using "4.5" as the running
  example throughout — a direct, page-internal self-contradiction, and a direct contradiction of
  Cambridge's own top-ranking pages for the exact query this page targets. Lesson: a "fix the
  scale everywhere" audit needs a completeness check (grep the old value across the *whole* repo
  after the fix, not just the specific paragraphs edited) — this bug survived one dedicated
  scale-correction commit that explicitly listed "16 pages fixed" and this page apparently
  wasn't fully covered by it, or the fix touched only the meta layer and missed the body.
- 2026-08-15 — This page also revealed that a FAQPage JSON-LD block, explicitly removed
  sitewide in favor of inline itemscope/itemprop microdata on 2026-08-05 (commit ea55af0,
  "Remove FAQPage JSON-LD from all 33 existing blog posts"), was back in this file by
  2026-08-10 (edited, not removed, by commit a953317) — meaning either the 8/5 removal missed
  this file, or something reintroduced it. This page currently has no inline FAQ microdata at
  all, only the (now-fixed) JSON-LD block. Filed as BL-032: audit all blog posts for FAQPage
  JSON-LD vs inline-microdata consistency, not just this one page.
- 2026-09-14 — A page's title/meta can be already "good" (contains the right keywords,
  under the char limit) and still get 0% CTR across 150+ impressions on its 3 biggest
  queries if the framing doesn't match query *intent*. cambridge-lower-secondary-vs-igcse.html
  had a perfectly reasonable neutral-statement title ("What's Different") that nonetheless
  produced 0.40% page CTR — the fix wasn't length, it was switching to a direct yes/no
  question format matching how "igcse lower secondary" / comparison queries are actually
  phrased. Lesson: when CTR is near-zero despite decent position AND the title is within
  length limits, check intent-framing (statement vs. question, neutral vs. direct-answer)
  before assuming there's nothing left to fix.
- 2026-09-14 — Confounding from site-wide traffic growth is now a real measurement problem,
  not a hypothetical one. Impressions grew 2-9x across most tracked pages this cycle purely
  from broader ranking gains, which inflates the denominator for CTR and makes "did this
  specific title change work" hard to isolate from "did the whole site get more visible."
  EXP-SME-TABLE and EXP-CKPT-SCORE were scorable cleanly because their impressions did NOT
  inflate proportionally; EXP-CKPT-MARKING was not scorable cleanly for the opposite reason.
  Going forward, prefer experiments on pages/queries where a control or an isolated query
  slice is available, and treat "impressions roughly flat, CTR moved" as the highest-trust
  signal type available at this traffic level.
- 2026-09-14 — Second confirmed instance of an out-of-band session skipping loop bookkeeping
  (see META-2026-09-experiment-lock-and-registration.md): the 2026-09-03 session registered
  3 experiments in run-state.json but created no experiments/*.md files and no Human Feedback
  Log entry, requiring this run to reconstruct them from git history. Proposed as a formal
  SOP diff this cycle (meta-loop, first review at completed_cycles=3) rather than a one-off
  fix — see SOP-CHANGELOG.md pending entry.
- 2026-07-14 (post-cycle gap-fill) — Fixed 3 items the agent found but deferred:
  (1) Google Fonts render-blocking stylesheet replaced with preload/onload swap + noscript
  fallback on all 30 pages — LCP was poor (>4s) on home/math/computing due to this single tag.
  (2) free.html canonical + og:url aligned to extensionless URL (completing EXP-1 scope).
  (3) JSON-LD @id/mainEntityOfPage/BreadcrumbList URLs stripped of .html suffix across all 20
  blog posts and about.html — these were the last remaining .html signals after EXP-1.
  Committed to main as f1dfdd6. Not registered as experiments (technical cleanup, not content
  changes; no success metric to track beyond "no regression").

---

## AI-Filler Blocklist

Never use these words/phrases in any content:
- leverage, streamline, robust, delve, seamless, unlock, elevate, game-changer
- "in today's fast-paced world"
- "it's important to note"
- "furthermore", "moreover" (as paragraph openers)
- "comprehensive" (as generic filler)
- "ensure" when "make sure" reads naturally

*(Human may append to this list via the Human Feedback Log below)*

---

## Open Experiments

- **EXP-1 (2026-07-canonical-sitemap-fix)** — shipped 2026-07-14, review 2026-08-11.
  **SCORED WIN 2026-08-15.** Canonical/og:url tags confirmed still extensionless sitewide;
  sitemap.xml has zero `.html` entries. Reinforced (not undone) by the 2026-08-10 audit, which
  additionally fixed 143 internal `.html` links that were splitting indexing signal between
  `/blog/x` and `/blog/x.html`. No regression found. Closing out — no further tracking needed.
- **EXP-2 (2026-07-computing-ctr-title)** — shipped 2026-07-14, review 2026-08-04.
  **SCORED INCONCLUSIVE (superseded) 2026-08-15.** computing.html's title was rewritten again
  on 2026-08-03 (BL-026) and again on 2026-08-10 (GSC audit), both times replacing the
  originally-tested treatment before a clean read was possible. Current title targets the bare
  syllabus code "0860" (computing.html now ranks #1 for that query) — a different, later
  hypothesis, not formally re-registered as its own experiment. Not retrying EXP-2's specific
  title text; if computing.html's CTR needs another look, open a fresh experiment against the
  page's *current* title.
- **EXP-3 (2026-07-maths-boost)** — shipped 2026-07-20, review 2026-08-14.
  **SCORED INCONCLUSIVE (superseded) 2026-08-15.** The tested hypothesis (retitle /math to
  match "maths booster") was itself invalidated by later SERP research: "maths booster" was
  found to be JEE/SSC-coaching intent with zero Cambridge relevance (see
  SEO-BASELINE-2026-08-10.md SERP intelligence). /math was deliberately retitled away from
  "Boosters" on 2026-08-10 toward "Cambridge Lower Secondary Maths (0862)" — the opposite
  direction from EXP-3's hypothesis, and the right call. **Do not chase "maths booster" again.**
- **EXP-4 (2026-07-science-boost)** — shipped 2026-07-20, review 2026-08-14.
  **SCORED INCONCLUSIVE (superseded) 2026-08-15.** Same pattern as EXP-3 — /science retitled
  again 2026-08-10 toward "Cambridge Lower Secondary Science (0893)", moving off "Boosters".
- **EXP-ADS-002 (2026-07-phrase-match-trim)** — review 2026-07-30.
  Phrase match keyword trimming in Google Ads CoreMark campaign. See ads-backlog.md.
- **EXP-KA-CURRICULUM (2026-08-03)** — shipped 2026-08-03, review 2026-08-17.
  **SCORED INCONCLUSIVE (superseded) 2026-08-15, ahead of its own review date.** GSC showed
  "khan academy cambridge curriculum" at position 4.5 but 0 clicks; title/H1 were fixed to
  include "curriculum". That title was overwritten again on 2026-08-11 (commit 13e1b7e) with
  a completely different title ("Does Khan Academy Cover Cambridge Lower Secondary? What It
  Gets Right and What It Misses") that no longer contains "curriculum" at all — the treatment
  no longer exists on the live page, 6 days after shipping and before its own review date.
  Scoring early rather than waiting for a review date whose premise is already gone. See
  process lesson below.
- **EXP-SME-TABLE (2026-08-03)** — shipped 2026-08-03, review 2026-08-17.
  **SCORED WIN 2026-09-14.** Baseline pos 12.5/28impr/0 clicks → now 2 clicks/44 impr/4.55%
  CTR/pos 7.1. Impressions did not inflate (unlike most pages this cycle) — a cleaner read
  than most. Caveat: title/meta also touched by the 2026-08-10 audit, so this WIN is for the
  combined treatment, not the comparison-table change in isolation.
- **EXP-SCI-NAMED (2026-08-03)** — shipped 2026-08-03, review 2026-08-17.
  **SCORED WIN 2026-09-14.** 3 clicks/119impr/2.52% CTR/pos10.6 → 17 clicks/309impr/5.50%
  CTR/pos6.6. Clicks up 5.7x, CTR more than doubled. Same combined-treatment caveat as
  EXP-SME-TABLE.
- **EXP-CKPT-MARKING (2026-08-15)** — shipped 2026-08-15, review 2026-09-05.
  **SCORED INCONCLUSIVE 2026-09-14.** Post-fix window: CTR 1.0%→1.20% but position got worse
  (5.0→6.2) and impressions grew 2.6x from site-wide ranking gains — too confounded to call a
  clean WIN. Not retried; treat current title/meta as the new baseline if this page's CTR
  still looks weak in a future cycle. See experiments/2026-08-checkpoint-marking-ctr.md.
- **EXP-CKPT-SCORE (2026-08-15)** — shipped 2026-08-15, review 2026-09-05.
  **SCORED WIN 2026-09-14.** CTR 0.9%→1.08% AND position 7.3→6.5 moved together (unlike
  EXP-CKPT-MARKING); clicks ~0-1→6. The content-accuracy component (retired 0.0–6.0 scale
  corrected to 0–50) has standalone value independent of the CTR read.
  See experiments/2026-08-checkpoint-score-scale-fix.md.
- **EXP-GRADING-2026 (2026-09-03)** — shipped 2026-09-03 (out-of-band session), review
  2026-10-03 (not yet due). Added "2026" to cambridge-checkpoint-grading-system.html's title.
  See experiments/2026-09-grading-system-title-year.md (backfilled 2026-09-14 — see process
  note below).
- **EXP-KA-TITLE-V2 (2026-09-03)** — shipped 2026-09-03 (out-of-band session), review
  2026-10-03 (not yet due). Rewrote does-khan-academy-cover-cambridge-lower-secondary.html's
  title to a direct-answer "(The Honest Answer)" framing — a fresh hypothesis, not a retry of
  EXP-KA-CURRICULUM. See experiments/2026-09-khan-academy-title-direct.md (backfilled
  2026-09-14). Note: this page's meta description is still 217 chars (well over limit) —
  flagged as BL-038, but deliberately NOT touched this cycle since it would overwrite this
  still-open experiment before its review date (see meta-loop Diff A proposal).
- **EXP-HTML-REDIRECTS (2026-09-03)** — shipped 2026-09-03 (out-of-band session), review
  2026-10-03 (not yet due). 301s for 2 duplicate .html URLs. Progress check 2026-09-14: both
  decaying as expected (40→8 and 35→2 impressions). See experiments/2026-09-html-duplicate-301.md
  (backfilled 2026-09-14).
- **EXP-VS-IGCSE (2026-09-14)** — shipped 2026-09-14, review 2026-10-05. Direct-answer
  title/meta rewrite on cambridge-lower-secondary-vs-igcse.html — the single biggest
  isolated CTR opportunity found this cycle (752 impressions across the site's 3 largest
  single-query clusters, all 0% CTR). See experiments/2026-09-vs-igcse-direct-answer.md.
- **EXP-INDIA-RESOURCES (2026-09-14)** — shipped 2026-09-14, review 2026-10-05. Title/meta
  rewrite on best-cambridge-lower-secondary-resources-india.html (0 clicks/36impr/pos10.6);
  also fixed title/og/twitter/JSON-LD drift and a near-duplicate title vs. a sibling page
  (caught by the verifier sub-agent before shipping).
  See experiments/2026-09-india-resources-ctr.md.

- **Scored 2026-10-12 (out-of-band, seo-weekly engine session):** EXP-GRADING-2026 **LOSS** (CTR 2.30%→2.02% despite pos 4.8→4.0; the year in the title didn't help). EXP-VS-IGCSE **INCONCLUSIVE** (CTR 0.40%→1.09% but pos 7.1→10.8; re-read 2026-11-02). EXP-INDIA-RESOURCES **LOSS** (0 clicks, impr halved; page is "Crawled – not indexed", so a title can't fix it). EXP-KA-TITLE-V2 **LOSS** (still 0 clicks, impr −70%). Detail in run-state.json score_note.
- **EXP-SUBJECTS-LIST (2026-10-12)** — review 2026-11-02. what-is-cambridge-lower-secondary claimed "three subjects"; there are 13 (codes verified on cambridgeinternational.org). Added the full table, fixed the title. Baseline 1,277 impr / **0 clicks**; "subjects list complete codes" at pos 3.9. stages-explained had the same error ("Digital Literacy (Computing)") and competed for the same query; fixed and linked to the canonical. Checkpoint page now lists Global Perspectives (1129) as tested in the May/Oct series. See experiments/2026-10-weekly-engine-batch.md.
- **EXP-RESULTS-OCT (2026-10-12)** — review 2026-11-02. The results-2026 page was missing the October series (mid-Oct tests, late-Dec results). Added it and retitled the page.
- **EXP-PRIMARY-GRADING-TITLE (2026-10-12)** — review 2026-11-02. Title/meta rewrite (701 impr, CTR 1.6%, pos 4.4).
- **Not touched, on purpose:** the grading-system title (EXP-GRADING-KEYWORDS reviews 10-13, EXP-CLUSTER-A 10-15). The marking-explained/score-explained "decay" is the Cluster-A 301 working, not real decay.

- **Scored 2026-10-14 (formal loop, cycle 4):** EXP-HTML-REDIRECTS **WIN** (both .html duplicates now 0 impressions, fully dropped out of GSC). EXP-BAND-TERMINOLOGY **WIN** (grading-system.html clicks +65%, CTR+position both improved, against a worsening site-wide trend over the same window). EXP-GRADING-KEYWORDS **WIN** (3/4 target queries improved position, one got its first click; confounded with EXP-BAND-TERMINOLOGY — same page, same ship date, scored together). EXP-CLUSTER-A-CONSOLIDATION reviews 2026-10-15 (tomorrow) — one day too early, left for next touch; live redirects verified working via curl (marking-explained.html/score-explained.html/clean all 301 to grading-system.html). No new experiments shipped this cycle — focus was scoring + audit, see Human Feedback Log for reasoning. PSI re-check found homepage/math/computing LCP regressed back to "poor" 3 months after the original font fix (still intact in source) — see BL-001/BL-052 and the Lessons Learned entry above; flagged as next cycle's leading experiment candidate.

- **EXP-INDEX-INFOGAIN (2026-10-12)** — review 2026-11-09. **Why 23/54 URLs are "Crawled – currently not indexed":** not length (1,500–2,300 words) and not boilerplate (the same author box and CTA sit on indexed pages). Two causes. (1) The 19 Jun batch of "why your child struggles with X" posts all share one H2 skeleton, and 9 have the identical heading "Where this trips students up by stage". (2) They carry half the Cambridge-specific content of indexed pages (17.8 vs 35.4 refs per 1k words). Generic parenting topics with nothing only CoreMark could say. **Pilot on 6 posts:** topic-specific H2s, plus a section built from the matching booster's worked solutions (real question, M1/A1 marks, error flags). 6 untreated posts from the same batch are the control. If ≥3/6 treated posts get indexed and the control doesn't, roll out to the remaining 11 (the "best … resources" roundups need a different fix: an ownership disclosure and real comparisons). See experiments/2026-10-index-infogain-pilot.md.

- **EXP-ROUNDUPS-TRUST (2026-10-12)** — review 2026-11-09. All resource roundups now carry an ownership disclosure. **Factual errors fixed (keep these fixed):** the Science roundup's stage lists were invented (Stage 9 Physics "Newton's laws, radioactivity"). The Stage 9 Maths roundup listed IGCSE topics (trigonometry, quadratics, cumulative frequency, histograms) and **booster names that don't exist**. The Computing roundup claimed a "Computing Checkpoint written exam" 29 times; Computing has no Checkpoint. **No Stage 9 booster covers trigonometry, so "Trigonometry" was removed from the /maths-boost paid LP.** The two India roundups are merged; resources-india 301s to practice-resources-india. Source of truth for stage topics: Boosters/Stage{7,8,9} filenames + Tutor/memory/curriculum-map.md, never generic "secondary maths" knowledge.

- **Checkpoint scale cleanup, part 2 (2026-10-12):** the August note said "booster PDF parent guides still reference 4.0". A text scan of all 89 booster PDFs plus Booster-Skill found **no** old-scale references (the PDFs' "score bands" are each booster's own marks). The old 0–6 / 4.0-threshold content was on **/for-parents** (strand table 0–6, "CAIE sets the 4.0 threshold") and **/results** ("0–6" and "4.0" fact cards), plus a few "4.2 in Algebra" examples. All of it is rewritten to the 0–50 scale and the six bands. Not a tracked experiment (an accuracy fix). PDFs untouched.

- **EXP-SCORE-CALC (2026-10-14)** — review 2026-11-11. New free tool at /checkpoint-score-calculator. It turns a 0–50 score per subject into the band, its meaning and next step (same wording as the grading guide's table), and the points to the next band. Maths/Science results below High get a strand hint and a booster link. GA4 events `checkpoint_score_calc` and `checkpoint_calc_booster_click` measure the step after the visit, not just traffic. Linked from /for-parents, /results and the results-2026 post. **TODO right after EXP-CLUSTER-A is scored (15 Oct): link it from the grading-system page** (the 3.5k-impression page whose searchers this tool serves). Idea came from a tools-over-volume review (calculators for narrow questions beat bulk posts). Also fixed /results' Maths strand list (no "Problem Solving" strand).

### Process note — 2026-09-03 out-of-band session bookkeeping gap

The 2026-09-03 session (outside the formal loop) shipped and registered EXP-GRADING-2026,
EXP-KA-TITLE-V2, and EXP-HTML-REDIRECTS in run-state.json, but did not create their
experiments/*.md files or log a Human Feedback Log entry here. Backfilled 2026-09-14 from
git history (commits 51c7c5b, 143aec3). Proposed as a formal SOP diff (mandatory
same-session registration) in this cycle's meta-loop review — see
experiments/META-2026-09-experiment-lock-and-registration.md.

### Process lesson driving the EXP-2/3/4/KA-CURRICULUM scoring above

Between 2026-07-20 and 2026-08-13, at least 4 registered open experiments (EXP-2, EXP-3,
EXP-4, EXP-KA-CURRICULUM) had their specific tested treatment silently overwritten by later,
independently-reasoned out-of-band edits to the same pages — before any of them reached a
clean read. None of this was malicious or wrong on the merits (the later edits were generally
*better*, e.g. dropping "maths booster" after discovering it's the wrong search intent), but
it means 4 of this cycle's 9 tracked experiments produced no usable signal at all. This is a
bookkeeping/coordination gap, not a content problem: **whoever starts a session that touches
title/meta/H1 on a page should grep SEO-MEMORY.md's Open Experiments section for that page
first**, and either wait for the existing experiment's review date or explicitly close it out
before overwriting. Flagging for the next meta-loop review (due at completed_cycles=3) as a
candidate SOP addition: a pre-edit check step, or a lighter-weight "experiment lock" convention.

---
- **EXP-INDEX-INFOGAIN scored INCONCLUSIVE (2026-11-09):** treated 2/6 indexed vs control 1/6 (bar was 3/6, control flat). 3 of 6 treated posts have not been recrawled since the treatment, so untested. No rollout. Request indexing for pseudocode, networks, databases posts; re-inspect ~2026-11-23.
- **EXP-ROUNDUPS-TRUST scored INCONCLUSIVE (2026-11-09):** stage-7 and stage-9 maths indexed; stage-8 maths not recrawled since change; computing recrawled and still not indexed. Science roundup 0.39 clicks/day vs 0.53 baseline (CTR 5.85%->3.2%), likely seasonal. Factual fixes stand.
- **EXP-SUBJECTS-LIST scored INCONCLUSIVE (2026-11-09):** 'subjects list complete codes' pos 3.2 (was 3.9) but 0 clicks on 34 impr; 'programme subjects offered' pos 9.4, 0 clicks on 65. Page 2 clicks/649 impr. No lift visible. Computing-implies-Checkpoint error still to fix on this page.
- **EXP-RESULTS-OCT scored LOSS (2026-11-09):** CTR 1.58% at pos 5.2 (baseline 1.8%, pos 5.1), target 3%. Page edited 27 Oct and the December results spike hasn't arrived; re-read after 17 Dec before any retry. Fix the 'two series' vs three-row table mismatch.
- **EXP-PRIMARY-GRADING-TITLE scored INCONCLUSIVE (2026-11-09):** CTR 2.86% (baseline 1.6%) but pos 6.0 vs 4.4 and only 6 clicks; target 3% at held position not met. Keep title; re-read in 4 weeks.
- **EXP-VS-IGCSE re-read (2026-11-09), stays INCONCLUSIVE:** longer window 13 Oct-6 Nov 0.38% CTR/pos 7.6 vs 0.40%/7.1 pre; the earlier 1.09% was query mix. Confounded by 23 Oct and 2 Nov edits. Leaning no-effect.
- **EXP-SCORE-CALC scored INCONCLUSIVE (2026-11-09):** indexed (crawled 28 Oct), 270 impr/3 clicks/pos 8.1 but near-zero impressions on named score/band queries. GA4 events (checkpoint_score_calc, checkpoint_calc_booster_click) pending Snehal; grading-page title churn 19-26 Oct confounds.

- **EXP-IGCSE-CHECKPOINT-POST scored WIN (2026-12-13):** pos 8.5 for "igcse checkpoint" in its first 4 weeks (bar: top 10; was 23.6), page 5 clicks / 962 impr. CTR is weak; a title test waits for the December core update to finish.
- **EXP-NEXT-STEP-BOXES window closed, not scored (2026-12-13):** needs GA4 for 2026-11-02..12-07. Hub links added to what-is-checkpoint's Read next on 2026-12-13, after the window.

## Rolled-Back Changes & Reasons

*(none yet)*

---

## Technical Audit Status (as of 2026-07-14, first full run)

- [x] robots.txt present — crawling allowed including GPTBot, ClaudeBot, PerplexityBot, Google-Extended
- [x] sitemap.xml present and linked in robots.txt
- [x] llms.txt present and well-formed
- [x] All 20 blog posts have JSON-LD schema (BlogPosting, FAQPage, BreadcrumbList)
- [x] Homepage and subject pages have Organization JSON-LD
- [x] Meta titles and descriptions present on all blog posts
- [x] Checkout, admin, delivery pages correctly disallowed in robots.txt
- [x] GSC sitemap submission — confirmed submitted, 0 warnings/0 errors. GSC's "indexed" counter
      reads 0/24 for the sitemap specifically, but URL Inspection shows homepage/math/science/
      computing are each individually "Submitted and indexed" — the sitemap indexed-count metric
      appears to lag or count differently; not treating as a live indexing crisis, but flagging
      to re-check in cycle 2 since the canonical mismatch (see below) may have been contributing.
      A second stray "sitemap" entry (`https://coremark.study/`, itself not a sitemap file) shows
      1 error in GSC — likely a leftover manual submission; low priority, note for cycle 2 cleanup.
- [x] Core Web Vitals — PageSpeed Insights API key configured 2026-07-14 (key stored in
      `.env.local`, gitignored, not in this file). Mobile performance pulled for the 4 pages
      with click data:
      - `/` — score 69, LCP 7.3s, CLS 0.068, TBT 100ms
      - `/math` — score 58, LCP 7.1s, CLS 0.211 (needs-improvement territory), TBT 170ms
      - `/science` — score 86, LCP 2.9s (only page in "good" LCP territory), CLS 0.015, TBT 210ms
      - `/computing` — score 64, LCP 6.9s, CLS 0.015, TBT 310ms
      Finding: LCP is "poor" (>4s, Google's threshold) on 3 of 4 pages — home, math, computing.
      `/science` is a clear outlier for the better; worth diffing what it's doing differently.
      Diagnosis on homepage: ~2,020ms of render-blocking-request savings available (almost
      certainly the synchronous Google Fonts `<link rel="stylesheet">` in `<head>` — no
      `media="print"` swap trick or preload used) plus ~258 KiB unused JavaScript. Per SOP §3,
      CWV is a tiebreaker not a ranking pillar — not fixing ad hoc outside the loop's cadence.
      Flagged as a strong candidate technical experiment for the 2026-08-14 cycle (fixing
      render-blocking fonts is a well-scoped, low-risk, "obvious offender" fix per the SOP).
      UPDATE 2026-07-17 (v3 test ride re-PSI): Font fix (f1dfdd6) confirmed working —
      /math LCP 7.1s→1.5s (score 58→86), /computing LCP 6.9s→2.9s (score 64→81), both now
      "good". Homepage still LCP 6.8s (score 62), render-blocking=no savings — different cause
      (likely large hero). BL-001 in BACKLOG.md updated; homepage LCP queued for cycle 2.
- [x] Internal linking audit — coarse check only (link-tag count per blog post, 36-37 each,
      includes nav/footer). No orphan pages found. Not a precise contextual-in-content-link count;
      revisit with a real crawler if a specific post looks under-linked.
- [x] Canonical tags — AUDITED, FOUND AND FIXED sitewide mismatch: every page's `<link
      rel="canonical">`, `<meta property="og:url">`, and sitemap.xml `<loc>` declared the `.html`
      URL, but Cloudflare Pages serves clean (extensionless) URLs and 308-redirects every `.html`
      request. Google's URL Inspection had already overridden the declared canonical on indexed
      pages. Fixed in EXP-1 (see Open Experiments) — canonical/og:url/sitemap now use the
      extensionless form Google already prefers. JSON-LD `@id`/`mainEntityOfPage`/BreadcrumbList
      URLs still use `.html` — intentionally left alone this cycle to keep the diff small and
      low-risk (they resolve fine via redirect); candidate for a future cycle if it matters.
- [x] Blog posts in sitemap — all 20 blog posts confirmed present in sitemap.xml
- [x] FAQ schema on blog posts — all 20 posts already have FAQPage JSON-LD. No gap found.

---

## Tactic Scoreboard

*(feeds §10 meta-loop — updated after every scored experiment)*

| Playbook tactic | Times run | Wins | Losses | Inconclusive | Avg Δclicks | Verdict |
|-----------------|-----------|------|--------|--------------|-------------|---------|
| Canonical/URL fix (§3 audit) | 1 | 1 | 0 | 0 | — | WIN — technical fix held, reinforced by later dupe-URL cleanup |
| CTR fix — title/meta rewrite (competitor-piggyback / named-comparison pattern) | 6 (EXP-2/3/4/KA-CURRICULUM/SME-TABLE/SCI-NAMED) | 2 (SME-TABLE, SCI-NAMED) | 0 | 4 (superseded before read) | SME-TABLE +2 clicks/28d, SCI-NAMED +14 clicks/28d | now has 2 clean WINs — named-comparison-table pattern looks genuinely effective when it survives to a clean read. Overwrite risk remains the main failure mode (4/6 lost to it), not the tactic itself. |
| CTR fix — title/meta length limit | 2 (EXP-CKPT-MARKING/SCORE, 2026-08-15) | 1 (SCORE) | 0 | 1 (MARKING) | SCORE: CTR +0.18pp with position also improving; MARKING: CTR +0.15pp but position worsened | mixed — length fix alone (MARKING) gives a weaker, more confounded signal than length fix + content-accuracy fix together (SCORE). Small sample. |
| Content accuracy fix (retired scale, self-contradiction, fabricated terminology) | 2 (EXP-CKPT-SCORE, EXP-BAND-TERMINOLOGY) | 2 | 0 | 0 | CKPT-SCORE: CTR+position both improved; BAND-TERMINOLOGY: clicks +65%, CTR+position both improved against the site-wide trend | 2/2 WIN — content correctness keeps correlating with CTR/position gains, not just compliance. Confidence rising on this tactic. |
| CTR fix — title/meta direct-answer/question framing | 2 (EXP-VS-IGCSE, EXP-KA-TITLE-V2) | 0 | 2 | 0 | VS-IGCSE: CTR 0.40%→1.09% but position worsened 7.1→10.8 (net INCONCLUSIVE, scored 2026-10-12); KA-TITLE-V2: still 0 clicks, impressions -70% (LOSS, scored 2026-10-12) | 0 wins so far on 2 tries — the "direct question" framing that worked for EXP-SME-TABLE/SCI-NAMED's *comparison-table* pattern hasn't replicated for pure title-framing changes. Don't treat these as the same tactic going forward. |
| Body-content keyword-gap fill (add missing ranking phrases, no title/meta touch) | 1 (EXP-GRADING-KEYWORDS) | 1 | 0 | 0 | 3/4 target queries improved position, 1 picked up a first click; page-level CTR/position also moved against the site-wide trend | first WIN for this tactic — a lower-risk lever than title rewrites since it can't collide with an open title experiment on the same page. Query-level samples are individually thin (single-digit impressions); trust the page-level read over any one query. |
| Title-year-signal fix (adding the current year to a title) | 1 (EXP-GRADING-2026) | 0 | 1 | 0 | CTR 2.30%→2.02% despite position improving 4.8→4.0 | LOSS, scored 2026-10-12 — a year in the title did not help CTR on this site's pattern. Do not retry on grading-system.html; untested elsewhere. |
| CTR fix — title rewritten to match head-term intent (curriculum/programme vs "subjects") | 1 (EXP-STAGES-CURRICULUM-TITLE) | 1 (leaning, confounded) | 0 | 0 | CTR 0.4%→1.62% in the clean pre-core-update slice, clicks 6→22 | leaning WIN, scored 2026-11-20 — matching the title to the actual head-term cluster (not just adding keywords) worked even though the Nov core update then confounded position. Hold the title 4 weeks before any further change. |
| Net-new content for an uncovered query (topic-map gap, no existing page ranked) | 1 (EXP-IGCSE-CHECKPOINT-POST) | 1 | 0 | 0 | pos 23.6 (old page) → 8.5 (new dedicated page) for the target query in 4 weeks | first WIN for this tactic since META-2026-09 flagged it as under-fed (6+ queued content-gap items never picked up). Created a cannibalisation side-effect on 2 other pages (BL-053) — expected and already flagged at ship time, not a new problem. CTR still weak; revisit title after the Dec core update settles. |

---

## Exhausted Hypotheses

*(never retry without new external evidence; archived after 2 LOSS or INCONCLUSIVE refinements)*

*(none yet)*

---

## Human Feedback Log

*(agent appends here after each report; human can annotate)*

2026-12-14 — Cycle 6 (formal loop counter; meta-loop due, ran — second review).
**Phase 0 git-sync check (added after cycle 5's near-miss) caught a real 12-commit gap on
its first use** — see Lessons Learned above. After pulling clean, found that an out-of-band
session (commits fc683e9, 19c64f8, scored the day before this run) had already scored every
experiment that was "open" at the start of this cycle: EXP-STAGES-CURRICULUM-TITLE (leaning
WIN), EXP-STAGE7-TITLE and EXP-PAST-PAPERS-ALT-REFRESH (leaning FLAT), EXP-WHATIS-CHECKPOINT-
FACTS (leaning FLAT, all 4 confounded by the Nov 2026 core update), and EXP-IGCSE-CHECKPOINT-
POST (clean WIN). So Phase 3 (score past experiments) had nothing left to do this cycle —
a first for this loop. GSC 28d window: 2026-11-15 to 2026-12-12 vs prior 2026-10-18 to
2026-11-14. Clicks 358 vs 249, **+43.8%** — last cycle's -14.5% WARNING has fully reversed
into the strongest single-cycle growth this loop has recorded; impressions 18,959 vs 14,457
(+31%); kill-switch OK. Brand-vs-non-brand split (new standing check, see Lessons Learned):
~0% brand share both windows — growth is genuinely non-brand organic. Decomposed the growth:
broad-based across the top 10 pages, not one outlier; cambridge-checkpoint-results-2026.html
is spiking early (44 vs 13 clicks, 2,880 vs 859 impr) ahead of the 17 Dec October-series
results date — its own "two vs three series" content bug (flagged unfixed as of the 11-20
score note) turns out to already be fixed, by the same out-of-band commit that did the
scoring; nothing left to do there this cycle. Audit: robots.txt and sitemap.xml clean
(70 URLs, AI crawlers still allowed); PageSpeed re-check on the current top-5-by-clicks pages
found LCP excellent everywhere (0.9-1.1s, the 2026-07 font fix is holding well past its
original scope) but CLS still "poor"/"needs improvement" on 4 of 5 (BL-035, now confirmed
persisting across 3 formal cycles with no dedicated trace — raised its backlog priority
rather than attempting another blind PSI-only pass). URL Inspection: the computing-resources
roundup (BL-044/EXP-ROUNDUPS-TRUST follow-up) is now indexed; its sibling, the stage-8 maths
roundup, is still stuck — never recrawled since 2026-10-03, despite the same fix shipping
the same day (BL-056, needs a human "Request Indexing" click, same as /topics has for 3
cycles running). New finding: "igcse checkpoint" cannibalisation between the winning
dedicated page (pos 8.3) and 2 other pages that rank for it without containing the phrase
(BL-053) — likely the accepted side-effect the win note already flagged, not a new bug;
filed as a low-priority watch rather than shipped, partly because one of the two pages
(what-is-checkpoint.html) was edited only yesterday (EXP-NEXT-STEP-BOXES) and doesn't need
a third change stacked on it this week. **Shipped 0 new experiments this cycle** — same
precedent as cycle 4 (scoring+audit cycle), deliberate: nothing surfaced a clean, low-risk,
well-evidenced candidate that wasn't already covered, confounded, or too fresh to touch.
Meta-loop (due this cycle): scored META-2026-09's Diff A (partial win, scope too narrow —
didn't cover body-content confounds) and Diff B (full win, held up on every experiment
shipped since cycle 3); proposed Diff C (mandatory BACKLOG.md sync in the same commit as any
experiment registration — BL-051's gap recurred, 6 more experiments went unlogged in BACKLOG.md
between cycles 5 and 6 despite perfect run-state.json/SEO-MEMORY.md registration) and Diff D
(widen the experiment lock from title/meta/H1 to any visible content change). Full detail in
experiments/META-2026-12-backlog-sync-and-lock-scope.md — all diffs PROPOSED, awaiting human
approval, not applied to the SOP. Backlog hygiene: synced BACKLOG.md with 6 months of
run-state.json scoring it had missed (BL-STAGES-TITLE, BL-STAGE7-TITLE, BL-PAST-PAPERS-
REFRESH, BL-WHATIS-FACTS, BL-IGCSE-POST moved to Done; BL-NEXT-STEP-BOXES moved to Active;
BL-VS-IGCSE/BL-INDIA-RESOURCES were stale "active" rows for experiments scored back in
October, also reconciled). No GitHub PRs this cycle (no index.html/robots/sitemap changes —
all edits were to the loop's own bookkeeping files, committed direct to main per precedent).

2026-11-14 — Cycle 5 (formal loop counter; meta-loop not due until cycle 6). **Process
finding first, since it matters more than this cycle's content:** the local clone was 20
commits behind origin/main (last pulled 2026-09-24), so this run's first pass re-scored the
same 7 experiments Snehal's own 2026-11-09 session had already scored with better
information. Caught before pushing, via `git fetch`/`status`; discarded the stale duplicate
work (preserved on branch `backup-cycle5-2026-11-14`, never merged) rather than overwrite
the newer scoring. See the new Lessons Learned entry — recommending Phase 0 gain a mandatory
`git fetch` + behind-check, for the cycle-6 meta-loop review. Also found BACKLOG.md itself
stale since 2026-09-24 even on origin/main (BL-051) — the self-feeding backlog has not
actually been fed since then, across several real shipped cycles.
**This cycle's own contribution, once re-based on current origin/main:** fresh GSC pull
(28d 2026-10-17 to 2026-11-13 vs prior 2026-09-19 to 2026-10-16) shows clicks 225 vs 263,
**-14.5%** — the first site-wide decline this loop has recorded (below the 20% kill-switch
threshold, flagged WARNING since it reverses several straight cycles of growth). Decomposed
it: what-is-cambridge-lower-secondary-checkpoint.html (now the site's #2 page by
impressions, 2,370/28d) accounts for roughly a quarter of the drop on its own (15→5 clicks),
and already has an open experiment (EXP-WHATIS-CHECKPOINT-FACTS, review 2026-11-20) — so no
title/meta/body-section changes were made to it. Did find and fix one standalone,
non-competing bug on that same page: 6 spots still said Checkpoint has "three subjects"
after an unrelated earlier fix had already corrected the page's own body text to "four" —
a page-internal self-contradiction, fixed as a plain accuracy edit (not a new experiment,
same precedent as past "scale cleanup" fixes). Filed BL-052 to flag the page's decline for
whoever scores EXP-WHATIS-CHECKPOINT-FACTS on 2026-11-20. No PRs opened (one blog/ content
fix, committed direct to main per SOP §7). Spend this run: token-heavy (multiple GSC/PSI API
retries, one verifier sub-agent call, the sync-gap investigation) — estimate given in
run-state.json, over a typical cycle's budget given the unplanned reconciliation work.

2026-10-14 — Cycle 4 (formal loop counter; meta-loop not due until cycle 6). GSC 28d
window: 2026-09-14 to 2026-10-11 vs prior 2026-08-17 to 2026-09-13. Clicks 217 vs 184
(+18%, no kill-switch concern — only drops trigger it). Impressions 11,715 vs 7,289
(+61%). Scored 3 overdue experiments, all WIN: EXP-HTML-REDIRECTS (both .html duplicates
now 0 impressions, confirming the consolidation worked), EXP-BAND-TERMINOLOGY and
EXP-GRADING-KEYWORDS (same page — grading-system.html — same 2026-09-22 ship date, both
body-only changes, scored together since they can't be separated; page-level clicks +65%
while the site-wide trend over the identical window went the other way on CTR and
position, which is the cleanest confound-control read this loop has had yet — see new
Lessons Learned entry). EXP-CLUSTER-A-CONSOLIDATION reviews tomorrow (2026-10-15) — left
untouched, one day early; spot-checked its live redirects via curl and confirmed working.
Shipped **0 new experiments** this cycle, a deliberate choice: the out-of-band
"seo-weekly engine" shipped 6 experiments across 2026-10-12 and 2026-10-14 (hours before
this run started) across most of the highest-impact backlog items, and several more
pages already carry open experiments with future review dates — stacking a 7th change
in the same window would make every one of them harder to attribute. Spent the cycle on
scoring + a technical audit instead. Biggest audit finding: PageSpeed re-check on the
top 5 clicked pages found homepage/math/computing LCP regressed back to "poor" (7.7s/
7.3s/6.8s) three months after the 2026-07-17 font-swap fix resolved them (down to 1.5s/
2.9s at the time) — the original fix's markup is still intact in source, so something
added since (new pages, tracking tags, image/JS weight — PSI's insights flag 127-203 KiB
of image/cache/JS savings on the homepage) is the likely cause, not a reversion. Not
blind-fixed; raised BL-001's priority and filed BL-052, flagging as the leading candidate
for next cycle's experiment slot. CLS regression from the 2026-09-14 cycle (BL-035) was
re-measured and found unchanged (not worsening, not self-resolving) — still needs a
trace, not a guess. Backlog hygiene: closed BL-012/BL-013 (both listicles exist and are
live; stage-7 performing, stage-9 barely visible — opened BL-051 for the latter) and
BL-006 (/math CLS now under threshold). robots.txt AI-crawler access confirmed still
allowed (GPTBot/ClaudeBot/PerplexityBot/Google-Extended). No GitHub PRs opened this
cycle (no title/meta/.html/robots/sitemap changes shipped).

2026-07-14 — Site config and memory file initialised. GSC API connection pending (see §1 of SOP).
2026-07-14 — Cycle 1 run complete. GSC connected via service account (webmasters v3 API — note:
searchconsole.googleapis.com/v1 does NOT serve searchAnalytics.query, use
www.googleapis.com/webmasters/v3 instead). Baseline recorded. Found and fixed sitewide
canonical/og:url/sitemap.xml mismatch (see EXP-1). Shipped a CTR title/meta test on
computing.html (EXP-2). Both changes are on a feature branch awaiting PR + human merge per
site.config.md write-access rules (github.com/snehoo/coremark, PR review required). Kill-switch:
OK (no prior period to compare against — traffic is ramping from zero, not dropping). No
PageSpeed API key configured — Core Web Vitals check skipped, needs setup before it can run.
2026-07-14 — PR #2 approved and merged to main by human same day. EXP-1 and EXP-2 now live in
production.
2026-07-14 — PageSpeed Insights API key configured (GCP project `coremark-seo`, free tier).
First CWV pull done same day: LCP poor (>4s) on home/math/computing, science.html is the outlier
in good shape (2.9s). Render-blocking Google Fonts stylesheet flagged as likely cause — a
candidate technical experiment for cycle 2 (2026-08-14), not fixed ad hoc.
2026-07-14 — Gmail SMTP configured (app password in `.env.local`, send script
`send_seo_report.py`). Test email confirmed delivered. Future cycle reports (§9 of SOP) now
send by email instead of chat-only; scheduled task SKILL.md updated with the exact invocation.
2026-07-15 — Upgraded to SEO-LOOP-SOP-v2. New additions wired in: run-state.json created
(cycle 1 complete, phases 0–9 done), SOP-CHANGELOG.md created (empty — meta-loop first fires
at cycle 3), Tactic Scoreboard and Exhausted Hypotheses sections added to this file, SKILL.md
updated to incorporate v2 procedures (verifier sub-agent, resumable state, bounded attempts,
meta-loop check). SOP reference path updated to
/Users/snehoomac/snehoo/AI/MD-other/seo-loop-sops 2/SEO-LOOP-SOP-v2.md.
2026-09-14 — Cycle 3 (formal loop counter; meta-loop due and ran, first review). GSC 28d
window: 2026-08-16 to 2026-09-12 vs prior 2026-07-19 to 2026-08-15. Clicks 170 vs 34 (up
sharply — no kill-switch concern, only drops trigger it). Impressions 7,011 vs 1,460.
Backfilled 3 missing experiment files + a Human Feedback Log entry for the 2026-09-03
out-of-band session (see process note under Open Experiments). Scored 4 overdue experiments:
3 WIN (EXP-CKPT-SCORE, EXP-SME-TABLE, EXP-SCI-NAMED), 1 INCONCLUSIVE (EXP-CKPT-MARKING —
CTR up slightly but position worsened, too confounded by site-wide impression growth).
Remeasured the overdue SEO-BASELINE-2026-08-10.md (due 2026-08-24, 21 days late — no run
happened in that window): all 4 "what to look for" targets checked, retitled pages broadly
met or exceeded target CTR, duplicate-URL consolidation in progress (found a 3rd previously
untracked dupe, redirect PR #4 opened). Biggest finding: cambridge-lower-secondary-vs-igcse.html
absorbs the site's 3 largest single-query impression clusters (752 total page impressions)
at 0.40% CTR — shipped a direct-answer title/meta rewrite (EXP-VS-IGCSE). Also shipped
EXP-INDIA-RESOURCES (0-click page, meta over length limit, title had drifted from
og/twitter/JSON-LD and duplicated a sibling page's title — caught by the verifier sub-agent
before shipping and fixed). PageSpeed audit on top 5 clicked pages found a new sitewide CLS
regression (0.22–0.37, "needs improvement"/"poor" on 4 of 5 pages) — root cause not
confidently identified (hypothesis: web-font swap reflowing article headers, not the hero
image which already reserves aspect-ratio correctly) — filed as BL-035, not blind-fixed.
Also found all 40 blog posts still use picsum.photos random placeholder hero images (BL-021's
2026-08-03 fix removed only the visible "placeholder" text label, not the images themselves,
exactly as that entry's own note said) — filed as BL-036, flagged prominently for human
prioritization (licensing/design decision, out of this loop's scope). Repo-wide FAQPage
JSON-LD grep found 35 of 40 blog posts still carry it despite a 2026-08-05 commit claiming
sitewide removal — BL-032 updated with real scope, deferred as a dedicated bulk-edit pass.
First meta-loop review (completed_cycles reached 3): proposed 2 SOP diffs (experiment-lock
before editing an open-experiment page; mandatory same-session experiment-file + log
registration) — see experiments/META-2026-09-experiment-lock-and-registration.md, awaiting
human approval, not yet applied to the SOP.

2026-08-05 — Run 6 (SOP v3). Three content prompts executed: (1) New blog post /blog/cambridge-checkpoint-past-papers-alternatives — 5-row comparison table, 5-question FAQ inline microdata, ~980 words, targeting "Cambridge checkpoint past papers alternatives". (2) New blog post /blog/cambridge-lower-secondary-maths-stage-8-practice — 4-strand syllabus guide, named CoreMark boosters (M·N2, M·A2, M·G1, M·S1), 4-question FAQ inline microdata, ~970 words, targeting "Cambridge lower secondary maths stage 8 practice". (3) Homepage updated: "What is CoreMark?" section replaced with GEO-optimised Block 1 (3-paragraph definition, coremark.study as library of PDF booster packs); Block 2 (6-question FAQPage inline microdata) added after Block 1; existing FAQ section (8 items) updated with inline microdata; FAQPage JSON-LD removed from head (replaced by inline pattern throughout); Organization schema description updated to VERSION A definition + added foundingDate 2025 + areaServed India/International; WebSite schema description added + dateModified updated to 2026-08-05. Both new blog posts added to sitemap.xml. FAQPage JSON-LD also removed from blog post 1 (cambridge-checkpoint-past-papers-alternatives.html) per inline-only rule. All three new pages use BlogPosting + BreadcrumbList JSON-LD in head; FAQ sections use itemscope/itemprop only.

2026-08-15 — Run 2 (formal loop counter; see run-state.json reconciliation_note for the full
out-of-band history this entry is closing the gap on). GSC 28d window: 2026-07-18 to
2026-08-14 vs prior 2026-06-20 to 2026-07-17. Clicks 27 vs 8 (up, ramping — no kill-switch
concern; only a drop triggers it). Impressions 970 vs 39 (large jump, consistent with the
2026-08-10 audit's new content + fixed indexing going live and being recrawled). Site-wide CTR
looks like it dropped (2.8% vs 20.5%) but this is a base-rate artifact of impressions growing
9x faster than clicks while new pages/queries are still accumulating position — not treated as
a real signal. Found run-state.json badly out of sync with actual history (see reconciliation
above) and reconciled it. Scored 7 open experiments: 1 WIN (EXP-1), 4 INCONCLUSIVE-superseded
(EXP-2, EXP-3, EXP-4, EXP-KA-CURRICULUM — all overwritten by later out-of-band edits before a
clean read), 2 left OPEN pending their 2026-08-17 review (EXP-SME-TABLE, EXP-SCI-NAMED).
Biggest finding: two blog posts (cambridge-checkpoint-marking-explained.html,
cambridge-checkpoint-score-explained.html) had title/meta well past SERP length limits, and
the second also had a page-wide self-contradiction (title said "0-50 scale", entire body still
described the retired 0.0-6.0 scale). Shipped fixes for both as EXP-CKPT-MARKING and
EXP-CKPT-SCORE, verified via fresh-context sub-agent (caught one leftover "decimal number"
phrase, fixed and rechecked before shipping), committed and pushed directly to main per SOP §7
(blog/ changes). PageSpeed Insights API returned 429 (quota exhausted) — CWV delta audit
skipped this cycle, no other technical/indexing issues found (sitemap coverage complete,
robots.txt clean, canonicals still consistent). Did not attempt to score the 2026-08-10 GSC
audit itself — that has its own dedicated baseline (SEO-BASELINE-2026-08-10.md) with an
explicit 2026-08-24 re-measure date; scoring it early would cross into a known-noisy window
(GSC lag ~2 days, first clean post-change week is 2026-08-13→2026-08-20). Meta-loop not due
this cycle (due at completed_cycles=3, currently at 2).

2026-08-03 — Run 5 (SOP v3). GSC 28d window: 2026-07-06 to 2026-08-02 vs prior 2026-06-08
to 2026-07-05. Notable findings: (1) "khan academy cambridge curriculum" ranking pos 4.5 with
0 clicks — title mismatch ("Maths" not "curriculum") → fixed title/H1. (2) save-my-exams
and science-resources both at pos 12.5 with 26–28 impressions and 0 clicks — added named
comparison tables to both. (3) Placeholder text ("Placeholder image — swap for licensed photo")
was live in 31 blog posts — removed across all. (4) Mobile hamburger nav added to all 40 pages
(all blog posts + main pages) in two commits. (5) /topics.html (88 topics, ItemList JSON-LD)
and /for-parents.html (parent guide, FAQPage schema) created and submitted to sitemap.
(6) Homepage checkpoint explainer section removed. (7) Title/H1/meta rewrites on math.html,
science.html, computing.html, does-khan-academy post, save-my-exams post, science-resources post.
3 new experiments registered: EXP-KA-CURRICULUM, EXP-SME-TABLE, EXP-SCI-NAMED.
Review date for all three: 2026-08-17.

- **2026-10-14, EXP-SUBJECTS-LIST baseline confounded:** GSC flagged what-is-cambridge-lower-secondary for −97% impressions. The drop is on **4 Oct**, 8 days before the 12 Oct change; position held at 6–8, so search demand vanished (the 407-impression "complete codes" query looks like a short-lived spike). Judge the 2 Nov review on CTR and position, not impressions. Also on 14 Oct: requested indexing for /checkpoint-score-calculator (it was "Discovered – not indexed").

- **EXP-CLUSTER-A scored WIN (2026-10-17):** after the merge the grading page out-earns the three pages combined, per 28 days: clicks 80 -> 128 (+59%), impressions 4,467 -> 7,508 (+68%), position 4.6 -> 3.7. Old URLs near zero, so the redirects are processed. Caveat: impressions across the whole site grew faster in the same window. The grading page has no open experiments now; the score-calculator link was added after the six-bands list. The CTR/title task on this page (engine CTR-e15670) is now unblocked for a future cycle.

- **2026-10-23 seo-weekly batch (Claude):** EXP-STAGES-CURRICULUM-TITLE, EXP-STAGE7-TITLE, EXP-PAST-PAPERS-ALT-REFRESH shipped (review 2026-11-20, details in run-state.json). Homepage meta/og/twitter "Cheat sheet" → "Formula sheet" (same Google Ads "dishonest behaviour" risk fixed in the ads on 2026-08-05; visible pack copy unchanged). Not touched: grading-system page (EXP-GRADING-TITLE-SYSTEM to 16 Nov). Dismissed as noise: homepage "decay" (brand misspellings), score-explained CTR (page is 301'd).
- **2026-10-23 numbers-bank pass (Claude):** EXP-WHATIS-CHECKPOINT-FACTS (review 2026-11-20). Fixed factual errors found while adding Cambridge figures: what-is-checkpoint paper lengths + series; vs-igcse "Computing can also be assessed" (Computing has NO Checkpoint; also fixed in past-papers-alternatives earlier, b6f609d); stage-9-maths-resources "May or October series" (2026 has March/May/October). **Known, not fixed (page under EXP-RESULTS-OCT):** cambridge-checkpoint-results-2026 quick answer + FAQ say "two series in 2026" but its own table says three. **Not fixed (EXP-SUBJECTS-LIST):** what-is-cambridge-lower-secondary implies Computing ends in Checkpoint. Fix both once their experiments are scored.

- **2026-11-20, four 10-23 experiments scored (all CONFOUNDED: November 2026 core update began 11-10, inside the 10-24..11-17 window; lean read from the clean 10-24..11-09 slice).** EXP-STAGES-CURRICULUM-TITLE lean **WIN**: CTR 0.4% -> 1.64% (1.62% pre-update at pos 6.4), clicks 22; the update then pushed position to 10.4 but CTR held. Leave the title alone 4 weeks. EXP-STAGE7-TITLE lean FLAT: 0 clicks / 71 impr, pos 5.7, too little volume for a title test. EXP-PAST-PAPERS-ALT-REFRESH lean FLAT: 3 clicks / 111 impr at pos 6.0 (baseline 6), "year 9 checkpoint past papers" 1 impr at pos 10; drop is within noise. EXP-WHATIS-CHECKPOINT-FACTS lean FLAT: 4 of 5 "what is ... checkpoint" queries gained 0.2-1.5 pos, head "what is cambridge checkpoint" slipped 13.5 -> 16.0; page-level slide (pos 8.5 -> 11.3) is broad terms + igcse-checkpoint cannibalisation (expected) + core update. **New watch item:** what-is-cambridge-lower-secondary fell to 20 impr in 11-10..11-17 (370 in the 17 days before), its "cambridge international lower secondary / cambridge secondary / school" queries now land on vs-igcse and what-is-checkpoint instead. Re-check after the core update finishes before acting.
