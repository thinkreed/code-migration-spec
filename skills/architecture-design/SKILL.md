---
name: architecture-design
description: "完成代码迁移的架构设计阶段工作，包括多Agent架构生成（管理者角色、分析师角色、转换者角色、验证者角色）、Skills装载（agent与skill一对多、可复用设计）"
compatibility: Any LLM/Agent
version: 1.0.0
tags: [code-migration, architecture-design, multi-agent, skill-loading]
metadata:
  domain: software-development
  inputs:
    - name: task_plan
      type: artifact
      required: true
      description: 任务拆解阶段的任务计划
    - name: architecture_tasks
      type: artifact
      required: true
      description: 架构迁移任务清单
  outputs:
    - name: agent_architecture
      type: artifact
      format: markdown
      description: Agent架构设计文档
    - name: skill_mapping
      type: artifact
      format: yaml
      description: Agent与Skill映射配置
---
# 架构设计阶段技能

## 技能概述
设计多Agent架构并装载相关Skills，实现代码迁移的自动化和协作化。

## 流程化操作指引

### 步骤一：多Agent架构生成
1. 根据任务拆分结果，梳理迁移流程所需角色：

| 角色 | 职责 | 核心能力 |
|------|------|----------|
| Orchestrator（管理者） | 任务分配、进度管理 | 任务调度、状态跟踪 |
| Analyst（分析师） | 代码分析、知识提取 | 代码理解、知识总结 |
| Converter（转换者） | 代码转换、重构 | 语言转换、框架适配 |
| Validator（验证者） | 结果验证、测试 | 代码检查、测试执行 |

2. 设计每个Agent的职责、输入输出、协作关系。
3. 使用 markdown 表格或流程图记录架构设计。

### 步骤二：Skills装载
1. 梳理每个Agent所需技能。
2. 设计 Agent 与 Skill 的一对多关联关系，确保技能可复用。

| Agent | Skills |
|-------|--------|
| Orchestrator | task-management, progress-tracking |
| Analyst | code-analysis, architecture-assessment |
| Converter | code-conversion, language-migration |
| Validator | code-verification, testing |

3. 记录每个Agent装载的技能列表，说明用途与依赖。

### 步骤三：定义协作关系
1. 定义Agent之间的协作流程。
2. 明确数据流转和接口约定。
3. 定义异常处理机制。

## 资源引用
- Agent配置模板：`templates/agent_config_template.yaml`
- Skill清单：`skills/AGENTS.md`

## 注意事项
- 多Agent架构需根据任务拆分结果设计
- Skills装载需确保每个Agent拥有对应技能
- Skills优先本地加载，如无则寻找合适技能
- 可复用设计需考虑依赖分析、文件操作、AST解析等通用技能