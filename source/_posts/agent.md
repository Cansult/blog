---
title: Agent 入门 [WIP]
categories: 学习笔记
tags:
  - LLM
  - Agent
mathjax: true
abbrlink: 3471
date: 2026-11-10 19:16:15
---

You are a helpful agent.

<!--more-->

# 什么是 Agent

这个问题好像有点太哲学了

> An agent is anything that can be viewed as perceiving its environment through sensors and acting upon that environment through actuators.

> - Workflows are systems where LLMs and tools are orchestrated through predefined code paths.
> - Agents, on the other hand, are systems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks.

从产品来看 agent 就是给个 `/goal` 就能完成任务; 现在还需要和人多轮交互还是模型水平问题 (goal 不够明确算不算模型水平问题呢, 或许以后能足够强了不需要人传达任务了?)

从实现来看就是个维护上下文的循环

```
while (!done): 
    context.append(curl chat/completion context);
```

模型、人、工具都可以改上下文, 直到最终有个特殊上下文表示任务完成了

## 能力

### 来源

- llm:
    - 预训练
    - SFT
    - RL
- harness:

### tool call

- llm: SFT
- harness: 调用对应的 Grammar-constrained decoding
    - 在选择 logits 的时候把非法的 token 概率先置零

有几类:

- control call
- infomation
- code exec: 
    - Code as a meta-tool 代码确实很强大, 想要什么自己写
- ...

优化:

- 并行工具调用

mcp: 好像有点死了

去年 mcp 火的时候还想过专门搞一个模型来选用哪个 mcp; 可惜那时候上下文太短了

skill: 说明书

- 尽可能结构化
    - 其实人在读结构很烂的说明也可以做到拿到相关的部分扔掉不相关的部分; 
        - 可能需要一些对上下文的挑选和删除; 
        - 或者干脆起个子 Agnet 来干这种脏活; 
            - 现在大家是不是已经这样做了
- 渐进式披露: 也是为了避免污染上下文
- prompt skill 和 code skill

### 记忆

- 上下文
- 外部文件
    - 经历
    - 事实
    - 技能: induced skill
        - 可以主动训练 skill induce 能力
- 模型权重

从内容来看: 

- 事实:
- 经验:
- 情景: 可以提取事实和经验

### 上下文管理

- llm: 长上下文 SFT
- harness: 压缩、记忆、子 Agent

压缩: 

- 尽量保留头尾 (更重要), 压缩中间
- 压缩 tool call
- 反复压缩可能的信息损失:
    - 把文件路径、版本约束等精确信息结构化保存, 避免压缩
    - 或许压缩过的可以判断下要不要再压缩?
    - 保留原始数据随时可以查证
- 基于后续能否继续进行任务评估压缩的效果 (上下文既是模型过去工作的路径, 又是要展示给后续工作的背景?)

### 复杂工作

- llm: 增加复杂任务的训练数据
- harness: plan/拆解工具、子 Agnet
    - 多 Agent 协作中, 一般来说更强的 manager 比更强的 worker 更能提升成功率

- 模块化: 复杂任务需要结构化执行
    - 和所谓的模型编排工作流是不是挺像的; 就是只执行一次
    - cot 可以看做一种原始的 plan, 但是没有分割, 没有检查
    - 分别训练 planner 和 executor
        - 从执行轨迹中提取 plan
        - ...
- 反馈
    - llm 这种概率机器难免犯错, 重点在于观察、验证和从错误中恢复 (replan)
    - llm 的语料很多来自人类; 但是 llm 所处的环境不一定能用人类的经验
        - 比如人走路、动手很简单, 某些环境 agent 甚至不能动
    - 人在思考的同时仍然可以低成本的观察世界, llm 比较难; 这就牵扯到学而不思则罔思而不学则殆的问题
        - (唉不过眼看都要 2027 了, llm 居然还需要人来选择思考强度, 还是有点诡异)
        - (不过人在不同场景是不是也有思考强度的区别, 做作业开个低, 重要的考试开个 ultra)
    - 显式给出把握
- 长任务
    - 出错概率更高
        - 随着任务执行, 单步正确率还会进一步下降 (后续的单步执行正确率依赖前文的错误程度)
            - 模型更大时能更好的理解上下文, 有时反而更可能被上文中的错误误导
        - 区分信源
        - 拆成多个小任务
            - 自适应拆分
            - 递归拆分
            - 训练拆分能力
- 约束
    - plan 阶段的安全性限制
    - 人类 review
    - 有些约束是全局的, 拆分任务的时候需要能在最后 merge 的时候符合 (比如总预算)

#### coding

数据: 

- 挖代码填空: 双向注意力限时回归?
- 问题定位

Loss: 

