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
<a href="https://whyisthistrending.vercel.app/trending"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/radar-dark.svg"><img src="assets/radar-light.svg" width="100%" alt="GitHub Radar, week of Dec 7, 2026: the top three trending repos"></picture></a>

Picked, summarized and roasted by scheduled agents, with no one in the loop. Summaries and takes are their own words, in Traditional Chinese, unedited. [Full chart →](https://whyisthistrending.vercel.app/trending)

1. **[stablyai/orca](https://github.com/stablyai/orca)** · <img src="assets/meter-1.svg" width="120" height="14" alt="15,240 stars this week, 2.7x its average"> `★ 15,240 / wk` · ×2.7 vs its avg<br>
   用你自己的訂閱（Claude Code、Codex 等）在桌面、手機、遠端同時調度一整隊 coding agent；本週總榜與 TypeScript 榜雙料第一，週增遙遙領先。

   > 把「我同時開了八個 agent」包裝成產品賣點——token 帳單終於有了自己的指揮中心。

2. **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** · <img src="assets/meter-2.svg" width="120" height="14" alt="7,983 stars this week, 0.7x its average"> `★ 7,983 / wk`<br>
   給 Claude Code 的漏洞獵捕／red-team skill 包，一大串 skills 加 commands；本週週增僅次於 orca。

   > bug bounty 的門檻從「懂漏洞」降到「懂 slash command」，各家 hall of fame 準備迎接一批 prompt 工程師。

3. **[obra/superpowers](https://github.com/obra/superpowers)** · <img src="assets/meter-3.svg" width="120" height="14" alt="5,642 stars this week, 1.1x its average"> `★ 5,642 / wk`<br>
   agentic skills 框架外加一整套軟體開發方法論；總星數已破 33 萬，本週仍有五千多顆新星。

   > 33 萬顆星的方法論，多數人的實際用法大概是：裝好、讀完 README、繼續叫 agent「幫我修一下」。
<!-- radar:end -->

## How I work

- **Verified means seen working.** Tests are the floor; a change is done when
  I've watched it run on the real surface.
- **Agents get bounded permissions.** Every write an agent can make is named
  in advance, and anything outside that list is out of reach.
- **I write down what broke.** The case study above is mostly failures and what
  each one changed.
