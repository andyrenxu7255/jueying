# Jueying Code Wiki

## 项目概述

### 项目名称与定位

**Jueying（决胜）** 是一个面向企业级应用的 **Agent（智能体）框架**。

> "agent harness for enterprise" - 企业级智能体运行框架

### 基础信息

| 属性 | 值 |
|------|-----|
| 项目名称 | jueying |
| 类型 | Node.js/TypeScript 项目（基于 .gitignore 配置推断） |
| 许可证 | MIT License |
| 作者 | Andy Ren |
| 联系方式 | renxu7255@gmail.com |
| 创建时间 | 2026-05-03 |

### 当前仓库状态

⚠️ **注意**：当前仓库处于初始状态，仅包含项目配置和文档框架，尚未包含实际源代码。

```
当前文件结构：
/workspace/
├── .gitignore          # Git忽略配置
├── LICENSE             # MIT许可证
└── README.md           # 项目说明
```

---

## 项目架构

### 设计目标（基于项目定位推断）

根据 "企业级Agent框架" 的定位，预计将实现以下核心能力：

1. **Agent 生命周期管理**
   - Agent 的创建、启动、停止、销毁
   - 状态管理与健康检查
   
2. **任务编排与执行**
   - 多步骤任务的流程编排
   - 任务调度与并发控制
   
3. **工具与插件系统**
   - 扩展性强的工具注册机制
   - 插件化的功能模块
   
4. **企业级特性**
   - 安全性（认证、授权、审计）
   - 可观测性（日志、监控、追踪）
   - 高可用与容错

### 预期模块结构

```
jueying/
├── src/
│   ├── core/                    # 核心模块
│   │   ├── agent/               # Agent 核心类
│   │   ├── executor/             # 任务执行器
│   │   └── scheduler/            # 任务调度器
│   ├── plugins/                 # 插件系统
│   │   ├── registry/            # 插件注册表
│   │   └── loader/              # 插件加载器
│   ├── runtime/                 # 运行时环境
│   │   ├── context/             # 执行上下文
│   │   └── memory/              # 记忆管理
│   ├── enterprise/              # 企业级特性
│   │   ├── auth/                # 认证授权
│   │   ├── audit/               # 审计日志
│   │   └── monitor/             # 监控指标
│   └── utils/                   # 工具函数
├── test/                        # 测试目录
├── package.json                 # 项目配置
└── tsconfig.json               # TypeScript配置
```

> ⚠️ **注意**：上述结构为基于项目定位的推测，实际结构待项目开发后确定。

---

## 依赖关系

### 预期核心依赖

基于企业级Agent框架的需求，预计将使用以下类型的依赖：

#### 运行时依赖

```json
{
  "dependencies": {
    // Agent 框架核心
    "langchain": "^0.1.0",           // LLM 应用开发框架
    "langgraph": "^0.0.20",           // 图结构 Agent 框架
    
    // 运行时环境
    "zod": "^3.22.0",                // 数据验证
    "zod-to-json-schema": "^3.22.0",  // JSON Schema 生成
    
    // 并发与异步
    "p-limit": "^3.1.0",             // 并发限制
    "async-mutex": "^0.4.0",          // 异步互斥锁
    
    // 企业级特性
    "ioredis": "^5.3.0",              // Redis 客户端（缓存/消息队列）
    "pg": "^8.11.0",                  // PostgreSQL 客户端（持久化）
    "@sentry/node": "^7.100.0",       // 错误监控
    "winston": "^3.11.0",             // 日志系统
    "prom-client": "^15.1.0",         // Prometheus 指标
  }
}
```

#### 开发依赖

```json
{
  "devDependencies": {
    "typescript": "^5.3.0",
    "vitest": "^1.2.0",
    "eslint": "^8.56.0",
    "prettier": "^3.2.0",
    "tsup": "^8.0.0"
  }
}
```

> ⚠️ **注意**：上述依赖为基于项目定位的推测，实际依赖待 `package.json` 确认。

---

## 项目运行

### 前置要求

- **运行时**：Node.js 18.x 或更高版本
- **包管理器**：npm、yarn 或 pnpm（推荐 pnpm）

### 运行步骤

由于当前项目尚未包含可执行代码，以下为项目开发完成后的预期运行方式：

#### 1. 安装依赖

```bash
# 使用 npm
npm install

# 使用 yarn
yarn install

# 使用 pnpm（推荐）
pnpm install
```

#### 2. 开发模式

```bash
npm run dev
# 或
yarn dev
# 或
pnpm dev
```

