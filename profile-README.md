<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Himal Mangla, Lead AI Engineer. I lead production AI work across retrieval, agents, inference and evaluation. My focus is reliability, cost and measurable quality." src="assets/hero-light.svg" width="100%">
</picture>

I choose models by constraint: latency, cost, risk, and how much evidence a decision needs. The three projects below are that argument in working form.

[LinkedIn](https://www.linkedin.com/in/himal-mangla/) · [Medium](https://medium.com/@himalmangla) · [Studio Numen](https://www.instagram.com/studio_numen/)

---

## Selected work

### [SOPilot](https://github.com/Himal-dev/SOPilot)

<img src="https://raw.githubusercontent.com/Himal-dev/SOPilot/main/docs/images/SOPilot_architecture.drawio.png" alt="SOPilot system architecture" width="640">

Agent framework for procedure-driven workflows such as inspections and intake, where skipped steps and unsupported claims are not acceptable. A written SOP compiles into a voice and vision agent that follows the steps in order, records the evidence behind its conclusions, and stops for human review when evidence is missing.

Open source. Five reference agents, including plant triage and car inspection.

[Code](https://github.com/Himal-dev/SOPilot) · [Article](https://medium.com/@himalmangla/building-voice-and-vision-native-ai-agents-from-sops-af6d2c641738)

### [Small Models Matter](https://github.com/Himal-dev/small-models-matter)

<img src="https://raw.githubusercontent.com/Himal-dev/small-models-matter/main/docs/assets/decision-replay.gif" alt="Snake decision replay with Q-values" width="640">

A working argument against defaulting to an LLM. A 20,099-parameter network plays Snake from 24 state features, not pixels, and decides in 37 µs median on one CPU thread. The demo exposes the weights and Q-values behind each move, and the benchmark is reproducible. It beats a safe-move rule over 100 seeded games. That does not prove anything about stronger search-based players.

[Live demo](https://himal-dev.github.io/small-models-matter/) · [Code](https://github.com/Himal-dev/small-models-matter) · [Article](https://medium.com/data-science-collective/does-this-decision-really-need-an-llm-54379410d7dc)

### [Citebase](https://github.com/Himal-dev/citebase)

<img src="https://raw.githubusercontent.com/Himal-dev/citebase/main/docs/assets/solution.gif" alt="Citebase demo: messy packet to reconciled record" width="640">

Document answers with citations you can check. Messy packets, digital and scanned PDFs, stamped photos, multi-sheet spreadsheets, become one reconciled record where every value is grounded to its source. Conflicts are flagged with both sources cited, corrections are learned per tenant without leaking across tenants, and unsupported questions are refused instead of guessed.

80 tests. Offline demo with zero model calls.

[Code](https://github.com/Himal-dev/citebase)

**Outside work: Studio Numen.** I build interactive installations with computer vision, projection and spatial audio. It keeps my perception and real-time systems skills honest. [Studio Numen](https://www.instagram.com/studio_numen/) · [Code](https://github.com/Himal-dev/interactive-art)

---

## Writing

Three articles, each tied to a system above.

- [Does This Decision Really Need an LLM?](https://medium.com/data-science-collective/does-this-decision-really-need-an-llm-54379410d7dc) How to choose between an LLM, a decision model and a small neural network, based on latency, cost and what happens when the model is wrong. *Data Science Collective, 2026*
- [Building Voice and Vision-Native AI Agents from SOPs](https://medium.com/@himalmangla/building-voice-and-vision-native-ai-agents-from-sops-af6d2c641738) Why prompt-chained agents drift, and what a compiled procedure with an evidence ledger does differently. *2026*
- [Why Your RAG System Is Failing](https://medium.com/data-science-collective/why-your-rag-system-is-failing-vector-search-vs-cross-encoders-c239048afe7d) Vector search alone was not enough. With hybrid retrieval and cross-encoder reranking, reported relevance improved from 47% to 91%. *Data Science Collective, 2025*

---

## Background

| Company | Work | Time |
|---|---|---|
| **Simpplr** | Lead AI Engineer, current role | 1.3 years |
| **Probo** | Data science leadership | 1.4 years |
| **Amazon** | Data science and business intelligence | 5+ years |
| **Mu Sigma** | Decision science | 1.9 years |

National Institute of Technology, Kurukshetra.
