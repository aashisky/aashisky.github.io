---
layout: post
title: "The Data Science Factory"
date: 2026-12-17 10:00:00 +0530
parent: software-factory
---

In my [last post]({{ "/software-factory.html" | relative_url }}) I wrote about the software factory, an assembly line that checks and releases code automatically. When I started reading about how this works for machine learning, I realised it gets a lot trickier.

## First, what's a model?

A normal program follows rules a person wrote. A machine learning **model** works differently. Instead of being given rules, it learns patterns from lots of examples. That collection of examples is called **data**.

A spam filter is a good example. Nobody writes a rule for every spam email. Instead, the model is shown thousands of emails labelled "spam" or "not spam," and it learns to tell them apart. The learning step is called **training**.

## Why it's trickier than normal software

With a normal program, the same code always gives you the same result. With a model, the result depends on the code and also on the data it learned from. Change the data and you get a different model, even if nobody touched the code.

That leads to three problems.

**The data keeps changing.** New examples come in, and old mistakes get fixed. If you don't keep a record of exactly which data trained a model, you can't explain how it was made or build it again later.

**Checking is about "good enough."** You can't check that a spam filter is perfect. Instead you check that it gets, say, 98% of emails right, and that it hasn't suddenly got worse.

**Models get worse on their own.** Spammers keep changing their tricks. A filter that worked well in January slowly starts missing spam by June, even though nobody changed it. This slow slide is called **drift**.

## The small box

In 2015, a group of engineers at Google wrote a well-known paper about this. It has a diagram with a tiny box in the middle labelled "ML Code," which is the learning part. Around it are much bigger boxes for everything else: collecting data, checking data, sending out predictions, and watching how the model behaves.

Their point was simple. The model is only a small part of the whole system. Most of the work, and most of the things that go wrong, sit in the parts around it.

## The assembly line for models

A data science factory is the same idea as a software factory, with a few extra stations:

1. **Collect** new data.
2. **Check** that the data looks right and nothing is missing or broken.
3. **Train** the model on it.
4. **Score** the model to see how often it gets things right.
5. **Save** it with a label, so you always know which version is which.
6. **Release** it so people can use it.
7. **Watch** it. When the score starts dropping, the line runs again with fresh data.

That last step is the big difference. A software release is mostly done once it ships. A model needs looking after for as long as it's in use.

## Three levels

Google describes three levels of how grown-up this setup can be. At the first level, everything is done by hand. Someone trains a model on their laptop and passes the file along. At the second level, retraining happens automatically when new data arrives. At the third, the whole assembly line itself is automated and checked, just like a software factory.

Most student projects sit at the first level, and that's completely fine. The useful part is knowing what the next step looks like.

## Why it matters

Models now help decide things that affect real people, like who gets a loan or which job applications get shortlisted. Sooner or later someone will ask how a model was trained and what data it learned from. A data science factory keeps a record of all of that, so the answer is easy to find.

## Wrapping up

The software factory is about getting code to people safely. The data science factory adds two more things to look after, the data and the model, and both keep changing even after you ship. Getting from "done by hand" to "retrains on its own" is a great first goal for anyone starting out.
