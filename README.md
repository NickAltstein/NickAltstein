# Nick Altstein

**AI Infrastructure Engineer focused on agent security · New York, NY**

I build harnesses for AI agents: fail-closed tool authorization, signed receipts, adversarial tests.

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
| [Receiptd](https://github.com/NickAltstein/receiptd) | A fail-closed Claude Code `PreToolUse` hook (`pip install receiptd`). Tool calls routed through the hook produce Ed25519-signed, SHA-256 hash-chained receipts with a Merkle checkpoint every 100 receipts. `receiptd verify` checks the record offline. [v1.6 scored results](https://github.com/NickAltstein/receiptd/blob/main/docs/eval/v1.6-scored-results.md): 196 cases across two local models; the gate prevented 29 of 32 attempts by `llama3.1:8b` and 20 of 21 by `qwen2.5:7b`; the headline target is not claimed. The run found two bypasses, both fixed in 1.3.0 ([GHSA-2vxr-x76g-36p4](https://github.com/NickAltstein/receiptd/security/advisories/GHSA-2vxr-x76g-36p4)). |
| [AuditGPT](https://github.com/NickAltstein/auditgpt) | 15 multi-turn adversarial harnesses across 5 failure classes plus 20 single-turn probes. CLI, npm, MIT. |
| [INFINI](https://github.com/NickAltstein/infini) | An agent loop CLI that writes traces to `run.json` and stops after two consecutive rounds with no new progress. |

## How I evaluate

- Thresholds and scoring rules are committed before a run, and results are not regraded afterwards.
- New test cases are held out and hash-pinned before the fix author can see them.
- Misses, errors, and unmet targets are published alongside the passes.

## Background

Before agent security, I built NYC building-compliance tools that turn public HPD violation and 311 complaint records into tracked obligations. Before that, I ran an Amazon import business for nine years, working directly with factories, suppliers, and a customs broker.

**Tools I use:** Python, TypeScript, React, Next.js, SQL, GitHub Actions, pytest, Playwright.
