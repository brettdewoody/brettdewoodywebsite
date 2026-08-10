---
title: "How I Built Steno in a Day with AI"
date: 2026-08-10
description: "Coding used to be the bottleneck in building software. Now it's everything around the code — starting with feedback. Here's how I built Steno, a tool for capturing feedback with perfect fidelity, in a day with Claude."
tags: ["ai", "claude", "tools", "engineering"]
draft: false
---

Coding used to be the blocker. It isn't anymore. Claude can implement a feature and turn around changes faster than we can review them, so the slow part of building software has quietly moved somewhere else — to the steps around the code. Reviewing it. Giving feedback. Getting that feedback into a shape something can act on. If those steps still run at human speed, they become the new bottleneck.

Feedback is the one that bugged me most, so it's where I started. The result is a tool I built at Legatics called Steno.

## The problem

Think about how feedback on an app normally travels. You're reviewing a feature, you spot something off, you grab a screenshot, and you write up a bug report. Then an engineer, or an AI agent, has to reverse-engineer everything you didn't think to write down: where you were in the app, the state of the data, which branch you were testing, your user permissions, and on and on.

Most of the useful context is in your head at the moment you spot the issue, and almost none of it survives the trip into a ticket. For a human engineer that means back-and-forth. For an AI agent it's worse — vague, low-context feedback sends it off researching and guessing, which burns time and tokens and often produces the wrong fix.

## What Steno does

The name is a nod to stenographers — the court reporters who capture every word as it's spoken, in real time, with perfect fidelity. That's more or less the job. Steno sits quietly in the background while you talk and captures everything, so nothing gets lost between the moment you notice something and the moment someone acts on it.

It's a small pill that sits in the corner of our development environments. It never ships to production. When you spot something, you don't stop to write it up. You hit record and just talk through it — a bug, a change you want, an idea for later.

While you talk, it captures everything around what you're saying: the page you're on, the elements you click, screenshots, network and console errors, all lined up against your voice on a single timeline. It stamps who's reviewing and which branch they're on, so there's never a question of what version the feedback is about. You tag each point as you go, and when you stop it compiles the whole session into one file you can hand to an engineer or feed straight back to an AI agent to start making the changes.

The result: bugs get identified and reported faster, and the product team gets its feedback into the app faster.

## How I actually built it

Here's the part I find most interesting. A tool like this used to be a "one day maybe" side project — the kind of thing you'd never quite justify building. With AI, the calculus flips. I described what I wanted to Claude, and it built the first working version in a day.

That doesn't mean I typed a prompt and walked away. My job shifted from writing the code to being the one with taste and context: deciding what Steno should do, feeding it tight, specific direction, and course-correcting fast. The interesting engineering problems were still real — Claude just did the typing. A few examples:

- The recorder had to be completely self-contained, rendering into its own DOM node with its own React root, so it behaves identically across environments no matter what's around it.
- The browser can't see a macOS ⌘⇧4 screenshot, but it can watch the folder the OS writes them into. So Steno asks for read access once and folds every screenshot you take into the bundle, stamped with its timestamp so it lands at the right point on the timeline.
- Live transcription runs in the browser via the Web Speech API so you get a transcript the moment you stop, and the toolchain can re-transcribe the audio with Whisper later for higher quality.
- The whole thing is guarded so it's stripped out of production builds entirely — it only exists in dev and review environments.

The best part was the feedback loop while building. I gave Claude the same kind of direct, detailed, focused feedback that Steno is designed to capture. That's the thing I keep coming back to: direct and specific beats a vague back-and-forth every time when you're working with AI. Steno is really just a way to make that kind of feedback the default.

## Shipping and iterating

I put it into real use quickly. A teammate started using it to record feedback on live workstreams, and based on how they used it I added the ability to move the widget out of the way, drop in text notes, draw annotations on the screen, and see the transcript live so it can be pasted straight into an AI agent. Tight loop: ship, watch someone use it, improve it, repeat.

## The bigger point

Steno is a small tool. But it's a preview of a shift I think is coming for everyone building software. When AI removes coding as the bottleneck, the rest of the development lifecycle has to catch up and move at AI-speed too. The teams that win won't just be the ones writing code faster — they'll be the ones who've rebuilt everything around the code, feedback included, to keep pace.

If AI coding is the future, then iterative, rapid feedback is a requirement.
