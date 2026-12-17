---
title: "Github Introduces Agent Host Protocol for Cross-Device AI Agent Sessions"
date: 2026-12-17 09:59:12
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "GitHub has introduced the Agent Host Protocol (AHP), an open protocol(https://blog.github.com/engine"
source_url: "https://www.infoq.com/news/2026/12/github-agent-host-protocol/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-16T14:56:00.000Z　|　采集：2026-12-17 09:59:12

## 正文

GitHub has introduced the [Agent Host Protocol (AHP), an open protocol](https://blog.github.com/engineering/engineering-principles/building-the-agent-host-protocol-for-sessions-that-continue-across-devices/) that enables AI agent sessions to continue across editors, applications, mobile devices, and cloud environments. Initially developed in Visual Studio Code (VS Code), AHP separates agent sessions from individual clients, allowing developers to interact with the same session from different devices. It addresses a limitation in which agents running inside editor extensions could stop when the editor window closed or restarted.

GitHub's earlier Copilot implementation bundled its agent harness within the VS Code extension, tying the agent lifecycle to the editor. Meanwhile, the Copilot app and GitHub mobile apps required separate integrations with cloud agents. A shared protocol provides a common interface across these clients without requiring individual integrations for each combination.

AHP uses URI-identified channels to represent functionality. Required channels include root, session, and chat, while optional channels support terminals, Model Context Protocol (MCP) additions, and OpenTelemetry reporting. Each channel maintains reducer-based state. Clients send ordered actions to the host, which acts as the authority for state changes and broadcasts updates. After a network interruption, clients replay queued actions and wait for the host to reconcile and acknowledge them.

![](https://www.infoq.com/news/2026/12/github-agent-host-protocol/news/2026/12/github-agent-host-protocol/en/resources/1Screenshot%202026-12-03%20at%209.43.13%E2%80%AFPM-1796364454752.png)

*How clients and agent hosts share state (Source: [GitHub Blog Post](https://blog.github.com/engineering/engineering-principles/building-the-agent-host-protocol-for-sessions-that-continue-across-devices/))*

Adopting AHP in VS Code required a new agent harness and stack. The existing Copilot Chat extension had grown to more than 400,000 lines of TypeScript, excluding tests, and depended on the VS Code extension API and window lifecycle. GitHub used the Copilot SDK as the foundation for the new agent stack.

GitHub developed two independent host implementations: VS Code's host in TypeScript and GitHub's cloud-oriented host in Rust. Comparing them exposed protocol gaps, including how to represent shell output not backed by a pseudo-terminal (PTY) and assumptions about session URI structures. GitHub used these differences to improve interoperability between clients and hosts.

The workflow described by GitHub demonstrates one session moving across clients: a developer starts Fix the flaky login test in the Copilot app, approves a tool call on a phone, reviews the diff in VS Code and has a cloud agent create a pull request.

![](https://www.infoq.com/news/2026/12/github-agent-host-protocol/news/2026/12/github-agent-host-protocol/en/resources/1Screenshot%202026-12-03%20at%209.44.43%E2%80%AFPM-1796364454752.png)

*One agent session continued across surfaces (source: [GitHub Blog Post](https://blog.github.com/engineering/engineering-principles/building-the-agent-host-protocol-for-sessions-that-continue-across-devices/))*

The LinkedIn discussion around GitHub's announcement also raised questions about accountability and preserving task intent.[](https://lnkd.in/p/g-ja26xq)

[Musab Khiri](https://lnkd.in/p/g-ja26xq), founder of Mk AOE Three For Technology Solutions, [wrote](https://lnkd.in/p/gR73vD83):

> Sessions that continue across devices must carry their receipts with them; otherwise continuity of work becomes discontinuity of accountability.

[Nicolas Payette](https://lnkd.in/p/gN2txreF) [highlighted](https://lnkd.in/p/gY52d9dD) the challenge of preserving task intent in long-running sessions

> What drifts over 36 hours is the intent the session started with: the acceptance criteria someone typed on Monday that nobody re-reads by Wednesday.

AHP libraries are available in Rust, TypeScript, Kotlin, Swift, .NET, and Go. GitHub has published the protocol as an open standard, with its [documentation](https://microsoft.github.io/agent-host-protocol/) and [GitHub repository](https://github.com/microsoft/agent-host-protocol) available to developers building compatible clients and hosts.

## About the Author

#### **Leela Kumili**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/github-agent-host-protocol/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。