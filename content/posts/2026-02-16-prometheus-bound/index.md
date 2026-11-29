+++
title = "Prometheus Bound"
description = "Sessions, memory, and context for models and agents: construct, don't inherit."
date = 2026-02-16
slug = "prometheus-bound"

[taxonomies]
tags = ["agent", "session", "memory", "context", "architecture", "bub"]

[extra]
lang = "en"
+++

> This piece is dedicated to bub, and to my friends.

Over the past week, we validated our punch tape and anchor ideas on bub for the first time. Shoutout to Ming, and I'd also recommend reading his post, *"What Does It Take to Create a Claw?"* (a play on OpenClaw's lobster mascot).

Back to this post: I want to talk about another question. What do sessions, memory, and context actually mean to a model, or to an agent?

> In Greek mythology, Prometheus brought fire to humanity, and was then chained to the Caucasus, enduring punishment day after day.

To me, that feels like a metaphor for where we are right now.

![Source: my tweet from last October](prometheus-tweet.png)

---

## Session, a Concrete Problem

In the chatbot worldview of the past few years, a session has been the main unit for switching tasks, which naturally led to hard isolation between sessions. Even today, with OpenClaw everywhere, we are still deeply shaped by it:

> Question: When a user says "switch topics / start over", the process has already pinned the session at startup. Switching a symlink in this turn only affects the next turn. In your AI-native setup, how do you make "this single message" start cleanly in a new session? And in group chats where multiple topics run in parallel, how should sessions be organized?

(Context: from day one, bub grew up in group chats. I call this "socialized evaluation"—a more realistic way to test agents, which I plan to write more about later.)

A session is a form of hard isolation: sessions have no awareness of each other. A session can only move forward until the task is done or people lose interest, while the context window stays finite.

Over time, a few session patterns emerged:

- To stretch a single session over longer contexts, we got compaction and summaries.
- To let sessions share ancestors and branches, we got fork and merge.
- To reduce the complexity of the first two, we got handoffs. Punch tape and anchors were influenced by this as well.

All of these only solve single-session problems. What happens when the problem spans across sessions?

## Memory, a Failed Prototype

Even though memory has been huge over the past year, and many of my friends and colleagues have put serious effort into it, my take on memory is right there in the heading.

Memory mainly targets consistency across generations, roughly falling into two buckets:

- How do we keep consistency across conversations within the same system?
- How do we keep consistency across conversations in different systems?

Here is how a typical memory system works:

- As a user chats, relevant excerpts and preferences are extracted by a model and routed to a memory sidecar for storage and retrieval.
- Based on relevance to the user's question and the context budget, results are ranked, trimmed, and stuffed into a prompt template.
- That template then steers the model's response.

The overhead is guaranteed. Most memory systems claim that adding a smaller model or pre/post steps cuts token cost and latency (for instance, dropping the underlying facts behind each memory entry) while keeping quality good enough.

The real catch, though, is that consistency is never free:

- Extraction is lossy, and we put the model right in the middle of it. If you complain about hallucinations, why trust the extraction step?
- User preferences are broad and constantly shifting. The effort required to calibrate them is far higher than people expect. Anyone who has worked on knowledge graphs or GraphRAG can see this coming.
- Most "memoryless" approaches (such as Markdown-based ones) are really just embedding-less approaches. They still suffer from distortion and drift when you switch models.
- Because it sits as a sidecar, failures aren't supposed to break the main system—which also means you can't rely on getting the consistency you wanted.

Will the tokens and latency you saved earlier come back to bite you later? Memory looks full of traps. So what about context—is that the cleaner way out?

## Context, Another Sugar-Coated Trap

In the way people usually talk about context engineering, the basket holds everything: sessions, memory, external RAG pipelines, live web lookups, and data from business systems.

It's hard to think of anything that wouldn't get tossed into that basket. So in this worldview, context inevitably keeps growing until it hits a fixed window limit. That's where the obsession with context management starts: truncating, adding retrieval filters, writing hand-tuned rules, all trying to pack a big enough, high-quality context to solve the task.

Two counterexamples come to mind:

- In a well-known long-context benchmark, outside the GPT family, most models suffer a sharp drop in quality as context grows. And because every model has a different capability boundary, a context management scheme rarely carries over cleanly across models and agent systems.
- Another example is the "claws overwhelming Moonshot" episode: a Kimi engineer once advised users to lean on caching when building OpenClaw bots and to avoid peak hours to ease server load. When context management gets so convoluted that users are asked to schedule around load, something is broken. I'd even call it laziness in system design.

Abstraction leakage is a serious engineering problem. When everything leans on heavyweight context management, there are just too many ways for reliability to break down.

## Smarter, With Fewer Assumptions

From day one, bub was never designed as a "persistent conversation system." We built it to run over a single long log—an endless tape. Right out of the gate it had to deal with messy group chats where questions pop up, tasks form, and tasks end. In a setting that varied, every turn can have a fresh goal. It doesn't need, and can't assume, a single state that lives forever or a conversation history that must always be inherited.

Looking back at an idea that initially felt too bold to build, an endless punch tape with anchors has worked surprisingly well on bub. When we cross context boundaries or hit failures, recovery stays simple and dependable.

In real life, of course, there is no literal punch tape or milestone anchor. The real shift is an action: **construct, don't inherit.** When a task shows up, humans don't shove their entire history into working memory. We do two things: explore and choose.

- **Explore** can pull from history, external systems, memory, or live queries.
- **Choose** means discarding almost everything irrelevant and keeping only the minimal material needed.

Context engineering defaults to accumulation, extension, and managing growth. It assumes state must be carried forward, so it layers on caching, extraction, merging, compression, and forking. Every layer patches the same premise: history cannot be dropped. Yet in practice, none of them can hold enough history anyway.

Building bub gave me a simpler answer: history can be dropped. More precisely, history doesn't have to be inherited by default. It's just a library of raw material—query it when you need it, ignore it when you don't.

That's the real point of tape. It's not about keeping everything in view; it's about making read-on-demand possible. It turns state from an ongoing burden into an optional resource. Once context stops being a monotonically growing blob, caching is just an optimization rather than a lifeline; memory is just an index rather than a personality; a session is just a boundary rather than an identity.

Being smarter doesn't mean adding more machinery. It means assuming less.

## Simplicity

When I wrote down the title *"Prometheus Bound"*, I thought I was criticizing a form of bondage.

We love metaphors—picturing the model as stolen fire held back by clumsy engineering. Maybe it's not that dramatic. The model isn't imprisoned. It's just placed inside the wrong structure.

A task arrives, you construct context, finish the task, and stop.
Next turn, start fresh.
Once we stop building systems on top of "persistent state," a lot of complexity simply disappears.

When a system is clear enough, we don't need myths.
And we don't need Prometheus.

---

Of course, every system exists because it set out to solve a real problem. This post takes a critical tone to sharpen a point of view, not to claim those systems have no value.

Thanks again to bub and my friends for giving me the space to think this through and put it into words.

## Recommended Reading

- [What does it take to create a lobster?](https://frostming.com/posts/2026/create-a-claw/)
- [Reinventing the Punch Tape](/posts/reinvent-the-punch-tape/)
- [bub](https://github.com/psiace/bub)
- [AI Programming Is a New Framework](https://www.piglei.com/articles/ai-programming-is-a-new-framework/)
