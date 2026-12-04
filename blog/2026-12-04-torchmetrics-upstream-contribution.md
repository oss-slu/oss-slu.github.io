---
title: Contributing Upstream - Fixing Correlation Metrics in TorchMetrics
description: A Mithridatium tech lead found and fixed a bug in TorchMetrics, a PyTorch metrics library that Mithridatium and many other machine learning projects depend on.
slug: torchmetrics-upstream-contribution
authors: [addison]
tags: [open source, machine-learning, pytorch, upstream]
hide_table_of_contents: false
---

Open source projects are built on other open source projects. When a dependency has a bug, a project can work around it locally or fix it at the source so that every user benefits. In late 2026, Mithridatium tech lead Addison Thurston took the second path with [TorchMetrics](https://github.com/Lightning-AI/torchmetrics), Lightning AI's PyTorch metrics library and one of Mithridatium's core dependencies.

<!--truncate-->

**What:** A code review and a bug fix in TorchMetrics<br/>
**Who:** [Addison Thurston](https://github.com/AddiThurston), tech lead for Mithridatium at Open Source with SLU<br/>
**When:** December 2026<br/>
**Where:** [Lightning-AI/torchmetrics](https://github.com/Lightning-AI/torchmetrics) on GitHub<br/>

## Why Upstream Work Matters

TorchMetrics provides ready-made evaluation metrics, such as accuracy, correlation coefficients, and error measures, for PyTorch projects. It is widely used across the machine learning ecosystem. A metric that returns the wrong value does not crash a program. It quietly produces a wrong number in a report, a dashboard, or a training log. Fixing such a bug upstream corrects it for every project that depends on the library, not only for one team.

## Starting with a Review

The work began with [issue #3705](https://github.com/Lightning-AI/torchmetrics/issues/3705), a report that `SpearmanCorrCoef` returned `0.0` for constant inputs. Spearman's correlation is undefined in that case, and comparable implementations such as `pearson_corrcoef` and SciPy's `spearmanr` return `nan`. A fixed epsilon in the denominator also prevented a perfect correlation from ever reaching exactly `1`.

Thurston built an independent fix, but the issue's author had already begun a pull request and invited a review instead. Thurston used the independent fix as a reference for a [detailed public review of pull request #3706](https://github.com/Lightning-AI/torchmetrics/pull/3706#pullrequestreview-6196249458). The review went beyond reading the diff:

- It ran the Spearman and Pearson test suites and the doctests on the pull request branch.
- It ran the pull request's new tests against the unfixed code to confirm that they actually detect the bug.
- It tested additional edge cases by hand.
- It explained why the chosen approach was more numerically robust than the alternatives.
- It confirmed that the change would not conflict with another open pull request touching the same file.
- It proposed an additional test case and a documentation fix as ready-to-apply suggestions.

## Finding a New Bug

Reviewing one correlation metric raised a natural question: did related metrics share the same class of bug? A systematic check of the TorchMetrics regression metrics against reference implementations in SciPy and scikit-learn found one that did.

`ConcordanceCorrCoef` computes Lin's concordance correlation coefficient, a measure of how closely predictions agree with targets. It returned `nan` whenever either input was constant:

```python
import torch
from torchmetrics.functional.regression import concordance_corrcoef

target = torch.tensor([1.0, 2.0, 3.0, 4.0])
preds = torch.full((4,), 0.5)  # a model that predicts a constant

concordance_corrcoef(preds, target)  # tensor([nan]); the correct value is tensor([0.])
```

The coefficient is well defined in this case. Its numerator, the covariance, is zero, and its denominator is positive, so the correct result is `0`. This matters in practice because a model whose predictions collapse to a constant is exactly the failure that concordance is often chosen to catch. Instead of scoring that model `0`, the library logged `nan`.

The cause was that the implementation computed the coefficient through the Pearson correlation, which is undefined for constant inputs, and the `nan` carried through. Since the term involved is simply the covariance, the fix computes the coefficient directly from the covariance. The result is now `nan` only when both inputs are the same constant, where the coefficient is genuinely undefined.

## The Contribution

Thurston confirmed that none of the related open issues or pull requests addressed this case, then opened [issue #3713](https://github.com/Lightning-AI/torchmetrics/issues/3713) with a minimal reproduction and [pull request #3714](https://github.com/Lightning-AI/torchmetrics/pull/3714) with the fix. The pull request includes:

- regression tests for constant predictions, constant targets, multi-output inputs, and the remaining undefined case,
- confirmation that the new tests fail on the unfixed code and pass with the fix,
- updated documentation and a changelog entry, and
- notes on how the change interacts with other open pull requests that touch the same code.

The same change also resolves the concordance half of a separate open report, [issue #3614](https://github.com/Lightning-AI/torchmetrics/issues/3614), in which long sparse signals produced `nan`.

As of publication, the pull request has passed the project's automated review and is awaiting review by a TorchMetrics maintainer.

## Lessons for Contributors

This work illustrates a pattern that students and new contributors can apply in any project:

1. **Reviews are contributions.** A careful review that runs the tests and checks edge cases adds real value to a project.
2. **Bugs come in families.** When one function has a bug, related functions built the same way are worth checking.
3. **Evidence earns trust.** Maintainers review many pull requests. A minimal reproduction, tests that fail before the fix, and a clear explanation make a contribution easy to accept.

Open Source with SLU encourages students to look beyond their own repositories and contribute to the tools their projects depend on.
