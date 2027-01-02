# Lutra

**I study why long-running AI agents fail and how they recover, and I build agents that plan CNC machining.**

PhD candidate in Computer Science at Dalian University of Technology. I write Python, TypeScript and C++.<br>
[Email](mailto:565019594@qq.com)

<!-- 个人网站和 Google Scholar 准备好后，用下面这行替换上面的 Email 那行：
[Homepage](https://cosmic-snail.github.io) &emsp; [Google Scholar](https://scholar.google.com/citations?user=你的ID) &emsp; [Email](mailto:你的学校邮箱)
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="images/banner-light.svg">
  <img width="100%" src="images/banner-light.svg" alt="A snail's trail drawn as one long agent run. After a step that a person checked, the run makes a mistake and gets stuck in a loop. It goes back to the checked step, carries on to the end, and a person signs it off.">
</picture>

## Long-horizon agent reliability

**When does an agent reach a state it can't recover from, and how would you measure that?**

I look at how early mistakes spread through a long run, when verification stops being useful, and how an agent can notice failure lock-in and get out of it. Related tools:

- [**agent-audit**](https://github.com/cosmic-snail/agent-audit) gathers the Codex, Claude Code, DeepSeek Harness and Devin sessions on your Mac into one ledger. When an agent says the tests passed, the ledger keeps that claim apart from the exit code that would prove it.
- [**personal-agent**](https://github.com/cosmic-snail/personal-agent) is an always-on assistant in Feishu that can edit its own memory and skills. Its core is locked, and every change it makes to itself is a Git commit you can undo.
- [**vibecoding-from-scratch**](https://github.com/cosmic-snail/vibecoding-from-scratch) is a starter repo for working with coding agents. A check stops the shared docs from growing past a set size.

## Agents for process planning

**Can an agent take a part from a STEP file to NC code while an engineer keeps the decisions that can't be undone?**

I'm building [**dsh-capp**](https://github.com/cosmic-snail/dsh-capp) to find out. It is a set of plugins for [DSH Desktop](https://github.com/dataelement/dsh-desktop) in which the agent reads the part through NX, writes the process plan and drives Mastercam. Approving the plan and approving the NC code are buttons for a person. The agent has no tool that can press them.

It is an early MVP. The NX and Mastercam connections are verified on a Windows machine, and the first goal is one ring, start to finish. I'm also interested in how agents can pick up machining knowledge from manuals and instructional videos.

## Open source

From 2024 to 2026 I worked on [**UB Service Core Engine**](https://gitcode.com/openeuler/ubs-engine), a distributed resource optimization and management framework in openEuler. One of my pull requests there implements [`urma_controller_api`](https://gitcode.com/openeuler/ubs-engine/pull/39).

## Side projects

Two everyday tools built on the same rule: check before you trust. [**dsh-travel-plan**](https://github.com/cosmic-snail/dsh-travel-plan) confirms opening hours before a place goes on the schedule. [**housing-rental-finder-skill**](https://github.com/cosmic-snail/housing-rental-finder-skill) separates what is confirmed in a rental listing from what is only advertised.

<sub>Reliability over hype 🐌</sub>

<!-- 想保留贡献蛇，就去掉这层注释：
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cosmic-snail/cosmic-snail/output/github-snake-dark.svg">
  <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/cosmic-snail/cosmic-snail/output/github-snake.svg">
</picture>
-->
