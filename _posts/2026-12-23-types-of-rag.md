---
layout: post
title: "Types of RAG explained, and what comes after it"
date: 2026-12-23 21:30:00 +0530
description: "RAG lets an AI look things up before it answers. Here are nine types, from basic to graph and agentic RAG, plus the alternatives and popular tools."
image: /assets/images/types-of-rag/social.png
tags: [ai, rag, ai-agents, search]
---

RAG, short for retrieval-augmented generation, lets an AI look things up before it answers. There are many types now, including graph RAG and agentic RAG, and each one fixes a different weakness of the basic version. This post explains nine of them, when to skip RAG, and how it all fits together for AI agents.

## What is RAG?

RAG is an open-book exam for an AI. A **language model** normally answers from memory, meaning whatever it picked up in training. With RAG, it first finds the right page and then writes the answer from it.

The name comes from [a 2020 paper](https://arxiv.org/abs/2005.11401) that connected a language model to a searchable copy of Wikipedia. The basic recipe hasn't changed much since.

<figure>
  <img src="{{ '/assets/images/types-of-rag/basic-rag.svg' | relative_url }}"
       alt="Two rows. Before anyone asks: documents are cut into chunks, turned into embeddings and stored in an index. When someone asks: the question is used to search the index, the best chunks are found, and the model writes an answer from them."
       width="680" loading="lazy">
  <figcaption>Basic RAG has two halves. The top row runs once. The bottom row runs for every question.</figcaption>
</figure>

A few words you'll see everywhere:

- **Chunk:** a small piece of a document, often a paragraph or two. Searching pieces is easier than searching whole files.
- **Embedding:** a list of numbers that stands for the meaning of a text. Texts with similar meanings get similar numbers, so "fees" and "tuition cost" end up close together.
- **Vector database:** a store built to find the closest embeddings quickly.

### What is RAG used for?

Mostly for questions about information the model never saw, or that keeps changing. Common uses are customer support bots, company search, legal and medical research tools, and chatting with your own PDFs.

### Pros and cons of RAG

**Pros**

- You can update the answers by updating the documents. No retraining needed.
- It can show its sources, so a person can check them.
- Private data can stay in your own store, with your own access rules.

**Cons**

- If the search finds the wrong chunk, the answer will be wrong too.
- Cutting documents into chunks can lose the context around them.
- There's an index to build, pay for and keep fresh.
- It lowers the number of made-up answers but doesn't end them. In 2024, Stanford researchers tested legal research tools that use RAG. Two of them gave incorrect information [more than 17% of the time](https://hai.stanford.edu/news/ai-trial-legal-models-hallucinate-1-out-6-or-more-benchmarking-queries), and a third did so more than 34% of the time.

## Techniques that improve any RAG system

Before choosing a fancier type, it helps to know the small upgrades. Most real systems use several of them together.

- **Better chunking.** Split at headings and paragraphs instead of every 500 words. Let chunks overlap a little so a sentence isn't cut in half.
- **Metadata filters.** Tag each chunk with a date, department or product, then search only the tags that matter.
- **Query rewriting.** Turn "what about the second one?" into a full question before searching.
- **HyDE.** Ask the model to write a made-up answer first, then [search for real documents that look like it](https://arxiv.org/abs/2212.10496). A fake answer often resembles the right page more than the question does.
- **Contextual chunks.** Add a line to each chunk saying where it came from. "Revenue grew by 3%" is useless if you don't know which company or which quarter.
- **Reranking.** Fetch many chunks quickly, then use a slower and more careful model to put the best ones on top.

These add up. In [Anthropic's 2024 tests](https://www.anthropic.com/engineering/contextual-retrieval), plain embedding search missed the right information 5.7% of the time. Adding context to the chunks and combining it with keyword search cut that to 2.9%. Adding reranking brought it to 1.9%.

## What are the main types of RAG?

The nine below cover most of what you'll come across. They aren't rivals, and one product can use four of them at once. To compare them, imagine a college building an assistant for its students.

### 1. Basic RAG

One question, one search, one answer. A student asks "What is the minimum attendance?" and the assistant finds that paragraph in the handbook.

- **Good for:** simple questions where the answer sits in one place.
- **Weak at:** questions that need two documents, or that use different words from the document.

### 2. Hybrid RAG

This runs two searches and merges the results. **Vector search** matches meaning. **Keyword search** matches exact words. If a student types the course code "CS-204", keyword search finds it right away, while vector search might bring back some other course.

- **Good for:** names, codes, error messages and legal terms. It's a sensible starting point for most projects.
- **Weak at:** the same multi-step questions that basic RAG struggles with.

### 3. Hierarchical RAG

Here the system stores summaries as well as chunks. A method called [RAPTOR](https://arxiv.org/abs/2401.18059) groups similar chunks, summarises each group, then summarises the summaries until it has a tree. A detailed question goes to the leaves. A broad one goes nearer the top.

- **Good for:** long reports, books and policies.
- **Weak at:** content that changes daily, because the summaries need redoing.

### 4. Graph RAG

Graph RAG turns documents into a **knowledge graph**, a map of things and how they're connected. For the college, that could be "Professor Rao teaches Databases" and "Databases is required for Machine Learning". The assistant can then follow the links.

Microsoft's version, [GraphRAG](https://arxiv.org/abs/2404.16130), also groups related things into communities and writes a summary of each one. That lets it answer questions about a whole collection, such as "What are the main themes in the dataset?" Normal RAG fails there because no single chunk holds the answer.

The catch is cost, because a model has to read everything to build the map. Microsoft later made a lighter version called LazyGraphRAG, with indexing at [0.1% of the cost](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/) of full GraphRAG. The original open-source project is now [largely in maintenance mode](https://github.com/microsoft/graphrag), so check that before building on it.

- **Good for:** connected data, such as people, projects, suppliers or fraud cases.
- **Weak at:** quick lookups, where it's slower and costlier for little gain.

### 5. Corrective RAG

[Corrective RAG](https://arxiv.org/abs/2401.15884) adds a checker between search and answer. A small model grades what was found. Good results are used, bad ones are thrown away, and the system can search the web instead.

- **Good for:** cases where your own documents have gaps.
- **Weak at:** private topics that the web knows nothing about.

### 6. Self-RAG

In [Self-RAG](https://arxiv.org/abs/2310.11511), the model itself is trained to decide when to look something up, and to judge whether its own answer is backed by what it found. It's like a student who marks their own paper before handing it in.

- **Good for:** long answers where every claim needs support.
- **Weak at:** easy setup. The original method needs a specially trained model.

### 7. Adaptive RAG

[Adaptive RAG](https://arxiv.org/abs/2403.14403) sorts questions by difficulty first. "What does GPA mean?" needs no search. A simple rule needs one search. A comparison across three departments needs several.

- **Good for:** saving time and money when questions vary a lot.
- **Weak at:** questions the sorter misjudges. A hard one marked as easy gets a poor answer.

### 8. Multimodal RAG

This one searches images, charts, tables and scanned pages as well as text. [ColPali](https://arxiv.org/abs/2407.01449), for example, skips pulling out the text and makes embeddings from a picture of the page. So the assistant could find a room on a campus map.

- **Good for:** slides, forms, manuals and invoices.
- **Weak at:** storage and cost, since page images need more of both.

### 9. Agentic RAG

In every type so far, the steps are mostly fixed. In **agentic RAG**, an AI agent decides them. It plans, picks where to search, reads the results, and searches again if something is missing.

Say a student asks "Can I take Machine Learning next semester?" The agent checks the course requirements, then the student's completed courses, then the timetable. If two classes clash, it looks for another section.

<figure>
  <img src="{{ '/assets/images/types-of-rag/agentic-loop.svg' | relative_url }}"
       alt="Top row, basic RAG: question, search once, answer. Bottom row, agentic RAG: question, plan, search, check, answer, with an arrow from check back to plan labelled something is missing."
       width="680" loading="lazy">
  <figcaption>Basic RAG searches once. Agentic RAG can go back and look again.</figcaption>
</figure>

- **Good for:** questions with several parts, spread across several sources.
- **Weak at:** speed, cost and predictability. Every extra loop uses more tokens. Amazon's own advice is to keep a [single search as the default](https://aws.amazon.com/blogs/machine-learning/single-shot-and-agentic-retrieval-with-amazon-bedrock-managed-knowledge-base/) when most questions are direct.

### Which type should you use?

Start with hybrid RAG and reranking. Move to another type only when you can name the problem it solves.

| If the problem is | Try |
|---|---|
| Exact names and codes are missed | Hybrid RAG |
| Documents are very long | Hierarchical RAG |
| Answers depend on connections | Graph RAG |
| Search often returns weak results | Corrective RAG |
| Answers need self-checking | Self-RAG |
| Easy and hard questions are mixed | Adaptive RAG |
| Information is in charts or scans | Multimodal RAG |
| Questions need several steps | Agentic RAG |

## Is Microsoft Work IQ an example of RAG?

Partly. RAG is one piece of it. Microsoft calls [Work IQ](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/) a "workplace intelligence layer" that lets agents "access and reason over" a company's data, context and tools. Its overview page doesn't use the word RAG, but two of its four parts follow the pattern.

Imagine asking an assistant, "Get me ready for Thursday's launch review." The answer is scattered across a calendar invite, an email thread, a Teams chat and a slide deck. Here's how Work IQ's four parts could help:

| Part | What it does | Is it RAG? |
|---|---|---|
| Context | Gathers relevant material from Microsoft 365 and connected systems, so the agent doesn't have to run its own search pipeline | Yes, this is the retrieval step |
| Chat | Returns a finished answer with citations, like Copilot would | Yes, retrieval plus the written answer |
| Tools | Fetches exact items, and can also create or update them | No, this is taking action |
| Workspaces | Gives an agent a place to keep files during long tasks | No, this is storage |

You can see the split in its [list of tools](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/mcp/overview). One is called `retrieve`, still in preview, and it returns source material. Others are called `create_entity` and `update_entity`, and those change things.

Permissions are the other big part. Each request runs as a specific user and reaches only what that person is allowed to see. A basic RAG project has to build that itself.

It has costs too. Microsoft's setup guide for using Work IQ inside another product, a preview feature, warns that it [can take 40 to 60 seconds or more](https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-work-iq) to respond. It also only makes sense if your work already lives in Microsoft 365.

## What are the alternatives to RAG?

There are five common ones. None of them beats RAG at everything, but each is the better choice for certain jobs.

### Put everything in the prompt

If your documents are small enough, skip the search and give the model all of them. Anthropic's 2024 advice was that a knowledge base [under 200,000 tokens](https://www.anthropic.com/engineering/contextual-retrieval), about 500 pages, can go straight into the prompt. [**Cache-augmented generation (CAG)**](https://arxiv.org/abs/2412.15605) is a version of this where the documents are loaded once and reused, so you don't process them again for every question.

**Better than RAG when:** the material is small and rarely changes. **Worse when:** it's large. Models also get less accurate at recalling details as the prompt grows, a problem known as [**context rot**](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).

### Let the agent search the files directly

Instead of building an index, give the agent simple tools to list files, search for words and open what looks useful. The classic word-search tool is called **grep**. The coding assistant Claude Code [works this way](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), partly because an index of changing code goes out of date.

A May 2026 study by PwC researchers compared the two on 116 questions about past conversations. When results were shown directly to the model, [grep beat vector search](https://arxiv.org/html/2605.15184v1) in every pairing they tested. When results were saved to files for the model to open, vector search won in five of the ten pairings. The authors were careful to say this may not hold for other kinds of data.

Size is the limit. In [another 2026 study](https://arxiv.org/html/2605.05242v1), researchers doubled a collection from 100,000 to 200,000 documents. The agent went from about 39 tool calls per question to 87, and its accuracy fell by 13.6 points.

**Better than RAG when:** the files are few, change often and contain exact terms. **Worse when:** there are hundreds of thousands of documents.

### Ask the live system

Some questions shouldn't go through documents at all. "How many orders shipped today?" belongs in a database query. "Is this room free at 3?" belongs in a calendar. The agent calls the system and gets the current value.

**Better than RAG when:** the answer is a number, a status or a record. **Worse when:** the answer is buried in long text.

### Train the model on your data

**Fine-tuning** means giving a model extra training on your own examples. It works well for style, format and narrow skills. For facts, it's a poor swap. A [2023 study](https://arxiv.org/abs/2312.05934) found that RAG "consistently outperforms" fine-tuning at adding knowledge.

**Better than RAG when:** you want the model to behave differently. **Worse when:** you want it to know new facts.

### Prepare the knowledge in advance

RAG makes the model read raw chunks each time. The newer idea is to do that reading once, and store clean, structured notes that agents can use directly. Pinecone, known for its vector database, launched a product called [Nexus](https://www.pinecone.io/blog/knowledge-infrastructure-for-agents/) in May 2026 that does this. It calls Nexus "a knowledge engine, not a retrieval system."

**Better than RAG when:** agents repeat similar tasks on the same material. **Worse when:** questions are unpredictable or the sources change by the hour. It's also new, and the savings Pinecone quotes are its own numbers.

## Popular RAG products

There's no neutral ranking of these, so this is a list of widely used options and not a top ten. Star counts are from GitHub in October and November 2026. A star is like a bookmark, so it shows interest and not quality.

**Ready to use, no coding**

- [Gemini Notebook](https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/), called NotebookLM until July 2026. You upload sources and ask questions about them. Google says more than 30 million people use it.
- [Glean](https://www.glean.com/blog/how-do-you-build-a-context-graph). Search across a company's apps, built on an index and a knowledge graph.

**Managed services for developers**

- [Foundry IQ](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq), the new name for Azure AI Search.
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html). Handles basic, graph and agentic retrieval on AWS.
- [Google's RAG Engine and Agent Search](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/rag-engine/use-vertexai-search), formerly part of Vertex AI.
- [OpenAI file search](https://developers.openai.com/api/docs/guides/tools-file-search). Upload files and get meaning and keyword search together.
- [Gemini API File Search](https://ai.google.dev/gemini-api/docs/file-search). Similar, and it can search images too.

**Open source**

- [Dify](https://github.com/langgenius/dify), about 160,000 stars. Build AI apps and RAG pipelines on a visual canvas.
- [LangChain](https://github.com/langchain-ai/langchain), about 150,000 stars. A general toolkit for building agents, often used for RAG.
- [RAGFlow](https://github.com/infiniflow/ragflow), about 94,000 stars. A complete RAG engine.
- [LlamaIndex](https://github.com/run-llama/llama_index), about 53,000 stars. Connects your documents to language models.

**Databases that store embeddings**

- Pinecone, Weaviate, Qdrant and Milvus are built for this.
- [pgvector](https://github.com/pgvector/pgvector) adds vector search to PostgreSQL, which is handy if you already use it.

## How RAG and search are coming under one umbrella

For a while, teams argued about vector search against keyword search, or RAG against long prompts. Agents make that less of a choice. An agent can have all of them and pick one for each step.

<figure>
  <img src="{{ '/assets/images/types-of-rag/one-umbrella.svg' | relative_url }}"
       alt="An agent at the top connects to one knowledge layer that plans, searches, ranks and checks permissions. Below it sit six sources: vector search, keyword search, knowledge graph, databases, web search and live apps."
       width="680" loading="lazy">
  <figcaption>The agent asks one layer, and the layer decides where to look.</figcaption>
</figure>

Foundry IQ is a clear example. Its [list of sources](https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-overview) includes search indexes, files, SQL tables, SharePoint, a business graph, the web and Work IQ itself. When a question arrives, it can [split it into smaller ones](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview), run keyword, vector or hybrid searches at the same time, rerank the results and return them together. The agent sees one tool.

Go back to the launch review. A single request could become:

1. A calendar lookup for the meeting time and guest list.
2. A meaning-based search for the latest risks people have raised.
3. A keyword search for the exact project code.
4. A database query for the current budget.
5. A web search for what a competitor announced this week.

Three things make this possible:

- **A common plug.** The [Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro) is an open standard for connecting AI apps to outside data and tools. Its makers compare it to a USB-C port.
- **Shared permissions.** The layer checks what a person may see before anything reaches the model.
- **Context engineering.** This is the practice of giving a model only the information it needs for the current step. Search is one way to do that. Memory, notes and live tools are others.

It isn't solved yet. More sources mean more waiting, higher bills and more places for an error to start. A web page or email can also carry hidden instructions meant to trick an agent, which matters more once it can take actions. And when an answer mixes five sources, it's harder to work out which one was wrong.

So RAG is turning from a product into one skill an agent has. The open question is how an agent should know that it has looked far enough.

## Quick answers

**What is the difference between RAG and agentic RAG?** Basic RAG searches once and answers. Agentic RAG plans, chooses where to search, checks the results and can search again.

**Is graph RAG better than normal RAG?** Only for connected data or questions about a whole collection. For simple lookups, normal RAG is cheaper and faster.

**Is RAG dead?** No. Small document sets and code often don't need an index any more, but large collections still do.

**Is Microsoft Work IQ a RAG system?** Its context and chat parts work like RAG. Its tools and workspaces go further, because they let agents act and store work.
