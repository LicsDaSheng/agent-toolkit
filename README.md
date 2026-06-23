<h1 align="center">🧰 Agent Toolkit</h1>

<p align="center">
  <em>日常工作中沉淀的多 Agent 工具集:Skill 与 MCP 配置</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Codex-000000?style=flat-square&logo=openai&logoColor=white" alt="Codex">
  <img src="https://img.shields.io/badge/Hermes-4A90D9?style=flat-square" alt="Hermes">
</p>

---

## 📦 这是什么

收集、整理我在日常工作中实际使用的 **Agent 能力扩展**,按不同的 Agent 宿主(harness)分类管理:

- **Skill** — 可复用的技能 / 工作流 / 提示词模块
- **MCP** — Model Context Protocol 服务配置与封装

## 🗂️ 目录结构

```text
agent-toolkit/
├── claude-code/        # Claude Code 专用
│   ├── skills/         #   技能定义
│   └── mcp/            #   MCP 配置
├── codex/              # OpenAI Codex 专用
│   ├── skills/
│   └── mcp/
├── hermes/             # Hermes 专用
│   ├── skills/
│   └── mcp/
└── shared/             # 跨 Agent 通用
    └── mcp/            #   可复用的 MCP 服务配置
```

## 🚀 使用方式

1. 进入对应 Agent 的目录(如 `claude-code/`)
2. 复制需要的 skill 或 mcp 配置到你本地的 Agent 配置目录
3. MCP 配置请基于 `*.example.json` 模板,填入自己的密钥后使用

## 🔐 安全约定(重要)

> 本仓库为 **公开仓库**,严禁提交任何真实密钥。

- ✅ 只提交 **`*.example.json`** 模板,密钥位置用占位符(如 `<YOUR_API_KEY>`)
- ✅ 真实配置文件命名为 `*.local.json`,已被 `.gitignore` 忽略
- ❌ 永远不要把 API key、token、密码写进会被追踪的文件
- 🔁 一旦不慎泄露,立即在对应平台 **吊销并轮换** 该密钥

## 📄 License

MIT
