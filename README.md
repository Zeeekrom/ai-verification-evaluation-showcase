# T3 · AI Verification & Evaluation Tools

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Shovels for the gold rush**

## The idea

Many people are building applications with AI. I want to build the tools that check them: AI used to verify what AI made, and ways to evaluate how people use it.

- **Technical:** use specifications, tests, call records and final state to check code and agent actions. For example, after approval, was only the intended record changed?
- **Non-technical:** see whether a team is ready. Who is responsible, who reviews exceptions, and what evidence is still missing before going live?

Every finding must point to evidence; where there is none, it says `"cannot tell yet"`.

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
