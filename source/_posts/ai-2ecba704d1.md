---
title: "JEP 546 Lets ZGC Size Its Own Heap in JDK 28, Behind an Opt-In Flag"
date: 2026-12-08 15:21:08
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "JEP 546(https://openjdk.org/jeps/546), Adaptive Heap Sizing for ZGC, has been integrated into JDK 28"
source_url: "https://www.infoq.com/news/2026/12/jep-546-jdk-28/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-07T15:35:00.000Z　|　采集：2026-12-08 15:21:08

## 正文

[JEP 546](https://openjdk.org/jeps/546), Adaptive Heap Sizing for ZGC, has been integrated into [JDK 28](https://openjdk.org/projects/jdk/28/). Enabled with `-XX:+ZAdaptiveHeapSizing`, it adds a policy that decides how large the Z Garbage Collector's heap should be, based on the resources available, the application's needs, and the needs of neighboring applications contending for the same resources. It is off by default.

ZGC already adapts in several ways. It resizes generations, scales the number of GC threads, and adjusts tenuring thresholds as the workload changes (see Oracle's [ZGC tuning guide](https://docs.oracle.com/en/java/javase/24/gctuning/z-garbage-collector.html)). It can also return unused memory to the operating system, with an uncommit delay that defaults to 300 seconds. What it has lacked is a say in the ceiling. The maximum heap is a static choice, and sizing it is a trade-off. A heap that is too small means more frequent collections and more CPU time, and one that is too large takes memory from neighbors. The existing mitigation is `-XX:SoftMaxHeapSize`, a soft limit that ZGC strives not to exceed but may pass, up to the maximum heap size (described in the [JDK 11 guide](https://docs.oracle.com/en/java/javase/11/gctuning/z-garbage-collector.html)). Choosing both values well is hard, because live-object volume shifts while the application runs.

With adaptive sizing enabled, ZGC uses a default maximum heap size of 100% of physical memory, minus a small reserve, instead of the original 25%. It monitors GC CPU usage and adjusts the heap size to maintain a target intensity. `-XX:ZGCIntensity` sets that target. The default is 5. Lower values make ZGC collect less often, so it needs less CPU time but occupies more memory, and higher values do the opposite. According to a [summary of the JEP](https://ankurm.com/zgc-jdk-28-adaptive-heap-sizing-faster-startup/), the link between the value and actual CPU use is left unspecified so it can change in later releases.

```
java -XX:+UseZGC -XX:+ZAdaptiveHeapSizing -XX:ZGCIntensity=4 -jar app.jar
```

This opt-in, which follows the form of the JEP's own example, sets an intensity below the default of 5, so ZGC collects less often and holds more memory. [InfoQ's JEP 545 coverage](https://infoq.com/news/2026/11/jep-545-jdk-28) contrasts the no-tuning form with JDK 25, where startup tuning meant `-Xms2m -Xmx32g` and warmup tuning meant a fixed 32 GB heap with `-XX:+AlwaysPreTouch`.

The JEP requires that existing sizing options keep working, so current command lines are unaffected. Its case study runs several applications in a single container, with ZGC adjusting the heap size and trading off CPU usage so that all of them run well within the container's limits. That shows the resource-sharing behavior, but it is not evidence of production performance.

JEP 546 is the companion to [JEP 545](https://openjdk.org/jeps/545), Faster Startup and Warmup with ZGC. The 2 MB initial heap behind JEP 545's 38% startup and 90% warmup gains requires the adaptive sizing flag. Teams running ZGC in dense containers can try it on JDK 28 early-access builds and compare resident memory and GC CPU against their current settings. A larger ceiling is not a guarantee, so test memory limits before relying on it in Kubernetes.

## About the Author

#### **A N M Bazlur Rahman**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/jep-546-jdk-28/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。