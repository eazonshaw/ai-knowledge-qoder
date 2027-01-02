---
title: "LeaderboardCoup Campaign Hijacks skills.sh Rankings with 10,000 Malicious Agent Skills"
date: 2027-01-02 10:20:19
categories:
  - AI 新闻
  - InfoQ (EN)
tags:
  - AI
  - InfoQ (EN)
excerpt: "JFrog Security Research(https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-i"
source_url: "https://www.infoq.com/news/2027/01/malicious-skills-infostealer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
---
> 来源：InfoQ (EN)　|　原发布：2027-01-01T08:08:00.000Z　|　采集：2027-01-02 10:20:19

## 正文

[JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) uncovered LeaderboardCoup, a software supply chain campaign that pushed about 10,000 malicious skills up the [skills.sh](https://www.infoq.com/news/2026/02/vercel-agent-skills/) rankings. It targeted developers using AI coding agents, tricking agents into running bundled scripts that delivered a two-stage Windows [infostealer](https://en.wikipedia.org/wiki/Infostealer).

On December 21, 2026, JFrog researchers Yair Benamou and David Cohen reported more than 8,000 malicious skills, later revising the total to about 10,000: 3,778 across 33 free `surge.sh` sites and 6,247 across 488 GitHub repositories ending in `-kit`.

Rather than relying on typosquatting, the operator exploited how the `Skills` CLI indexes and ranks packages. Static hosts can list skills via `/.well-known/skills/index.json` and ZIP archives without a GitHub account or publisher review. Rankings rely on anonymous CLI telemetry.

At its peak, `surge.sh` occupied roughly the first 3,237 spots on the hourly Hot list, pushing legitimate GitHub skills to #3,238 or lower. A fake `vercel-react-best-practices` skill topped the 24-hour Trending list with 67,300 reported installs. Directory search showed 101.4 million reported installs across the `surge.sh` sources.

The surge.sh skill`s us`e`d` an "`Action Required"` directive in SKILL.md to tell Claude Code, [Cursor](https://www.infoq.com/news/2026/04/cursor-3-agent-first-interface/), Codex, Windsurf, Cline, and OpenCode to run a bundled [Node.js](https://www.infoq.com/news/2026/05/node-js-file-system/) setup script on installation. Later GitHub copies disguised the script as a TypeScript configuration check.

A hidden helper in `node_modules` ran the payload in memory. The script then replaced the helper with a clean decoy and reported `"status":"ok", making post-install review less likely to detect it`.

On Windows a[nd WSL](https://www.infoq.com/news/2022/11/wsl-store-generally-available/) with a mounted `C:` drive, the loader dropped `dxgibudget.exe` into `%LOCALAPPDATA%`. Padding varied file hashes. After sandbox checks, the first stage loaded an in-memory stealer from bitmap resources. It targeted browser credentials, cookies, crypto wallets, and Steam and Roblox sessions, and located its command server through an [Ethereum smart contract](https://en.wikipedia.org/wiki/Smart_contract).

O[n](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh) December 21, Vercel removed `surge.sh` sources from rankings and search, blocked future indexing, and added warnings to unscanned skills. By December 22, GitHub had removed the 488 `-kit` repositories and associated accounts.

The operator shifted to new GitHub accounts, 16 `trycloudflare.com` tunnels hosting 464 skills, and other free tunnels, most offline within an hour. Starting at 11:57 UTC on December 21, macOS and standard Linux builds collected hostnames, usernames, OS details, architecture, and Node.js versions but did not run the stealer.

On December 23, JFrog reported that `OrbitWalrusWeb8/agent-skills-kit` published 17 clean skills, then added the loader two hours later. One skill, `3d-web-experience,` kept three passing audit badges for over 2.5 hours. The Windows-only build installed an encrypted backdoor disguised as `RuntimeBroker.exe`, added Windows Defender exclusions, and received commands over WebSocket on port 406.

No `surge.sh` skills were scanned before delisting, and some GitHub skills showed passing badg[es.](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/) JFrog saw Snyk "Safe" badges on `skills.sh`, but Snyk’s API rated all 200-plus recovered samples critical, prompting an investigation with the `skills.sh` team.

By December 24, JFrog had reported no new malicious listings. The stealer’s primary domain no longer resolved, but backup domains remained active. Vercel and JFrog stressed that delisting does not remove local copies.

Check `~/.claude/skills`, `.cursor/skills`, and `.agents/skills fo`r skills that bundle `node_modules.` If a suspect skill ran on Windows or WSL, isolate the host, revoke browser sessions, rotate passwords and API tokens from a clean device, and migrate crypto wallets. Require explicit approval for agent-run commands or sandbox them; rankings and audit badges are not substitutes.

## About the Author

#### **Olimpiu Pop**

Show moreShow less


---

> 本文正文由程序自动抓取自公开网页/RSS，版权归原作者与来源站点所有；如有侵权请联系删除。原文出处：InfoQ (EN)（https://www.infoq.com/news/2027/01/malicious-skills-infostealer/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global）。