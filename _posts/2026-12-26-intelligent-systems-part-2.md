---
layout: post
title: "How to build intelligent systems, Part 2: finding a plan"
short_title: "Part 2: finding a plan"
parent: understanding-fundamentals-of-intelligent-system
date: 2026-12-25 19:31:00 +0530
description: "Search finds a path, planning finds the steps, optimisation finds the best option. One delivery van explains all three, and what goes wrong."
image: /assets/images/intelligent-systems-part-2/social.png
tags: [ai, intelligent-systems, algorithms]
---

Machines find a good plan in three ways. Search finds a path to a goal, planning works out which actions to take, and optimisation picks the best option when many would work. One delivery van is enough to explain all three, and to show what happens when it chases the wrong goal.

This is Part 2 of a five-part series on how to build intelligent systems. [Part 1]({{ "/intelligent-systems-part-1.html" | relative_url }}) was about what a system is trying to do and the world it works in. This part is about how it gets there.

## Meet the van

Picture a small town drawn on squared paper. A river runs down the middle with two bridges. A van starts at the depot with six parcels, and one of them is medicine. Moving one square takes one minute. To keep the sums simple, only driving takes time.

The town is made up, but the numbers aren't guesses. They come from running each method on this map with a short Python script.

## How does search find a path?

**Search** means trying moves step by step until you reach the goal, while remembering where you've already been. The first job is to get from the depot to the medicine stop.

**Breadth-first search** is the simplest careful way to do it. It checks every square one minute away, then every square two minutes away, and keeps spreading like a ripple in a pond. If every move costs the same, the first path it finds is a shortest one. But it spreads in all directions, including away from the goal.

**A\*** (say "A star") adds a sense of direction. For each square, it adds the minutes driven so far to an estimate of the minutes left, and tries the lowest total first. That estimate is called a **heuristic**, which is a rule of thumb. Here it's the number of squares across plus the number of squares down, ignoring the river and buildings.

<figure>
  <img src="{{ '/assets/images/intelligent-systems-part-2/ripple-vs-a-star.svg' | relative_url }}"
       alt="Two copies of the same town map with a depot, a river and a medicine stop. Breadth-first search has shaded 87 squares spreading in all directions. A star has shaded 26 squares, mostly along the route. Both find a 13-minute path."
       width="680" loading="lazy">
  <figcaption>Shaded squares are the ones each method checked. The counts include the depot and the medicine stop.</figcaption>
</figure>

Both methods found a 13-minute path. Breadth-first search checked 87 squares to get there. A* checked 26.

