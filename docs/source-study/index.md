# Source study

English | [中文](index.zh.md)

This tutorial is an ordered path through DeepSeek Harness: first the plugin philosophy, then the runtime map, then one call chain at a time in the shipped source. Each lesson is sized for about ten minutes of reading. The [architecture page](../architecture.md) remains the lookup map; the [Cordis tutorial](../cordis-tutorial/index.md) remains the hands-on Cordis walkthrough. This path does not replace either.

The outcome is a set of questions you can ask of any package: which of Service Definition, Service Provider, and Consumer it plays; which `ctx.<key>` it contributes to, and whether that contribution unwinds on unload; whether it changes the durable session log, in-flight `agent/*` events, or a capability seam.

## How to read

Work the phases in order. Phase A does not require opening `packages/`. Phase B names packages but follows who drives whom, not algorithms. Phase C follows one call chain per lesson.

A lesson with a link is published. A title without a link is part of the path and waits for its file; do not skip ahead to source traces before the published philosophy lessons.

Each published lesson ends with questions. Answer them before opening the next file.

## Three questions

Before reading any package, answer:

1. Which of Service Definition, Service Provider, and Consumer does it play?
2. Which `ctx.<key>` does it contribute to, and does that contribution unwind when the plugin unloads?
3. Does it change the durable session log, in-flight `agent/*` events, or a capability seam?

If those answers are missing, stop and return to the lesson that owns the missing idea.

## Phase A — Design philosophy

Phase A ends when you can explain why the default loop is replaceable.

| Lesson | Topic | After this lesson |
|---|---|---|
| [A1. No privileged core](a1-no-privileged-core.md) | Everything is a plugin | Why patching a core engine is the wrong extension |
| A2. Five Cordis primitives | Plugin, context, inject, events, reversible effects | The runtime vocabulary this harness is built on |
| A3. Registrations are effects | `ctx.effect()` / `ctx.on()` | Why a contribution must unwind on unload |
| A4. Services and `inject` | `ctx.<key>` lookup | Why load order comes from service dependencies, not YAML list position |
| A5. Events are extension points | Session, agent, and capability events | How to pick a domain before writing code |
| A6. Waterfall semantics | `next()` delegates; omitting it short-circuits | When a listener may replace the result |
| A7. Capability-seam roles | Service Definition / Service Provider / Consumer | Why swapping a backend must not churn the model-facing contract |
| A8. Model-visible means logged | Session log as source of model context | Why a new model-visible input needs a session event |
| A9. Profile, bundle, and patch | Boot-time plugin tree | How a running `dsh` is layered composition |
| A10. Where new behavior goes | Architecture extension table | Which extension point a new feature should mount on |

## Phase B — Runtime skeleton

Phase B ends when you can name the spine packages and the default turn flow without opening the loop implementation.

| Lesson | Topic | After this lesson |
|---|---|---|
| B1. Repository map | `packages/` groups | Core is the spine; other groups are seams and adapters |
| B2. Boot path | Loader, `cordis.yml`, patch layers | How `dsh` becomes a plugin tree |
| B3. Core spine | session, system-prompt, tools, agent, agent-loop, llm | Which package owns which `ctx` key |
| B4. Turn, step, and round | Three time scales | Why those words are not interchangeable |
| B5. One turn | `turn/start` through `turn/end` | The default driver sequence |
| B6. Session log | `deriveMessages()` | Fork, resume, and UI all project the same stream |
| B7. Tool pipeline | `tools/pre-execute` → `execute` → `post-execute` | Where policy wraps dispatch |
| B8. Agent scope | `agent.ctx` | Per-agent registration without subtree inheritance |
| B9. Canonical seam: shell | `dsh-shell` / `dsh-bash-local` / `dsh-tool-bash` | The three-role split in one family |
| B10. Execution world | fs, subprocess, sandbox | Why retargeting providers moves Bash, PTY, and LSP together |

## Phase C — Follow a call chain

Phase C ends when you can trace one user message to a logged result, and when you can add a minimal model-facing tool by following the cookbook.

| Lesson | Topic | After this lesson |
|---|---|---|
| C1. User message | Inbox to `user/message` | How input becomes a durable fact |
| C2. `agent/pre-step` | Admit, rewrite, or reject | What the model is allowed to see |
| C3. Model stream | `agent/request` → `llm/stream` → `assistant/chunk` | How tokens become log events |
| C4. Tool call to result | `tool/call` to `tool/result` | The execute pipeline on a real call |
| C5. Prompt assembly | Registered sections and tool schemas | How plugins join one request |
| C6. Approval and permission | `tools/pre-execute` | Where a call is denied |
| C7. Subagent delegation | Fresh session versus delegated turn | What one `ctx.subagent` interface hides |
| C8. Web UI render | `session/event` | Why the UI does not import the loop |
| C9. Unload | Disposer on fiber dispose | How a tool and its listeners disappear together |
| C10. Add a tool | Cookbook path | A minimal registration against `ctx.tools` |

## Authority

Facts this path teaches live in their owners. Use this tutorial for order and exercises; look up behavior on the linked page.

- [Architecture](../architecture.md) — composition, core packages, turn flow, extension points
- [Cordis primer](../cordis-primer.md) — the five Cordis primitives
- [Glossary](../glossary.md) — seam, scope, turn, step, round
- [Capability seams](../../.agents/notes/implemented/architecture/2026-06-13-capability-seams.md) — why the three roles split

Start at [A1. No privileged core](a1-no-privileged-core.md).

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
