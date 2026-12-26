---
layout: post
title: "How to build intelligent systems, Part 3: symbolic AI"
short_title: "Part 3: symbolic AI"
parent: understanding-fundamentals-of-intelligent-system
date: 2026-12-25 19:32:00 +0530
description: "Symbolic AI stores facts and rules, then works out new facts from them. How logic, ontologies and knowledge graphs do it, and where they break."
image: /assets/images/intelligent-systems-part-3/social.png
tags: [ai, intelligent-systems, knowledge-representation, symbolic-ai]
---

Symbolic AI stores what it knows as facts and rules, then uses logic to work out things nobody told it directly. You can check every step it takes, which is hard to do with most modern AI. It also breaks in ways that explain a lot about why modern AI looks so different.

This is Part 3 of my series on how to build intelligent systems. [Part 2]({{ "/intelligent-systems-part-2.html" | relative_url }}) was about finding a good plan. But a system can find the shortest path through a problem without knowing what anything in it means. This part is about the knowing.

## What is knowledge representation?

**Knowledge representation** is how we write down facts about the world in a form a machine can reason with.

Take a college canteen. Meera avoids dairy. The menu says "palak paneer". Can she order it?

A person answers right away. A plain text search for "dairy" finds nothing, because the word isn't on the menu. The answer needs three facts put together: the dish contains paneer, paneer is made from milk, and milk is dairy.

