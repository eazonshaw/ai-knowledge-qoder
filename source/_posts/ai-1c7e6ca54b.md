---
title: "当 Agent 轨迹成为核心数据：蚂蚁 Stargazer 数据引擎实践｜AICon北京"
date: 2026-12-09 14:16:43
categories:
  - AI 新闻
  - InfoQ 中文
tags:
  - AI
  - InfoQ 中文
excerpt: "AI 正在从回答问题的辅助工具，走向能够理解目标、调用系统并完成任务的工作承担者。当 Agent 真正进入企业流程，挑战不再只是「如何把 AI 做出来」，而是哪些工作可以交给 AI、如何验收结果，以及"
source_url: "https://www.infoq.cn/article/1aiAhllDfNvmrdI7eAmg?utm_source=rss&utm_medium=article"
---
> 来源：InfoQ 中文　|　原发布：2026-12-09　|　采集：2026-12-09 14:16:43

## 正文

AI 正在从回答问题的辅助工具，走向能够理解目标、调用系统并完成任务的工作承担者。当 Agent 真正进入企业流程，挑战不再只是「如何把 AI 做出来」，而是哪些工作可以交给 AI、如何验收结果，以及怎样管理它的权限、成本与风险。

12 月 18 日-19 日，[2026 年 AICon 人工智能开发与应用大会 · 北京站](https://aicon.infoq.cn/2026/beijing/schedule)将在北京新云南皇冠假日酒店举办。本届大会以「探索 AI 应用边界」为主题，设置 13 大技术专题，全日程共计近 60 场演讲，覆盖大模型后训练、推理优化、Agent 工程、知识工程、智能体评测与安全、自进化系统、AI 软件交付、原生架构及组织变革等核心方向。来自阿里巴巴、腾讯、蚂蚁集团、快手、京东、淘天、微软、华为、火山引擎、荣耀、携程、货拉拉、商汤、网易、科大讯飞、飞猪，以及清华大学、北京大学等高校与科研机构等一线技术专家，将系统分享 AI 在真实生产环境中的系统规模、任务效果、人工介入、运行成本、失败经验与架构取舍。

蚂蚁资深技术专家束家麒已确认出席 “[智能体评测与生产可靠性探索](https://aicon.infoq.cn/2026/beijing/track/1990)” 专题，并发表题为**《**[当 Agent 轨迹成为核心数据：蚂蚁 Stargazer 数据引擎实践](https://aicon.infoq.cn/2026/beijing/presentation/7455)**》**的主题分享。随着 Agent 从单轮模型调用走向多轮交互、自主任务执行与复杂协作，Agent 轨迹（Trajectory）正在成为可观测系统中的重要数据对象。长时间跨度、超大上下文、动态异构字段和复杂会话关联等特征，不仅带来了新的存储与查询挑战，也催生了会话还原、Badcase 检索、历史轨迹分析和评测数据选样等新的数据使用场景。Stargazer 是蚂蚁自研的统一可观测数据引擎，已支撑阿福、灵光等 ToC 产品及内部多类 Coding Agent 的可观测需求。

束家麒的本次分享，结合真实生产负载，介绍 Stargazer 围绕 Agent 轨迹的存储与查询架构实践：通过动态列、稀疏 Schema、列式写入和存算分离，实现高效写入与低成本长期留存；通过索引与分布式查询优化，支撑会话还原、Badcase 检索及评测选样等典型场景；并结合实时数据流与统一查询计算能力，进一步支持自动化诊断与持续评测，探索面向 Agent 观测、分析与评测的数据基础设施演进。

![](/ai-knowledge-qoder/_imgs/9be4edc78973c796.jpg)

束家麒，蚂蚁资深技术专家，蚂蚁集团可观测数据引擎 Stargazer 核心架构师，长期深耕可观测数据架构、分布式存储与计算引擎等领域，具备丰富的大规模数据系统架构设计与性能优化经验。近年来聚焦 AI Native 可观测技术与 Agent 数据基础设施建设，致力于解决大模型与智能体场景下海量观测数据的高效存储、实时分析与复杂轨迹检索等挑战，推动可观测数据能力与 Agent 智能诊断、持续评测等 AI 应用场景深度融合。

他在本次会议的详细演讲内容如下：

**演讲提纲**

1.  Agent 轨迹带来的数据架构挑战
    
    Agent 持续交互与复杂任务执行带来的可观测新型核心数据 Trajectory
    
    阿福、灵光、Coding Agent 和诊断分析场景的真实负载和查询模式
    
    会话、轮次与调用之间的关联，以及历史上下文对结果还原、问题诊断和版本评测的影响
    
2.  低成本长留存与实时数据架构
    
    存算分离、对象存储和分层缓存的低成本长留存与数据生命周期管理
    
    WAL 实时增量消费，支持在线查询和下游计算解耦
    
    基于事件时间的集群动态扩缩容与历史数据原位访问
    
3.  动态 Schema 与高效写入
    
    动态列、稀疏 Schema 与查询模式对齐
    
    标准 OTLP 协议接入、Arrow 列式传输与持久化批量写入
    
    并发与背压控制：吞吐、实时性和内存开销之间的平衡
    
4.  面向 Agent 轨迹的查询优化
    
    会话还原、工具点查和列表统计等典型场景
    
    多层缓存、索引优化、时间 TopK 提前终止、长时间范围会话索引与大字段延迟解码等
    
    全文检索支持历史轨迹搜索与复杂问题调查
    
    轨迹 Sharding、计算下推、内存预算和自适应并发的协同优化
    
    真实生产负载下的查询性能收益与资源取舍
    
5.  轨迹数据复用：从历史检索到实时分析
    
    面向 Agent 变更与质量回归，基于历史轨迹查询实现 Badcase 选样、评测数据集构建与版本对比
    
    通过 WAL 增量数据消费，支持实时轨迹分析、自动化诊断与持续评测
    
    构建统一的数据查询与实时计算能力，减少观测、诊断和评测之间的数据搬运与重复建设
    
6.  未来演进：AI Search 与混合检索
    
    自然语言驱动的轨迹搜索与行为分析，支持更灵活的问题定位
    
    向量、全文与结构化条件的混合检索，以及语义关联和异常模式发现
    

**听众收益**

-   理解 Agent Trajectory 工作负载的数据特点，以及对传统可观测存储与查询架构带来的新挑战
    
-   掌握面向长时间跨度、大字段、动态 Schema 和复杂会话关联的关键存储与查询优化思路
    
-   了解大规模轨迹数据在长期留存成本、查询性能与计算资源稳定性之间的架构取舍
    
-   借鉴生产级数据引擎支撑 Agent 在线观测、历史诊断与持续评测的工程实践
    

**演讲亮点**

-   真实 Agent 轨迹负载驱动的引擎实践：Stargazer 支撑阿福、灵光、内部 Coding Agent 及诊断分析场景，承载 PB 级轨迹数据。围绕长上下文、动态异构字段和复杂会话关联，分享低成本长期留存、动态列与轨迹查询优化的架构设计和工程取舍
    
-   从数据存储到多场景复用：线上查询单轮对话还原 P95 500ms，历史上下文会话还原 P95 小于 1s。结合 Badcase 检索、变更评测选样和实时轨迹消费，介绍同一份轨迹如何支撑观测、分析与持续诊断评测，以及 AI 搜索和混合检索的后续演进方向
    

除此之外，本次大会还策划了[Post-Training Engineering｜数据、奖励与模型能力塑造](https://aicon.infoq.cn/2026/beijing/track/1999)、[大模型推理与算力调度实践](https://aicon.infoq.cn/2026/beijing/track/1993)、[Knowledge Engineering｜让 Agent 理解企业](https://aicon.infoq.cn/2026/beijing/track/1988)、[Multi-Agent Systems](https://aicon.infoq.cn/2026/beijing/track/1987)、[智能体评测与生产可靠性探索](https://aicon.infoq.cn/2026/beijing/track/1990)、[Agent Security｜身份、权限与行动安全](https://aicon.infoq.cn/2026/beijing/track/1991)、[AgentOps｜企业 Agent 全生命周期管理](https://aicon.infoq.cn/2026/beijing/track/1992)、[Self-Evolving Agents｜从经验学习到可控进化](https://aicon.infoq.cn/2026/beijing/track/1997)、[Agentic Software Engineering｜从代码生成到软件交付](https://aicon.infoq.cn/2026/beijing/track/1989)、[Personal Agent](https://aicon.infoq.cn/2026/beijing/track/1994)、[AI 原生架构的演进与治理](https://aicon.infoq.cn/2026/beijing/track/2006)、[AI 时代的组织重构](https://aicon.infoq.cn/2026/beijing/track/2007)、[AI × Industries ｜产业智能化](https://aicon.infoq.cn/2026/beijing/track/2008)等 13 个专题论坛，届时将有来自不同行业、不同领域、不同企业的资深专家在现场带来前沿技术洞察和一线实践经验。

大会即将开幕，查看更多详情可扫码或联系票务经理 13269078023 进行咨询。

![](/ai-knowledge-qoder/_imgs/aedbd83f4c4e3bf2.jpg)


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ 中文（https://www.infoq.cn/article/1aiAhllDfNvmrdI7eAmg?utm_source=rss&utm_medium=article）。