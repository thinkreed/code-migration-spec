---
name: task-splitting
description: "完成代码迁移的任务拆解阶段工作，包括架构迁移（实体层、用例层、转换层、框架与驱动层）、逻辑迁移（启动链路逻辑、核心业务逻辑、页面逻辑）、人工预审核"
compatibility: Any LLM/Agent
version: 1.0.0
tags: [code-migration, task-splitting, architecture-migration, logic-migration]
metadata:
  domain: software-development
  inputs:
    - name: project_summary
      type: artifact
      required: true
      description: 预处理阶段的项目总结
    - name: risk_report
      type: artifact
      required: true
      description: 风险识别报告
  outputs:
    - name: architecture_tasks
      type: artifact
      format: markdown
      description: 架构迁移任务清单
    - name: logic_tasks
      type: artifact
      format: markdown
      description: 逻辑迁移任务清单
    - name: task_plan
      type: artifact
      format: markdown
      description: 整体任务计划
---
# 任务拆解阶段技能

## 技能概述
将代码迁移任务拆分为架构迁移和逻辑迁移两大模块，并进行人工预审核，确保迁移任务的合理性和可行性。

## 流程化操作指引

### 步骤一：架构迁移任务拆解
1. 基于项目总结和代码分析报告，梳理系统架构层次：
   - **实体层 (Entity Layer)**：数据实体、模型定义
   - **用例层 (Use Case Layer)**：业务用例、服务逻辑
   - **转换层 (Conversion Layer)**：数据转换、适配逻辑
   - **框架与驱动层 (Framework & Driver Layer)**：框架集成、驱动适配
2. 将架构迁移任务逐项拆分为具体子任务。
3. 使用 markdown 表格或清单记录拆解结果。

### 步骤二：逻辑迁移任务拆解
1. 梳理核心业务逻辑，包括：
   - **启动链路逻辑 (Startup Logic)**：初始化、启动流程
   - **核心业务逻辑 (Core Business Logic)**：主要业务处理
   - **页面逻辑 (Page Logic)**：UI 交互、页面流程
2. 按模块拆分迁移任务，补充说明目标与依赖。
3. 使用 markdown 清单或表格记录。

### 步骤三：人工预审核
1. 组织相关领域专家或开发人员审核。
2. 审核内容：
   - 架构合理性评估
   - 任务拆分的优先级与可行性
   - 团队能力与时间安排建议
3. 审核意见补充在任务拆解文档后，或单独形成审核报告。

## 资源引用
- 任务模板：`templates/task_template.md`

## 注意事项
- 任务拆解需基于项目总结和风险报告
- 人工预审核需验证任务合理性
- 任务需明确优先级和依赖关系
- 建议将任务清单存入记忆系统（project 类型）