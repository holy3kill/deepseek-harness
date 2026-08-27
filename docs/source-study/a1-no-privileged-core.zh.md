# A1. 没有特权内核

[English](a1-no-privileged-core.md) | 中文

本节只建立一项判断：在本仓库里，「核心」是此刻挂在共享上下文上的那组插件，而不是一段供你打补丁的引擎。本节引入的系统地图归[架构页](../architecture.zh.md)所有。

## 一种常见的 agent 运行时

许多 agent（智能体）运行时是这样分层的：

```text
┌─────────────────────────────────┐
│  Hard-coded agent loop (engine)  │  ← changing behavior means editing this
│  ┌─────────┐ ┌─────────┐        │
│  │ tool A  │ │ tool B  │ plugins│  ← new work is allowed only here
│  └─────────┘ └─────────┘        │
│  Model adapter (sometimes swappable) │
└─────────────────────────────────┘
```

工具是插件，循环不是。若要在模型看见每一步之前拦截，就得去改引擎，或等引擎作者增加 hook。

DeepSeek Harness 拒绝这种拆分。[架构](../architecture.zh.md#cordis)写明：产品的每一部分都是插件，包括模型适配器、工具注册表、会话日志，以及 agent loop 本身，因此每一部分都可以从配置替换。不存在需要打补丁的特权内核：扩展 dsh 的方式是把插件挂载到其他插件旁边。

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

循环是默认驱动器，不是宪法。`core/agent` 拥有公开约定（`Agent`、`agent/*` 事件）。`core/agent-loop` 是实现该约定的一个插件。扩展插件依赖前者，驱动器才能被换掉。

## 最小插件

最小插件就是 Loader 调用的 `apply` 函数：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello'

export function apply(ctx: Context) {
  console.log('hello from my first plugin')
}
```

产品没有 `main()`。启动器创建根 `Context`，让 Loader 去读 `cordis.yml`。挂载哪些插件、以什么配置挂载，都来自这份 YAML 以及叠在其上的 patch。已交付产品只是同一机制的放大：[`dsh-base`](../../packages/bundle/base/README.zh.md) 是一份更长的组合；`web` 与 `headless` 再往上叠层。运行中的 `dsh` **就是** 那棵插件树。

插件有三种形态。在插件必须占据一个供他人 `inject` 的 `ctx.<key>` 之前，使用函数形态。[Cordis 教程第 1 章](../cordis-tutorial/01-first-plugin.zh.md)运行函数形态；[第 3 章](../cordis-tutorial/03-services.zh.md)介绍 `Service` 子类。

## 本路径会反复使用的三条规则

**（1）扩展是并排挂载，不是修改内核。** 把行为做成插件，挂到已有文档记录的扩展点上（事件、注册表、seam）。只有这些扩展点无法表达该行为时，才改 `agent-loop`，并在同一次改动中更新架构地图。

**（2）通过 `ctx.<key>` 查找实现，不要导入某个具体的提供方包。** Consumer 声明 `inject: ['shell']`，并等待 `ctx.shell`。本地 bash、沙箱 bash 和远程沙箱，对工具 schema 来说是同一个服务。替换 Service Provider 不得迫使面向模型的契约一起变。[能力 seam](../../.agents/notes/implemented/architecture/2026-06-13-capability-seams.zh.md) 拥有这一拆分；A7 会回到这里。

**（3）注册必须可撤销。** 工具、监听器和适配器通过 `ctx.effect()` 或 `ctx.on()` 安装。插件卸载时（包括 HMR（热模块替换）），这些贡献一并消失。A3 会回到 disposer（资源释放函数）。若不能撤销，活的插件树就会泄漏，特权内核会以残留注册的形式再次出现。

## 一个思想实验

假设每一步都必须在用户消息到达模型之前丢掉其中含密码的内容。

在有特权内核的运行时里，这道检查会变成循环内部的一段 `if`。

在 dsh 里，这道检查监听 waterfall（瀑布式事件） `agent/pre-step`：改写或拒绝已领取的消息。循环继续驱动；策略是旁边的插件。首次领取被拒绝或被改写为空时，仍会关闭一个不含步骤的持久轮次，因此日志会记录这次尝试。A6 与 B5 会回到该事件。本节不必写出这个监听器。需要形成的习惯是：先问插件应挂在哪个扩展点上，再问该改哪份核心文件。

## 本节先不要读

先不要打开 `packages/core/agent-loop`。一上来就读默认驱动器，会把它误认成引擎。

先不要去记包分组表。那张地图归 B1。

不要把 Cordis 只理解成依赖注入容器。注入（`inject`）是五个原语之一；[入门](../cordis-primer.zh.md)列出了它们，A2 会逐一讲解。

## 自测

不翻阅前文，试着回答：

1. 「没有特权内核」和「有一个默认循环」如何同时成立？
2. 扩展 dsh 的默认方式是什么？什么情况下才可以改循环本身？
3. 为什么工具插件不得 `import` `dsh-bash-local`？它应该依赖什么？

回到[路径](index.zh.md)。

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
