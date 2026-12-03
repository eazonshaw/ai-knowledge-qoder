---
title: "谷歌向 CNCF 捐赠 Agent Substrate 与 gVisor，为大规模 AI 智能体提供安全保障"
date: 2026-12-04 05:15:49
categories:
  - AI 新闻
  - InfoQ 中文
tags:
  - AI
  - InfoQ 中文
excerpt: "谷歌宣布(https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html)将 Agent "
source_url: "https://www.infoq.cn/article/7KBTOH5BoUymFbTDxA0a?utm_source=rss&utm_medium=article"
---
> 来源：InfoQ 中文　|　原发布：2026-12-03　|　采集：2026-12-04 05:15:49

## 正文

谷歌[宣布](https://opensource.googleblog.com/2026/11/sandboxing-untrusted-ai-agents-at-scale.html)将 [Agent Substrate](https://github.com/agent-substrate/substrate) 和 [gVisor](https://gvisor.dev/) 捐赠给[云原生计算基金会（CNCF）](https://www.cncf.io/)，将其 AI 智能体基础设施中的两个重要组件置于厂商中立的开源治理之下。此举意在解决大规模运行自主智能体时出现的两大难题：安全执行不受信任的 AI 生成代码，以及管理智能体频繁暂停和恢复所带来的大量计算开销。

本次捐赠还包含谷歌开源强化学习编排项目 [OpenRL](https://openrl.dev/)。这些项目覆盖智能体基础设施的不同层级，从隔离代码执行，到管理智能体生命周期，再到协调大规模训练工作负载。谷歌的目标是像 [Kubernetes](https://kubernetes.io/) 推动容器编排标准化那样，为智能体应用建立一个开源底座。

谷歌认为，传统 Kubernetes 工作负载与 AI 智能体有着本质不同的执行模式。

传统应用通常会启动、处理请求并持续运行。而 AI 智能体可能只调用某个工具或运行代码几秒钟，然后等待模型推理、外部 API 返回结果或人工审批。谷歌估计，智能体可能有 90% 到 95% 的时间处于空闲状态，但仍持有重要状态，包括内存、文件、代码库和活跃的会话。

如果让每个智能体都运行在专有 Pod 中，会造成资源浪费，而缩容到零又会在需要重建环境时引入延迟。另一个极端是，在大规模智能体评测中，当成千上万个短生命周期执行环境被反复创建和销毁时，Kubernetes 控制平面可能会不堪重负。

谷歌开发 Agent Substrate 正是为了解决这些痛点：它将智能体状态（Actor）与用于执行状态的计算资源（Worker）分离。

Actor 代表独立的智能体会话，持久保存状态，包括文件系统内容、内存、执行上下文。Worker 是可复用、预先预热好的执行环境，由共享的 Kubernetes 资源池提供。

当智能体需要恢复时，Substrate 会将其分配给一个可用 Worker，并恢复其之前的状态。当智能体空闲时，状态可以被保存，底层计算资源则被释放。

谷歌表示，这种方式可让智能体在 500 毫秒内恢复，而不必为每次执行都创建新的 Kubernetes Pod。它还将智能体生命周期管理与单个 Pod 对象解耦，从而减轻 Kubernetes 控制平面的压力。

第二大挑战是安全。AI 智能体经常执行生成的 shell 命令、安装软件包并与外部工具交互。把这些代码视为可信代码会带来极高的风险，尤其是在多个智能体共享基础设施时。

谷歌的 gVisor 通过用户空间应用内核提供额外的隔离边界。它不是让容器化应用直接与宿主 Linux 内核交互，而是拦截系统调用，并在自己的隔离环境中处理这些调用。

这降低了底层宿主机的暴露风险，同时又保留了容器化执行的大部分效率。

Agent Substrate 还支持 [Cloud Hypervisor 微虚拟机](https://github.com/cloud-hypervisor/cloud-hypervisor)，用于需要硬件级虚拟化的工作负载。这使平台团队能够在不改变整体智能体生命周期模型的前提下灵活选择合适的隔离边界。

本次捐赠也反映了云原生基础设施的一大转变趋势。Kubernetes 是围绕长时间运行应用和相对稳定的工作负载设计的，而智能体系统引入了更动态的执行模式：运行环境必须以更高频率被创建、挂起、恢复和隔离。

其他厂商也在通过 [Kata Containers](https://katacontainers.io/)、[Firecracker](https://firecracker-microvm.github.io/) 以及专用沙箱平台等技术应对类似问题。谷歌的贡献在于将安全执行与具备智能体感知能力的编排模型结合起来，并把相关技术放到开放生态系统中。

更深层的意义在于：AI 智能体需要的不仅仅是编排框架和工具访问权限，它们还需要属于自己的安全、有状态且可高效管理的执行基础设施。谷歌把这些项目捐赠给 CNCF，正是为这一层下一代云原生计算打下基础。

【声明：本文由 InfoQ 翻译，未经许可禁止转载。】

查看英文原文：[https://www.infoq.com/news/2026/11/google-substrate-gvisor-cncf/](https://www.infoq.com/news/2026/11/google-substrate-gvisor-cncf/)


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ 中文（https://www.infoq.cn/article/7KBTOH5BoUymFbTDxA0a?utm_source=rss&utm_medium=article）。