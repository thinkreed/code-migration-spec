# Execution Skill

## OVERVIEW
执行代码转换，生成目标平台代码。

## STRUCTURE
```
execution/
├── AGENTS.md    # 本文件
├── SKILL.md     # 执行步骤
└── GUIDE.md     # 快速指引
```

## QUICK INDEX
| 步骤 | 内容 | 文件 |
|------|------|------|
| 1 | 文件分析 | `SKILL.md` |
| 2 | 代码生成 | `SKILL.md` |
| 3 | 模块检查 | `SKILL.md` |

## INPUT/OUTPUT
- **输入**: 架构设计 + 任务清单 + 知识库
- **输出**: 迁移后代码 + 代码摘要

## NOTES
- 使用摘要优先生成策略处理大文件
- 保持逻辑一致性
