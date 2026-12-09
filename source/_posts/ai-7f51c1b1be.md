---
title: "Google Extends AI Studio to Support Full-Stack, Firebase-Powered Android Apps"
date: 2026-12-09 14:16:43
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "Google has enhanced its browser-based Android development environment, Google AI Studio, to enable g"
source_url: "https://www.infoq.com/news/2026/12/google-ai-studio-full-stack-apps/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2026-12-08T19:00:00.000Z　|　采集：2026-12-09 14:16:43

## 正文

[Google has enhanced its browser-based Android development environment, Google AI Studio, to enable generating production-ready Kotlin Android apps](https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/) featuring data persistence, user authentication, and AI capabilities. Based on a user's prompt, the Google AI Studio build agent generates clean, idiomatic Kotlin code and configures the necessary Google services.

New Google AI Studio features specifically targeting Android development include persistent data storage through Cloud Firestore, Google sign-in integration, secure access to the Gemini API without exposing API keys in the APK, an enhanced Android emulator with audio and HD video support, the ability to take screenshots with one click and send them to the agent, and integration with custom fonts and Android CLI.

The main focus of the announcement is on full-stack capabilities, particularly persistent data storage and user authentication.

> Previously, Android apps generated in AI Studio were limited to local session storage. Now, when your prompt describes an Android app that needs persistent storage, user sign-in, or generative AI features, the Google AI Studio Build agent proactively detects those requirements.

Cloud Firestore provides the foundation for persistent, cross-device data storage, so "users can start a session on an Android tablet and pick up right where they left off on their phone". It also supports offline data caching and automatic synchronization when connectivity is lost and restored. Additionally, the build agent generates Firebase Security Rules tailored to the app's data model.

Firebase Authentication provides Google Sign-In support, with per-user authorization rules and access restrictions to protect data privacy. Firebase AI Logic enables secure access to the Gemini API by storing the API keys server-side and using Firebase App Check to verify that incoming requests originate from authentic applications.

Improvements to the in-browser Android emulator include faster startup and support for HD streaming at 1200p, real-time audio output enabling to build and test voice-driven apps from within the IDE.

Commenting on the announcement on LinkedIn, user [Rosário Pereira Fernandes said](https://lnkd.in/p/eShZn76n) that "As a seasoned Android developer, it still blows my mind that you can now build a fully-working Android app in minutes rather than weeks/months."

On X, user [AJMorales observed](https://x.com/AJMorales73/status/2124191413944385624?a=nJu6KLSMuEtxhnRYi1o&s=20):

> This really changes the game. Being able to go from a prompt to an Android app with Firestore, login, and Gemini, and then install it straight from the Play Store… Has anyone tried it with something more complex than basic CRUD yet?

On a different note, user [ByteCrafter remarked that](https://x.com/bytecrafter_1/status/2123850655756702082?a=UJB3-B4psp-xwmXEV_E&s=20) AI cannot really speed up the slow part:

> A public release from a new personal developer account still needs a closed test with at least [12 testers opted in for 14 days](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en) before google lets you apply for production access.

However, Google AI Studio is integrated with Google Play, allowing developers to set up a Play account from the publish panel and publish their apps to their personal Google Play library.

## About the Author

#### **Sergio De Simone**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2026/12/google-ai-studio-full-stack-apps/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。