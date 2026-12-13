# T3 · AI Verification & Evaluation Tools

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Shovels for the gold rush — verification and evaluation tooling**

## The idea

Plenty of people are shipping products built with AI, but building something quickly is very different from trusting it. T3 builds verification and evaluation tooling:

1. **Technical inspection & verification (built for non-technical builders and buyers):** evaluate software produced by external developers or AI coding agents on behalf of people who do not read code, and turn the checks into plain, evidence-backed sign-off verdicts.
2. **Two further tracks remain in design:** go-to-market support for technical teams, and adversarial defense checks.

Every conclusion must point to concrete evidence; where none exists, the verdict stays `"cannot tell yet"`.

## Verified baseline (P9)

Before building standalone tools, the independent testing workflow was proved on P9, the [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine):

| Check | Outcome |
|---|---|
| Specification-driven isolated review | Found 2 defects in the human-review step (missing reviewer identity and silent overwrite by a later notification) |
| Fix verification & fault injection | Fixed in an isolated agent session forbidden from editing the tests; fault-injection pass rate improved from `104/107` to `107/107`, both fixes merged into P9 `main` |

## Track 1 prototype: non-technical delivery audit (new)

The first standalone prototype (`delivery_audit`, source kept private for now) turns engineering checks into a plain-language **traffic-light sign-off report** (`ACCEPT` / `CONDITIONAL` / `REJECT`) for non-technical buyers and reviewers:

- **Five inspection dimensions**: delivery hygiene, fake-test detection, source code risk scan, independent local test execution, and optional live endpoint probing.
- **Self-tests**: 4 unit tests passed, covering synthetic failure traps and clean passing baselines.
- **Live trial on P9**: rated `CONDITIONAL` — independently re-ran `103` tests (`0` failures in `21.56s`), audited `83` test functions (`193` assertions, `0` trivial/empty/skipped tests), discovered `21` OpenAPI endpoints and probed `4` endpoints under concurrency (`GET /health` P95 `25.79 ms`, `468.9 req/s`; `3/3` malformed/404 boundary probes returned `404`/`422` without traceback leaks), while surfacing `5` actionable warnings (missing root `README` in the test copy and `4` leftover `TODO` markers).

## Status

Track 1 non-technical delivery audit prototype is working with a verified P9 sample report; the other two tracks remain in design. Tool source code is not published in this showcase repo. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

Inspection method details are available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 13 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 AI Verification & Evaluation Tools. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
