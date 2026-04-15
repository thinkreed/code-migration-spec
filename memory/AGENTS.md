# Memory System

## OVERVIEW
通用记忆系统，LLM/框架无关。支持跨会话持久化上下文。

## ARCHITECTURE

```
┌───────────────────────────────────────────────────────┐
│ 第一层：MEMORY.md（始终在上下文中）                    │
│ - 角色：索引文件，单行指针                             │
│ - 限制：200 行 / 25KB                                 │
│ - 格式：- [标题](文件.md) — 一行钩子描述               │
└───────────────────────────────────────────────────────┘
                    ↓ 按需加载
┌───────────────────────────────────────────────────────┐
│ 第二层：主题文件 *.md（按需加载）                      │
│ - 角色：按主题组织的详细记忆                          │
│ - 格式：YAML frontmatter + Markdown 内容              │
│ - 分类：user / feedback / project / reference         │
└───────────────────────────────────────────────────────┘
                    ↓ 仅搜索不读取
┌───────────────────────────────────────────────────────┐
│ 第三层：会话记录（仅 grep 搜索）                       │
│ - 角色：原始对话历史                                  │
│ - 访问：从不完全读取，仅搜索特定术语                   │
└───────────────────────────────────────────────────────┘
```

## MEMORY TYPES

| 类型 | 用途 | 目录 | 示例 |
|------|------|------|------|
| **user** | 用户角色、偏好、知识 | `memory/user/` | 用户偏好函数式编程 |
| **feedback** | 应做/不做的工作指导 | `memory/feedback/` | 避免过度注释 |
| **project** | 项目上下文、目标、约束 | `memory/project/` | 使用 monorepo 结构 |
| **reference** | 外部系统和资源指针 | `memory/reference/` | API 文档位于某网址 |

## OPERATIONS

| 操作 | 说明 | 触发时机 |
|------|------|----------|
| **save** | 保存新记忆 | 会话结束 / 用户请求 |
| **recall** | 检索相关记忆 | 每次对话开始 |
| **consolidate** | 整合优化记忆 | ≥24h + ≥5会话 |

## STRUCTURE

```
memory/
├── AGENTS.md        # 本文件，系统入口
├── SKILL.md         # 记忆技能定义
├── GUIDE.md         # 记忆使用引导
│
├── memory/          # 存储目录
│   ├── MEMORY.md    # 第一层：索引文件
│   ├── user/        # user 类型记忆
│   ├── feedback/    # feedback 类型记忆
│   ├── project/     # project 类型记忆
│   ├── reference/   # reference 类型记忆
│   └── sessions/    # 会话记录（第三层）
│
└── templates/       # 记忆模板
    ├── user_template.md
    ├── feedback_template.md
    ├── project_template.md
    └── reference_template.md
```

## WHERE TO LOOK

| 任务 | 文件 |
|------|------|
| 执行步骤 | `SKILL.md` |
| 渐进指引 | `GUIDE.md` |
| 记忆索引 | `memory/MEMORY.md` |
| 模板文件 | `templates/` |

## USAGE

1. **保存记忆**：遵循 `SKILL.md` 的 save 流程
2. **检索记忆**：遵循 `SKILL.md` 的 recall 流程
3. **整合记忆**：定期执行 consolidate

## NOTES

- MEMORY.md 是索引文件，不是记忆本身
- 不保存可从代码派生的信息
- 相对日期转为绝对日期
- 定期执行 consolidate 保持健康