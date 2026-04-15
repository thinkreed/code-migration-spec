# Specification Layer

## OVERVIEW
规范定义层，定义代码迁移的数据模型、Schema 和规范说明。

## STRUCTURE

```
spec/
├── AGENTS.md       # 本文件，规范层入口
├── SKILL.md        # 规范定义技能
└── schemas/        # JSON Schema 定义
    ├── migration.schema.json    # 迁移任务 schema
    ├── skill.schema.json        # 技能定义 schema
    ├── knowledge.schema.json    # 知识单元 schema
    ├── memory.schema.json       # 记忆文件 schema
    └── artifact.schema.json     # 产物 schema
```

## SCHEMA DEFINITIONS

| Schema | 用途 | 核心字段 |
|--------|------|----------|
| `migration.schema.json` | 定义迁移任务结构 | source, target, stages, status |
| `skill.schema.json` | 定义技能元数据 | name, description, inputs, outputs, steps |
| `knowledge.schema.json` | 定义知识单元结构 | mapping, examples, notes |
| `memory.schema.json` | 定义记忆文件格式 | name, description, type, content |
| `artifact.schema.json` | 定义产出物格式 | type, format, content, metadata |

## WHERE TO LOOK

| 任务 | 文件 |
|------|------|
| 验证迁移任务格式 | `schemas/migration.schema.json` |
| 验证技能定义格式 | `schemas/skill.schema.json` |
| 验证知识库格式 | `schemas/knowledge.schema.json` |
| 验证记忆文件格式 | `schemas/memory.schema.json` |

## USAGE

JSON Schema 用于可选验证，确保文件格式一致性：
- LLM 可直接读取 Markdown 文件，无需强制验证
- 如需程序化验证，使用对应 JSON Schema

## NOTES

- Schema 定义遵循 JSON Schema Draft-07
- 所有 schema 文件可独立使用或组合验证
- Markdown 规范优先，Schema 为辅助验证工具