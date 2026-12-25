# Khaled Alnuaimi

AI researcher · financial NLP · multimodal affect &amp; deception analysis · PhD candidate (AI), Khalifa University · CFA charterholder

[Google Scholar](https://scholar.google.com/citations?user=jjOt0IoAAAAJ) · [LinkedIn](https://www.linkedin.com/in/khaled-alnuaimi-cfa-2187b7148)

I treat central-bank and corporate communication as a multimodal signal: what speakers say, how they hedge or evade under questioning, and what their face and delivery reveal that the transcript does not. I build interpretable models and benchmarks for evasion and discourse analysis in financial Q&amp;A — FOMC press conferences, earnings calls — and I work on multimodal video+text understanding and LLM-as-judge evaluation. The through-line: turn affect, pragmatics, and deception cues into measurable, falsifiable signals.

**Now (2026):** finishing a PhD on agent-based financial question generation; building autonomous, validation-gated research-and-trading systems; Visiting Researcher at Tsinghua SIGS (since Sep 2026).

## Research

Financial NLP and central-bank communication:

| Paper | Venue / Year | What it shows |
|---|---|---|
| [Replay Is Not Robustness: Composition Stress Tests for LLM-Judge Evaluation](https://neurips.cc/virtual/2026/175737) | NeurIPS 2026 Workshop on Self-Evolving Diversity-Driven Search for Robust AI Systems (EvoRobust) | In recorded examples from stress tests of LLM-judge evaluation, changing which items or judges are included changes agreement scores and can reverse the order of judges, even when the original item selection can be replayed exactly. |
| [Multi-modal Understanding of FOMC Press Conferences for Question Generation via Visual and Textual Cues](https://doi.org/10.1109/ACCESS.2025.3625120) | IEEE Access, 2025 | FOMC-QA, a ~40h multimodal video+transcript dataset; Vision-Language Models beat text-only LLMs at financial question generation by exploiting visual grounding. |
| [Detecting Evasive Answers in Financial Q&amp;A: A Psychological Discourse Taxonomy and Lightweight Baselines](https://doi.org/10.18653/v1/2025.finnlp-2.12) | FinNLP Workshop @ EMNLP 2025 | A deception-psychology taxonomy and interpretable baselines (hedges, tense, embedding alignment) for evasive-answer detection on annotated earnings-call Q&amp;A. |
| [Evasive Answers in Financial Q&amp;A: Earnings Calls vs. FOMC Press Conferences](https://neurips.cc/virtual/2025/132563) | NeurIPS 2025 Workshop on Generative AI in Finance | A three-level psychology/pragmatics taxonomy and lightweight baselines, comparing evasion in earnings calls vs. FOMC press conferences. |
| Enriching Datasets with Demographics through Large Language Models: What's in a Name? | Preprint, 2024 ([arXiv:2409.11491](https://arxiv.org/abs/2409.11491)) | Zero-shot LLMs match or beat bespoke supervised models at name-based demographic enrichment; surfaces systematic LLM biases (notably age underestimation). |
| [Mapping Hong Kong's Financial Ecosystem: A Network Analysis of the SFC's Licensed Professionals and Institutions](https://doi.org/10.1007/978-3-031-82431-9_21) | Complex Networks 2024 | Network analysis of Hong Kong's licensed financial professionals and institutions. |

Computer vision — detection, tracking, and face analysis:

| Paper | Venue / Year | What it shows |
|---|---|---|
| [EfficientFaceV2S: A Lightweight Model and a Benchmarking Approach for Drone-Captured Face Recognition](https://doi.org/10.1016/j.eswa.2025.126786) | Expert Systems with Applications, 2025 | A lightweight model and benchmark for face recognition on drone-captured imagery. |
| [ELTrack: Events-Language Description for Visual Object Tracking](https://doi.org/10.1109/ACCESS.2025.3540445) | IEEE Access, 2025 | Language-described, event-based visual object tracking. |
| [Multi-scale Hierarchical Contour Framework for Detecting Cluttered Threats in Baggage Security](https://doi.org/10.1109/ACCESS.2024.3407720) | IEEE Access, 2024 | A multi-scale contour framework for detecting cluttered threats in X-ray baggage. |
| [Autonomous Drone-Person Tracking and Following in Uniform Appearance Scenarios](https://doi.org/10.1007/978-3-031-91767-7_3) | ECCV 2024 Workshops | Drone-based person tracking and following under uniform-appearance conditions. |
| [Integrating Vision-Language Supervision for Uniform Appearance Tracking](https://doi.org/10.1109/ICIP51287.2024.10648244) | IEEE ICIP 2024 | Vision-language supervision for tracking targets of near-identical appearance. |
| [Detection Transformer Framework for Recognition of Heavily Occluded Suspicious Objects](https://doi.org/10.1109/CIVEMSA57781.2023.10231015) | IEEE CIVEMSA 2023 | A DETR-based framework for recognizing heavily occluded suspicious objects. |

Earlier work:

| Paper | Venue / Year | What it shows |
|---|---|---|
| [Deep Learning-Based Health Monitoring for Photovoltaic Systems](https://doi.org/10.1109/JPHOTOV.2025.3563887) | IEEE Journal of Photovoltaics, 2025 | A two-stage UAV-imagery pipeline (SegFormer segmentation + YOLOv8 anomaly detection) for PV health monitoring. My MSc thesis work. [code](https://github.com/khshalnuaimi/pv-health-monitoring) |

Several manuscripts on FOMC/ECB communication, facial-behavior benchmarks, and discourse modeling are under review.

## Systems

| Repo | What it is |
|---|---|
| [sentiment-analysis-benchmark](https://github.com/khshalnuaimi/sentiment-analysis-benchmark) | A reproducible NLP benchmark comparing classical ML, an LSTM trained from scratch, and DistilBERT for sentiment classification on IMDB — negation-aware preprocessing, train-only vocabularies, and a held-out test split. |
| [pv-health-monitoring](https://github.com/khshalnuaimi/pv-health-monitoring) | Official implementation of my IEEE Journal of Photovoltaics paper — a two-stage SegFormer + YOLOv8 pipeline for UAV-based solar-panel segmentation and anomaly detection. |
| [evorobust-composition-audit-demo](https://github.com/khshalnuaimi/evorobust-composition-audit-demo) | Companion demo for my NeurIPS 2026 EvoRobust workshop paper, *Replay Is Not Robustness* — a small standard-library Python example, on fabricated data, of how changing the items or judges in an LLM-as-judge evaluation can change its agreement scores and judge rankings. |
| [equity-statistics](https://github.com/khshalnuaimi/equity-statistics) | A statistical toolkit for equity returns — exploratory analysis, Student-t confidence intervals, CAPM beta, hypothesis tests, and Markowitz portfolios on public market data. |
| [tda-market-crashes](https://github.com/khshalnuaimi/tda-market-crashes) | Topological data analysis of financial time series — a persistent-homology regime-stress signal on index returns, reproducing the landscape-norm signal of Gidea & Katz (2018) on public data. |
| [question-clustering-tsp](https://github.com/khshalnuaimi/question-clustering-tsp) | Cluster a corpus of questions by semantic similarity and order each cluster with a from-scratch TSP heuristic — sentence embeddings, k-medoids, nearest-neighbor + 2-opt. |
| [rag-document-qa](https://github.com/khshalnuaimi/rag-document-qa) | Provider-agnostic retrieval-augmented generation for document QA — sentence-aware chunking, a from-scratch NumPy vector store with maximal marginal relevance, cited grounded answers, and a fully offline fallback (extractive backend + hashing embeddings) that runs with no API key. |
| [knowledge-graph-qa](https://github.com/khshalnuaimi/knowledge-graph-qa) | Question answering over a knowledge graph — entity and relation linking, breadth-first shortest-path explanations, type-gated multi-hop reasoning, and answers that carry the graph triples behind them, with "I don't know" when linking fails and an offline embedding fallback. |
| [pairs-trading](https://github.com/khshalnuaimi/pairs-trading) | Statistical pairs trading from scratch — distance (SSD) and Engle–Granger cointegration pair selection, z-score signals, and a look-ahead-free backtest on public data, with a study comparing both selection families. |
| [hierarchical-risk-parity](https://github.com/khshalnuaimi/hierarchical-risk-parity) | A Python implementation of López de Prado's Hierarchical Risk Parity — SciPy clustering and leaf order, recursive bisection — with a five-task S&amp;P 500 sector study on public data. |

More to come — agentic-LLM and autonomous-systems work, published as it's cleaned up. Some autonomous-systems research stays private; details on request.

## Stack

Python · PyTorch · Hugging Face Transformers · LLM agents (RAG, LoRA / instruction tuning, LLM-as-judge) · vision-language &amp; multimodal models · cvxpy / scipy portfolio optimization · purged walk-forward backtesting · LaTeX.

## Contact

[LinkedIn](https://www.linkedin.com/in/khaled-alnuaimi-cfa-2187b7148) · [Google Scholar](https://scholar.google.com/citations?user=jjOt0IoAAAAJ)
