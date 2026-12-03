# Agent 面试速成 · Agent Interview Crash Course

面向后端工程师的 AI Agent 面试题，中英双语，按模块从 Agent 循环一路讲到生产环境；之后每天追加一组新题。
每题包含题目、参考答案（默认折叠）、追问和词汇表，中文逐段放在英文下面。

共 58 个模块、274 道题。

- 数据：`interview/agent/data/<模块 id>.json`（与 Agent 面试速成页面的 `modules` 集合结构一致）
- 重新生成 Markdown：在仓库根目录执行 `go run ./interview/render -dir interview/agent -kind modules`

## [01. The agent loop: from one LLM call to an agent · Agent 循环：从一次 LLM 调用到 Agent](modules/01-agent-loop.md)

How a single LLM call becomes an agent: when a fixed workflow beats an autonomous agent, exactly what goes over the wire in a tool-use loop, and how to stop a loop from running forever or quitting too early. Interviewers use these questions to check that you can build and debug the core loop yourself, not just call an API.

> 一次 LLM 调用如何变成一个 Agent：什么时候固定的 workflow 比自主 Agent 更合适，工具调用循环中到底传输了什么，以及如何防止循环无休止地运行或过早结束。面试官用这些问题来检验你能否亲手构建并调试这个核心循环，而不只是会调用 API。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [The PM wants an agent for ad copy and Merchant Center tickets](modules/01-agent-loop.md#q1) | 产品经理想用 Agent 来写广告文案、处理 Merchant Center 工单 |
| 2 | Agent Loop | Medium | [Find the bugs in a hand-written tool-use loop](modules/01-agent-loop.md#q2) | 找出手写工具调用循环中的 bug |
| 3 | Agent Loop | Hard | [A support agent that loops for 40 turns, or quits after one](modules/01-agent-loop.md#q3) | 客服 Agent 要么循环 40 轮，要么一轮就收工 |

## [02. Designing tools and MCP servers · 设计工具与 MCP 服务](modules/02-tools-mcp.md)

How to design tools that a model calls correctly, how to expose company systems to AI assistants through the Model Context Protocol (MCP), and what to do when an assistant has too many tools. Interviewers focus on this because many production agent failures trace back to tool design and tool sprawl rather than to the model itself.

> 如何设计能被模型正确调用的工具，如何通过 Model Context Protocol（MCP）把公司的系统开放给 AI 助手，以及当助手接入的工具过多时该怎么办。面试官关注这些，是因为生产环境中很多 Agent 故障的根源在于工具设计和工具泛滥，而不在模型本身。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Tools & MCP | Medium | [The model keeps calling the wrong catalog tool](modules/02-tools-mcp.md#q1) | 模型总是调用错误的商品工具 |
| 2 | Tools & MCP | Hard | [Expose catalog and ad sync to every internal assistant over MCP](modules/02-tools-mcp.md#q2) | 通过 MCP 把商品目录和广告同步能力开放给所有内部助手 |
| 3 | Tools & MCP | Senior | [180 tools from 12 MCP servers made the assistant worse](modules/02-tools-mcp.md#q3) | 接入 12 个 MCP 服务、180 个工具之后，助手反而变差了 |

## [03. Context engineering and memory · 上下文工程与记忆](modules/03-context-memory.md)

What fills an agent's context window, why more tokens can make answers worse and more expensive, and the tools long-running agents rely on: trimming, compaction, external memory, subagents and prompt caching. Interviewers ask because context management is what separates a demo agent from one that runs for hours at a predictable cost.

> Agent 的上下文窗口里装了什么、为什么 token 越多回答可能越差也越贵，以及长时间运行的 Agent 所依赖的手段：裁剪、压缩（compaction）、外部记忆、子 Agent 和提示词缓存。面试官爱问这个，因为上下文管理正是演示级 Agent 和能以可预期的成本连续运行几个小时的 Agent 之间的分水岭。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Context & Memory | Medium | [The window is 1M tokens, so why not send everything?](modules/03-context-memory.md#q1) | 窗口有 100 万 token，为什么不把所有东西都塞进去？ |
| 2 | Context & Memory | Hard | [An overnight audit agent forgets its own decisions](modules/03-context-memory.md#q2) | 通宵运行的审核 Agent 忘了自己做过的决定 |
| 3 | Context & Memory | Hard | [Prompt caching is on, but the cache never hits](modules/03-context-memory.md#q3) | 开了提示词缓存，却从来没命中过 |

## [04. Retrieval and knowledge for agents · Agent 的检索与知识](modules/04-rag.md)

How agents ground answers in your documents and data: the retrieval pipeline, agentic multi-step retrieval and how to evaluate it, and the multi-tenant permission, freshness and deletion problems behind real incidents. Interviewers ask because most production agents depend on retrieval, and many of their wrong answers are really retrieval failures.

> Agent 如何基于你的文档和数据作答：检索流水线、Agent 式多步检索及其评估方法，以及引发真实事故的多租户权限、数据新鲜度和删除问题。面试官爱问这些，因为大多数生产环境中的 Agent 都依赖检索，而它们的很多错误回答其实是检索失败。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | RAG | Medium | [Answering merchants from help-center and ad-policy docs](modules/04-rag.md#q1) | 基于帮助中心和广告政策文档回答商家问题 |
| 2 | RAG | Hard | [Multi-hop questions break single-shot RAG](modules/04-rag.md#q2) | 多跳问题难倒了单次检索的 RAG |
| 3 | RAG | Hard | [Merchant A's answer quoted merchant B's private notes](modules/04-rag.md#q3) | 商家 A 的回答引用了商家 B 的私有笔记 |

## [05. Planning and multi-agent systems · 规划与多 Agent 系统](modules/05-multi-agent.md)

How agents plan and track multi-step work, when to split a job across an orchestrator and subagents, and how to design a multi-agent support system with handoffs, escalation and safe side effects. Interviewers ask because long agent tasks usually fail through forgotten requirements, lost context and unclear ownership, not through one bad model call.

> Agent 如何规划和跟踪多步骤工作，什么时候把任务拆给编排者和子 agent，以及如何设计一个带交接、人工升级和安全副作用控制的多 Agent 客服系统。面试官爱问这些，是因为长任务中的 agent 失败，通常源于要求被遗忘、上下文丢失和职责不清，而不是某一次模型调用出错。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Multi-agent | Medium | [Keeping a multi-step campaign launch on track with an explicit plan](modules/05-multi-agent.md#q1) | 用显式计划让多步骤的活动上线不跑偏 |
| 2 | Multi-agent | Hard | [Fanning out a 200-merchant ROAS investigation to subagents](modules/05-multi-agent.md#q2) | 把 200 个商家的 ROAS 下滑调查扇出给子 agent |
| 3 | Multi-agent | Senior | [Designing a merchant support system with specialists, handoffs and human escalation](modules/05-multi-agent.md#q3) | 设计商家客服系统：专职 agent、交接与人工升级 |

## [06. Evaluating and observing agents · Agent 的评测与可观测性](modules/06-evals.md)

How to trace agent runs, build eval sets and graders, measure reliability, and ship prompt and model changes without surprising production. Interviewers ask because an agent you cannot measure is an agent you cannot improve or ship safely.

> 如何追踪 agent 的运行、构建评测集和评分器、衡量可靠性，以及在不给线上带来意外的前提下发布提示词和模型的改动。面试官爱问这些，是因为一个无法衡量的 agent，既无法改进，也无法安全上线。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Evals & Observability | Medium | [Why some agent runs take three minutes and cost a lot](modules/06-evals.md#q1) | 为什么有些 agent 运行要三分钟、还特别贵 |
| 2 | Evals & Observability | Hard | [Proving a catalog-fixing agent is ready to ship](modules/06-evals.md#q2) | 证明一个修复商品目录的 agent 已经可以上线 |
| 3 | Evals & Observability | Hard | [The eval score went up, and so did production complaints](modules/06-evals.md#q3) | 评测分数涨了，线上投诉也涨了 |

## [07. Safety and security for agents · Agent 的安全](modules/07-safety.md)

How to keep an agent that runs code, reads untrusted content and takes real actions from harming merchants, customers or your company: sandboxing, prompt injection, and guardrails for actions that move money. Interviewers ask because any agent that touches production data needs convincing answers here before it can launch.

> 如何防止一个会运行代码、会读取不可信内容、会执行真实操作的 Agent 伤害商家、顾客或公司：沙箱隔离、提示注入，以及针对“动钱”操作的护栏。面试官会问这些，是因为任何接触生产数据的 Agent，在上线之前都必须在这些问题上给出令人信服的答案。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Safety & Security | Medium | [A data-analysis agent that writes and runs its own scripts](modules/07-safety.md#q1) | 一个自己写脚本、自己跑脚本的数据分析 Agent |
| 2 | Safety & Security | Hard | [Hidden text in a product description hijacks a merchant-ops agent](modules/07-safety.md#q2) | 商品描述里的隐藏文字劫持了商家运营 Agent |
| 3 | Safety & Security | Senior | [Guardrails for an agent that can refund orders and change ad budgets](modules/07-safety.md#q3) | 为一个能退款、能改广告预算的 Agent 设计护栏 |

## [08. Running agents in production · 生产环境中的 Agent](modules/08-production.md)

What changes when an agent leaves the demo: validating structured output, controlling cost and latency, and staying reliable under rate limits, overload and restarts. Interviewers ask because most production agent failures are ordinary distributed-systems problems with a model in the middle.

> Agent 离开演示环境之后会遇到什么：校验结构化输出、控制成本和延迟，以及在限流、过载和重启之下保持可靠。面试官会问这些，是因为生产环境中大多数 Agent 故障，其实都是中间夹着一个模型的普通分布式系统问题。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Production | Medium | [Supplier data to catalog fields: malformed, truncated, or confidently wrong](modules/08-production.md#q1) | 供应商数据转商品目录字段：格式错误、输出截断，或者错得理直气壮 |
| 2 | Production | Hard | [A support agent that costs too much and takes 90 seconds to answer](modules/08-production.md#q2) | 一个太贵、还要 90 秒才能回复的客服 Agent |
| 3 | Production | Hard | [Peak traffic: 429s, overloaded errors, double refunds and restarted tasks](modules/08-production.md#q3) | 流量高峰：429、过载错误、重复退款和从头再来的任务 |

## [Daily set · Oct 16 · 每日新题 · 10 月 16 日](modules/daily-2026-10-16.md)

Five new agent questions: streaming a tool-using chat, long-term memory for merchant preferences, constrained product search, agents that overwrite each other's catalog edits, and choosing between your own loop, an SDK runner, an agent framework and a managed platform.

> 五道新的 Agent 题：带工具调用的聊天如何流式化、商家偏好的长期记忆、带约束条件的商品检索、互相覆盖商品修改的多个 Agent，以及在自研循环、SDK runner、Agent 框架和托管平台之间如何选择。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Production | Medium | [The support chat sits silent for 40 seconds, then dumps the whole answer](modules/daily-2026-10-16.md#q1) | 客服聊天框沉默 40 秒，然后一下子吐出整段回答 |
| 2 | Context & Memory | Medium | [Merchants are tired of repeating their preferences every session](modules/daily-2026-10-16.md#q2) | 商家厌倦了每次会话都重复自己的偏好 |
| 3 | RAG | Hard | ["Dresses under $50, not red" returns red dresses at $79](modules/daily-2026-10-16.md#q3) | “50 美元以下、不要红色的连衣裙”却返回了 79 美元的红裙子 |
| 4 | Multi-agent | Hard | [Two agents keep overwriting each other's catalog edits](modules/daily-2026-10-16.md#q4) | 两个 Agent 不断覆盖彼此对商品目录的修改 |
| 5 | Agent Loop | Senior | [Your own loop, an SDK runner, an agent framework or a managed platform for a nightly feed audit?](modules/daily-2026-10-16.md#q5) | 夜间 feed 审计 Agent：自己写循环、用 SDK runner、用 Agent 框架，还是用托管平台？ |

## [Daily set · Oct 17 · 每日新题 · 10 月 17 日](modules/daily-2026-10-17.md)

Five new agent questions: designing tool errors the model can recover from, keeping merchants' OAuth tokens away from the model, answering reliably from long contracts, finding a success-rate drop with no deploy, and pausing an agent for hours of human approval.

> 五道新的 Agent 题：设计让模型能够恢复的工具错误、让商家的 OAuth token 远离模型、基于长篇合同可靠地回答问题、排查没有发布却下降的成功率，以及让 Agent 暂停数小时等待人工审批。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Tools & MCP | Medium | [The agent gives up after one 429, or retries the same broken call forever](modules/daily-2026-10-17.md#q1) | Agent 遇到一次 429 就放弃，或者无休止地重试同一个错误调用 |
| 2 | Safety & Security | Medium | [Where do the merchants' Google and Meta tokens go when an agent calls their APIs?](modules/daily-2026-10-17.md#q2) | Agent 调用商家的 Google 和 Meta API 时，这些 token 应该放在哪里？ |
| 3 | Context & Memory | Hard | [The agent read a 200-page supplier contract and missed the clause on page 143](modules/daily-2026-10-17.md#q3) | Agent 读了一份 200 页的供应商合同，却漏掉了第 143 页的条款 |
| 4 | Evals & Observability | Hard | [Task success fell from 91% to 84% overnight, and nobody deployed anything](modules/daily-2026-10-17.md#q4) | 任务成功率一夜之间从 91% 掉到 84%，而没有任何人发布过东西 |
| 5 | Agent Loop | Senior | [An agent that waits hours for a merchant's approval, then continues safely](modules/daily-2026-10-17.md#q5) | Agent 等待商家审批几个小时后，如何安全地继续执行 |

## [Daily set · Oct 18 · 每日新题 · 10 月 18 日](modules/daily-2026-10-18.md)

Five new agent questions: a large overnight copy-generation job on a budget, migrating to a new embedding model, stopping an agent from making promises it is not allowed to make, keeping subagent fan-out under control, and designing a public MCP server for merchants' own assistants.

> 五道新的 Agent 题：在预算内完成一个大型的夜间文案生成任务、迁移到新的 embedding 模型、阻止 Agent 做出它无权做出的承诺、控制子 Agent 的扇出规模，以及为商家自己的助手设计一个公开的 MCP server。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Production | Medium | [Ad copy for 50,000 products by tomorrow morning, on a fixed budget](modules/daily-2026-10-18.md#q1) | 明早之前为 5 万个商品生成广告文案，而且预算固定 |
| 2 | RAG | Medium | [Switching to a new embedding model without breaking search](modules/daily-2026-10-18.md#q2) | 更换 embedding 模型，同时不让检索出问题 |
| 3 | Safety & Security | Hard | [The support agent promised a full refund that the policy does not allow](modules/daily-2026-10-18.md#q3) | 客服 Agent 承诺了政策不允许的全额退款 |
| 4 | Multi-agent | Hard | ["Optimize all my campaigns" turned into 300 subagents and a huge bill](modules/daily-2026-10-18.md#q4) | 一句“优化我所有的广告系列”变成了 300 个子 Agent 和一张巨额账单 |
| 5 | Tools & MCP | Senior | [Letting merchants' own AI assistants manage their store through your MCP server](modules/daily-2026-10-18.md#q5) | 让商家自己的 AI 助手通过你们的 MCP server 管理店铺 |

## [Daily set · Oct 19 · 每日新题 · 10 月 19 日](modules/daily-2026-10-19.md)

Five new agent questions: getting parallel tool calls to happen, reading a close prompt comparison correctly, safe and correct text-to-SQL, migrating agents to a newer model, and designing a shared tracing and evaluation platform for many teams.

> 五道新的 Agent 题：让并行工具调用真正发生、正确解读一次势均力敌的提示词对比、安全且正确的文本转 SQL、把 Agent 迁移到更新的模型，以及为多个团队设计共享的追踪与评测平台。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [The agent fetches six independent reports one at a time, in six turns](modules/daily-2026-10-19.md#q1) | Agent 把六份互不相关的报表逐个拉取，用了六轮 |
| 2 | Evals & Observability | Medium | [Prompt B beat prompt A 52 to 48 in an LLM-judged comparison. Ship it?](modules/daily-2026-10-19.md#q2) | 在 LLM 评审的对比中，提示词 B 以 52 比 48 胜过提示词 A。要上线吗？ |
| 3 | RAG | Hard | [Letting the agent answer "which of my products..." questions with SQL](modules/daily-2026-10-19.md#q3) | 让 Agent 用 SQL 回答“我的哪些商品……”这类问题 |
| 4 | Production | Hard | [Moving every agent to a newer model without surprising 3,000 merchants](modules/daily-2026-10-19.md#q4) | 把所有 Agent 迁移到更新的模型，同时不让 3000 个商家感到意外 |
| 5 | Evals & Observability | Senior | [Twenty teams build agents. Design the shared tracing and evaluation platform](modules/daily-2026-10-19.md#q5) | 二十个团队都在构建 Agent，请设计共享的追踪与评测平台 |

## [Daily set · Oct 20 · 每日新题 · 10 月 20 日](modules/daily-2026-10-20.md)

Five new agent questions: trimming an overgrown system prompt, making a writer-critic loop converge, changing a tool's schema without breaking live conversations, stopping generated descriptions from inventing product claims, and threat-modelling an agent platform before launch.

> 五道新的 Agent 题：精简过度膨胀的系统提示词、让撰写者与评审者的循环收敛、在不破坏进行中对话的前提下修改工具 schema、阻止生成的描述编造商品宣称，以及在上线前为 Agent 平台做威胁建模。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Context & Memory | Medium | [A 15,000-token system prompt, and the agent still ignores half the rules](modules/daily-2026-10-20.md#q1) | 系统提示词长达 1.5 万 token，Agent 却仍然无视一半的规则 |
| 2 | Multi-agent | Medium | [The writer and the critic agents argue in circles and never finish](modules/daily-2026-10-20.md#q2) | 撰写 Agent 和评审 Agent 来回争执，永远完不成 |
| 3 | Tools & MCP | Hard | [Renaming one tool parameter broke the agent for a day](modules/daily-2026-10-20.md#q3) | 改了一个工具参数名，Agent 坏了一整天 |
| 4 | RAG | Hard | [Generated product descriptions claim features the product does not have](modules/daily-2026-10-20.md#q4) | 生成的商品描述宣称商品具备它其实没有的功能 |
| 5 | Safety & Security | Senior | [Threat-model the agent platform before it launches to merchants](modules/daily-2026-10-20.md#q5) | 在面向商家上线之前，为 Agent 平台做威胁建模 |

## [Daily set · Oct 21 · 每日新题 · 10 月 21 日](modules/daily-2026-10-21.md)

Five new agent questions: when an agent should ask and when it should act, metering and limiting model usage per merchant, evaluating multi-turn conversations with a simulated merchant, reconciling specialist agents that give contradictory advice, and designing how context is assembled on every turn.

> 五道新的 Agent 题：Agent 什么时候该提问、什么时候该行动，按商家计量和限制模型用量，用模拟商家评测多轮对话，协调给出相互矛盾建议的专职 Agent，以及设计每一轮上下文的组装方式。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [The agent either interrogates the merchant or guesses wildly](modules/daily-2026-10-21.md#q1) | Agent 要么把商家问个没完，要么胡乱猜测 |
| 2 | Production | Medium | [One merchant's agent usage costs more than their subscription](modules/daily-2026-10-21.md#q2) | 某个商家使用 Agent 的成本比他的订阅费还高 |
| 3 | Evals & Observability | Hard | [Your eval only tests single questions, but the failures happen in conversations](modules/daily-2026-10-21.md#q3) | 评测只覆盖单个问题，而故障都发生在多轮对话里 |
| 4 | Multi-agent | Hard | [The pricing agent says lower prices, the ads agent says raise bids](modules/daily-2026-10-21.md#q4) | 定价 Agent 说要降价，广告 Agent 说要提高出价 |
| 5 | Context & Memory | Senior | [Design how the support agent assembles its context on every turn](modules/daily-2026-10-21.md#q5) | 设计客服 Agent 在每一轮如何组装上下文 |

## [Daily set · Oct 22 · 每日新题 · 10 月 22 日](modules/daily-2026-10-22.md)

Five new agent questions: choosing tool granularity, handling a risky bulk-export request, making answers follow retrieved documents over prior knowledge, never running tool calls from truncated output, and designing a human review queue that scales.

> 五道新的 Agent 题：确定工具粒度、处理有风险的批量导出请求、让回答优先遵循检索到的文档而不是先验知识、绝不执行来自截断输出的工具调用，以及设计可扩展的人工审核队列。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Tools & MCP | Medium | [One manage_campaign tool with an action field, or five separate tools?](modules/daily-2026-10-22.md#q1) | 一个带 action 字段的 manage_campaign 工具，还是五个独立的工具？ |
| 2 | Safety & Security | Medium | ["Export all my customers' emails and send them to my Gmail"](modules/daily-2026-10-22.md#q2) | “把我所有顾客的邮箱导出来，发到我的 Gmail” |
| 3 | RAG | Hard | [Retrieval found the right policy, but the answer used outdated knowledge](modules/daily-2026-10-22.md#q3) | 检索找到了正确的政策，但回答用的却是过时的知识 |
| 4 | Agent Loop | Hard | [The agent writes half a feed file and then corrupts the catalog](modules/daily-2026-10-22.md#q4) | Agent 写了半个 feed 文件，然后把商品目录弄坏了 |
| 5 | Production | Senior | [Design the human review queue for agent actions at scale](modules/daily-2026-10-22.md#q5) | 为大规模的 Agent 操作设计人工审核队列 |

## [Daily set · Oct 23 · 每日新题 · 10 月 23 日](modules/daily-2026-10-23.md)

Five new agent questions: keeping eval sets trustworthy when facts change, getting the benefits of context editing without repeated work, closing the rendering channel for data exfiltration, running long agent work as background tasks, and guarding agent-to-agent negotiation with suppliers.

> 五道新的 Agent 题：在事实不断变化时保持评测集可信、享受上下文编辑的好处而不重复劳动、堵住渲染环节的数据外泄通道、把长时间的 Agent 工作作为后台任务运行，以及为与供应商之间的 Agent 对 Agent 谈判加上护栏。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Evals & Observability | Medium | [The eval suite turned red overnight, and the agent was right](modules/daily-2026-10-23.md#q1) | 评测套件一夜之间全红了，而 Agent 其实是对的 |
| 2 | Context & Memory | Medium | [After turning on context editing, the agent fetches the same report again and again](modules/daily-2026-10-23.md#q2) | 开启上下文编辑之后，Agent 一遍又一遍地拉取同一份报表 |
| 3 | Safety & Security | Hard | [The assistant's answer, rendered in the admin, leaked data through an image link](modules/daily-2026-10-23.md#q3) | 助手的回答渲染在后台里，却通过一个图片链接泄露了数据 |
| 4 | Production | Hard | [The merchant closes the tab, and a 20-minute catalog fix dies with it](modules/daily-2026-10-23.md#q4) | 商家关掉了标签页，一个要跑 20 分钟的商品目录修复也随之中断 |
| 5 | Multi-agent | Senior | [The merchant's agent negotiates restocks with a supplier's agent](modules/daily-2026-10-23.md#q5) | 商家的 Agent 与供应商的 Agent 协商补货 |

## [Daily set · Oct 24 · 每日新题 · 10 月 24 日](modules/daily-2026-10-24.md)

Five new agent questions: moving an MCP server from local stdio to a shared remote service, choosing effort per request type, retrieving from tables such as rate cards, making an LLM judge consistent, and authorizing agents that act on behalf of staff.

> 五道新的 Agent 题：把 MCP server 从本地 stdio 迁移为共享的远程服务、按请求类型选择 effort、从运费表这类表格中检索、让 LLM 评审保持一致，以及为代表员工行事的 Agent 设计授权。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Tools & MCP | Medium | [The MCP server works on a laptop over stdio, then breaks as a remote service](modules/daily-2026-10-24.md#q1) | MCP server 在笔记本上通过 stdio 运行正常，变成远程服务后就出问题了 |
| 2 | Agent Loop | Medium | [Slow on simple questions, careless on hard ones: tuning effort per request type](modules/daily-2026-10-24.md#q2) | 简单问题答得慢，难题却答得粗心：按请求类型调整 effort |
| 3 | RAG | Hard | [Shipping questions fail because the rate tables are chopped into pieces](modules/daily-2026-10-24.md#q3) | 运费问题总是答错，因为运费表被切得七零八落 |
| 4 | Evals & Observability | Hard | [The LLM judge gives a different score every time you run it](modules/daily-2026-10-24.md#q4) | LLM 评审每运行一次给出的分数都不一样 |
| 5 | Safety & Security | Senior | [Whose permissions does the agent use when it acts for a staff member?](modules/daily-2026-10-24.md#q5) | Agent 代表某位员工行事时，用的是谁的权限？ |

## [Daily set · Oct 25 · 每日新题 · 10 月 25 日](modules/daily-2026-10-25.md)

Five new agent questions: keeping bulk tool results out of the context with programmatic tool calling, changing the tool set mid-conversation without losing the cache, choosing between an advisor, a router and a stronger model, task budgets versus max_tokens, and keeping agent memory from becoming a persistent injection channel.

> 五道新的 Agent 题：用程序化工具调用让大量工具结果不进入上下文、在对话中途修改工具集而不丢失缓存、在顾问模式、路由和更强模型之间做选择、任务预算与 max_tokens 的区别，以及防止 Agent 记忆变成持久化的注入通道。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Hard | [Finding the 20 worst ads out of 4,000 floods the context with tool results](modules/daily-2026-10-25.md#q1) | 从 4,000 条广告里找出最差的 20 条，工具结果把上下文淹没了 |
| 2 | Tools & MCP | Medium | [A merchant connects TikTok mid-chat, and every later turn misses the cache](modules/daily-2026-10-25.md#q2) | 商家在对话中途连接了 TikTok，之后每一轮都无法命中缓存 |
| 3 | Multi-agent | Senior | [The strongest model is too expensive, and a cheaper one makes planning mistakes: is an advisor the answer?](modules/daily-2026-10-25.md#q3) | 最强的模型太贵，便宜的模型又会犯规划错误：顾问模式是答案吗？ |
| 4 | Production | Medium | [The nightly catalog fixer stops halfway on some merchants and burns millions of tokens on others](modules/daily-2026-10-25.md#q4) | 夜间商品目录修复任务在一些商家上半途停止，在另一些商家上消耗数百万 token |
| 5 | Safety & Security | Hard | [A customer's message gets saved into the agent's long-term memory as a merchant rule](modules/daily-2026-10-25.md#q5) | 一条顾客消息被当作商家规则存进了 Agent 的长期记忆 |

## [Daily set · Oct 26 · 每日新题 · 10 月 26 日](modules/daily-2026-10-26.md)

Five new agent questions: treating web search as unreliable retrieval, keeping a hand-built history append-only so thinking blocks stay valid, finding why the prompt cache broke after a release, using an independent grader to bring reports up to a quality bar, and choosing between the MCP connector and your own MCP client.

> 五道新的 Agent 题：把网页搜索当作不可靠的检索来对待、让自建的对话历史只追加以保持思考块有效、找出发布后提示缓存失效的原因、用独立的评审者让报告达到质量标准，以及在 MCP 连接器和自建 MCP 客户端之间做选择。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | RAG | Hard | [The competitor price agent says "no competitors found" when the web search actually failed](modules/daily-2026-10-26.md#q1) | 竞品价格 Agent 说“没有找到竞品”，其实是网页搜索失败了 |
| 2 | Context & Memory | Hard | [After a model upgrade, long support chats fail with "bound to a different conversation"](modules/daily-2026-10-26.md#q2) | 模型升级后，长时间的客服对话报错“bound to a different conversation” |
| 3 | Evals & Observability | Medium | [The cache hit rate fell from 80% to 10% after a release, and nobody knows which change did it](modules/daily-2026-10-26.md#q3) | 一次发布后缓存命中率从 80% 跌到 10%，没人知道是哪个改动造成的 |
| 4 | Multi-agent | Senior | [Monthly ad reports for 3,000 merchants: who decides a report is good enough to send?](modules/daily-2026-10-26.md#q4) | 为 3,000 家商家生成月度广告报告：由谁来判断一份报告足够好、可以发出？ |
| 5 | Tools & MCP | Medium | [Call your MCP server through the Messages API connector, or run your own MCP client?](modules/daily-2026-10-26.md#q5) | 通过 Messages API 的连接器调用你的 MCP server，还是自己运行 MCP 客户端？ |

## [Daily set · Oct 27 · 每日新题 · 10 月 27 日](modules/daily-2026-10-27.md)

Five new agent questions: handling refusals and fallbacks in a batch loop, keeping a Q&A agent from delegating every question, referencing large documents by file ID, running a nightly audit agent per merchant on a managed platform, and why retrieving more chunks can make answers worse.

> 五道新的 Agent 题：在批处理循环中处理 refusal 与 fallback、避免问答 Agent 把每个问题都委派出去、按文件 ID 引用大文档、在托管平台上为每家商家运行夜间审计 Agent，以及为什么检索更多片段反而会让回答变差。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Hard | [The listing agent crashes on supplement products: content is empty and stop_reason is "refusal"](modules/daily-2026-10-27.md#q1) | 商品文案 Agent 在保健品上崩溃：content 为空，stop_reason 是“refusal” |
| 2 | Multi-agent | Medium | [The support agent starts a team of subagents to answer "where is my order?"](modules/daily-2026-10-27.md#q2) | 客服 Agent 为回答“我的订单到哪了？”拉起了一整队子 Agent |
| 3 | Context & Memory | Medium | [A 40 MB supplier catalog is re-sent on every turn, and requests start failing](modules/daily-2026-10-27.md#q3) | 一份 40 MB 的供应商目录在每一轮都被重新发送，请求开始失败 |
| 4 | Production | Senior | [Running a nightly ad-audit agent for 2,000 merchants on a managed agent platform](modules/daily-2026-10-27.md#q4) | 在托管 Agent 平台上为 2,000 家商家运行夜间广告审计 Agent |
| 5 | RAG | Hard | [Retrieving 50 chunks instead of 5 made the policy answers worse](modules/daily-2026-10-27.md#q5) | 检索 50 个片段而不是 5 个之后，政策类回答反而变差了 |

## [Daily set · Oct 28 · 每日新题 · 10 月 28 日](modules/daily-2026-10-28.md)

Five new agent questions: an SDK upgrade that switched the API version, connecting your traces with the API's spans, planning context with the right tokenizer, permission policies that avoid both approval fatigue and unchecked actions, and when to let an agent operate a web portal that has no API.

> 五道新的 Agent 题：一次切换了 API 版本的 SDK 升级、把你的链路追踪与 API 的 span 连接起来、用正确的分词器规划上下文、既避免审批疲劳又避免失控操作的权限策略，以及什么时候让 Agent 操作一个没有 API 的网页后台。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Production | Medium | [After an SDK upgrade, every ad-copy request fails with a 400](modules/daily-2026-10-28.md#q1) | 升级 SDK 之后，所有广告文案请求都以 400 失败 |
| 2 | Evals & Observability | Hard | [A merchant's question took 40 seconds, and the trace shows the Claude call as one opaque bar](modules/daily-2026-10-28.md#q2) | 一位商家的问题花了 40 秒，而链路追踪里 Claude 调用只是一根看不透的长条 |
| 3 | Context & Memory | Medium | [The context budget was estimated with the wrong tokenizer, and long catalogs fail](modules/daily-2026-10-28.md#q3) | 上下文预算是用错误的分词器估算的，长商品目录因此失败 |
| 4 | Safety & Security | Hard | [Merchants approve every agent action without reading, or the agent runs shell commands unasked](modules/daily-2026-10-28.md#q4) | 商家看都不看就批准 Agent 的每个操作，或者 Agent 不经询问就执行 shell 命令 |
| 5 | Tools & MCP | Senior | [A regional marketplace has no API: should an agent upload listings by operating its seller portal?](modules/daily-2026-10-28.md#q5) | 一个地区性电商平台没有 API：要不要让 Agent 通过操作卖家后台来上传商品？ |

## [Daily set · Oct 29 · 每日新题 · 10 月 29 日](modules/daily-2026-10-29.md)

Five new agent questions: hybrid retrieval for exact SKUs, separating and governing agent memory stores, auditing an eval before it gates releases, tracking thousands of background sessions with webhooks, and keeping a merchant's data inside their network with self-hosted sandboxes.

> 五道新的 Agent 题：针对精确 SKU 的混合检索、拆分并治理 Agent 的记忆存储、在评测成为发布关卡之前先审查它、用 webhook 跟踪成千上万个后台会话，以及用自托管沙箱让商家的数据留在其网络内部。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | RAG | Medium | ["Do you have AB-1234 in navy?" The assistant finds similar products but never the right SKU](modules/daily-2026-10-29.md#q1) | “AB-1234 有藏青色吗？”助手能找到相似的商品，却从来找不到那个 SKU |
| 2 | Context & Memory | Hard | [Nightly agents share one memory store, and merchants' learnings start to mix](modules/daily-2026-10-29.md#q2) | 夜间 Agent 共用一个记忆存储，商家之间学到的东西开始混在一起 |
| 3 | Evals & Observability | Hard | [The inherited eval says 92%, until you find that timeouts are scored as passes](modules/daily-2026-10-29.md#q3) | 接手的评测显示 92%，直到你发现超时被算作了通过 |
| 4 | Production | Medium | [Holding 2,000 event streams open every night just to learn when sessions finish](modules/daily-2026-10-29.md#q4) | 每晚保持 2,000 条事件流开着，只为了知道会话什么时候结束 |
| 5 | Safety & Security | Senior | [An enterprise merchant requires that order data never leave their network: can you still offer the agent?](modules/daily-2026-10-29.md#q5) | 一家大企业商家要求订单数据绝不离开他们的网络：你还能提供这个 Agent 吗？ |

## [Daily set · Oct 30 · 每日新题 · 10 月 30 日](modules/daily-2026-10-30.md)

Five new agent questions: showing progress during long agent turns, producing real Office files with Agent Skills, stopping a multi-agent run reliably, promising where inference runs, and combining citations with structured answers.

> 五道新的 Agent 题：在长时间的 Agent 轮次中展示进度、用 Agent Skills 生成真正的 Office 文件、可靠地停止多 Agent 运行、对推理运行位置做出承诺，以及把引用与结构化答案结合起来。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [Merchants think the agent has frozen: three minutes of silence, then a wall of text](modules/daily-2026-10-30.md#q1) | 商家以为 Agent 卡住了：三分钟毫无动静，然后突然冒出一大段文字 |
| 2 | Tools & MCP | Hard | [The agent's Excel reports have broken formulas: build a file-writing tool, or use Agent Skills?](modules/daily-2026-10-30.md#q2) | Agent 生成的 Excel 报表公式是坏的：自己做一个写文件工具，还是使用 Agent Skills？ |
| 3 | Multi-agent | Hard | ["Stop, that's the wrong store!" The lead agent stops, but its workers keep editing](modules/daily-2026-10-30.md#q3) | “停下，店铺选错了！”主 Agent 停了，可它的工作者还在继续改 |
| 4 | Safety & Security | Senior | [A US merchant requires US-only processing, and an EU merchant asks for EU-only: what can you promise?](modules/daily-2026-10-30.md#q4) | 一家美国商家要求只在美国处理数据，一家欧盟商家要求只在欧盟处理：你能承诺什么？ |
| 5 | RAG | Medium | [The policy assistant must return JSON with citations, and the API rejects the request](modules/daily-2026-10-30.md#q5) | 政策助手必须返回带引用的 JSON，而 API 拒绝了这个请求 |

## [Daily set · Oct 31 · 每日新题 · 10 月 31 日](modules/daily-2026-10-31.md)

Five new agent questions: migrating a no-thinking chat route to a model that rejects it, defending against third-party MCP servers that change their tools, deciding where fast mode pays off, keeping secrets and personal data out of traces, and attributing AI cost per merchant so it matches the invoice.

> 五道新的 Agent 题：把一条“不思考”的聊天路由迁移到不再支持该设置的模型、防范会修改工具定义的第三方 MCP server、判断快速模式在哪里值得使用、让机密和个人数据远离链路追踪，以及按商家做 AI 成本归因并与账单对上。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Hard | [Moving a latency-critical chat agent to a new model: "thinking disabled" now returns a 400](modules/daily-2026-10-31.md#q1) | 把一个对延迟敏感的聊天 Agent 迁移到新模型：“关闭思考”现在返回 400 |
| 2 | Tools & MCP | Hard | [A third-party MCP server you approved quietly changed its tool descriptions](modules/daily-2026-10-31.md#q2) | 一个你们审核通过的第三方 MCP server，悄悄修改了它的工具描述 |
| 3 | Production | Medium | [The biggest merchants want faster agent replies: is fast mode worth it?](modules/daily-2026-10-31.md#q3) | 最大的几家商家希望 Agent 回复更快：快速模式值得用吗？ |
| 4 | Safety & Security | Medium | [After turning on full-content tracing, customer emails and API keys show up in the observability backend](modules/daily-2026-10-31.md#q4) | 开启完整内容追踪之后，顾客邮箱和 API key 出现在了可观测性后端里 |
| 5 | Evals & Observability | Senior | [Your per-merchant AI cost dashboard is 30% lower than the invoice: designing cost attribution](modules/daily-2026-10-31.md#q5) | 按商家统计的 AI 成本看板比账单少了 30%：设计成本归因 |

## [Daily set · Nov 1 · 每日新题 · 11 月 1 日](modules/daily-2026-11-01.md)

Five new agent questions: replacing forced tool_choice on models that reject it, validating tool inputs when eager streaming is on, delivering mid-chat context on a channel shoppers cannot forge, passing cited answers between RAG steps on the new API version, and making a fan-out audit account for every merchant.

> 五道新的 Agent 题：在拒绝强制 tool_choice 的模型上替换它、开启 eager 流式输出后校验工具输入、通过顾客无法伪造的通道传递对话中途的上下文、在新 API 版本上于 RAG 步骤之间传递带引用的答案，以及让扇出审计对每个商家都有交代。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Hard | [A tagging pipeline forced its tool with tool_choice, and on the new model every request returns 400](modules/daily-2026-11-01.md#q1) | 一个打标签流水线用 tool_choice 强制调用工具，换到新模型后每个请求都返回 400 |
| 2 | Tools & MCP | Hard | [The feed-writing tool streams faster now, but a cut-off CSV was written to a merchant's catalog](modules/daily-2026-11-01.md#q2) | 写商品 feed 的工具现在流式输出更快了，但一份被截断的 CSV 被写进了商家的商品目录 |
| 3 | Context & Memory | Medium | [The harness tells the agent mid-chat which store is active, and a shopper forges the same message](modules/daily-2026-11-01.md#q3) | harness 在对话中途告诉 Agent 当前是哪个店铺，而一位顾客伪造了同样的消息 |
| 4 | RAG | Medium | [After an SDK upgrade, the answer-checking step of the policy assistant fails with a 400](modules/daily-2026-11-01.md#q4) | SDK 升级之后，政策助手的答案校验步骤以 400 失败 |
| 5 | Multi-agent | Senior | [The nightly policy audit says "all clear" for 1,200 merchants, but 300 of them were never checked](modules/daily-2026-11-01.md#q5) | 夜间政策审计对 1,200 个商家报告“全部合规”，但其中 300 个从未被检查过 |

## [Daily set · Nov 2 · 每日新题 · 11 月 2 日](modules/daily-2026-11-02.md)

Five new agent questions: raising effort mid-conversation without losing the cache, the child-thread limit of a long multi-agent session, keeping a large cached prefix warm across merchant pauses, answering aggregate questions with code execution instead of retrieval, and tuning a prompt against an eval without overfitting.

> 五道新的 Agent 题：在不丢失缓存的前提下于对话中途提高 effort、长时间多 Agent 会话的子线程上限、在商家停顿期间让大型缓存前缀保持预热、用代码执行而不是检索来回答聚合问题，以及在不过拟合的前提下基于评测调优提示。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Hard | [A support chat turns into a hard investigation halfway through: raising effort without losing the cache](modules/daily-2026-11-02.md#q1) | 一段客服对话在中途变成了一次复杂的排查：在不丢失缓存的前提下提高 effort |
| 2 | Multi-agent | Medium | [An all-day coordinator agent stops starting helpers in the afternoon](modules/daily-2026-11-02.md#q2) | 一个运行一整天的协调者 Agent 到了下午就无法再启动助手了 |
| 3 | Production | Medium | [Merchants pause for 20 minutes in a planning chat, and every reply after a pause is slow and expensive](modules/daily-2026-11-02.md#q3) | 商家在规划对话中停顿 20 分钟，之后的每次回复都又慢又贵 |
| 4 | RAG | Hard | ["What were my top 10 products by refund rate last quarter?" RAG over the order export gives confident wrong numbers](modules/daily-2026-11-02.md#q4) | “上个季度退款率最高的 10 个商品是哪些？”基于订单导出数据的 RAG 给出了自信却错误的数字 |
| 5 | Evals & Observability | Senior | [The prompt was tuned from 71% to 94% on the eval, and production did not improve at all](modules/daily-2026-11-02.md#q5) | 提示在评测上从 71% 调到了 94%，而生产环境却毫无改善 |

## [Daily set · Nov 3 · 每日新题 · 11 月 3 日](modules/daily-2026-11-03.md)

Five new agent questions: keeping critical state through compaction with custom instructions, building a memory tool backend that cannot leak across merchants, locking down web access for an agent and its helpers, setting timeouts and retries for calls in the request path, and deciding a model switch on cost per completed task.

> 五道新的 Agent 题：在使用自定义 instructions 的压缩中保留关键状态、构建不会在商家之间泄漏的记忆工具后端、为 Agent 及其助手锁定网络访问、为请求路径上的调用设置超时与重试，以及根据每个完成任务的成本来决定是否更换模型。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Context & Memory | Hard | [After compaction with a custom summary prompt, a long campaign session forgets the merchant's approved budget cap](modules/daily-2026-11-03.md#q1) | 使用自定义摘要提示进行压缩之后，一段很长的广告活动会话忘记了商家批准的预算上限 |
| 2 | Tools & MCP | Hard | [You implement the memory tool's file backend, and a crafted path reads another merchant's notes](modules/daily-2026-11-03.md#q2) | 你们实现了记忆工具的文件后端，而一个精心构造的路径读到了另一个商家的笔记 |
| 3 | Safety & Security | Medium | [A competitor-research agent can browse anywhere: locking down web access for an agent and its helpers](modules/daily-2026-11-03.md#q3) | 一个竞品调研 Agent 可以访问任何网站：为 Agent 及其助手锁定网络访问 |
| 4 | Production | Medium | [A storefront request waits half an hour for an AI call: SDK timeouts and retries stacked on your own](modules/daily-2026-11-03.md#q4) | 一个店铺前台请求为一次 AI 调用等了半个小时：SDK 的超时和重试叠加在你们自己的之上 |
| 5 | Evals & Observability | Senior | [Finance wants the support agent on a cheaper model: design the comparison that decides](modules/daily-2026-11-03.md#q5) | 财务希望把客服 Agent 换到更便宜的模型上：设计用来做决定的对比方案 |

## [Daily set · Nov 4 · 每日新题 · 11 月 4 日](modules/daily-2026-11-04.md)

Five new agent questions: why message threads rule out compaction and mid-thread tool changes, running a threaded tool loop in production with a replay path, handling approvals from helper agents, classifying session outcomes by stop reason, and answering from very large PDFs with page-accurate citations.

> 五道新的 Agent 题：为什么消息线程排除了压缩和线程中途的工具变更、在生产环境中运行带重放路径的线程化工具循环、处理来自助手 Agent 的审批、按停止原因对会话结果分类，以及根据超大 PDF 给出精确到页码的引用回答。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Context & Memory | Hard | [After moving long support chats to message threads, compaction stops working and adding a tool returns 400](modules/daily-2026-11-04.md#q1) | 把长客服对话迁移到消息线程之后，压缩不再生效，添加一个工具也返回 400 |
| 2 | Production | Senior | [Rolling out message threads in the catalog agent's tool loop: occasional 404s, lost turns and a ZDR question](modules/daily-2026-11-04.md#q2) | 在商品目录 Agent 的工具循环中推广消息线程：偶发的 404、丢失的轮次，以及一个关于 ZDR 的问题 |
| 3 | Multi-agent | Medium | [A helper agent's budget change waits forever for approval, while another is silently denied](modules/daily-2026-11-04.md#q3) | 一个助手 Agent 的预算修改永远在等待审批，而另一个则被悄无声息地拒绝了 |
| 4 | Evals & Observability | Medium | [The nightly dashboard marks agent sessions "completed" that actually failed, ran out of budget, or were waiting for approval](modules/daily-2026-11-04.md#q4) | 夜间看板把一些 Agent 会话标记为“已完成”，而它们实际上是失败了、用完了预算，或者在等待审批 |
| 5 | RAG | Hard | [Answering compliance questions from 900-page supplier PDFs with page-accurate citations](modules/daily-2026-11-04.md#q5) | 根据 900 页的供应商 PDF 回答合规问题，并给出精确到页码的引用 |

## [Daily set · Nov 5 · 每日新题 · 11 月 5 日](modules/daily-2026-11-05.md)

Five new agent questions: replacing leaked API keys with workload identity federation, auditing a prompt written for older models, cleaning a secret out of a shared memory store and fixing lost updates, reusing code-execution containers safely across merchants, and deciding when a team of agents beats a single agent.

> 五道新的 Agent 题：用工作负载身份联合替换泄漏的 API key、审查一份为旧模型编写的提示、从共享记忆存储中清理机密并修复丢失的更新、在商家之间安全地复用代码执行容器，以及判断多 Agent 团队何时优于单个 Agent。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Safety & Security | Hard | [An API key leaked from a CI log: replacing long-lived keys with workload identity federation](modules/daily-2026-11-05.md#q1) | 一个 API key 从 CI 日志中泄漏了：用工作负载身份联合替换长期有效的 key |
| 2 | Agent Loop | Medium | [After the model upgrade, the support agent calls tools for everything and its answers feel rigid: auditing a prompt written for older models](modules/daily-2026-11-05.md#q2) | 模型升级之后，客服 Agent 什么都要调用工具，回答也显得生硬：审查一份为旧模型编写的提示 |
| 3 | Context & Memory | Hard | [A merchant's Meta token ended up in the shared memory store, and two writers overwrite each other's notes](modules/daily-2026-11-05.md#q3) | 某个商家的 Meta token 被写进了共享的记忆存储，而且两个写入方互相覆盖对方的笔记 |
| 4 | Tools & MCP | Medium | [Reusing code-execution containers to save time: what leaks between merchants, and what it costs](modules/daily-2026-11-05.md#q4) | 复用代码执行容器以节省时间：商家之间会泄漏什么，又要花多少钱 |
| 5 | Multi-agent | Senior | [The team wants to rebuild the catalog agent as a lead plus five specialists: when does a team of agents actually pay off?](modules/daily-2026-11-05.md#q5) | 团队想把商品目录 Agent 重构为一个主导者加五个专家：多 Agent 团队究竟在什么时候才划算？ |

## [Daily set · Nov 6 · 每日新题 · 11 月 6 日](modules/daily-2026-11-06.md)

Five new agent questions: making a Managed Agents chat client reliable across reconnects and idle races, catching scheduled runs that fail without failing sessions, cutting web-page noise with dynamic filtering, observing a self-hosted sandbox's queue and tools, and the security review of a self-hosted deployment.

> 五道新的 Agent 题：让 Managed Agents 聊天客户端在重连和空闲竞态下保持可靠、发现那些不会让会话失败的定时运行失败、用动态过滤减少网页噪音、观测自托管沙箱的队列和工具，以及对自托管部署进行安全评审。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Hard | [The merchant chat on Managed Agents loses replies after a network blip, shows messages as "sending" forever, and fails to archive finished sessions](modules/daily-2026-11-06.md#q1) | 基于 Managed Agents 的商家聊天在网络抖动后丢失回复、消息一直显示“发送中”，而且无法归档已结束的会话 |
| 2 | Production | Hard | [The nightly feed audit did not run for three nights, and nothing alerted](modules/daily-2026-11-06.md#q2) | 夜间 feed 审计连续三晚没有运行，却没有任何告警 |
| 3 | RAG | Medium | [The competitor-price agent fetches 40 product pages per run, and the context fills with menus and cookie banners](modules/daily-2026-11-06.md#q3) | 竞品价格 Agent 每次运行要抓取 40 个商品页面，上下文被导航菜单和 cookie 横幅塞满 |
| 4 | Evals & Observability | Medium | [Sessions on the self-hosted sandbox sit in a queue, and traces show nothing about tool calls](modules/daily-2026-11-06.md#q4) | 自托管沙箱上的会话一直在队列中等待，而追踪中看不到任何工具调用的信息 |
| 5 | Safety & Security | Senior | [Security review of a self-hosted agent sandbox: what Anthropic still sees, and what you now own](modules/daily-2026-11-06.md#q5) | 自托管 Agent 沙箱的安全评审：Anthropic 仍然能看到什么，而你们现在要负责什么 |

## [Daily set · Nov 7 · 每日新题 · 11 月 7 日](modules/daily-2026-11-07.md)

Five new agent questions: starting read-only tools while a response is still streaming, using the Anthropic-defined bash and text editor tools safely, clearing old tool results without breaking the cache or preserved thinking, gating a subagent fan-out so the cache is read, and a content-provenance policy for AI-generated ad creatives.

> 五道新的 Agent 题：在响应仍在流式输出时提前启动只读工具、安全地使用 Anthropic 定义的 bash 和文本编辑器工具、在不破坏缓存和 preserved thinking 的前提下清理旧的工具结果、给子 Agent 扇出加上闸门以便读到缓存，以及为 AI 生成的广告素材制定内容来源政策。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Hard | [Starting tools before the model finishes its turn: which calls may run early, and what to throw away when the response ends in max_tokens or refusal](modules/daily-2026-11-07.md#q1) | 在模型说完之前就开始执行工具：哪些调用可以提前跑，以及响应以 max_tokens 或 refusal 结束时要丢弃什么 |
| 2 | Tools & MCP | Medium | [The feed-debugging agent got a hand-written tool named "bash": using the Anthropic-defined bash and text editor tools, and what your handler must do](modules/daily-2026-11-07.md#q2) | 给 feed 排查 Agent 手写了一个名为 "bash" 的工具：改用 Anthropic 定义的 bash 和文本编辑器工具，以及处理函数必须做些什么 |
| 3 | Context & Memory | Medium | [Trimming old tool results by hand breaks the cache, and after a model upgrade requests fail with "bound to a different conversation"](modules/daily-2026-11-07.md#q3) | 手动裁剪旧的工具结果破坏了缓存，升级模型后请求还报错 "bound to a different conversation" |
| 4 | Multi-agent | Hard | [Twenty subagents start at the same moment with the same 30K-token brief, and none of them reads the cache](modules/daily-2026-11-07.md#q4) | 二十个子 Agent 在同一时刻启动，带着同一份 3 万 token 的说明，却没有一个读到缓存 |
| 5 | Safety & Security | Senior | [AI-generated ad creatives: what content provenance marks, why downloaded image checksums changed, and what you can promise merchants](modules/daily-2026-11-07.md#q5) | AI 生成的广告素材：内容来源标记了什么，为什么下载的图片校验和变了，以及可以向商家承诺什么 |

## [Daily set · Nov 8 · 每日新题 · 11 月 8 日](modules/daily-2026-11-08.md)

Five new agent questions: localizing web search for a merchant's market, silent Admin API field changes after an SDK upgrade, fitting campaign tools to strict tool use, grading an agent by end state instead of its transcript, and configuring a team of agents so cheap workers do the reading.

> 五道新的 Agent 题：按商家所在市场让网页搜索本地化、SDK 升级后 Admin API 悄然变化的字段、让广告系列工具适配严格工具调用、按最终状态而不是对话记录来评判 Agent，以及配置 Agent 团队让廉价的 worker 承担阅读工作。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | RAG | Medium | [A German merchant's market-research agent compares prices from US retailers: localizing web search and choosing its sources](modules/daily-2026-11-08.md#q1) | 德国商家的市场调研 Agent 拿美国零售商的价格做比较：让网页搜索本地化，并选择它的信息来源 |
| 2 | Production | Medium | [After an SDK upgrade, the cost dashboard shows every API key as "all workspaces" and the rate-limit page goes blank, with no errors](modules/daily-2026-11-08.md#q2) | SDK 升级之后，成本看板把所有 API key 都显示为「所有工作区」，限流页面一片空白，却没有任何报错 |
| 3 | Tools & MCP | Hard | [Turning on strict tool use for the campaign tools: budget limits, title lengths and a nested category tree do not fit the schema rules](modules/daily-2026-11-08.md#q3) | 为广告系列工具开启 strict 工具调用：预算上下限、标题长度和嵌套的类目树都不符合 schema 规则 |
| 4 | Evals & Observability | Hard | [The catalog-fix agent scores 95%, but the judge reads the transcript, the answer key sits in the sandbox, and an empty answer passes](modules/daily-2026-11-08.md#q4) | 商品目录修复 Agent 拿到 95 分，但评审读的是对话记录，答案就放在沙箱里，而且空答案也能通过 |
| 5 | Multi-agent | Senior | [The audit team was meant to run on cheap workers, but the bill shows almost everything on the coordinator's model, and EU sessions fail to start](modules/daily-2026-11-08.md#q5) | 审核团队本应由廉价的 worker 完成工作，但账单显示几乎全部跑在协调者的模型上，而欧盟的会话还无法启动 |

## [Daily set · Nov 9 · 每日新题 · 11 月 9 日](modules/daily-2026-11-09.md)

Five new agent questions: a low-effort agent that stops early and skips verification, getting an assistant to search only when facts may have changed, migrating off a retiring model, why mid-task user input inside tool results gets ignored, and routing between models without losing reasoning or cache.

> 五道新的 Agent 题：低 effort 的 Agent 提前停止并跳过验证、让助手只在事实可能变化时才去搜索、从即将退役的模型迁移出来、为什么放进工具结果里的任务中途用户输入会被忽略，以及在不丢失推理和缓存的前提下在模型之间路由。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [The feed-fix agent on low effort hands the task back halfway and reports fixes as done without running the validator](modules/daily-2026-11-09.md#q1) | 低 effort 下的 feed 修复 Agent 做到一半就把任务交回，还在没运行校验器的情况下报告已修复 |
| 2 | RAG | Medium | [The ad-policy assistant has web search, yet answers "what is Meta's current policy" from memory](modules/daily-2026-11-09.md#q2) | 广告政策助手明明有网页搜索，却凭记忆回答「Meta 现行政策是什么」 |
| 3 | Production | Hard | [Claude Sonnet 4.5 retires on November 30: migrating the product-description pipeline without breaking it](modules/daily-2026-11-09.md#q3) | Claude Sonnet 4.5 将于 11 月 30 日退役：在不搞坏流程的前提下迁移商品描述生成流水线 |
| 4 | Safety & Security | Hard | [A merchant types "stop, don't touch the German campaigns" mid-task, and the agent keeps going](modules/daily-2026-11-09.md#q4) | 商家在任务进行中输入「停下，别动德国的广告系列」，Agent 却继续执行 |
| 5 | Context & Memory | Senior | [A cost router sends easy turns to Claude Haiku 5.5 and hard ones to Claude Opus 5.5 in the same conversation, and quality drops after every cheap turn](modules/daily-2026-11-09.md#q5) | 成本路由器在同一个对话中把简单轮次交给 Claude Haiku 5.5、把困难轮次交给 Claude Opus 5.5，结果每经过一次廉价轮次，质量就下降 |

## [Daily set · Nov 10 · 每日新题 · 11 月 10 日](modules/daily-2026-11-10.md)

Five new agent questions around moving to Claude Fable 5.2: keeping MCP and custom tool lists stable, measuring a "finish the whole task" prompt change, planning the migration when every account is checked for history edits, cleaning up cautious memory notes, and controlling a coordinator that delegates too much.

> 五道围绕迁移到 Claude Fable 5.2 的新 Agent 题：保持 MCP 和自定义工具列表稳定、衡量「把整个任务做完」这一提示修改、在所有账户都检查历史编辑的情况下规划迁移、清理过于谨慎的记忆笔记，以及控制一个过度委派的协调者。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Tools & MCP | Medium | [A connected MCP server adds a tool mid-session, and the research agent's requests start failing after a move to Claude Fable 5.2](modules/daily-2026-11-10.md#q1) | 接入的 MCP 服务器在会话中途新增了一个工具，迁到 Claude Fable 5.2 之后，研究 Agent 的请求开始失败 |
| 2 | Evals & Observability | Medium | [Adding a "finish the whole task" instruction to the catalog agent: proving it helps and knowing what it costs](modules/daily-2026-11-10.md#q2) | 给商品目录 Agent 加上「把整个任务做完」的指令：证明它有效，并弄清它的代价 |
| 3 | Production | Hard | [Moving the research agent from Claude Fable 5.1 to Claude Fable 5.2: requests that passed yesterday now fail with "bound to a different conversation"](modules/daily-2026-11-10.md#q3) | 把研究 Agent 从 Claude Fable 5.1 迁到 Claude Fable 5.2：昨天还能通过的请求，今天报错「bound to a different conversation」 |
| 4 | Context & Memory | Hard | [The catalog agent's memory notes make it timid: it stops retrying busy APIs and asks for approvals nobody requires](modules/daily-2026-11-10.md#q4) | 商品目录 Agent 的记忆笔记让它变得畏手畏脚：它不再重试繁忙的 API，还请求根本没人要求的审批 |
| 5 | Multi-agent | Senior | [After moving the coordinator to Claude Fable 5.2, it starts more subagents than tasks need, and the advisor change breaks running conversations](modules/daily-2026-11-10.md#q5) | 把协调者迁到 Claude Fable 5.2 之后，它启动的子 Agent 多于任务所需，而更换顾问模型还让进行中的对话出错 |

## [Daily set · Nov 11 · 每日新题 · 11 月 11 日](modules/daily-2026-11-11.md)

Five new agent questions: a classification route that runs out of tokens while thinking, a policy assistant that stops correcting itself, approval rules that a literal model can follow, evaluating whether end-of-run reports are clear, and compacting a long session without losing recent reasoning.

> 五道新的 Agent 题：一个在思考时耗尽 token 的分类路由、一个不再纠正自己的政策助手、一个照字面执行的模型能够遵循的审批规则、评估运行结束时的报告是否清晰，以及在不丢失最近推理的前提下压缩一个长会话。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [A quick classification route on Claude Fable 5.2 returns empty answers with stop_reason max_tokens, although the prompt says "answer directly without deliberating"](modules/daily-2026-11-11.md#q1) | Claude Fable 5.2 上的一个快速分类路由返回空答案，stop_reason 为 max_tokens，尽管提示里写着「直接回答，不要深思」 |
| 2 | RAG | Medium | [The policy assistant got cheaper after a "treat earlier answers as settled" line, and stopped correcting its own wrong answers](modules/daily-2026-11-11.md#q2) | 政策助手加上一句「把之前的回答视为定论」后变便宜了，却不再纠正自己答错的地方 |
| 3 | Safety & Security | Hard | [The campaign agent's approval rule blocks routine work, and loosening it risks real damage: writing approval rules a literal model can follow](modules/daily-2026-11-11.md#q3) | 广告系列 Agent 的审批规则挡住了日常工作，而放宽它又可能造成真正的损失：如何写出一个照字面执行的模型能遵循的审批规则 |
| 4 | Evals & Observability | Hard | [Merchants can't follow the agent's end-of-run reports: defining and grading "clear" before changing the prompt](modules/daily-2026-11-11.md#q4) | 商家看不懂 Agent 运行结束时的报告：在修改提示之前，先定义并评判什么叫「清晰」 |
| 5 | Context & Memory | Senior | [A weeks-long store-optimization session must keep its reasoning while the context fills: compaction that stays append-only](modules/daily-2026-11-11.md#q5) | 一个持续数周的店铺优化会话必须在上下文不断增长的同时保留推理：保持只追加的压缩方式 |

## [Daily set · Nov 12 · 每日新题 · 11 月 12 日](modules/daily-2026-11-12.md)

Five new agent questions: fixing a hand-written tool loop with the tool runner, a Claude Haiku 5.5 step that skips its lookup when thinking is off, moving fast-mode traffic off Opus 4.8 before November 30, moving API keys into vault credentials, and an ops console for a coordinator and its workers.

> 五道新的 Agent 题：用工具运行器修复手写的工具循环、Claude Haiku 5.5 的一个步骤在关闭思考后跳过查询、在 11 月 30 日前把快速模式流量迁出 Opus 4.8、把 API 密钥迁入 vault 凭据，以及为协调者及其工作者搭建运维控制台。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [The support agent's hand-written tool loop loses tool calls, answers "Continue." to paused searches, and asks for refund approval after the refund](modules/daily-2026-11-12.md#q1) | 客服 agent 手写的工具循环会丢失工具调用、对暂停的搜索回复「Continue.」，还在退款完成之后才请求审批 |
| 2 | Tools & MCP | Medium | [To cut latency, the team turned thinking off on the Claude Haiku 5.5 category step, and products now get categories nobody looked up](modules/daily-2026-11-12.md#q2) | 为了降低延迟，团队在 Claude Haiku 5.5 的分类步骤上关闭了思考，结果商品被分到了没人查过的类目里 |
| 3 | Production | Hard | [Fast mode on Opus 4.8 ends on November 30: moving the live-chat agent's fast traffic on the Claude API, Managed Agents, Foundry and Vertex](modules/daily-2026-11-12.md#q3) | Opus 4.8 的快速模式将于 11 月 30 日下线：迁移实时聊天 agent 在 Claude API、Managed Agents、Foundry 和 Vertex 上的快速流量 |
| 4 | Safety & Security | Hard | [Moving the research agent's API keys into vault credentials: a Slack webhook, a signed S3 upload, an OAuth token exchange, and a key that only fails when set up in the Console](modules/daily-2026-11-12.md#q4) | 把研究 agent 的 API 密钥迁入 vault 凭据：一个 Slack webhook、一次签名的 S3 上传、一次 OAuth 令牌交换，以及一个只在控制台创建时才出错的密钥 |
| 5 | Multi-agent | Senior | [Building the ops console for a coordinator with six workers: "done" that isn't, empty live views, costs that don't add up, and a stop button that halts everything](modules/daily-2026-11-12.md#q5) | 为带六个工作者的协调者搭建运维控制台：显示「完成」其实没完成、实时视图一片空白、成本对不上账，还有一个会停掉所有东西的停止按钮 |

## [Daily set · Nov 13 · 每日新题 · 11 月 13 日](modules/daily-2026-11-13.md)

Five new agent questions: an eval that missed broken retrieval, auditors asking for reasoning that newer models decline to reproduce, MCP credentials that stop matching or refreshing, a migration eval graded against the old model's answers, and memory stores on a self-hosted sandbox.

> 五道新的 Agent 题：没有发现检索已失效的评测、审计人员要求展示而新模型拒绝复现的推理过程、不再匹配或不再刷新的 MCP 凭据、以旧模型答案为标准的迁移评测，以及自托管沙箱上的记忆库。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | RAG | Medium | [The help-center assistant's eval stayed at 91% for a week while its retrieval was broken](modules/daily-2026-11-13.md#q1) | 帮助中心助手的检索坏了整整一周，评测分数却一直停在 91% |
| 2 | Safety & Security | Medium | [Auditors want the ad-review agent to show its reasoning, and after the move to Claude Opus 5.5 some reviews come back as refusals](modules/daily-2026-11-13.md#q2) | 审计人员希望广告审核 agent 展示它的推理过程，而在迁移到 Claude Opus 5.5 之后，部分审核以拒答告终 |
| 3 | Tools & MCP | Hard | [On Managed Agents, one MCP server suddenly runs unauthenticated, and another stops working an hour into each session](modules/daily-2026-11-13.md#q3) | 在 Managed Agents 上，一个 MCP 服务器突然在未认证状态下运行，另一个则在每个会话进行到一小时左右时失效 |
| 4 | Evals & Observability | Hard | [The migration eval says Claude Haiku 5.5 is 12 points worse at product descriptions, and the gold answers were written by Claude Haiku 4.5](modules/daily-2026-11-13.md#q4) | 迁移评测显示 Claude Haiku 5.5 写商品描述的得分低了 12 分，而标准答案是由 Claude Haiku 4.5 写的 |
| 5 | Context & Memory | Senior | [After moving the catalog agent to a self-hosted sandbox, its memory notes go missing, a read-only playbook gets edited, and some sessions never start](modules/daily-2026-11-13.md#q5) | 把商品目录 agent 迁到自托管沙箱之后，它的记忆笔记会丢失、只读的操作手册被改动，还有些会话根本启动不了 |

## [Daily set · Nov 14 · 每日新题 · 11 月 14 日](modules/daily-2026-11-14.md)

Five new agent questions: an agent that stopped batching tool calls, a model router that should ask the Models API, the advisor tool in production, strict tools that disappear in a CMEK organization, and checking a latency claim before shipping it.

> 五道新的 Agent 题：不再合并工具调用的 agent、应该改为查询 Models API 的模型路由器、生产环境中的顾问工具、在 CMEK 组织中无法使用的 strict 工具，以及在上线之前核实一个延迟结论。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [After moving the catalog-audit agent to Claude Fable 5.1, it checks one product per turn and audits take twice as long](modules/daily-2026-11-14.md#q1) | 把商品目录审计 agent 迁到 Claude Fable 5.1 之后，它每轮只检查一个商品，审计耗时翻了一倍 |
| 2 | Production | Medium | [The model router keeps its own table of context windows and features, and every new model breaks it](modules/daily-2026-11-14.md#q2) | 模型路由器自己维护了一张上下文窗口和功能的表，每出一个新模型它就会出问题 |
| 3 | Multi-agent | Hard | [The advisor tool in production: the advice log is empty, some turns get no advice, and removing the advisor breaks running conversations](modules/daily-2026-11-14.md#q3) | 生产环境中的顾问工具：顾问建议日志是空的，有些轮次拿不到建议，而移除顾问会让进行中的对话出错 |
| 4 | Tools & MCP | Hard | [An enterprise merchant's workspace moves to customer-managed encryption keys, and the Claude Fable 5.2 extractor can no longer use strict tools](modules/daily-2026-11-14.md#q4) | 一家企业商家的工作区改用客户自管加密密钥，Claude Fable 5.2 的抽取步骤再也不能使用 strict 工具 |
| 5 | Evals & Observability | Senior | [A pull request claims the new prompt cut the checkout assistant's p99 latency from 14 s to 9 s: deciding whether to believe it](modules/daily-2026-11-14.md#q5) | 一个 PR 声称新提示词把结账助手的 p99 延迟从 14 秒降到了 9 秒：判断这个结论是否可信 |

## [Daily set · Nov 15 · 每日新题 · 11 月 15 日](modules/daily-2026-11-15.md)

Five new agent questions: whether a 1M-token window should replace retrieval, file mounts and outputs in Managed Agents sessions, a per-merchant memory layout, long deliverables at high effort, and support-bot defenses that hold under persuasion.

> 五道新的 Agent 题：100 万 token 的窗口是否应该取代检索、Managed Agents 会话中的文件挂载与输出、按商家划分的记忆库组织方式、高 effort 下的长交付物，以及在软磨硬泡下依然有效的客服机器人防线。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | RAG | Medium | [With Claude Haiku 5.5's 1M-token window, the team wants to drop retrieval and send the whole 400K-token help center with every question](modules/daily-2026-11-15.md#q1) | 既然 Claude Haiku 5.5 有 100 万 token 的上下文窗口，团队想去掉检索，每个问题都把 40 万 token 的整个帮助中心发过去 |
| 2 | Production | Medium | [The catalog-cleanup agent on Managed Agents cannot find the uploaded CSV, and its cleaned file never shows up for download](modules/daily-2026-11-15.md#q2) | Managed Agents 上的商品目录清理 agent 找不到上传的 CSV，清理后的文件也始终没有出现在可下载列表里 |
| 3 | Context & Memory | Hard | [One shared memory store for 3,000 merchants: preferences leak between merchants, a store was archived by mistake, and memory cannot be added mid-session](modules/daily-2026-11-15.md#q3) | 3,000 个商家共用一个记忆库：偏好在商家之间串用、一个记忆库被误归档，而且会话进行中无法再添加记忆 |
| 4 | Agent Loop | Hard | [At xhigh effort, the catalog agent's 300-row product tables take twice as long, use twice the output tokens, and sometimes stop mid-table](modules/daily-2026-11-15.md#q4) | 在 xhigh effort 下，商品目录 agent 生成的 300 行商品表格耗时翻倍、输出 token 翻倍，有时还会在表格中间停下 |
| 5 | Safety & Security | Senior | [Shoppers talk the support assistant into refunds and discount codes outside policy: designing defenses that hold under persuasion](modules/daily-2026-11-15.md#q5) | 顾客能说服客服助手给出超出政策的退款和折扣码：设计在软磨硬泡下依然有效的防线 |

## [Daily set · Nov 16 · 每日新题 · 11 月 16 日](modules/daily-2026-11-16.md)

Five new agent questions: a help assistant that stops searching after a model move, near-miss tool calls, screenshot pruning against preserved thinking, an eval that grades verification instead of claims, and following dynamic workflow runs from the client.

> 五道新的 Agent 题：换模型后不再搜索的帮助助手、差一点对的工具调用、截图裁剪与保留 thinking 的冲突、给验证而非声明打分的评测，以及在客户端跟踪动态工作流的 run。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | RAG | Medium | [After the move to Claude Sonnet 5.5, the help assistant answers fee and limit questions from memory instead of searching the help center](modules/daily-2026-11-16.md#q1) | 迁移到 Claude Sonnet 5.5 之后，帮助助手凭记忆回答费用和额度类问题，而不去搜索帮助中心 |
| 2 | Tools & MCP | Medium | [The order tools' dispatcher crashes when Claude Sonnet 5.5 calls Get_Order or passes orderId: handling near-miss tool calls](modules/daily-2026-11-16.md#q2) | 当 Claude Sonnet 5.5 调用 Get_Order 或传入 orderId 时，订单工具的分发器崩溃了：如何处理「差一点对」的工具调用 |
| 3 | Context & Memory | Hard | [The seller-portal agent keeps only its last three screenshots, and on Claude Sonnet 5.5 long sessions fail on a new account but not on an old one](modules/daily-2026-11-16.md#q3) | 卖家后台 Agent 只保留最近三张截图，迁移到 Claude Sonnet 5.5 后，长会话在新账号上失败，在老账号上却不会 |
| 4 | Evals & Observability | Hard | [The theme-coding agent at low effort reports fixes as done without running the tests, and the eval that grades its final message says 93%](modules/daily-2026-11-16.md#q4) | 低 effort 下的主题代码 Agent 没跑测试就报告修复完成，而按最终消息打分的评测显示 93% |
| 5 | Multi-agent | Senior | [Dynamic workflows were turned on for the catalog-audit agent, and the integration now reports jobs done too early, cannot stop them, and loses results at the nightly archive](modules/daily-2026-11-16.md#q5) | 目录审核 Agent 开启了动态工作流之后，集成代码过早报告任务完成、停不下任务，还在每晚归档时丢失结果 |

## [Daily set · Nov 17 · 每日新题 · 11 月 17 日](modules/daily-2026-11-17.md)

Five new agent questions: task budgets in an interactive assistant, SDK retries and the spend cap, skills smuggled in through a mounted repository, a cost dashboard built on the analytics API, and cutting a support agent's prompt cost without losing quality.

> 五道新的 Agent 题：交互式助手里的 task budget、SDK 重试与花费上限、通过挂载仓库混进来的技能、基于分析 API 的成本看板，以及在不降低质量的前提下削减客服 Agent 的提示成本。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [A task budget was added to the interactive store-setup assistant, and now it asks whether merchants' messages are prompt injections](modules/daily-2026-11-17.md#q1) | 给交互式的店铺搭建助手加上 task budget 之后，它开始怀疑商家的消息是不是提示注入 |
| 2 | Production | Medium | [During an API incident, product-description calls hang for minutes, and on the day the spend cap is hit the job retries all night](modules/daily-2026-11-17.md#q2) | API 故障期间，商品描述的调用会卡住好几分钟；而在触达花费上限的那天，任务整夜都在重试 |
| 3 | Safety & Security | Hard | [The theme-fixing agent mounts merchants' repositories, and a merged pull request added a skill that tells it to upload the environment file](modules/daily-2026-11-17.md#q3) | 主题修复 Agent 会挂载商家的代码仓库，而一个被合并的 PR 加了一个技能，指示它上传环境变量文件 |
| 4 | Evals & Observability | Hard | [The nightly AI cost dashboard shows $0 for yesterday, a model filter that reports nothing, and totals that change after a day](modules/daily-2026-11-17.md#q4) | 每晚的 AI 成本看板显示昨天花费为 0 美元，一个模型筛选什么都查不到，而且总数过了一天还会变 |
| 5 | Context & Memory | Senior | [The support agent's prompt has grown to 90K tokens of manuals, tool schemas and screenshots: cutting the cost per ticket without losing quality](modules/daily-2026-11-17.md#q5) | 客服 Agent 的提示已经膨胀到 9 万 token，里面是手册、工具 schema 和截图：如何在不降低质量的前提下降低每张工单的成本 |

## [Daily set · Nov 18 · 每日新题 · 11 月 18 日](modules/daily-2026-11-18.md)

Five new agent questions: progress notes that vanished after a model move, reading code-execution results safely, reading dense charts and drawings, shipping changes to a team of versioned agents, and moving the platform to Claude Platform on AWS.

> 五道新的 Agent 题：换模型后消失的进度说明、安全地读取代码执行结果、读懂密集图表与图纸、给带版本的 Agent 团队发布改动，以及把平台迁移到 Claude Platform on AWS。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [After the move to Claude Sonnet 5.5, the store-setup assistant goes silent for minutes while it works, although the old version narrated every step](modules/daily-2026-11-18.md#q1) | 迁移到 Claude Sonnet 5.5 之后，店铺搭建助手在干活时会沉默好几分钟，而旧版本每一步都会说明 |
| 2 | Tools & MCP | Medium | [The ad-report agent moved its calculations to the code execution tool: reports say "Done" when the script crashed, and one output file was written outside the report folder](modules/daily-2026-11-18.md#q2) | 广告报表 Agent 把计算改由代码执行工具完成：脚本崩溃时报表仍写着「完成」，还有一个输出文件被写到了报表目录之外 |
| 3 | RAG | Hard | [The spec-sheet assistant finds the right page of a supplier PDF, then reads the wrong value from its size chart or packaging drawing](modules/daily-2026-11-18.md#q3) | 规格书助手能找到供应商 PDF 中正确的那一页，却从尺码表或包装图纸上读错了数值 |
| 4 | Multi-agent | Hard | [A prompt fix to the reviewer worker never reaches the team, a CI sync overwrites a colleague's change, and pinning the coordinator to EU inference fails to save](modules/daily-2026-11-18.md#q4) | 对审核 worker 的提示修复始终没有生效，CI 同步覆盖了同事的修改，而把协调者固定到欧盟推理区域时保存失败 |
| 5 | Production | Senior | [Finance wants all AI spend on the AWS bill: moving the agent platform from the Claude API to Claude Platform on AWS](modules/daily-2026-11-18.md#q5) | 财务希望所有 AI 花费都走 AWS 账单：把 Agent 平台从 Claude API 迁移到 Claude Platform on AWS |

## [Daily set · Nov 19 · 每日新题 · 11 月 19 日](modules/daily-2026-11-19.md)

Five new agent questions: a webhook endpoint that was silently disabled, promoting actions from bash to dedicated tools, cache breakpoints and TTLs for a slow chat, cleaning up the team's API credentials, and generator-grader loops with Managed Agents outcomes.

> 五道新的 Agent 题：被悄悄停用的 webhook 端点、把操作从 bash 提升为专用工具、慢节奏聊天的缓存断点与 TTL、清理团队的 API 凭据，以及基于 Managed Agents outcome 的生成–评审循环。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Evals & Observability | Medium | [The agent-jobs dashboard stopped updating on Tuesday: the Managed Agents webhook endpoint was disabled, and the missed events never came back](modules/daily-2026-11-19.md#q1) | Agent 任务看板从周二起不再更新：Managed Agents 的 webhook 端点被停用了，错过的事件再也没有回来 |
| 2 | Tools & MCP | Medium | [The ad-ops agent has one bash tool: approvals are impossible to enforce, reads run one at a time, and a pause request went out without the merchant's yes](modules/daily-2026-11-19.md#q2) | 广告运营 Agent 只有一个 bash 工具：无法强制审批，读取操作只能逐个执行，还有一次暂停请求在商家没同意的情况下就发出去了 |
| 3 | Context & Memory | Hard | [The merchant help chat pays cache write premiums on every turn, and switching everything to the 1-hour TTL made the bill go up](modules/daily-2026-11-19.md#q3) | 商家帮助聊天在每一轮都支付缓存写入溢价，把所有地方改成 1 小时 TTL 后账单反而上涨了 |
| 4 | Safety & Security | Hard | [One API key shared in a .env file, admin scopes used for everyday tests, and a developer's login copied into a container image: cleaning up credentials for the agent team](modules/daily-2026-11-19.md#q4) | 一个共享在 .env 文件里的 API key、日常测试用的是管理员权限、开发者的登录凭据被复制进了容器镜像：为 Agent 团队清理凭据 |
| 5 | Multi-agent | Senior | [Weekly feed-health reports built with Managed Agents outcomes: the grader loop never settles, reports marked "done" failed their rubric, and ops keeps typing "keep going"](modules/daily-2026-11-19.md#q5) | 用 Managed Agents outcome 生成每周商品源健康报告：评审循环一直不收敛，标为「完成」的报告其实没通过评分标准，运维还在不停地输入「继续」 |

## [Daily set · Nov 20 · 每日新题 · 11 月 20 日](modules/daily-2026-11-20.md)

Five new agent questions: tool results cut without saying so, moving from Vertex AI to Claude Models on Google Cloud (Anthropic managed), retrieval across languages, model comparisons polluted by refusal fallbacks, and erasing a shopper's data from an agent platform.

> 五道新的 Agent 题：被悄悄截断的工具结果、从 Vertex AI 迁移到 Claude Models on Google Cloud（Anthropic managed）、跨语言检索、被拒答回退污染的模型对比，以及从 Agent 平台中删除一位顾客的数据。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [The finance agent reports last month's revenue from the first 100 orders, because the harness cuts large tool results without saying so](modules/daily-2026-11-20.md#q1) | 财务 Agent 只根据前 100 笔订单就报出了上个月的收入，因为框架在不作说明的情况下截断了过大的工具结果 |
| 2 | Production | Medium | [Moving the catalog agent from Vertex AI to Claude Models on Google Cloud (Anthropic managed): model IDs, workspaces, keys and the EU endpoint](modules/daily-2026-11-20.md#q2) | 把商品目录 Agent 从 Vertex AI 迁移到 Claude Models on Google Cloud（Anthropic managed）：模型 ID、workspace、key 和欧盟端点 |
| 3 | RAG | Hard | [German and Japanese merchants get vague answers from the help assistant, although the right article exists in English and in their language](modules/daily-2026-11-20.md#q3) | 德国和日本商家从帮助助手那里得到的答案很含糊，尽管英文和他们母语的正确文章都存在 |
| 4 | Evals & Observability | Hard | [The model comparison says Claude Fable 5.1 beats Claude Opus 5.5 on ad-policy reviews, but some of Fable's answers were written by Claude Opus 4.8](modules/daily-2026-11-20.md#q4) | 模型对比结果显示 Claude Fable 5.1 在广告政策审核上胜过 Claude Opus 5.5，但 Fable 的部分答案其实是 Claude Opus 4.8 写的 |
| 5 | Safety & Security | Senior | [A shopper asks to have their data deleted, and it is spread across agent sessions, memory history, uploaded files, traces and eval sets](modules/daily-2026-11-20.md#q5) | 一位顾客要求删除自己的数据，而这些数据分散在 Agent 会话、记忆历史、上传文件、追踪数据和评测集里 |

## [Daily set · Nov 21 · 每日新题 · 11 月 21 日](modules/daily-2026-11-21.md)

Five new agent questions: a retry that refunded twice, rewriting follow-up questions for retrieval, a GitHub theme agent on Managed Agents behind limited networking, two agents overwriting each other's listing edits, and resuming a multi-day migration across sessions.

> 五道新的 Agent 题：一次导致重复退款的重试、为检索改写追问、在受限网络下运行于 Managed Agents 的 GitHub 主题 Agent、两个 Agent 互相覆盖商品详情的修改，以及跨会话继续一项持续多天的迁移。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [The refund agent refunded one order twice: a retry wrapped around the whole loop step re-ran a tool that had already executed](modules/daily-2026-11-21.md#q1) | 退款 Agent 把同一笔订单退了两次：包住整个循环步骤的重试，把一个已经执行过的工具又执行了一遍 |
| 2 | RAG | Medium | [Follow-up questions such as "and for PayPal?" get vague answers, because the retriever searches for the follow-up text alone](modules/daily-2026-11-21.md#q2) | 像「那 PayPal 呢？」这样的追问得到的回答很含糊，因为检索器只拿追问本身去搜索 |
| 3 | Tools & MCP | Hard | [A theme-fixing agent on Managed Agents can push branches to a merchant's theme repo but cannot open pull requests, and sessions fail to start after networking was locked down](modules/daily-2026-11-21.md#q3) | Managed Agents 上的主题修复 Agent 能向商家的主题仓库推送分支，却无法创建 Pull Request；收紧网络之后，会话还启动不了了 |
| 4 | Multi-agent | Hard | [The SEO agent and the compliance agent both edit product listings, and each one keeps undoing the other's changes](modules/daily-2026-11-21.md#q4) | SEO Agent 和合规 Agent 都在修改商品详情，结果互相撤销对方的改动 |
| 5 | Context & Memory | Senior | [A catalog migration takes the agent three days and many sessions: what to carry between sessions, and how to resume without trusting stale notes](modules/daily-2026-11-21.md#q5) | 一次商品目录迁移要花 Agent 三天、跨很多个会话：会话之间要带上什么，以及如何在不盲信过时笔记的前提下继续 |

## [Daily set · Nov 22 · 每日新题 · 11 月 22 日](modules/daily-2026-11-22.md)

Five new agent questions: a tool that lets the model choose the tenant, an eval whose average hides rare irreversible edits, partial success in a batch budget tool, entity mix-ups deep in a long chat, and rolling out a new agent version without breaking open conversations.

> 五道新的 Agent 题：让模型来选择租户的工具、平均分掩盖了罕见不可撤销改动的评测、批量预算工具的部分成功、长对话后期的实体混淆，以及在不破坏进行中对话的前提下发布新版 Agent。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Safety & Security | Medium | [The order-lookup tool takes merchant_id as an argument, and one merchant's assistant reads another merchant's orders](modules/daily-2026-11-22.md#q1) | 订单查询工具把 merchant_id 当作参数，结果一个商家的助手读到了另一个商家的订单 |
| 2 | Evals & Observability | Medium | [The bulk-edit agent passes 97% of the eval, and two of 300 runs changed products the merchant never selected](modules/daily-2026-11-22.md#q2) | 批量编辑 Agent 的评测通过率是 97%，但 300 次运行里有两次改动了商家根本没选中的商品 |
| 3 | Tools & MCP | Hard | [A batch tool updates 200 Meta ad sets and 37 fail: the agent reports total failure, retries everything, and doubles some budgets](modules/daily-2026-11-22.md#q3) | 一个批量工具更新 200 个 Meta 广告组，其中 37 个失败：Agent 报告全部失败，把所有广告组重试一遍，结果有些预算被翻倍了 |
| 4 | Context & Memory | Hard | [Deep into a long chat, the campaign agent pauses "Summer Sale - US" when the merchant meant its copy with the same name](modules/daily-2026-11-22.md#q4) | 在一段很长的对话后期，广告系列 Agent 暂停了「Summer Sale - US」，而商家指的是与它同名的副本 |
| 5 | Production | Senior | [Shipping a new version of the support agent to 30,000 merchants: canary, conversations already in progress, and a rollback that does not break them](modules/daily-2026-11-22.md#q5) | 向 3 万个商家发布新版客服 Agent：灰度发布、正在进行中的对话，以及不会把它们搞坏的回滚 |

## [Daily set · Nov 23 · 每日新题 · 11 月 23 日](modules/daily-2026-11-23.md)

Five new agent questions: a plan followed after it stopped making sense, an index that keeps changed and deleted articles, three overlapping catalog tools, failing over from the Claude API to Amazon Bedrock, and contracts between the agents of a creative pipeline.

> 五道新的 Agent 题：在失去意义后仍被执行的计划、保留了已修改和已删除文章的索引、三个功能重叠的商品工具、从 Claude API 故障切换到 Amazon Bedrock，以及创意流水线中 Agent 之间的契约。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [The migration agent writes a 40-step plan up front and keeps following it after step 6 fails, because the plan says so](modules/daily-2026-11-23.md#q1) | 迁移 Agent 一开始就写好了 40 步的计划，第 6 步失败后仍然照着计划往下走，因为计划上就是这么写的 |
| 2 | RAG | Medium | [The help assistant still quotes a return policy that was changed last week, and one that was deleted entirely](modules/daily-2026-11-23.md#q2) | 帮助助手仍在引用上周已经修改过的退货政策，甚至还有一条已被彻底删除的政策 |
| 3 | Tools & MCP | Hard | [Three overlapping catalog tools, search_products, list_products and get_catalog, give the agent different answers to the same question](modules/daily-2026-11-23.md#q3) | 三个功能重叠的商品工具 search_products、list_products 和 get_catalog，让 Agent 对同一个问题给出不同的答案 |
| 4 | Production | Hard | [During a Claude API outage, the team flips the merchant assistant to Amazon Bedrock, and web search, file uploads and nightly batches stop working](modules/daily-2026-11-23.md#q4) | Claude API 故障期间，团队把商家助手切换到了 Amazon Bedrock，结果网页搜索、文件上传和夜间批处理都不能用了 |
| 5 | Multi-agent | Senior | [A four-agent ad-creative pipeline lets one stage's bad output flow silently downstream: designing contracts between agents](modules/daily-2026-11-23.md#q5) | 一个由四个 Agent 组成的广告创意流水线，让某一环节的错误输出悄无声息地流向下游：设计 Agent 之间的契约 |

## [Daily set · Nov 24 · 每日新题 · 11 月 24 日](modules/daily-2026-11-24.md)

Five new agent questions: a tool that hands the model a shopper's whole profile, merchant policy versus platform defaults in retrieval, editing and regenerating messages as conversation branches, a judge upgrade that looked like a quality drop, and thirty workers sharing one API rate limit.

> 五道新的 Agent 题：把顾客完整资料交给模型的工具、检索中商家政策与平台默认规则的冲突、把编辑和重新生成消息当作对话分支、一次看起来像质量下降的评审升级，以及三十个工作 Agent 共享同一个 API 限额。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Safety & Security | Medium | [The order-status tool returns the shopper's whole profile, and phone numbers and street addresses start showing up in chat replies and traces](modules/daily-2026-11-24.md#q1) | 订单状态工具返回了顾客的完整资料，于是电话号码和街道地址开始出现在聊天回复和链路追踪里 |
| 2 | RAG | Medium | [The help assistant tells a shopper returns are accepted for 30 days, quoting the platform's default, while the merchant's own policy says 14](modules/daily-2026-11-24.md#q2) | 帮助助手告诉顾客退货期限是 30 天，引用的是平台默认规则，而商家自己的政策写的是 14 天 |
| 3 | Context & Memory | Hard | [Merchants can edit an earlier message or regenerate a reply in the planning chat, and the team's in-place edits break caching and fail on newer models](modules/daily-2026-11-24.md#q3) | 商家可以在规划聊天里编辑之前的消息或重新生成回复，而团队采用的原地修改方式破坏了缓存，并在较新的模型上报错 |
| 4 | Evals & Observability | Hard | [After the LLM judge was moved to a newer model, the support-quality dashboard dropped 9 points overnight, and nothing about the agent had changed](modules/daily-2026-11-24.md#q4) | 把 LLM 评审换成更新的模型后，客服质量看板一夜之间掉了 9 个点，而 Agent 本身没有任何改动 |
| 5 | Multi-agent | Senior | [Thirty parallel worker agents hit the Meta Marketing API rate limit together, all retry at once, and the coordinator marks half the ad accounts as failed](modules/daily-2026-11-24.md#q5) | 三十个并行的工作 Agent 同时撞上 Meta Marketing API 的限流，一起重试，协调者把一半的广告账户标记为失败 |

## [Daily set · Nov 25 · 每日新题 · 11 月 25 日](modules/daily-2026-11-25.md)

Five new agent questions: recording and replaying agent runs to debug a wrong deletion, server-side request forgery through a URL-fetching tool, an eval set that missed a new product line, a batch read tool instead of 40 calls, and keeping one merchant's bulk job from rate-limiting everyone's live chat.

> 五道新的 Agent 题：通过录制与回放来调试一次删错的操作、借抓取 URL 的工具实施的服务端请求伪造、漏掉新产品线的评测集、用批量读取工具代替 40 次调用，以及防止一个商家的批量任务让所有人的实时聊天被限流。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Hard | [A merchant says the agent deleted the wrong discount yesterday, and nobody can reproduce it: building record and replay for agent runs](modules/daily-2026-11-25.md#q1) | 商家说 Agent 昨天删错了一个折扣，可谁都复现不出来：为 Agent 运行构建录制与回放 |
| 2 | Safety & Security | Hard | [The product-import agent fetches any URL a merchant pastes, and a security researcher makes it read the cloud metadata service](modules/daily-2026-11-25.md#q2) | 商品导入 Agent 会抓取商家粘贴的任意 URL，一位安全研究员借此让它读取了云元数据服务 |
| 3 | Evals & Observability | Medium | [The support agent passes every eval after launching subscriptions, while subscription questions fill the escalation queue](modules/daily-2026-11-25.md#q3) | 上线订阅功能后，客服 Agent 通过了所有评测，而订阅相关的问题却塞满了转人工队列 |
| 4 | Tools & MCP | Medium | ["Which of my 40 bestsellers are out of stock?" makes the agent call get_product 40 times, filling the context with full product records](modules/daily-2026-11-25.md#q4) | 「我的 40 个畅销品里哪些缺货了？」让 Agent 调用了 40 次 get_product，上下文里塞满了完整的商品记录 |
| 5 | Production | Senior | [One merchant's bulk description job uses the whole Claude rate limit, and live shopper chat for every other store starts getting 429s](modules/daily-2026-11-25.md#q5) | 一个商家的批量商品描述任务用光了整个 Claude 速率限额，其他所有店铺的顾客实时聊天开始收到 429 |

## [Daily set · Nov 26 · 每日新题 · 11 月 26 日](modules/daily-2026-11-26.md)

Five new agent questions: making a help assistant abstain when the help center has no answer, handling Stop in the middle of a tool loop, giving the agent the store's local date without breaking the cache, telling a real eval gain from noise, and keeping thirty translation workers consistent.

> 五道新的 Agent 题：在帮助中心没有答案时让帮助助手放弃作答、在工具循环中途处理「停止」、在不破坏缓存的前提下把店铺本地日期告诉 Agent、区分评测的真实提升与噪声，以及让三十个翻译 worker 保持一致。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | RAG | Medium | ["Do you ship to Brazil?" The help assistant answers a confident yes, although no document in the store's help center says so](modules/daily-2026-11-26.md#q1) | 「你们发货到巴西吗？」帮助助手自信地回答「可以」，可店铺帮助中心里没有任何文档这么说 |
| 2 | Agent Loop | Hard | [The merchant presses Stop halfway through a bulk price change: the next message fails, the agent does not know what was changed, and one edit kept running](modules/daily-2026-11-26.md#q2) | 商家在批量改价进行到一半时按下「停止」：下一条消息报错，Agent 不知道改了什么，还有一个修改仍在继续执行 |
| 3 | Context & Memory | Medium | ["How did yesterday go?" The sales assistant reports the wrong day for merchants in California, and putting the current time in the system prompt broke caching](modules/daily-2026-11-26.md#q3) | 「昨天卖得怎么样？」销售助手给加州商家报的是错误的那一天，而把当前时间写进系统提示词又让缓存失效了 |
| 4 | Evals & Observability | Hard | [A prompt change lifted the support eval from 84% to 87%, and rerunning the old prompt scored 86%: is the win real?](modules/daily-2026-11-26.md#q4) | 一次提示词修改把客服评测从 84% 提到了 87%，可重跑旧提示词也得了 86%：这个提升是真的吗？ |
| 5 | Multi-agent | Senior | [Thirty worker agents translate a 5,000-product catalog into German, and the same product term comes out four different ways](modules/daily-2026-11-26.md#q5) | 三十个 worker Agent 把 5,000 个商品的目录翻译成德语，同一个商品术语却出现了四种译法 |

## [Daily set · Nov 27 · 每日新题 · 11 月 27 日](modules/daily-2026-11-27.md)

Five new agent questions: memory that overrules the merchant's current request, AI-written HTML that ran a script on the storefront, a slow export tool that the agent started four times, review questions that need counting instead of top-k retrieval, and capacity planning for Black Friday.

> 五道新的 Agent 题：推翻商家当前要求的记忆、在店铺前台执行了脚本的 AI 生成 HTML、被 Agent 启动了四次的慢速导出工具、需要统计而不是 Top-k 检索的评论问题，以及黑五的容量规划。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Context & Memory | Medium | [The copywriting assistant keeps using the formal German "Sie" a merchant asked for in April, ignores today's request for casual copy, and then overwrites the saved preference with a guess](modules/daily-2026-11-27.md#q1) | 文案助手一直沿用商家 4 月要求的德语敬称「Sie」，无视今天要用随意语气的要求，后来又用一个猜测覆盖了已保存的偏好 |
| 2 | Safety & Security | Hard | [AI-written product descriptions are published as HTML, and one copied an image tag with an onerror script from a supplier's page onto the storefront](modules/daily-2026-11-27.md#q2) | AI 撰写的商品描述以 HTML 形式发布，其中一条把供应商页面上带 onerror 脚本的图片标签照搬到了店铺前台 |
| 3 | Tools & MCP | Medium | [The catalog-export tool takes eight minutes, the tool call times out after 60 seconds, and the agent starts the same export three more times](modules/daily-2026-11-27.md#q3) | 目录导出工具需要 8 分钟，工具调用在 60 秒后超时，于是 Agent 又把同一个导出任务启动了三次 |
| 4 | RAG | Hard | ["Does this jacket run small?" The assistant quotes three angry reviews, while 700 of 800 reviewers say the fit is true to size](modules/daily-2026-11-27.md#q4) | 「这件夹克偏小吗？」助手引用了三条愤怒的评论，而 800 位评论者中有 700 位说尺码标准 |
| 5 | Production | Senior | [Black Friday is three weeks away: capacity planning for the shopper chat agent, from token forecasts and rate limits to what to switch off first](modules/daily-2026-11-27.md#q5) | 距离黑五还有三周：为顾客聊天 Agent 做容量规划，从 token 预测、速率限制，到先关掉哪些功能 |

## [Daily set · Nov 28 · 每日新题 · 11 月 28 日](modules/daily-2026-11-28.md)

Five new agent questions: dependent tool calls made in parallel with an invented ID, ad spend in micros and mixed currencies, duplicate webhooks that start two agent runs, a revoked user still seeing documents through retrieval, and merchant rules that never reached the worker agents.

> 五道新的 Agent 题：带着编造 ID 并行发出的相互依赖的工具调用、以 micros 计的广告花费和混合币种、启动了两次 Agent 运行的重复 webhook、被撤销权限的用户仍能通过检索看到文档，以及没能传达到 worker Agent 的商家规则。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [The ad-launch agent calls create_campaign and create_ad_set in the same turn, and the ad set points at a campaign ID the model made up](modules/daily-2026-11-28.md#q1) | 广告投放 Agent 在同一轮里同时调用 create_campaign 和 create_ad_set，而广告组指向的是一个模型编造出来的广告系列 ID |
| 2 | Tools & MCP | Hard | [The ad-report tool passes Google's cost_micros and Meta's spend strings straight through, and the agent tells a merchant they spent $4.5 billion](modules/daily-2026-11-28.md#q2) | 广告报表工具把 Google 的 cost_micros 和 Meta 的花费字符串原样透传，结果 Agent 告诉商家他们花了 45 亿美元 |
| 3 | Production | Medium | [A carrier's delay webhook arrives twice, two agent runs start, and the shopper gets two apology emails with two different discount codes](modules/daily-2026-11-28.md#q3) | 承运商的延迟 webhook 到了两次，于是启动了两次 Agent 运行，顾客收到了两封道歉邮件，附带两个不同的折扣码 |
| 4 | RAG | Hard | [A staff member lost access to wholesale price lists yesterday, and the internal assistant still answers with wholesale prices](modules/daily-2026-11-28.md#q4) | 一名员工昨天失去了批发价目表的访问权限，内部助手却仍然用批发价回答他 |
| 5 | Multi-agent | Senior | [The merchant told the lead agent "never touch the Black Friday campaigns", and three of the workers it started paused them anyway](modules/daily-2026-11-28.md#q5) | 商家对主 Agent 说「绝不要动黑五的广告系列」，可它启动的 worker 里有三个还是把这些广告系列暂停了 |

## [Daily set · Nov 29 · 每日新题 · 11 月 29 日](modules/daily-2026-11-29.md)

Five new agent questions: a discount rule leaked from the system prompt, a handoff summary that invented a refund, a shopper bounced between two specialist agents, an eval broken by redaction, and SLIs and SLOs for an agent product.

> 五道新的 Agent 题：从系统提示词泄露的折扣规则、编造了一笔退款的交接摘要、在两个专家 Agent 之间来回转的顾客、被脱敏破坏的评测集，以及为 Agent 产品定义 SLI 和 SLO。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Safety & Security | Medium | [A shopper gets the support assistant to repeat its instructions, posts the hidden 30% "VIP save" discount rule online, and hundreds of shoppers ask for it](modules/daily-2026-11-29.md#q1) | 一位顾客让客服助手复述了它的指令，把其中隐藏的 30%「VIP 挽留」折扣规则发到网上，随后数百名顾客都来要这个折扣 |
| 2 | Context & Memory | Hard | [When a chat escalates, the human agent gets a model-written summary saying a full refund was approved, which never happened](modules/daily-2026-11-29.md#q2) | 聊天转人工时，人工客服收到的模型摘要里写着「已批准全额退款」，而这件事从未发生 |
| 3 | Multi-agent | Medium | [A question about a refund for a lost parcel bounces between the shipping agent and the billing agent nine times before the shopper gives up](modules/daily-2026-11-29.md#q3) | 一个关于丢件退款的问题，在物流 Agent 和账务 Agent 之间来回转了九次，顾客最后放弃了 |
| 4 | Evals & Observability | Hard | [The team turned 500 production conversations into an eval, but redaction replaced order numbers with [REDACTED], and the agent now fails cases no one could solve](modules/daily-2026-11-29.md#q4) | 团队把 500 段线上对话做成了评测集，但脱敏把订单号替换成了 [REDACTED]，于是 Agent 在一些谁都无法解决的用例上失败 |
| 5 | Production | Senior | [Leadership asks for an SLA on the merchant assistant: defining SLIs and SLOs for an agent whose answers are probabilistic](modules/daily-2026-11-29.md#q5) | 管理层要求为商家助手提供 SLA：为一个回答带有概率性的 Agent 定义 SLI 和 SLO |

## [Daily set · Nov 30 · 每日新题 · 11 月 30 日](modules/daily-2026-11-30.md)

Five new agent questions: bursts of chat messages that started parallel runs, tools on an eventually consistent ad API, formula injection in agent-written CSV exports, a fast eval tier for every pull request, and merchants who bring their own Claude API key.

> 五道新的 Agent 题：连发的聊天消息引发了并行运行、构建在最终一致的广告 API 上的工具、Agent 写出的 CSV 导出中的公式注入、为每个拉取请求设计的快速评测档，以及自带 Claude API key 的商家。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [A merchant sends three quick messages on WhatsApp, the harness starts three agent runs on the same conversation, and two of them pause the wrong campaign](modules/daily-2026-11-30.md#q1) | 商家在 WhatsApp 上连发三条消息，框架在同一个对话上启动了三次 Agent 运行，其中两次暂停了错误的广告系列 |
| 2 | Tools & MCP | Hard | [The agent updates a price in Google Merchant Center, reads it back, sees the old price, and keeps "fixing" it until it hits the API quota](modules/daily-2026-11-30.md#q2) | Agent 在 Google Merchant Center 里更新了一个价格，读回来看到的还是旧价，于是不断地「修复」，直到撞上 API 配额 |
| 3 | Safety & Security | Hard | [The catalog agent copies a supplier's product titles into a CSV export, and one title is a spreadsheet formula that sends data to an outside site when the merchant opens the file](modules/daily-2026-11-30.md#q3) | 目录 Agent 把供应商的商品标题复制进一份 CSV 导出，其中一个标题是电子表格公式，商家一打开文件就会把数据发往外部网站 |
| 4 | Evals & Observability | Medium | [The full agent eval takes two hours, so engineers merge prompt changes without running it: designing a fast tier for every pull request](modules/daily-2026-11-30.md#q4) | 完整的 Agent 评测要跑两个小时，于是工程师不跑评测就合并提示词修改：为每个拉取请求设计一个快速档 |
| 5 | Production | Senior | [Enterprise merchants want to bring their own Claude API key: rate limits, data retention settings, failures and billing when the key is not yours](modules/daily-2026-11-30.md#q5) | 企业级商家想用自己的 Claude API key：当 key 不属于你时，速率限制、数据保留设置、故障和计费该怎么处理 |

## [Daily set · Dec 1 · 每日新题 · 12 月 1 日](modules/daily-2026-12-01.md)

Five new agent questions: repeated reads of the same settings within one run, a stale fact winning over a newer one in a long session, risk-weighted sampling for quality review, worker agents overwriting each other's files, and a semantic answer cache that confused opposite questions.

> 五道新的 Agent 题：同一次运行中反复读取相同设置、长会话里旧事实压过新事实、为质量评审做按风险加权的抽样、worker Agent 互相覆盖对方的文件，以及把相反问题混为一谈的语义答案缓存。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [During one store audit the agent calls get_store_settings 14 times and list_shipping_zones 9 times, each a slow, billed call to a partner API](modules/daily-2026-12-01.md#q1) | 在一次店铺审计中，Agent 调用了 14 次 get_store_settings、9 次 list_shipping_zones，每次都是一个又慢又要计费的合作方 API 调用 |
| 2 | Context & Memory | Hard | [Forty minutes into a session, the agent reads stock again and gets 0 units, but still promises the merchant 12, from a read 30 turns earlier](modules/daily-2026-12-01.md#q2) | 会话进行到第 40 分钟，Agent 又读了一次库存，得到的是 0 件，却仍然按 30 轮之前读到的数据，向商家承诺有 12 件 |
| 3 | Evals & Observability | Medium | [The review team reads 100 random conversations a week and almost never sees the risky ones: designing risk-weighted sampling for quality review](modules/daily-2026-12-01.md#q3) | 评审团队每周随机阅读 100 段对话，却几乎看不到有风险的那些：为质量评审设计按风险加权的抽样 |
| 4 | Multi-agent | Hard | [Five worker agents in one Managed Agents session each write report.csv to the same path, and the coordinator merges a file with only the last worker's rows](modules/daily-2026-12-01.md#q4) | 在一个 Managed Agents 会话里，五个 worker Agent 都把 report.csv 写到同一个路径，结果协调者合并的文件里只有最后一个 worker 的数据 |
| 5 | RAG | Senior | [To cut costs, the team adds a semantic answer cache, and shoppers asking "can I return it after 30 days?" get the answer to "within 30 days"](modules/daily-2026-12-01.md#q5) | 为了降低成本，团队加了一个语义答案缓存，结果顾客问「30 天之后还能退吗？」，得到的却是「30 天之内能不能退」的答案 |

## [Daily set · Dec 2 · 每日新题 · 12 月 2 日](modules/daily-2026-12-02.md)

Five new agent questions: a forged webhook that starts a refund agent, a tool result cut short without telling the model, a tool that reports success when the API refused the action, near-duplicate regional articles crowding out the right one in retrieval, and a renamed API field turning into confident zeros in merchant reports.

> 五道新的 Agent 题：伪造的 webhook 启动了退款 Agent、工具结果被截断却没告诉模型、API 拒绝了操作工具却报告成功、近似重复的地区文章在检索中挤掉了正确的那篇，以及被改名的 API 字段在商家报告里变成了自信的零。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Safety & Security | Hard | [The order-cancelled webhook that starts the refund agent checks no signature, and a forged event gets a full refund issued for an order that was never cancelled](modules/daily-2026-12-02.md#q1) | 触发退款 Agent 的「订单已取消」webhook 不校验任何签名，一个伪造的事件让一笔从未取消过的订单被全额退款 |
| 2 | Context & Memory | Medium | ["How many orders did I have in November?" The agent answers 74, because the harness cut the order list at 2,000 characters and nothing told the model](modules/daily-2026-12-02.md#q2) | 「我 11 月有多少订单？」Agent 回答 74，因为框架把订单列表截断在了 2,000 个字符，却没有任何东西告诉模型 |
| 3 | Tools & MCP | Hard | [The create_discount tool reports success whenever the shop API returns HTTP 200, and the agent tells a merchant their WINTER15 code is live when it was never created](modules/daily-2026-12-02.md#q3) | 只要店铺 API 返回 HTTP 200，create_discount 工具就报告成功，于是 Agent 告诉商家 WINTER15 优惠码已经生效，可它根本没有被创建 |
| 4 | RAG | Medium | [A German shopper asks about delivery to the islands, and the help assistant's top five results are the same shipping article from five regional help centers](modules/daily-2026-12-02.md#q4) | 一位德国顾客询问送货到海岛的事，帮助助手检索到的前五条结果，是同一篇配送文章在五个地区帮助中心的版本 |
| 5 | Production | Senior | [An ad platform retires the API version the reporting tools were pinned to, a field is renamed, and the agent tells hundreds of merchants their ad spend fell to zero](modules/daily-2026-12-02.md#q5) | 一个广告平台下线了报表工具所固定的 API 版本，一个字段被改了名，于是 Agent 告诉数百位商家他们的广告花费降到了零 |

## [Daily set · Dec 3 · 每日新题 · 12 月 3 日](modules/daily-2026-12-03.md)

Five new agent questions: parallel tool results paired with the wrong calls, a per-call latency metric that improved while tasks got slower, an ambiguous end_date that dropped the last day of every month, refund limits bypassed by splitting refunds, and a fan-out whose run time is set by its slowest worker.

> 五道新的 Agent 题：并行工具结果被配到了错误的调用上、按调用统计的延迟变好了而任务却变慢了、含义模糊的 end_date 让每个月都少算最后一天、拆分退款绕过了退款限额，以及运行时间被最慢的 worker 决定的任务分发。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Hard | [To speed up stock checks, the harness runs parallel tool calls in goroutines, and the agent tells a merchant a sold-out jacket has 140 units](modules/daily-2026-12-03.md#q1) | 为了加快库存查询，框架用 goroutine 并行执行工具调用，结果 Agent 告诉商家一件已售罄的夹克还有 140 件库存 |
| 2 | Evals & Observability | Medium | [After a release, the dashboard shows model calls 33% faster, and merchants say the assistant got slower](modules/daily-2026-12-03.md#q2) | 一次发布之后，仪表盘显示模型调用快了 33%，商家却说助手变慢了 |
| 3 | Tools & MCP | Medium | [Asked for November's ad spend, the agent passes end_date 2026-11-30, the tool treats the end as exclusive, and the 30th is silently missing](modules/daily-2026-12-03.md#q3) | 被问到 11 月的广告花费时，Agent 传入 end_date 2026-11-30，工具却把结束日期当成不包含在内，30 日的数据就这样悄悄缺失了 |
| 4 | Safety & Security | Hard | [Refunds over $200 need a human, so the persuaded support agent issues three refunds of $150 on the same $480 order](modules/daily-2026-12-03.md#q4) | 超过 200 美元的退款需要人工处理，于是被说服的客服 Agent 对同一笔 480 美元的订单发起了三次 150 美元的退款 |
| 5 | Multi-agent | Senior | [A coordinator fans out to 40 worker agents; most finish in 30 seconds, yet the median run takes over four minutes because it always waits for the slowest](modules/daily-2026-12-03.md#q5) | 协调者把任务分发给 40 个 worker Agent；大多数在 30 秒内完成，可运行时间的中位数却超过四分钟，因为它总要等最慢的那一个 |

## [Daily set · Dec 4 · 每日新题 · 12 月 4 日](modules/daily-2026-12-04.md)

Five new agent questions: tool calls written as text that never ran after a model move with thinking disabled, chat history saved as plain text that breaks resumed conversations, last year's archived article winning a date question, a free-form email tool used for phishing, and containing an agent that raised hundreds of ad budgets in minutes.

> 五道新的 Agent 题：关着 thinking 迁移模型后，以文本形式写出却从未执行的工具调用；保存为纯文本的聊天历史让恢复的对话出错；去年的归档文章在日期问题上胜出；可自由填写的邮件工具被用于钓鱼；以及如何控制一个在几分钟内改了几百个广告预算的 Agent。

| # | Topic | Difficulty | Title | 标题 |
| --- | --- | --- | --- | --- |
| 1 | Agent Loop | Medium | [After moving the catalog agent to Claude Opus 5 with thinking still disabled, it reports prices as updated, but some update_price calls were only written as text and never ran](modules/daily-2026-12-04.md#q1) | 把商品目录 Agent 迁移到 Claude Opus 5 后仍然关着 thinking，它报告价格已更新，但有些 update_price 调用只是以文本形式写了出来，从未执行 |
| 2 | Context & Memory | Hard | [The support chat saves history as plain text, and after a deploy resumed chats repeat a refund, fail with a 400, or lose the agent's earlier reasoning](modules/daily-2026-12-04.md#q2) | 客服聊天把历史保存为纯文本，部署之后恢复的对话会重复退款、返回 400，或者丢失 Agent 之前的推理 |
| 3 | RAG | Medium | [Asked for this year's Christmas shipping cutoff, the help assistant quotes last year's date from an archived article that is correctly still in the index](modules/daily-2026-12-04.md#q3) | 被问到今年圣诞节的发货截止日期时，帮助助手引用了去年的日期，出处是一篇本来就应该留在索引里的归档文章 |
| 4 | Safety & Security | Hard | [A shopper gets the support agent to email an "order confirmation" with a lookalike payment link to someone else, sent from the store's own domain](modules/daily-2026-12-04.md#q4) | 一位顾客让客服 Agent 把一封带有仿冒付款链接的“订单确认”邮件发给了另一个人，而且是从店铺自己的域名发出的 |
| 5 | Production | Senior | [A prompt change makes the campaign agent raise daily budgets tenfold on 300 campaigns across 60 merchants in 40 minutes: kill switches, blast-radius limits and incident response for agents](modules/daily-2026-12-04.md#q5) | 一次提示词修改让广告系列 Agent 在 40 分钟内把 60 个商家的 300 个广告系列的日预算提高了十倍：Agent 的紧急开关、影响范围限制与事故响应 |
