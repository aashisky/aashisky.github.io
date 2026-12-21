---
layout: post
title: "AI and the economy, explained with my economics syllabus"
date: 2026-12-21 15:30:00 +0530
description: "AI is making one input, the token, very cheap. Using my economics syllabus, here's what that means for competition, jobs, GDP and new businesses."
image: /assets/images/ai-economics-syllabus/social.png
tags: [ai, economics, jobs]
---

AI is making one input very cheap: the token, the small chunk of text a model reads or writes. When an input gets cheap, economics says prices, competition, jobs and GDP all shift. I studied economics, so I took my syllabus and checked which of its ideas actually explain what AI is doing in 2026.

## What is token economics?

A **token** is a piece of a word, roughly the unit AI companies count and charge for. Think of it like a unit of electricity on your bill. You don't pay for "the AI", you pay per million tokens used.

**Token economics** is just the study of that price and what happens around it. And the price is falling fast. Epoch AI, a research group that tracks AI, found that the price of getting GPT-4-level answers on PhD-level science questions [fell by 40x per year](https://epoch.ai/data-insights/ai-inference-price-trends), with other tasks ranging from 9x to 900x per year. They also say the fastest drops were the most recent ones, so it's not clear they'll last.

In my syllabus this is a supply story. Better chips and better models lower the cost of producing each token, so the **supply curve** shifts right. Same demand, more supply, lower price.

## Why cheaper tokens mean we use far more of them

The **law of demand** says that when price falls, people buy more. The question is how much more, and that's **elasticity**. If a 10% price cut makes people buy more than 10% extra, demand is elastic and total spending actually goes up.

Tokens look very elastic. Google's CEO Sundar Pichai said at Google I/O in May 2026 that Google was [processing 9.7 trillion tokens a month two years earlier, about 480 trillion a year earlier, and 3.2 quadrillion now](https://www.digit.in/features/general/google-io-2026-sundar-pichai-gave-numbers-to-explain-rapid-ai-adoption.html). That's a jump of more than 300 times in two years.

| When (Google I/O) | Tokens processed per month |
|---|---|
| 2024 | 9.7 trillion |
| 2025 | about 480 trillion |
| 2026 | 3.2 quadrillion |

This is why "AI is getting cheaper" doesn't mean "AI companies earn less". When demand is this elastic, a price cut can grow the whole market.

## Which market structure is AI?

My syllabus had four market structures: perfect competition, monopolistic competition, oligopoly and monopoly. AI isn't one market. It's a stack, and each layer looks like a different chapter.

<figure>
  <img src="{{ '/assets/images/ai-economics-syllabus/ai-market-stack.svg' | relative_url }}"
       alt="Three stacked layers. Chips and data centres: few firms, huge fixed costs, close to a natural monopoly. Model makers: a few big labs, an oligopoly with price wars. Apps built on AI: many firms, monopolistic competition."
       width="680" loading="lazy">
  <figcaption>How I'd map the AI industry onto the four market structures from my syllabus.</figcaption>
</figure>

**Chips and data centres** have huge fixed costs. That makes **average total cost (ATC)** very high at small scale and falling as you grow, which is the textbook setup for a **natural monopoly**, where one or a few big firms can supply more cheaply than many small ones.

**Model makers** are an **oligopoly**, a market with a few big sellers who watch each other's every move. In the **Bertrand model**, firms compete on price and keep undercutting until price falls toward marginal cost. That's close to what happened in China in 2026. In May, DeepSeek made a [75% discount on its V4 Pro model permanent](https://thenextweb.com/news/deepseek-v4-pro-75-percent-price-cut-permanent), and by June, Xiaomi had cut API prices for one of its models [by up to 99% compared with previous levels](https://www.eweek.com/news/deepseek-v4-price-cuts-ai-pricing-war-apac-china/).

Then came a twist straight out of the monopoly chapter. At the end of June, DeepSeek said it would [double its V4 prices during peak hours](https://scmp.com/tech/big-tech/article/3358868/after-triggering-price-war-deepseek-reverses-course-surcharge-peak-hour-api-use), 9am to noon and 2pm to 6pm Beijing time. Charging different prices to daytime and night-time users is **price discrimination**. I'd file it under third degree, where the seller splits buyers into groups and charges each group a different price.

**Apps built on AI** look like **monopolistic competition**: lots of firms, each a bit different, and easy to enter. My textbook says that in the long run, new entrants keep arriving until economic profit is zero. So a startup that's just a thin layer on someone else's model should expect its profits to get competed away. The ones that last need something others can't copy easily, like their own data or customers.

## Will AI take jobs?

So far, AI looks less like mass job loss and more like fewer entry-level jobs. Researchers at Stanford's Digital Economy Lab, using payroll data, said in August 2026 that they ["do not see widespread, economy-wide job displacement associated with AI."](https://digitaleconomy.stanford.edu/news/canariesaug26/) But workers aged 22 to 25 in the most AI-exposed jobs were about 19% below where they'd be compared with similar young workers in less exposed jobs, as of June 2026. The gap came mainly from less hiring, not more firing. The authors are careful to say these are patterns, not proof that AI caused them.

A [US Census Bureau working paper from April 2026](https://www.census.gov/library/working-papers/2026/adrm/CES-WP-26-27.html) points the same way. It found employment of early-career workers in the most AI-exposed industries fell 12% in the 10 quarters after ChatGPT launched. It also says up to a quarter of the drop may be due to interest rate rises, not AI.

My syllabus has three kinds of unemployment. **Frictional** is the short gap while you move between jobs. **Cyclical** comes from a recession. **Structural** is when your skills stop matching what employers want. AI's effect on young workers looks structural to me, which matters because the usual fixes for cyclical unemployment, like cutting interest rates, don't fix a skills mismatch.

How big could this get? The IMF estimated in January 2024 that [almost 40 percent of global employment is exposed to AI](https://www.imf.org/en/Blogs/Articles/2024/01/14/ai-will-transform-the-global-economy-lets-make-sure-it-benefits-humanity), and about 60 percent in advanced economies. "Exposed" doesn't mean "replaced". The IMF itself says roughly half of the exposed jobs may benefit from AI.

## Is AI showing up in GDP?

Yes, but mostly as spending on building AI, not yet as people producing more. **GDP** adds up consumption, investment, government spending and net exports. The St. Louis Fed found that AI-related investment like computers and software [contributed 0.97 percentage points to US real GDP growth in the first three quarters of 2025](https://www.stlouisfed.org/on-the-economy/2026/jan/tracking-ai-contribution-gdp-growth), about 39% of all growth in that period. That's bigger than IT's share during the dot-com boom.

Productivity is a different question. MIT economist Daron Acemoglu estimated that AI would raise **total factor productivity**, the output you get beyond just adding more workers and machines, by [less than 0.53% over 10 years](https://www.nber.org/papers/w32487). That's a much smaller number than the hype.

There's also a measurement puzzle. **Nominal GDP** counts output at today's prices, and **real GDP** adjusts for price changes using the **GDP deflator**. If the price of a token falls 40 times in a year, a lot of extra AI use could show up as almost no extra spending. So GDP may undercount what cheap AI gives people, though I haven't found a source that measures this yet.

## Where RBI and fiscal policy come in

AI hasn't replaced the old worries. In December 2026, the RBI [raised the repo rate by 50 basis points to 6%](https://rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=64220) because CPI inflation hit 6.1% in October, above its 6% upper limit. The **repo rate** is the rate at which the RBI lends to banks, so raising it makes loans costlier and cools demand. That's classic **contractionary monetary policy**. AI got only one line in the minutes, "repricing of AI stock valuations", listed as a risk to the global economy.

That tells me AI is still a supply-side story, while today's inflation is about food and fuel. If AI does cause structural unemployment for young workers, the tool is more likely to be **fiscal policy**, like government spending on training, than a repo rate cut.

## What my syllabus can't answer yet

My syllabus held up better than I expected. Elasticity explains the token boom, Bertrand explains the price war, and structural unemployment explains the hit to young workers. What it doesn't tell me is what happens to the **Phillips curve**, the trade-off between inflation and unemployment, if AI makes things cheaper while making some jobs harder to get. I haven't found a clear answer yet, and that's the question I'm left with.
