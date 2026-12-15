# SelectivityCliffProbe — Status Report

**Prepared for:** mentor / reviewer
**Date:** 15 December 2026
**Status:** Phases 1–3 complete. No predictive signal found yet. Foundation-model work not started.

---

## 1. What the project is trying to do

When chemists tweak a drug molecule slightly, it sometimes stops preferring one
target protein and starts preferring another. This is called a **selectivity
cliff**, it is a constant problem in drug design, and it is hard to anticipate.

We are testing whether machine learning can predict it. Specifically: given two
nearly identical molecules and two related proteins, predict how much that one
small chemical edit shifts the preference between the two proteins.

The proteins are **kinases** — a family of about 500 human proteins that many
cancer drugs are designed to block.

---

## 2. The headline, in one paragraph

We built a 113,134-example benchmark, validated it, split it so models cannot
cheat, and ran eight baseline models across four different split designs.
**None of them predicts selectivity change better than guessing zero.** Along
the way we found and fixed a bug that had made an earlier version of that same
conclusion partly self-fulfilling, and we established that roughly 77% of our
labels are smaller than their own measurement error — which may mean a large
part of this dataset is unpredictable in principle, not just in practice.

That is a negative result, but it is a *measured* one, and it sets a clean
floor for the next phase.

---

## 3. Status at a glance

| Phase | What it covered | Status |
|---|---|---|
| 1 | Build the dataset from public databases | Done |
| 2 (tasks 1–2) | Validate it, split it to prevent cheating | Done |
| 2 (tasks 3–4) | Baseline models + scoring system | Done |
| 3 | Fix a feature bug, add noise-aware evaluation | Done |
| 5 | Foundation models (ChemBERTa, ESM-2) on GPU | **Not started** |

**Quality checks currently passing:** 67/67 unit tests, 18/18 dataset
validation checks, 0 data leaks across any split.

---

## 4. What we built

**The dataset.** 113,134 comparisons, each made of four lab measurements: two
molecules × two kinases. The thing we predict is a *difference of differences* —
how much the molecular edit changed the preference. Subtracting twice is
deliberate: it cancels out molecules that stick to everything, kinases that are
easy to bind, and labs that read consistently high.

**Splits that prevent cheating.** Our molecules come in families of near-twins.
Split the rows randomly and a model can recognise a near-twin it already saw in
training and copy the answer — scoring well while understanding nothing. So we
assign whole molecule families to one side only.

**A single scoring system.** Every model is scored by the same code. If each
model computed its own numbers there would be no way to tell a real improvement
from a difference in how someone did the averaging.

**Eight baseline models**, from "always guess the average" up to gradient-boosted
trees on molecular fingerprints.

---

## 5. Results

On the strictest split — the one where models have never seen the molecules or
the protein pairs in the test set:

| Model | Error (lower better) | Ranking score (0 = random) | Does it beat chance? |
|---|---:|---:|---|
| Always guess zero | 0.3736 | — | — |
| Fingerprint + protein, ridge | 0.3739 | 0.0091 | No |
| Fingerprint + protein, tree | 0.3916 | 0.0266 | No |
| Conventional approach (predict each, subtract) | 0.3736 | −0.0217 | No |

**Not one of the eight models has a confidence interval that excludes zero.**
In plain terms: we cannot rule out that every one of them is performing at
chance.

### One result that looks good but isn't

A gradient-boosted tree scored 0.72 on one of our other splits — which would be
a strong result if it were real. It isn't. That split lets 99.6% of test
molecules also appear in training.

| Split design | Test molecules also seen in training | Tree score |
|---|---:|---:|
| Hold out kinds of edit | 99.6% | 0.72 |
| Hold out protein pairs | 78.9% | 0.31 |
| Hold out molecule families | 0.0% | 0.03 |
| Hold out both | 0.0% | 0.03 |

Same model, same features, same target. The only thing that changes is how much
of the answer it was shown in advance. **This is the most useful methodological
finding so far** — it means any future result in the 0.3–0.6 range should
trigger the question "which split produced that?" before anyone celebrates.

---

## 6. Problems — the honest list

These are ordered by how much they threaten the project.

### 6.1 Most of our labels may be noise *(most serious)*

Each label is built from four lab measurements. Measurement errors don't cancel
when you subtract — they add up. A respectable 0.245 error on a single
measurement becomes **0.49 on the label**.

| | |
|---|---:|
| Labels smaller than their own error bar | **77%** |
| Labels that are exactly zero | 18% |

