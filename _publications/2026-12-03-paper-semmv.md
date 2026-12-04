---
title: "SemMV: Materialized Views for Semantic Query Processing over Evolving Data"
collection: publications
category: preprints
permalink: /publication/semmv/
excerpt: "This paper introduces SemMV, a system that uses materialized views to reuse results across related semantic queries and reduce redundant LLM calls as data changes."
date: 2026-12-03
authors:
  - Wanting Li
  - Hengze Lu
  - Zixin Wei
  - Shanghao Liu
  - Yongjun He
  - Wenqi Jiang
venue: "arXiv"
paperurl: "https://arxiv.org/pdf/2612.05260"
doi: "10.48550/arXiv.2612.05260"
---

Related queries often ask a language model to judge the same rows more than once. SemMV stores earlier decisions in materialized views and checks which of them apply to a new query. For rows that still need evaluation, it uses precision and recall estimates to decide when to stop scanning. As the data change, SemMV refreshes a view when the expected savings justify the cost.

Across the workloads studied, SemMV used 57% fewer LLM calls and reduced average query latency by 40% compared with running every query again. Precision and recall stayed within 1% of that baseline.

[arXiv:2612.05260](https://arxiv.org/abs/2612.05260)
