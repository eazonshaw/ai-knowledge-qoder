---
title: "AI Friendly 架构：大规模微服务的可读性实践｜AICon北京"
date: 2026-12-11 19:15:56
categories:
  - AI 新闻
  - InfoQ 中文
tags:
  - AI
  - InfoQ 中文
excerpt: "AI 正在从回答问题的辅助工具，走向能够理解目标、调用系统并完成任务的工作承担者。当 Agent 真正进入企业流程，挑战不再只是「如何把 AI 做出来」，而是哪些工作可以交给 AI、如何验收结果，以及"
source_url: "https://www.infoq.cn/article/DDXqFAMWS2BhDqhbMax7?utm_source=rss&utm_medium=article"
---
> 来源：InfoQ 中文　|　原发布：2026-12-11　|　采集：2026-12-11 19:15:56

## 正文

AI 正在从回答问题的辅助工具，走向能够理解目标、调用系统并完成任务的工作承担者。当 Agent 真正进入企业流程，挑战不再只是「如何把 AI 做出来」，而是哪些工作可以交给 AI、如何验收结果，以及怎样管理它的权限、成本与风险。

12 月 18 日-19 日，[2026 年 AICon 人工智能开发与应用大会 · 北京站](https://aicon.infoq.cn/2026/beijing/schedule)将在北京新云南皇冠假日酒店举办。本届大会以「探索 AI 应用边界」为主题，设置 13 大技术专题，全日程共计近 60 场演讲，覆盖大模型后训练、推理优化、Agent 工程、知识工程、智能体评测与安全、自进化系统、AI 软件交付、原生架构及组织变革等核心方向。来自阿里巴巴、腾讯、蚂蚁集团、快手、京东、淘天、微软、华为、火山引擎、荣耀、携程、货拉拉、商汤、网易、科大讯飞、飞猪，以及清华大学、北京大学等高校与科研机构等一线技术专家，将系统分享 AI 在真实生产环境中的系统规模、任务效果、人工介入、运行成本、失败经验与架构取舍。

李元哲已确认出席 “[AI 原生架构的演进与治理](https://aicon.infoq.cn/2026/beijing/track/2006)” 专题，并发表题为**《**[AI Friendly 架构：大规模微服务的可读性实践](https://aicon.infoq.cn/2026/beijing/presentation/7466)**》**的主题分享。

本次分享将阐述 AI Friendly 架构的标准与路径，并结合大规模微服务 &复杂系统下的实践，解析 AI 不友好架构的前世今生，以“可读性”提升做切入，介绍面向 AI Friendly 架构的一系列工作。

李元哲，阿里巴巴淘宝闪购物流架构师，硕士毕业于中国科学院大学，研究方向为人工智能应用。淘宝闪购物流架构师，热爱业务关注创新，带领团队在即时物流领域申请 30 余件专利。历任 SRE、团队负责人和架构师。应邀多次在行业大会做分享，曾获 QCon 明星讲师。

![](/ai-knowledge-qoder/_imgs/965bcdd08002ca6d.png)

他在本次会议的详细演讲内容如下：

**演讲提纲**

1.  引言
    

-   微服务 vs 智能体，重识康威定律
    
-   走出误区：Harness
    
-   走出误区：知识库
    

1.  走向 AI friendly 架构
    

-   复杂系统的 AI 之难
    
-   AI friendly 架构究竟在谈什么？
    
-   AI friendly 架构的标准与路径
    

1.  大规模微服务可读性实践
    

-   问题 &挑战：AI 不友好架构——大规模微服务的前世今生
    
-   解法 &收益：读得完（系统可读性建设）、读得到（Agentic Search）
    

1.  总结
    

-   方案回顾及其他优化策略
    
-   AI 时代别纠结，Just do it！
    

**听众收益**

-   了解到 AI 时代复杂系统面临的共性困境，架构不可读的前因后果
    
-   通过 Harness 与知识库两类常见误区的剖析，正确认识 AI Friendly 架构的标准与演进路径
    
-   面向 AI Friendly 架构，了解大规模微服务的可读性建设与 知识工程 Agentic Search 落地实践
    

**演讲亮点**

-   视角稀缺：业界都在谈怎么让 Agent 更聪明（Harness、知识工程、SKILL 等），本场反过来谈怎么让架构更可读——把康威定律的治理对象从人扩展到 Agent，是 AI 原生架构治理中被忽视的一环。
    
-   真实落地：读得完、读得到双路径来自淘宝闪购大规模微服务的一线实践，而非概念推演。叙事纵深：与 QCon 2024《服务精简归拢》一脉相承——先为人治理微服务，再为 AI 治理可读性，是同一套系统连续多年的演进样本。
    

除此之外，本次大会还策划了[Post-Training Engineering｜数据、奖励与模型能力塑造](https://aicon.infoq.cn/2026/beijing/track/1999)、[大模型推理与算力调度实践](https://aicon.infoq.cn/2026/beijing/track/1993)、[Knowledge Engineering｜让 Agent 理解企业](https://aicon.infoq.cn/2026/beijing/track/1988)、[Multi-Agent Systems](https://aicon.infoq.cn/2026/beijing/track/1987)、[智能体评测与生产可靠性探索](https://aicon.infoq.cn/2026/beijing/track/1990)、[Agent Security｜身份、权限与行动安全](https://aicon.infoq.cn/2026/beijing/track/1991)、[AgentOps｜企业 Agent 全生命周期管理](https://aicon.infoq.cn/2026/beijing/track/1992)、[Self-Evolving Agents｜从经验学习到可控进化](https://aicon.infoq.cn/2026/beijing/track/1997)、[Agentic Software Engineering｜从代码生成到软件交付](https://aicon.infoq.cn/2026/beijing/track/1989)、[Personal Agent](https://aicon.infoq.cn/2026/beijing/track/1994)、[AI 原生架构的演进与治理](https://aicon.infoq.cn/2026/beijing/track/2006)、[AI 时代的组织重构](https://aicon.infoq.cn/2026/beijing/track/2007)、[AI × Industries ｜产业智能化](https://aicon.infoq.cn/2026/beijing/track/2008)等 13 个专题论坛，届时将有来自不同行业、不同领域、不同企业的资深专家在现场带来前沿技术洞察和一线实践经验。

**福利推荐**

2026 InfoQ 技术大会 PPT 合集，阿里、字节、腾讯、华为、百度等大厂一线实践，228 份实战精华，限时领取。

![](/ai-knowledge-qoder/_imgs/371b974b5b42c0a2.jpg)


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ 中文（https://www.infoq.cn/article/DDXqFAMWS2BhDqhbMax7?utm_source=rss&utm_medium=article）。