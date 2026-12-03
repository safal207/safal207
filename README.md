# Aleksei Safonov | FinTech QA · AI Agent Reliability

I test what happens when payments and AI-agent actions fail halfway through. My background is commercial QA in banking and brokerage: REST APIs, WebSockets, SQL, and integration and regression testing.

> A payout times out. Did the money move zero times, once, or is the outcome still unknown? What evidence makes a retry safe?

[Discuss a fixed-scope review](mailto:safal0645@gmail.com?subject=Fixed-scope%20verification%20request) · [See the evidence](#selected-proof) · [Contribute](#contribute) · [По-русски](#по-русски)

<a id="what-i-verify"></a>
<a id="paid-review"></a>

## FinTech QA & payment recovery

I help payment, wallet, and smart-contract teams test **one critical workflow**: retries after timeouts, duplicate callbacks, ledger mismatch, or escrow settlement. The deliverable is a risk map, reproducible tests, and an evidence-backed recommendation. Scope and authorization come first; broad production access is not needed.

- [**ContractGraph-QA**](https://github.com/safal207/ContractGraph-QA): state-machine tests and deterministic evidence for payments and smart contracts. [Synthetic recovery case](https://github.com/safal207/ContractGraph-QA/blob/main/docs/case-studies/AMBIGUOUS_PAYMENT_RECOVERY.md) · [Releases](https://github.com/safal207/ContractGraph-QA/releases)
- [**FinTech API QA sandbox (RU)**](https://github.com/safal207/qa-fintech-api-python-course): FastAPI and Pytest examples for balances, fees, idempotency, and negative API scenarios.

[Open the free payment-recovery self-test](https://ambiguous-payment-recovery-kit.lovable.app/?ref=github-profile&utm_source=github&utm_medium=profile&utm_campaign=ambiguous-payment-recovery) · [Inspect the sandbox evidence](https://github.com/safal207/valta-pilot-lab)

## AI agent verification

- [**T-Trace / OpenPoC**](https://github.com/safal207/T-Trace): JSONL action receipts, deterministic replay, and checks for what a trace can and cannot prove. [Pinned interoperability report](https://github.com/safal207/T-Trace/blob/main/docs/governex-action-receipts-v01-compatibility.md)
- [**ProofPath**](https://github.com/safal207/ProofPath): pre-execution checks for intent, scope, approvals, and replay. [Mock-payment walkthrough](https://github.com/safal207/ProofPath/blob/main/examples/agent-payment-guard/run_mock_rail_demo.sh)
- [**Causal Memory Layer**](https://github.com/safal207/Causal-Memory-Layer): audit the task, delegation, and human-approval chain behind an agent action. [Start here](https://github.com/safal207/Causal-Memory-Layer/blob/main/docs/START_HERE.md) · [PyPI package](https://pypi.org/project/causal-memory-layer/)

## Selected proof

- **Independent verification:** T-Trace/OpenPoC matched [18 of 18 pinned Governex `-01` checks](https://github.com/safal207/T-Trace/blob/main/docs/governex-action-receipts-v01-compatibility.md). [Governex's upstream vector repository](https://github.com/governex/agent-action-receipts-vectors) credits the independent work. The result applies to that corpus, not general conformance.
- **Merged upstream work:** [StreamPay settlement tests](https://github.com/Streampay-Org/StreamPay-Contracts/pull/161) · [TrustLayer idempotent ingestion](https://github.com/TrustLayer-Org/TrustLayer-Backend/pull/12) · [AgenTrust trace guidance](https://github.com/agentrust-io/trace-spec/pull/215).

[Engineering impact and external credits](EVIDENCE_OF_ENGINEERING_IMPACT.md) · [RESONANCE research journal](https://safal207.github.io/RESONANCE/)

<a id="ai-assisted-product-portfolio"></a>

## BitOS product demo: Roby's Coffee House

A mobile-first multilingual café storefront with recommendations, pairings, a cart, and browser regression coverage. [Browse the demo](https://safal207.github.io/robys-coffee-house-demo/) · [Inspect source and QA](https://github.com/safal207/robys-coffee-house-demo). No claim of measured conversion uplift.

## Contribute

Start with one fixture. Run it at a pinned version and share the environment, command, expected result, and observed result. A negative reproduction is useful, too. Please use synthetic data and follow the repository's reporting guidance.

[Find a first contribution](COMMUNITY_GROWTH.md) · [Full portfolio, earlier proof, and credits](PROFILE_PORTFOLIO.md)

## По-русски

Я Алексей Сафонов, QA-инженер с коммерческим опытом в банках и брокерских системах. Тестирую платежи, API и интеграции, а для ИИ-агентов проверяю, кто разрешил действие и чем подтверждён результат.

Если платёж завис, вебхук пришёл дважды или не сходится учёт, начнём с одного сценария. Результат: карта рисков, воспроизводимые тесты и решение о том, что исправить или перепроверить.

[Обсудить задачу](https://t.me/Alexfox14) · [Песочница API-тестов](https://github.com/safal207/qa-fintech-api-python-course) · [Менторство на Solvery](https://solvery.io/ru/mentor/5295)

## Contact

Open to remote QA, AI-agent reliability, and fixed-scope consulting. For a review, send a public or synthetic example, the risky transition, and your desired deadline.

[Email](mailto:safal0645@gmail.com) · [Telegram](https://t.me/Alexfox14) · [Full portfolio](PROFILE_PORTFOLIO.md)
