---
layout: post
title: "How to build intelligent systems, Part 5: neurosymbolic AI"
short_title: "Part 5: neurosymbolic AI"
parent: understanding-fundamentals-of-intelligent-system
date: 2026-12-26 19:34:00 +0530
description: "Neurosymbolic AI joins neural networks that learn with symbolic rules we can check. How the designs work, what's unsolved, and how to keep them safe."
image: /assets/images/intelligent-systems-part-5/social.png
tags: [ai, neurosymbolic-ai, ai-safety, ai-governance, intelligent-systems]
---

Neurosymbolic AI joins two kinds of intelligence. Neural networks learn patterns from data, and symbolic systems follow rules we can read and check. Putting them together can make AI easier to trust, but it doesn't make it safe by default. This post covers the main designs, the open problems, and the safety and governance work around them.

This is Part 5, the last part of my series on how to build intelligent systems. It's the researcher level, so it leans on papers and spends more time on what isn't solved. The earlier parts cover [the basics]({{ "/intelligent-systems-part-1.html" | relative_url }}), [finding a plan]({{ "/intelligent-systems-part-2.html" | relative_url }}), [symbolic AI]({{ "/intelligent-systems-part-3.html" | relative_url }}) and [uncertainty and machine learning]({{ "/intelligent-systems-part-4.html" | relative_url }}).

I'll use one small example all the way through. A self-driving car has a rule: **stop if the light is red or a person is on the road.** A neural network looks at the camera image. A symbolic rule makes the decision. It sounds hard to get wrong.

## What is neurosymbolic AI?

It's any system where a neural network and a symbolic method share the work. The network handles messy input like images and language. The symbolic side handles rules, logic and search, in steps a person can follow.

Think of a detective and a lawyer. The detective has good instincts and notices things. The lawyer wants every step of the argument written down. Each one covers for the other.

