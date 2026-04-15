---
name: specification-layer
description: "规范定义层技能，定义代码迁移的Schema和规范说明"
compatibility: Any LLM/Agent
version: 1.0.0
tags: [specification, schema, validation]
metadata:
  schemas: [migration, skill, knowledge, memory, artifact]
---
# 规范定义层技能

## 技能概述
定义代码迁移规范的数据模型和 Schema，用于验证迁移任务、技能、知识、记忆和产物的格式一致性。

## 流程化操作指引

### 步骤一：理解 Schema 结构
1. 每个 Schema 定义一个数据模型的验证规则
2. Schema 遵循 JSON Schema Draft-07 规范
3. Markdown 文件可通过 YAML frontmatter 对应 Schema 字段

### 步骤二：使用 Schema 验证
1. 读取目标文件（如 SKILL.md）
2. 解析 YAML frontmatter
3. 使用对应 Schema（如 skill.schema.json）验证
4. 处理验证结果

### 步骤三：扩展 Schema
1. 根据需求添加新字段
2. 保持向后兼容
3. 更新文档说明

## 资源引用

| Schema | 文件 | 用途 |
|--------|------|------|
| migration | `schemas/migration.schema.json` | 迁移任务验证 |
| skill | `schemas/skill.schema.json` | 技能定义验证 |
| knowledge | `schemas/knowledge.schema.json` | 知识单元验证 |
| memory | `schemas/memory.schema.json` | 记忆文件验证 |
| artifact | `schemas/artifact.schema.json` | 产物验证 |

## 注意事项
- Schema 为可选验证工具，非强制
- Markdown 规范优先，Schema 辅助
- 保持 Schema 与 Markdown 规范一致