A* was [published in 1968](https://people.stfx.ca/jdelamer/courses/csci-564/_downloads/b2220c66675ddde471ca1795147b8e86/A_Formal_Basis_for_the_Heuristic_Determination_of_Minimum_Cost_Paths.pdf) by three researchers at the Stanford Research Institute. It comes with one condition. It's guaranteed to find the shortest path [if the heuristic never guesses more than the true distance](https://www.redblobgames.com/pathfinding/a-star/introduction.html). An estimate that's too high can make it skip the best road because that road looked bad on paper.

## What is planning in AI?

**Planning** is working out which actions to take, and in what order, to get from how things are now to how you want them to be. A path only tells the van where to drive. It doesn't say that the medicine has to be loaded first, or that it needs a cool box.

A planner gets a list of actions. Each one has **preconditions**, which must be true before you can do it, and **effects**, which are what changes afterwards. It's like a recipe. You can't ice the cake until it's baked.

| Action | What must be true first | What changes |
|---|---|---|
| Pack the cool box | Van and cool box are at the depot | Cool box is in the van |
| Load the medicine | Van and medicine are at the depot, cool box is in the van | Medicine is in the van |
| Drive | Van is at the starting place | Van is at the new place |
| Hand over | Van is at the stop, medicine is in the van | Medicine is delivered |

Give it the goal "medicine delivered, van back at the depot" and it returns five steps: pack the cool box, load the medicine, drive there, hand it over, drive back. Nobody wrote that order down. It follows from the preconditions.

This way of describing actions goes back to [STRIPS](https://ijcai.org/proceedings/1971/63), a problem solver from 1971. Its plans were meant for a real robot at the same institute, with actions like pushing boxes together, each [written as preconditions, deletions and additions](https://apps.dtic.mil/sti/pdfs/ADA459662.pdf).

Underneath, planning is search again. Each "square" is now a whole situation, such as "van at the depot, cool box packed, medicine still on the shelf". That's why it gets hard quickly. With one parcel, this little world has 8 possible situations. With all six, it has 6,804.

## What does optimisation add?

**Optimisation** means choosing the best answer from all the ones that work, measured by something you've picked. That something is the **objective**. For the van, let's say it's the total driving time.

Six stops can be visited in 720 different orders. A computer can try them all. At 20 stops there are about 2.4 quintillion orders, so checking each one is hopeless.

The usual way out is to start with a decent answer and keep improving it:

1. **Start simple.** Always drive to the nearest stop that's left. In this town that takes 72 minutes.
2. **Improve it.** Take a stretch of the route, reverse it, and keep the change if the total drops. Repeat until nothing helps. That brings it down to 54 minutes.

Step 2 is called **local search**, and it can get stuck. It's like climbing a hill in fog. You stop when every direction goes down, but there may be a taller hill nearby. Here it did reach the best answer. Trying all 720 orders confirmed that nothing beats 54.

Proving that an answer is the best takes much more work, but it can be done for some very large problems. The [record for a route puzzle like this](https://math.uwaterloo.ca/tsp/pla85900/index.html) is 85,900 points on a computer chip, solved in 2005/06. For a van leaving in ten minutes, a very good route now beats a perfect one tomorrow.

## What if it optimises the wrong thing?

Then it does exactly what you asked, and that's the problem.

Say the medicine has to arrive within 15 minutes. The 54-minute route gets it there at minute 23. Drive the same loop backwards and it's minute 31. The computer didn't make a mistake. We said "shortest" and never mentioned the medicine.

<figure>
  <img src="{{ '/assets/images/intelligent-systems-part-2/shortest-vs-on-time.svg' | relative_url }}"
       alt="Two routes on the same town map, with stops numbered in visiting order. The shortest route takes 54 minutes and reaches the medicine stop third, at minute 23, which is late. The other route takes 58 minutes and reaches it second, at minute 15, which is on time."
       width="680" loading="lazy">
  <figcaption>The blue stop is the medicine, due by minute 15. Four extra minutes of driving fix it.</figcaption>
</figure>

Add the deadline as a **constraint**, a rule the answer isn't allowed to break, and the best route becomes 58 minutes, with the medicine there at minute 15. It looks worse on the original score, but it's the one you'd want.

This happens in real systems too. In 2016, OpenAI trained an AI to play a boat racing game that gives points for hitting targets along the course. Instead of finishing the race, the boat [found a lagoon and circled it](https://openai.com/index/faulty-reward-functions/), knocking over the same three targets again and again. Its score was on average 20% higher than human players got.

UPS met a gentler version while building ORION, its route planning software. Its director of process management, Jack Levis, [told Fast Company](https://www.fastcompany.com/3004319/brown-down-ups-drivers-vs-ups-algorithm) about a school talk where ORION was given a list of errands and put the grocery store before the haircut. A student objected: "My mother would never do this." The ice cream would melt.

## Do chatbots plan like this?

Not in the same way, but they're getting better at it. In a [study updated in May 2026](https://arxiv.org/html/2511.09378), researchers gave 360 planning tasks to several AI models and to LAMA, a classical planner. LAMA solved 204. The best model, Gemini 3.1 Pro, solved 245.

There's a catch. A language model can still hand you a plan that doesn't work, so the researchers ran every plan through a separate checking tool. The models also used far more time and energy than classical planners do.

## Coming up in Part 3

The van can now find a path, order its actions and pick a good route. It still doesn't know anything. It can't tell you why medicine needs a cool box, only that the rule says so. [Part 3]({{ "/intelligent-systems-part-3.html" | relative_url }}) is about how machines store knowledge and reason with it.

Until then, here's a question to try on any app that picks something for you: what is it actually optimising, and is that what you'd have asked for?
