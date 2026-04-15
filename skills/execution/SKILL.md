---
name: execution
description: "完成代码迁移的执行转换阶段工作，包括文件分析（依赖收集、AST解析、逻辑分析）、代码生成（摘要优先生成策略、目标语言转换、样式转换、资源迁移）、模块检查（接口一致性、资源完整性、逻辑一致性、依赖完整性）"
compatibility: Any LLM/Agent
version: 1.1.0
tags: [code-migration, execution, file-analysis, code-generation, summary-first]
metadata:
  domain: software-development
  inputs:
    - name: source_code
      type: artifact
      required: true
      description: 源代码目录
    - name: agent_architecture
      type: artifact
      required: true
      description: Agent架构设计
    - name: knowledge_base
      type: artifact
      required: true
      description: 迁移知识库
    - name: split_index
      type: artifact
      required: false
      description: 大文件分割索引（预处理阶段产出）
    - name: code_summaries
      type: artifact
      required: false
      description: 分割代码文件摘要集合
  outputs:
    - name: target_code
      type: artifact
      format: directory
      description: 迁移后的代码
    - name: conversion_log
      type: artifact
      format: markdown
      description: 转换过程日志
    - name: verification_notes
      type: artifact
      format: markdown
      description: 逻辑验证备注（摘要生成vs源文件对比）
---
# 执行转换阶段技能

## 技能概述
完成代码从源语言/框架到目标语言/框架的转换，包括文件分析、代码生成和模块检查。支持大文件分割后的摘要优先生成策略。

## 流程化操作指引

### 步骤一：文件分析
1. 明确源代码目录结构，确保代码完整。
2. 依次完成：

| 分析项 | 说明 | 输出格式 |
|--------|------|----------|
| 依赖收集 | 梳理外部库、模块依赖 | JSON 依赖图 |
| AST解析 | 分析源代码结构，提取语法树 | AST 报告 |
| 逻辑分析 | 梳理主要业务逻辑与数据流 | Markdown 报告 |

3. **检查分割索引**：
   - 读取 `split_index` 确定哪些文件已分割
   - 获取 `code_summaries` 中的函数摘要
   - 标记分割文件使用摘要优先策略

4. 使用 markdown 表格或清单记录分析结果。

### 步骤二：代码生成

#### 2.1 普通文件生成（≤500行）
1. 直接读取源文件内容
2. 检索知识库映射
3. 执行代码转换

#### 2.2 大文件生成策略（已分割文件）★摘要优先

**策略流程**：

```
┌─────────────────────────────────────────────────────────────┐
│                 大文件代码生成策略                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   分割索引 + 摘要集合                                        │
│        │                                                     │
│        ▼                                                     │
│   ┌────────────────────────────────────┐                    │
│   │ 步骤1：读取框架文件                  │                    │
│   │ - 获取文件整体结构                  │                    │
│   │ - 获取函数索引列表                  │                    │
│   └────────────────────────────────────┘                    │
│        │                                                     │
│        ▼                                                     │
│   ┌────────────────────────────────────┐                    │
│   │ 步骤2：摘要优先生成                  │                    │
│   │ - 读取函数摘要                      │                    │
│   │ - 基于摘要生成目标代码              │                    │
│   │ - 记录生成的函数列表                │                    │
│   └────────────────────────────────────┘                    │
│        │                                                     │
│        ▼                                                     │
│   ┌────────────────────────────────────┐                    │
│   │ 步骤3：逻辑一致性验证                │                    │
│   │ - 对比摘要与生成代码的功能逻辑      │                    │
│   │ - 标记不一致的函数                  │                    │
│   └────────────────────────────────────┘                    │
│        │                                                     │
│        ├──── 一致 → 进入下一函数                            │
│        │                                                     │
│        ▼                                                     │
│   ┌────────────────────────────────────┐                    │
│   │ 步骤4：不一致时精细微调              │                    │
│   │ - 读取源小文件                      │                    │
│   │ - 获取完整代码上下文                │                    │
│   │ - 重新生成精确代码                  │                    │
│   │ - 再次验证                          │                    │
│   └────────────────────────────────────┘                    │
│        │                                                     │
│        ▼                                                     │
│   目标代码 + 验证备注                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**摘要优先生成详细步骤**：

**Step 1: 读取框架和索引**
```yaml
# 从 split_index.yaml 获取
original: src/main/LargeFile.java
framework_file: LargeFile_framework.java
units:
  - name: loadData
    file: LargeFile_loadData.java
    summary: 从配置文件加载用户数据
