---
layout: post
title: "AI's impact on the economy: jobs, GDP and tokens"
date: 2026-12-22 17:00:00 +0530
description: "AI is changing entry-level hiring, GDP and prices. Token economics, the cost of AI's basic unit, explains how it changes competition and new businesses."
image: /assets/images/ai-impact-on-economy/social.png
tags: [ai, economics, jobs]
---

AI's impact on the economy shows up in two places. The first is the wider economy: jobs, output, GDP and inflation. The second is a new market with its own unit of sale, the token. This post covers both, using ideas from a first economics course.

## What AI does to the economy

### Is AI causing job losses?

Not on a mass scale so far. The clearest change is that fewer beginners are getting hired. Stanford researchers studying payroll data reported in August 2026 that they ["do not see widespread, economy-wide job displacement"](https://digitaleconomy.stanford.edu/news/canariesaug26/) linked to AI. But employment of 22 to 25 year olds in the most exposed jobs was about 19% below where it would be if it had kept pace with less exposed jobs. Experienced workers showed no similar gap. The researchers call this a pattern, not proof that AI caused it.

A survey of Indian IT firms by the think tank ICRIER, supported by OpenAI, found the same split by experience.

<figure>
  <img src="{{ '/assets/images/ai-impact-on-economy/hiring-by-level.svg' | relative_url }}"
       alt="Share of Indian IT firms reporting a change in employment after adopting AI. Entry level: 55% fell, 10% no change, 35% rose. Mid level: 25% fell, 33% no change, 42% rose. Senior level: 4% fell, 82% no change, 14% rose."
       width="680" loading="lazy">
  <figcaption>What 651 Indian IT firms said happened to employment at each level after they adopted AI. Source: <a href="https://www.icrier.org/pdf/AI-and-Jobs.pdf">ICRIER, 2026</a>.</figcaption>
</figure>

Economics sorts unemployment into three types, and AI touches each one differently:

- **Frictional** unemployment is the normal gap between two jobs. AI tools can speed up the search, for employers and applicants.
- **Structural** unemployment is when people's skills don't match the jobs on offer. This is the main risk from AI, because the tasks it does well are often the ones beginners used to learn on.
- **Cyclical** unemployment comes from a slowdown. AI would cause it only if a fall in AI spending pulled the whole economy down.

### Why do beginners feel it first?

The answer is in **marginal product**, the extra output from adding one more unit of an input. **Average product** is total output divided by the number of workers.

Picture a team with two senior engineers. With AI tools, the code they produce goes up quickly at first. But two people can review only so much, so unchecked code starts to pile up. This is the **law of variable proportions**: keep adding one input while another stays fixed, and each addition eventually helps less.

So the person who can check the work becomes more valuable, and the simple first draft becomes less valuable. **Returns to scale** asks a different question: what happens if everything grows together, including reviewers, computers and AI? If output more than doubles when all inputs double, returns are increasing.

### How does AI affect GDP?

Mostly through money spent on building it. **GDP** is the value of all final goods and services a country produces in a year. The St. Louis Fed found that AI-related investment made up [39% of US GDP growth](https://www.stlouisfed.org/on-the-economy/2026/jan/tracking-ai-contribution-gdp-growth) in the first three quarters of 2025.

The other versions of GDP each show a different side of AI:

| Measure | What it means | What AI does to it |
|---|---|---|
| Nominal GDP | Output at today's prices | Rises with spending on chips and data centres |
| Real GDP | Output with price changes removed | Rises only if more is actually produced |
| GDP deflator | The price change between the two | Hard to measure when AI keeps getting better and cheaper |
| GNP | GDP plus income from abroad, minus income sent abroad | Profits of a foreign AI firm count for its home country |
| NNP | GNP minus wear and tear | Falls behind GNP if chips need replacing often |

### Does AI raise or lower inflation?

It can do both. If AI lets firms produce the same thing at a lower cost, prices can fall. But building AI also uses up scarce parts.

Memory chips are a good example, because data centres and phones both need them. In India, [smartphone prices rose 16.6%](https://www.deccanherald.com/business/memory-shortage-drives-up-smartphone-and-laptop-prices-in-india-report-4235465) between October 2025 and October 2026 during a global memory shortage. In the chip market that is **demand-pull inflation**, with too many buyers for the supply. For a phone maker it's **cost-push inflation**, where a costlier part raises the final price.

The **Phillips curve** links the two worries. In the short run, lower unemployment usually comes with higher inflation. In the long run, that trade-off disappears. AI could disturb the short-run pattern by cutting costs and entry-level jobs at the same time.

### What can governments and the RBI do?

**Monetary policy** works through the cost and supply of money, so it can steady demand but can't retrain anyone. The RBI issues currency, regulates banks, acts as banker to the government and tries to keep inflation under control. Its main tools are:

- **Repo rate:** what banks pay to borrow from the RBI for a short time. A higher rate makes loans costlier, including loans for data centres.
- **Reverse repo rate:** what banks earn for parking money with the RBI.
- **Cash reserve ratio (CRR):** the share of deposits banks must keep with the RBI.
- **Bank rate:** the RBI's rate for longer-term lending to banks.

**Fiscal policy** is the government's own spending and taxes. An **expansionary** policy, such as paying for training, can be aimed directly at a skills gap. A **contractionary** policy cuts spending or raises taxes to cool the economy.

Timing matters because of the **business cycle**: expansion, peak, contraction, trough. Heavy AI investment adds to an expansion. If that spending stopped suddenly, it would add to a contraction.

## Token economics

### What is token economics?

Token economics is the study of what it costs to make, sell and use **tokens**, the small pieces of text an AI model reads and writes. A token is a short word or part of a longer one. AI companies charge for tokens the way an electricity company charges for units.

Take an imaginary homework app. A student sends 1,000 tokens and gets 500 back. At [OpenAI's December 2026 prices](https://developers.openai.com/api/docs/pricing), the bill looks like this.

<figure>
  <img src="{{ '/assets/images/ai-impact-on-economy/one-answer-bill.svg' | relative_url }}"
       alt="A question of 1,000 tokens and an answer of 500 tokens. On gpt-6-luna, the cheaper of the two, one answer is $0.00035 and a million answers are $350. On gpt-6.3-astra, one answer is $0.028 and a million answers are $28,000."
       width="680" loading="lazy">
  <figcaption>The same question and answer on two OpenAI models, at standard short-context prices.</figcaption>
</figure>

The token bill is a **variable cost**, because it grows with every answer. Rent and salaries are **fixed costs**. **Average total cost (ATC)** is both added together and divided by the number of answers, so it falls as the app grows. **Average revenue (AR)** is what the app earns per answer.

When better chips and models make tokens cheaper to produce, the **supply curve** shifts right and the price falls. The **law of supply** covers the other direction: a higher price makes firms want to sell more. By the **law of demand**, people buy more when the price drops. The **elasticity** of demand says how much more. If use grows faster than the price falls, total spending on AI goes up even though each token is cheaper.

### How do tokens affect perfect competition?

They push different parts of the AI market in opposite directions. **Perfect competition** needs many sellers, identical products, free entry and no control over price.

**AI apps** move closer to it. Renting a model by the token means a new app doesn't need its own data centre, so entry is easier. Most apps still differ a little, which makes this **monopolistic competition**. In the short run a clever app can earn extra profit. In the long run rivals copy it and the profit shrinks to zero, leaving many apps with **excess capacity**, meaning they serve fewer users than they could at their lowest cost.

**AI models** move away from it. Training a leading model costs so much that only a few firms can do it, which makes an **oligopoly**. In a **collusive** oligopoly, rivals agree on prices. In a **non-collusive** one, they compete, and three models describe how:

| Model | How rivals compete | AI version |
|---|---|---|
| Cournot | Each chooses how much to produce | How much computing power to build |
| Bertrand | Each chooses a price | Cutting the price per token |
| Stackelberg | One leads and the others follow | One lab launches first and others respond |

**Chips and data centres** can lean towards **monopoly**. A monopoly can come from owning a key resource, from government rights such as patents, or from fixed costs so large that one firm can serve the market most cheaply. The last one is a **natural monopoly**. A monopolist charges more and sells less than a competitive market would, and the trade that never happens is the **deadweight loss**.

Token sellers also use **price discrimination**. A deal negotiated with a single large customer is close to **first degree**. A lower price for bulk or slower service is **second degree**. A separate price for students or for one country is **third degree**.

In all four market types, the rule for the highest profit is the same: keep producing until **marginal revenue** equals **marginal cost**. For an AI app, that means the last answer should earn at least what its tokens cost.

### When does a token bill sink a business?

When each answer costs more than it earns. In the short run, a firm should **shut down** if its price is below its average variable cost. In the long run, it should **exit** if its price stays below ATC.

Character.AI, a chatbot company, shows how this looks in real life. It spent [$56.1 million on computing](https://www.pymnts.com/news/artificial-intelligence/2026/character-ai-bankruptcy-exposes-the-high-cost-of-ai-companionship/) from January to August 2026, about $7 million a month. Its monthly revenue had never passed $5.3 million. It filed for bankruptcy protection in October 2026.

### How do tokens affect GDP and new businesses?

Tokens count in GDP when they're sold to a final user. When a business buys them to make something else, they're an input, and only the final product is counted. If an Indian startup buys tokens from a US company, that's an import, so India's GDP includes only the value the startup adds.

Free or very cheap AI also creates value that GDP misses, because GDP counts what people pay and not how useful something is.

For new businesses, paying by the token turns a big upfront cost into a small running one. Plenty of people are trying. Americans filed [513,508 business applications](https://www.census.gov/econ/bfs/current/index.html) in November 2026. But the Census Bureau expects only 27,360 of them, about 5%, to become businesses with a payroll within a year. The figures don't show how many were started because of AI.

## Quick answers

**Will AI cause mass unemployment?** The data so far doesn't show it. The gap is among young workers in the jobs most exposed to AI.

**What is token economics in simple words?** It's the study of the price of AI's basic unit, and what that price does to buyers, sellers and the rest of the economy.

**Does AI create perfect competition?** Only partly. It makes apps easier to start, while the models and chips behind them stay with a few large firms.
