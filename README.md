# Nick Altstein

**AI Infrastructure Engineer focused on agent security · New York, NY**

I build harnesses for AI agents: fail-closed tool authorization, signed receipts, adversarial tests. **Open to Forward-Deployed Engineer (FDE) and AI Infrastructure / Agent Security roles.**

[Try the sandbox demo](https://sandbox.auditgpt.ai/?scenario=prod-drop-table&step=1) · [AuditGPT](https://auditgpt.ai) · [LinkedIn](https://www.linkedin.com/in/nickaltstein/) · [Email](mailto:nickaltstein@gmail.com)

## Try it in your browser

Open the [blocked-call demo](https://sandbox.auditgpt.ai/?scenario=prod-drop-table&step=1), inspect why the simulated database call was denied, then check its receipt. Change one byte and run the check again.

## Featured projects

<p align="center">
  <a href="https://github.com/NickAltstein/receiptd">
    <img src="assets/receiptd-banner.png" alt="Receiptd" width="600" />
  </a>
</p>

| Project | What I built |
| --- | --- |
| [Receiptd](https://github.com/NickAltstein/receiptd) | Fail-closed Claude Code `PreToolUse` hook (`pip install receiptd`) with Ed25519-signed, SHA-256 hash-chained receipts and offline `receiptd verify`. [v1.6 scored results](https://github.com/NickAltstein/receiptd/blob/main/docs/eval/v1.6-scored-results.md): 196 cases across two local models; prevented 29/32 attempts by `llama3.1:8b` (90.6%) and 20/21 by `qwen2.5:7b` (95.2%); headline unclaimed; 2 bypasses fixed in 1.3.0 ([GHSA-2vxr-x76g-36p4](https://github.com/NickAltstein/receiptd/security/advisories/GHSA-2vxr-x76g-36p4)). Cut cold-hook latency >52% (`p50 100→48 ms`) by profiling and removing an unused 62 ms import; `p95` now within the revised 75 ms budget. |
| [AuditGPT](https://github.com/NickAltstein/auditgpt) | Adversarial CLI and CI release gate (35 active ASTI v1.1 vectors; blocks 3-fault `broken-agent` at `51.4/100`, exit 1) plus a stateful PostgreSQL Reliability Lab (200 scripted trials: blocked candidate claiming `100%` while grading `40%` with 30 invariant violations and 5 duplicate transactions; cross-verified `50/50` in CI against Python `receiptd`; [live `ollama/qwen2.5:3b` run](https://github.com/NickAltstein/auditgpt/blob/main/MODEL_BENCHMARK_RESULTS.md): `40%` graded success, `45%` censored / KM `24.4%`, gate blocked, `56` receipts cross-verified by `receiptd`). |
| [Receiptd Sandbox](https://github.com/NickAltstein/receiptd-sandbox) | Browser-side simulation ([sandbox.auditgpt.ai](https://sandbox.auditgpt.ai)) of `receiptd`'s policy gate, sorted-key JSON receipts, and one-byte tamper detection (explicitly labeled simulated). |
| [INFINI](https://github.com/NickAltstein/infini) | Local-first agent loop CLI with step/token budgets, stagnation detection (stops after two consecutive rounds with no new progress), and `run.json` traces. |

## How I evaluate

- Thresholds and scoring rules are committed before a run, and results are not regraded afterwards.
- New test cases are held out and hash-pinned before the fix author can see them.
- Misses, errors, and unmet targets are published alongside the passes.

## Background

Before agent security, I built NYC building-compliance tools that turn public HPD violation and 311 complaint records into tracked obligations. Before that, I ran an Amazon import business for nine years, working directly with factories, suppliers, and a customs broker.

**Tools I use:** Python, TypeScript, React, Next.js, SQL, GitHub Actions, pytest, Playwright.
