---
title: "groundcover Launches Investigations for On-Call Engineers and AI Agents"
date: 2026-12-22 10:57:10
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "groundcover announced Investigations on 19 November(https://www.groundcover.com/news/groundcover-lau"
source_url: "https://www.infoq.com/news/2026/12/groundcover-investigations/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-21T22:12:00.000Z　|　采集：2026-12-22 10:57:10

## 正文

groundcover [announced Investigations on 19 November](https://www.groundcover.com/news/groundcover-launches-investigations-bringing-evidence-backed-root-cause-analysis-to-ai-powered), a shared workspace for on-call engineers and AI agents responding to production incidents. An investigator tests possible causes against production telemetry, and a separate moderator checks the evidence before accepting an agent's conclusion. Engineers can see what the agents have checked and redirect the investigation while it runs.

Teams can configure a monitor to start an investigation when it fires or open one manually from the groundcover interface or the alert's Slack thread. The investigator turns the initial question into a tree of hypotheses and queries logs, metrics, traces and Kubernetes data. It records the queries and attaches their results to the relevant finding, so an engineer can inspect the evidence behind a verdict.

The moderator uses a large language model (LLM) to review proposed assessments. It sends back claims that lack supporting findings and is the only agent that can close a hypothesis. Engineers can still set a status themselves or stop work on a branch. The record keeps open hypotheses visible alongside those the team has ruled out, a distinction a final incident summary can lose.

As groundcover explains in its [engineering write-up](https://www.groundcover.com/blog/introducing-groundcover-investigations), teams can run an investigation without the built-in investigator. External agents such as Claude Code and Codex can read the same record and add their own findings through groundcover's [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server. The moderator applies the same review to their proposals, and the workspace records who contributed each finding.

groundcover posts new hypotheses, assessments and the conclusion to the Slack thread tied to the alert. Replies flow back into the investigation, while the full tree and its queries stay in groundcover. "With Investigations, engineers watch each hypothesis get supported or ruled out in real time", said Omer Mayer, senior product manager at groundcover. "If the work heads the wrong way, they can step in and steer it."

The company says investigations run inside the customer's cloud under its bring-your-own-cloud (BYOC) architecture. The telemetry stays there, while model calls go to the customer's chosen provider. For automatic investigations, the agent uses the permissions and AI budget of the person who configured the trigger.

[Datadog's Bits Investigation](https://docs.datadoghq.com/bits_ai/bits_investigation/configure/) also investigates production issues. Its integrations can bring in telemetry from services such as Grafana and Splunk, and it can look up related change requests in ServiceNow. That gives teams with telemetry or change records spread across those systems another way to bring the evidence into an investigation.

groundcover says Investigations is available to all customers. Its [product page](https://www.groundcover.com/product/investigation) describes the feature as a beta that an administrator must enable. Once enabled, editors and administrators can start or contribute to investigations. The workspace records its conclusion, including the root cause, impact and timeline, but does not apply a fix or close the monitor issue.

## About the Author

#### **Mark Silvester**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/groundcover-investigations/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。