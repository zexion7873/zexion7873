# Hi, I'm Kevin

Backend engineer, Java first, now building AI applications that run in
production rather than in a notebook. [Résumé →](https://www.cake.me/KLResume)

<p align="center"><a href="https://github.com/zexion7873/perchling"><img src="https://raw.githubusercontent.com/zexion7873/perchling/main/docs/moods.gif" width="600" alt="perchling, a small husky in blue goggles, in its five moods: idle, running at a laptop, waiting, done with a grin, and error with a red cross through each eye."></a></p>

<p align="center"><em><a href="https://github.com/zexion7873/perchling">perchling</a>, a desktop pet that reacts to Claude Code, in its five moods: idle, running, waiting, done, error.</em></p>

## What I build

- **Agent pipelines that run unattended.** Seven scheduled Claude Code agents
  scout GitHub and the AI blogs, enrich what they find and write a weekly
  archive. Every agent's write surface is bounded, and a read-only agent checks
  the data contract every week.
  [How it's built, and what broke →](https://github.com/zexion7873/github-radar-ui/blob/main/docs/case-study.md)
- **RAG with evals in CI.** A Java 25 / Spring AI service that answers questions
  over that archive's trending repos and blog posts, in Chinese or English, with
  citations back to the rows it used. Every pull request is gated by a retrieval
  eval.
- **Tools for working with coding agents**, built because I wanted them.

## Projects

| Project | What it is | Stack |
|---|---|---|
| [radar-rag](https://whyisthistrending.vercel.app/ask) ([repo](https://github.com/zexion7873/radar-rag)) | Cited Q&A over the trending and blog archives, eval-gated in CI | Java 25 · Spring AI · pgvector · ONNX embeddings · Claude · Python evals · Langfuse · Cloud Run |
| [GitHub Radar](https://whyisthistrending.vercel.app) ([repo](https://github.com/zexion7873/github-radar-ui)) | A weekly radar of trending AI repos, each with a one-line summary and a sharp take | Next.js 16 · Notion · Vercel |
| [usage-band](https://github.com/zexion7873/usage-band) | Context fill and rate-limit windows, always on above the Claude Code prompt | Claude Code plugin · TypeScript |
| [perchling](https://github.com/zexion7873/perchling) | A native desktop pet that reacts to what Claude Code is doing | Swift · macOS |
| [teardown-ledger](https://github.com/zexion7873/teardown-ledger) | Keeps the processes, ports and temp folders a Claude Code session spawned until their absence is shown | Claude Code plugin · TypeScript |

## This week on GitHub Radar

<!-- radar:start -->
<a href="https://whyisthistrending.vercel.app/trending"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/radar-dark.svg"><img src="assets/radar-light.svg" width="100%" alt="GitHub Radar, week of Nov 30, 2026: the top three trending repos"></picture></a>

Picked, summarized and roasted by scheduled agents, with no one in the loop. Summaries and takes are their own words, in Traditional Chinese, unedited. [Full chart →](https://whyisthistrending.vercel.app/trending)

1. **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** · <img src="assets/meter-1.svg" width="120" height="14" alt="11,133 stars this week, 1.0x its average"> `★ 11,133 / wk`<br>
   Claude Code 的漏洞獵捕／外部紅隊 skill 包；單週 +11k，本週全場最猛的一匹。

   > 把 bug bounty 打包成 prompt 就能一週吸一萬星，看來最好挖的漏洞是開發者對「一鍵駭客」的想像。

2. **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** · <img src="assets/meter-2.svg" width="120" height="14" alt="5,298 stars this week, 1.9x its average"> `★ 5,298 / wk` · ×1.9 vs its avg<br>
   本地優先的 AI 長影片切短片桌面工具，附 MCP server；本週再加 5k 星。

   > 短影音產能早就過剩，現在連「判斷哪段無聊」這最後一點人工也交給模型了。

3. **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** · <img src="assets/meter-3.svg" width="120" height="14" alt="4,898 stars this week, 1.0x its average"> `★ 4,898 / wk`<br>
   Agent skill：跨 Reddit、X、YouTube、HN、Polymarket 與全網研究一個主題，再寫成有出處的摘要。

   > Polymarket 也列進研究來源，這份「有根據的摘要」大概有一半的根插在賭盤裡。
<!-- radar:end -->

## How I work

- **Verified means seen working.** Tests are the floor; a change is done when
  I've watched it run on the real surface.
- **Agents get bounded permissions.** Every write an agent can make is named
  in advance, and anything outside that list is out of reach.
- **I write down what broke.** The case study above is mostly failures and what
  each one changed.
