---
layout: post
title: "What is OpenRouter? Pros, cons and alternatives"
date: 2026-12-23 23:00:00 +0530
description: "OpenRouter gives you one account and one key for hundreds of AI models. Here's how it works, its pros and cons, and the main alternatives."
image: /assets/images/openrouter/social.png
tags: [ai, llm, developer-tools]
---

OpenRouter gives you one account and one key for hundreds of AI models from different companies. I hadn't heard of it until recently, and I found it really interesting. Then I saw how many alternatives there are. Here's what I learned about what it does well, where it falls short and what else you could use.

## What is OpenRouter?

OpenRouter is a middle layer between your app and the companies that run AI models. You send it a request, name the model you want, and it passes the request on and brings back the answer.

Think of a food delivery app. You don't open an account with every restaurant. You use one app, one payment method and one menu. OpenRouter does that for AI models.

Two terms help here. An **API** is how one program asks another for something. An **API key** is the password your program uses when it asks. Normally, every AI company gives you its own key, its own bill and its own way of doing things.

<figure>
  <img src="{{ '/assets/images/openrouter/one-key.svg' | relative_url }}"
       alt="Two diagrams. Going direct: your app connects separately to OpenAI, Anthropic, Google and DeepSeek, with four keys and four bills. With OpenRouter: your app connects once to OpenRouter, which connects to all four, with one key and one bill."
       width="680" loading="lazy">
  <figcaption>Going direct means an account with each company. OpenRouter puts one account in front of them.</figcaption>
</figure>

As of December 2026, its [pricing page](https://openrouter.ai/pricing) lists more than 800 models from over 100 providers. A **provider** here is a company that runs a model on its own computers. That's not always the company that made it. An open model like DeepSeek's can be run by many providers, each with its own price and speed.

## How does it choose where to send a request?

It makes [two separate choices](https://openrouter.ai/blog/insights/model-routing/): which model answers, and which provider runs that model.

You usually pick the model. OpenRouter then picks the provider, leaning towards cheaper ones that have been working reliably. If that provider fails, it tries another. This is called a **fallback**, and it's on by default.

You can also list backup models in order, or use the Auto Router, which reads your prompt and picks a model for you.

## The benefits of OpenRouter

- **Trying models is easy.** You can send the same question to several models by changing the model's name. That beats signing up with each company just to compare them.
- **You're less locked in.** If a better or cheaper model comes out next month, you don't have to rebuild your app around it.
- **It has a backup plan.** When one provider goes down, your request can go to another one running the same model.
- **The bill is in one place.** You buy credits once and spend them on any model.
- **You can start for free.** Some models cost nothing to use, with a limit of 50 requests a day. That's enough for learning or a small class project.

## The downsides

- **There's a fee.** OpenRouter charges the provider's own price for each model, then adds 5.5% when you buy credits on the standard plan. That's $5.50 on $100. It's small for a hobby project and noticeable for a big one.
- **It's one more thing that can break.** If OpenRouter goes down, all your models go with it. That happened twice in one week in February 2026, for [38 minutes and then 35 minutes](https://openrouter.ai/blog/announcements/openrouter-outages-on-february-17-and-19-2026/).
- **Your prompts pass through more hands.** OpenRouter says it [doesn't log prompts by default](https://openrouter.ai/docs/faq). But the provider running the model sees them too, and each has its own policy. Check the privacy settings before sending anything sensitive.
- **The same model can behave differently.** Some providers run a **quantized** version, which is compressed to save memory, a bit like a smaller JPEG of a photo. It can do worse on some prompts. You can filter these out, but you have to know to look.
- **It has a new owner.** Stripe, the payments company, [agreed to buy OpenRouter](https://stripe.com/newsroom/news/stripe-agrees-to-acquire-openrouter) in August 2026, and the deal was [reported complete in November](https://news.sulat.com/2026/11/11/openrouter-now-part-of-stripe/). OpenRouter said in August that its product and plans would stay the same. It's still worth watching if you build on it.

## What are the alternatives to OpenRouter?

There are three kinds: other hosted services, software you run yourself, and going straight to the source. Tools like these are often called **AI gateways**, because all your AI requests go through one gate.

| Option | What it is | Cost on top of the model's price |
|---|---|---|
| OpenRouter | Hosted, with a very large choice of models | 5.5% when you buy credits |
| Vercel AI Gateway | Hosted, from the company behind the Vercel web platform | [No markup](https://vercel.com/docs/ai-gateway/pricing), but card fees may apply |
| Cloudflare AI Gateway | Hosted, with caching, analytics and rate limits | [5% when you buy credits](https://developers.cloudflare.com/ai-gateway/features/unified-billing/). Core features are free |
| Hugging Face Inference Providers | Hosted, mostly for open models | No markup |
| LiteLLM | Open source software you run yourself | Free core version, but you pay for the server |
| Portkey | Open source gateway with safety checks built in | Free if you run it yourself |

These are December 2026 prices, and they change often.

### Hosted services

Vercel, Cloudflare and Hugging Face are the closest swaps, because someone else runs everything. Vercel makes sense if your site is already there. The same goes for Cloudflare, which can also save repeated answers so you don't pay for them twice. Hugging Face suits you if you mostly want open models.

### Software you run yourself

With LiteLLM or Portkey, the gateway sits on your own server. You use your own keys, so there's no fee on credits and one less company handling your prompts. The catch is that you're now the one who has to keep it running.

### Going straight to the source

If you only use one model, you may not need a gateway at all. An account with that company is simpler and has no middleman. Big cloud platforms like Amazon Bedrock also offer models from several companies under one bill, which suits teams already using that cloud. And if you want nothing to leave your laptop, Ollama lets you run open models on your own computer.

## Which one should you pick?

It depends on what you're building:

- **Learning or comparing models:** OpenRouter. The setup is quick and the choice is wide.
- **A site already on Vercel or Cloudflare:** the gateway that comes with it.
- **Private data, or a team that can run servers:** LiteLLM or Portkey.
- **One model, used heavily:** go direct and skip the fee.

These tools are also easy to combine with other ideas. A [RAG system]({{ "/types-of-rag.html" | relative_url }}) could use a cheap model to search and a stronger one to write the answer, both through one key. And since AI is sold [by the token]({{ "/ai-impact-on-economy.html" | relative_url }}), being able to switch models is also a way to control the bill.

## Quick answers

**Is OpenRouter free?** Partly. Some models are free with daily limits. For the rest, you pay the model's price plus a fee when you buy credits.

**Is OpenRouter an AI model?** No. It connects you to models made by other companies.

**What is the best open source alternative to OpenRouter?** LiteLLM and Portkey are two good places to start. Both can run on your own server.
