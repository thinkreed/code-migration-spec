# Spec Skill

## OVERVIEW
验证 Schema 格式。

## USAGE

### 验证迁移任务
```
读取 migration.schema.json → 验证任务结构
```

### 验证技能定义
```
读取 skill.schema.json 或 skill-schema.yaml → 验证技能元数据
```

### 验证知识库
```
读取 knowledge.schema.json → 验证知识单元
```

### 验证记忆文件
```
读取 memory.schema.json → 验证记忆格式
```

### 验证产出物
```
读取 artifact.schema.json → 验证产出格式
```

## NOTES

- Schema 遵循 JSON Schema Draft-07
- Markdown 规范优先，Schema 为辅助验证
- 所有 schema 可独立使用或组合验证
