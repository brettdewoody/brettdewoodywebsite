---
title: "How an AI agent ended up writing half our code"
date: 2026-12-14
description: "Almost all the code we write at Legatics is now written with AI, and almost half of what we merged in a recent week came from an autonomous agent. Here's how it works and the controls around it."
tags: ["ai", "engineering", "sdlc", "legatics"]
draft: true
---

Almost all of the code we write at Legatics is now written with AI. In the first week of December, almost half of what we merged into our main codebase was written by an autonomous AI agent. In November the agent completed nearly a quarter of our engineering tickets.

I posted a short version of this on LinkedIn. This is the longer version: how we got here, how the agent works, and the controls we put around it.

![Work done by our autonomous AI agent: 47% of code changes merged in the week to 4 December 2026, and 23% of engineering tickets completed in November 2026](/images/blog/agent-share.png)

## What the agent works on

Most of the agent's changes are bug fixes, security fixes and small enhancements. Many of them are started by people outside engineering - product, QA and customer success all hand it tickets.

Legatics is a platform law firms use to run legal transactions. The agent doesn't decide what we build. That still comes from our understanding of how lawyers run transactions. What it does is take a well-defined ticket and see it through to a merged change.

## How we got here

We didn't start with the agent. Over the past year we documented how we build software here: how we scope a ticket, write tests, review code and verify a fix. Then we ran that process by hand, with developers using AI assistance at each step, until it worked well. Only then did we automate it and hand the same process to an agent.

We experimented a lot along the way, and some of it didn't work:

- **Tasks that were too big.** At first we gave the agent large tasks. It produced big changes, and then we had to learn what it had built, which took a lot of back and forth and fixing. We narrowed the scope to somewhat smaller tasks, though still large chunks of work.

<!-- TODO(Brett): add 1-2 more real experiments that didn't work, one or two sentences each: what we tried, what went wrong, what we changed. -->

The agent follows the process we ended up with, and we keep improving it.

## How a ticket moves through the agent

One of us hands the agent a ticket. From there it works on its own:

1. It picks up the work item and writes the code and tests.
2. It checks the change in the running app, on its own test environment.
3. It posts an evidence page on the Jira ticket.
4. The change stays live on its own copy of the app, so product, QA or whoever asked can try it themselves.
5. The person who handed over the ticket checks the work against the acceptance criteria.
6. Once they accept it, the agent merges the code.

The evidence page is the part that makes this work for people who don't read code. For each change it includes:

- before-and-after screenshots for each acceptance criterion, and short videos where a screenshot can't show it
- what the agent checked in the app, and what it couldn't check
- the technical decisions it made on its own
- the open items it's leaving for a person to decide

Anyone can judge the work from the ticket, without opening the code.

## The controls on every change

Every change the agent makes goes through the same controls:

- **Automated quality gates.** Linting, type checks, static analysis and unit tests.
- **AI code review.** Both Claude and Codex review each change, often over several rounds, and the agent has to resolve what they find.
- **Tests that can fail.** There's a test for every acceptance criterion, and the agent has to prove each new test fails without its fix. A test that can't fail doesn't count.
- **A before-and-after check in the running app.** This is where the screenshots on the evidence page come from.
- **Listed decisions.** Technical decisions the agent makes on its own are listed for us to accept.
- **Drafts for anything risky.** Anything risky, like a change to a security control, comes back as a draft that needs a human sign-off before it can merge.
- **Hand-back on product decisions.** If the agent hits a product decision, it stops and hands back to one of us instead of guessing.

QA is told about every change the agent merges and gets draft test cases for it.

The agent works only in development environments. It has no access to production systems or customer data.

Across everything we merge, not just the agent's work, end-to-end smoke tests run every night and a full regression runs every week.

## Security

We use the same approach on security.

Every week an automated security review reads everything we merged that week, plus one area of the codebase. The areas rotate, so the whole codebase gets re-read about every five weeks. A triage agent then grades each finding, tries to reproduce it and files a ticket.

Urgent fixes go out straight away to the release that's live. The rest ship in the next release.

We've also started using AI to attack our own code the way a hacker would, so we find weak spots before anyone else does.

## What changed for the team

We still decide what we build. What's changed is where we spend our time. A significant part of the team's week now goes into building the thing that builds the thing: writing automations, improving the quality gates, and refining the process the agent follows. Every improvement there applies to every change that goes through the process.

Thanks to Konrad Kierus, Steve Howe, Michael Eaton and the rest of the Legatics engineering team.
