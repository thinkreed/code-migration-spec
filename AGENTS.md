# Code Migration Spec

**Generated:** 2026-04-06
**Type:** Specification Project

## OVERVIEW
通用代码迁移规范，LLM/框架无关。任何 Agent 读取此文件即可理解并执行迁移。
同时包含通用记忆系统，支持跨会话持久化上下文。

## ARCHITECTURE

```
┌─────────────────────────────────────────────────────────────┐
│                    Code Migration Spec                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │    spec/    │  │   skills/   │  │      memory/        │ │
│  │  规范定义   │  │   技能库    │  │     记忆系统        │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  knowledge/ │  │  templates/ │  │   (输出产物)        │ │
│  │   知识库    │  │   模板库    │  │                     │ │
│  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## STRUCTURE

```
code-migration-spec/
├── AGENTS.md           # 本文件，项目总入口
├── SKILL.md            # 规范技能定义
├── GUIDE.md            # 渐进式使用引导
│
├── spec/               # 规范定义层
│   ├── AGENTS.md
│   ├── SKILL.md
│   └── schemas/        # JSON Schema（可选验证）
│
├── skills/             # 技能库（7 阶段）
│   ├── AGENTS.md       # 技能索引
│   ├── preparation/    # 准备阶段
│   ├── preprocessing/  # 预处理阶段
│   ├── task-splitting/ # 任务拆解
│   ├── architecture-design/ # 架构设计
│   ├── execution/      # 执行转换
│   ├── verification/   # 验证阶段
│   └── delivery/       # 交付阶段
│
├── knowledge/          # 迁移知识库
│   ├── AGENTS.md
│   ├── platforms/      # 平台知识（Android/iOS/Web...）
│   ├── languages/      # 语言知识（Java/Kotlin/Swift...）
│   └── frameworks/     # 框架知识（React/Vue/Flutter...）
│
├── memory/             # 记忆系统 ★
│   ├── AGENTS.md       # 记忆系统入口
│   ├── SKILL.md        # 记忆技能定义
│   ├── GUIDE.md        # 记忆使用引导
│   ├── memory/         # 存储目录
│   │   ├── MEMORY.md   # 第一层：索引文件
│   │   ├── user/       # user 类型记忆
│   │   ├── feedback/   # feedback 类型记忆
│   │   ├── project/    # project 类型记忆
│   │   ├── reference/  # reference 类型记忆
│   │   └── sessions/   # 会话记录
│   └── templates/      # 记忆模板
│
└── templates/          # 输出模板库
    └── AGENTS.md
```

## FLOW

| 阶段 | 技能 | 输入 | 输出 | 说明 |
|------|------|------|------|------|
| 1. 准备 | preparation | 仓库地址 | 源码+知识库 | 克隆仓库、加载知识、代码阅读 |
| 2. 预处理 | preprocessing | 源码 | 项目总结 | AI 项目总结、人工预审核 |
| 3. 拆解 | task-splitting | 项目总结 | 任务清单 | 架构迁移、逻辑迁移拆分 |
| 4. 设计 | architecture-design | 任务清单 | Agent架构 | 多 Agent 架构、Skills 装载 |
| 5. 执行 | execution | Agent架构 | 迁移代码 | 文件分析、代码生成、模块检查 |
| 6. 验证 | verification | 迁移代码 | 验证报告 | 模块验证、集成检查 |
| 7. 交付 | delivery | 验证报告 | 交付产物 | 人工审核、评审结果 |

## WHERE TO LOOK

| 任务 | 位置 | 说明 |
|------|------|------|
| 规范定义 | `spec/AGENTS.md` | Schema 定义、规范说明 |
| 技能索引 | `skills/AGENTS.md` | 所有技能清单和依赖 |
| 迁移知识 | `knowledge/AGENTS.md` | 平台/语言/框架映射知识 |
| 记忆系统 | `memory/AGENTS.md` | 记忆保存/检索/整合 |
| 输出模板 | `templates/AGENTS.md` | 迁移产物模板 |

## CODE MAP

| 符号 | 类型 | 位置 | 说明 |
|------|------|------|------|
| `MigrationFlow` | 流程 | `SKILL.md` | 迁移流程定义 |
| `PreparationSkill` | 技能 | `skills/preparation/` | 准备阶段技能 |
| `PreprocessingSkill` | 技能 | `skills/preprocessing/` | 预处理阶段技能 |
| `TaskSplittingSkill` | 技能 | `skills/task-splitting/` | 任务拆解技能 |
| `ArchitectureDesignSkill` | 技能 | `skills/architecture-design/` | 架构设计技能 |
| `ExecutionSkill` | 技能 | `skills/execution/` | 执行转换技能 |
| `VerificationSkill` | 技能 | `skills/verification/` | 验证阶段技能 |
| `DeliverySkill` | 技能 | `skills/delivery/` | 交付阶段技能 |
| `MemorySystem` | 系统 | `memory/` | 记忆系统 |
| `SaveMemory` | 操作 | `memory/SKILL.md` | 保存记忆流程 |
| `RecallMemory` | 操作 | `memory/SKILL.md` | 检索记忆流程 |
| `ConsolidateMemory` | 操作 | `memory/SKILL.md` | 整合记忆流程 |

## CONVENTIONS

- **格式**：所有文件使用 Markdown + YAML frontmatter
- **三文件结构**：每个技能模块包含 AGENTS.md + SKILL.md + GUIDE.md
- **LLM 无关**：纯文本规范，任何 LLM 可读可执行
- **框架无关**：不依赖特定 Agent 框架实现
- **记忆分层**：MEMORY.md 索引层 + 主题文件层 + 会话记录层

## ANTI-PATTERNS

- **DON'T**：在 AGENTS.md 中写冗长的执行细节（放在 SKILL.md）
- **DON'T**：在记忆中保存可从代码派生的信息
- **DON'T**：完全读取会话记录（仅 grep 搜索）
- **DON'T**：让 MEMORY.md 超过 200 行 / 25KB

## UNIQUE STYLES

- **自描述规范**：AGENTS.md 包含所有入口信息
- **渐进式引导**：GUIDE.md 提供按步骤执行指引
- **三层记忆**：索引始终可见、主题按需加载、会话仅搜索
- **四类型记忆**：user / feedback / project / reference

## COMMANDS

```bash
# 验证规范
cat AGENTS.md              # 查看项目入口
cat SKILL.md               # 查看技能定义
cat GUIDE.md               # 查看使用引导

# 执行迁移
cat skills/preparation/SKILL.md    # 准备阶段
cat skills/execution/SKILL.md      # 执行阶段

# 操作记忆
cat memory/SKILL.md       # 记忆技能
cat memory/memory/MEMORY.md  # 记忆索引
```

## NOTES

- **核心原则**：LLM/框架无关，纯 Markdown + YAML
- **技能组合**：7 阶段按序执行，可跳过已完成阶段
- **知识扩展**：knowledge/ 可按需补充平台/语言映射
- **记忆共享**：memory/ 支持跨会话、跨项目记忆复用