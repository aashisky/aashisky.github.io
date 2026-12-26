---
layout: post
title: "How to build intelligent systems, Part 4: uncertainty and ML"
short_title: "Part 4: uncertainty and ML"
parent: understanding-fundamentals-of-intelligent-system
date: 2026-12-25 19:33:00 +0530
description: "Machines handle uncertainty by turning belief into probability, and learn by adjusting those probabilities to fit data. Bayes to neural networks, explained."
image: /assets/images/intelligent-systems-part-4/social.png
tags: [ai, machine-learning, probability, intelligent-systems]
---

Machines handle uncertainty by giving each possibility a probability and updating it as evidence arrives. They learn by adjusting those probabilities until they fit past data. This is Part 4 of my series on [how to build intelligent systems]({{ "/intelligent-systems-part-1.html" | relative_url }}), and it covers both halves, plus the ways a learned model can fool you.

[Part 3]({{ "/intelligent-systems-part-3.html" | relative_url }}) was about facts and rules. Rules work well when you know what's true. A doctor looking at a test result usually doesn't. So I'll use one example all the way through, a clinic that has to decide who is ill.

## How do machines reason under uncertainty?

They start with a belief, look at evidence, and work out how much the evidence should move the belief. The rule for doing that is called **Bayes' rule**.

Say a disease affects 1 person in 1,000. A test always catches it, but it also wrongly flags 5% of healthy people. You test positive. How likely is it that you're ill?

