# T3 · AI 验证与评估工具

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**给淘金的人做铲子——做验证与评估工具**

> [!IMPORTANT]
> **受邀资料室：这个项目的完整介绍。** 有本页没放的设计说明、结构图、数据和关键代码。第一次来请先申请，获批的邮箱才收得到登录验证码。
>
> [![申请查看](https://img.shields.io/badge/%E7%94%B3%E8%AF%B7%E6%9F%A5%E7%9C%8B-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已获批准？登录 →](https://img.shields.io/badge/%E5%B7%B2%E8%8E%B7%E6%89%B9%E5%87%86%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/t3/)

## 想法

很多人在用 AI 做产品、写应用，但“做出来”和“靠得住”是两回事。T3 做验证与评估工具：

1. **技术评估与验货（面向没有技术背景的人）**：替不懂代码的业务方、创始人或采购方，评估外部开发或 AI 编程智能体做出来的产品，把专业技术检查转化成有证据支撑、看得懂的验收结论。
2. **另外两条线还在规划中**：面向技术团队的市场支持，以及对抗防护检验。

每个结论都要指得到具体证据，没有证据就明确写“还不能确定”。

## 已验证基线（P9）

在开发独立工具之前，这套独立验收流程已经在 P9 [支付对账](https://github.com/Zeeekrom/payment-reconciliation-engine/blob/main/README.zh-CN.md)上跑通过一轮真实检查：

| 检查项 | 实测结果 |
|---|---|
| 基于规格的隔离审查 | 在人工审核环节查出 2 个真实缺陷（批核结论未记录处理人、后续通知静默覆盖人工决定） |
| 修复验收与变异测试 | 由不准修改测试的隔离会话修复，变异测试得分从 `104/107` 提升到 `107/107`，两处修复均已并入 P9 主分支 |

## 主线 ① 原型：非技术验货体检工具（新增）

第一个独立工具原型（`delivery_audit`，工具源码暂保存在私有仓库）把代码与接口检查翻译成非技术买家也能直接拍板的**红黄绿灯验货单**（`ACCEPT` 可接收 / `CONDITIONAL` 有条件接收 / `REJECT` 暂缓收货）：

- **体检范围**：交付、测试、源码和接口几方面。
- **自测验证**：4 项单元测试全部通过。
- **P9 实测试跑结果**：结论为 `CONDITIONAL`（有条件接收）——独立复现跑通 `103` 条测试，没有发现假测试，接口没有泄露堆栈，同时抓出 `5` 项待完善提醒。

## 状态

主线 ① 非技术验货体检原型已跑通并产出真实 P9 示例报告；另外两条线仍在规划中，本公开仓库不存放工具源码。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

体检方法细节可约看；你要是碰到过同样的问题，也很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 13 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 AI Verification & Evaluation Tools，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
