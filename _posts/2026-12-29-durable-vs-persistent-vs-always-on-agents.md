---
layout: post
title: "Durable vs persistent vs always-on AI agents"
date: 2026-12-29 17:49:00 +0530
description: "A durable agent survives crashes, a persistent agent remembers you, and an always-on agent starts work by itself. Here's the difference, with examples."
image: /assets/images/durable-vs-persistent-vs-always-on-agents/social.png
tags: [ai, ai-agents]
---

A durable agent finishes its job even if something crashes. A persistent agent remembers you from one job to the next. An always-on agent starts work without being asked. The three get mixed up because they all "keep going" in some way. Here's how to tell them apart, using one trip to Goa.

## What goes wrong with a basic agent?

An **AI agent** is a language model that works in a loop. It picks a step, uses a tool, looks at the result and picks the next step. Say you ask one to plan your Goa trip. It searches for trains, books a ticket, finds a hotel and sends you the plan.

A basic agent has three weak spots:

- If the program crashes halfway, the work is lost.
- When the job ends, it forgets you.
- It does nothing until you type something.

Each of the three terms fixes one of these.

<figure>
  <img src="{{ '/assets/images/durable-vs-persistent-vs-always-on-agents/three-agents.svg' | relative_url }}"
       alt="Three rows. Durable: find train, book train, a crash, then the agent resumes at book hotel and sends the plan. Persistent: a January trip saves notes saying vegetarian and lower berth, and the March trip uses them. Always-on: the agent is asleep, wakes when a train is cancelled at 2 am, messages you and sleeps again."
       width="680" loading="lazy">
  <figcaption>The same travel agent, fixed in three different ways.</figcaption>
</figure>

## What is a durable agent?

A durable agent saves its progress after every step, so a crash doesn't send it back to the start. It picks up from the last finished step.

You've seen this in a video game with save points. If your phone dies in level 7, you don't replay levels 1 to 6.

Back to Goa. The agent has booked your train and is about to book the hotel when its server restarts. A basic agent would begin again, and might buy a second train ticket. A durable one checks its record, sees "train booked", and moves on to the hotel.