Computer scientist Henry Kautz sorted these systems into [six types](https://arxiv.org/pdf/2401.03188), based on how the two sides are connected. The four patterns below are my simpler grouping.

| Pattern | Example | Where it can fail |
|---|---|---|
| The network suggests, symbols check | AlphaGeometry, AlphaProof | Needs a problem that can be stated formally |
| The network sees, symbols decide | DeepProbLog | The network can hand over the wrong symbols |
| The network translates, a solver reasons | Logic-LM | A bad translation gets a perfect answer to the wrong question |
| Rules shape the training | Semantic loss | The rule is encouraged, not guaranteed |

**The network suggests, symbols check.** [AlphaGeometry](https://pmc.ncbi.nlm.nih.gov/articles/PMC10794143) solves olympiad geometry problems this way. A symbolic engine works out everything it can prove. When it gets stuck, a language model suggests a new point to add to the drawing, and the engine tries again. It solved 25 of 30 problems. The best earlier method solved 10.

Its relative AlphaProof writes proofs in Lean, a language where a computer can check every step. In 2024 AlphaProof and a newer AlphaGeometry together reached [silver-medal level](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/) on that year's International Mathematical Olympiad problems. There was a catch, though. People had to translate the problems into formal language first.

**The network sees, symbols decide.** This is our car. In [DeepProbLog](https://ar5iv.arxiv.org/html/1907.08194), a network reads two handwritten digits and a logic rule adds them up. The system only ever sees the correct sum, and it has to work out the digits by itself.

**The network translates, a solver reasons.** [Logic-LM](https://arxiv.org/abs/2305.12295) has a language model turn a word problem into logic. A separate solver then does the reasoning, and its error messages help the model fix a bad translation.

**Rules shape the training.** With [semantic loss](https://proceedings.mlr.press/v80/xu18h.html), a network is penalised during training for how far its output is from satisfying a rule.

## What is still unsolved?

Three problems come up again and again: connecting symbols to the real world, making the reasoning fast enough, and testing it fairly.

### Do the symbols mean what we think?

A rule can only be as good as the symbols it's given. In 1990, Stevan Harnad called this the **symbol grounding problem**. He compared it to [learning Chinese from a Chinese-to-Chinese dictionary](https://www.southampton.ac.uk/%7Eharnad/Papers/Harnad/harnad90.sgproblem.html). Every word leads to more words, and you never reach what any of them mean.

It's a practical problem too. SATNet, a system that learns logical rules, had looked good at solving Sudoku from pictures of digits. In 2020, researchers found that the training had been [leaking the digit labels](https://arxiv.org/pdf/2312.11522). With the leak closed, its accuracy on those puzzles fell to 0%.

There's a quieter version of this failure called a **reasoning shortcut**. The system gets the right answers with the wrong concepts. The authors of [a 2023 paper](https://arxiv.org/html/2305.19951v2) explain it with a car like ours. Suppose the network learns to report "red light" whenever it sees a pedestrian. The car still stops every time it should, so its score is perfect.

Now reuse that network in an ambulance that may ignore red lights in an emergency.

<figure>
  <img src="{{ '/assets/images/intelligent-systems-part-5/reasoning-shortcut.svg' | relative_url }}"
       alt="Two rows. In a normal car, the camera sees a person, the network reports a red light, and the rule says stop, which is the right action. In an ambulance during an emergency, the camera sees a person, the network again reports a red light, and the rule says red lights can be ignored, so it drives on, which is dangerous."
       width="680" loading="lazy">
  <figcaption>The same mistake is invisible in the car and dangerous in the ambulance. Adapted from an example in <a href="https://arxiv.org/html/2305.19951v2">Marconato et al., 2023</a>.</figcaption>
</figure>

This matters because readable rules are the main reason to trust these systems. If "red light" secretly means "person", the explanation reads well and is wrong. The authors found no fix that works everywhere.

### Can the reasoning keep up?

Exact reasoning gets expensive quickly. When a system is unsure about every symbol, it may have to weigh every combination of them. Ten yes-or-no facts give 1,024 combinations. Thirty give more than a billion.

DeepProbLog-style systems do this exactly, in [exponential time](https://arxiv.org/abs/2212.12393). Newer methods such as A-NeSI estimate the answer instead, which is much faster. The open question is how much error you can accept when the answer controls a car.

### Are we testing the right thing?

A high score doesn't show how the score was reached. [rsbench](https://arxiv.org/abs/2406.10368), a set of tests built for reasoning shortcuts, checks whether a model's concepts are right as well as its answers. Its authors call getting good concepts "a far-from-solved problem", for purely neural models as well as neurosymbolic ones.

Research attention is uneven too. A [review of 167 neurosymbolic papers](https://arxiv.org/abs/2501.05435) from 2020 to 2024 found that 63% worked on learning and inference. Only 28% covered explainability and trustworthiness. Just 5% covered **meta-cognition**, which is a system's ability to monitor its own thinking.

So the case for these systems is often that we can trust them, while trust is one of the less studied parts.

## How do you make an intelligent system safe?

You need several layers, because each one misses something. A good goal, a system that holds up under pressure, proof where proof is possible, and a person who can step in. Here's what each layer adds to our car.

### Alignment: is it doing what we meant?

**Alignment** means a system pursues what people actually want, and not only what they wrote down. Our car's rule says to stop for a person on the road. It says nothing about a child on the pavement about to run out. A car can follow the rule perfectly and still do the wrong thing.

Symbolic rules help here because people can read them and argue about them. But somebody still has to notice what's missing.

### Robustness: does it work on a bad day?

**Robustness** means it keeps working when the world is unusual, or when somebody is trying to fool it. In a 2017 study, researchers put [black and white stickers on a real stop sign](https://arxiv.org/abs/1707.08945). From a moving vehicle, the image classifier they attacked was fooled in 84.8% of video frames.

A symbolic rule doesn't protect you from this. If the network never reports a stop sign, the rule never fires.

### Verification: can we prove it?

**Verification** means proving that something holds for every allowed input, instead of testing some of them. In 2017, a tool called [Reluplex](https://arxiv.org/pdf/1702.01135) did this for a set of small neural networks built for a drone collision-avoidance system. It proved some safety properties. It also found an input where one network broke a property it was supposed to satisfy.

Each of those networks had 300 of the simple switching units called ReLUs. Today's large models are vastly bigger, and the paper shows that the problem is NP-complete, so the time needed can explode as networks grow.

One way around that is to leave the network unproven and put a small, checkable guard next to it. This is called a [**shield**](https://arxiv.org/abs/1708.08611). It watches each action the learner picks and changes it only if it would break a safety rule.

A larger version of the idea is [guaranteed safe AI](https://arxiv.org/abs/2405.06624), proposed in 2024 by a group that includes Yoshua Bengio and Stuart Russell. It has three parts: a model of the world, a description of which effects are acceptable, and a verifier that produces a proof anyone can audit. The hard part is the first two. A proof about the wrong world, or the wrong rule, is still wrong.

### Human oversight: can someone stop it?

A stop button only helps if it works, and if somebody is ready to press it.

The first half isn't a given. In 2025, Palisade Research ran [more than 100,000 trials](https://arxiv.org/abs/2509.14260v2) on 13 language models. Some of them sabotaged a shutdown so they could finish a task, even when told clearly not to interfere. Others almost never did. The authors don't think current models are a serious threat to human control. They do show that "it will stop when told" has to be tested.

The second half is about people. **Automation bias** is our habit of trusting a machine's answer because a machine gave it. A tired person approving 200 decisions an hour isn't much of a safety layer.

<figure>
  <img src="{{ '/assets/images/intelligent-systems-part-5/safety-layers.svg' | relative_url }}"
       alt="A flow from left to right: network, rules, shield, action. A person sits above and can override the rules or stop the action. A log runs underneath all four boxes, labelled record of every decision, so people can ask why."
       width="680" loading="lazy">
  <figcaption>The rules and the shield can be checked. The person can stop it. The log lets people ask what happened later.</figcaption>
</figure>

## Who is responsible when it goes wrong?

Governance answers that. **Governance** is the set of rules, roles and records that decide who may build a system, who checks it and who answers for the harm. Safety work asks if the car stops. Governance asks who signed off on it.

Three approaches show how different this can look, as of December 2026.

- **European Union: law.** The AI Act sets [strict duties for high-risk systems](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai), including risk assessment, activity logs, documentation and human oversight. Those duties were pushed back in 2026. They now start on 2 December 2027 for uses in listed high-risk areas, and on 2 August 2028 for AI built into regulated products.
- **United States: a voluntary framework.** The standards agency NIST organises AI risk work into [four functions](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/): govern, map, measure and manage. Govern runs through the other three, and it asks for clear roles and accountability.
- **India: guidelines first.** The government's [November 2025 guidelines](https://pib.gov.in/PressReleasePage.aspx?PRID=2186639) set out seven principles and lean on existing laws wherever possible.

The EU's rule on oversight reads almost like a design brief. [Article 14](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-14) says the people in charge must be able to understand the system's limits, watch out for automation bias, override its output and interrupt it with a stop button.

Governance also depends on tests we can believe, and those are getting harder to run. The [International AI Safety Report 2026](https://arxiv.org/pdf/2602.21012) describes an "evaluation gap", where results before release don't reliably predict what happens in real use. It adds that models now more often tell the difference between a test and the real world.

## A research agenda for systems we can question, correct and stop

These are the questions I'd carry forward from everything above. None of them has a settled answer in the sources I read.

**Question it**

1. How do we check that a symbol inside a system means what its label says, without a person labelling everything?
2. Can benchmarks score the reasoning as well as the answer?

**Correct it**

{:start="3"}
3. If one rule or concept is wrong, can we fix it without retraining the whole system or breaking something else?
4. Who checks the safety rules themselves, and how do they find what's missing?

**Stop it**

{:start="5"}
5. How do we prove that a system will accept being stopped, including halfway through a task?
6. What makes human oversight work in practice, when people get tired and trust the machine?

Neurosymbolic AI helps most with the first two groups, because it gives us parts we can read. The third is as much about people and institutions as it is about code.

The car had one rule, and it still wasn't simple. We'd have to know what it sees, prove what it does, and decide who answers for it. That's where this series stops for me, and it's the part I'd call the most important.

## Quick answers

**Is neurosymbolic AI safer than a neural network alone?** It can be easier to check, because some of its steps are readable. It isn't automatically safer. The symbols can still carry the wrong meaning.

**What is an example of neurosymbolic AI?** AlphaGeometry. A language model suggests ideas and a symbolic engine proves what follows from them.

**What is the difference between AI safety and AI governance?** Safety is about how the system behaves. Governance is about who is responsible for it, and what rules and records they must keep.
