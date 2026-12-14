---
layout: post
title: "Introducing PubIntelligence: A PubMed Search That Shows Its Work"
date: 2026-12-14
author: "Clinical AI Insider"
categories: [clinical-ai, literature-search, projects]
tags: [PubMed, Literature-Search, Clinical-AI, Healthcare-AI, RAG, LangGraph, WebLLM, In-Browser-LLM, Evidence-Review, Tutorial]
description: "What PubIntelligence is, the problem it solves for someone searching PubMed, how it works in the browser, and a walkthrough of a real question from start to finish."
excerpt: "A literature search you can't see is a search you can't check. PubIntelligence turns a plain-English question into a visible, editable PubMed search, then marks the sentences that answer it."
image: /assets/images/posts/papergraph-lite-intro-hero.png
reading_time: 8
toc: true
mermaid: false
comments: true
audience: [clinical-data-scientists, clinical-researchers, health-ai-builders]
keywords: [PubMed search tool, evidence sentences, in-browser LLM, literature review before a study, LangGraph.js, WebLLM]
---

# Introducing PubIntelligence: A PubMed Search That Shows Its Work

> *"A literature search you can't see is a search you can't check. The tool should show you exactly what it asked PubMed, then point you to the sentences that matter."*

---

<!-- toc -->
## Contents

