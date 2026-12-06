# T3 · AI 验证与评估工具

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**给淘金的人做铲子**

## 想法

很多人在用 AI 做应用，我想做的是检查这些应用的工具：用 AI 验证 AI 做的东西，也评估人怎么用 AI。

- **技术这一边**：拿规格、测试、调用记录和最后的状态，核对代码和智能体的操作。比如批准之后，是不是只改了该改的那一条。
- **非技术这一边**：看一个团队准备好没有。谁负责，谁复核例外，哪些证据还不够支持上线。

每个结论都要指得到证据，没有证据就写“还不能确定”。

## 已验证基线（P9）

在开发独立工具之前，这套独立验收流程已经在 P9 [支付对账](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md)上跑通过一轮真实检查：

| 检查项 | 实测结果 |
|---|---|
| 基于规格的隔离审查 | 在人工审核环节查出 2 个真实缺陷（批核结论未记录处理人、后续通知静默覆盖人工决定） |
| 修复验收与变异测试 | 由不准修改测试的隔离会话修复，变异测试得分从 `104/107` 提升到 `107/107`，两处修复均已并入 P9 主分支 |

## 状态

P9 独立测试基线已验证；面向通用项目的验证工具与团队采用就绪度评估原型尚在设计阶段，这里没有工具代码。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是碰到过同样的问题，我很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 6 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 AI Verification & Evaluation Tools，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
