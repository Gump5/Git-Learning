# Claude Code 能力边界与工作逻辑

> 日期：2025-06-25
> 来源：与 Claude Code 的会话整理
> 标签：#ClaudeCode #MCP #AI工具 #工作流

---

## 一、Claude Code 可接入的软件/服务生态

### 核心接入机制：MCP（Model Context Protocol）

通过 MCP 协议连接外部工具和服务，支持四种传输方式：

| 传输类型 | 说明 | 适用场景 |
|---------|------|---------|
| **stdio** | 本地子进程（stdin/stdout） | 本地数据库、自定义脚本、文件系统 |
| **HTTP** | REST API（推荐） | 云服务、远程 API、OAuth 认证 |
| **SSE** | Server-Sent Events（已弃用） | 旧版远程服务 |
| **WebSocket** | 持久双向连接 | 实时数据推送 |

### 可接入的服务分类

#### 1️⃣ 官方 & 主流 SaaS

| 服务 | 用途 | 认证方式 |
|------|------|---------|
| **GitHub** | PR 管理、Issues、CI/CD、代码审查 | HTTP + PAT Token |
| **Sentry** | 生产环境错误监控、堆栈追踪 | HTTP（OAuth） |
| **PostgreSQL / 数据库** | 自然语言查询、Schema 分析 | stdio（npx） |
| **Slack** | 消息发送、频道管理 | HTTP（OAuth） |
| **Notion** | 文档读写、知识库管理 | HTTP |
| **Stripe** | 支付操作 | HTTP |
| **JIRA / Linear** | 项目任务管理 | HTTP / OAuth |
| **Figma** | 设计稿信息提取 | HTTP |
| **Asana** | 任务管理 | SSE/HTTP |
| **Airtable** | 电子表格数据库 | stdio |

#### 2️⃣ 搜索与信息获取

| 服务 | 用途 |
|------|------|
| **Brave Search** | 网络搜索（当前会话已内置可用） |
| **WebFetch** | 抓取网页内容转为 Markdown（当前会话已内置可用） |
| **PubMed** | 生命科学文献检索 |
| **Consensus** | 学术论文搜索 |
| **Wiley Scholar Gateway** | 学术资源 |

#### 3️⃣ 开发者工具

| 工具 | 用途 |
|------|------|
| **Playwright** | 浏览器自动化（UI 测试、截图、爬取） |
| **Maestro** | 移动端/Web UI 自动化测试 |
| **Filesystem MCP** | 本地文件系统读写 |
| **AI Architect（Bito）** | 架构分析、依赖图 |
| **CodraGraph** | 代码知识图谱、跨文件关系分析 |
| **MetaEngine MCP** | 多语言代码生成（TS/Python/Go/Java 等 11 种语言） |
| **Context7 MCP** | 实时库文档查询 |
| **Glasswing MCP** | Obsidian 知识库接入 |
| **Code Graph MCP** | 代码关系图谱分析 |
| **Sequential Thinking MCP** | 多步推理分解 |

#### 4️⃣ 生命科学（Anthropic 官方市场）

PubMed / BioRender / Synapse.org / 单细胞 RNA-seq QC / Nextflow 管道

#### 5️⃣ 写作与内容

seedream MCP（豆包 Seedream 文生图）、ChatMCP（从 ChatGPT/Claude/Gemini 等浏览器对话拉取上下文）

### 五种扩展机制对比

| 类型 | 作用 | Token 代价 | 适用场景 |
|------|------|-----------|---------|
| **Skills（技能）** | 教我做特定流程 | 30-50 tokens | 领域专业知识引导 |
| **MCP（协议）** | 连接外部工具和服务 | 不等（可高达 50k+） | 外部集成 |
| **Plugins（插件）** | 打包分享整套能力 | 内容之和 | 团队标准化 |
| **Hooks（钩子）** | 自动触发行为 | 极小 | 工作流自动化 |
| **Commands（命令）** | 快捷提示 | 极小 | 高频操作 |

### 当前会话已直接可用的能力

- ✅ **WebSearch** — 网络搜索
- ✅ **WebFetch** — 页面抓取
- ✅ **Bash** — Shell 命令执行
- ✅ **文件系统操作** — 项目内读写
- ✅ **Glob / Grep / Read / Write / Edit** — 文件搜索与编辑

---

## 二、Claude Code 的工作逻辑

### 现象：为什么总先检查本地文件？

当用户说"搜索一下XXX"或"写一个新需求"时，Claude Code 的第一反应往往是：

1. 搜索当前项目目录下的文件
2. 查看已有的实现/配置
3. 然后才考虑是否要上网查

### 两个层次的原因

#### 第一层：系统提示词（System Prompt）硬性规定

当前会话处于 **Plan Mode**，系统指令包含明确的流水线：

> **Phase 1: Initial Understanding**
> — "在进入计划阶段前，先通过 Explore Agent 全面理解代码库"
> — "除非任务极其简单，否则应先搜索代码库中已有的实现"

这意味着任何涉及"变动"的任务（写新功能、改代码、实现需求），系统都强制先走：

**探索代码库 → 设计方案 → 用户审批 → 再动手**

#### 第二层：训练数据的默认假设

Claude Code 在训练时接触的大量场景是：**用户在一个代码项目里工作，问的问题通常和这个项目有关**。所以默认行为是：

- "搜索" → 默认理解为**项目内搜索**
- "写需求" → 默认理解为**基于项目上下文的代码变更**

### 这个假设在什么场景下过度了？

| 场景 | Claude Code 默认行为 | 用户的真实意图 |
|------|---------------------|--------------|
| "搜索一下XXX"（知识性问题） | 搜索项目文件 | 上网搜索 |
| 个人知识库项目（xmind + markdown） | 按代码项目处理 | 知识管理/学习 |
| 跨学科知识性问题 | 先看本地配置 | 直接给答案 |

### 更高效的协作方式

用户明确关键词可跳过本地探索，直接执行目标操作：

| 指令 | 效果 |
|------|------|
| **"上网搜XXX"** | 直接走 WebSearch，不探索本地 |
| **"用 WebSearch 查XXX"** | 同上 |
| **"直接回答，不用探索"** | 跳过 Plan Mode 的探索阶段 |
| **"搜索项目里XXX"** | 明确走本地搜索 |

### 记忆文件中的相关设置

在 `C:\Users\30431\.claude\projects\e-------\memory\` 中有用户画像和教学偏好记录，Claude Code 每次会话加载时会读取这些记忆，用于个性化响应。

---

## 三、可参考的外部资源

- [Claude Code MCP 官方文档](https://code.claude.com/docs/zh-CN/mcp)
- [Top 12 MCP Servers for Claude Code (2026)](https://bito.ai/ai-tools/claude-code-mcp-servers/)
- [Awesome Claude Code 资源合集](https://github.com/jqueryscript/awesome-claude-code)
- [Claude Code Skills vs MCP vs Plugins 完整指南](https://www.morphllm.com/claude-code-skills-mcp-plugins)
- [Anthropic Life Sciences MCP Marketplace](https://github.com/anthropics/life-sciences)
