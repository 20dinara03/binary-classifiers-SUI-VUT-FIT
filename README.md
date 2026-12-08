# Binary Classifiers — Generative & Discriminative (SUI / FIT VUT)

Portfolio mirror of a collaborative coursework project for **Artificial Intelligence and Machine Learning (SUI)** at [FIT BUT](https://www.fit.vut.cz/study/course/SUI/.en).

The notebook implements a **binary classification** pipeline: exploratory feature plots, a constant **prior baseline**, **Gaussian generative classifiers** (with and without class priors), and a from-scratch **logistic regression** (discriminative) model trained with gradient descent — evaluated on train / validation / test splits.

> **Public note:** Course-provided feature datasets are **not** redistributed in this repository. A private archive retains the original materials for the authors. Obtain course data through official FIT VUT channels if you need to reproduce results locally.

## Co-authorship

| Author | Role (from original Git history) |
| --- | --- |
| **Dinara Garipova** (`20dinara03` / `xgarip00`) | Iterative notebook development: generative setup, discriminative / logistic regression implementation, evaluation plots |
| **Evgeny Torbin** | Initial project setup; finishing pass on the `final_solution` branch |

Original commit authorship is preserved in the private archive. This public mirror publishes student solution work without course datasets.

## Machine learning content

1. **Data (not included):** `positives.*` / `negatives.*` with `.trn` / `.val` / `.tst` splits — provided by the course.
2. **Baseline:** constant prior classifier — validation accuracy **0.75**.
3. **Generative models:** class-conditional Gaussians (`scipy.stats.norm`) with flat vs empirical priors.
4. **Discriminative model:** custom `LogisticRegression` with sigmoid / log-loss; extended to **all input features**.
5. **Evaluation:** shared `evaluate()` accuracy helper; training curves.

### Recorded test-set metrics (`final_solution` notebook outputs)

| Model | Test accuracy |
| --- | --- |
| Baseline (prior) | **0.750** |
| Generative, flat prior (single feature) | **0.800** |
| Generative, correct prior (single feature) | **0.847** |
| Logistic regression (single feature) | **0.853** |
| Logistic regression (**all features**) | **0.941** |

## Tech stack

- Python 3 + **Jupyter**
- **NumPy**, **SciPy**, **Matplotlib**

## How to run

Place the course-provided `positives.*` / `negatives.*` files next to the notebook, then:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install notebook numpy scipy matplotlib
jupyter notebook zadani.ipynb
```

**Kernel → Restart & Run All**.

## Course context

[SUI — Artificial Intelligence and Machine Learning (FIT VUT)](https://www.fit.vut.cz/study/course/SUI/.en)