- 代码结构比较
    - 代码文本
    - 加权代码文本
    - 语法树
- 实机测试

### 环境操作

- llm: 环境相关的后训练
- harness: 提供操作环境的工具

### 安全

- llm: RL
- harness: sandbox、护栏、权限管理、轨迹监控

{% note info %}

## 古典时代

- Rational Agent: 最大化得分的期望
- BDI: 划分 Belief, Desire (`/goal`?), Intention
- POMDP: Agent 观测到的不一定是真实的环境, 在马尔可夫决策过程的基础上增加 belief state 的维护

## 现代

- CoALA: 记忆、动作、决策; 有点像 BDI?
- Deliberative/Reactive: 开不开 plan?
- ReAct: 推理行动交替

{% endnote %}

# 常见实现

## dsh

### context

结构如下:

- session: 完整会话, 所有要发给模型的部分
- turn: 两次用户交互 (比如发送一条消息) 之间的部分
- step: 两次模型调用之间的部分

#### compact

- pruneContent: 直接删过长的 `tool_result` 内容, 只保留首尾
- Autocompact: 到阈值后的自动 `/compact`; 近期的内容会原样保留, 避免拆散 `tool_call` 和 `tool_result`

### tool



### cordis

```typescript
import type { Context } from '@deepseek-ai/cordis'

export const name = 'lifecycle-demo'

function heartbeat(ctx: Context) { // 插件的函数体在 ctx.plugin 中注册, 但不是立即同步执行, 而且可能需要等条件满足之类的 
  console.log('heartbeat plugin loading')
  ctx.effect(() => { // 传入 ctx.effect 中的 callback 会被立即同步执行
    const timer = setInterval(() => console.log('tick'), 200)
    return () => {
      clearInterval(timer)
      console.log('heartbeat cleaned up')
    } // 这里返回的 disposer 被注册给框架, 可以通过框架返回的 fiber 调用
  })
}

export function apply(ctx: Context) {
  // Mount a child plugin and keep its fiber to dispose it later.
  const fiber = ctx.plugin(heartbeat) // ctx.plugin 将函数作为插件处理; 如果传入的是 Service 就是调 new construtor 之类的
  // The demo timer is itself an effect: if THIS plugin is unloaded first,
  // the pending callback is cancelled instead of firing on a dead app.
  ctx.effect(() => {
    const timer = setTimeout(async () => {
      await fiber.dispose()
      console.log('disposed')
      process.exit(0)
    }, 700)
    return () => clearTimeout(timer)
  })
}
```

#### 触发器

```typescript
// stats.ts
import { Service, type Context } from '@deepseek-ai/cordis'

declare module '@deepseek-ai/cordis' {
  interface Context {
    stats: StatsService
  }
  interface Events {
    'stats/report'(name: string, count: number): void
  }
}

export class StatsService extends Service {
  private counts = new Map<string, number>()

  constructor(ctx: Context) {
    super(ctx, 'stats')
  }

  bump(name: string) {
    const next = (this.counts.get(name) ?? 0) + 1
    this.counts.set(name, next)
    this.ctx.emit('stats/report', name, next) // 触发监听器: key 和 回调的参数
  }
}

export const name = 'stats'

export function apply(ctx: Context) {
  ctx.plugin(StatsService)
}
```

```typescript
// reporter.ts
import type { Context } from '@deepseek-ai/cordis'
import type {} from './stats.ts'

export const name = 'reporter'
export const inject = ['stats']

export function apply(ctx: Context) {
  ctx.on('stats/report', (name, count) => { // 注册监听器: 字符串可以看做是监听的 key; 回调
    console.log(`[stats] ${name} -> ${count}`)
  })
  ctx.stats.bump('tool_call')
  ctx.stats.bump('tool_call')
  ctx.stats.bump('prompt')
}
```

## claude code

致敬 26H1 最佳开源软件 (

### context

- session: 似乎一个 cc 进程一个时刻只能有一个活跃的 session, 他的 message[] 被放在内存里; 不活跃的 session 在 .cluade 的 .jsonl 里
- message: 一个 role 的一条消息
- content: 实际信息, 可以有多种类型 (图片 / 文本 / `tool_use` / ...)

#### compact

- Microcompact: 清理工具调用结果

```typescript
// 压缩前
tool_result {
  tool_use_id: "read_123",
  content: "...long text..."
}

// 压缩后
tool_result {
  tool_use_id: "read_123",
  content: "[Old tool result content cleared]"
}
```

- History Snip: 直接删某几条 message, 模型通过 message id 判断哪些不需要了
- Context Collapse: 局部摘要, 模型判断哪些 message 需要压缩, 压成一个 message 替换他们
- Autocompact: 到阈值后的自动 `/compact`


## OpenHands

TODO
