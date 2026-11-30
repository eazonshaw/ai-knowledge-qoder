---
title: "从可信身份到可控访问：AI Agent 访问企业资源的身份、权限与审计实践｜AICon北京"
date: 2026-11-30 11:01:45
categories:
  - AI 新闻
  - InfoQ 中文
tags:
  - AI
  - InfoQ 中文
excerpt: "AI 正在从回答问题的辅助工具，走向能够理解目标、调用系统并完成任务的工作承担者。当 Agent 真正进入企业流程，挑战不再只是「如何把 AI 做出来」，而是哪些工作可以交给 AI、如何验收结果，以及"
source_url: "https://www.infoq.cn/article/YUzfNZZD8CZQqfJAGBl6?utm_source=rss&utm_medium=article"
---
> 来源：InfoQ 中文　|　原发布：2026-11-30　|　采集：2026-11-30 11:01:45

## 正文

AI 正在从回答问题的辅助工具，走向能够理解目标、调用系统并完成任务的工作承担者。当 Agent 真正进入企业流程，挑战不再只是「如何把 AI 做出来」，而是哪些工作可以交给 AI、如何验收结果，以及怎样管理它的权限、成本与风险。

12 月 18 日-19 日，[2026 年 AICon 人工智能开发与应用大会 · 北京站](https://aicon.infoq.cn/2026/beijing/schedule)将在北京新云南皇冠假日酒店举办。本届大会以「探索 AI 应用边界」为主题，设置 13 大技术专题，全日程共计近 60 场演讲，覆盖大模型后训练、推理优化、Agent 工程、知识工程、智能体评测与安全、自进化系统、AI 软件交付、原生架构及组织变革等核心方向。来自阿里巴巴、腾讯、蚂蚁集团、快手、京东、淘天、微软、华为、火山引擎、荣耀、携程、货拉拉、商汤、网易、科大讯飞、飞猪，以及清华大学、北京大学等高校与科研机构等一线技术专家，将系统分享 AI 在真实生产环境中的系统规模、任务效果、人工介入、运行成本、失败经验与架构取舍。

快手信息安全中心 身份安全平台负责人孙大川已确认出席 “[Agent Security｜身份、权限与行动安全](https://aicon.infoq.cn/2026/beijing/track/1991)” 专题，并发表题为**《**[从可信身份到可控访问：AI Agent 访问企业资源的身份、权限与审计实践](https://aicon.infoq.cn/2026/beijing/presentation/7440)**》**的主题分享。Agent 已从内容生成工具演变为能够调用工具、访问内外部资源的执行主体，传统的"用户—资源"模型随之升级为"用户—Agent—资源"的代理访问模型。直接复用传统身份与权限方案，难以清晰回答三个问题：Agent 代表谁、能访问什么、操作如何追溯。

孙大川本次议题，聚焦 Agent 身份基建如何解决身份可信传递、权限管理与行为审计，结合快手从 0 到 1 的建设实践，讲清关键方案的设计取舍与落地代价

![](/ai-knowledge-qoder/_imgs/1a06532ea6765b88.jpg)

孙大川，快手信息安全中心 身份安全平台负责人，主要负责快手办公网身份安全基础服务建设。曾主导快手办公网零信任体系、服务器认证改造、内部系统统一身份凭证等身份安全基础设施建设与升级项目。

他在本次会议的详细演讲内容如下：

**演讲提纲**

1.  Agent 访问企业资源带来的新挑战
    

-   AI Agent 对于 4A 带来了哪些新的挑战？
    

1.  身份：Agent 代表谁
    

-   Agent 该以什么样的身份访问内部资源？
    
-   OBO 身份方案
    
-   委托代理身份（OBO token）的设计与落地
    
-   身份如何可信传递
    
-   从业务显式携带身份到出向代理自动注入身份的方案演进
    

1.  权限：Agent 能访问什么
    

-   如何管理 Agent 访问内部资源的权限？
    
-   委托者权限 + Agent 权限 + 任务权限
    
-   如何防止 Agent 访问非预期的资源？
    
-   出向流量代理
    
-   长期规划：结合风险的动态权限判断
    

1.  审计：Agent 实际做了什么
    

-   Agent 的访问行为如何记录审计？
    

**听众收益**

-   了解 AI Agent 场景为企业 4A 建设带来的新变化与新挑战
    
-   获得一套 AI Agent 身份基建的落地实践参考，了解如何可信地识别和传递身份、合理管理权限，以及提供访问行为的能力
    

**演讲亮点**

-   深入分享企业级 AI Agent 身份基建从 0 到 1 的建设实践，围绕身份可信传递、权限约束和访问行为审计，介绍关键方案设计与思考
    

除此之外，本次大会还策划了[Post-Training Engineering｜数据、奖励与模型能力塑造](https://aicon.infoq.cn/2026/beijing/track/1999)、[大模型推理与算力调度实践](https://aicon.infoq.cn/2026/beijing/track/1993)、[Knowledge Engineering｜让 Agent 理解企业](https://aicon.infoq.cn/2026/beijing/track/1988)、[Multi-Agent Systems](https://aicon.infoq.cn/2026/beijing/track/1987)、[智能体评测与生产可靠性探索](https://aicon.infoq.cn/2026/beijing/track/1990)、[Agent Security｜身份、权限与行动安全](https://aicon.infoq.cn/2026/beijing/track/1991)、[AgentOps｜企业 Agent 全生命周期管理](https://aicon.infoq.cn/2026/beijing/track/1992)、[Self-Evolving Agents｜从经验学习到可控进化](https://aicon.infoq.cn/2026/beijing/track/1997)、[Agentic Software Engineering｜从代码生成到软件交付](https://aicon.infoq.cn/2026/beijing/track/1989)、[Personal Agent](https://aicon.infoq.cn/2026/beijing/track/1994)、[AI 原生架构的演进与治理](https://aicon.infoq.cn/2026/beijing/track/2006)、[AI 时代的组织重构](https://aicon.infoq.cn/2026/beijing/track/2007)、[AI × Industries ｜产业智能化](https://aicon.infoq.cn/2026/beijing/track/2008)等 13 个专题论坛，届时将有来自不同行业、不同领域、不同企业的资深专家在现场带来前沿技术洞察和一线实践经验。

9 折优惠限时开启，现在报名立减 580，查看更多详情可扫码或联系票务经理 13269078023 进行咨询。

![](/ai-knowledge-qoder/_imgs/e7b5df9b391e4d8d.jpg)


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ 中文（https://www.infoq.cn/article/YUzfNZZD8CZQqfJAGBl6?utm_source=rss&utm_medium=article）。