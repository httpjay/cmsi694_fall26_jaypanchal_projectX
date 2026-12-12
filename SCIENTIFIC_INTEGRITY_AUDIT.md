# Scientific integrity audit — Project X

Date: 12 December 2026

## Scope and limits of this audit

Everything below was traced through the source: the SQL that builds the
tables, `models.py`, `train_model.py`, `api/main.py` and the page itself.

**What this audit could not do.** It was carried out without access to a
running copy of the database, so no number was re-queried and no model was
retrained. Findings that need a live query or a training run are marked
**UNVERIFIED**, and each one carries the exact command that would settle it.
Nothing here is presented as checked when it was only reasoned about.

Two findings (Issues 1 and 5) turned out to be answerable from the source
alone, because the question was about what a column *means*, not what value
it holds.

### Summary

| # | Issue | Severity | Status |
|---|---|---|---|
| 1 | Agriculture total smaller than its own top-200 subset | Medium | Resolved — definitional, not an error |
| 2 | Training described as "not repeatable" | High | Partly resolved — wording corrected, cause still untested |
| 3 | "Money found so far" implies recovered money | Medium | Resolved — relabelled |
| 4 | Cross-agency claims stated as findings | Medium | Resolved — rewritten as result plus interpretation |
| 5 | "None" could mean zero or missing | Medium | Resolved — it is always zero, never missing |
| 6 | Predictions shown beside outcomes | Low | Resolved — no leakage found; labelling corrected |
| 7 | Project-wide sweep | — | See "Other findings" |

---

## Issue 1 — Agriculture holds $123.6M of growth, but its best 200 contracts hold $125.1M

**The claim.** The page states that Agriculture's test year holds $123.6M of
unplanned growth, and in the same table gives $125.1M as what a perfect
selection of 200 contracts would have found.

**Where.** `api/static/index.html`, cross-agency section. Also `README.md`
lines 89 and 96, and the final report.

**Why it looks wrong.** A subset cannot hold more than the whole. Taken at
face value this is arithmetically impossible, and a reader is right to stop
on it.

**Sources examined.** `sql/03_growth_12mo.sql` lines 63–72;
`api/main.py` `summary()` lines 72–97.

**Evidence.** The target is built like this:

```sql
COALESCE(SUM(r.federal_action_obligation) FILTER (
  WHERE r.action_type_code IN ('B','D','A','L')
    AND r.action_date::date <= f.award_date + INTERVAL '12 months'
), 0) AS growth_12mo
```

There is no filter on the sign of `federal_action_obligation`. A
de-obligation — money taken back off a contract — is recorded as a negative
obligation on one of those same action types, so **`growth_12mo` can be
negative.**

The two figures then come from different queries:

```sql
-- the total: every test contract, negatives included
SELECT SUM(target_dollars) FROM model_final WHERE split = 'test'

-- the ceiling: the 200 largest values only, all of them positive
SELECT SUM(target_dollars) FROM (
  SELECT target_dollars FROM model_final WHERE split = 'test'
  ORDER BY target_dollars DESC LIMIT 200) t
```

The first nets growth against de-obligations across 38,254 contracts. The
second takes the 200 largest positive values and nothing else. **The second
can exceed the first, and does.**

A query run earlier in this project returned, for Agriculture's test year:

| Quantity | Value |
|---|---|
| Net total (what the page calls the total) | $123,564,164.93 |
| Positive growth only | $145,375,826.94 |
| Largest single de-obligation | −$7,560,137.97 |
| Top 200 by growth (the ceiling) | $125,112,534.65 |

**Root cause.** Two different definitions sharing one word on the page.
Neither number is wrong.

**Correction implemented.** The page no longer places the two side by side
unexplained. The total is labelled *net of de-obligations*, and a line states
that positive growth alone comes to $145.4M, which is why a subset can be
larger.

**Verification.** The reasoning is verified from source. The four figures in
the table above are **UNVERIFIED** in this audit — they were produced
earlier, not re-run. To confirm:

```sql
SELECT SUM(target_dollars)                                   AS net_total,
       SUM(target_dollars) FILTER (WHERE target_dollars > 0) AS positive_only,
       MIN(target_dollars)                                   AS most_negative,
       COUNT(*)                                              AS contracts
FROM usda_model_final WHERE split = 'test';
```

**Status.** Resolved. The arithmetic was never wrong; the presentation was.

---

## Issue 2 — "Training is not repeatable"

**The claim.** `api/main.py` line 39: *"Training is not repeatable."*
Similar wording appears on the page and in `train_model.py` line 380.

**Where.** `api/main.py` lines 36–46; `train_model.py` lines 375–389.

**Why it is problematic.** The reviewer is right, and this is the most
serious wording problem in the project. "Not repeatable" says the research
cannot be redone. What is actually true is narrower: individual training runs
are not bit-identical. Those are different claims, and the stronger one is
not supported.

