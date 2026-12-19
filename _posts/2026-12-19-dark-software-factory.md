---
layout: post
title: "Dark software factories: should anyone read the code?"
date: 2026-12-19 17:15:00 +0530
description: "A dark software factory is where AI agents write, test and ship code that no person reads. Here's how it works, who's trying it, and where I land."
image: /assets/images/dark-software-factory/social.png
tags: [ai, devops, software]
parent: software-factory
---

A dark software factory is a setup where AI agents write, test and ship code that no person ever reads. In 2026 a few companies started running them for real. At the end of my [software factory post]({{ "/software-factory.html" | relative_url }}) I asked if AI-written code needs extra checks. This is what I found.

## Where the name comes from

The phrase is borrowed from manufacturing. A **lights-out factory** is one where machines run the line with nobody on the floor, so nobody needs the lights on. Engineer Addy Osmani [points out](https://addyosmani.com/blog/software-factories/) that FANUC in Japan has run factories like this since 2001.

A dark software factory does the same thing with code. In Osmani's words, it's where "code ships that no human has read, verified only by other machines."

## What does a real one look like?

The best-known example is the software company StrongDM. Its AI team [was founded in July 2025](https://simonwillison.net/2026/Feb/7/software-factory/) and had three people when Simon Willison visited. In February 2026 they [published their rules](https://factory.strongdm.ai). There are only two. Code must not be written by humans. Code must not be reviewed by humans.

So how do they know anything works? Two ideas answer that.

The first is **scenarios**. A scenario is a full user story, like "a new user signs up and resets their password." StrongDM keeps them outside the codebase. Willison compares this to a "holdout" set in machine learning. That's the same trick I wrote about in the [data science factory post]({{ "/data-science-factory.html" | relative_url }}): you test a model on examples it never trained on, so it can't just memorise the answers.

The second is **satisfaction**. Instead of a test passing or failing, they measure what fraction of runs through all the scenarios "likely satisfy the user." It's a score, not a yes or no.

It isn't cheap. StrongDM's rule of thumb is that each engineer should have "spent at least $1,000 on tokens today." Willison says that at around $20,000 a month per engineer the idea becomes "far less interesting" to him.

## Light, dim and dark

Most teams aren't dark. They sit somewhere on a dial.

| Setting | Who reads the code | Example |
|---|---|---|
| Light | A person reviews every change before it ships | A normal code review on a pull request |
| Dim | People step in only at the key stages | Mastra lets each step run on manual or auto |
| Dark | Nobody. Machines check machines | StrongDM |

"Dim" comes from a [December 2026 piece in MIT Technology Review](https://technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward), where people are involved "at the key stages, where they can make a difference." It was sponsored by Sonar, which sells code-checking tools, so it's not a neutral take. Still, real products already work this way. [Mastra Factory](https://mastra.ai/blog/announcing-mastra-factory-beta), launched in September 2026, lets each step from triage to review run on manual or auto. Mastra says it now writes 25 to 35% of the company's own pull requests.

<figure>
  <img src="{{ '/assets/images/dark-software-factory/light-dim-dark.svg' | relative_url }}"
       alt="Three rows of five stations: spec, code, test, review, ship. Highlighted boxes show where a person is involved. Light highlights spec and review. Dim highlights spec and marks review as only for risky changes. Dark highlights only spec."
       width="680" loading="lazy">
  <figcaption>Even in a dark factory, a person still writes the spec.</figcaption>
</figure>

The part that surprised me is in that last row. Even StrongDM's factory [starts from "specs + scenarios"](https://factory.strongdm.ai) that people write. The humans haven't left. They've moved to the very start of the line, deciding what to build and how to tell if it's right.

## Who's responsible when it breaks?

Nobody knows yet. A [February 2026 post from Stanford Law School's CodeX blog](https://law.stanford.edu/2026/02/08/built-by-agents-tested-by-agents-trusted-by-whom/) puts it simply: "Existing legal frameworks assume someone, somewhere, looked at the work." In a dark factory, nobody did. The author says plainly that "nobody knows who is liable."

That matters more for some software than others. A bug in a to-do app is annoying. A bug in a bank's payment system is a much bigger problem.

## Do developers trust AI code?

Mostly, but not fully. Google's [2025 DORA report](https://blog.google/technology/developers/dora-report-2025/) surveyed nearly 5,000 tech workers. It found that 90% now use AI at work. But 30% said they trust its output only "a little" or "not at all." That's a lot of people to win over before anyone switches the lights off.

## Where I land

In my last post I said AI makes the automatic checks more important, not less. After reading all this, I still think so. A dark factory doesn't skip the checks. It bets everything on them.

Osmani's advice made the most sense to me. He says the skilled job is "deciding where to put each switch." A small loop with a cheap, fast check can run dark. Anything touching login, billing or a public API should keep the lights on.

What I want to know next is how you'd test the tests. If the scenarios are the only thing standing between a mistake and users, who checks those?
