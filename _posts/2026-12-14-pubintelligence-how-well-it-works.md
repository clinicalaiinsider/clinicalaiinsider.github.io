---
layout: post
title: "PubIntelligence: How Well It Works and What I Learned Building It"
date: 2026-12-14
author: "Clinical AI Insider"
categories: [clinical-ai, literature-search, projects]
tags: [PubMed, Literature-Search, Clinical-AI, Healthcare-AI, RAG, LLM-Evaluation, MedCPT, WebLLM, In-Browser-LLM, Evidence-Review]
description: "What is live in PubIntelligence today, what the measurements show for search, the quoted answer, MedCPT reranking and the number reader, and the engineering lessons behind them."
excerpt: "On 10 test questions, a relevant paper reached the top 5 for all 10. Of 35 quoted sentences I reviewed, none were unsupported. Here's what works, what isn't on the public site, and what went wrong on the way."
image: /assets/images/posts/papergraph-lite-results-hero.png
reading_time: 9
toc: true
mermaid: false
comments: true
audience: [clinical-data-scientists, clinical-researchers, health-ai-builders]
keywords: [PubMed search tool, evidence sentences, LLM evaluation, extractive answers, in-browser LLM, MedCPT]
---

# PubIntelligence: How Well It Works and What I Learned Building It

> *"An answer rate isn't evidence of honesty. Twice, a run that answered every question was hiding quotes that didn't hold up, and only reading them caught it."*

---

<!-- toc -->
## Contents

