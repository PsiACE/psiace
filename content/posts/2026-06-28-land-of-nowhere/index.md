+++
title = "The Land of Nowhere"
description = "Looking back at bub and tape.systems six months later: self-evolution, unbounded sessions, and the underlying primitives of agent infra."
date = 2026-06-28
slug = "land-of-nowhere"

[taxonomies]
tags = ["agent", "bub", "tape", "context", "infra", "architecture"]

[extra]
lang = "en"
+++

> "Now you have this big tree and you're distressed because it's useless. Why don't you plant it in the Land of Nowhere, in the broad and borderless wilds..." — Zhuangzi, *Free and Easy Wandering*
>
> Six months on, looking back at [bub](https://github.com/bubbuild/bub) and [tape.systems](https://tape.systems), I want to share a few thoughts on self-evolution and agent infrastructure.

## Two Questions

I've been meaning to write something for a while, hesitating to start, until two interesting questions came up recently:

- Is Tape just a coined buzzword?
- Will bub add some form of self-evolution?

The first question is easy to answer. Any attempt to model a problem requires naming the right abstractions. Tape offers a simple, sturdy model that can express the main concepts people use for agent context: sessions, topics, memory, shared team context, and more. It may sound like a freshly coined term, yet it didn't come out of thin air.

In its design, Entry and View are standard terms; Anchor and Handoff come as a pair already seen in other agents (think of them as checkpoints and they make immediate sense). The name "Tape" itself simply reflects its shape: an append-only log that sits close to observability. Projects like [papercomputeco/tapes](https://github.com/papercomputeco/tapes) and [ServiceNow/TapeAgents](https://github.com/ServiceNow/TapeAgents) reached for the same word for similar reasons.

The second question is trickier, because what does "self-evolution" even mean for an agent? As a coding agent, bub—like many similar systems—can inspect its own traces, strip out noise, spot recurring instruction patterns, and distill reusable prompts and logic into scheduled routines. Features framed as "dreaming," "distilling," or "crystallizing" take careful design to produce those aha moments; they turn passive dependence on human input into something that feels self-directed, and they certainly deliver emotional appeal.

Still, I suspect "self-evolution" went off track the moment we started calling user preference logs "memory." Consumer-facing products naturally want names with intuition and pull. If we're genuinely talking about evolution, I'm much more interested in how to represent agent traces cleanly so they can improve the models themselves—[badlogic/pi-share-hf](https://github.com/badlogic/pi-share-hf) is a good example. After all, Agent = Model + Harness; I'm just not working on the model side right now.

That isn't the whole story of the past few months, though.

## Endless Sessions

When I first talked about Tape, all I wanted was a way to describe an unbounded session. Managing a sprawling list of separate sessions is hard, and you constantly need to pull back fragments from earlier ones.

At the time, I didn't think "memory" was a good mechanism, for two reasons:

- Most memory products back then were little more than LLM-generated user profiles, and calibrating those outputs is notoriously hard.
- If there is only one active session, building a whole extra layer just to carry preferences across products or sessions is probably over-engineering.

Recording everything as a structured log felt like the natural choice, because execution traces and tool feedback matter just as much as the chat messages themselves. After sitting with it for a while, I came to view memory as an index built on top of raw records—providing summaries and helping recall underlying facts. That perspective drew from Wey's [Nowledge Mem](https://mem.nowledge.co/) as well as my earlier work on GraphRAG. Over the months since, plenty of memory systems have drifted toward using traces as their foundation as well.

Because context windows are finite, we added Anchor and Handoff to mark task boundaries and step cleanly into a fresh window. Good designs tend to converge: Xiaomi's MiMo Code recently laid out a similar idea for [unbounded sessions](https://mimo.xiaomi.com/zh/blog/mimo-code-long-horizon), alongside Codex keeping compaction reliable over the past few months. While all of these aim for state continuity across long-running tasks, Tape had slightly broader ambitions—I even wrote a few variants and bub plugins to build consistent observability views and export datasets.

## Old Structures That Still Hold

Beyond supporting bub's group-chat and long-running workflows, Tape picked up some interesting community use cases and feedback.

In [tape x topic](https://blog.scnace.me/post/tapextopic/), Topic acts as a domain abstraction built on top of Tape's primitives to handle lifecycle management and topic threading, including long-lived topics that span across context windows. In [tape x bee](https://blog.scnace.me/post/tapexbee/), Bee models jobs, cron schedules, and workflows as profiled topics—so DAGs, templates, async tasks, and execution results all land back on the same Tape structure.

Tape isn't an outlier here. A few months later, [The Log is the Agent](https://arxiv.org/abs/2605.21997) also used an append-only event log as the source of truth to build a working graph supporting replay, fork, and lineage tracing.

Agents need a more unified space of facts to support diverse capabilities—not just chat transcripts, ad-hoc memory, and retrieval results. That is the older structure Tape validated, and it still holds up.

## New Infra

Right now, many teams are building tighter context and data loops for agents.

Directions like [mem9](https://mem9.ai/) and [db9](https://db9.ai/) wrap memory, search, databases, files, vectors, state, and observability into systems tailored for agents. There is real value there, though to me they still feel like application-layer answers to how an agent reads data, manages context, and closes feedback loops.

Debating whether agents should manage context on top of a filesystem or a database feels somewhat narrow as well. One side points out that models are trained heavily on CLI tools like `grep` and `ls`, so a filesystem abstraction feels natural; the other emphasizes everything databases already solve well—scale, multi-tenancy, permissions, indexing, transactions, and queries. Even if a filesystem interface ends up built on top of a database, the debate itself shows we are still reaching for containers from the old world to understand how agents relate to data.

Still, as frostming put it when we talked about sessions earlier: a session is just a cheap, handy abstraction for isolating context—if it works well, why throw it away and make life harder for yourself? The same goes for filesystems and databases. They are practical tools, and there is no reason to discard them just for the sake of conceptual purity.

Handy as they are, I still think we should pay closer attention to the primitives that keep showing up whenever agents interact with data, such as branch and checkpoint. They aren't features tied to a single app. They describe how an agent's actions exist over time: how they are recorded, restored, forked, merged, re-entered, and assembled into context, observability views, or training data.

[Durable Streams](https://durablestreams.com/), which I came across recently, is another interesting take. It calls itself a data primitive for the agent loop. Like [Tape](https://tape.systems/), it approaches agent execution from an infrastructure angle; the difference is that Durable Streams focuses more on streaming protocol and transport primitives, whereas Tape cares more about how facts are recorded, organized, and derived.

I'm also interested in [DeltaDB](https://zed.dev/blog/introducing-deltadb). Zed describes it as capturing every operation between commits so code, conversations, and edits can be traced back to one another. That is close to something Xuanwo and I talked through when he was building Luban: using Tape for collaboration so both humans and agents can drop anchors to mark key moments while every action stays tracked, forming a complete trail of how a task evolved.

So this new infra isn't meant to replace topics or workflows.

It acknowledges that those structures work, and keeps asking what primitives sit underneath them—not how to wrap a database for agents, but how an agent's stream of facts should exist in the first place.

## Closing

Huizi complained that the great tree was useless; Zhuangzi suggested planting it in the Land of Nowhere, where at least it would be spared the axe.

Maybe bub and tape are much the same: no rush to be trimmed into something "useful" by today's measuring stick. Better to let them sit in open ground for a while. Thanks to everyone who talked through these questions with me along the way.
