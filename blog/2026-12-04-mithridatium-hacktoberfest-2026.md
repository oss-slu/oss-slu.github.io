---
title: Mithridatium Welcomes Outside Contributors During Hacktoberfest 2026
description: Mithridatium, an Open Source with SLU project for detecting backdoors in machine learning models, accepted nine pull requests from seven outside contributors during Hacktoberfest 2026.
slug: mithridatium-hacktoberfest-2026
authors: [addison]
tags: [hacktoberfest, community, open source, machine-learning]
hide_table_of_contents: false
---

In October 2026, Mithridatium took part in Hacktoberfest, the month-long open source event that invites developers around the world to contribute to public projects. Over the course of the event, the project accepted nine pull requests from seven contributors outside Saint Louis University, covering tests, documentation, continuous integration, and new reporting features.

<!--truncate-->

**What:** Mithridatium's participation in Hacktoberfest 2026<br/>
**Who:** Coordinated by Mithridatium tech lead [Addison Thurston](https://github.com/AddiThurston), with contributions from seven outside developers<br/>
**When:** October to early November 2026<br/>
**Where:** [oss-slu/mithridatium](https://github.com/oss-slu/mithridatium) on GitHub<br/>

## About Mithridatium

[Mithridatium](https://github.com/oss-slu/mithridatium) is an open-source tool, developed through Open Source with SLU, for detecting hidden backdoors in pretrained image classification models. A backdoored model behaves normally on ordinary inputs but changes its prediction when a hidden trigger appears. Mithridatium packages several published detection and repair methods behind one command-line interface and produces structured reports that describe whether a model appears clean or compromised.

## Opening the Project to Outside Contributors

Hacktoberfest gives projects a structured way to reach developers who have never seen their codebase. For Mithridatium, it was an opportunity to grow the project beyond its core student team and to test how approachable the codebase is for newcomers.

During the event, the project's tech lead reviewed each incoming pull request, gave feedback, and merged the contributions that were ready. Accepted contributions were labeled `hacktoberfest-accepted` so they counted toward each contributor's Hacktoberfest progress.

## Accepted Contributions

| Pull request | Contributor | Contribution |
|---|---|---|
| [#131](https://github.com/oss-slu/mithridatium/commit/e308bd9f562ec37b1e0c8f1e3182fc06296352c4) | HarshRajSinghania | A test that checks CLI flags against the defense documentation, plus missing FreeEagle flags in the docs |
| [#132](https://github.com/oss-slu/mithridatium/pull/132) | AtharvRG | Docstrings and type hints for `utils.py` |
| [#140](https://github.com/oss-slu/mithridatium/pull/140) | tunirwabhitkar | Missing glossary terms in the documentation |
| [#141](https://github.com/oss-slu/mithridatium/pull/141) | tunirwabhitkar | Unit tests for report helpers |
| [#142](https://github.com/oss-slu/mithridatium/pull/142) | shauryamalhotra957-wq | A summary section for AEVA reports |
| [#143](https://github.com/oss-slu/mithridatium/pull/143) | vanshitaaaa | Unit tests for the evaluator |
| [#145](https://github.com/oss-slu/mithridatium/pull/145) | adityamukesh | A spell-check step in continuous integration |
| [#146](https://github.com/oss-slu/mithridatium/pull/146) | adityamukesh | A test that keeps the CLI and its documentation in sync |
| [#164](https://github.com/oss-slu/mithridatium/pull/164) | shauryamalhotra957-wq | Progress output for long-running AEVA scans |

Much of this work strengthened the project's foundations rather than adding headline features. New tests, a spell-check step, and a documentation sync check make future changes safer for everyone, including the next group of newcomers. Contributors also began building on one another's work. One contributor reviewed another's pull request before it was merged, and another extended a documentation sync test that a different contributor had added earlier in the month.

The full list is available under the [`hacktoberfest-accepted` label](https://github.com/oss-slu/mithridatium/pulls?q=is%3Apr+label%3Ahacktoberfest-accepted).

## Making the Next Contribution Easier

Reviewing outside contributions highlighted a gap in the project's onboarding. Adding a new detection defense, detection method, or repair method to Mithridatium touches many files, including the CLI, the report schema, several registries, the tests, and the documentation. Most of those lists are maintained by hand, so a missed file rarely fails loudly. It simply leaves the CLI, the user interface, and the documentation out of sync.

In response, the project added an [Add a Capability checklist](https://github.com/oss-slu/mithridatium/pull/168) during the event. It lists every file a new capability needs to touch, and the pull request template now asks contributors to confirm each step. The checklist turns knowledge that previously lived with the core team into documentation any contributor can follow.

## Get Involved

Mithridatium continues to welcome contributors. Developers interested in machine learning security can browse the [open issues](https://github.com/oss-slu/mithridatium/issues), read the [contributor documentation](https://github.com/oss-slu/mithridatium/tree/main/docs), or try the tool on their own models. Open Source with SLU thanks every Hacktoberfest contributor for their time and care.
