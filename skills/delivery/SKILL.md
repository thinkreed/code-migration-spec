---
name: delivery
description: "完成代码迁移的交付阶段工作，包括人工审核（代码评审、架构合理性、业务逻辑还原度、UI还原度）、评审结果（通过上线、返回修改）"
compatibility: Any LLM/Agent
version: 1.0.0
tags: [code-migration, delivery, review, approval]
metadata:
  domain: software-development
  inputs:
    - name: target_code
      type: artifact
      required: true
      description: 迁移后的代码
    - name: verification_reports
      type: artifact
      required: true
      description: 验证报告
  outputs:
    - name: review_report
      type: artifact
      format: markdown
      description: 审核报告
    - name: delivery_package
      type: artifact
      format: directory
      description: 交付产物包
---
# 交付阶段技能

## 技能概述
完成迁移结果的审核和交付，确保迁移后的代码符合要求并可以上线。

## 流程化操作指引

### 步骤一：人工审核
1. 组织专业开发人员进行审核。
2. 审核内容：

| 检查项 | 说明 | 标准 |
|--------|------|------|
| 代码评审 | 风格、规范、可维护性 | 符合团队规范 |
| 架构合理性 | 架构设计是否合理 | 架构清晰合理 |
| 业务还原度 | 业务逻辑是否完整还原 | 功能完整一致 |
| UI还原度 | 界面是否一致 | UI还原度 ≥ 95% |

3. 使用审核模板撰写审核意见与结论。

### 步骤二：评审结果处理
1. 汇总人工审核意见，形成评审结论：

| 结论 | 处理方式 |
|------|----------|
| 通过 | 准备上线，进入上线检查环节 |
| 不通过 | 整理问题清单，返回开发团队修改 |

2. 对于不通过的情况，需详细说明问题及修改建议。

### 步骤三：上线前检查
1. 使用上线检查清单逐项检查。
2. 检查项包括：
   - 文档完整性
   - 测试覆盖率
   - 性能达标
   - 安全检查
   - 依赖版本
3. 记录检查结果，确认可以上线。

## 资源引用
- 审核模板：`templates/review_template.md`
- 上线检查清单：`templates/deployment_checklist.md`

## 注意事项
- 人工审核需由专业开发人员进行
- 评审结果需详细记录，便于后续修改
- 上线前需完成所有上线检查项
- 交付产物需包含完整的文档和测试