- [Introduction](#introduction)
  - [What This Post Covers](#what-this-post-covers)
- [What's Live Today](#whats-live-today)
- [How It Works, As Built](#how-it-works-as-built)
- [Measured Results](#measured-results)
- [Not on the Public Site](#not-on-the-public-site)
- [Lessons Learned](#lessons-learned)
  - [Technical lessons](#technical-lessons)
  - [Delivery lessons](#delivery-lessons)
  - [What I'd tell another builder](#what-id-tell-another-builder)
- [Try It](#try-it)
- [Further Reading](#further-reading)

<!-- /toc -->

## Introduction

In the [first post](/blog/pubintelligence-a-pubmed-search-that-shows-its-work/), I introduced PubIntelligence and the searcher's question behind it: which papers answer my question, which sentences in them matter, and how exactly were they found?

This post is about how well it does that. The short version: **search is live and found a relevant paper in the top 5 for all 10 of my test questions. The quoted answer and MedCPT reranking work in testing but aren't on the public site, and the number reader missed too many values, so it stays off.**

PubIntelligence is built on the open-source PaperGraph Lite project. The live site and the repository still carry that name.

### What This Post Covers

- **What's live:** the features available today to Dana, the hypothetical user introduced in the first post: a clinical data scientist who reviews the evidence before planning a study
- **How it works as built:** the request flow, from GitHub to the visitor's browser
- **Measured results:** each one with its denominator
- **What isn't on the public site, and why**
- **Lessons learned,** including the parts that didn't work

---

## What's Live Today

PaperGraph Lite is a free website that runs in your browser and searches PubMed live. The search has been public since 6 December 2026.

On the public site, the user, Dana, can do the following:

1. **Type a question in plain English.** Three example questions sit under the search box for a first try.
2. **See the exact search.** Fixed rules, not AI, turn the question into topic phrases, shown in an editable box.
3. **Read the highlighted sentences first.** Each paper card marks the abstract sentences that best match the question.
4. **Screen papers fast.** Each card shows a study-type label that names its source, a "Retracted" mark when PubMed's record says so, and a citation count from NIH iCite, or "Not available".
5. **Narrow the list.** A comparison table shows year, study type and citations, with filters for both. Results come in pages of 10.

PubMed and NIH iCite supply the data. Neither service endorses this project.

---

## How It Works, As Built

All run-time work happens in the visitor's browser; GitHub only hosts the files. Here's the request flow:

![Request flow as built: the developer pushes to main, CI tests and builds, GitHub Pages serves static files, and the visitor's browser runs the input guard and query rules, searches PubMed, then ranks and extracts evidence sentences. The opt-in WebLLM step, marked off today, picks sentences, and checks plus an output guard show quotes with sources](/assets/images/posts/papergraph-lite-fig-2.png)
*The request flow as built. The WebLLM step is drawn because it exists in the code; it is off on the public site.*

The search half uses no model. One fixed LangGraph.js graph runs the input guard, search rules, PubMed search, record fetch, ranking and evidence steps in order. If no papers come back, the rules drop the last phrase and retry, up to 3 tries.

The optional answer works differently from a chatbot. The model, Llama-3.2-3B-Instruct running in the browser through WebLLM, writes no text: it sees up to 8 abstract sentences from this search and picks sentence IDs. The page then quotes at most 4 of them word for word, with this label: "Sentences picked by a small AI model and quoted word for word from the abstracts. No person has reviewed the choice."

Every Monday, a scheduled job re-runs the 10 test questions against live PubMed and records the score in LangSmith. A public `/admin` page on the site shows the committed eval results and the deploy history.

---

## Measured Results

I wrote 10 new test questions and rated the papers myself. Here's what each part of the tool did on them, with its denominator:

| What I measured | How | Result |
| -- | -- | -- |
| Search: a paper I rate relevant in the top 5 | 10 test questions, live PubMed | 9 of 10 on the first scored run; 10 of 10 after I changed the search to keep the question's topic; 10 of 10 again on the first weekly run, after I rated 6 newly seen papers |
| Quoted answer: questions answered | 10 test questions, three live runs on the same build | 10, 10 and 9 of 10; the one miss was a PubMed search that failed |
| Quoted answer: unsupported quotes | I read all 35 distinct quotes from those runs | 0 of 35 unsupported |
| MedCPT reranking, first version | nDCG@10 from my blind 0 to 2 ratings; median time for 50 papers | 0.900 against PubMed's 0.820; 119.2 s |
| MedCPT reranking on the graphics chip (WebGPU) | Same ratings and timing | 0.896 against PubMed's 0.806; 10.7 s |
| Number reader | 30 fresh abstracts I labelled blind | 70 of 78 values shown were correct (0.897); 70 of 116 labelled values were found (0.603) |

nDCG@10 scores how well the top 10 papers are ordered, from 0 to 1, with higher meaning the papers I rated most relevant sit nearer the top. On these 10 questions, MedCPT ordered the papers better than PubMed's own order in both versions; what changed between the versions was speed.

I rated the MedCPT papers blind to which order each one came from. The 10.7-second timing was measured on one laptop, with a WebGPU adapter that supports half precision, so other machines may be slower.

Ten questions is a small set. It finds failures well, but it can't prove how the tool will do on questions I didn't write.

---

## Not on the Public Site

Three features are built and tested but switched off for visitors. Here's why each one is off:

| Feature | Why it's not on the public site |
| -- | -- |
| Short answer made of quoted sentences | It's switched off for now. It needs a model download of about 1.8 GB and a browser with WebGPU, and I haven't turned it on for visitors |
| MedCPT reranking | Its speed was measured on one WebGPU laptop; on other machines it may be much slower, so PubMed's order stays the only one |
| Numbers by rule (accuracy figures, ratios, sample sizes) | It missed 46 of 116 labelled values, and 8 of the 78 values it showed were wrong, so it stays off |

Each feature sits behind its own switch, and all three switches are off in the public build.

---

## Lessons Learned

Most of what went wrong came from what the model was given, or from checks that let errors through. Here's each lesson, with the evidence behind it.

### Technical lessons

1. **Fresh test sets keep you honest.** The number reader went through three labelled sets of 30 abstracts each. Precision and recall were 0.897 and 0.530 on the first, 0.943 and 0.651 on the second, and 0.897 and 0.603 on the third. Each rule fix raised the scores on abstracts I'd already studied, and then fell short on a set it had never seen.

2. **Let the model pick, not write.** The first live run of the answer, which asked the model to reword sentences into claims, answered 3 of 10 questions. The checks held back 4 of the other 7, 3 of them because a claim used a word its sentences didn't contain. A looser check raised the count, but a review found unsupported claims it had let through, so I reverted it and switched to quoting.

3. **Look at the inputs before blaming the model.** The pick-and-quote version answered 10 of 10 on its first two runs, and my review then found 24 of 38 quotes unsupported. The cause wasn't the model: the search had dropped the question's topic, and the evidence offered background sentences. Fixing both in code, before the model picks, gave the 0 of 35 result.

4. **Temperature 0 doesn't mean repeatable.** Two answer runs at temperature 0 differed on 3 of 10 questions. I now score the answer on two live runs, not one.

5. **A timer can't fire on a blocked thread.** In the first live check, MedCPT scored for up to about two minutes against a 60-second time limit, and the page still showed its order. Scoring blocked the page's main thread, so the timer never ran. Moving scoring into a Web Worker fixed the timer and exposed the real speed, a median of 119.2 s for 50 papers; running it on the graphics chip brought that to 10.7 s.

### Delivery lessons

6. **A green deploy is a release.** On 9 December, a routine push deployed the unfinished answer to the public site. I restored the search-only build, paused deploys, and added an off switch plus a test that inspects the built site. Its first run caught a leftover model paragraph in the privacy notice.

7. **A green job can hide a skipped step.** The first weekly search run never reached LangSmith, because the repository had no API key secret, yet the job showed green. With the secret added, the next run uploaded 10 examples. A missing key still skips without a warning, so a green job alone doesn't prove the upload happened.

### What I'd tell another builder

8. **Count the answers, but read them too.** Twice, runs that answered 10 of 10 hid unsupported claims or quotes that only a person's review caught.

9. **Fix the pipeline before the prompt.** The biggest gains came from the search and the evidence selection, not a bigger model or a cleverer prompt.

---

## Try It

The live demo is at [datagodzilla.github.io/papergraph-lite](https://datagodzilla.github.io/papergraph-lite/). Try Dana's LACE question, or one of the three examples, then edit the search and run it again.

> **Intended use:** a research tool, not for patient care. Don't enter patient information.

The code is public under the Apache License 2.0 at [datagodzilla/papergraph-lite](https://github.com/datagodzilla/papergraph-lite). With Node 22, these commands install, start and test it locally:

```bash
npm --prefix web ci         # install from the lockfile
npm --prefix web run dev    # local dev server
npm --prefix web test       # unit tests on synthetic data, no network
```

The unit tests run on synthetic fixtures, so they need no network and no keys. Questions and requests go to [GitHub Issues](https://github.com/datagodzilla/papergraph-lite/issues).

---

## Further Reading

- [Introducing PubIntelligence: A PubMed Search That Shows Its Work](/blog/pubintelligence-a-pubmed-search-that-shows-its-work/): the first post, with the walkthrough
- [MedCPT Cross-Encoder](https://huggingface.co/ncbi/MedCPT-Cross-Encoder): the biomedical ranking model
- [Llama-3.2-3B-Instruct for WebLLM](https://huggingface.co/mlc-ai/Llama-3.2-3B-Instruct-q4f16_1-MLC): the model build behind the quoted answer
- [WebLLM](https://github.com/mlc-ai/web-llm): running language models in the browser
- [LangGraph.js documentation](https://langchain-ai.github.io/langgraphjs/): the graph library that runs the steps
- [PubMed Help](https://pubmed.ncbi.nlm.nih.gov/help/): how PubMed reads and expands a search
- [Source code on GitHub](https://github.com/datagodzilla/papergraph-lite)

---

*A small model in the browser can be useful for research work, as long as it only points at evidence and code checks every pointer. The hard part wasn't the model; it was making sure the model saw the right sentences in the first place.*
