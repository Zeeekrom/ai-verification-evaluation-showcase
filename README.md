# T3 · AI Verification & Evaluation Tools

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Shovels for the gold rush — acting as auditor and detective across technical inspection, go-to-market support and anti-extraction defenses**

## The idea

Plenty of people are shipping products built with AI, but building something quickly is very different from trusting it, taking it to market and defending it against extraction. Keeping its core identity as verification and evaluation tooling, T3 focuses on three auditor-and-detective tracks:

1. **Technical inspection & verification (built for non-technical builders and buyers):** evaluate software produced by external developers or AI coding agents on behalf of people who do not read code — checking real functional completeness, performance behaviour, edge-case stability and regression boundaries, and turning deep checks into plain, evidence-backed sign-off verdicts.
2. **Go-to-market & analytics evaluation (built for technical teams):** help engineers and technical founders who can ship code but lack commercial tooling by providing AI-assisted evaluation and workflows for **market research, data analytics and marketing/launch messaging**.
3. **Adversarial auditing & defense checks (anti-reverse-engineering, anti-distillation & anti-scraping):** test public apps, APIs, prompts and published assets like a detective to verify resistance against reverse engineering, model/prompt distillation and automated scraping.

Every conclusion must point to concrete evidence; where none exists, the verdict stays `"cannot tell yet"`.

## Verified baseline (P9)

Before building standalone tools, the independent testing workflow was proved on P9, the [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine):

| Check | Outcome |
|---|---|
| Specification-driven isolated review | Found 2 defects in the human-review step (missing reviewer identity and silent overwrite by a later notification) |
| Fix verification & fault injection | Fixed in an isolated agent session forbidden from editing the tests; fault-injection pass rate improved from `104/107` to `107/107`, both fixes merged into P9 `main` |

## Status

Independent testing process verified on P9; standalone verification and team-readiness evaluation tools are in the design stage, and no tool code is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 AI Verification & Evaluation Tools. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
