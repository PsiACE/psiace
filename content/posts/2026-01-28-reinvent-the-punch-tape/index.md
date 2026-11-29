+++
title = "Reinventing the Punch Tape"
description = "An agent has only one deterministic session: perpetual, never ending, never forking, only moving forward."
date = 2026-01-28
slug = "reinvent-the-punch-tape"

[taxonomies]
tags = ["agent", "memory", "context", "architecture", "log", "session"]

[extra]
lang = "en"
+++

> Hi, I'm [PsiACE](https://github.com/PsiACE). This idea first came to me about four months ago while I was still working on better GraphRAG. I've spent the past few years working on agents and databases; feel free to check out my earlier posts.

## TL;DR

Agent systems easily grow complex: forking, rollback, short-term and long-term memory, and elaborate compression or truncation schemes.

The more machinery we pile on, the harder the behavior becomes to predict. I think it's time to reinvent the punch tape: an agent has only one deterministic session. It is perpetual, never ending and never forking, only moving forward. Along that endless tape, you can reliably retrieve the small slice of context you need at any given moment.

**Let interactions unfold as naturally as they do in the real world.**

Real human interaction never forks into parallel, equally real timelines, nor does it erase what happened through a rollback. Conversations wander off-topic, correct mistakes, switch tasks, or move into a new phase, all along the same continuous timeline.

## The Endless Tape

**The foundation of an agent should be a long tape**—in other words, a log.

Beyond plain chat history, the log should record what actually happened: a tool result, a key decision, a phase transition, all appended as facts. Once a fact is written, it is never mutated or replaced with a lossy substitute.

You can always go back to any point in time and see what really happened, not a version that was later revised, compressed, or rewritten. The point of the log is not just to let the model read back through history, but to make the agent's behavior verifiable.

On top of this long tape, **the agent computes state**.

Rather than relying on "memory" that swaps out facts for summaries or compressed text, we should compute current state from the log to support queries and context assembly. It works much like a materialized view in a database: it can be discarded, rebuilt, and traced back to its source.

At any point, the system simply picks a starting point, rebuilds state from the log, and keeps going.

That is what anchors are for.

Rebuilding state from the start of the log every time eventually gets slow and runs into context limits. **Anchors mark explicit starting points for rebuilding state**, saying: "from here on, the state is stable enough to continue." Anchors don't delete history or summarize it. They just tell the system where to start counting.

An anchor is usually created by a handoff. When the agent notices that the phase has shifted, or that continuing from the current anchor would clutter the state, it performs a handoff: it appends the minimal structured state needed for the next phase, sets a new anchor, and rebuilds from there going forward.

What gets packaged here is not a summary of the past, but working state for the next phase. The full history remains intact in the log. The thread never breaks or forks; it just keeps moving forward.

## The Wheel Rolls Forward

**Agents don't really fork.**

Forking creates multiple equally real futures, whereas the real world only has one "now." You can change direction, but you can't split what already happened into a separate timeline.

Most cases that look like they need forking are more naturally expressed as handoffs. You don't need a parallel thread; you just acknowledge that you've entered a new phase. You stay on the same thread and rebuild state from a new anchor. The past remains in the log, ready to be queried and referenced at any time, without turning into a parallel universe.

Likewise, **agents don't really roll back.**

Rollback means undoing what already happened, but in real interaction we correct mistakes by adding new facts, not erasing old ones. From an engineering standpoint, rollback changes state, yet we should only let new facts change state rather than letting old facts disappear.

What people call a "rollback requirement" is really a context assembly problem. You want to ignore certain fragments in this run, emphasize others, and steer the model in a different direction. That doesn't require mutating the log or reverting to an old state; it just means selecting a different working set when assembling context.

**Agents don't really need "memory tricks" either.**

Multi-layer summaries, repeated compression, and elaborate heuristics may help in the short term, but over time they introduce noise and uncertainty, making behavior harder to explain. It gets harder and harder to tell what is a fact, what is a model-generated generalization, and what is residual error from compression.

Retrieval and recall from history are still necessary. You can pull raw excerpts from earlier in the same thread, or bring in evidence from external sources, and temporarily include them in the current context. What you should never let happen is lossy compression quietly replacing history.

## The New Punch Tape Computer

That keeps the design simple.

Maintain one thread that only moves forward, continuously appending facts. Use anchors to mark phase transitions, use context assembly to bound each run's window, read from history and external sources on demand, and never let lossy summaries become the new source of truth.

Agents should build on everything we've already learned in storage, computing, and systems engineering. "More reliable interaction" will beat "smarter memory."