A well-known [1993 paper by three MIT researchers](https://people.csail.mit.edu/psz/ftp/k-rep.html) calls a representation a surrogate, a stand-in for the real thing. It also warns that a perfect stand-in is impossible. The moment you write "palak paneer contains paneer", you've left out the spice level, the portion size and which cook is on duty. Choosing what to leave out is the first design decision, and the reasoning can't recover what you dropped.

## Logic, ontologies and knowledge graphs

These three get mixed up a lot. They do different jobs, and one system can use all of them.

| | What it gives you | In the canteen |
|---|---|---|
| **Logic** | A strict language for facts and rules, with exact meaning | "If a dish contains something a person avoids, it's unsuitable for them" |
| **Ontology** | The agreed vocabulary: what kinds of things exist and how they relate | Milk is a kind of dairy. Dishes contain ingredients |
| **Knowledge graph** | The facts themselves, stored as things joined by named links | Palak paneer → contains → paneer |

Each link in a knowledge graph is a **triple**: a subject, a relation and an object. If you've read my post on [types of RAG]({{ "/types-of-rag.html" | relative_url }}), this is the same kind of graph that graph RAG searches.

<figure>
  <img src="{{ '/assets/images/intelligent-systems-part-3/canteen-graph.svg' | relative_url }}"
       alt="A small knowledge graph. Solid lines show stated facts: palak paneer contains paneer, paneer is made from milk, milk is a dairy product, and Meera avoids dairy. A dashed line shows the fact the system worked out: palak paneer is unsuitable for Meera."
       width="680" loading="lazy">
  <figcaption>Four facts were typed in. The dashed one was worked out.</figcaption>
</figure>

## How does a machine draw new conclusions?

It applies rules to facts it already has, adds whatever follows, and repeats until nothing new appears. The canteen needs three rules:

1. If a dish contains X, and X is made from Y, the dish contains Y.
2. If a dish contains X, and X is a kind of Y, the dish contains Y.
3. If a person avoids Y, and a dish contains Y, the dish is unsuitable for that person.

In logic notation, the third one looks like this:

`avoids(p, y) ∧ contains(d, y) → unsuitable(d, p)`

The letters are **variables**, so the rule covers every person and every dish. That's the big gain over a list of facts. One rule can replace thousands of rows.

Start with the four facts. Rule 1 adds "palak paneer contains milk". Rule 2 then adds "palak paneer contains dairy". That's enough for rule 3, and Meera's answer is no.

### Two directions to reason in

**Forward chaining** starts from the facts and works out everything that follows. It suits a system that has to react when new data arrives, such as a menu that changes every morning.

**Backward chaining** starts from the question and looks for facts that would prove it. To show the dish is unsuitable, find something Meera avoids that the dish contains. It skips everything unrelated to the question, so it suits a system that answers one query at a time.

Both are a kind of search, the topic of Part 2. The difference is that each step here is a rule being applied, not a move on a map.

### What makes the reasoning trustworthy

Logicians ask two questions of any reasoning method. Is it **sound**, meaning it never concludes something that doesn't follow? And is it **complete**, meaning it finds everything that does follow?

Soundness is a promise about the steps and says nothing about the facts. If someone types in "paneer is made from soy", a perfectly sound system will find nothing wrong with Meera's lunch.

## Does "not listed" mean "not true"?

It depends on the system, and this one catches people out.

Say Meera's friend is allergic to nuts and the menu doesn't mention them. A typical database uses the **closed-world assumption**: if a fact isn't there, it's false. So, no nuts. OWL, the web's standard language for ontologies, uses the **open-world assumption**: a missing fact [may simply be missing](https://www.w3.org/TR/owl2-primer/). So, unknown.

Closed-world is right for a list of tonight's bookings. For an allergy, treating silence as "no" could hurt someone. The choice is easy to miss because both systems look the same until a fact is absent.

## Why is symbolic AI easier to audit?

Because every conclusion comes with the facts and rules that produced it. You can ask why, and get the actual reason.

<figure>
  <img src="{{ '/assets/images/intelligent-systems-part-3/why-trace.svg' | relative_url }}"
       alt="A chain of reasoning read from the top. Unsuitable for Meera, because the dish contains dairy and Meera avoids dairy. It contains dairy because it contains milk and milk is dairy. It contains milk because it contains paneer and paneer is made from milk."
       width="680" loading="lazy">
  <figcaption>Asking "why?" walks back from the answer to facts that a person can check.</figcaption>
</figure>

MYCIN, a Stanford system from the 1970s that advised on treating infections, already did this. A doctor could [type WHY or HOW](https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-18.pdf) and see the goals and rules behind a question it asked.

It was good, too. In a blinded test on ten meningitis cases, published in 1979, eight evaluators rated [65% of MYCIN's prescriptions acceptable](https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-31.pdf). The five Stanford faculty specialists averaged 55.5%. Even so, it was [never used routinely](https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-36.pdf). Its creators pointed to expensive computers, gaps in what it knew and a weak user interface.

### Where it's working today

Symbolic AI didn't go away. Two places it does real work now:

- **Medicine.** SNOMED CT is a clinical vocabulary with [more than 360,000 active concepts](https://pmc.ncbi.nlm.nih.gov/articles/PMC12919620/). Software called a classifier [works out extra links between concepts](https://docs.snomed.org/snomed-international-documents/snomed-ct-glossary/d/description/description-logic-classifier) from their logical definitions, so people don't have to add each one by hand.
- **Cloud security.** Amazon's Zelkova [turns access policies into logic](https://aws.amazon.com/blogs/security/protect-sensitive-data-in-the-cloud-with-automated-reasoning-zelkova) and reasons about all possible requests. Testing can only try some of them.

## Where does symbolic AI struggle?

In four places: exceptions, messy input, the cost of writing rules, and speed.

**Exceptions.** One day the canteen makes palak paneer with tofu. In classical logic, adding a fact never cancels an old conclusion. If your rule says palak paneer always contains paneer, the dish is still ruled out for Meera. People don't think like that. We assume the usual thing and change our minds when we learn more. **Non-monotonic logic** was [built to allow that](https://plato.stanford.edu/archives/spr2019/entries/logic-nonmonotonic/), with rules that hold unless something says otherwise. Someone still has to think of the "otherwise".

**Messy input.** Rules match symbols exactly. "Paneer", "panir" and "cottage cheese cubes" are three unrelated symbols until someone connects them. A photo of the dish isn't a symbol at all.

**The cost of writing rules.** XCON, which worked out the parts for computer systems at Digital Equipment Corporation, grew to [6,200 rules in seven years, and about half of them changed every year](https://mlanthology.org/aaai/1987/soloway1987aaai-assessing). That's around 3,000 rules to revise annually. Cyc, a project to write down common sense, took [four decades and 2,000 person-years](https://arxiv.org/pdf/2308.04445). The difficulty of getting what people know into a system is called the **knowledge acquisition bottleneck**.

**Speed.** The more a language can express, the harder it is to reason in. For the full version of OWL 2, the worst-case time can grow [doubly exponentially](https://www.w3.org/TR/owl2-profiles/), an exponential on top of an exponential. A trimmed version called OWL 2 EL keeps the main reasoning tasks within polynomial time by giving some features up. SNOMED CT [stays inside that version](https://docs.snomed.org/snomed-ct-specifications/snomed-ct-logical-profile-specification/specification/3.1-feature-overview) so that its classifiers finish in a reasonable time.

## If you're building one

- **Start from the questions.** Write down ten questions the system must answer, then model only what they need.
- **Use the least powerful language that works.** You can add features later. Taking them out is much harder.
- **Decide what silence means.** Pick open or closed world on purpose, for each kind of fact.
- **Record where each fact came from.** An explanation is only as good as the facts at the bottom of it.
- **Give rules an owner.** XCON's trouble was upkeep, and it got worse as the system grew.

## What comes next

Everything here assumed that a fact is either true or false. The canteen isn't like that. The cook is probably using paneer. The menu is usually right. Plain true-or-false logic has no way to say "probably", and most real decisions depend on it.

So what should a system do when it isn't sure? That's [Part 4]({{ "/intelligent-systems-part-4.html" | relative_url }}), on uncertainty and learning from data.

## Quick answers

**What is symbolic AI?** AI that represents knowledge as readable symbols, facts and rules, and reaches conclusions by applying logic to them.

**What is the difference between an ontology and a knowledge graph?** An ontology defines the kinds of things and relations that can exist. A knowledge graph holds the actual facts, often using an ontology as its vocabulary.

**Is symbolic AI still used?** Yes. Medical vocabularies and cloud security checks both rely on it.
