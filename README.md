## Jan Konrad Kruszyński

**ML, Data & Quantitative Engineering** · MSc in Mathematics and Mathematical Science (University of Galway)
EU citizen based in Ireland — open to Ireland, Switzerland, the Netherlands, DACH, the Nordics and the Gulf

I build models that report calibrated uncertainty, and local-first software designed to be audited: every headline number traces back to a held-out test, and every known weakness is written down.

[Portfolio](https://jankonradk.github.io/) · [LinkedIn](https://www.linkedin.com/in/jan-kruszynski/) · [JanKruszynski@proton.me](mailto:JanKruszynski@proton.me)

---

### Selected work

**[Commuteer](https://github.com/JanKonradK/Commuteer)** — Irish Rail arrival-delay forecasting · [model card](https://github.com/JanKonradK/Commuteer/blob/main/reports/model-card.md) · [overview](https://jankonradk.github.io/#commuteer)
- Collected 41,847 train-days from the public Irish Rail API with an AWS pipeline of 28 Terraform-managed resources (Lambda, EventBridge, S3, CloudWatch).
- PyTorch quantile network: 1.35 min MAE vs 4.02 for the timetable; pinball loss 0.461 vs 0.467 for scikit-learn gradient boosting.
- Conformalized quantile regression: 77.9% coverage of the P10–P90 range against an 80% target, tracked in MLflow.
- Weights exported to 450 KB of JSON; the forward pass is reimplemented in TypeScript and runs offline on the phone, with a 25-case parity test against PyTorch.
- Known weak spot, documented in the model card: InterCity trains (4.45 min MAE, ~70% coverage).

**[Memoria](https://github.com/JanKonradK/Memoria)** — local-first planner and sync engine · [overview](https://jankonradk.github.io/#memoria)
- A local-first planner for recurring schedules, limits and deadlines across time zones; tried by about 50 people on Windows and Android.
- Per-row Hybrid Logical Clock merge (`shared/src/hlc.ts`); the Rust/Tauri host runs the same TypeScript merge rules in QuickJS, so there is one implementation.
- Encrypted LAN sync: X25519 → HKDF-SHA256 → XChaCha20-Poly1305 (`lan.rs`); an optional Cloudflare Durable Objects relay only ever sees ciphertext.
- Ed25519-signed updates; 186 test and spec files (Vitest, Playwright with axe-core, `cargo test`).

**[Modular-Forms](https://github.com/JanKonradK/Modular-Forms)** — MSc thesis: modular forms built up from sphere packings, lattices and theta functions, with worked proofs and Python visualisations.

**[Topology-of-LLMs](https://github.com/JanKonradK/Topology-of-LLMs)** — topological data analysis applied to the geometry of language-model representation spaces.

---

### Background

- **DataForce** — Language Data Scientist, 2022–2024. Evaluated LLM output; initiated a review-automation workflow with the engineering team that raised daily checked comparisons from ~100 to ~2,000; Python/SQL data preparation; internal document Q&A apps.
- **AirNav Ireland** — Air Traffic Control Trainee, 2024 (27-person cohort): accuracy and decisions under time pressure.
- **University of Galway** — Mathematics Tutor & Teaching Assistant, 2021–2022 (~400 students enrolled across calculus and algebra modules).

**Languages:** English C2 · Polish native · German B2

---

### Verified certificates (Coursera, 2026)

| Certificate | Issuer | Applied to |
|---|---|---|
| [Financial Engineering and Risk Management Specialization](https://coursera.org/verify/specialization/KJXRRACSV4HP) | Columbia University | Extends my MSc Financial Modelling module |
| [Investment Management with Python and Machine Learning Specialization](https://coursera.org/verify/specialization/XTN7PKY9XREK) | EDHEC Business School | Builds on MSc Mathematical Optimisation |
| [Algorithms Specialization](https://coursera.org/verify/specialization/4Z376PAAVNZA) | Stanford Online | Formal algorithm analysis on a proof-based degree |
| [MLOps \| Machine Learning Operations Specialization](https://coursera.org/verify/specialization/A7LDYLMZ2WFU) | Duke University | Commuteer's MLflow tracking, Terraform and CI |
| [TensorFlow 2 for Deep Learning Specialization](https://coursera.org/verify/specialization/DH9ZQRCRHW87) | Imperial College London | Alongside the PyTorch quantile model in Commuteer |
| [IBM RAG and Agentic AI Professional Certificate](https://coursera.org/verify/professional-cert/K9JQ4YF5M5BM) | IBM | Document Q&A work at DataForce |
| [Google AI Professional Certificate](https://coursera.org/verify/professional-cert/FX0DJDE322SP) | Google | Checking AI output before it is used |
| [Snowflake Data Engineering Professional Certificate](https://coursera.org/verify/professional-cert/JE5Z3QCTU303) | Snowflake | SQL data preparation at DataForce |
| [AWS Security Engineer Advanced Professional Certificate](https://coursera.org/verify/professional-cert/RXLAZPAYQ6CD) | Amazon Web Services | IAM and secrets handling in Commuteer's AWS pipeline |

---

<sub>Built with AI coding assistants (Claude Code, Codex); problem framing, evaluation design, and verification are mine.</sub>
