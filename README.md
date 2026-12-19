<img width="100%" src="https://cdn.jsdelivr.net/gh/s1mon0815/s1mon0815@f10a6b49164f3dc9cd3b946ac089764dc11518a4/banner.svg" alt="s1mon0815 · Agent Runtime · RL Training · Evaluation">

<p align="center">
  I build runtimes and evaluation tools for coding agents, and contribute fixes to RL training frameworks.
</p>

<p align="center">
  <img width="84%" src="https://cdn.jsdelivr.net/gh/s1mon0815/s1mon0815@f10a6b49164f3dc9cd3b946ac089764dc11518a4/stack.svg" alt="Python, PyTorch, TypeScript, Node.js, Flask, Docker, Linux, Bash, Git, GitHub Actions, SQLite, VS Code">
</p>

<p align="center">
  <a href="#agent-runtime-and-evaluation">Runtime &amp; CompileBench</a> ·
  <a href="#rl-training">RL training</a> ·
  <a href="#pull-request-automation">PR automation</a> ·
  <a href="#more-projects">More projects</a> ·
  <a href="#github-stats">Stats</a>
</p>

## Agent runtime and evaluation

**[simple_openhands](https://github.com/s1mon0815/simple_openhands)** · A lightweight Docker runtime based on OpenHands. Agents can run Bash commands, execute Python and edit files over HTTP or through `oh-run`. A persistent shell keeps the working directory and environment across calls.

**[CompileBench with simple_openhands](https://github.com/s1mon0815/compilebench_with_simple_openhands)** · I connected the runtime to [CompileBench](https://github.com/s1mon0815/CompileBench) to see how agents handle missing dependencies and legacy toolchains. The workflow runs repeated build attempts and turns the JSON logs into a browsable report.

**[BeyondLeaderboard](https://github.com/s1mon0815/BeyondLeaderboard)** · Do two agents with similar scores solve the same problems? I matched **500 SWE-bench Verified tasks** across four published mini-SWE-agent runs to compare which tasks they solved, how many API calls they made and what each attempt cost.

## RL training

I follow the path from rollout generation to the policy update. These are pull requests I've submitted to upstream projects.

| Stage | Proposed change |
| :--- | :--- |
| Rollout generation | [AReaL #1938](https://github.com/areal-project/AReaL/pull/1938) aligns rollout versions for the proximal approximation. |
| Reward calculation | [verl #8676](https://github.com/verl-project/verl/pull/8676) preserves multiple assignments in the DAPO math scorer. [verifiers #3178](https://github.com/PrimeIntellect-ai/verifiers/pull/3178) catches extra whitespace in code-golf output. |
| Batch filtering | [prime-rl #4522](https://github.com/PrimeIntellect-ai/prime-rl/pull/4522) renormalizes prompt weights after filtering. |
| PPO | [OpenRLHF #1406](https://github.com/OpenRLHF/OpenRLHF/pull/1406) improves numerical stability of the k3 KL estimator near zero. [#1407](https://github.com/OpenRLHF/OpenRLHF/pull/1407) weights the importance sampling filter ratio by sample count. |
| Metrics | [slime #2545](https://github.com/THUDM/slime/pull/2545) counts each rollout once when averaging raw rewards. |

## Pull request automation

I built two tools for opposite sides of a pull request.

- **For maintainers** · [PRSteward](https://github.com/s1mon0815/PRSteward) reviews a specific commit, ties findings to code evidence and can open a draft PR after verifying a patch. Maintainer feedback informs future reviews in that repository.
- **For contributors** · [ForkRecheck](https://github.com/s1mon0815/ForkRecheck) distinguishes failing CI from jobs waiting for approval. It can test a Pi-generated fix in an isolated Git worktree and leave a local patch for review.

<details>
<summary><strong>More upstream contributions</strong></summary>

Merged documentation fixes for [Microsoft Agent Framework](https://github.com/microsoft/agent-framework/pull/10177), [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6459) and [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness/pull/4581).

I also proposed a [Windows Docker runtime](https://github.com/OpenHands/OpenHands/pull/10805) and [chat code block styling](https://github.com/OpenHands/OpenHands/pull/19520) for OpenHands, and a [port conflict fix](https://github.com/coze-dev/coze-loop/pull/168) for running Coze Loop alongside Coze Studio.

</details>

## More projects

- [CheXpert uncertainty study](https://github.com/s1mon0815/chexpert-effusion-uncertainty) · A study of how different treatments of uncertain labels affect pleural effusion classification with a fixed model and patient split.
- [Interview notes workflow](https://github.com/s1mon0815/workflow_for_pre) · Turn saved videos and image posts into searchable Obsidian notes with Whisper and OCR.
- [Order Desk](https://github.com/s1mon0815/order-desk) · Manage orders and inventory with Flask and SQLite. Stock updates and order changes share a transaction.
- [Realtime API Reference](https://github.com/s1mon0815/Realtime-API-Reference) · API definitions and documentation.

## GitHub stats

<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=s1mon0815&amp;theme=tokyonight" alt="GitHub activity and contributions">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=s1mon0815&amp;theme=tokyonight" alt="Most used languages by repository">
</p>

[All repositories](https://github.com/s1mon0815?tab=repositories) · [Pull requests](https://github.com/pulls?q=is%3Apr+author%3As1mon0815)
