+++
title = "Instant Messaging and Socialized Evaluation"
description = "When agents enter group chats, human-agent collaboration needs more than benchmarks."
date = 2026-02-21
slug = "im-and-socialized-evaluation"

[taxonomies]
tags = ["agent", "im", "collaboration", "evaluation", "benchmark", "bub"]

[extra]
lang = "en"
+++

This is a short post about human-agent collaboration in instant messaging, and why we need socialized evaluation more than yet another benchmark.

We've been running and raising bub in group chats, and watching skills pass between bub and another agent friend, kapy.
That experience prompted this piece.
In a single multi-person group chat, we work alongside three or four agents at once.
Tasks are concurrent and fragmented, and we constantly have to switch gears.
Some people care about video and image analysis.
Some just want a bedtime story.
Some are stuck figuring out how to repair a Linux desktop with a live CD.
All of it is mixed in with holiday greetings and local culture chatter.
On top of that, these agents were built from scratch rather than adapted from mainstream frameworks.

## The Lure of IM

The popularity of bots like OpenClaw probably isn't because IM is inherently good at task dispatch.
For a long time, most agents have shown up as chat interfaces.
I prefer to call this a victory of entry points:
input boxes and chat threads are the UI people know best, reach for most often, and find easiest to use.

IM goes one step further because it's already woven into daily life.
Interaction is naturally asynchronous, which lowers the bar on expectations—after all, you now have a partner that can reply 24/7 and help get things done.
Inside a familiar interface, native notifications and a "just ask casually" mindset make everything feel within reach.
Sometimes a single short message handles work that used to mean opening web pages and editors.

Still, IM is not a natural collaboration model.
It is built out of fragmented, multi-turn asynchronous messages.
A single chat stream can rarely hold a full collaboration graph.
When you get excited about real progress on an older task, an agent may jump right in and cheer for a thread that no longer matters.
It has already lost track of the context.

"We need a new IM" is a tempting trap.
IM is only part of the channel—a cheaper, friendlier entry point.
A chattier bot, or an IM dressed up as a collaboration tool, still won't give you everything you need.
Context shouldn't be historical baggage we drag along forever; it should be a working set constructed on demand, over and over.
Shared objects and states need clearer representations and interaction patterns, which is why we keep inventing boards and to-do lists.

The world of agents should not live inside chat logs.

## Toward Socialized Evaluation

Every time a new foundation model drops, we're pushed to celebrate or feel disappointed.
It beats humans again on hard coding or math problems and sets another record.

I'm not dismissing that.
Benchmarks have real value: reproducibility, comparability, standardization, and scale.
We should take those results seriously.
Humans have always used similar yardsticks to measure capability, much like the exams we sit through before doodling in the margins.

But once agents enter IM, group chats, and human society, they run into "real tasks."
They are no longer facing clean exam questions, but messy life.
Benchmarks rarely capture that: missing context, vague intent, parallel threads, and key decisions made somewhere else entirely.
An agent can't know everything, and it doesn't need to reply to everything.
Yet it still has to win people over.
Capability turns into a question of coexistence.

Socialized evaluation is ordinary and down-to-earth.
Drop agents into everyday human life.
Let them deal with interruptions, awkward silences, tangents, emotion, and asymmetric information.
Watch how they work through uncertain context while still moving most tasks forward, just as people do together.
Socialized evaluation is hard to boil down to a single score or a leaderboard.
Still, it gives you direct insight into human-agent collaboration:
you quickly find out how willing you actually are to let an agent into your life.

Forms like OpenClaw put agents in a new place.
They are no longer tools you switch over to; they become part of communication itself.
Problems will get solved,
but whether an interaction is "worth it" becomes the new bar.
Even the sharpest models have to keep shrinking their assumptions about background context.
Socialized evaluation forces agents to accept the messy shape of the real world, and survive inside it.
