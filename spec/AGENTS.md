# Specification Layer

## OVERVIEW
定义代码迁移的数据模型和 Schema。

## STRUCTURE
```
spec/
├── AGENTS.md       # 本文件
├── SKILL.md        # Schema 验证技能
└── schemas/        # Schema 定义
    ├── migration.schema.json
    ├── skill.schema.json
    ├── skill-schema.yaml
    ├── knowledge.schema.json
    ├── memory.schema.json
    └── artifact.schema.json
```

## SCHEMAS

| Schema | 用途 |
|--------|------|
| `migration.schema.json` | 迁移任务结构 |
| `skill.schema.json` / `skill-schema.yaml` | 技能定义（JSON/YAML） |
| `knowledge.schema.json` | 知识单元结构 |
| `memory.schema.json` | 记忆文件格式 |
| `artifact.schema.json` | 产出物格式 |

## USAGE

Schema 用于可选验证，确保文件格式一致性：
- LLM 可直接读取 Markdown 文件，无需强制验证
- 如需程序化验证，使用对应 JSON Schema

详见: `spec/SKILL.md`
