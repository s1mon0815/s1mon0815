<h1 align="center">Agent Runtime · RL Training · Evaluation</h1>

<p align="center">
  <img width="68%" src="https://cdn.jsdelivr.net/gh/s1mon0815/s1mon0815@f10a6b49164f3dc9cd3b946ac089764dc11518a4/stack.svg" alt="Python, PyTorch, TypeScript, Node.js, Flask, Docker, Linux, Bash, Git, GitHub Actions, SQLite and VS Code">
</p>

## Agent Runtime

**[simple_openhands](https://github.com/s1mon0815/simple_openhands)** gives coding agents a persistent Bash session in Docker. The working directory and environment persist across commands sent via HTTP or `oh-run`.

I also proposed a [Windows Docker runtime for OpenHands](https://github.com/OpenHands/OpenHands/pull/10805).

## RL Training

My pull requests address three stages of the training loop.

- **Rollouts** · Align rollout versions in [AReaL](https://github.com/areal-project/AReaL/pull/1938) and count each rollout once when averaging rewards in [slime](https://github.com/THUDM/slime/pull/2545).
- **Rewards** · Keep multiple assignments in [verl’s math scorer](https://github.com/verl-project/verl/pull/8676) and check whitespace in [verifiers’ code-golf tasks](https://github.com/PrimeIntellect-ai/verifiers/pull/3178).
- **Policy updates** · Normalize prompt weights after batch filtering in [prime-rl](https://github.com/PrimeIntellect-ai/prime-rl/pull/4522). In OpenRLHF, stabilize the [k3 KL estimator](https://github.com/OpenRLHF/OpenRLHF/pull/1406) and weight the [importance sampling filter ratio](https://github.com/OpenRLHF/OpenRLHF/pull/1407) by sample count.

## Evaluation

**[CompileBench runner](https://github.com/s1mon0815/compilebench_with_simple_openhands)** uses `simple_openhands` to run [CompileBench](https://github.com/s1mon0815/CompileBench) on real repositories. Its reports help trace failed builds to missing dependencies or incompatible toolchains.

**[BeyondLeaderboard](https://github.com/s1mon0815/BeyondLeaderboard)** compares four published mini-SWE-agent runs on **500 SWE-bench Verified tasks**. GLM solved seven more tasks than Sonnet overall, but their results differed on 61 tasks.

Each square represents one task, grouped by how many of the four runs solved it.

<a href="https://github.com/s1mon0815/BeyondLeaderboard/blob/main/report/report.md"><picture><source media="(max-width: 600px)" srcset="https://cdn.jsdelivr.net/gh/s1mon0815/s1mon0815@7d71dbfa433a97fbb3c68ac2eba6d6a148b23e06/assets/tasks-small.svg"><img width="100%" src="https://cdn.jsdelivr.net/gh/s1mon0815/s1mon0815@7d71dbfa433a97fbb3c68ac2eba6d6a148b23e06/assets/tasks.svg" alt="All four runs solved 292 tasks, one to three runs solved 108, and none solved 100. Read the full report."></picture></a>

---

<details>
<summary><strong>Pull request tools</strong> · PRSteward and ForkRecheck</summary>

- **[PRSteward](https://github.com/s1mon0815/PRSteward)** helps maintainers review a specific commit, trace findings to code and open a draft pull request after verifying a fix.
- **[ForkRecheck](https://github.com/s1mon0815/ForkRecheck)** helps contributors distinguish CI failures from pending approvals and test fixes in isolated Git worktrees.

</details>

<details>
<summary><strong>More open-source contributions</strong></summary>

- **Merged documentation fixes** · [Microsoft Agent Framework](https://github.com/microsoft/agent-framework/pull/10177), [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6459) and [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness/pull/4581).
- **Other proposals** · [Code block styling](https://github.com/OpenHands/OpenHands/pull/19520) for OpenHands and a [port conflict fix](https://github.com/coze-dev/coze-loop/pull/168) for Coze Loop and Coze Studio.

</details>

<details>
<summary><strong>Other projects</strong></summary>

- [CheXpert](https://github.com/s1mon0815/chexpert-effusion-uncertainty) · Compare three ways to handle uncertain labels in pleural effusion classification.
- [Interview notes](https://github.com/s1mon0815/workflow_for_pre) · Turn saved videos and image posts into searchable Obsidian notes with Whisper and OCR.
- [Order Desk](https://github.com/s1mon0815/order-desk) · Keep orders and inventory in sync using Flask and SQLite transactions.
- [Realtime API Reference](https://github.com/s1mon0815/Realtime-API-Reference) · API definitions and documentation.

</details>

### GitHub activity

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=s1mon0815&amp;theme=tokyonight"><img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=s1mon0815&amp;theme=github" alt="GitHub contributions for s1mon0815"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=s1mon0815&amp;theme=tokyonight"><img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=s1mon0815&amp;theme=github" alt="Top languages by repository"></picture>
</p>

<p align="center"><a href="https://github.com/s1mon0815?tab=repositories">All repositories</a> &nbsp; · &nbsp; <a href="https://github.com/pulls?q=is%3Apr+author%3As1mon0815">All pull requests</a></p>
