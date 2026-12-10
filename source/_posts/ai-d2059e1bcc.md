---
title: "Vercel 为 Agent 重做 UI 基础设施：React、Vue、Svelte 共用一套行为"
date: 2026-12-10 18:04:11
categories:
  - AI 新闻
  - InfoQ 中文
tags:
  - AI
  - InfoQ 中文
excerpt: "Vercel 发布了 UI SDK(https://ui-sdk.dev/)。这是一个开源 TypeScript 库，将键盘导航、焦点、选择、弹出界面以及拖放等能力视为可复用行为，而不是埋藏在成品组件"
source_url: "https://www.infoq.cn/article/WWjEM1e1DwkN2rurjtje?utm_source=rss&utm_medium=article"
---
> 来源：InfoQ 中文　|　原发布：2026-12-10　|　采集：2026-12-10 18:04:11

## 正文

Vercel 发布了 [UI SDK](https://ui-sdk.dev/)。这是一个开源 TypeScript 库，将键盘导航、焦点、选择、弹出界面以及拖放等能力视为可复用行为，而不是埋藏在成品组件内部的实现细节。[Vercel UI SDK](https://ui-sdk.dev/docs/core/changelog/introducing-ui-sdk) 已在 GitHub 上以 [vercel-labs/ui](https://github.com/vercel-labs/ui) 项目的形式发布，目前处于 Beta 阶段。

这些行为位于 [@ui-sdk/core](https://ui-sdk.dev/docs/core) 中。Vercel 表示，它已经构建了[超过 50 种行为](https://ui-sdk.dev/docs/behaviors)，其中包括 `createPopup`、\`createSelection\`、\`createTypeahead\`、\`createRovingFocus\`、\`createReorder\`、\`createResize\`、\`createViewport\`、\`createListbox\`、\`createChange\`、\`createFocusRecovery\` 和 `createVirtualizer`。开发者，或者更多时候是智能体，可以在 [definePrimitive](https://ui-sdk.dev/docs/core/kernel/define-a-primitive) 中组合这些辅助函数，一次性声明组件的状态、API 和 Slot。随后，框架适配器通过 [createParts](https://ui-sdk.dev/docs/react/parts-and-composition)，在 React、Vue、Svelte、Solid 中或以 Web Components 的形式渲染同一个 Primitive。这些 Part 不包含样式，并会公开属性和 CSS 变量。同一套行为还为一个包含[超过 50 个无样式组件](https://ui-sdk.dev/docs/components)的初始组件库提供支持，其中包括 Color Picker、Token Input、Command、Calendar、Tree 和 OTP Input，并且在五种适配器中使用相同的 Part 名称。

UI SDK 不仅可以由智能体编写，也面向智能体使用。通过 `npx skills add vercel-labs/ui --skill ui-sdk` 安装的 [ui-sdk Skill](https://ui-sdk.dev/docs/agents/skills)，可以引导智能体读取已安装软件包内附带的 Markdown 文档。在运行时，从对应框架包（例如 `@ui-sdk/react/agent`）导入的 [createAgent](https://ui-sdk.dev/docs/agents/connect-an-agent) 会公开 `snapshot`、\`act\` 和 `query`，使智能体无须截图，就能读取组件状态并通过组件 API 调用操作。应用可以批准或拒绝这些步骤，变更回调会收到值为 `"agent"` 的来源信息，并且可以取消变更。当浏览器提供 `document.modelContext` 时，[registerTools](https://ui-sdk.dev/docs/agents/connect-an-agent/webmcp) 可以通过 WebMCP 将同样的方法公开给浏览器的内置智能体。

开发者在这一层已经拥有多个无头组件库，包括 [Radix UI](https://www.radix-ui.com/)、[Base UI](https://base-ui.com/)、[React Aria](https://react-spectrum.adobe.com/react-aria/)、[Ark UI](https://ark-ui.com/) 及其 [Zag.js](https://zagjs.com/) 状态机，以及 [Headless UI](https://headlessui.com/)。shadcn/ui 位于这些 Primitive 之上，是一套将组件复制到项目中的组件工具包。UI SDK 的定位更底层，专注于可跨框架共享的可组合行为，并增加了原生的智能体桥接能力。更新日志感谢了 Radix、Base UI、React Aria、shadcn/ui、[Nuxt UI](https://ui.nuxt.com/) 和 Geist 背后的团队。Vercel 尚未说明是否会使用 UI SDK 重构 shadcn/ui。

曾构建 Vidstack 的 Mux 产品工程师 [Rahim](https://x.com/mihar_22/status/2121039800329457748) 在阅读源代码后写道：

> 这真的太酷了。我非常喜欢它的封装方式。太优雅了，@shadcn 和 @shuding！我会花一段时间好好研究。1. `createAgent` 是一个“智能体桥接器”，提供 `snapshot`、\`act\` 和 `query` 工具，让智能体可以直接与真正的 UI 组件交互。2. 变更回调能够知道修改是否由智能体发起（`details.source === "agent"`），而且应用可以通过 `cancel` 拒绝这项修改（这一点我很喜欢）。

一位名为 [Stefan](https://x.com/builtbystef/status/2120962756040069345) 的开发者查看代码仓库后，询问这一理念与现有无头组件库有何区别：

> 我尝试看了一下代码仓库，但不太确定自己是否理解它相较于 Base UI 的价值主张。它的思路是否是，我们应该将 UI 或组件理解为多种行为的组合？

UI SDK 当前版本为 `0.1.0-beta.1`，采用 [Apache License 2.0](https://github.com/vercel-labs/ui/blob/main/LICENSE)，并受 [Vercel 公开 Beta 条款](https://vercel.com/docs/release-phases/public-beta-agreement)约束；在正式可用之前，API、文档和行为都可能发生变化。开发者需要安装 `@ui-sdk/core` 以及对应框架的适配器，例如 `npm install @ui-sdk/react @ui-sdk/core`，React 适配器要求 React 19 或更高版本。Vue、Svelte 和 Solid 适配器标注的 Peer Dependency 范围分别为 Vue 3.5、Svelte 5.33，以及从 `2.0.0-rc.14` 开始的 Solid 2。设置详情可以查看[文档](https://ui-sdk.dev/docs)。

原文链接：

[https://www.infoq.com/news/2026/11/vercel-ui-sdk/](https://www.infoq.com/news/2026/11/vercel-ui-sdk/)


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ 中文（https://www.infoq.cn/article/WWjEM1e1DwkN2rurjtje?utm_source=rss&utm_medium=article）。