```

**Step 2: 基于摘要生成**

输入：
```
函数名：loadData
摘要：
  功能：从配置文件加载用户数据，支持JSON和XML格式
  输入：filePath (String) - 配置文件路径
  输出：ConfigData - 解析后的配置对象
  异常：FileNotFoundException - 文件不存在时抛出
  依赖：JSONParser, XMLParser
```

生成目标代码（基于摘要）：
```java
public ConfigData loadData(String filePath) throws FileNotFoundException {
    File file = new File(filePath);
    if (!file.exists()) {
        throw new FileNotFoundException("Config file not found: " + filePath);
    }
    
    String extension = getFileExtension(filePath);
    if ("json".equals(extension)) {
        return JSONParser.parse(file, ConfigData.class);
    } else if ("xml".equals(extension)) {
        return XMLParser.parse(file, ConfigData.class);
    }
    
    throw new IllegalArgumentException("Unsupported format");
}
```

**Step 3: 逻辑一致性验证**

| 验证项 | 摘要描述 | 生成代码 | 一致性 |
|--------|----------|----------|--------|
| 功能 | 加载配置数据 | ✓ 文件读取+解析 | ✅ |
| 输入 | filePath (String) | ✓ String filePath | ✅ |
| 输出 | ConfigData | ✓ return ConfigData | ✅ |
| 异常 | FileNotFoundException | ✓ throws声明 | ✅ |
| 依赖 | JSONParser, XMLParser | ✓ 调用存在 | ✅ |

**Step 4: 不一致时精细微调**

当验证发现不一致时：

```
不一致示例：
- 摘要描述：支持 JSON 和 XML 格式
- 生成代码：只处理了 JSON 格式

处理流程：
1. 读取源文件 split/LargeFile_loadData.java
2. 分析完整代码逻辑
3. 补充 XML 处理逻辑
4. 重新验证
```

**验证备注格式**：

```markdown
## 函数验证备注：loadData

### 验证结果
| 函数 | 摘要生成 | 源文件修正 | 最终状态 |
|------|----------|------------|----------|
| loadData | ✅ 一致 | - | ✅ 通过 |
| processItem | ⚠️ 部分一致 | ✅ 已修正 | ✅ 通过 |
| validateResult | ❌ 不一致 | ✅ 已修正 | ✅ 通过 |

### 问题记录
| 函数 | 问题描述 | 修正方式 |
|------|----------|----------|
| processItem | 摘要未说明缓存逻辑 | 读取源文件补充 |
| validateResult | 异常类型不匹配 | 调整异常声明 |