- [Introduction](#introduction)
  - [What This Application Demonstrates](#what-this-application-demonstrates)
- [The Problem From the Searcher's Side](#the-problem-from-the-searchers-side)
- [Requirements](#requirements)
  - [What it deliberately doesn't do](#what-it-deliberately-doesnt-do)
- [Tools Used](#tools-used)
  - [Why a fixed graph, not an agent](#why-a-fixed-graph-not-an-agent)
  - [Why the model runs in the browser](#why-the-model-runs-in-the-browser)
- [Architecture](#architecture)
  - [The search half](#the-search-half)
  - [The optional answer](#the-optional-answer)
  - [The guardrails](#the-guardrails)
- [Usage Example: Dana, a Hypothetical User, Reviews the Evidence on the LACE Index](#usage-example-dana-a-hypothetical-user-reviews-the-evidence-on-the-lace-index)
  - [Scenario](#scenario)
  - [Step 1: Ask in plain English](#step-1-ask-in-plain-english)
  - [Step 2: Check the search](#step-2-check-the-search)
  - [Step 3: Read the highlighted sentences](#step-3-read-the-highlighted-sentences)
  - [Step 4: Screen and narrow](#step-4-screen-and-narrow)
  - [Step 5: Edit and search again](#step-5-edit-and-search-again)
- [Lessons Learned](#lessons-learned)
- [Try It](#try-it)
- [Further Reading](#further-reading)

<!-- /toc -->

## Introduction

This post follows Dana, a hypothetical user of PubIntelligence. Dana is a clinical data scientist who, before planning a study, must establish what the published literature already reports. That task usually requires a PubMed search followed by several hours of reading abstracts one at a time.

**PubIntelligence** is the tool I built to shorten that afternoon without hiding how the answer was found. It's built on the open-source **PaperGraph Lite** project, which holds all of the code, and the live site still shows that name.

The figure below shows the first screen the user sees, with Dana's question entered:

![The PaperGraph Lite start screen: a question box holding the LACE readmission question, a reminder not to enter patient information, a plain privacy notice, and a Search PubMed button](/assets/images/posts/papergraph-lite-getting-started.png)
*The start screen. The privacy notice under the box says exactly which services see what.*

Everything after that click happens in Dana's own browser. There's no account, no server of mine in the middle, and nothing to pay.

### What This Application Demonstrates

- **A search you can read and edit:** fixed rules, not AI, write the PubMed search, and the page shows it word for word.
- **Evidence first:** each paper card marks the abstract sentences that best match the question.
- **AI kept off the critical path:** the search and the results use no model at all. A small model appears only in an optional answer, behind code checks.
- **A whole app in the browser:** a static site on GitHub Pages, with a language model that runs on the visitor's own machine.

---

## The Problem From the Searcher's Side

Dana's question looks like this: "How well does the LACE index predict hospital readmission compared with machine learning models?" LACE is a simple bedside score for readmission risk.

Typing that sentence into PubMed works badly. When I tried it, the full question returned 1 paper, while its key terms returned 11. **A full question can hide most of the relevant papers.**

So the searcher ends up doing two jobs by hand. They rewrite the question into search terms, and then they read abstract after abstract to find the few sentences that answer it.

AI summaries promise to do both jobs at once, but they add a new risk: a summary can state a finding that no paper contains. For research work, the search has to be visible, and anything the tool says about a paper has to trace back to that paper's own words.

---

## Requirements

I wrote the requirements as tasks that the user, Dana, needs to perform, then checked each one against the live site:

| # | The user (Dana) needs to… | How PubIntelligence does it | On the public site |
| -- | -- | -- | -- |
| 1 | See exactly what was searched | Rules turn the question into topic phrases and show the search in an editable box | Yes |
| 2 | Get the most relevant papers first | Up to 100 papers in PubMed's relevance order, 10 to a page | Yes |
| 3 | Read the sentences that matter first | Each card highlights the abstract sentences that best match the question | Yes |
| 4 | Screen papers quickly | A study-type label that names its source, a "Retracted" mark, and a citation count from NIH iCite | Yes |
| 5 | Narrow a long list | A comparison table with year, study type and citations, plus filters | Yes |
| 6 | Keep patient data out | A question that looks like it holds patient details is stopped before anything is sent | Yes |
| 7 | Get a short answer they can check | A small model picks sentences from this search, and the page quotes them word for word | Not yet |
| 8 | See a second opinion on the order | Reranking with MedCPT, a biomedical ranking model | Not yet |
| 9 | Compare reported numbers | Accuracy figures, ratios and sample sizes pulled out by rule | Not yet |

The first six rows describe what the user can do today. The last three are built and tested, and the follow-up post explains why they're not on the public site yet.

### What it deliberately doesn't do

The limits matter as much as the features:

- **No patient care.** It's a research tool. A question that asks for advice about a patient is stopped too.
- **No stored article text.** Abstracts stay in the browser's memory and are gone when the page closes.
- **No accounts, analytics or keys.** Search terms go to PubMed, paper IDs go to PubMed and NIH iCite, and each service sees the visitor's IP address. The privacy notice says exactly that.
- **No unchecked claims.** The optional answer quotes sentences from this search only, and holds back anything that fails a check.

Some calls stay with the reader. The tool doesn't pick a "main result" when a paper reports several values.

---

## Tools Used

Each tool earns its place by keeping the site free to run and easy to check. Here's the set:

| Tool | Purpose |
| -- | -- |
| **PubMed E-utilities** | The live search (`esearch`) and the paper records (`efetch`) |
| **NIH iCite** | Citation counts for each paper, or "Not available" |
| **Next.js and React** | The site, exported as static files |
| **GitHub Pages and GitHub Actions** | Hosting, and the tests that run before every deploy |
| **LangGraph.js** | One fixed graph that runs the steps in order, in the browser |
| **WebLLM with Llama-3.2-3B-Instruct** | The small model behind the optional answer, running on the visitor's machine |
| **Transformers.js with MedCPT** | The optional second ranking, on the graphics chip through WebGPU |
| **Vitest, Playwright and LangSmith** | Unit tests, browser tests, and a record of every eval run |

The data comes from PubMed and NIH iCite. Neither service endorses this project.

### Why a fixed graph, not an agent

The graph has set steps: input guard, search rules, PubMed search, record fetch, ranking and evidence. It never plans its own moves, so the same question takes the same path every time.

### Why the model runs in the browser

WebLLM downloads the model once, about 1.8 GB, and runs it on the visitor's own graphics chip. No paid AI service ever sees the question, and the site needs no API key.

---

## Architecture

The design keeps the model away from everything that must behave the same way every time. Here's how a question flows through the tool:

![How PubIntelligence works: your question goes through fixed search rules, the search is shown and editable, PubMed returns up to 100 papers, rules highlight the best-matching sentences, and the results appear. A separate optional answer, not on the public site yet, lets a small model in the browser pick sentences from this search; code checks each pick, and the answer is either quoted word for word with its sources or held back with a reason](/assets/images/posts/papergraph-lite-intro-how-it-works.png)
*The top row is the live search and uses no model. The dashed panel is the optional answer, which is not on the public site yet.*

Notice that the clay "Results" box is reached without any AI. The model sits in a side panel that only runs when the visitor asks for it.

### The search half

Rules turn the question into at most 6 topic phrases and send them to PubMed, at no more than 3 requests a second. If a search finds nothing, the rules drop the last phrase and try again, up to 3 tries.

PubMed returns up to 100 papers, most relevant first. The rules then split each abstract into sentences and mark the ones that best match the question.

### The optional answer

When it's switched on, the model writes no text at all. It sees up to 8 sentences from this search and replies with sentence IDs.

Code then keeps only the picks that come from this search and mention the question's topic. The page quotes at most 4 of them word for word, under this label: "Sentences picked by a small AI model and quoted word for word from the abstracts. No person has reviewed the choice."

### The guardrails

Each guardrail is code with its own tests. Here's what each one stops:

| Guardrail | Stops |
| -- | -- |
| Input guard | A question with patient identifiers, or one asking for advice about a patient |
| Address allowlist | Any request to a host outside a fixed list, enforced in code and by the page's security policy |
| Pick checks | A quoted sentence that isn't from this search, or doesn't mention the topic |
| Output guard | An answer with an identifier pattern or advice wording |

If no pick survives the checks, no answer is shown, and the page says why.

---

## Usage Example: Dana, a Hypothetical User, Reviews the Evidence on the LACE Index

Let's follow one question from the box to a short reading list.

### Scenario

Dana, the hypothetical user introduced above, intends to compare the LACE index with machine learning models before designing a readmission study. With one afternoon available, Dana needs to identify which papers merit a full reading.

### Step 1: Ask in plain English

Dana types the question and clicks **Search PubMed**. The input guard checks it first; it holds no patient details, so the search goes ahead.

The same question is one of three examples under the search box, so a first-time visitor can try it with one click.

### Step 2: Check the search

The page shows exactly what was sent to PubMed, in a box Dana can edit:

![The editable search box on the live site, showing the search sent to PubMed for the LACE readmission question and how PubMed read it](/assets/images/posts/papergraph-lite-search-line.png)
*The search sent to PubMed, with PubMed's own reading of it underneath. When this screenshot was taken, PubMed found 12 papers.*

The line underneath shows how PubMed expanded each term. If PubMed interpreted a phrase in a way Dana did not intend, the user can see it here rather than having to guess.

### Step 3: Read the highlighted sentences

Each paper card marks the abstract sentences that best match the question. Dana reads those first and opens the full abstract only when a card looks promising.

### Step 4: Screen and narrow

The cards show a study-type label that names where it came from, a "Retracted" mark when PubMed's record says so, and a citation count from NIH iCite. Dana filters the comparison table by study type and year, and pages through the results 10 at a time.

### Step 5: Edit and search again

If the list omits a model that Dana knows of, Dana adds a term to the box and searches again. Whatever the user types is sent to PubMed exactly as written.

By the end, Dana has a short list of papers to read in full and the exact search behind it, ready to paste into the background section of their study notes.

---

## Lessons Learned

Building the first version taught me more about where to put the AI than about the AI itself.

1. **Keep the model off the path that must be repeatable.** Search and ranking are rules and code. The model only chooses among sentences the code already found.
2. **Show the search.** An editable search line costs almost nothing to build, and it lets the reader catch a bad search in seconds.
3. **Quote, don't paraphrase.** When the page shows a paper's own words, the reader can check each one against its source.
4. **A static site goes a long way.** With search, ranking and the model in the browser, there's no server to run and nothing to pay for hosting.

The follow-up post covers how well each part works, with the measured results, and what didn't work along the way.

---

## Try It

The live demo is at [datagodzilla.github.io/papergraph-lite](https://datagodzilla.github.io/papergraph-lite/). Its heading reads "PaperGraph Lite". Try Dana's LACE question or one of the other examples, then edit the search and run it again.

> **Intended use:** a research tool, not for patient care. Don't enter patient information.

The code is public under the Apache License 2.0 at [datagodzilla/papergraph-lite](https://github.com/datagodzilla/papergraph-lite). Questions and requests go to [GitHub Issues](https://github.com/datagodzilla/papergraph-lite/issues).

---

## Further Reading

- [PubMed Help](https://pubmed.ncbi.nlm.nih.gov/help/): how PubMed reads and expands a search
- [Entrez Programming Utilities (E-utilities)](https://www.ncbi.nlm.nih.gov/books/NBK25501/): the API behind the live search
- [NCBI policies](https://www.ncbi.nlm.nih.gov/home/about/policies/): the terms for using NCBI data and services
- [NIH iCite](https://icite.od.nih.gov/): the citation counts on each card
- [LangGraph.js documentation](https://langchain-ai.github.io/langgraphjs/): the graph library that runs the steps
- [WebLLM](https://github.com/mlc-ai/web-llm): running language models in the browser
- [MedCPT Cross-Encoder](https://huggingface.co/ncbi/MedCPT-Cross-Encoder): the biomedical ranking model
- [Source code on GitHub](https://github.com/datagodzilla/papergraph-lite)

---

*The next time a search box hands you a ranked list, ask what it actually searched for. PubIntelligence answers that question on the screen, before you read a single abstract.*
