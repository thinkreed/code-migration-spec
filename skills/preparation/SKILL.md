---
name: preparation
description: "完成代码迁移的准备阶段工作，包括Git仓库克隆、加载业务领域知识、AI代码阅读"
compatibility: Any LLM/Agent, Git
version: 1.0.0
tags: [code-migration, preparation, git, code-analysis]
metadata:
  domain: software-development
  inputs:
    - name: repo_url
      type: string
      required: true
      description: 源码仓库地址
    - name: target_dir
      type: string
      required: true
      description: 本地存放路径
    - name: domain_knowledge
      type: artifact
      required: false
      description: 业务领域知识文档
  outputs:
    - name: source_code
      type: artifact
      format: directory
      description: 克隆的源码目录
    - name: knowledge_base
      type: artifact
      format: directory
      description: 构建的知识库
    - name: analysis_notes
      type: artifact
      format: markdown
      description: 代码阅读笔记
---
# 准备阶段技能

## 技能概述
完成代码迁移的准备阶段工作，包含Git仓库克隆、业务领域知识加载、AI代码阅读三个核心步骤，为后续迁移奠定基础。

## 流程化操作指引

### 步骤一：源码 Git 仓库克隆
1. 确认目标仓库地址（repo_url），以及本地存放路径（target_dir）。
2. 执行克隆命令：
   ```bash
   git clone <repo_url> <target_dir>
   ```
3. 检查仓库克隆是否成功，确保代码完整。

### 步骤二：加载业务领域知识
1. 收集与迁移项目相关的业务领域知识文档，使用 Markdown 格式。
2. 将知识文档放入 `knowledge/` 目录。
3. 构建知识库索引（如需向量检索）。

### 步骤三：AI 代码阅读
1. 明确代码阅读目标：
   - **架构理解**：梳理系统模块、组件关系
   - **依赖分析**：识别外部依赖、库、服务
   - **逻辑理解**：梳理核心业务流程与关键函数
2. 推荐流程：
   - 逐模块阅读源码，结合领域知识文档理解
   - 记录每个模块的架构、依赖和主要逻辑
   - 将分析结果整理为 markdown 文档

## 资源引用
- 知识模板：`templates/knowledge_template.md`

## 注意事项
- 确保 Git 已安装且配置正确权限
- 业务领域知识文档使用 Markdown 格式
- 代码阅读分模块进行，逐步沉淀结果
- 建议将分析笔记存入记忆系统（project 类型）