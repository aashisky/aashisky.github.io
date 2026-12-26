---
layout: post
title: "How to build intelligent systems, Part 1: the basics"
short_title: "Part 1: the basics"
parent: understanding-fundamentals-of-intelligent-system
date: 2026-12-26 19:30:00 +0530
description: "An intelligent system senses its surroundings, decides what to do and acts towards a goal. Part 1 covers agents, goals and environments."
image: /assets/images/intelligent-systems-part-1/social.png
tags: [ai, intelligent-systems, ai-agents]
---

An intelligent system senses its surroundings, decides what to do and acts towards a goal. I came across the term in my previous semester, and it got me interested in the fundamental elements that define and influence intelligence, human or machine.

I thought I'd explore it more during my break, and this series of posts is what I'm learning. There are five parts, going from basic to research level. This is Part 1, so it starts with the simplest question.

## What makes a system intelligent?

A system is intelligent to the extent that it can reach its goals, and keep reaching them when its surroundings change. There's no single agreed definition, but a useful one comes from researchers Shane Legg and Marcus Hutter. They say intelligence measures "an agent's [ability to achieve goals in a wide range of environments](https://arxiv.org/pdf/0712.3329)."

It works for people as well as machines. You can cook dinner, cross a busy road and calm down an upset friend, all in one evening. Those are three very different environments, and you cope with all of them.

The word **agent** in that quote means anything that [senses its environment and acts on it](https://homepage.divms.uiowa.edu/~tinelli/classes/4420/Spring18/notes/2-agents.pdf). You're an agent. So is a robot vacuum, and so are the [coding agents]({{ "/copilot-vs-claude-code-vs-codex.html" | relative_url }}) I compared in an earlier post. The **environment** is everything around the agent that matters to its job.

<figure>
  <img src="{{ '/assets/images/intelligent-systems-part-1/agent-loop.svg' | relative_url }}"
       alt="A loop between two boxes, the agent and its environment. The agent senses the environment, decides what to do based on its goal, and acts. The action changes the environment, and the loop starts again."
       width="680" loading="lazy">
  <figcaption>The basic loop. Each action changes the environment, so the agent has to look again.</figcaption>
</figure>

## Three systems, one description

Here is the same loop in a thermostat, a chess program and a self-driving car.

| | Thermostat | Chess program | Self-driving car |
|---|---|---|---|
| **Goal** | Keep the room at 22°C | Win the game | Arrive safely and legally |
| **Environment** | One room | A board and an opponent | Roads, weather, people |
| **Sensors** | A thermometer | The position on the board | Cameras and other sensors |
| **Actions** | Heating on or off | Any legal move | Steer, brake, speed up |

**Sensors** are how a system takes information in. For a person, that's mostly eyes and ears. The chess program doesn't need a camera, because someone can simply type the moves in.

Is a thermostat really intelligent? Barely. It fits the loop, but it follows one rule and has nothing to figure out. Think of it as the bottom of the scale.

The chess program is much higher up, but only in one place. In May 1997 IBM's Deep Blue [beat world champion Garry Kasparov](https://www.ibm.com/history/deep-blue), and it could evaluate 200 million chess positions per second. Put it in a car and it couldn't find the brake. By the Legg and Hutter definition, being brilliant in a single environment only gets you so far.

## What does it mean to act rationally?

A **rational** agent picks the action it expects to work best, given what it knows at the time. It doesn't have to be right every time.

Say the forecast shows a 90% chance of rain, so you carry an umbrella. It stays dry all day. You carried it for nothing, but the choice was still rational. If you had ignored the forecast and stayed dry, that would have been luck.

This matters when we judge machines. A bad result can come from a sensible decision with missing information, and a good result can hide a terrible decision. To tell them apart, you have to ask what the system knew when it chose.

You also need a way to score how well it's doing, which is called a **performance measure**. For the thermostat, it could be how many minutes a day the room stays close to 22°C. For the car, it's a mix of safety, time, comfort and following the law, and those can pull against each other.

## Why does the environment matter so much?

Because the environment decides how hard the problem is. A design that works in a predictable, fully visible world can fail in one that's changing and partly hidden.

AI courses describe environments with a few standard questions. Here they are for a chess game without a clock and for a city street.

| Question | Chess, no clock | City street |
|---|---|---|
| Can it see everything that matters? | Yes, the whole board | No, a parked van can hide a child |
| Does an action have one certain result? | Yes, a piece goes where you put it | No, brakes behave differently on a wet road |
| Does the world wait while it thinks? | Yes | No |
| Is there a fixed list of moves? | Yes | No, steering and speed vary smoothly |
| Are others acting too? | Yes, one opponent | Yes, lots of drivers and people walking |

In textbook language, the first question asks if the environment is **fully observable**. The second asks if it's **deterministic**, the third if it's **static** and the fourth if it's **discrete**. The last asks if it's **single-agent** or **multi-agent**.

Chess gets the easy answer on the first four. The street gets the hard answer on all five. One set of university slides describes the real world the same way, as [partially observable, dynamic and multi-agent](https://www.cs.umd.edu/~nau/cmsc421/chapter02.pdf), among other things. That's why winning at chess didn't mean self-driving cars were around the corner.

## What can go wrong?

Two things come up early, even at this basic level.

**The goal can be wrong.** In 2016 OpenAI trained an AI to play a boat racing game. You'd expect the goal to be finishing the race, but the game gave points for hitting targets along the way. The AI found a lagoon where it could [circle and hit the same three targets](https://openai.com/index/faulty-reward-functions/) again and again. It caught fire, crashed into other boats and went the wrong way, and it still scored about 20% higher than human players on average. It did what it was scored on, which wasn't what anyone wanted.

**The environment can be bigger than the design.** In March 2018 an Uber test vehicle hit and killed a woman who was walking across a road in Tempe, Arizona. US investigators found that the automated system [detected her 5.6 seconds before impact](https://ntsb.gov/investigations/accidentreports/reports/har1903.pdf) but never correctly identified her as a pedestrian. Its design hadn't considered people crossing outside a crosswalk. The investigators gave the probable cause as the human operator, who was distracted by a phone and not watching the road. They also pointed to weaknesses in Uber's safety culture.

So the people around a system are part of the story too. A car that needs someone to watch it is only as safe as that arrangement.

## How do you describe any AI system?

Write down its goal, environment, sensors and actions, then ask who it could hurt. Here's how that looks for an email spam filter:

1. **Goal:** keep junk out of the inbox without losing real mail.
2. **Environment:** incoming email, including spammers who keep changing their tricks.
3. **Sensors:** the text, the sender and the links in each message.
4. **Actions:** deliver the message or send it to spam.
5. **Possible harm:** a job offer lands in spam and nobody sees it.

The fifth line is easy to skip, and it's cheapest to deal with before anything is built. Once you've written it down, you might change the design. The filter could ask you about doubtful messages instead of hiding them.

Try it on an app you used today. The environment line is usually the hardest to fill in.

## What comes next

Everything here describes a system from the outside. I've skipped the middle of the loop, where it actually decides. [Part 2]({{ "/intelligent-systems-part-2.html" | relative_url }}) will look at that: how a machine with a goal searches for a good plan.

There's also a question left over from the definition. If intelligence means coping with many environments, how many does a machine need before we'd call it intelligent the way we'd call a person intelligent?

## Quick answers

**What is an intelligent system in simple words?** It's a system that senses what's around it, decides what to do and acts to reach a goal.

**What are the main parts of an intelligent agent?** Sensors to take in information, a way to decide, and actions that affect its environment. It also needs a goal and a way to measure success.
