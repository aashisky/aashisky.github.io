---
layout: post
title: "The Software Factory"
date: 2026-12-17 11:00:00 +0530
---

When I first read the phrase "software factory," I pictured rows of programmers typing in sync like machines. The real idea is much more practical than that, and a lot more interesting.

A software factory is a setup that lets a team take code from a laptop to real users the same way every time. The steps are written down, automated, and checked by machines, so the process doesn't depend on one person who remembers how everything works.

The term got popular partly because of the US Air Force. In 2017 it set up a team called Kessel Run to build its own software the way tech companies do, and it described that team as a software factory. Other military units copied the model, and the idea has spread well beyond the military since then.

## Why bother?

Imagine a small team shipping an app. To release an update, one person builds it on their own machine, another runs a few tests by hand, and someone uploads it to the server late at night. This works fine until the person who knows the steps is on leave, or a test gets skipped because everyone is in a hurry.

A software factory fixes this by turning those steps into a pipeline. Every change goes through the same path, and a computer does the boring parts.

## What the pipeline looks like

In its simplest form, it looks something like this:

```
push code → build → run tests → security scan → deploy → monitor
```

Each step is a gate. If the tests fail, the change stops there and never reaches users. If the security scan finds a library with a known vulnerability, the same thing happens.

This is usually called CI/CD. CI stands for continuous integration, which means every change gets built and tested automatically. CD stands for continuous delivery, which means anything that passes the checks can be released quickly and safely.

## A tiny example

You don't need a big company to try this. GitHub has a free tool called GitHub Actions. If you save this file in a repo as `.github/workflows/ci.yml`, GitHub will run your Python tests every time you push code:

```yaml
name: ci
on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pytest
```

That's about a dozen lines, and it already means broken code can't slip in without someone noticing. Real factories add more steps on top, like building a Docker image, scanning dependencies and deploying to a cloud server. The basic idea stays the same.

## The other parts of a factory

The pipeline is the centre, but a couple of other pieces usually come with it.

One is templates. New projects start from a ready-made starter that already has tests, logging and the pipeline set up, so nobody builds that from scratch each time. Spotify built a tool called Backstage to manage this kind of thing and later made it open source.

Another is infrastructure as code. Instead of clicking around a cloud dashboard to create servers, teams describe their servers in files, often using a tool called Terraform. The servers can then be rebuilt exactly, and any change to them can be reviewed like normal code.

## How do you know it's working?

This was the part I found most useful. Google's DORA research team has studied software teams for years and picked out four numbers that separate strong teams from weak ones:

- **Deployment frequency:** how often you release to users.
- **Lead time for changes:** how long a change takes to go from a commit to production.
- **Change failure rate:** what share of releases cause a problem.
- **Time to restore:** how quickly you recover when something breaks.

The first two measure speed and the last two measure stability. What surprised me is that the best teams do well on both, so going fast doesn't have to mean breaking things. DORA added a fifth metric in 2024, called deployment rework rate, but the original four are still where most teams start.

## Where AI fits in

AI coding tools can now write code, write tests and even review pull requests. You might think that makes a pipeline less important. I think it makes it more important. If code gets written faster, more of it flows through the same pipeline, and the automated checks become the main thing standing between a mistake and real users.

It also raises questions a factory has to answer. Should AI-written code go through extra checks? Who is responsible when it breaks? How do you keep a record of what the AI changed? Nobody has fully settled these yet, and I want to write more about them later.

## Wrapping up

A software factory sounds like a big corporate idea. Underneath, it's a pipeline, a few templates, and four numbers to keep an eye on. Even a student project on GitHub can have a small version of one.

Data science adds its own twist to all this, because data and models keep changing in ways code doesn't. I wrote about that in [The Data Science Factory]({{ "/data-science-factory.html" | relative_url }}).

## References

1. DORA, [DORA's software delivery performance metrics](https://dora.dev/guides/dora-metrics-four-keys/)
2. MIT Mission Innovation, [Kessel Run: An Innovation Opportunity for the U.S. Air Force](https://innovation.mit.edu/assets/Kessel-Run.pdf) (2021)
3. [GitHub Actions documentation](https://docs.github.com/en/actions)
4. [Backstage](https://backstage.io)
5. [Terraform](https://developer.hashicorp.com/terraform)
