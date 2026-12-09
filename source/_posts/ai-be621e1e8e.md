---
title: "Amazon Releases Ergo, a 1.1T-Parameter Open-Weight Agentic Model"
date: 2026-12-09 14:16:43
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "Amazon(https://www.aboutamazon.com/) recently unveiled their open-weight agentic reasoning model Erg"
source_url: "https://www.infoq.com/news/2026/12/amazon-ergo/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-08T15:00:00.000Z　|　采集：2026-12-09 14:16:43

## 正文

[Amazon](https://www.aboutamazon.com/) recently unveiled their open-weight agentic reasoning model [Ergo](http://www.aboutamazon.com/amazon-ergo). Ergo is a 1.1T parameter mixture-of-experts (MoE) model that outperforms other U.S. open-weight models on seven coding benchmarks and beats all open-weight models on four.

Amazon announced the model at their [re:Invent conference](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates). Amazon co-designed the model with their inference hardware, [Trainium3](https://aws.amazon.com/ai/machine-learning/trainium/), giving it a performance boost compared to other models when served on that platform; Amazon reports that Ergo is "50% faster than [Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro), at about 10% lower cost." They say the model infrastructure was built "from scratch in 11 months" on AWS, and Amazon's [scaling law research](https://www.amazon.science/publications/scaling-laws-for-predicting-downstream-performance-in-llms) predicted the performance of Ergo "almost exactly" by extrapolating the performance of smaller models. The model weights are available under a [bespoke license](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md), permitting users to "run, fine-tune, modify, and redistribute" the model free of charge.

![Amazon Ergo Benchmark Results](https://www.infoq.com/news/2026/12/amazon-ergo/news/2026/12/amazon-ergo/en/resources/1ergo-bench-1796485383362.png)

*Amazon Ergo Benchmark Results. Image Source: [Ergo Model Card](https://huggingface.co/Amazon-FMR/Ergo#evaluations)*

Amazon [tested Ergo](https://huggingface.co/Amazon-FMR/Ergo#evaluations) on several public benchmarks as well as their own internal benchmarks. They also tested it on a set of evals that represent "real-world tasks drawn from across Amazon’s businesses" which were not in the training data. Ergo outperformed all open-weight models on those real-world evals, and is "competitive" on public coding benchmarks, taking the top open-weight spot on the public [FrontierSWE v2](https://www.frontierswe.com/blog/v2).

AWS supports Ergo inference in Bedrock. It is currently only available via [US Geo and Global Cross-Region inference](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html#model-card-amazon-ergo-1-0-regional-availability); In-Region inference for this model is not supported. Model inference in Bedrock runs on AWS Trainium3 hardware, where Amazon claims Ergo runs "more than twice as fast" and at a "fraction of the cost" of comparable models. There is a limited-preview "Turbo mode" in Bedrock that uses Trainium3SR hardware, which pushes the model to "nearly 5x" its speed.

Ergo's MoE architecture means that only 55B of its 1.1T parameters are used for each token. It has a context window of 1M tokens and a max output of 128k tokens.

Hacker News users [made several observations](https://news.ycombinator.com/item?id=50718402) about Ergo. One criticized the license, saying it was not truly open-weight since it "disallows modifying its weights to disable refusals." Another commented on the simplicity of the model architecture, calling it "vanilla....like a Toyota Corolla!" Another replied that:

> The simple architecture choice is easier to support on a new chip. Fewer and simpler kernels. That works out if one of your goals is to prove the viability and competitiveness of your homegrown chip, i.e. Trainium

Amazon's former CEO, Jeff Bezos, alluded to this in an [X thread about the release](https://x.com/JeffBezos/status/2127828102856470601) , saying:

> Trainium4 on track for 10x the compute, 5x the memory bandwidth, and 2x the memory capacity of Trainium3. People are a little sleeping on our silicon business. Think they’ll be surprised. 

AI researcher Sebastian Raschka [replied to Bezos](https://x.com/rasbt/status/2128214967493009753):

> Awesome release. Btw what harness is officially recommended for optimal experience?

Amazon Ergo is available for use [under its own license](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md). The model weights can be [downloaded from Huggingface](https://huggingface.co/Amazon-FMR/Ergo). It can be used in a [range of coding tools](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html) including Claude Code, Codex CLI, Kiro, and OpenCode. The model can also be invoked via [OpenRouter](https://openrouter.ai/amazon/ergo-1.0). The AWS GitHub repo contains [code samples and a coding agent skill](https://github.com/aws-samples/amazon-ai-samples/tree/main/Ergo) demonstrating how to use Ergo.

## About the Author

#### **Anthony Alford**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/amazon-ergo/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。