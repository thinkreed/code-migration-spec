# Preprocessing Skill

## OVERVIEW
预处理阶段技能，完成项目总结、大文件分割处理和风险识别。

## INPUTS
| 名称 | 类型 | 必需 | 说明 |
|------|------|------|------|
| source_code | artifact | ✓ | 准备阶段的源码目录 |
| analysis_notes | artifact | ✓ | 准备阶段的分析笔记 |
| knowledge_base | artifact | - | 业务知识库 |

## OUTPUTS
| 名称 | 类型 | 格式 | 说明 |
|------|------|------|------|
| project_summary | artifact | markdown | 项目总结文档 |
| risk_report | artifact | markdown | 风险识别报告 |
| split_index | artifact | yaml | 大文件分割索引 |
| code_summaries | artifact | markdown | 分割代码文件摘要集合 |

## STEPS
1. **aggregate_analysis**: 汇总代码分析结果
2. **generate_summary**: 生成项目总结文档
3. **split_large_files**: 大文件分割处理（超过500行的文件）★新增
4. **human_review**: 进行人工预审核

## LARGE FILE SPLITTING

### 阈值
超过 **500 行**的代码文件

### 处理流程
```
扫描大文件 → 分析结构 → 生成分割方案 → 执行分割 → 生成摘要 → 生成分割索引
```

### 分割策略
| 文件类型 | 分割依据 |
|----------|----------|
| 类文件 | 类方法、内部类 |
| 模块文件 | 函数、子模块 |
| 配置文件 | 配置块 |
| 工具文件 | 工具函数 |

### 产出结构
```
split/
├── LargeFile/
│   ├── LargeFile_framework.java   # 框架代码
│   ├── LargeFile_loadData.java    # 函数1
│   ├── LargeFile_processItem.java # 函数2
│   └── LargeFile_validateResult.java # 函数3
└── split_index.yaml               # 分割索引
```

### 摘要内容
| 项目 | 说明 |
|------|------|
| 功能描述 | 核心功能说明 |
| 输入参数 | 参数名、类型、含义 |
| 输出返回 | 返回值类型、含义 |
| 异常处理 | 可能异常及条件 |
| 依赖关系 | 外部依赖 |
| 调用关系 | 调用链 |

## WHERE TO LOOK
| 任务 | 文件 |
|------|------|
| 执行步骤 | `SKILL.md` |
| 渐进指引 | `GUIDE.md` |

## NOTES
- 项目总结需基于前期代码分析
- 大文件分割需保持上下文完整性
- 小文件建议控制在 100-200 行
- 人工预审核需验证分割方案合理性