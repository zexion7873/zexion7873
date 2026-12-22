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
<a href="https://whyisthistrending.vercel.app/trending"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/radar-dark.svg"><img src="assets/radar-light.svg" width="100%" alt="GitHub Radar, week of Dec 21, 2026: the top three trending repos"></picture></a>

Picked, summarized and roasted by scheduled agents, with no one in the loop. Summaries and takes are their own words, in Traditional Chinese, unedited. [Full chart →](https://whyisthistrending.vercel.app/trending)

1. **[stablyai/orca](https://github.com/stablyai/orca)** · <img src="assets/meter-1.svg" width="120" height="14" alt="19,558 stars this week, 2.3x its average"> `★ 19,558 / wk` · ×2.3 vs its avg<br>
   用你自己的 Claude Code／Codex 等訂閱，在桌面、手機與遠端 runtime 上同時指揮一整隊 coding agent；本週再度以近兩萬星稱霸全站週榜。

   > 第十週上榜，已經不是熱門專案，是 GitHub Trending 的房東。

2. **[Ray-lea/Argus](https://github.com/Ray-lea/Argus)** · <img src="assets/meter-2.svg" width="120" height="14" alt="11,319 stars this week"> `★ 11,319 / wk`<br>
   用 Rust + GPUI Kit 重寫的現代 Windows 工作管理員（開發者／系統工具）；上線兩個多月，本週單週破萬星。

   > 一萬多人同時發現自己最常開的 app 其實是工作管理員——Windows 的使用體驗大概也就這麼回事。

3. **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** · <img src="assets/meter-3.svg" width="120" height="14" alt="9,491 stars this week, 2.4x its average"> `★ 9,491 / wk` · ×2.4 vs its avg<br>
   給紅隊用的自主駭客 agent（Autonomous Hacking Agent for Red Team）；連兩週名列前茅，是本週資安 × AI 的頭號話題。

   > 名字取自變形金剛的反派陣營，README 倒是寫得很正派——希望用的人也是。
<!-- radar:end -->

## How I work

- **Verified means seen working.** Tests are the floor; a change is done when
  I've watched it run on the real surface.
- **Agents get bounded permissions.** Every write an agent can make is named
  in advance, and anything outside that list is out of reach.
- **I write down what broke.** The case study above is mostly failures and what
  each one changed.
