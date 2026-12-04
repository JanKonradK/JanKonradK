### Jan Kruszyński
ML & data · MSc in Mathematics and Mathematical Science (University of Galway)

I build models that say how sure they are, and check whether they are right: probabilistic forecasting with calibrated ranges, honest evaluation, and software that keeps working offline.

Previously **20 months at DataForce** evaluating LLM output and building data checks in Python and SQL; I started a comparison-review automation with the engineers that took daily checked comparisons from **~100 to ~2,000**.

| Project | What it shows | Stack |
|---|---|---|
| [**Commuteer**](https://github.com/JanKonradK/Commuteer) | Irish Rail delay forecasting from data I collected: AWS pipeline (28 Terraform resources), 41,847 train-days. PyTorch quantile network: 1.35 min average error vs 4.02 for the timetable; pinball loss 0.461 vs 0.467 for gradient boosting; conformal calibration reaches 77.9% against an 80% target. InterCity trains are the known weak spot (drift, under-coverage), documented in the [model card](https://github.com/JanKonradK/Commuteer/blob/main/reports/model-card.md). Model runs on-device in an Android app. | Python · PyTorch · scikit-learn · MLflow · AWS Lambda/S3/EventBridge · Terraform · TypeScript |
| [**Memoria**](https://github.com/JanKonradK/Memoria) | Local-first app and sync engine: per-row hybrid-logical-clock merge, X25519/XChaCha20-Poly1305 encrypted LAN sync (Rust/Tauri host + Capacitor Android), Ed25519-signed update manifests. Tried by ~50 people. | TypeScript · React · Rust (Tauri) · Capacitor · IndexedDB · Vitest · Playwright |
| [**Modular-Forms**](https://github.com/JanKonradK/Modular-Forms) | MSc project: sphere packings, lattices and theta functions leading to modular forms, with worked proofs. | LaTeX · TikZ |

**Languages:** English C2 · Polish native · German B2

Built with AI coding assistants (Claude Code, Codex); problem framing, evaluation and verification are mine.

[Portfolio](https://jankonradk.github.io) · [LinkedIn](https://www.linkedin.com/in/jan-kruszynski/) · JanKruszynski@proton.me
