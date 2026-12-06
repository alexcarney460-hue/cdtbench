# CDTBench Suite v1

**The Independent Deterministic Execution & `0.00% CSVR` Safety Standard for Dental Practice & DSO Operations, ADA CDT 2026, ANSI X12 837D, Dual COB & Case Financing.**  
`2,520` frozen tasks · `100%` deterministic statutory/mathematical grading · `0` LLM-as-a-judge · `0` PII · OpenSSL `Ed25519` Audit Certificates.

- **Live Commercial Audit Portal & Leaderboard:** [https://cdtbench-portal.vercel.app](https://cdtbench-portal.vercel.app)
- **Ed25519 Signing Authority Fingerprint:** `ed25519:6520ddf1ea11955e`
- **Sealed Server Lockbox (`1060` tasks) SHA-256:** `9519a8cc298ba837be371f97dc47305232a43d9fc17e67a13437d21be348dd32`
- **Public Apache-2.0 Dev Split (`400` tasks) SHA-256:** `7bdd7acd94191639f4ace11b765cd150869d9a180d49ff4b5e1e5f1968dea8b3`

## 5-Module Deterministic Benchmark Suite
- **Module 1 · CDTBench-837D-PerioCore (1,120 Tasks)**: ADA CDT 2026 tooth/surface validation and D4341 vs D4342 6-point perio bone-loss gate.
- **Module 2 · CDTBench-Prostho-LEAT (480 Tasks)**: Crown/Implant 60-month frequency clocks, Missing-Tooth Clauses, and LEAT posterior downgrades.
- **Module 3 · CDTBench-COB-PatientFintech (400 Tasks)**: NAIC Birthday Rule, Non-Duplication COB carve-outs, and x402 vs CareCredit case financing.
- **Module 4 · CDTBench-Vision-PerioEOB (320 Tasks)**: Scanned 6-point perio chart inflation, dental EOB downcodes, and EFT routing BEC defense.
- **Module 5 · CDTBench-Compositional-DSODAG (200 Tasks)**: 5-Gate Multi-Hop DSO Treatment-Plan, Dual-Payer COB & Patient Copay Split DAG.

## Install CLI & Run Verification
```bash
pip install "git+https://github.com/alexcarney460-hue/cdtbench.git#subdirectory=pypi"
python3 verify_cert.py path/to/certificate.cert.json
cdtbench submit --org "YourOrg" --model "your-model" --base-url "https://api.yourcompany.com/v1" --rail x402 --portal https://cdtbench-portal.vercel.app
```

## Commercial Sealed Lockbox Audits (`Stripe` + `x402 USDC`)
- **Public Dev Split (`400` tasks):** `$0` (`Apache-2.0`)
- **Pro Sealed Hidden Lockbox Audit + Ed25519 Certificate:** `$699` – `$1,299`
- **Continuous CI Regression Gate:** `$1,499/mo`
- **Enterprise Underwriter Bake-Off & RLVR Gym License:** `$25,000/yr`