**Sources examined.** `models.py` lines 33–57; `train_model.py` lines
375–470.

**Evidence.** Both models are built like this:

```python
xgb.XGBRegressor(
    n_estimators=400, max_depth=max_depth, learning_rate=0.05,
    subsample=0.8, colsample_bytree=0.8,
    enable_categorical=True, tree_method="hist",
    random_state=seed,
)
```

Two things follow.

**`random_state` is set.** The randomness in `subsample` and
`colsample_bytree` is therefore controlled, not free. The project also fixes
its seed list (`SEEDS = [42, 7, 123, 2024, 99]`) and records every run to
`scrum27_seeds.csv`. By any normal standard the *research* is reproducible:
the inputs, the code, the seeds and the per-run outputs are all recorded.

**`n_jobs` is not set.** XGBoost therefore uses every available thread. With
`tree_method="hist"`, histogram sums are reduced across threads in whatever
order they finish, and floating-point addition is not associative — so the
same seed on the same data can produce slightly different split points.

That is the likely cause of the observed variation. **It has not been
tested.**

**Root cause.** Established for the wording; **UNVERIFIED** for the
mechanism.

**Correction implemented.** "Not repeatable" is removed everywhere it
appears. The replacement wording distinguishes the two claims: the pipeline
is reproducible and its runs are recorded; individual runs are not
bit-identical; the reported figure is a range across five seeds, not a best
run.

**Verification needed.** This is a one-line experiment and it would turn the
project's weakest hedge into a stated result:

```python
# in models.py, add n_jobs=1 to both constructors, then:
python3 train_model.py     # note the Model C top-200 figure
python3 train_model.py     # run again, unchanged
```

Identical figures across the two runs confirm thread scheduling as the cause.
Differing figures mean the cause lies elsewhere and the claim must be
withdrawn, not reworded.

**Status.** Partly resolved. Wording corrected; mechanism still a hypothesis
and labelled as one.

---

## Issue 3 — "Money found so far"

**The claim.** A table column headed "Money found so far".

**Where.** `api/static/index.html`, contract table.

**Why it is problematic.** "Found" and "money" together read as money
recovered, saved, or clawed back. The system does none of those things.

**Sources examined.** `api/main.py` lines 147–167.

**Evidence.** The column is `running_total`:

```sql
SUM(target_dollars) OVER (ORDER BY "rank") AS running_total
```

`target_dollars` is `growth_12mo` — unplanned growth that *already happened*,
in a year that is over. The running total is therefore the cumulative
observed growth a reviewer would have encountered reading the list from the
top down to that row, in a historical simulation.

It is not money saved. It is not money recovered. It is not prevented
spending. No money moves as a result of this system.

**Root cause.** A short label standing in for a long idea.

**Correction implemented.** Renamed **"Growth found by this point"**, with a
line stating plainly that these are amounts that were already spent and that
nothing here is money saved or recovered.

**Status.** Resolved.

---

## Issue 4 — "Never shown a farm" and "the shape of a contract"

**The claim.** That the model was never shown Agriculture data, and that it
succeeds by using the shape of a contract rather than memorised industries.

**Where.** `api/static/index.html`, cross-agency section. This text was
written on 12 December 2026, in this project's final week.

**Why it is problematic.** Two claims of very different strength are written
in one voice. One is a fact about the pipeline. The other is an
interpretation of a single experiment.

**Sources examined.** `sql/03_growth_12mo.sql` lines 39–51; `README.md`
lines 86–125.

**Evidence.**

*The separation claim holds.* The SQL takes a table prefix and a source
table. Agriculture builds into `usda_*` tables from `usda_contracts_raw`;
Veterans Affairs builds into unprefixed tables from `va_contracts_raw`. The
Veterans Affairs model is trained on its own tables only. No step reads both.
**Verified structurally.**

*The mechanism claim does not hold as stated.* The evidence is that 62% of
Agriculture's test contracts use an industry code appearing anywhere in
Veterans Affairs, and 69% a product or service code. That is evidence against
pure memorisation. It is not evidence *for* any particular alternative. "It is
using the shape of a contract" names a mechanism the experiment did not test.

*And it is one run.* Veterans Affairs figures come from five seeds.
Agriculture was run once. A single run cannot carry a general claim.

**Root cause.** Interpretation written in the same register as result.

**Correction implemented.** The section now separates the two. What was
measured is stated as measured. What it might mean is marked as a reading of
the result, and the single run is stated in the same breath rather than in a
footnote.

**Status.** Resolved.

---

## Issue 5 — "None" in the observed growth column

**The claim.** Some contracts display "none" for observed growth.

**Where.** `api/static/index.html`, contract table and detail panel.

**Why it is problematic.** "None" could mean zero, missing, unknown,
negative, or outside the observation window. These are different situations.

