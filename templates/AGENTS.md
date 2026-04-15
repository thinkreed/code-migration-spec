# Templates Library

## OVERVIEW
输出模板库，定义迁移各阶段的产出物格式。

## STRUCTURE

```
templates/
├── AGENTS.md                  # 本文件，模板索引
│
├── migration_plan.md          # 迁移计划模板
├── project_summary.md         # 项目总结模板
├── task_template.md           # 任务清单模板
├── agent_config_template.yaml # Agent配置模板
├── split_index_template.yaml  # 大文件分割索引 ★新增
├── code_summary_template.md   # 代码摘要模板 ★新增
├── security_checklist.md      # 安全检查清单
├── review_template.md         # 审核报告模板
├── deployment_checklist.md    # 上线检查清单
└── test_case_template.md      # 测试用例模板
```

## TEMPLATE INDEX

| 模板 | 用途 | 阶段 |
|------|------|------|
| `migration_plan.md` | 迁移计划文档 | 全流程 |
| `project_summary.md` | 项目总结报告 | preprocessing |
| `split_index_template.yaml` | 大文件分割索引 | preprocessing ★ |
| `code_summary_template.md` | 分割代码摘要 | preprocessing ★ |
| `task_template.md` | 任务清单 | task-splitting |
| `agent_config_template.yaml` | Agent配置 | architecture-design |
| `security_checklist.md` | 安全检查清单 | verification |
| `test_case_template.md` | 测试用例 | verification |
| `review_template.md` | 审核报告 | delivery |
| `deployment_checklist.md` | 上线检查 | delivery |

## USAGE

1. 根据阶段选择对应模板
2. 复制模板内容
3. 填写实际内容
4. 保存到对应产出目录

## WHERE TO LOOK

| 需求 | 位置 |
|------|------|
| 项目总结 | `templates/project_summary.md` |
| 大文件分割 | `templates/split_index_template.yaml` |
| 代码摘要 | `templates/code_summary_template.md` |
| 任务清单 | `templates/task_template.md` |
| 审核报告 | `templates/review_template.md` |

## NOTES

- 模板使用 Markdown 或 YAML 格式
- 填写时保持结构一致
- 可根据项目需求调整内容
- 大文件分割模板用于预处理阶段
- 代码摘要在转换时用于摘要优先生成