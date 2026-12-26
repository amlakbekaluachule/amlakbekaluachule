# Amlakbekalu Achule

**Computer Science and Applied Mathematics, Columbia University (2028) · C.P. Davis Scholar · New York**

Systems, markets, and mathematics. I build software where the hard part is the model: consensus protocols verified under fault injection, autodiff engines written from scratch, supply-chain risk extracted from SEC filings, and fraud models evaluated on real transaction data.

[Portfolio](https://amlakbekalu-portfolio-zeta.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/amlakbekaluachule) · [GitHub](https://github.com/amlakbekaluachule)

---

## Selected work

### Research and quantitative systems

| Project | Summary | Links |
|---|---|---|
| **Shockwave** | Supply-chain stress test built from 1,152 SEC annual reports and 1,180 named-customer links, with anonymized customers identified from past disclosures (42 of 44 correct on known cases). A 20% Apple order cut costs five suppliers an estimated $3.0B in revenue and $1.2B in operating profit in year one; Cirrus Logic loses 17.8% of sales. Backtested at 11.8 points of average sales-growth error against a 13.0 industry baseline, with Monte Carlo bands, sensitivity analysis, systemic-risk ranking, and a live-formula Excel model including a three-statement forecast and DCF. | [Demo](https://amlakbekaluachule.github.io/shockwave/) · [Code](https://github.com/amlakbekaluachule/shockwave) |
| **TensorForge** | Reverse-mode automatic differentiation and neural-network library in NumPy only: broadcasting-aware gradients, matmul, stable cross-entropy, SGD and Adam, finite-difference gradient checking. A 784-128-10 MLP reaches 97.8% MNIST test accuracy, matching a same-size scikit-learn baseline at 97.7%. | [Demo](https://amlakbekaluachule.github.io/tensorforge/) · [Code](https://github.com/amlakbekaluachule/tensorforge) |
| **HomologyLab** | Persistent homology from scratch: GF(2) boundary matrices, Betti numbers, Vietoris-Rips filtrations, matrix reduction with clearing, and exact bottleneck and Wasserstein distances. Verified on the torus (Betti numbers 1, 2, 1) and noisy circles. | [Demo](https://amlakbekaluachule.github.io/homologylab/) · [Code](https://github.com/amlakbekaluachule/homologylab) |
| **SafePay** | Real-time fraud detection: FastAPI service with XGBoost, SHAP explainability, and a deterministic rule-based fallback. Evaluated on the public ULB dataset (284,807 transactions): PR-AUC 0.70, precision 0.79 and recall 0.76 on held-out data. | [Demo](https://amlakbekaluachule.github.io/SafePay/) · [Code](https://github.com/amlakbekaluachule/SafePay) |

### Systems and product engineering

| Project | Summary | Links |
|---|---|---|
| **RaftLab** | Raft consensus implementation with a deterministic fault-injection simulator and invariant checker covering election safety, log matching, state-machine safety, and leader completeness. All four safety checks held across 50 randomized chaos runs; 74 tests, standard library only. | [Demo](https://amlakbekaluachule.github.io/raftlab/) · [Code](https://github.com/amlakbekaluachule/raftlab) |
| **Intellicode Hub** | Browser code editor with AI explain and complete, backed by a React, Node.js, and PostgreSQL application with OAuth and JWT authentication, per-user access control, and rate limiting. | [Demo](https://amlakbekaluachule.github.io/intellicode__hub/) · [Code](https://github.com/amlakbekaluachule/intellicode__hub) |
| **ScholarBot** | AI tutor platform on Next.js and Prisma: structured lessons, enrollment and progress tracking, validated APIs, and an offline tutor fallback. | [Demo](https://amlakbekaluachule.github.io/scholarbot/) · [Code](https://github.com/amlakbekaluachule/scholarbot) |
| **MeetSync** | Meeting platform with WebRTC, Socket.io, and GraphQL: peer-to-peer media with server fallback, deterministic scheduling, Redis-backed scaling path, and Prisma data layer. | [Demo](https://amlakbekaluachule.github.io/MeetSync/) · [Code](https://github.com/amlakbekaluachule/MeetSync) |

Every project above ships a live demo, a test suite, and continuous integration.

---

## Experience

- **Undergraduate Research Fellow, Columbia Fusion Research Center** (2026) — physics-based truncation boundaries for tokamak equilibria in GPEC (Julia), combining cubic splines with an analytic logarithmic-divergence method; two resistive layer-width models cross-validated to 0.1% agreement.
- **Backend Developer, Homi** (2025-2026) — FastAPI and PostgreSQL roommate-matching backend serving 500+ concurrent users; Redis caching and matching heuristics.
- **Machine Learning Intern, Space Science and Geospatial Institute, Addis Ababa** (2025) — Python image library processing 10,000 satellite images per day; CNN solar-storm detection at 92% accuracy.
- **Student IT Technician, Columbia University Information Technology** (2024-present) — hardware, software, and audiovisual support across 100+ classrooms.

## Recognition

- C.P. Davis Scholar, Columbia University; Summer@SEAS Research Fellow.
- First place, Ethiopia, NASA Space Apps Challenge 2023.
- Bronze medals, International Youth Math Challenge and International Astronomy and Astrophysics Competition.
- Coach, Team Ethiopia, International Olympiad on Astronomy and Astrophysics.

## Technical profile

**Languages:** Python, TypeScript, JavaScript, C, Java, SQL, Julia
**Systems and tools:** React, Next.js, Node.js, FastAPI, PostgreSQL, Redis, Docker, Git, GitHub Actions
**Methods:** Monte Carlo simulation, backtesting, numerical ODE solvers, automatic differentiation, persistent homology
**Libraries:** NumPy, pandas, scikit-learn, XGBoost

---

Columbia University, B.S. Computer Science with a minor in Applied Mathematics, expected May 2028. Coursework includes data structures, computer science theory, computer systems, artificial intelligence, advanced programming in C, discrete mathematics, and probability theory.

Open to software engineering, quantitative research, and finance internships for Spring and Summer 2027. Based in New York; open to relocation.
