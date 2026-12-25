---
title: "OpenFrogNano-4B is a Tiny Coding Agents Built Using Loop RL that Outperforms its Qwen3.5-4 Foundatio"
date: 2026-12-25 09:59:40
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "OpenFrogNano-4B(https://huggingface.co/Tiiny/OpenFrogNano-4B) is an open-source, 4-billion-parameter"
source_url: "https://www.infoq.com/news/2026/12/openfrognano-4b-coding-agent/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-24T21:00:00.000Z　|　采集：2026-12-25 09:59:40

## 正文

[OpenFrogNano-4B](https://huggingface.co/Tiiny/OpenFrogNano-4B) is an open-source, 4-billion-parameter coding agent based on Qwen3.5-4. It reproduces and extends [Microsoft's FrogNano-4B](https://github.com/microsoft/FrogNano) research by releasing the complete training pipeline, synthetic task datasets, and evaluation harness.

[Recently released by Tiiny](https://arxiv.org/pdf/2612.14924), OpenFrogNano-4B demonstrates how smaller AI models can become more capable coding agents through reinforcement learning (Loop RL). Tiiny reports a performance improvement from 40.73% for the base Qwen3.5-4 to 61.33% avg@3 on SWE-bench Verified. It also achieves 51.61% avg@3 on SWE-bench Pro V2.

This performance is comparable to Microsoft FrogNano-4B's, but Microsoft only provided model weights with FrogNano-4B's release, which makes it difficult to reproduce and extend that model. Tiiny open-sourced instead the sequential checkpoints, the 794-task dataset used for Loop RL, and the codebase (`OpenFrogNano-RL`, `TaskPilot`, and `Hermes`) under an Apache-2.0 license.

> Rather than treating synthetic data as a fixed input to training, our approach couples task synthesis, online difficulty calibration, and RL optimization across successive rounds. The central idea is to use the evolving policy both as the RL learner and as a live signal for authoring and selecting the next round’s training tasks.

[OpenFrogNano-4B was evaluated on YouTube's Bench Tested AI channel](https://www.youtube.com/watch?app=desktop&v=X2FLL-S7-v4), achieving a score of 23/25, outperforming Microsoft's Phi-4 Mini, which scored 19/25. The video uses a [Q4\_K\_M GGUF build provided by community contributor bartowski](https://huggingface.co/bartowski/Tiiny_OpenFrogNano-4B-GGUF) on a CPU-only cloud VM with 16 GB of RAM. Bartowski also provides several other quantizations, including bf16, Q8\_0, and Q6\_K. One important takeaway from the video is to disable thinking mode by setting `enable_thinking` to `false`.

The full OpenFrogNano-4B stack consists os three components: [TaskPilot](https://github.com/Tiiny-AI/OpenFrogNano-TaskPilot), used for repository-level task synthesis and calibration; an adapted MOLT-RL framework ,[OpenFrogNano-RL](https://github.com/Tiiny-AI/OpenFrogNano-RL), used for asynchronous reinforcement learning training; and an [execution runtime adapted from the Hermes Agent](https://github.com/Tiiny-AI/OpenFrogNano-Hermes) for running multi-turn episodes in containers.

Running coding tasks with a 4B model presents particular challenges, prompting discussions among practitioners on Reddit's `r/LocalLLaMA` about suitable agent harnesses.

[Comfortable\_Club4358 recommends a minimal harness such as Pi](https://www.reddit.com/r/LocalLLaMA/s/TM7UCmBpw2) arguing that reducing the initial prompt overhead is particularly beneficial for smaller models with a reduced context window.

User [Lonely\_Drewbear offered a different perspective](https://www.reddit.com/r/LocalLLaMA/s/nBURGBebbq) arguing that Pi "is a rough foundation meant to be customized" and recommending Mistral Vibe minimal CLI agent instead, which is a better choice "for being lightweight on context and good for small models", while also including support for MCP, skills, and more.

## About the Author

#### **Sergio De Simone**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/openfrognano-4b-coding-agent/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。