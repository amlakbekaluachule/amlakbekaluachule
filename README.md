# Amlakbekalu Achule

**Computer Science and Applied Mathematics, Columbia University (2028) · C.P. Davis Scholar · New York**

Systems, markets, and mathematics. I build software where the hard part is the model: consensus protocols verified under fault injection, autodiff engines written from scratch, supply-chain risk extracted from SEC filings, and fraud models evaluated on real transaction data.

[Portfolio](https://amlakbekalu-portfolio-zeta.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/amlakbekaluachule) · [GitHub](https://github.com/amlakbekaluachule)

---

## Selected work

### Research and quantitative systems

| Project | Summary | Links |
|---|---|---|
| **Shockwave** | Supply-chain stress test built from 1,152 SEC annual reports and 1,180 named-customer links, with anonymized customers identified from past disclosures (42 of 44 correct on known cases). A 20% Apple order cut costs five suppliers an estimated $3.0B in revenue and $1.2B in operating profit in year one; Cirrus Logic loses 17.8% of sales. A contagion engine propagates shocks round by round through the supplier graph, a vulnerability score ranks 69 firms, and correlated Monte Carlo (Gaussian copula) prices tail risk as VaR and expected shortfall. Backtested on a casebook of real shocks with the misses published; live-formula Excel model with a three-statement forecast and DCF. 59 tests. | [Demo](https://amlakbekaluachule.github.io/shockwave/) · [Code](https://github.com/amlakbekaluachule/shockwave) |
| **TensorForge** | Reverse-mode automatic differentiation and neural-network library in NumPy only, with second-order derivatives: per-op VJP rules give exact Hessians and Hessian-vector products, verified against finite differences. LayerNorm, BatchNorm, multi-head attention, AdamW and LR schedules included. A character-level Transformer language model trained with it reaches validation perplexity 10.5 (uniform baseline 57); a 784-128-10 MLP reaches 97.8% MNIST accuracy, matching scikit-learn at 97.7%. 72 tests. | [Demo](https://amlakbekaluachule.github.io/tensorforge/) · [Code](https://github.com/amlakbekaluachule/tensorforge) |
| **HomologyLab** | Persistent homology from scratch: Vietoris-Rips and alpha complexes (from-scratch Bowyer-Watson Delaunay), cubical persistence for images, GF(2) matrix reduction with clearing, exact bottleneck and p-Wasserstein distances, persistence landscapes and images, and the Mapper algorithm. Verified on the torus (Betti numbers 1, 2, 1), spheres, and noisy annuli, with measured stability inside the theoretical bound. 316 tests. | [Demo](https://amlakbekaluachule.github.io/homologylab/) · [Code](https://github.com/amlakbekaluachule/homologylab) |
| **SafePay** | Real-time fraud detection as a system: FastAPI service with XGBoost and SHAP explainability, streaming scoring with per-card velocity features, PSI/KS drift monitoring, and model governance — a registry whose promotion gate blocks regressing challengers, shadow scoring, and an analyst case queue with a rule-replay sandbox. Evaluated on the public ULB dataset (284,807 transactions): PR-AUC 0.704, precision 0.79 and recall 0.76 on held-out data, reproduced by test. 96 tests. | [Demo](https://amlakbekaluachule.github.io/SafePay/) · [Code](https://github.com/amlakbekaluachule/SafePay) |

### Systems and product engineering

| Project | Summary | Links |
|---|---|---|
| **RaftLab** | Raft consensus taken past the paper: joint-consensus membership changes, chunked snapshot transfer, PreVote and CheckQuorum, and linearizable reads, under a deterministic fault-injection simulator (asymmetric partitions, clock skew). A 150-seed chaos suite held all five safety invariants with 0 violations and caught three deliberately broken mutant Rafts. 330 tests, standard library only. | [Demo](https://amlakbekaluachule.github.io/raftlab/) · [Code](https://github.com/amlakbekaluachule/raftlab) |
| **Intellicode Hub** | Browser code platform backed by React, Node.js, and PostgreSQL with OAuth and JWT authentication, per-user access control, and rate limiting — plus real-time collaborative editing on a from-scratch RGA sequence CRDT, with randomized multi-replica tests proving convergence under concurrent edits. | [Demo](https://amlakbekaluachule.github.io/intellicode__hub/) · [Code](https://github.com/amlakbekaluachule/intellicode__hub) |
| **ScholarBot** | Tutoring platform on Next.js and Prisma whose learning engine is real: SM-2 spaced repetition, Bayesian Knowledge Tracing over a prerequisite graph (property-tested to never unlock a concept early), and document-grounded answers that quote their sources or abstain. 74 tests. | [Demo](https://amlakbekaluachule.github.io/scholarbot/) · [Code](https://github.com/amlakbekaluachule/scholarbot) |
| **MeetSync** | Meeting platform with an SFU forwarding layer: a from-scratch GCC bandwidth estimator drives simulcast layer switching, live transcription carries speaker labels and latency stats, action items are extracted deterministically, and scheduling stays correct across DST transitions. 55 tests plus 28 smoke checks. | [Demo](https://amlakbekaluachule.github.io/MeetSync/) · [Code](https://github.com/amlakbekaluachule/MeetSync) |

Every project above ships a live demo and a test suite — over 1,000 tests across the eight systems.

---

## Experience

- **Undergraduate Research Fellow, Columbia Fusion Research Center** (2026) — physics-based truncation boundaries for tokamak equilibria in GPEC (Julia), combining cubic splines with an analytic logarithmic-divergence method; two resistive layer-width models cross-validated to 0.1% agreement.
- **Backend Developer, Homi** (2025-2026) — FastAPI and PostgreSQL roommate-matching backend serving 500+ concurrent users; Redis caching and matching heuristics.
- **Machine Learning Intern, Space Science and Geospatial Institute, Addis Ababa** (2025) — Python image library processing 10,000 satellite images per day; CNN solar-storm detection at 92% accuracy.
- **Student IT Technician, Columbia University Information Technology** (2024-present) — hardware, software, and audiovisual support across 100+ classrooms.

## Technical profile

**Languages:** Python, TypeScript, JavaScript, C, Java, SQL, Julia
**Systems and tools:** React, Next.js, Node.js, FastAPI, PostgreSQL, Redis, Docker, Git, GitHub Actions
**Methods:** Monte Carlo simulation, backtesting, numerical ODE solvers, automatic differentiation, persistent homology
**Libraries:** NumPy, pandas, scikit-learn, XGBoost

---

Columbia University, B.S. Computer Science with a minor in Applied Mathematics, expected May 2028. Coursework includes data structures, computer science theory, computer systems, artificial intelligence, advanced programming in C, discrete mathematics, and probability theory.

Open to software engineering, quantitative research, and finance internships for Spring and Summer 2027. Based in New York; open to relocation.
