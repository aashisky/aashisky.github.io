---
layout: post
title: "GitHub Copilot vs Claude Code vs Codex: what I learned"
date: 2026-12-23 23:30:00 +0530
description: "GitHub Copilot, Claude Code and OpenAI Codex compared: features, prices, strengths, weaknesses, real examples and which one developers use most."
image: /assets/images/copilot-vs-claude-code-vs-codex/social.png
tags: [ai, ai-agents, developer-tools]
---

GitHub Copilot, Claude Code and OpenAI Codex are three of the most used AI coding agents. Copilot fits best if your work lives on GitHub, Claude Code suits big jobs across many files, and Codex is careful about what it can touch. Here's what I learned about their features, strengths, weaknesses and popularity.

This comparison comes from official docs, developer surveys and published projects, not from a head-to-head test. I also used Claude to help research and write it, and Claude Code is one of the three, so I've linked the sources for you to check.

## What is a coding agent?

A **coding agent** is an AI tool that does a coding task from start to finish. It reads your files, makes changes, runs the tests and tries again if something fails.

That's different from **autocomplete**, which only suggests the next few lines. Autocomplete is like a friend finishing your sentence. An agent is like handing that friend the whole assignment and checking it afterwards.

I picked Codex as the third one because it's growing fast. Cursor was the other obvious choice, but it was [renamed Grok Build](https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/) on 30 November 2026 after SpaceX bought it, so older reviews of it may not match what you'd download today.

## How do their features compare?

They overlap a lot. All three can work in your terminal, in your code editor and in the cloud. The differences are in the models, the price and the limits.

| | GitHub Copilot | Claude Code | OpenAI Codex |
|---|---|---|---|
| Made by | GitHub (Microsoft) | Anthropic | OpenAI |
| AI models | Several companies, including OpenAI, Anthropic and Google | Claude models | OpenAI models |
| Free option | Yes, with limits. Also free for verified students | No | Limited, in the desktop app |
| Lowest monthly price for the main tools | Pro, $10 | Pro, $20 | Plus, $20 |
| Stands out for | Living inside GitHub | Customising how it works | A locked-down default setup |

Prices are from each company's own pricing page in December 2026, and they change often.

## The same bug, three ways

Imagine a college library app that charges the wrong late fee when a book comes back on a Sunday.

**With Copilot**, you could write the bug up as a GitHub issue and assign it to Copilot, the way you'd assign it to a teammate. It works in the cloud and opens a **pull request**, which is a proposed change for you to review.

**With Claude Code**, you could open a terminal in the project folder and type:

`claude "late fees are wrong for Sunday returns. find the bug, fix it and run the tests"`

It searches the project, edits the files and runs the tests while you watch. You can stop it at any point.

**With Codex**, you could type nearly the same thing after `codex`. By default it can only change files inside that project folder, and it has to ask before using the internet.

## GitHub Copilot

**Strengths**

- It's already where many teams keep their code, issues and reviews.
- It has the lowest starting price of the three, and the free plan is enough to try it.
- You're not tied to one company's models. Paid plans can even [run Claude and Codex as agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents) inside GitHub.

**Weaknesses**

- Its cloud agent stops after 59 minutes, works on one repository per task and only supports code hosted on GitHub.
- The free and student plans pick the model for you.

**Example:** Microsoft's .NET team [shared ten months of results](https://devblogs.microsoft.com/dotnet/ten-months-with-cca-in-dotnet-runtime/) in March 2026. Copilot's agent opened 878 pull requests in the project, and 535 had been merged. Of the ones that reached a decision, about 68% were accepted, compared with 87% for Microsoft's own developers. It did well on cleanup work and worse on making code faster. The team also found it "relatively poor at architecting solutions."

## Claude Code

**Strengths**

- It can split a big job between several agents that work at the same time.
- You can shape it. A file called `CLAUDE.md` holds your project's rules, **skills** save steps you repeat, and **hooks** run a command automatically, like formatting a file after every edit.
- It keeps snapshots of the files it edits, so you can go back if a change goes wrong.

**Weaknesses**

