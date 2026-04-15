---
name: preprocessing
description: "完成代码迁移的预处理阶段工作，包括AI项目总结（架构设计、关键业务流程）、大文件分割处理（超过500行的代码文件分割与摘要生成）、人工预审核"
compatibility: Any LLM/Agent
version: 1.1.0
tags: [code-migration, preprocessing, project-summary, file-splitting, review]
metadata:
  domain: software-development
  inputs:
    - name: source_code
      type: artifact
      required: true
      description: 准备阶段的源码目录
    - name: analysis_notes
      type: artifact
      required: true
      description: 准备阶段的分析笔记
    - name: knowledge_base
      type: artifact
      required: false
      description: 业务知识库
  outputs:
    - name: project_summary
      type: artifact
      format: markdown
      description: 项目总结文档
    - name: risk_report
      type: artifact
      format: markdown
      description: 风险识别报告
    - name: split_index
      type: artifact
      format: yaml
      description: 大文件分割索引
    - name: code_summaries
      type: artifact
      format: markdown
      description: 分割代码文件摘要集合
  large_file_threshold: 500
---
# 预处理阶段技能

## 技能概述
完成代码迁移的预处理阶段工作，包含AI项目总结、大文件分割处理、人工预审核三个核心步骤，为后续任务拆解和代码转换提供基础。

## 流程化操作指引

### 步骤一：AI 项目总结
1. 汇总前期代码阅读与架构分析结果。
2. 整理项目架构设计、关键业务流程、主要模块说明等内容。
3. 形成项目总结文档，使用 markdown 格式。

**总结内容框架**：
- 项目概述（名称、目的、技术栈）
- 架构设计（模块划分、组件关系、依赖关系）
- 关键业务流程（核心功能、数据流、状态流转）
- 主要模块说明（各模块职责、接口、实现）

### 步骤二：大文件分割处理 ★新增
**阈值**：超过 500 行的代码文件

**处理目的**：
- 降低单文件复杂度，提高LLM理解效率
- 减少转换阶段的token消耗
- 保留代码上下文关联性

**执行流程**：

```
┌─────────────────────────────────────────────────────────────┐
│                    大文件分割处理流程                        │
├─────────────────────────────────────────────────────────────┤
│  1. 扫描源码目录，识别超过500行的大文件                     │
│  2. 分析文件结构，识别可分割单元（函数、类、模块）          │
│  3. 生成分割方案：主文件保留框架，核心逻辑抽离              │
│  4. 执行分割，创建小代码文件                                │
│  5. 为每个小代码文件生成摘要                                │
│  6. 生成分割索引文件                                        │
└─────────────────────────────────────────────────────────────┘
```

**分割策略**：

| 文件类型 | 分割依据 | 分割粒度 |
|----------|----------|----------|
| 类文件 | 类方法、内部类 | 按方法分割，每个方法独立文件 |
| 模块文件 | 函数、子模块 | 按功能函数分割 |
| 配置文件 | 配置块 | 按配置段分割 |
| 工具文件 | 工具函数 | 按函数分割 |

**主文件结构（分割后）**：

```markdown
# 原文件：path/to/LargeFile.java

## 文件概述
[文件的整体功能和职责说明]

## 分割索引
| 序号 | 函数/类名 | 功能摘要 | 小文件路径 |
|------|-----------|----------|------------|
| 1 | loadData | 加载配置数据 | split/LargeFile_loadData.java |
| 2 | processItem | 处理单个数据项 | split/LargeFile_processItem.java |
| 3 | validateResult | 验证处理结果 | split/LargeFile_validateResult.java |

## 框架代码
[保留导入声明、类定义框架、主要调用关系]
```

**小文件格式**：

```markdown
# 函数：loadData

## 摘要
**功能**：从配置文件加载用户数据，支持JSON和XML格式
**输入**：filePath (String) - 配置文件路径
**输出**：ConfigData - 解析后的配置对象
**异常**：FileNotFoundException - 文件不存在时抛出
**依赖**：JSONParser, XMLParser

## 源代码
```java
public ConfigData loadData(String filePath) {
    // 实际代码
}
```

## 调用关系
- 被调用：MainApplication.init()
- 调用：JSONParser.parse(), XMLParser.parse()
```

**摘要生成要求**：

| 项目 | 说明 |
|------|------|
| 功能描述 | 一句话说明函数/类的核心功能 |
| 输入参数 | 参数名、类型、含义 |
| 输出返回 | 返回值类型、含义 |
| 异常处理 | 可能抛出的异常及条件 |
| 依赖关系 | 依赖的外部类/函数 |
| 调用关系 | 被谁调用、调用了谁 |

**分割索引文件格式（split_index.yaml）**：

```yaml
large_files:
  - original: src/main/LargeFile.java
    lines: 1200
    split_dir: split/LargeFile/
    units:
      - name: loadData
        file: LargeFile_loadData.java
        summary: 从配置文件加载用户数据
        lines: 45
      - name: processItem
        file: LargeFile_processItem.java
        summary: 处理单个数据项
        lines: 80
      - name: validateResult
        file: LargeFile_validateResult.java
        summary: 验证处理结果
        lines: 35
    framework_file: LargeFile_framework.java
```

### 步骤三：人工预审核
1. 组织相关领域专家或开发人员进行审核。
2. 审核内容：
   - 项目总结的准确性与完整性
   - 关键风险点识别
   - 工作量与难点预估
   - **大文件分割方案的合理性**
3. 审核意见补充在项目总结文档后，或单独形成预审核报告。

## 资源引用
- 项目总结模板：`templates/summary_template.md`
- 分割索引模板：`templates/split_index_template.yaml`
- 小文件摘要模板：`templates/code_summary_template.md`

## 注意事项
- 项目总结需基于前期代码分析报告
- 大文件分割需保持代码上下文完整性
- 分割后的小文件建议控制在 100-200 行
- 摘要需准确反映代码功能，便于后续转换
- 人工预审核需有相关领域人员参与
- 建议将分割索引存入记忆系统（project 类型）