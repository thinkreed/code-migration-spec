# Preprocessing Skill

## OVERVIEW
分析源码，生成项目总结，为任务拆解做准备。

## STEP 1: CODE ANALYSIS

### 静态分析
- 目录结构分析
- 依赖关系提取
- 代码规模统计

### 动态分析（如有测试）
- 测试覆盖率
- 核心执行路径
- 运行时依赖

## STEP 2: PROJECT SUMMARY

生成项目报告，包含：
- **项目概览**: 规模、技术栈、架构风格
- **模块划分**: 核心模块及依赖关系
- **关键链路**: 启动流程、核心业务流
- **迁移难点**: 复杂依赖、平台差异、特殊逻辑

**模板**: `templates/project_summary.md`

## STEP 3: LARGE FILE HANDLING

当单个文件 > 500 行或逻辑复杂时：

### 分割策略
| 文件类型 | 分割方式 |
|---------|---------|
| Activity/Fragment | 按生命周期方法 |
| ViewModel/Presenter | 按用例分组 |
| 工具类 | 按功能模块 |

### 索引格式
```yaml
file: original_file.java
parts:
  - part: 1
    lines: 1-200
    summary: 类和公共方法定义
  - part: 2
    lines: 201-400
    summary: 核心业务逻辑
```

**模板**: `templates/split_index_template.yaml`

## STEP 4: PRE-REVIEW

人工预审核确认：
- [ ] 项目总结准确反映代码结构
- [ ] 关键链路识别完整
- [ ] 迁移难点已识别
- [ ] 分割索引合理（如适用）

## COMPLETION CHECK
- [ ] 项目总结报告已生成
- [ ] 大文件已分割并建立索引（如适用）
- [ ] 人工预审核通过
