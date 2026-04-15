# Migration Skill

## OVERVIEW
代码迁移规范的核心技能。

## QUICK START

1. **了解结构**: 阅读 `AGENTS.md` 了解项目架构
2. **执行流程**: 按 `GUIDE.md` 的 7 阶段逐步执行
3. **使用记忆**: 需要时操作 `memory/` 系统
4. **产出交付**: 按模板生成文档

## STAGE REFERENCE

| 阶段 | 技能目录 | 关键产出 |
|------|----------|----------|
| 准备 | `skills/preparation/` | 源码+知识库 |
| 预处理 | `skills/preprocessing/` | 项目总结 |
| 拆解 | `skills/task-splitting/` | 任务清单 |
| 设计 | `skills/architecture-design/` | Agent架构 |
| 执行 | `skills/execution/` | 迁移代码 |
| 验证 | `skills/verification/` | 验证报告 |
| 交付 | `skills/delivery/` | 交付产物 |

## PRINCIPLES

- LLM/框架无关，纯 Markdown + YAML
- 每个阶段独立可执行
- 前一阶段产出是后一阶段输入
- 记忆作为 User Message 注入
