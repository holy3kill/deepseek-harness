# A1. No privileged core

English | [中文](a1-no-privileged-core.zh.md)

This lesson establishes one judgment: in this repository the “core” is the set of plugins currently mounted on the shared context, not an engine you patch. The [architecture page](../architecture.md) owns the system map this lesson introduces.

## A common agent runtime

Many agent runtimes look like this:

```text
┌─────────────────────────────────┐
│  Hard-coded agent loop (engine)  │  ← changing behavior means editing this
│  ┌─────────┐ ┌─────────┐        │
│  │ tool A  │ │ tool B  │ plugins│  ← new work is allowed only here
│  └─────────┘ └─────────┘        │
│  Model adapter (sometimes swappable) │
└─────────────────────────────────┘
```

Tools are plugins; the loop is not. Intercepting every step before the model sees it means editing the engine, or waiting for a hook the engine authors add.

DeepSeek Harness rejects that split. [Architecture](../architecture.md#cordis) states that every part of the product is a plugin — model adapter, tool registry, session log, and the agent loop itself — so every part is replaceable from configuration. There is no privileged core to patch: you extend dsh by mounting a plugin beside the others.

```text
Shared context ctx
  ├─ ctx.sessions     ← session-log plugin
  ├─ ctx.tools        ← tool-registry plugin
  ├─ ctx.llm          ← LLM capability plugin
  ├─ ctx.agents       ← Agent interface and registry
  └─ ctx.agentLoop    ← default driver; also a plugin, replaceable
         ▲
         └── a policy plugin mounts on events; it does not edit the loop
```

The loop is the default driver, not a constitution. `core/agent` owns the public contract (`Agent`, `agent/*` events). `core/agent-loop` is one plugin that implements that contract. Extension plugins depend on the former so the driver stays swappable.

## The smallest plugin

The smallest plugin is an `apply` function the Loader calls:

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello'

export function apply(ctx: Context) {
  console.log('hello from my first plugin')
}
```

There is no product `main()`. A launcher creates the root `Context` and lets the Loader read `cordis.yml`. Which plugins mount, and with which config, comes from that YAML and the patches stacked on it. The shipped product is the same mechanism at a larger scale: [`dsh-base`](../../packages/bundle/base/README.md) is a longer composition; `web` and `headless` stack further layers. A running `dsh` **is** that plugin tree.

Three plugin forms exist. Use the function form until the plugin must occupy a `ctx.<key>` that others `inject`. The [first Cordis tutorial chapter](../cordis-tutorial/01-first-plugin.md) runs the function form; [chapter 3](../cordis-tutorial/03-services.md) covers `Service` subclasses.

## Three rules this path keeps using

**(1) Extend by mounting beside, not by editing a kernel.** Add behavior as a plugin on a documented extension point (an event, a registry, a seam). Change `agent-loop` only when those points cannot express the behavior, and update the architecture map in the same change.

**(2) Look up an implementation on `ctx.<key>`, do not import a concrete provider package.** A Consumer declares `inject: ['shell']` and waits for `ctx.shell`. Local bash, sandboxed bash, and a remote sandbox are the same service to the tool schema. Swapping a Service Provider must not force the model-facing contract to change. [Capability seams](../../.agents/notes/implemented/architecture/2026-06-13-capability-seams.md) own that split; lesson A7 returns to it.

**(3) A registration must be reversible.** Tools, listeners, and adapters install through `ctx.effect()` or `ctx.on()`. When the plugin unloads — including hot reload — those contributions disappear together. Lesson A3 returns to disposers. Without unwind, a live plugin tree leaks, and a privileged core reappears as leftover registrations.

## A thought experiment

Suppose every step must drop user messages that contain a password before they reach the model.

In a privileged-core runtime, that check lands as an `if` inside the loop.

In dsh, the check listens to the waterfall event `agent/pre-step`: rewrite or reject the claimed messages. The loop still drives; the policy is a neighboring plugin. A rejected or empty first claim still closes a durable turn that spent no step, so the log records the attempt. Lessons A6 and B5 return to that event. You do not need to write the listener in this lesson. You need the habit: ask which extension point a plugin should mount on, before asking which core file to edit.

## Leave unread in this lesson

Do not open `packages/core/agent-loop` yet. Reading the default driver first makes it look like an engine.

Do not memorize the package-group table. Lesson B1 owns that map.

Do not treat Cordis as only a dependency-injection container. Injection (`inject`) is one of five primitives; [the primer](../cordis-primer.md) lists them, and lesson A2 walks them.

## Check

Answer without looking back:

1. How can “there is no privileged core” and “there is a default loop” both be true?
2. What is the default way to extend dsh? When may the loop itself change?
3. Why must a tool plugin not import `dsh-bash-local`? What should it depend on instead?

Return to the [path](index.md).

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
