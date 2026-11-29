+++
title = "Agent Has No Secret"
description = "Events, queues, and CRUD—plus a model layer. A working feedback loop beats hand-waving."
date = 2025-08-14
slug = "agent-has-no-secret"

[taxonomies]
tags = ["agent", "event-driven", "huey", "eventure", "queue", "crud", "llm", "architecture"]

[extra]
lang = "en"
mermaid = true
+++

> I'm [PsiACE](https://github.com/PsiACE). My recent work focuses on agents and RAG: **less mystique, more working loops**—building systems that are easy to explain, reliable to run, replayable, and swappable.

## TL;DR

- **Agents are not a new religion.** Underneath, it's still engineering with events, queues, and CRUD—with a model layer plugged in.
- Share one EventBus across `agent.*` and `huey.*` events, print every event as it happens, and use a Cascade tree view at the end to inspect causality and timing.
- **Single-file, runnable demo**: see the events first, then the causality, then the result.

![Cascade Viewer](cascade-viewer.png)

---

## Why Write This (And Why This Way)

- I'm tired of debating "how to draw an elaborate agent architecture diagram." What I care about is **making systems easy to explain, graceful when they fail, and transparent to inspect**.
- This post comes with a single-file demo: a shared bus, strict ReAct, combined causality and timing, and out-of-the-box observability—**ready to run**.

## How I Did It

### Core Design Principles

- **Shared EventBus**: Agent, ToolExecutor, Storage all publish to the same bus.
- **Strict ReACT**: Thought → Action → Action Input → Observation → Final Answer.
- **Causality + Timing**: Each user input advances `tick`; each Observation advances `tick`; `Action → huey.* → Observation` is linked through parent-child relationships.
- **Immediate Observability**: Print every event in real-time; finally use tree-shaped Cascade Viewer for time-based review.

### Event Flow (Overview)

```mermaid
graph TD
  User([User]) --> Agent
  Agent -->|publish Action| EventBus
  EventBus -->|agent.action| ToolExecutor
  ToolExecutor -->|huey.task| Huey
  Huey --> Storage[(EventureMemoryStorage)]
  Storage -->|huey.queue.* / huey.data.*| EventBus
  ToolExecutor -->|publish Observation| EventBus
  EventBus --> Agent
  EventBus --> EventLog
  EventLog --> Renderer[Cascade Viewer]
```

## How Is This Different from "Traditional Architecture"?

- **No difference**: Events, queues, CRUD were already there; just connected models as collaborators.
- **No hype**: No design that fails when the word "intelligent" is removed; it's reliable, explainable, and easier to implement.

## Minimal Skeleton (Excerpt)

### Event-driven storage wrapper

```python
class EventureMemoryStorage(MemoryStorage):
    def __init__(self, event_bus: EventBus):
        super().__init__("huey")
        self.bus = event_bus

    def enqueue(self, data, priority=None):
        super().enqueue(data, priority=priority)
        self.bus.publish("huey.queue.enqueue", {
            "data": data,
            "priority": priority
        })
```

### Tool with self-description

```python
def tool_echo(params: dict) -> dict:
    """Echo back text. Args: {"text": string} Returns: {"ok": bool, "echo": string}"""
    return {"ok": True, "echo": str(params.get("text", ""))}
```

### ReACT loop (Core Idea)

```python
while True:
    resp = client.chat.completions.create(model=model, messages=history)
    assistant = resp.choices[0].message.content or ""
    call = extract(assistant)

    if call:
        action_id = uuid4()
        bus.publish("agent.action", {"id": action_id, **call})
        # wait for agent.observation(id==action_id) and append as Observation
        continue

    return assistant
```

## Principles I Follow

- **Feedback loop first, fancy features later**: Get "events → queue → state changes → ReACT" working before optimization.
- **Causality and timing are first-class citizens in engineering**: tick expresses update cycles; parent-child expresses trigger chains.
- **Observability first**: When systems can explain themselves, optimization has a foundation.
- **Replaceable**: Bus is stable, backend can be swapped (memory → Redis), models can be swapped (vendor/version).

## How to Run (Single Terminal)

### Code Location

Check the code at [PsiACE/psiace](https://github.com/PsiACE/psiace) to get the latest version in `demo` folder.

- [agent_has_no_secret.py](https://github.com/PsiACE/psiace/blob/main/demo/agent-has-no-secret/agent_has_no_secret.py)
- [README.md](https://github.com/PsiACE/psiace/blob/main/demo/agent-has-no-secret/README.md)

### Running Steps

1. Configure `.env` (OpenRouter recommended; OpenAI also works)
2. `python agent_has_no_secret.py`

### What You'll See

- **Real-time event stream** (with colors): `user.input`, `agent.thought`, `agent.action`, `huey.data.*`, `agent.observation` …
- A green **Final Answer** panel
- A **tree-shaped Cascade Viewer** grouped by tick: under `agent.action` you can see the parent-child hierarchy of `huey.data.*` and `agent.observation`

---

## Final Thoughts

I admire engineers who can **explain things clearly and make them work**. There is no mystery to agents:

- Get the feedback loop working first, then add fancy features.
- Make causality and cost visible first, then talk about making it "smarter."