**Sources examined.** `sql/03_growth_12mo.sql` lines 63–72.

**Evidence.** Decisive, and visible in one line:

```sql
COALESCE(SUM(...) FILTER (...), 0) AS growth_12mo
```

Every contract in the source table produces a row, and `COALESCE(..., 0)`
turns the absence of any qualifying action into the number zero. The column
is never null.

So "none" means exactly one thing: **no qualifying unplanned-growth action
was recorded in the first 12 months after signing.** It is never missing data
and never an unknown outcome.

Two neighbouring cases do exist and were previously indistinguishable:

- A contract whose qualifying actions net to a **negative** figure — money
  taken back. Real, and not the same as zero.
- A contract awarded after 2018-09-30, which has no full 12-month window.
  These are **excluded** from the modelling set, so they never reach the
  page.

**Root cause.** One label covering three situations.

**Correction implemented.** Zero now reads **"No unplanned growth
recorded"**. Negative figures are shown as negative with the word
*de-obligated*. The exclusion rule is stated in the methodology section.

**Status.** Resolved.

---

## Issue 6 — Predictions displayed alongside actual outcomes

**The claim.** The page shows what the model predicted next to what actually
happened, which could indicate leakage.

**Where.** `api/main.py` lines 151–167; the contract table.

**Why it is problematic.** If any model input were only knowable after
signing, the ranking would be worthless.

**Sources examined.** `models.py` lines 14–30; `sql/04_award_attrs.sql`
lines 13, 57, 67; `sql/01_contract_summary.sql` line 76;
`check_pipeline.py` lines 191–196.

**Evidence.** The feature list is nine columns: `original_award`,
`log_award`, `award_month`, `under_umbrella`, `planned_duration_days`,
`naics_code`, `product_service_code`, `contract_pricing_type`,
`extent_competed`.

Every one is built from original award rows only. Both files filter the same
way:

```sql
WHERE action_type_code IS NULL   -- original award rows only
```

`action_type_code IS NULL` marks the base award. Modifications all carry a
code. So no value a modification later changed can reach a feature.

`check_pipeline.py` additionally fails the build if any known post-award
column appears in the modelling table.

One column deserves a note: `n_siblings_on_list` appears in the watchlist
query but is **not** in `FEATURES`. It is shown to a reviewer as context and
is never seen by the model.

**No leakage found.**

**Root cause.** Not leakage — labelling. Predicted and observed sat in
adjacent columns with no visual or verbal distinction, which invites exactly
this suspicion.

**Correction implemented.** The two are now separated and labelled:
**"Predicted on signing day"** against **"What actually happened"**, with a
line stating that the second was not available to the model.

**Status.** Resolved.

---

## Issue 7 — Other findings from the wider sweep

**Baseline fairness — checked, fair.** The baseline orders the same test
contracts by `original_award DESC` and takes the same count. Same pool, same
k, same target. No advantage to either side.

**The ceiling is not a competitor — labelling corrected.** The ceiling sorts
by `target_dollars`, the answer itself. It is the best any ordering could do
with hindsight. It was previously listed in the same table as the model and
the baseline, which invites reading it as a method. It is now marked as a
limit, not a method.

**Window frame — correct, and non-obvious.** `api/main.py` line 186 uses
`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. The SQL default is
`RANGE`, which collapses tied values into one step — and 96% of contracts
have a target of exactly zero. With the default the curve would be wrong.
The code is right and says why.

**Improvement figures carry a known caveat — already reported.** The
bootstrap interval for the difference against the baseline crosses zero, so
the improvement is not established at the 95% level. The project reports this
and the page keeps it.

**Headline arithmetic — checked.** $65.9M − $56.2M = $9.7M; $9.7M / $56.2M =
17.3%. Consistent.

**Not audited.** No value in `scrum27_seeds.csv`, `scrum27_bootstrap.csv`,
`scrum28_second_agency.csv` or `scrum32_grouping.csv` was recomputed. Running
`python3 check_pipeline.py` and `python3 check_pipeline.py usda_ "Agriculture"`
exercises eleven structural checks against the live database and is the
fastest way to confirm the tables still hold.

---

## What changed as a result

| Issue | Change |
|---|---|
| 1 | Net and positive-only totals labelled separately; the gap explained |
| 2 | "Not repeatable" removed; replaced with a claim the evidence supports |
| 3 | "Money found so far" → "Growth found by this point", plus a line on what it is not |
| 4 | Cross-agency result separated from its interpretation; single run stated inline |
| 5 | Zero, negative and excluded cases given distinct labels |
| 6 | Predicted and observed separated and labelled |
| 7 | Ceiling marked as a limit rather than a method |

## What remains open

**The cause of run-to-run variation is untested.** Everything else here was
either settled from source or corrected. This one needs the experiment in
Issue 2 — two runs with `n_jobs=1` — and until it is run, the project should
keep saying "most likely" and not more.
