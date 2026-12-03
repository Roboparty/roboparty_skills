---
name: rp1-qa
description: Answer frequently asked questions about RP1 (open-source and PRO beta editions) from the official RP1 QA. Triggers: RP1常见QA,RP1常见问题,RP1 QA,RP1 FAQ,RP1开源版,RP1 PRO,RP1选型,RP1内测版,RP1质保,RP1参数.
version: 0.1.0
metadata:
  author: RoboParty
  tags:
    - roboparty
    - rp1
  data-classification: public
---

# RP1 常见 QA

> 权威来源（先读原文，再动手）：[RP1 常见 QA](https://roboparty.feishu.cn/wiki/TYKMwX2yOip3tdk02MJcg0XInoe)

## When to use

当用户的问题涉及「RP1常见QA,RP1常见问题,RP1 QA,RP1 FAQ,RP1开源版,RP1 PRO,RP1选型,RP1内测版,RP1质保,RP1参数」（覆盖功能边界、开源版/PRO 选型、硬件维修与电池、安全、接口加装、开发开源、质量质保与采购）时使用本技能；若未指明机型，先确认是 RP1 还是 Roboto Origin。

## Instructions

1. 优先检索《RP1 常见 QA》，用官方口径回答。
2. 参数适用于当前 **RP1 内测版**；若白皮书与参数表不一致，明确以随报价提供的《RP1 内测版参数表》和合同为准。
3. QA 未覆盖或涉及报价交期、定制需求、质保条款、论文/算力评估的问题，引导咨询客服登记或由工程师评估确认，不作口头承诺。
4. 答案附官方文档链接。

## 使用约定

- 涉及版本号、型号、镜像名、针脚、包名、API、参数时，先用 roboparty-docs MCP 的 `docs_search_docs` / `docs_get_page` 核对官方原文，**不要凭记忆编造**。
- 用原文内容回答，并附上上方权威来源链接。
- 每个问题一般打开 1–2 篇文档，遇到参数冲突时可加查对应参数说明。

## Safety

- 接电、上电、总线、固件类操作：先确认急停/断电，核对电压与接口；调试新策略务必吊挂或支撑。
- 主电池为定制件，不可第三方替代或自行拆修；拆改与质保边界以官方文档和合同为准。
- 只读排查优先；任何可能改变设备状态的动作，执行前说明影响。
