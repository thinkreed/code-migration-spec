---
name: verification
description: "完成代码迁移的验证阶段工作，包括模块验证（代码规范、编译验证、业务逻辑验证）、安全检查（漏洞扫描、敏感信息检测、权限检查）、集成检查（编译验证、项目正确性验证、AI测试用例执行、UI还原度检查、性能分析）"
compatibility: Any LLM/Agent
version: 1.0.1
tags: [code-migration, verification, module-verification, security-check, integration-check]
metadata:
  domain: software-development
  inputs:
    - name: target_code
      type: artifact
      required: true
      description: 迁移后的代码
    - name: conversion_log
      type: artifact
      required: true
      description: 转换过程日志
    - name: source_ui_design
      type: artifact
      required: false
      description: 源项目UI设计稿（用于UI还原度检查）
  outputs:
    - name: module_report
      type: artifact
      format: markdown
      description: 模块验证报告
    - name: security_report
      type: artifact
      format: markdown
      description: 安全检查报告
    - name: integration_report
      type: artifact
      format: markdown
      description: 集成检查报告
    - name: ui_comparison_report
      type: artifact
      format: markdown
      description: UI还原度对比报告
    - name: test_report
      type: artifact
      format: markdown
      description: 测试执行报告
  ui_check_model: glm-5v-turbo
---
# 验证阶段技能

## 技能概述
确保迁移后的代码符合规范、安全可靠、能够正常运行且满足业务需求。

## 流程化操作指引

### 步骤一：模块验证
1. 在代码转换完成后，逐模块进行：

| 验证项 | 说明 | 方法 |
|--------|------|------|
| 代码规范 | 风格、规范、可维护性 | Lint 检查 |
| 编译验证 | 无语法和构建错误 | 编译执行 |
| 业务逻辑 | 功能正确性 | 对比源代码逻辑 |

2. 使用检查清单或表格记录验证结果。

### 步骤二：安全检查 ★新增
1. 对迁移后的代码进行全面安全检查：

| 检查项 | 说明 | 方法 |
|--------|------|------|
| 漏洞扫描 | 检查已知安全漏洞 | 使用安全扫描工具 |
| 敏感信息检测 | 检查硬编码的敏感信息 | 代码审查 + 自动检测 |
| 权限检查 | 检查权限配置是否合理 | 对比源项目权限 |
| 输入验证 | 检查输入数据的验证逻辑 | 代码审查 |
| 加密检查 | 检查加密实现是否正确 | 代码审查 |
| API安全 | 检查API调用的安全性 | 代码审查 |

2. 安全检查重点关注项：

| 风险类型 | 检查内容 | 严重等级 |
|----------|----------|----------|
| SQL注入 | 数据库查询是否使用参数化 | 高 |
| XSS攻击 | 用户输入是否正确转义 | 高 |
| 硬编码密钥 | 是否存在硬编码的API密钥、密码 | 高 |
| 不安全存储 | 敏感数据是否安全存储 | 中 |
| 日志泄露 | 日志是否包含敏感信息 | 中 |
| 权限过度 | 权限申请是否超出需求 | 中 |
| 不安全通信 | 是否使用HTTPS | 高 |

3. 生成安全检查报告，记录发现的安全问题和修复建议。

### 步骤三：集成检查
1. 在所有模块验证通过后，进行集成级检查：

| 检查项 | 说明 | 方法 |
|--------|------|------|
| 项目编译 | 整体编译与运行验证 | 编译执行 |
| 测试执行 | 执行测试用例 | 测试框架 |
| UI还原度 | 对比迁移前后界面 | **glm-5v-turbo 模型** |
| 性能分析 | 关键指标记录 | 性能测试工具 |

2. 记录集成检查发现的问题与优化建议。

### 步骤四：UI还原度检查 ★使用视觉模型
**使用模型**：`glm-5v-turbo`（具备UI设计稿理解能力）

**执行步骤**：
1. 准备对比素材：
   - 源项目UI截图或设计稿
   - 迁移后项目UI截图
2. 使用 glm-5v-turbo 模型进行视觉对比：
   - 提交源UI和目标UI图片
   - 模型分析布局、颜色、字体、组件差异
   - 输出还原度评分和差异详情
3. 还原度评估维度：

| 维度 | 说明 | 权重 |
|------|------|------|
| 布局还原 | 页面结构是否一致 | 30% |
| 颜色还原 | 颜色方案是否一致 | 20% |
| 字体还原 | 字体大小、样式是否一致 | 15% |
| 组件还原 | UI组件是否正确映射 | 25% |
| 交互还原 | 交互效果是否一致 | 10% |

4. 还原度达标标准：
   - 总还原度 ≥ 95% 为通过
   - 单维度还原度 ≥ 90% 为通过
   - 不达标需返回执行阶段修正

### 步骤五：性能分析
1. 在测试环境下进行性能测试。
2. 记录关键指标：
   - 启动时间
   - 内存占用
   - 响应延迟
   - CPU使用率
   - 网络请求耗时
3. 与源项目对比，分析差异。

## 资源引用
- 代码规范配置：`templates/code_style_config.yaml`
- 测试用例模板：`templates/test_case_template.md`
- 安全检查清单：`templates/security_checklist.md`

## 注意事项
- 模块验证需在代码转换完成后执行
- 安全检查需在模块验证通过后执行
- 集成检查需在所有模块验证通过后执行
- **UI还原度检查必须使用 glm-5v-turbo 模型**
- 性能分析需在测试环境中进行
- 发现问题需记录并反馈到执行阶段
- 安全问题需优先处理，严重问题阻断交付