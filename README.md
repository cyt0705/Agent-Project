# 基于 ReAct 模式的智能 Agent 助手

## 项目简介
基于 LangChain 构建的智能体（Agent）助手，具备自主推理与工具调用能力，实现大模型多步复杂任务规划。

## 技术栈
- Python, LangChain, Agent, Streamlit
- 核心机制：ReAct 闭环（思考-调用工具-解析结果）

## 核心功能
1. 构建 ReAct 模式 Agent，配置 Tools 实现工具调用。
2. 实现 Agent 思考过程的流式输出。
3. 编写 middleware 中间件处理异常，应用 JsonOutputParser 解析结构化数据。
4. 结合 RAG 知识库，针对扫地机器人等业务场景提供智能问答与故障排查。