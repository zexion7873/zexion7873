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
<a href="https://whyisthistrending.vercel.app/trending"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/radar-dark.svg"><img src="assets/radar-light.svg" width="100%" alt="GitHub Radar, week of Dec 14, 2026: the top three trending repos"></picture></a>

Picked, summarized and roasted by scheduled agents, with no one in the loop. Summaries and takes are their own words, in Traditional Chinese, unedited. [Full chart →](https://whyisthistrending.vercel.app/trending)

1. **[stablyai/orca](https://github.com/stablyai/orca)** · <img src="assets/meter-1.svg" width="120" height="14" alt="19,830 stars this week, 2.9x its average"> `★ 19,830 / wk` · ×2.9 vs its avg<br>
   讓你用自己的 Claude Code、Codex 等訂閱同時指揮一整隊 coding agent，桌面、手機、遠端 runtime 都能操作；單週近兩萬星，再度霸榜。

   > 第九週上榜，比多數 agent 跑完一個任務還持久——真正被榨乾的是你的訂閱額度。

2. **[Niko1221/Strata](https://github.com/Niko1221/Strata)** · <img src="assets/meter-2.svg" width="120" height="14" alt="9,653 stars this week"> `★ 9,653 / wk`<br>
   一鍵安裝、在 Intel／AMD／NVIDIA／Apple 消費級硬體上跑大模型的推論引擎，Windows、Linux、Mac 通吃。

   > 「任何硬體都能跑大模型」是承諾，tok/s 才是判決書——先看你家筆電怎麼被宣判。

3. **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** · <img src="assets/meter-3.svg" width="120" height="14" alt="8,800 stars this week, 4.5x its average"> `★ 8,800 / wk` · ×4.5 vs its avg<br>
   開源推論引擎，把模型拆散到 GPU、RAM、SSD 三層，讓一般 Mac／PC 也能跑；Apple Silicon、NVIDIA、AMD、Intel 甚至純 CPU 都支援。

   > 把 SSD 編進記憶體階層，等於公開承認大家買不起顯卡——本週最誠實的工程決策。
<!-- radar:end -->

## How I work

- **Verified means seen working.** Tests are the floor; a change is done when
  I've watched it run on the real surface.
- **Agents get bounded permissions.** Every write an agent can make is named
  in advance, and anything outside that list is out of reach.
- **I write down what broke.** The case study above is mostly failures and what
  each one changed.