#### 3. 构建项目

```bash
npm run build
# 或
yarn build
# 或
pnpm build
```

#### 4. 运行测试

```bash
npm test
# 或
yarn test
# 或
pnpm test
```

#### 5. 代码检查

```bash
# Lint 检查
npm run lint

# 类型检查
npm run typecheck

# 格式化
npm run format
```

### 环境变量配置

项目可能需要以下环境变量（具体以实际开发为准）：

```bash
# LLM 配置
LLM_PROVIDER=openai  # 或 anthropic, local 等
LLM_API_KEY=your-api-key
LLM_MODEL=gpt-4

# 数据库配置
DATABASE_URL=postgresql://user:password@localhost:5432/jueying

# Redis 配置
REDIS_URL=redis://localhost:6379

# 监控配置
SENTRY_DSN=your-sentry-dsn

# 应用配置
LOG_LEVEL=info
NODE_ENV=development
```

---

## 关键概念说明

### Agent（智能体）

**定义**：能够感知环境、做出决策并执行动作的自主实体。

**核心特性**：
- **自主性**：能够独立完成目标任务
- **交互性**：能够与外部环境/用户交互
- **适应性**：能够根据反馈调整行为
- **可扩展性**：能够通过工具/插件扩展能力

### Tool（工具）

**定义**：Agent 能够调用以完成特定任务的外部功能模块。

**常见工具类型**：
- 搜索工具（Web Search、Knowledge Base）
- 计算工具（计算器、代码执行）
- API 工具（HTTP 请求、数据查询）
- 文件工具（读写文件、文档处理）

### Task（任务）

**定义**：Agent 需要完成的特定目标或工作单元。

**任务类型**：
- **单步任务**：单一动作即可完成
- **多步任务**：需要多个工具按序/并行执行
- **条件任务**：根据条件分支执行不同路径

### Memory（记忆）

**定义**：Agent 在执行过程中存储和检索信息的能力。

**记忆类型**：
- **短期记忆**：当前会话内的上下文
- **长期记忆**：跨会话积累的知识和经验
- **工作记忆**：当前任务相关的临时信息

---

## 开发指南

### 项目结构规范

```
src/
├── 模块名/
│   ├── index.ts              # 模块导出入口
│   ├── 模块名.ts             # 主要实现
│   ├── types.ts              # 类型定义
│   ├── utils.ts              # 工具函数
│   └── errors.ts             # 自定义错误
└── ...
```

### 代码风格

- **语言**：TypeScript（严格模式）
- **缩进**：2 空格
- **引号**：单引号（字符串）
- **分号**：使用
- **命名**：
  - 类名：`PascalCase`
  - 函数/变量：`camelCase`
  - 常量：`SCREAMING_SNAKE_CASE`
  - 类型/接口：`PascalCase`

### 提交规范

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type 类型**：
- `feat`: 新功能
- `fix`: 错误修复
- `docs`: 文档变更
- `style`: 代码格式（不影响功能）
- `refactor`: 重构
- `test`: 测试相关
- `chore`: 构建/工具变更

---

## 维护指南

### 版本管理

遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/) 规范：

- **MAJOR**：不兼容的 API 变更
- **MINOR**：向后兼容的功能新增
- **PATCH**：向后兼容的错误修复

### 发布流程

1. 更新 `CHANGELOG.md`
2. 更新版本号（`package.json`）
3. 创建 Git Tag
4. 构建发布包
5. 发布到 npm

---

## 文档更新记录

| 日期 | 版本 | 更新内容 | 作者 |
|------|------|----------|------|
| 2026-05-05 | 0.1.0 | 初始文档框架 | - |

---

## 附录

### 相关资源

- [LangChain 官方文档](https://docs.langchain.com/)
- [LangGraph 官方文档](https://langchain-ai.github.io/langgraph/)
- [TypeScript 官方文档](https://www.typescriptlang.org/docs/)
- [Node.js 官方文档](https://nodejs.org/docs/)

### 术语表

| 术语 | 英文 | 说明 |
|------|------|------|
| 智能体 | Agent | 能够自主完成任务的 AI 系统 |
| 工具 | Tool | Agent 调用以执行任务的函数 |
| 任务 | Task | Agent 需要完成的工作单元 |
| 记忆 | Memory | Agent 存储和检索信息的能力 |
| 编排 | Orchestration | 协调多个 Agent/工具完成复杂任务 |
| 提示词 | Prompt | 与 LLM 交互的输入文本 |