### 生成统计
- 摘要直接生成：1/3 (33%)
- 摘要+源文件修正：2/3 (67%)
- 完全源文件生成：0/3 (0%)
```

#### 2.3 知识库映射检索
1. 使用源文件关键特征作为查询关键词
2. 获取目标框架实现方式、参数映射
3. 参考查询结果进行代码转换

#### 2.4 完成转换
- 目标语言转换
- 样式与规范适配
- 资源文件迁移（配置、图片等）

### 步骤三：模块检查
1. 在代码生成完成后，逐模块检查：

| 检查项 | 说明 |
|--------|------|
| 接口一致性 | 接口定义是否一致 |
| 资源完整性 | 资源文件是否完整 |
| 逻辑一致性 | 业务逻辑是否一致 |
| 依赖完整性 | 依赖是否正确迁移 |

2. 使用检查清单或表格记录结果。

## 资源引用
- 代码模板：`templates/code_templates/`
- 知识库：`knowledge/AGENTS.md`
- 最佳实践：`knowledge/best_practices/`
- 分割索引模板：`templates/split_index_template.yaml`

## 注意事项
- 文件分析需检查分割索引，确定生成策略
- 摘要优先生成可大幅降低token消耗
- 逻辑验证是必须步骤，不可跳过
- 不一致时必须读取源文件修正
- 模块检查需在代码生成后执行
- 知识库映射是代码转换的关键依据

---

## 执行后最佳实践沉淀（Auto-Save Triggers）

### 触发条件

当满足以下任一条件时，**必须**执行最佳实践沉淀：

| 触发场景 | 条件 | 动作 |
|---------|------|------|
| 成功迁移 | 完成 5+ 文件的成功迁移 | 提取关键决策和解决方案到 `knowledge/best_practices/` |
| 踩坑解决 | 解决了一个 tricky 的迁移错误 | 记录错误现象、根因分析、解决方案 |
| 模式发现 | 发现新的代码转换规律 | 创建或更新迁移模式文档 |

### 沉淀流程

**Step 1: 自评估**

在完成迁移后，问自己：
1. 本次迁移是否涉及新的平台/语言组合？
2. 是否遇到了文档未覆盖的边界情况？
3. 是否发现了更优的转换策略？

如果任一答案为"是"，继续 Step 2。

**Step 2: 提取关键信息**

使用以下模板提取最佳实践：

```markdown
---
title: [源平台]-to-[目标平台]: [简短描述]
date: YYYY-MM-DD
source_platform: [平台名]
target_platform: [平台名]
migration_type: [full|incremental|partial]
tags: [标签1, 标签2]
---

# [标题]

## 场景描述
- **源代码**: [描述源代码特征]
- **目标**: [描述迁移目标]
- **挑战**: [遇到的核心挑战]

## 解决方案

### 关键决策 1: [决策点]
- **选项 A**: [描述] - 优点/缺点
- **选项 B**: [描述] - 优点/缺点
- **选择**: [最终选择] - 原因

### 具体实施
[代码示例或步骤说明]

## 经验教训
- ✅ **DO**: 应该做的事情
- ❌ **DON'T**: 避免做的事情
- ⚠️ **WARNING**: 需要注意的陷阱

## 适用范围
- 适用于: [什么场景可以使用]
- 不适用于: [什么场景不适用]

## 相关资源
- 相关 skill: [链接]
- 参考文档: [链接]
```

**Step 3: 保存到 pending 目录**

```
knowledge/best_practices/pending/YYYY-MM-DD-[简短描述].md
```

使用 `pending/` 目录的原因：
- 允许后续人工审核
- 24小时后自动沉淀到正式目录
- 便于回溯和清理

**Step 4: 标记到迁移日志**

在 `conversion_log.md` 中添加：

```markdown
## 最佳实践沉淀
- [ ] 已识别潜在最佳实践: [描述]
- [ ] 保存到: knowledge/best_practices/pending/[文件名]
- [ ] 等待用户确认或 24h 后自动沉淀
```

### 自动沉淀规则

| 时间 | 动作 |
|------|------|
| 创建时 | 保存到 `pending/` 目录 |
| 24h 后 | 自动移动到 `knowledge/best_practices/[platform]/` |
| 用户拒绝 | 删除或标记为 `rejected/` |

### 质量检查清单

在沉淀前检查：
- [ ] 内容是否可以从代码直接派生？（如果是，不保存）
- [ ] 是否有具体的代码示例？
- [ ] 是否说明了适用场景？
- [ ] 是否记录了决策过程和原因？
- [ ] 标签是否准确，便于后续检索？