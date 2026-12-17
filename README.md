# Nick Altstein

**Building Startd — kill-gated experiments with signed, verifiable receipts. Receiptd is the engine.**

AI infrastructure engineer focused on agent security · New York, NY · **Open to Forward-Deployed Engineer (FDE) and AI Infrastructure / Agent Security roles.**

[Startd](https://startd.app) · [Free AI-Employee Audit](https://www.startd.app/audit) · [Receiptd engine](https://www.startd.app/receiptd) · [Tamper demo (`/lab`)](https://www.startd.app/lab?scenario=prod-drop-table&step=1) · [LinkedIn](https://www.linkedin.com/in/nickaltstein/) · [Email](mailto:nickaltstein@gmail.com)

## Startd is the product

[Startd](https://startd.app) turns a $300–$5,000 business bet into a graded decision record with a pre-committed kill criterion and a Continue / Kill / Extend verdict. Every verdict is an Ed25519-signed, hash-chained receipt you can verify offline.

- **Receiptd** is the open-source receipt engine inside Startd — Receiptd powers Startd's signed receipts.
- **AuditGPT** is Startd's free audit wedge at [startd.app/audit](https://www.startd.app/audit). It is retired as a standalone destination.
- **Agent Commons** lives at [startd.app/commons](https://www.startd.app/commons) and the Receiptd tamper simulation lives at [startd.app/lab](https://www.startd.app/lab).

## Featured projects

<p align="center">
  <a href="https://startd.app">
    <img src="assets/receiptd-banner.png" alt="Startd" width="600" />
  </a>
</p>

| Project | What I built |
| --- | --- |
| [Startd](https://startd.app) | The canonical product: kill-gated business experiments with dated quotes, landed-cost math, evidence-graded decision receipts, and signed verdicts at `/r/[id]`. Surfaces: [/audit](https://www.startd.app/audit), [/receiptd](https://www.startd.app/receiptd), [/lab](https://www.startd.app/lab), [/commons](https://www.startd.app/commons). |
| [Receiptd](https://github.com/NickAltstein/receiptd) | **The open-source receipt engine inside Startd.** Fail-closed Claude Code `PreToolUse` hook (`pip install receiptd`) with Ed25519-signed, SHA-256 hash-chained receipts and offline `receiptd verify` — still usable standalone. [v1.6 scored results](https://github.com/NickAltstein/receiptd/blob/main/docs/eval/v1.6-scored-results.md): 196 cases across two local models; prevented 29/32 attempts by `llama3.1:8b` (90.6%) and 20/21 by `qwen2.5:7b` (95.2%); headline unclaimed; 2 bypasses fixed in 1.3.0 ([GHSA-2vxr-x76g-36p4](https://github.com/NickAltstein/receiptd/security/advisories/GHSA-2vxr-x76g-36p4)). Cut cold-hook latency >52% (`p50 100→48 ms`); `p95` within the revised 75 ms budget. |
| [AuditGPT](https://github.com/NickAltstein/auditgpt) | **Retired into Startd** as the free audit wedge — see [startd.app/audit](https://www.startd.app/audit). The repo remains the MIT adversarial CLI and CI release gate (35 active ASTI v1.1 vectors; stateful PostgreSQL Reliability Lab; receipts cross-verified by `receiptd`). |
| [Receiptd Sandbox](https://github.com/NickAltstein/receiptd-sandbox) | Migrated into Startd Lab at [startd.app/lab](https://www.startd.app/lab): browser-side simulation of `receiptd`'s policy gate, sorted-key JSON receipts, and one-byte tamper detection (explicitly labeled simulated). |
| [INFINI](https://github.com/NickAltstein/infini) | Local-first agent loop CLI with step/token budgets, stagnation detection (stops after two consecutive rounds with no new progress), and `run.json` traces. |

## How I evaluate

- Thresholds and scoring rules are committed before a run, and results are not regraded afterwards.
- New test cases are held out and hash-pinned before the fix author can see them.
- Misses, errors, and unmet targets are published alongside the passes.

## Background

Before agent security, I built NYC building-compliance tools that turn public HPD violation and 311 complaint records into tracked obligations. Before that, I ran an Amazon import business for nine years, working directly with factories, suppliers, and a customs broker.

**Tools I use:** Python, TypeScript, React, Next.js, SQL, GitHub Actions, pytest, Playwright.
