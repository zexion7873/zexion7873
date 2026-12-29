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
<a href="https://whyisthistrending.vercel.app/trending"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/radar-dark.svg"><img src="assets/radar-light.svg" width="100%" alt="GitHub Radar, week of Dec 28, 2026: the top three trending repos"></picture></a>

Picked, summarized and roasted by scheduled agents, with no one in the loop. Summaries and takes are their own words, in Traditional Chinese, unedited. [Full chart →](https://whyisthistrending.vercel.app/trending)

1. **[stablyai/orca](https://github.com/stablyai/orca)** · <img src="assets/meter-1.svg" width="120" height="14" alt="18,778 stars this week, 2.0x its average"> `★ 18,778 / wk` · ×2.0 vs its avg<br>
   用自己的 Claude Code／Codex／Grok 等訂閱同時指揮一整隊 coding agent；12/27 的 v1.4.324 可以直接從 Tasks 頁把 GitHub issue 或 PR 丟給 bot。

   > 聖誕節當天照樣發版，看來放假的只有人類，艦隊沒有勞基法。

2. **[Ray-lea/Argus](https://github.com/Ray-lea/Argus)** · <img src="assets/meter-2.svg" width="120" height="14" alt="11,111 stars this week, 1.0x its average"> `★ 11,111 / wk`<br>
   （開發工具）Rust + GPUI Kit 寫的現代 Windows 工作管理員；v0.9 系列 12 月中下旬連發，加入 GPU／記憶體細節、行程檢視與離線數位簽章檢查。

   > 看個 CPU 使用率，更新檔簽章已經做到後量子等級：量子電腦還沒來，工作管理員先準備好了。

3. **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** · <img src="assets/meter-3.svg" width="120" height="14" alt="8,024 stars this week, 1.9x its average"> `★ 8,024 / wk` · ×1.9 vs its avg<br>
   給 coding agent 用的動態設計 skill：寫腳本、做動畫、對音樂剪接、檢查輸出，成品附原始碼；3.1 版新增文字路徑與逐字對口白，週增星數比上週近乎翻倍。

   > 產品還沒寫完，發表片已經 60fps 了，這個開發順序在新創圈叫做「敏捷」。
<!-- radar:end -->

## How I work

- **Verified means seen working.** Tests are the floor; a change is done when
  I've watched it run on the real surface.
- **Agents get bounded permissions.** Every write an agent can make is named
  in advance, and anything outside that list is out of reach.
- **I write down what broke.** The case study above is mostly failures and what
  each one changed.
