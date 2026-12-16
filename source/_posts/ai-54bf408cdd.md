---
title: "亚马逊推出 Ergo：一款 1.1 万亿参数开放权重智能体模型"
date: 2026-12-16 17:39:44
categories:
  - AI 新闻
  - InfoQ 中文
tags:
  - AI
  - InfoQ 中文
excerpt: "亚马逊(https://www.aboutamazon.com/)近期发布了开放权重的智能体推理模型 Ergo(http://www.aboutamazon.com/amazon-ergo)。Ergo"
source_url: "https://www.infoq.cn/article/1tifluuQ7KWJxlm9WEqs?utm_source=rss&utm_medium=article"
---
> 来源：InfoQ 中文　|　原发布：2026-12-16　|　采集：2026-12-16 17:39:44

## 正文

[亚马逊](https://www.aboutamazon.com/)近期发布了开放权重的智能体推理模型 [Ergo](http://www.aboutamazon.com/amazon-ergo)。Ergo 是一个 1.1T 参数的混合专家（MoE）模型，在七项编码基准上优于其他美国开放权重模型，并在其中四项基准上超过了所有开放权重模型。

亚马逊在 [re:Invent 大会](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates)上公布了该模型。这款模型与亚马逊自研推理硬件 [Trainium3](https://aws.amazon.com/ai/machine-learning/trainium/) 协同设计，部署在该硬件平台时相较其他模型获得性能提升。亚马逊称 Ergo “比 [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) 快 50%，成本还低约 10%”。官方表示，该模型基础设施是在 AWS 上“从零开始、历时 11 个月”搭建完成的。亚马逊的[缩放定律研究](https://www.amazon.science/publications/scaling-laws-for-predicting-downstream-performance-in-llms)通过外推更小模型的性能“几乎精确地”预测了 Ergo 的表现。模型权重采用了[定制许可](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)，允许用户免费“运行、微调、修改和二次分发”模型。

![](/ai-knowledge-qoder/_imgs/853acffa918edb76.png)

亚马逊 Ergo 基准测试结果。图片来源：[Ergo Model Card](https://huggingface.co/Amazon-FMR/Ergo#evaluations)

亚马逊在多个公共基准及内部基准上[对 Ergo 进行了测试](https://huggingface.co/Amazon-FMR/Ergo#evaluations)，还使用了一组“来自亚马逊各业务线”且未包含在训练数据的真实业务任务评测集。Ergo 在这些真实评估集上的表现优于所有开放权重模型，并在公共编码基准上“具有竞争力”，在公共基准 [FrontierSWE v2](https://www.frontierswe.com/blog/v2) 上取得开放权重模型的第一名。

Bedrock 平台支持 Ergo 推理。目前该模型仅可通过[美国区域以及全球跨区域推理调用](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html#model-card-amazon-ergo-1-0-regional-availability)，不支持区域内推理。Bedrock 中的模型推理运行在 AWS Trainium3 硬件上，亚马逊声称 Ergo 的速度“是同类模型的两倍多”，成本仅为“零头”。Bedrock 中还有一个有限预览的 “Turbo 模式”，使用 Trainium3SR 硬件，可将模型速度提升“近 5 倍”。

Ergo 的 MoE 架构意味着其 1.1T 参数中每个 token 只使用 55B 参数。它的上下文窗口为 1M token，最大输出为 128k token。

Hacker News 用户[发表了几点看法](https://news.ycombinator.com/item?id=50718402)。有人批评该许可证，称其并非真正的开放权重，因为它“不允许通过修改模型权重来绕过拒绝机制”。还有人评论该模型架构很简单，称其“很朴实……像一辆丰田卡罗拉！”另一位网友回应称：

> 简单的架构更容易被新芯片适配，所需内核更少、更简单。如果你的目标之一是证明自研芯片 Trainium 的可行性和竞争力，这种设计就很合适。

亚马逊前 CEO Jeff Bezos 在[关于此次发布的 X 帖子](https://x.com/JeffBezos/status/2127828102856470601)中间接提到了这一点，他说：

> Trainium4 按计划将达到 Trainium3 的 10 倍算力、5 倍内存带宽和 2 倍内存容量。人们有点低估了我们的芯片业务。我想他们会大吃一惊。

AI 研究员 Sebastian Raschka [回复了 Bezos](https://x.com/rasbt/status/2128214967493009753)：

> 很棒的发布。顺带一问，官方推荐用什么评测框架才能获得最佳效果？

Ergo 可[在自有许可证下](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)使用。模型权重可从 [Huggingface 下载](https://huggingface.co/Amazon-FMR/Ergo)。它可用于[一系列编码工具](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html)，包括 Claude Code、Codex CLI、Kiro 和 OpenCode。该模型也可以通过 [OpenRouter](https://openrouter.ai/amazon/ergo-1.0) 调用。AWS 的 GitHub 代码仓库中包含[代码示例和一个编码智能体技能](https://github.com/aws-samples/amazon-ai-samples/tree/main/Ergo)，演示如何使用 Ergo。

【声明：本文由 InfoQ 翻译，未经许可禁止转载。】

查看英文原文：[https://www.infoq.com/news/2026/12/amazon-ergo/](https://www.infoq.com/news/2026/12/amazon-ergo/)


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ 中文（https://www.infoq.cn/article/1tifluuQ7KWJxlm9WEqs?utm_source=rss&utm_medium=article）。