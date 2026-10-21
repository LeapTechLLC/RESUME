# QuantEntry application resumes

This directory keeps four role/language variants together on the `codex/quantentry-resumes` branch. All four are one-page A4 PDFs with selectable text and links.

| Role | Chinese (XeLaTeX) | English (pdfLaTeX) |
| --- | --- | --- |
| Quantitative Developer (QD) | `qd_zh.tex` → `../output/pdf/qd_zh.pdf` | `qd_en.tex` → `../output/pdf/qd_en.pdf` |
| Quantitative Researcher (QR) | `qr_zh.tex` → `../output/pdf/qr_zh.pdf` | `qr_en.tex` → `../output/pdf/qr_en.pdf` |

Build from this directory with `make`; `make qd_en` and the analogous target compile one version. TeX intermediates go to `.build/`. The common layout is in `resume_style.sty`.

QD emphasizes KaFang's low-latency C++/DPDK work, Lingjun's FPGA/Level-2 pipeline, trading-system infrastructure, Hvisor/Rust-CUDA, VCCFly's Agent Commerce APIs, and the BTCUSDT research platform. QR emphasizes Lingjun's factor and order-queue work, Polymarket/Polaris hypotheses, the A-share factor replication and BTCUSDT research platform, and VCCFly's research/presentation work. Azure Copilot and PromptFlow appear in both as relevant AI engineering experience.

VCCFly is an independent AI/Web3 project, not an employer. In application forms, the most recent completed employer/internship is KaFang Tech (Jan--Apr 2026); the current status is Ph.D. student. Do not copy VCCFly into a "current company" or "most recent employer" field. Token issuance is omitted from these general QD/QR versions because the chain, contract, technical contribution and outcome have not been documented in the source ledger.

The source and conflict ledger is in [experience_bank.md](experience_bank.md). These four PDFs are application-ready drafts; inspect each role's eligibility and application form before uploading. The candidate is currently a Ph.D. student and requested that no expected graduation year appear in the resumes; the working estimate for application forms is July 2028.
