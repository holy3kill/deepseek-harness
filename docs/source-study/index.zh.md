# 源码研读

[English](index.md) | 中文

本教程是阅读 DeepSeek Harness 的有序路径：先讲插件哲学，再讲运行时地图，然后沿已交付源码一次跟一条调用链。每节按约十分钟阅读量编写。[架构页](../architecture.zh.md)仍是查阅用地图；[Cordis 教程](../cordis-tutorial/index.zh.md)仍是动手走 Cordis 的教程。本路径不替代二者。

学完后，面对任意包你应能回答：它扮演 Service Definition、Service Provider、Consumer 中的哪一角色；它向哪个 `ctx.<key>` 贡献，卸载时该贡献会不会撤销；它改的是持久会话日志、进行中的 `agent/*` 事件，还是某个能力 seam。

## 怎么读

按阶段顺序进行。阶段 A 不必打开 `packages/`。阶段 B 会点名包，但只跟谁驱动谁，不追算法。阶段 C 每节只跟一条调用链。

带链接的课节已经发布。没有链接的标题仍属于本路径，只是文件尚未落地；在已发布的哲学课节之前，不要跳去跟源码调用链。

每节已发布课节以问题收尾。先回答这些问题，再打开下一份文件。

## 三个问题

阅读任何包之前，先回答：

1. 它扮演 Service Definition、Service Provider、Consumer 中的哪一角色？
2. 它向哪个 `ctx.<key>` 贡献，插件卸载时该贡献会不会撤销？
3. 它改的是持久会话日志、进行中的 `agent/*` 事件，还是某个能力 seam？

答不上来，就停下来，回到拥有该概念的那一节。

## 阶段 A — 设计哲学

阶段 A 结束时，你应能解释默认循环为何可替换。

| 课节 | 主题 | 读完后你能说出 |
|---|---|---|
| [A1. 没有特权内核](a1-no-privileged-core.zh.md) | 万物皆插件 | 为什么给核心引擎打补丁是错误的扩展方式 |
| A2. Cordis 五个原语 | 插件、上下文、inject、事件、可逆副作用 | 本 harness 所基于的运行时用语 |
| A3. 注册即副作用 | `ctx.effect()` / `ctx.on()` | 为什么一项贡献必须在卸载时撤销 |
| A4. 服务与 `inject` | 通过 `ctx.<key>` 查找 | 为什么加载顺序来自服务依赖，而不是 YAML 列表位置 |
| A5. 事件就是扩展点 | 会话、agent（智能体）与能力事件 | 动手写代码之前如何选定事件域 |
| A6. waterfall（瀑布式事件）语义 | 调用 `next()` 才委托；不调用就是短路 | 监听器何时可以替换结果 |
| A7. 能力 seam 的三种角色 | Service Definition / Service Provider / Consumer | 为什么替换后端不得牵动面向模型的契约 |
| A8. 模型可见即已记录 | 会话日志是模型上下文的来源 | 为什么新增一项模型可见输入需要一条会话事件 |
| A9. Profile、组合包与 patch | 启动时的插件树 | 运行中的 `dsh` 如何由各层组合而成 |
| A10. 新行为往哪挂 | 架构页的扩展表 | 一项新功能应挂到哪个扩展点 |

## 阶段 B — 运行时骨架

阶段 B 结束时，你应能在不打开循环实现的前提下，说出脊柱包和默认轮次流程。

| 课节 | 主题 | 读完后你能说出 |
|---|---|---|
| B1. 仓库地图 | `packages/` 分组 | core 是脊柱；其余分组是 seam 与适配器 |
| B2. 启动路径 | Loader、`cordis.yml`、patch 各层 | `dsh` 如何变成一棵插件树 |
| B3. 核心脊柱 | session、system-prompt、tools、agent、agent-loop、llm | 哪个包拥有哪个 `ctx` 键 |
| B4. 轮次、步骤与 Round | 三个时间尺度 | 为什么这三个词不能混用 |
| B5. 一轮 turn | 从 `turn/start` 到 `turn/end` | 默认驱动器的顺序 |
| B6. 会话日志 | `deriveMessages()` | fork、恢复和 UI 都从同一条流投影 |
| B7. 工具流水线 | `tools/pre-execute` → `execute` → `post-execute` | 策略在何处包装分派 |
| B8. Agent 作用域 | `agent.ctx` | 按 agent 注册，且没有子树继承 |
| B9. 典范 seam：shell | `dsh-shell` / `dsh-bash-local` / `dsh-tool-bash` | 同一家族里的三角色拆分 |
| B10. 执行世界 | fs、subprocess、sandbox | 为什么改提供方会把 Bash、PTY 和 LSP 一并搬走 |

## 阶段 C — 跟一条调用链

阶段 C 结束时，你应能把一条用户消息追到已记录的结果，并能按实操手册添加一个最小的面向模型的工具。

| 课节 | 主题 | 读完后你能说出 |
|---|---|---|
| C1. 用户消息 | 从 inbox 到 `user/message` | 输入如何成为持久事实 |
| C2. `agent/pre-step` | 准许、改写或拒绝 | 模型被允许看见什么 |
| C3. 模型流 | `agent/request` → `llm/stream` → `assistant/chunk` | token 如何变成日志事件 |
| C4. 从工具调用到结果 | 从 `tool/call` 到 `tool/result` | 一次真实调用上的执行流水线 |
| C5. 提示词组装 | 已注册的片段与工具 schema | 各插件如何汇入同一次请求 |
| C6. 审批与权限 | `tools/pre-execute` | 调用在何处被拒绝 |
| C7. Subagent 委派 | 新会话还是委派一轮 | 一个 `ctx.subagent` 接口背后藏了什么 |
| C8. Web UI 渲染 | `session/event` | 为什么 UI 不导入循环 |
| C9. 卸载 | fiber 卸载时的 disposer（资源释放函数） | 工具及其监听器如何一并消失 |
| C10. 添加工具 | 实操手册路径 | 一次针对 `ctx.tools` 的最小注册 |

## 权威出处

本路径所教的事实归其所有者。用本教程获取顺序与练习；查阅行为时打开链接页。

- [架构](../architecture.zh.md) — 组合、核心包、轮次流程、扩展点
- [Cordis 入门](../cordis-primer.zh.md) — Cordis 的五个原语
- [词汇表](../glossary.zh.md) — seam、作用域、轮次、步骤、Round
- [能力 seam](../../.agents/notes/implemented/architecture/2026-06-13-capability-seams.zh.md) — 三种角色为何拆分

从 [A1. 没有特权内核](a1-no-privileged-core.zh.md) 开始。

[![](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)