Worse, measurement error isn't precisely known. We estimated it as 0.245 from
4,627 repeated measurements, but the plausible range runs to 0.370. **At the
pessimistic end, the full dataset contains no recoverable signal at all** — the
spread we see in the labels is entirely explained by measurement error.

We report results at both ends rather than picking the flattering one. The
conclusion survives either way, but the uncertainty is real and it is the
biggest risk to the project.

*Mitigation:* we defined an "above noise" subset — 20,983 examples where the
signal is large enough to be distinguishable from error. That subset holds up
under either assumption. All results are reported on both.

### 6.2 We have far less evidence than the row count suggests

113,134 examples sound like a lot. But they are built from only **310 molecule
families**, and the largest single family is **32% of the entire dataset**.

For statistical purposes the effective sample size is in the hundreds, not the
hundred-thousands. Concretely: when comparing models, only **14 families** have
enough data to be scored at all. That is 14 independent observations against 8
models.

**Consequence:** when our tests say "no significant difference between these
models", the correct reading is *"this study cannot tell them apart"* — not
*"they are equivalent."* We say so explicitly in the reports rather than
letting the ambiguity slide.

*This is a data-collection problem, not an analysis one.* No statistical
technique fixes it. More molecule families would.

### 6.3 An earlier conclusion was partly self-fulfilling

This is the finding I would most want a reviewer to know about.

Phase 2 concluded "no conventional model beats guessing the average." But the
protein features it used **could not tell the two kinases apart**. Swap them
over and every input number stayed identical — while the correct answer flipped
from +x to −x.

When a model sees the same input with two opposite answers, the mathematically
optimal response is to split the difference and predict zero. **So the feature
design pushed every model towards "always guess zero" by construction.**

The Phase 2 measurements were accurate. The problem is what they could support:
they could not distinguish *"the features contain no signal"* from *"the
features cannot express the signal."*

*Fixed.* We replaced the broken encoding with one that flips sign when the
kinases swap, and reran everything. The main model's ranking score went from
−0.0305 (slightly backwards) to +0.0362 (slightly correct). **Real, and small.**
The overall conclusion did not change — but it now means "we looked and found
nothing" rather than "we couldn't have seen anything."

### 6.4 Smaller issues

- **The data is lopsided.** 96% of measurements are one assay type; JAK/TYK
  protein pairs are 41% of all rows. This reflects what researchers chose to
  publish, not biology.
- **The strictest split costs 4.6% of the data.** Holding out molecules and
  proteins simultaneously forces some rows to be dropped. Unavoidable given how
  interconnected the data is; they are marked rather than deleted so the cost
  stays visible.
- **Two predictions in the project brief could not be verified.** It anticipated
  a specific improvement "from 0.380 to 0.403" on a random split — but this
  project has no random split, and the figure it referenced was −0.0305. It also
  described two analysis scripts as already existing; per the git history they
  never did, and both were written from scratch.

---

## 7. What this all means

**The benchmark itself is sound.** The dataset is validated, the splits are
verified leak-free, and the evaluation accounts for noise and for how little
independent evidence we have. That infrastructure is reusable and is the real
deliverable so far.

**The negative result is informative, with a caveat.** We now know conventional
approaches don't work here. But "the task is hard" and "the labels are largely
unpredictable" both explain our results equally well, and we have not fully
separated them. The above-noise subset is our best attempt.

**The bar for the next phase is unusually clean.** No baseline's confidence
interval excludes zero. The first model that clears zero on the strict split
has found something genuinely new.

---

## 8. What happens next

Foundation models — ChemBERTa for molecules, ESM-2 for proteins — with their
weights frozen, so each of our 3,994 molecules and 296 kinases gets encoded
exactly once and a small model is trained on top. This is the first GPU work in
the project, and it is smaller than it sounds: encoding takes minutes, not
hours.

One design opportunity came directly out of the Phase 3 bug. Our fix made
direction-awareness *possible* for a model, but not automatic — the models still
largely ignore it. A neural network can be built so that swapping the two
kinases *provably* flips its output, making it structural rather than something
the model has to learn badly. That is the most promising architectural idea to
come out of this phase.

**Open question worth a mentor's input:** with only 310 independent molecule
families, is the frozen-encoder approach the right ceiling on model complexity?
Fine-tuning a large model against that little independent evidence seems likely
to memorise, but we have not tested where the line is.

---

## Appendix: where everything lives

| | |
|---|---|
| Code and reports | GitHub, `lapishaan/algoverse-kinase-selectivity`, merged to `main` |
| Dataset and results | `s3://algoverse-selectivity-data-2026` |
| Detailed write-ups | `docs/`, one report per phase, plus a plain-English glossary |

Every number in this report is reproducible from the committed code.