The method underneath is called **durable execution**. The saved points are called **checkpoints**. Inngest, a company that sells this kind of tool, [explains it](https://www.inngest.com/docs/learn/durable-agents) this way: finished steps hand back their saved results, and only the failed step runs again. The same trick helps with waiting. If the agent needs your yes before paying, it can switch off for two days and continue when you reply.

**A real example:** Replit Agent, which builds apps from plain instructions. It launched in September 2024 and ran into memory limits, AI model outages and failed tool calls. Replit then [moved it to Temporal](https://temporal.io/resources/case-studies/replit-uses-temporal-to-power-replit-agent-reliably-at-scale), a durable execution system, where every agent gets its own tracked workflow. It can also pause until the user agrees to something. This is Temporal's own customer story, so expect it to be flattering.

**The catch:** saving steps doesn't cover everything. Suppose the crash comes after the ticket is bought but before "train booked" is saved. The agent will try to buy it again. The usual fix is an **idempotency key**, a unique ID sent with the request so that a repeat is recognised. Stripe [offers this for payments](https://docs.stripe.com/api/idempotent_requests), to stop the same operation from happening twice.

## What is a persistent agent?

A persistent agent keeps its memory and its role after a job ends. The next time you come back, it already knows you.

Think of a neighbourhood tailor who keeps your measurements in a notebook. You visit in January, then again in March, and he doesn't measure you from scratch. He also hasn't been standing at the counter the whole time. The notebook is what lasted.

For our travel agent, the notebook might say "vegetarian, prefers a lower berth, travels from Delhi". In March you only have to say "plan a trip to Jaipur".

Persistent sounds like "always running", but it isn't. NICE, which makes customer service software, [says these agents](https://www.nice.com/long-horizon-ai-agents/persistent-ai-agents) stay the same across sessions while the program itself can be switched off in between.

**A real example:** memory in ChatGPT. When it's on, it [carries useful details from past chats](https://help.openai.com/en/articles/8590148-memory-faq) into new ones, so you repeat yourself less. You can delete those memories or turn the feature off.

**The catch:** notes go out of date. If you've moved to Pune and the notebook still says Delhi, the agent will confidently book the wrong train. A persistent agent needs a way for you to see, correct and delete what it remembers.

## What is an always-on agent?

An always-on agent can start work without a message from you. Something else wakes it up, such as a timer, a new email or an alert. That something is called a **trigger**.

Picture a night receptionist at a small hotel. He may be dozing at the desk, but when the bell rings at 2 am, he gets up and deals with it.

Now your Goa train is cancelled at 2 am. A persistent agent knows you like a lower berth, but it says nothing until you open the app. An always-on agent gets the cancellation alert, looks for other trains and has a message waiting when you wake up.

The name is a little misleading, because "always on" doesn't mean always running. In [Anthropic's guide from November 2026](https://claude.com/blog/building-always-on-agents), "the agent spends most of its time asleep". It wakes up, does a bit of work and sleeps again.

**Two real examples:**

- **Cursor Automations**, launched in March 2026 for software teams. When an outage alert comes in, [an agent reads the logs](https://cursor.com/blog/automations), checks recent code changes and messages the engineer on duty with a suggested fix.
- **OpenAI's dots**, announced in September 2026. You give one a goal and it [keeps working in the background](https://techcrunch.com/2026/09/29/openai-launches-dots-its-bubbly-agentic-avatar/). One suggested use is watching customer feedback and fixing bugs as they're reported.

**The catch:** it acts when nobody is looking. Finding another train at 2 am is helpful. Paying for one without asking may not be. You have to decide in advance what it can do alone and what needs your yes. Each wake-up that uses the AI model also costs money, even when there turns out to be nothing to do.

## Durable vs persistent vs always-on: the difference

| | Durable | Persistent | Always-on |
|---|---|---|---|
| **Question it answers** | Will the job finish? | Will it know me next time? | Who starts the work? |
| **What it needs** | Saved steps | Saved memory | A trigger |
| **Everyday version** | Save point in a game | Tailor's notebook | Night receptionist |
| **On the Goa trip** | Doesn't book the train twice | Knows you want a lower berth | Spots the cancelled train |
| **What to watch for** | A step repeated after a crash | Old or wrong notes | Acting without permission |

## Can one agent be all three?

Yes, and a really useful one often is. The cancelled train wakes it up (always-on). It remembers your lower berth (persistent). If its server restarts while it's rebooking, it carries on from the same step (durable).

They're still separate things to build. LangGraph, a popular toolkit for making agents, [has two different parts](https://docs.langchain.com/oss/python/langgraph/persistence) for the first two. A **checkpointer** saves progress inside one conversation. A **store** keeps facts across all of them. The trigger is a third piece on top.

Companies don't use the names strictly, though. Anthropic's guide counts remembering things across sessions as part of being always-on. So when a product calls itself any of these, the label won't tell you much. Three questions will. What happens if it crashes? What does it remember? What can wake it up?

## Which one do you need?

- **Long jobs with many steps, payments or approvals:** start with durable.
- **The same person coming back again and again:** persistent.
- **Things that happen when nobody is watching:** always-on.
- **One quick question and answer:** none of them. A basic agent, or a plain chatbot, is enough.

## Quick answers

**Is a persistent agent the same as an always-on agent?** No. A persistent agent remembers you but can wait for you to speak first. An always-on agent can begin on its own.

**Is durable the same as persistent?** No. Durable protects the job that's running now. Persistent keeps what was learned for the next job.

**Does a durable agent give better answers?** Not by itself. If the agent picks the wrong hotel, durability only makes sure that the wrong hotel gets booked.
