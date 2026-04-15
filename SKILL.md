---
name: code-migration-spec
description: "通用代码迁移规范，定义LLM/框架无关的迁移流程、技能和知识表达方式"
compatibility: Any LLM/Agent
version: 1.0.0
tags: [code-migration, specification, llm-agnostic, framework-agnostic]
metadata:
  domain: software-engineering
  stages: [preparation, preprocessing, task-splitting, architecture-design, execution, verification, delivery]
  memory_types: [user, feedback, project, reference]
---
# 代码迁移规范

## 技能概述
定义通用代码迁移规范，包括流程阶段、技能定义、知识表达方式、记忆系统，确保任何 LLM/Agent 都能正确理解和执行迁移。

## 流程化操作指引

### 步骤一：理解规范结构
1. 阅读 `AGENTS.md` 了解项目整体架构和流程
2. 阅读 `GUIDE.md` 学习渐进式执行方式
3. 根据迁移源/目标，查询 `knowledge/` 获取映射知识

### 步骤二：执行迁移流程
按阶段顺序执行，每阶段遵循其 `SKILL.md` 定义：

| 阶段 | 位置 | 核心任务 |
|------|------|----------|
| 准备 | `skills/preparation/` | 克隆仓库、加载知识、代码阅读 |
| 预处理 | `skills/preprocessing/` | 项目总结、风险识别 |
| 拆解 | `skills/task-splitting/` | 架构迁移、逻辑迁移拆分 |
| 设计 | `skills/architecture-design/` | Agent架构、Skills装载 |
| 执行 | `skills/execution/` | 文件分析、代码生成、模块检查 |
| 验证 | `skills/verification/` | 模块验证、集成检查 |
| 交付 | `skills/delivery/` | 人工审核、评审结果 |

### 步骤三：使用记忆系统
1. **保存记忆**：当发现需要持久化的信息时
   - 用户偏好 → user 类型
   - 工作方法指导 → feedback 类型
   - 项目上下文 → project 类型
   - 外部资源 → reference 类型
2. **检索记忆**：每次对话开始时检索相关记忆
3. **整合记忆**：定期执行记忆整合（≥24h + ≥5会话）

### 步骤四：产出交付
使用 `templates/` 中的模板生成产出物，确保格式一致。

## 资源引用

| 资源 | 位置 | 用途 |
|------|------|------|
| 规范定义 | `spec/AGENTS.md` | Schema 和规范说明 |
| 技能库 | `skills/AGENTS.md` | 所有技能索引 |
| 知识库 | `knowledge/AGENTS.md` | 平台/语言/框架映射 |
| 记忆系统 | `memory/SKILL.md` | 记忆操作技能 |
| 输出模板 | `templates/AGENTS.md` | 产出物模板 |

## 注意事项

### 规范原则
- 此规范与具体 LLM/框架无关
- 所有文件使用 Markdown + YAML 格式
- 每个技能模块包含三文件：AGENTS.md + SKILL.md + GUIDE.md

### 记忆原则
- 不保存可从代码派生的信息
- MEMORY.md 保持 < 200 行 / 25KB
- 相对日期转为绝对日期

### 执行原则
- 按阶段顺序执行，前一阶段产出是后一阶段输入
- 可跳过已完成的阶段
- 知识库需要根据迁移场景补充

## 输入输出

### 输入
| 名称 | 类型 | 说明 |
|------|------|------|
| source_repo | string | 源代码仓库地址 |
| target_platform | string | 目标平台（如 HarmonyOS） |
| domain_knowledge | artifact | 业务领域知识文档 |

### 输出
| 名称 | 类型 | 说明 |
|------|------|------|
| migrated_code | artifact | 迁移后的代码 |
| verification_report | artifact | 验证报告 |
| delivery_package | artifact | 交付产物包 |