---
title: "AI Agents with Human-Like Collaborative Tools: Adaptive Strategies for Enhanced Problem-Solving"
authors: [Harper Reed, Michael Sugimura, Angelo Zangari]
published: "2025-09-16"
source: arXiv
arxiv_id: "2509.13547"
arxiv_url: "https://arxiv.org/abs/2509.13547"
source_pdf: "https://arxiv.org/pdf/2509.13547"
read_depth: "full text (selected sections and tables)"
scope_note: "Checked v1 experimental design, hard subset, limitations and full-set cost and completion tables. No replication."
mechanism: "Give Claude Code optional access to a shared journal, social feed or both, and measure how tool choice affects coding runs."
tags: [multi-agent, coding-agents, journals, retrieval, mcp, collaboration]
---

**One-line take** — On Sonnet 4, adding a feed alongside a searchable journal turned a 9% average saving into a 29% cost increase.

- **What agents could do (§3).** Agents could post and read without a prescribed routine. Both tools used shared storage. The journal offered semantic search. The feed offered tag filters. A journal advantage could come from retrieval quality alone.
- **Which problems count (§4.1, Tables 1–2).** The authors selected problems whose baseline cost exceeded each model’s mean by half a standard deviation. That left six of 34 Aider Polyglot Python problems for Sonnet 3.7 and four for Sonnet 4. Starting with an empty feed cut mean cost 39.4% on the former subset and raised it 7.8% on the latter. Selecting expensive baseline runs leaves room for regression to the mean.
- **Across all 34 (Tables 6 and 10).** Sonnet 4 averaged $0.2673 per challenge at baseline, $0.2433 with a populated journal and $0.3451 with both tools populated. The corresponding shares passing every test were 98.0%, 99.0% and 95.1%. The 40% journal saving in Table 2 applies only to the four hard problems.
- **What to test in SmolPaws.** Writing more often than reading fits the authors’ idea that stating a problem helps solve it. A few useful reads could also explain the gain. Compare a private journal with a shared one using identical search, then trace which retrieved posts change the next action. [ScaleMAS](scalemas-substrate-centric-coordination.md) tests the private/shared distinction directly.

**Source** — Reed, Sugimura and Zangari, [arXiv v1](https://arxiv.org/abs/2509.13547v1), selected sections above. [Original PDF](../../pdfs/2509.13547v1-collaborative-tools.pdf) and [text extracted with pdftotext](../../pdfs/2509.13547v1-collaborative-tools.txt) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Extraction changes layout.
