# T3 · AI Verification & Evaluation Tools

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Checks whether code written by AI can be trusted, without letting the AI grade its own work.** Prototype; tried on one project so far.

| | |
|---|---|
| **Problem** | AI-written code often looks right and passes its own tests: when one model writes both the code and the tests, a misread requirement ends up in both. |
| **What I built** | An independent testing workflow: tests come from a spec I sign off, they are scored by mutation testing, and the session that fixes bugs is blocked from editing them. On top of it, a first tool, `delivery_audit`, turns those checks into an accept / conditional / reject report for people who don't read code. |
| **Key choice** | The expected answers come from a spec I sign off, not from the code or a vote among several AIs; tests are scored by how many planted bugs they catch, not by coverage, because coverage only shows the code ran. |
| **Results** | On a payment-reconciliation project ([P9](https://github.com/Zeeekrom/payment-reconciliation-engine)): 2 defects found, fixed and merged; the tests now catch all 107 small, behaviour-changing bugs planted to test them, up from 104; the fixing session changed 0 test files. `delivery_audit`'s first real report on P9: conditional accept, 0 blockers, 5 warnings. |
| **My part, AI's part** | AI coding agents (Claude Code, Antigravity) wrote the code. I set the spec and the rules, decided how each result is checked, and accepted or rejected every change. Here, Claude Code sub-agents played the tester roles; a separate session made the fixes while a hook (a script that can veto an action before it runs) blocked any test edit; I ruled on each finding and on the merge. |
| **What went wrong, and limits** | The fixing session added a database write lock the spec never asked for, and no test covered it. The mutation check exposed the gap, and 9 concurrency and failure tests were added. Limits: `delivery_audit` checks Python projects only, and has been tried on one project. |
| **Tools** | Python · Claude Code (sub-agents, hooks) · gstack · cosmic-ray |

> [!IMPORTANT]
> **Invite-only reading room: the full write-up of this project.** Design notes, diagrams, data and selected code that this page leaves out. First time here? Request access first: sign-in codes go only to approved emails.
>
> [![Request access](https://img.shields.io/badge/Request%20access-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already approved? Sign in →](https://img.shields.io/badge/Already%20approved%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t3/)

## The idea

Shovels for the gold rush. Plenty of people are shipping products built with AI, but building something quickly is very different from trusting it. T3 builds verification and evaluation tooling:

1. **Technical inspection & verification (built for non-technical builders and buyers):** evaluate software produced by external developers or AI coding agents on behalf of people who do not read code, and turn the checks into plain, evidence-backed sign-off verdicts.
2. **Two further tracks remain in design:** go-to-market support for technical teams, and adversarial defense checks.

Every conclusion must point to concrete evidence; where none exists, the verdict stays `"cannot tell yet"`.

## Verified baseline (P9)

Before building standalone tools, the independent testing workflow was proved on P9, the [Payment Reconciliation Engine](https://github.com/Zeeekrom/payment-reconciliation-engine):

| Check | Outcome |
|---|---|
| Specification-driven isolated review | Found 2 defects in the human-review step (missing reviewer identity and silent overwrite by a later notification) |
| Fix verification & mutation testing | Fixed in an isolated agent session forbidden from editing the tests; mutation score (planted bugs the tests catch) rose from `104/107` to `107/107`, both fixes merged into P9 `main` |

## Track 1 prototype: non-technical delivery audit (new)

The first standalone prototype (`delivery_audit`, source kept private for now) turns engineering checks into a plain-language **traffic-light sign-off report** (`ACCEPT` / `CONDITIONAL` / `REJECT`) for non-technical buyers and reviewers:

- **What it checks**: the delivery, the tests, the source code and the endpoints.
- **Self-tests**: 4 unit tests passed.
- **Live trial on P9**: rated `CONDITIONAL` — independently re-ran `103` tests, found no fake tests (tests that pass without really checking anything) and no traceback leaks from the endpoints, and surfaced `5` actionable warnings.

## Status

Track 1 non-technical delivery audit prototype is working with a verified P9 sample report; the other two tracks remain in design. Tool source code is not published in this showcase repo. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

Inspection method details are available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 16 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 AI Verification & Evaluation Tools. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