- There's no free plan.
- It's built around Claude models only.
- Quality can slip. In April 2026 Anthropic [confirmed that three of its own changes](https://www.anthropic.com/engineering/april-23-postmortem) had made Claude Code worse for weeks, including a bug that made it forgetful.

**Example:** Bun, a popular JavaScript tool, was [rewritten from one programming language to another](https://bun.com/blog/bun-in-rust) in 11 days in May 2026. One engineer supervised up to about 64 copies of Claude at once. It would have cost about $165,000 at normal prices, and it introduced 19 known bugs that were later fixed.

## OpenAI Codex

**Strengths**

- It's cautious from the start. It runs in a **sandbox**, a fenced-off area that limits what it can change, with internet access off.
- The terminal version is open source, so anyone can read how it works.
- It comes with ChatGPT plans, so you may already be paying for it.

**Weaknesses**

- The free version is limited, and the terminal, editor and web tools are listed from the $20 Plus plan.
- It's built around OpenAI's models.
- The safe defaults mean more stopping to ask, for example when it needs to download something.

**Example:** Asana used Codex to [remove an outdated testing tool](https://openai.com/index/asana/) from its code. It took about two weeks and $12,000 in AI and computing costs. At the old pace, Asana expected it to take another five years. An engineer checked in twice a day and reviewed every change.

## The weakness all three share

You can run out. An agent can take dozens of steps on a single task, and all three tools limit how much you get.

In 2026 each one had its own trouble with this. Copilot users [burned through monthly credits in days](https://visualstudiomagazine.com/articles/2026/06/04/copilot-billing-shock-hits-developers.aspx) after GitHub changed its billing in June. Anthropic [admitted in March](https://www.theregister.com/2026/03/31/anthropic_claude_code_limits/) that people were hitting Claude Code limits much faster than expected. OpenAI [reset everyone's Codex limits](https://yellow.com/news/openai-fixes-codex-developer-limits) in June after background work used up more than it should have.

It's the same idea I wrote about in [token economics]({{ "/ai-impact-on-economy.html" | relative_url }}). Every step an agent takes costs tokens, and somebody pays for them.

## Which coding agent is the most popular?

Claude Code, in two large 2026 surveys. Stack Overflow asked developers which coding agents or assistants they had used in the past year, and they could name more than one.

<figure>
  <img src="{{ '/assets/images/copilot-vs-claude-code-vs-codex/used-past-year.svg' | relative_url }}"
       alt="Bar chart of coding agents used in the past year. Claude Code 65.5%, GitHub Copilot 58.7%, OpenAI Codex 29.5%, Cursor 25.5%."
       width="680" loading="lazy">
  <figcaption>Share of 12,255 respondents who used each tool in the past year. Source: <a href="https://survey.stackoverflow.co/2026/ai/data">Stack Overflow Developer Survey 2026</a>.</figcaption>
</figure>

JetBrains asked what developers use at work, and its numbers show how quickly things moved in about six months.

<figure>
  <img src="{{ '/assets/images/copilot-vs-claude-code-vs-codex/work-use-change.svg' | relative_url }}"
       alt="Change in use at work between January 2026 and May to July 2026. Claude Code rose from 18% to 39%. GitHub Copilot fell from 29% to 21%. OpenAI Codex rose from 3% to 16%. Cursor fell from 18% to 12%."
       width="680" loading="lazy">
  <figcaption>Share of professional developers using each tool at work. Source: JetBrains, <a href="https://blog.jetbrains.com/research/2026/04/which-ai-coding-tools-do-developers-actually-use-at-work/">January</a> and <a href="https://blog.jetbrains.com/research/2026/08/ai-coding-agent-adoption-2026/">May to July 2026</a>.</figcaption>
</figure>

The two surveys asked different questions, so their percentages shouldn't be compared with each other. JetBrains also sells its own AI coding tools. But both put Claude Code first, Copilot second and Codex third.

Popular doesn't mean best for you, though. In January, Copilot was the leader.

## Which one should you pick?

- **You're a student or just starting:** Copilot, because verified students get it free.
- **Your team already works on GitHub:** Copilot again.
- **You have a big change across many files:** Claude Code.
- **You already pay for ChatGPT, or want tight limits by default:** Codex.

What stood out to me is that people were still checking the work in all three big examples. The examples also come from companies connected to the tools. Microsoft owns GitHub, Anthropic owns Bun, and OpenAI published the Asana story. So I'd read them as what's possible on a good day.

The question I'm left with is the one from my [dark software factory post]({{ "/dark-software-factory.html" | relative_url }}). As these agents get faster, who has time to check all that code?

## Quick answers

**Is Claude Code better than GitHub Copilot?** It depends on the job. More developers in these surveys use Claude Code, but Copilot costs less to start and works inside GitHub.

**Which coding agent is free?** Copilot has a free plan and is free for verified students. Codex has a limited free option. Claude Code needs a paid plan or pay-as-you-go access.

**Can you use more than one?** Yes. Copilot's paid plans can run Claude and Codex as agents too.
