---
title: "Cisco and OpenAI Launch Shirudo for Runtime Vulnerability Protection"
date: 2026-12-18 09:05:21
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "Cisco and OpenAI have launched Shirudo(https://isovalent.com/blog/post/cisco-openai-shirudo/), an op"
source_url: "https://www.infoq.com/news/2026/12/cisco-openai-shirudo/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-17T09:00:00.000Z　|　采集：2026-12-18 09:05:21

## 正文

Cisco and OpenAI have launched [Shirudo](https://isovalent.com/blog/post/cisco-openai-shirudo/), an open source security platform that provides runtime protections for Linux systems. The project aims to fill in the gap between AI-driven attacks and the time it takes to roll out patches in production. Shirudo delivers small signed protections called Shields that block or detect the behaviour a vulnerability needs on a live system, and hold until a formal patch is applied.

In the announcement, Thomas Graf and Liz Rice explain that AI models have become good at finding and exploiting vulnerabilities, and a critical fix in widely used software can still take days, weeks or months to reach most systems. The mean time to exploitation has become negative, they write, with a growing number of vulnerabilities exploited by malicious actors before public disclosure.

> Attacks driven by AI unfold in seconds, so defenses have to respond just as fast, without waiting for a person to notice and react.  
> [Thomas Graf and Liz Rice](https://isovalent.com/blog/post/cisco-openai-shirudo/)

![Shirudo design](https://www.infoq.com/news/2026/12/cisco-openai-shirudo/news/2026/12/cisco-openai-shirudo/en/resources/1cec44caeb0d3dc575321a71da759b4b845739e09-4480x2524-1797121754831.avif)

Shirudo has its roots in [Tetragon](https://www.infoq.com/news/2023/11/kubernetes-ebpf-tetragon/), the eBPF based security platform that Isovalent developed and open sourced in 2022. The new project is a rewrite designed for agents. Rather than exposing agents to policy languages designed for humans, Shirudo lets agents work in their natural language: code. Agents can generate eBPF programs or Java bytecode modifications that load into running systems without a restart.

The platform uses a CLI to build and deliver signed .bee packages via an OCI registry. Target hosts pull these packages and validate signatures using TPM 2.0 hardware. The control plane is an eBPF program loaded at boot. Shields can use eBPF for kernel level protections or signed Java agents for application level vulnerabilities.

Early evidence comes from Second Security, a security research firm that published a [blog post on November 24 2026](https://second.security/shirudo/) describing how it integrated its AI lab with Shirudo to build Shields for new CVEs autonomously. Within hours of publication, it had created working Shields for CVE-2026-82303 in Elasticsearch and CVE-2026-135736 in FFmpeg. The Elasticsearch Shield addresses a pre-authentication buffer over-read in the node to node transport, rated CVSSv3.1 7.5 High. A crafted LZ4 compressed frame can make the decompressor read past its allocated buffer into adjacent memory in a shared Netty buffer, potentially leaking sensitive data such as session keys. Second Security's Shield is a signed Java agent that retransforms the decodeBlock method, bounding the source data to the declared compressed length before decompression. Legitimate frames pass through unchanged.

The FFmpeg Shield targets a heap out of bounds read and write in the deband video filter, rated CVSSv4 9.2 Critical. The filter can change options at runtime through network commands, and enabling coupling on subsampled video formats such as yuv420p causes reads and writes past the end of the smaller colour buffers. Second Security's Shield is a uprobe that sits on avfilter\_process\_command and raises an alert before a dangerous frame is processed.

> We built working Shields for CVE-2026-82303 and CVE-2026-135736, both published less than 24 hours ago, within hours from their publication.  
> [Second Security](https://second.security/shirudo/)

Not all reactions have been positive. Security researcher Netanel Rubin [wrote on LinkedIn](https://www.linkedin.com/posts/netanelrubin_yesterday-i-had-the-unfortunate-experience-share-7531265116814905345-ciTT/) that the system does not work as marketed. He argues that Shirudo is essentially a virtual patching solution that requires operators to analyse every new CVE and write custom kernel level BPF programs. While OpenAI has provided a skill for agents, Rubin says that Codex refuses to use it because of its own cyber guardrails.

He also highlights the operational complexity. Rubin notes that deployment requires a custom kernel with out of tree patches, a measured UKI with initrd integration, dm-verity images, post quantum signing keys and an OCI registry. Tools such as kpatch, livepatch, Ksplice and KernelCare, he concludes, are far easier for kernel vulnerability fixes without a reboot.

Runtime security is becoming more widely adopted across the industry. The parent Tetragon project, [covered on InfoQ when it reached 1.0 in November 2023](https://www.infoq.com/news/2023/11/kubernetes-ebpf-tetragon/), uses eBPF to provide security observability and runtime enforcement for Kubernetes. AWS has also added eBPF based runtime monitoring to GuardDuty for EKS, as [reported on InfoQ in June 2025](https://www.infoq.com/news/2025/06/guardduty-eks/). The CNCF graduated Falco project, [covered in March 2024](https://www.infoq.com/news/2024/03/cncf-falco-kubernetes-graduation/), also uses kernel level instrumentation for container security.

[Second Security](https://second.security/shirudo/) are also somewhat guarded about the potential of Shirudo; pointing out that Shirudo is pre-release and that a production host needs a kernel built with its signed loader patches and TPM 2.0 support, so adopting it means changing the kernel a fleet runs. Once a host runs that kernel, each new Shield loads without a restart.

The project is open source under the Apache 2.0 licence and available on [GitHub](https://github.com/shirudo-dev/shirudo). Cisco and OpenAI have invited other teams to collaborate on the project, with the stated goal of building self defending infrastructure for the AI era.

## About the Author

#### **Matt Saunders**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/cisco-openai-shirudo/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。