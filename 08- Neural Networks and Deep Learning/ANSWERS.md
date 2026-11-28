# Homework 8 — Answers

Ran the reference procedure exactly as specified: `reference_train.py --data-dir data`
(torch 2.9.0+cpu, torchvision 0.24.0+cpu, numpy 2.3.3, Pillow 11.3.0, seed 42,
deterministic algorithms, num_workers=0). Dataset sha256 verified:
`9e53453e3017502f22860cb08558f0cdb343e102fb61feab75960616185e7d67`.

## Q1 — Loss
**`nn.BCEWithLogitsLoss()`**

The model emits a single logit; BCEWithLogitsLoss applies the numerically stable
sigmoid + binary cross-entropy. (CrossEntropyLoss expects multiple logits / class
indices; MSELoss is for regression.)

## Q2 — Number of parameters
**20073473**

| layer | shape | params |
|---|---|---|
| conv.weight | (32, 3, 3, 3) | 864 |
| conv.bias | (32,) | 32 |
| hidden.weight | (64, 313632) | 20,072,448 |
| hidden.bias | (64,) | 64 |
| output.weight | (1, 64) | 64 |
| output.bias | (1,) | 1 |
| **total** | | **20,073,473** |

Verified with `sum(p.numel() for p in model.parameters())`.

## Q3 — Baseline training accuracy (median of train_accuracy)
**0.81**

Raw value: 0.808125 → rounded to two decimals.

## Q4 — Baseline training loss std (population, ddof=0)
**0.139**

Raw value: 0.139341 → rounded to three decimals.

## Q5 — Augmented evaluation loss (mean of evaluation_loss)
**0.575**

Raw value: 0.574941 → rounded to three decimals.

## Q6 — Augmented evaluation accuracy (mean of last 5)
**0.72**

Raw value: 0.719403 → rounded to two decimals.

---

## History files
- `runs/reference/history_baseline.json`
- `runs/reference/history_augmented.json`

## What the numbers show
- Baseline: train accuracy climbs 0.645 → 0.939 while eval accuracy stalls around
  0.62–0.72 and eval loss *rises* late (1.02 by epoch 10) — classic overfitting.
- Augmented: train accuracy is lower (harder task) but eval loss is lower and more
  stable (mean 0.575 vs baseline's late-epoch blow-up). Augmentation regularises.
