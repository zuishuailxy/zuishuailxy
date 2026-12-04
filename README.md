# 魔力羊 · AI Agent / AI 全栈

> 4 年联想全球电商前端 + 1 年日本全栈交付｜近一年专注 AI 应用与 Agent 工程
> 目标方向：**AI Agent 开发 / AI 应用全栈**（成都 / 远程）

**个人主页：[li-xiaoyang-portfolio.onrender.com](https://li-xiaoyang-portfolio.onrender.com/)** — 6 个作品的完整设计、可复跑数字与已知边界

---

## 代表作

| 项目 | 一句话 | 技术栈 | 链接 |
|---|---|---|---|
| **Agentic RAG 知识库** | 企业知识库问答：三类索引 + 混合检索 + RRF + Reranker，答案带引用可溯源，206 条评测集，难例 hit@1 0.706→0.941 | Python / FastAPI · LangChain / LangGraph · PostgreSQL + pgvector · Elasticsearch · Neo4j · React 19 + TS | [my-rag](https://github.com/zuishuailxy/my-rag) |
| **tiny-claw 自主编码 Agent 运行时** | 自托管编码 Agent：自研 Agent Loop、6 档上下文淘汰、21 错误码 + 20 条恢复提示、MCP 接入、高危命令飞书审批（fail-closed），266 单测离线全绿 | Python / asyncio · DeepSeek（OpenAI + Anthropic 双协议）· MCP · 飞书开放平台 | [tiny-claw](https://github.com/zuishuailxy/tiny-claw) |
| **学员管理平台（在线 Demo）** | 教育机构学员管理闭环：建档 → 试听 → 结果 → 跟进任务；服务端规则 + DB 约束双重兜底，AI 摘要异步降级 | FastAPI · PostgreSQL · React 18 + TS · Ant Design | [代码](https://github.com/zuishuailxy/student-admin-system) · [在线体验](https://student-admin-demo.onrender.com) |
| **leo-api 全栈 API** | Express + MySQL 全栈 API：22 个迁移、JWT 三层权限、Redis Pub/Sub 跨进程 SSE | Node.js / Express · MySQL · Redis · Docker | [代码](https://github.com/zuishuailxy/KnowledgeBase/tree/master/full-stack/leo-api) |

---

## 我在解决的问题

- **Agent Loop**：模型推理 → 工具选择 → 执行 → 结果回传 → 下一轮决策；轮数/并发上限与安全退出；
- **上下文管理**：按信息价值分级淘汰，保护用户指令与失败记录；System Prompt 固定注入从 1818 降至 1013 token；
- **失败恢复**：工具异常标准化为错误码 + 表驱动恢复提示；同指纹连续失败 3 次触发中断；
- **工具安全**：MCP 工具命名空间隔离；高危命令命中规则后暂停，飞书人工审批，超时 300s 默认拒绝；
- **检索质量**：向量 + 全文双路召回、RRF 融合、Reranker 精排；评测集与离线重放保证可复现。

---

## 技术栈

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-IK-005571?logo=elasticsearch&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

**AI / Agent**：RAG 全链路 · Agent Loop · Tool Calling · MCP · 上下文压缩 · 失败恢复 · 人工审批 · 评测（Golden Dataset / LLM-as-judge / 离线重放）
**后端**：Python / FastAPI / asyncio / SQLAlchemy · Node.js / Express · PostgreSQL / pgvector / Redis / RabbitMQ / Elasticsearch / Neo4j
**前端**：Vue 3 / Vue 2（Pinia、Vuex）· React 19 · TypeScript · Vite / Webpack · SSE 流式渲染 · WCAG 无障碍 · Web Worker
**工程**：Docker Compose · Nginx · Linux · AWS · CI · Langfuse（LLM 调用追踪）

---

## 说明

- 以上均为**个人自建项目**，本地 / 容器部署，真实用户为 0；论文式数字来自可复现的本地评测与压测（单机、Mock 模型服务）；
- 架构与取舍由我主导，实现过程中与 AI 协作；代码、测试、文档均可查；
- 联系：leo_young_1993@foxmail.com　｜　成都（可远程）

---

> 如果这些项目对你有帮助，欢迎 Star；也欢迎交流 Agent Runtime / RAG 工程实践。
