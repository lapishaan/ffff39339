# Phase 3 — Results, Problems, and What They Mean

**Prepared for:** mentor / reviewer
**Date:** 15 December 2026
**Status:** Phase 3 complete. No predictive signal found. Foundation-model work not started.

*Context in one line: we are testing whether ML can predict how a small edit to
a drug molecule shifts its preference between two kinase proteins — a
"selectivity cliff". Phase 3 fixed a feature bug, rebuilt the evaluation around
measurement noise, and reran every baseline.*

---

## 1. What Phase 3 did

**Task 1 — Store both orderings.** Which protein we call "P1" is decided by
alphabetical order of database codes. Swapping them should flip the answer from
+x to −x, but the dataset only ever stored one ordering. Now it stores both:
113,134 → 226,268 rows, with the two copies locked into the same train/test side
so a model can't score by negating something it memorised.

**Task 2 — Fix the protein features.** *(The important one — see §4.1.)*

**Task 3 — Rebuild the evaluation** around measurement noise, a leakage-free
split, and statistics that respect how little independent evidence we have.

---

## 2. Results

On the strictest split — models have never seen the molecules *or* the protein
pairs in the test set:

| Model | Error (lower better) | Ranking score (0 = random) | Beats chance? |
|---|---:|---:|---|
| Always guess zero | 0.3736 | — | — |
| Fingerprint + protein, ridge | 0.3739 | 0.0091 | No |
| Fingerprint + protein, tree | 0.3916 | 0.0266 | No |
| Conventional approach | 0.3736 | −0.0217 | No |

**Not one of the eight models has a confidence interval that excludes zero.**
We cannot rule out that every one of them is performing at chance.

### The result that looks good but isn't

A gradient-boosted tree scored **0.72** on one of our other splits. That would
be strong if it were real. It isn't.

| Split design | Test molecules also seen in training | Tree score |
|---|---:|---:|
| Hold out kinds of edit | 99.6% | 0.72 |
| Hold out protein pairs | 78.9% | 0.31 |
| Hold out molecule families | 0.0% | 0.03 |
| Hold out both | 0.0% | 0.03 |

Same model, same features, same target. The only thing changing is how much of
the answer it was shown in advance. A second check confirms it: we measure
whether each model's predictions flip sign when the two proteins swap, and this
tree barely does — so it isn't reading selectivity direction at all, whatever
its score says.

**This is the most useful methodological finding so far.** Any future result in
the 0.3–0.6 range should trigger "which split produced that?" before anyone
celebrates.

---

## 3. What the results mean

**The benchmark is sound; the models are not finding anything.** The dataset is
validated, the splits are verified leak-free, and the evaluation now accounts
for noise. That infrastructure is the real deliverable so far.

**The negative result is informative, with one caveat.** We know conventional
approaches don't work here. But "the task is hard" and "the labels are largely
unpredictable" explain our results equally well, and we have not fully
separated them (see §4.1).

**The bar for the next phase is unusually clean.** No baseline clears zero. The
first model that does has found something genuinely new.

---

## 4. Problems

Ordered by how much they threaten the project.

### 4.1 Most of our labels may be noise *(most serious)*

Each label is built from four lab measurements. Errors don't cancel when you
subtract — they add. A respectable 0.245 error on one measurement becomes
**0.49 on the label**.

| | |
|---|---:|
| Labels smaller than their own error bar | **77%** |
| Labels that are exactly zero | 18% |

And the error itself isn't precisely known. We estimated 0.245 from 4,627
repeated measurements, but the plausible range runs to 0.370. **At the
pessimistic end, the dataset contains no recoverable signal at all** — the
spread in the labels is entirely explained by measurement error.

We report both ends rather than picking the flattering one. The conclusion
survives either way, but this is the biggest risk to the project.

*Mitigation:* an "above noise" subset of 20,983 examples where the signal is
large enough to be distinguishable from error. It holds up under either
assumption, and all results are reported on both.

### 4.2 Far less evidence than the row count suggests

113,134 examples sound like a lot. They are built from only **310 molecule
families**, and the largest single family is **32% of the dataset**.

When comparing models, only **14 families** have enough data to be scored —
14 independent observations against 8 models.

**So when our tests say "no significant difference", the correct reading is
*"this study cannot tell them apart"*, not *"they are equivalent."*** We state
this explicitly rather than letting it slide.

This is a data-collection problem, not an analysis one. No statistical
technique fixes it; more molecule families would.

### 4.3 The earlier conclusion was partly self-fulfilling

The finding I'd most want a reviewer to hear from us rather than discover.

Phase 2 concluded "no conventional model beats guessing." But its protein
features **could not tell the two proteins apart** — swap them and every input
number stayed identical, while the correct answer flipped from +x to −x.

When a model sees the same input with two opposite answers, the mathematically
optimal response is to split the difference and predict zero. **The feature
design pushed every model towards "always guess zero" by construction.**

The Phase 2 measurements were accurate. The problem is what they could support:
they couldn't distinguish *"the features contain no signal"* from *"the features
cannot express the signal."*

*Fixed.* We replaced the encoding with one that flips sign when the proteins
swap. The main model's ranking score moved from −0.0305 (slightly backwards) to
+0.0362 (slightly correct) — real, and small. The conclusion didn't change, but
it now means "we looked and found nothing" rather than "we couldn't have seen
anything."

### 4.4 Smaller issues

- **The data is lopsided.** 96% of measurements are one assay type; JAK/TYK
  protein pairs are 41% of all rows. Publication bias, not biology.
- **The strict split costs 4.6% of the data.** Holding out molecules and
  proteins at once forces some rows out. Unavoidable given how interconnected
  the data is; they're marked rather than deleted so the cost stays visible.
- **Two claims in the project brief didn't check out.** It predicted an
  improvement "from 0.380 to 0.403" on a random split — but this project has no
  random split, and the figure it referenced was −0.0305. It also described two
  analysis scripts as already existing; per the git history they never did, and
  both were written from scratch.

---

## 5. What happens next

Foundation models — ChemBERTa for molecules, ESM-2 for proteins — with weights
frozen, so each of our 3,994 molecules and 296 proteins is encoded once and a
small model trains on top. First GPU work in the project, and smaller than it
sounds: encoding takes minutes, not hours.

One design opportunity came straight out of the Phase 3 bug. The fix made
direction-awareness *possible* but not automatic — models still largely ignore
it. A neural network can be built so that swapping the two proteins *provably*
flips its output, making it structural rather than something learned badly.
That's the most promising architectural idea from this phase.

**Open question for a mentor:** with only 310 independent molecule families, is
frozen-encoder the right ceiling on model complexity? Fine-tuning a large model
against that little independent evidence seems likely to memorise, but we
haven't tested where the line is.

---

## Appendix

**Checks currently passing:** 67/67 unit tests, 18/18 dataset validation checks,
0 data leaks across any split.

| | |
|---|---|
| Code and reports | GitHub, `lapishaan/algoverse-kinase-selectivity`, merged to `main` |
| Dataset and results | `s3://algoverse-selectivity-data-2026` |
| Detailed write-ups | `docs/`, one per phase, plus a plain-English glossary |

Every number here is reproducible from the committed code.
