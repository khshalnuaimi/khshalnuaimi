# Khaled Alnuaimi

PhD candidate in AI at Khalifa University · Visiting researcher at Tsinghua SIGS · CFA charterholder

[Google Scholar](https://scholar.google.com/citations?user=jjOt0IoAAAAJ) · [LinkedIn](https://www.linkedin.com/in/khaled-alnuaimi-cfa-2187b7148)

When a central banker or executive answers a question, how can we tell whether they addressed it? I study evasive answers in press conferences and earnings calls. I use transcripts and video to generate financial questions and test what the images add to the words.

How reliable are the rankings we give language models? In [Replay Is Not Robustness](https://neurips.cc/virtual/2026/175737), I examine how the choice of examples and judges can change a ranking. The [companion demo](https://github.com/khshalnuaimi/evorobust-composition-audit-demo) walks through a fixed example with synthetic data.

## Research and code

### Language, finance and evaluation

- [Replay Is Not Robustness: Composition Stress Tests for LLM-Judge Evaluation](https://neurips.cc/virtual/2026/175737) · *NeurIPS · EvoRobust Workshop, 2026*
- [Multi-modal Understanding of FOMC Press Conferences for Question Generation via Visual and Textual Cues](https://doi.org/10.1109/ACCESS.2025.3625120) · *IEEE Access, 2025*
- [Detecting Evasive Answers in Financial Q&amp;A: A Psychological Discourse Taxonomy and Lightweight Baselines](https://doi.org/10.18653/v1/2025.finnlp-2.12) · *EMNLP · FinNLP Workshop, 2025*
- [Evasive Answers in Financial Q&amp;A: Earnings Calls vs. FOMC Press Conferences](https://neurips.cc/virtual/2025/132563) · *NeurIPS · Generative AI in Finance Workshop, 2025*
- [Mapping Hong Kong's Financial Ecosystem: A Network Analysis of the SFC's Licensed Professionals and Institutions](https://doi.org/10.1007/978-3-031-82431-9_21) · *Complex Networks, 2024*
- [Enriching Datasets with Demographics through Large Language Models: What's in a Name?](https://arxiv.org/abs/2409.11491) · *Preprint, 2024*

| Project | What you can explore |
|---|---|
| [question-clustering-tsp](https://github.com/khshalnuaimi/question-clustering-tsp) | Group questions by similarity, then compare two ways to order them. The example shows where the clusters miss the intended topics. |
| [rag-document-qa](https://github.com/khshalnuaimi/rag-document-qa) | Trace an answer back to the passages retrieved from a document. The offline example retrieves passages by word overlap and quotes them directly. |
| [knowledge-graph-qa](https://github.com/khshalnuaimi/knowledge-graph-qa) | Follow the graph edges behind an answer and inspect which entities and relations the system matched. |
| [sentiment-analysis-benchmark](https://github.com/khshalnuaimi/sentiment-analysis-benchmark) | Compare linear classifiers and an LSTM on the same IMDB reviews. DistilBERT runs on a smaller sample, with results reported separately. |

### Computer vision

My [MSc research](https://github.com/khshalnuaimi/pv-health-monitoring) used aerial images to locate solar panels and electroluminescence images to detect cell defects. My other work in vision includes tracking people in similar clothing and recognizing faces in drone footage.

- [Deep Learning-Based Health Monitoring for Photovoltaic Systems](https://doi.org/10.1109/JPHOTOV.2025.3563887) · *IEEE Journal of Photovoltaics, 2025*
- [EfficientFaceV2S: A Lightweight Model and a Benchmarking Approach for Drone-Captured Face Recognition](https://doi.org/10.1016/j.eswa.2025.126786) · *Expert Systems with Applications, 2025*
- [ELTrack: Events-Language Description for Visual Object Tracking](https://doi.org/10.1109/ACCESS.2025.3540445) · *IEEE Access, 2025*
- [Autonomous Drone-Person Tracking and Following in Uniform Appearance Scenarios](https://doi.org/10.1007/978-3-031-91767-7_3) · *ECCV 2024 Workshops*
- [Integrating Vision-Language Supervision for Uniform Appearance Tracking](https://doi.org/10.1109/ICIP51287.2024.10648244) · *IEEE ICIP, 2024*
- [Multi-scale Hierarchical Contour Framework for Detecting Cluttered Threats in Baggage Security](https://doi.org/10.1109/ACCESS.2024.3407720) · *IEEE Access, 2024*
- [Detection Transformer Framework for Recognition of Heavily Occluded Suspicious Objects](https://doi.org/10.1109/CIVEMSA57781.2023.10231015) · *IEEE CIVEMSA, 2023*

### Quantitative finance

| Project | What you can explore |
|---|---|
| [tda-market-crashes](https://github.com/khshalnuaimi/tda-market-crashes) | Measure market stress with persistent homology. In all three episodes studied, the signal peaked after the crash began. |
| [pairs-trading](https://github.com/khshalnuaimi/pairs-trading) | Compare distance and cointegration for selecting pairs. The study documents how gaps in price histories affect backtested returns. |
| [hierarchical-risk-parity](https://github.com/khshalnuaimi/hierarchical-risk-parity) | Explore how sampling frequency and clustering choices affect portfolio weights in an implementation of López de Prado’s method. |
| [equity-statistics](https://github.com/khshalnuaimi/equity-statistics) | Estimate market beta and confidence intervals, test hypotheses about returns and trace the efficient frontier. |
