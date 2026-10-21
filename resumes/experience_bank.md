# Experience bank and source ledger

Internal editing reference, not an application attachment. Sources were reviewed on 2026-10-14.

## Branch coverage

Reviewed all 19 local heads: `0`, `English`, `MicroSoft/Eng`, `MicroSoft/Eng2`, `MicroSoft/Eng3`, `MicroSoft/Senior-Software-Engineer/Chinese`, `agent-duanju`, `app`, `bytedance-jindouyun-aiinfra`, `crypto`, `jumptrading`, `lingjun`, `main`, `optiver`, `quant`, `quant-research`, `quant-research-centuryfrontier`, `quit`, `remote`; also the fetched `origin/main` and `origin/English`. These contain 15 distinct `cv.tex` versions. Notable duplicate sets are `main`/`quant`/`origin/main`, `English`/`MicroSoft/Eng2`/`origin/English`, `MicroSoft/Eng`/`lingjun`, and `jumptrading`/`remote`. The live remote branch list could not be checked because GitHub SSH reported the account suspended.

## Consolidated facts used in the four variants

| Experience | Supported details | Main source |
| --- | --- | --- |
| Education | CAS ICT computer science master-to-Ph.D. track; undergraduate Information and Computational Science major, CS minor, 3.7/4.0, rank 2/110; advisor Ninghui Sun. Candidate confirmed current Ph.D. enrollment and asked to omit projected graduation from the resumes. Current application-form estimate: July 2028. | `main:cv.tex`, `English:cv.tex`, user clarification |
| KaFang Tech, Jan–Apr 2026 | Quant internship; TurboMem lock-free C++ DPDK memory-pool design with THP/NUMA; kernel-bypass DPDK/ef_vi/Solarflare work; CPU affinity/cache-layout optimization; offline LLM VS Code Agent. QR branch also describes exploratory CNN gold-futures forecasting. | `MicroSoft/Eng3:cv.tex`, `jumptrading:cv.tex`, `quant-research:cv.tex`, `0:cv.tex` |
| Lingjun Investment, Feb–Jun 2024 | FPGA-sourced Level-2 A-share order/trade ingestion, Kafka/Redis distribution/replay; Kubernetes HA and Ansible/Shell/Python automation; TSFresh feature extraction and IC screening; limit-up order-queue research. | `English:cv.tex`, `MicroSoft/Eng3:cv.tex`, `lingjun:cv.tex` |
| Microsoft Azure AI, Jul–Oct 2024 | VS Code Agent on Azure Copilot APIs for .NET-to-Python SDK/test-code translation. | `MicroSoft/Eng3:cv.tex`, `0:cv.tex` |
| Microsoft PromptFlow, Sep–Dec 2023 | React/TypeScript components and data-flow debugging for a multi-Agent workflow platform. | `MicroSoft/Eng3:cv.tex`, `0:cv.tex` |
| Polymarket | C++ BTC five-minute order book and two-sided quoting prototype; OFI/BTC spot signals; XGBoost adverse-selection research. | `quant-research-centuryfrontier:cv.tex`, `quant-research:cv.tex` |
| Polaris / US equities | IBKR-connected factor/backtest/portfolio tool; research-report/news signal extraction; TWAP/VWAP execution study. | `quant-research-centuryfrontier:cv.tex` |
| VCCFly | Independent Codex-assisted AI/Web3 product project, built and deployed; public site and local Next.js/Prisma repo contain inventory-to-quote, procurement policy, payment, fulfillment, support and auditable receipt flows. An 11-slide market/business/partner deck exists. Candidate clarified that this is a project, not a company or employer. | `MicroSoft/Eng:cv.tex`, `quant-research-centuryfrontier:cv.tex`, `/Users/comet/faka/faka-main`, `/Users/comet/Downloads/VCCFLY-deck.pdf`, [site](https://vccfly.com/), user clarification on 2026-10-21 |
| Hvisor / Rust-CUDA | Rust/AArch64 hypervisor boot and ARM/FPGA adaptation; CUDA 12.x/toolchain/CI contribution, acknowledged by project blog. | `main:cv.tex`, `MicroSoft/Eng3:cv.tex` |
| Chrome State MCP | TypeScript/Chrome MV3/MCP bridge and resumable workflow runner for browser Agent clients. | `0:cv.tex` |
| A-share spectral factor replication | FFT factor calculation, minute-data quality checks, point-in-time universe, Rank IC/deciles, next-open shadow execution; 546-stock minute-data coverage/download. Long-horizon results are pending. | Codex project `因子复现-滴水石穿`, `/Users/comet/Documents/ChatGPT/因子复现-滴水石穿` |
| BTCUSDT local research platform | Python factor plugins, train/out-of-sample IC/ICIR, minute-bar backtesting, shadow trades and cost-aware replay UI. No live order connection. | Codex project `hft2`, `/Users/comet/Documents/ChatGPT/hft2` |
| Publications | Solo-authored [TurboMem arXiv preprint](https://arxiv.org/abs/2603.18690) (2026); coauthored [Applied Sciences GCN gesture paper](https://www.mdpi.com/2076-3417/11/24/11951) (2021). | `main:cv.tex`, publisher/arXiv pages |

## Other reviewed experience

The branches also mention IBKR options and crypto arbitrage/market-making studies, CFD gold trading, CrossTEE secure AI research, HAOC RISC-V kernel page-table protection, Meteroute, and hackathon products. Codex projects additionally include an M15/H1 gold shadow-testing loop and a subscription storefront. These were reviewed but kept out of the one-page QD/QR PDFs to prioritize directly relevant and well-supported work. Their source branches/projects remain available for role-specific revisions.

## Claims deliberately withheld or softened

- Degree status and graduation years conflict across branches. The candidate confirmed current Ph.D. enrollment; no projected graduation year is printed.
- Lingjun's exact feed latency differs between branches (1–3 ms versus 10–100 ms), so no latency number is used.
- A Polymarket branch describes an unprofitable live strategy. No positive return claim is used.
- Polaris's roughly 10% monthly return, KaFang's sub-microsecond/100–500 ns figures, and VCCFly's one-billion-token monthly usage lack sufficiently consistent evidence for a broad-application resume.
- The TurboMem preprint explicitly labels its published performance results as preliminary mock-benchmark results; the resumes cite the design and preprint, not the throughput figures.
- The A-share factor and BTCUSDT projects are research infrastructure. Small smoke tests and data coverage are not presented as verified alpha or live trading performance.
- VCCFly's Arc/on-chain end-to-end payment status changed across documentation dates; the resumes describe implemented APIs and workflows, not completed real-money settlement volume.
- Candidate reports issuing a token for VCCFly, but the chain, contract address, purpose, deployment status and measured outcome have not been verified. The general QD/QR resumes omit token issuance; consider a precise technical line only for a relevant digital-asset role after confirming those facts.