When researchers put [a question like this to 61 people at a Boston-area hospital](https://pmc.ncbi.nlm.nih.gov/articles/PMC4955674), mostly doctors, the most common answer was 95%. Only 14 got it right. The answer is about 2%.

Counting people makes it easier to see. Out of 1,000 people, one is ill and tests positive. About 50 of the healthy ones test positive too. You're one of those 51.

<figure>
  <img src="{{ '/assets/images/intelligent-systems-part-4/one-in-51.svg' | relative_url }}"
       alt="A grid of 1,000 small squares, one per person. One is solid blue for ill and positive, 50 are outlined in blue for healthy but positive, and the remaining 949 are dark grey for healthy and negative."
       width="680" loading="lazy">
  <figcaption>Everyone with a blue square tested positive. Only the solid one is ill.</figcaption>
</figure>

Bayes' rule has three pieces:

- **Prior:** what you believed before the evidence. Here, 1 in 1,000.
- **Likelihood:** how well each explanation predicts the evidence. A positive test is certain if you're ill and has a 5% chance if you're not.
- **Posterior:** what you should believe afterwards. Here, about 2%.

There's a shorter way to do the sum. Write the prior as odds, 1 to 999. Then multiply by how much more likely the evidence is if you're ill, which is 100% divided by 5%, or 20. That number is called the **likelihood ratio**. You get 20 to 999, which is about 2%.

Now the odds can keep moving:

| Evidence so far | Odds of being ill | Probability |
|---|---|---|
| No test | 1 to 999 | 0.1% |
| One positive | 20 to 999 | 2% |
| Two positives | 400 to 999 | 29% |
| Three positives | 8,000 to 999 | 89% |

The prior matters as much as the test does. In a specialist clinic where 1 patient in 10 has the disease, a single positive already means 69%. It's the same test with the same result, and the right conclusion is completely different.

### What is a Bayesian network?

That table hides an assumption. Multiplying by 20 each time is only fair if the tests make their mistakes independently. If your sample was mixed up with someone else's, running it three times gives you the same wrong answer three times.

A **Bayesian network** makes that kind of assumption visible. It's a diagram where each circle is something uncertain and each arrow means "directly affects". Judea Pearl, who won the 2011 Turing Award, [is credited with inventing them](https://amturing.acm.org/award_recipient/pearl_2658896).

<figure>
  <img src="{{ '/assets/images/intelligent-systems-part-4/bayes-net.svg' | relative_url }}"
       alt="Four circles. Ill and sample mixed up are at the top. Both have arrows to test A and to test B at the bottom."
       width="680" loading="lazy">
  <figcaption>Both tests depend on the patient and on the sample, so two positives aren't two separate pieces of proof.</figcaption>
</figure>

The arrows do two jobs.

**They shrink the problem.** Describing 20 yes-or-no variables with no structure takes 1,048,575 probabilities, one for every combination except the last. If each variable depends directly on at most three others, 160 numbers are enough.

**They let evidence flow both ways.** Suppose both tests are positive, then the lab calls to say the samples were swapped. Your belief that the patient is ill should fall, even though nobody has examined the patient again. This is called **explaining away**. It's awkward to write as if-then rules, because learning about one cause changes your mind about another.

The catch is computing time. Exact answers in a general Bayesian network are [NP-hard](https://lips.cs.princeton.edu/complexity-of-inference-in-bayes-nets), meaning no known method stays fast on every large network. Even guaranteed approximations are hard in the worst case. Real systems keep the network simple, or estimate by random sampling and accept some error.

### From belief to decision

A probability doesn't tell you what to do. For that you also need to know what each mistake costs.

**Expected utility** means scoring every possible outcome, weighting each score by its probability, and picking the action with the best total. Suppose missing an ill patient is nine times as bad as treating a healthy one. Then you should treat whenever the chance of illness is above 1 in 10, because 1 ÷ (1 + 9) is 10%.

So after one positive test, at 2%, you don't treat. After two independent positives, at 29%, you do. If missing the illness were 99 times as bad, the line would drop to 1% and one positive would be enough.

The evidence is the same in both cases. Only the values changed, and those came from a person. It also tells you when another test is worth paying for, which is only when its result could change what you do.

## What if nobody knows the probabilities?

Then the machine estimates them from examples. That's **machine learning**.

I handed you the 5% and the 1 in 1,000. In real life there might be 200 measurements per patient and no expert who can say how they combine. So you collect past patients whose outcomes are known, and let the system find a pattern that predicts them.

There are three broad ways to learn:

- **Supervised learning:** the examples come with answers. These scans were ill, these were healthy.
- **Unsupervised learning:** there are no answers, and the system looks for structure, such as groups of similar patients.
- **Reinforcement learning:** the system acts, gets a reward or a penalty, and improves by trial and error.

### How a neural network learns

A **neural network** is many layers of simple sums. Each layer takes numbers in, multiplies them by adjustable **weights**, adds them up, bends the result a little and passes it on. Without the bending, all those layers would collapse into one big sum.

Training is a loop:

1. Show it an example and get a probability, such as "90% ill".
2. Measure how wrong that was. This score is the **loss**.
3. Work out which direction to nudge each weight to lower the loss. This step is called **backpropagation**.
4. Nudge them all slightly, and repeat with the next examples.

This is **subsymbolic** AI. In a rule-based system you can point at the line that says "if fever and cough, then test". In a neural network, what it has learned is spread across thousands or billions of weights, and a single weight usually means nothing by itself.

### Where the two halves meet

Probability and neural networks are often taught as separate subjects. The maths underneath is shared.

The usual loss for a classifier is the negative logarithm of the probability it gave to the right answer. Giving the truth 90% costs about 0.1. Giving it 1% costs about 4.6. Being confidently wrong is punished hard. Lowering that loss is the same as finding the weights that make the data you saw most likely, which statisticians call **maximum likelihood**.

The prior comes back too. A common trick called **weight decay** adds a penalty for large weights. Seen through Bayes' rule, that penalty [is a prior](https://www.cs.princeton.edu/courses/archive/spring16/cos495/slides/DL_lecture3_regularization_I.pdf), a starting belief that weights are probably small. So training with weight decay is a search for the single most believable set of weights.

"Single" is the weak spot. A full Bayesian approach would keep every plausible set of weights and let them vote. With one set, the network can't easily tell you how unsure it is about itself.

Researchers split uncertainty into [two kinds](https://arxiv.org/abs/1910.09457). **Aleatoric** uncertainty is randomness in the world, like a coin toss, and more data won't remove it. **Epistemic** uncertainty is the model's own ignorance, and more data can shrink it. A patient with borderline symptoms is the first kind. A patient unlike anyone in the training data is the second. Both might come out as "60% ill", and they call for different actions.

## What goes wrong when machines learn from data?

Four things, mostly. A model can memorise, be overconfident, learn the wrong target, or be right for reasons nobody can see. Good accuracy can hide all of them.

### Overfitting

**Overfitting** is when a model learns the examples instead of the pattern, like a student who memorises last year's paper.

Large networks can do this completely. In a well-known 2016 experiment, researchers [gave image networks random labels](https://arxiv.org/abs/1611.03530), so there was no pattern to find. The networks still reached zero training error. On new images they did no better than chance.

So a perfect training score proves very little. You have to test on data the model has never seen. For a clinic, that should mean different patients, and ideally a different hospital and a later year.

### Poor calibration

A model is **calibrated** when its confidence matches reality. Of all the patients it calls "80% ill", about 80 in 100 should be ill.

Accuracy and calibration are separate things. A 2017 study found that [modern neural networks were often badly calibrated](https://arxiv.org/abs/1706.04599). A 110-layer network was more accurate than an old 5-layer one, and much too sure of itself. This breaks the decision step from earlier. If "29%" really means 5%, you treat people you shouldn't.

The same study found a cheap fix called **temperature scaling**. You divide the network's raw scores by one number, chosen on held-out data, before turning them into probabilities. That adjusts the confidence without changing which answer comes out on top.

It doesn't last forever, though. Move the model from a general clinic to a specialist one and the prior changes, just as it did with the blood test. The probabilities need checking again.

Chatbots have a version of this problem. A 2025 paper argues that language models make things up partly because [most tests reward guessing](https://arxiv.org/abs/2509.04664). If "I don't know" scores zero and a wrong answer costs nothing, a confident guess is always the better bet. That's expected utility again, with badly chosen scores.

### Bias

Bias can come from unbalanced data, but it can also come from what you asked the model to predict.

A 2019 study in *Science* looked at a widely used algorithm that picked patients for extra care. It [predicted healthcare costs, not illness](https://pubmed.ncbi.nlm.nih.gov/31649194/). Less money was spent on Black patients with the same needs, so the algorithm scored them as healthier than they were. The authors estimated that fixing this would raise the share of Black patients getting extra help from 17.7% to 46.5%.

Better learning wouldn't have helped, because the model was learning the wrong thing well.

There's a harder result underneath. You might want risk scores to mean the same thing in every group. You might also want ill people to get the same average score in every group, and healthy people too. A 2016 paper proved that [you can't have all three](https://arxiv.org/abs/1609.05807) unless prediction is perfect or the groups have equal rates of illness. Someone has to choose which one to give up.

### Accurate but hard to explain

In the 1990s, researchers trained models to predict which pneumonia patients were at high risk. The neural networks were the most accurate. A simpler rule-based system trained on the same data then turned up something odd. It had learned that [asthma lowers the risk](https://people.dbmi.columbia.edu/noemie/papers/15kdd.pdf).

The pattern was real. Patients with asthma were usually sent straight to intensive care, and that extra care lowered their risk. A model that used the pattern to send them home could have been dangerous.

The team chose a simpler, less accurate model for real patients. They could spot the asthma problem in the rules, but they couldn't tell what else the neural network had picked up.

Test data wouldn't have caught it either, since the same pattern was in there too. The model predicted what happens under current care. The clinic needed to know what would happen if care changed. That's a question about cause, and patterns alone don't answer it.

### What to check before trusting a model

| Problem | Question to ask | A first check |
|---|---|---|
| Overfitting | Does it work on new cases? | Test on another place and a later time |
| Poor calibration | Does 80% mean 80%? | Compare confidence with real outcomes |
| Bias | Is the target what we care about? | Compare errors and scores by group |
| Hard to explain | What is it relying on? | Try a readable model on the same data |

## Quick answers

**What is the difference between probabilistic AI and machine learning?** Probabilistic AI is about reasoning with uncertain beliefs. Machine learning is about getting those beliefs, or any other pattern, from data. Many systems do both.

**Is a neural network's confidence score a real probability?** Not automatically. It's a number between 0 and 1 that has to be checked against real outcomes first.

**What does subsymbolic AI mean?** It's AI where knowledge is stored as numbers spread across a model, instead of as rules and facts a person can read.

## What comes next

Rules can be read and checked, but someone has to write them. Learned models find their own patterns, but they're hard to read. The clinic would like both: a system that learns from thousands of patients and can still say why it's worried about this one.

Whether the two can really be combined, and kept safe, is the question for [Part 5]({{ "/intelligent-systems-part-5.html" | relative_url }}).
