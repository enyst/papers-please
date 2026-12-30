---
title: "Scaling Multi-Agent Intelligence with Substrate-Centric Coordination"
authors: [Zhenting Qi, Zhuokai Zhao, Rulin Shao, Kerem Oktar, Zhiyuan Yao, Himabindu Lakkaraju, Wen-tau Yih, Ansong Ni, Bhargavi Paranjape, Yilun Du]
published: "2026-10-12"
source: arXiv
arxiv_id: "2610.16120"
arxiv_url: "https://arxiv.org/abs/2610.16120"
source_pdf: "https://arxiv.org/pdf/2610.16120v1"
read_depth: "full text (selected sections and tables)"
scope_note: "Checked v1 operations, ranking rules, scaling results, ablations, limits and settings. No replication."
mechanism: "Agents publish immutable linked messages and retrieve bounded batches ranked by relevance and recent citations."
tags: [multi-agent, scalemas, coordination, retrieval, blackboard, citations]
---

**One-line take** — Four agents with access to one another’s notes scored 80.0% on SWE-bench Verified, compared with 71.6% when each could search only its own notes.

- **How a post earns attention (§§2.2–2.3, Table 6).** Agents publish an artifact and explain how each cited message contributed. Search ranks positive BM25 matches by normalized relevance plus a weight that rises with citations and decays over time. Agents can also visit known addresses. Either read returns at most eight messages per call in the experiments. An agent can still make many calls.
- **Who benefits from sharing (Table 2).** Holding the group at four Qwen3.5-9B agents, the authors compare shared storage, private partitions and independent ReAct runs. On BrowseComp-Plus those score 55.1%, 46.8% and 38.0%. The private condition separates the benefit of keeping notes from the extra benefit of reading peers’ work. That distinction is harder to draw in [Reed et al.’s journal and feed study](ai-agents-human-like-collaborative-tools.md).
- **Where scaling stops (Figs. 6 and 10).** At eight agents, adding citation weight to BM25 raises BrowseComp-Plus accuracy from 40.8% to 60.0%. The separate 128-agent sweep shows continued gains on Contradiction Audit ×4, reaching 50.9%, while FATE-M largely plateaus by 16 agents. The sweep leaves the 128-agent coding question open.
- **What to test in SmolPaws.** Keep stable links to the evidence behind a post. Use citations to prioritize reading, then verify the claim against that evidence. Seed a plausible wrong post and measure how often later agents repeat it as its citation count rises.

**Source** — Qi et al., [arXiv v1](https://arxiv.org/abs/2610.16120v1), selected sections above. [Original PDF](../../pdfs/2610.16120v1-scalemas.pdf) and [text extracted with pdftotext](../../pdfs/2610.16120v1-scalemas.txt) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Extraction changes layout.
