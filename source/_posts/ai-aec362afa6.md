---
title: "亚马逊云科技推出 Assurance 服务，可跨账户与 AI 智能体自动生成审计证据"
date: 2026-12-29 12:04:42
categories:
  - AI 新闻
  - InfoQ 中文
tags:
  - AI
  - InfoQ 中文
excerpt: "亚马逊云科技在 re:Invent 大会上宣布 AWS Assurance(https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assuran"
source_url: "https://www.infoq.cn/article/AcjeeGFf7UrwpTMXjd8p?utm_source=rss&utm_medium=article"
---
> 来源：InfoQ 中文　|　原发布：2026-12-28　|　采集：2026-12-29 12:04:42

## 正文

亚马逊云科技在 re:Invent 大会上宣布 [AWS Assurance](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/) 正式可用，这是一项合规服务，用 AI 来让审计证据保持持续更新，而不是在每次审计前数周才集中收集证据。

该服务可跨账户和区域监控资源，并将扫描结果映射到 15 个以上的合规框架控制项，包括 SOC 2、PCI DSS、NIST 800-53 和 FedRAMP。团队可以通过 IAM Identity Center 以 Web 应用方式打开 Assurance；由于它接入了 AWS Organizations，既可以覆盖整个组织，也可以只覆盖选定的组织单元。[AWS 安全博客](https://aws.amazon.com/blogs/security/announcing-the-general-availability-of-aws-assurance/) 将 CloudTrail、AWS Config、IAM 和 Organizations 列为技术控制项的证据来源，覆盖 600 多种资源类型。

![](/ai-knowledge-qoder/_imgs/73965e854dc9aaae.png)

AWS Assurance 在 2026 年 re:Invent 主题演讲中发布（来源：[Masaya Arai](https://x.com/msy78/status/2127831870734024741)）

同一条证据可用于所有适配的框架。策略、流程和其他非技术性控制项依赖团队一次性上传的文档，Assurance 会将其附加到匹配的控制项上。当某项检查失败时，检测结果会附带优先级、涉及的资源、账户和区域，以及用于修复的 CLI 命令。服务支持自定义框架，不适用的控制项也可以被标记为“不适用”。

AI 智能体也被视为审计范围内的资源。Assurance 会针对相同的框架扫描基于 Amazon Bedrock AgentCore 构建的智能体，AWS 还通过 MCP 服务器开放该服务，助手和智能体可用其查询合规状态、运行评估并处理修复任务。[官方文档](https://docs.aws.amazon.com/assurance/latest/userguide/mcp-server.html)中展示了如何通过 AWS 的 MCP 智能体配置该服务器：

```
{
```

复制代码

AWS 还发布了面向该服务的[智能体技能](https://docs.aws.amazon.com/assurance/latest/userguide/mcp-skill.html)。它要求智能体把用于上传证据的完整命令 `aws assurance put-evidence` 交给用户，并等待确认，同时还明确说明，智能体“绝不能仅凭用户一句话就关闭任务”。

AWS Assurance 的推出距 AWS 将 [Audit Manager](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html) 转入维护模式已过去数月——后者于 2026 年 4 月 30 日停止接受新账户，AWS 当时表示不会再增加新功能、新框架或新框架版本，并引导客户使用 AWS Config 中的合规包。AWS 并未将 Assurance 定位为替代品，但 Masaya Arai 在 [X](https://x.com/msy78/status/2127831870734024741) 上指出了二者的关联，他写道（日文译文）：

> AWS Assurance 声称是 AI 驱动的合规服务，实际上看起来就是 AWS Audit Manager 的继任者。不过 Audit Manager 主要用于生成报告的静态审计，而 Assurance 更进一步，支持持续审计并给出整改建议。

Forseti Intelligent Compliance 首席顾问兼董事总经理 Matthew Donkin 在一篇 [LinkedIn 帖子](https://lnkd.in/p/eaFpAF2p)中对“证据”与“评估”做了区分：

> 它是一个强大的证据引擎，但不是评估工具。

他指出，该服务的 AI 评估器会按控制项对就绪度打分，包括对上传的策略文档进行评判；自定义框架可以用自然语言编写，或以 PDF、DOCX、XLSX、CSV 或 JSON 文件上传。Donkin 引用 AWS 的文档指出，Assurance “不会自行评估你的合规性”，也“不能保证你满足任意框架的合规要求”。他还补充说，尽管该服务提供了 FedRAMP Moderate 和 High 的管理框架，但目前尚未在 AWS GovCloud 上线。

计费采用了自有计量单位——Assurance Processing Unit（APU）。[定价页面](https://aws.amazon.com/assurance/pricing/)写明，1 个 APU 覆盖“一项控制项针对 100 个资源的一次评估”，价格为 0.10 美元；这意味着月度总费用会随着控制项数量、运行频率和范围内资源数量而增长。证据存储另收每 GB 0.05 美元。在 AWS 的示例中，5 个框架、1000 个控制项每天针对 200 个资源进行检查，合计 61000 个 APU，约每月 6100 美元——不过实际账单可能更低，因为并非每个控制项都适用每项资源。60 天免费试用涵盖了全部功能。

AWS Assurance 现已在美国东部（弗吉尼亚北部）、美国西部（俄勒冈）、亚太（悉尼、东京）、欧洲（爱尔兰）上线。[用户指南](https://docs.aws.amazon.com/assurance/latest/userguide/getting-started.html)包含了初始设置、首次评估和 MCP 集成相关内容。

【声明：本文由 InfoQ 翻译，未经许可禁止转载。】

查看英文原文：[https://www.infoq.com/news/2026/12/aws-assurance-ga/](https://www.infoq.com/news/2026/12/aws-assurance-ga/)


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ 中文（https://www.infoq.cn/article/AcjeeGFf7UrwpTMXjd8p?utm_source=rss&utm_medium=article）。