---
title: "Grab Redesigns Shared Merchant Data Service to Contain Cascading Failures"
date: 2026-12-29 12:04:42
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "Grab has redesigned its shared Merchant Data Service (MDS)(https://engineering.grab.com/shared-merch"
source_url: "https://www.infoq.com/news/2026/12/grab-merchant-data-resilience/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-28T14:08:00.000Z　|　采集：2026-12-29 12:04:42

## 正文

Grab has [redesigned its shared Merchant Data Service (MDS)](https://engineering.grab.com/shared-merchant-data-service) to prevent cache failures from overwhelming its database and disrupting dependent applications. The redesign introduces workload-aware admission control, isolated connection pools, circuit breakers, runtime traffic controls, and client-side caching to preserve critical reads while shedding lower-priority traffic during dependency failures.

MDS provides merchant information to multiple applications, including outlet operating status, order acceptance settings, and merchant configurations. Its cache-aside architecture relies on a database as the source of truth, with Redis serving most read requests. When Redis became unreliable, cache reads began timing out and falling back to the database. The additional database traffic increased connection pressure and errors, while retries added further load to the degraded system.

![](https://www.infoq.com/news/2026/12/grab-merchant-data-resilience/news/2026/12/grab-merchant-data-resilience/en/resources/1Screenshot%202026-12-08%20at%209.05.14%E2%80%AFPM-1796793301098.png)

*Cache timeouts, database fallback, and retries create a cascading failure loop. (Source: [Grab Blog Post](https://engineering.grab.com/shared-merchant-data-service))*

The failure exposed three weaknesses: cache errors followed the same path as cache misses, database fallback traffic lacked admission limits, and workloads competed for shared resources regardless of priority.

Grab introduced three request classes: P0 for interactive reads, P1 for routine production reads, and P2 for deferrable background workloads. Unclassified clients default to P2.

An admission controller uses a shared token budget to regulate database fallback requests, assigning costs based on query type and priority. Separate budgets protect database workloads, while P2 requests are rejected during cache dependency failures.

The service also isolates Redis connection pools and circuit breakers by request class. This prevents slower background workloads from exhausting connections or propagating their failures to interactive traffic.

![](https://www.infoq.com/news/2026/12/grab-merchant-data-resilience/news/2026/12/grab-merchant-data-resilience/en/resources/1gran-mds-1796793301098.jpeg)

*Bulkhead architecture of a shared read service (Source: [Grab Blog Post](https://engineering.grab.com/shared-merchant-data-service))*

The Grab engineering team summarized the principle behind the redesign:

> A fallback is not a safety net unless its work is bounded.

[Kang Huang](https://www.linkedin.com/in/kang-huang-445a04200/), Senior Software Engineer at Grab, and [Zhuochun Wang](https://www.linkedin.com/in/zhuochun/), Senior Engineering Manager at Grab, further highlighted the importance of workload-aware isolation:

> Isolation must follow impact, not topology.

The redesign also adds centrally managed runtime traffic controls, allowing operators to throttle specific clients, endpoints, or entire priority classes without deploying new code. On the client side, the MDS software development kit (SDK) introduces an opt-in cache for approved read paths. Applications can serve previously observed values within explicitly configured freshness windows when fresh data is temporarily unavailable.

[Zhuochun Wang](https://www.linkedin.com/in/zhuochun/) highlighted the broader reliability lesson in a [LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7531295795740860416/):

> A resilient system controls how it fails.

In controlled load tests, admission control rejected excess fallback requests before they reached the database, keeping database work within its configured budget as offered traffic increased. Grab reported lower average database CPU utilization under heavy load with the limiter enabled compared with running without it.

![](https://www.infoq.com/news/2026/12/grab-merchant-data-resilience/news/2026/12/grab-merchant-data-resilience/en/resources/1Screenshot%202026-12-08%20at%209.17.12%E2%80%AFPM-1796793533002.png)

*Database load under increasing offered traffic in a controlled test comparison(Source: [Grab Blog Post](https://engineering.grab.com/shared-merchant-data-service))*

According to the Grab Engineering team, future work includes coordinating admission decisions across service layers, introducing end-to-end retry budgets, and propagating server-validated request priorities to downstream dependencies.

## About the Author

#### **Leela Kumili**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/grab-merchant-data-resilience/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。