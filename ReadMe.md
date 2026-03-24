# 基于 CMP + Koog 的 Kotlin 全栈版 OpenClaw

每节课不展示搭建模块的过程，不展示添加依赖的过程，只展示已经搭建好的模块 + 已经添加好的依赖。

## Ktor 的 `hello world`

- 引入 Ktor + Koin 作为基础框架
- 展示 Ktor 的轻量和快速
- 得到一个返回 `hello world` 的接口就可以了

## Koog 的 `hello world`

- Koog + Ktor 构成一个 chat server
- 展示 Koin 的依赖注入
- 流式输出的成本不高，所以也加入流式输出（基于SSE）

## CMP 的聊天界面

- 在课程开始前，把共享的数据模型直接放进`shared`模块
- 课程入场直接展示搭建好的模块（**是否基于AGP9？这里会导致项目结构有差异**），启动 wizard 自带的默认界面
- 快速搭建一个 chat 界面
- 重点在于展示 CMP 的开发手感，不需要和后端调通

## Koog 接入工具

- 不讲解工具的实现细节，直接上来就贴实现好的工具
- 重点在于展示 Kotlin 全栈开发，一个特性是如何非常丝滑地在前后端中推进的
- 前端要能看到正确的流式输出和实时的工具调用

## CMP 的多平台化跑通

- 起物理机/模拟器/Wasm，体验多端一码
- 一个 aha moment：坐在家里，手机发一条消息，过一会就能看到 Agent 工作成果

## Koog 的进阶用法

- 接入 memory
- 接入 heartbeat 
- 接入 SOUL.md + skill（RAG），对标 OpenClaw