# Task Splitting Skill

## OVERVIEW
任务拆解阶段技能，将迁移任务拆分为架构迁移和逻辑迁移两大模块。

## INPUTS
| 名称 | 类型 | 必需 | 说明 |
|------|------|------|------|
| project_summary | artifact | ✓ | 预处理阶段的项目总结 |
| risk_report | artifact | ✓ | 风险识别报告 |

## OUTPUTS
| 名称 | 类型 | 格式 | 说明 |
|------|------|------|------|
| architecture_tasks | artifact | markdown | 架构迁移任务清单 |
| logic_tasks | artifact | markdown | 逻辑迁移任务清单 |
| task_plan | artifact | markdown | 整体任务计划 |

## STEPS
1. **split_architecture**: 拆解架构迁移任务
2. **split_logic**: 拆解逻辑迁移任务
3. **human_review**: 进行人工预审核

## ARCHITECTURE LAYERS
- 实体层 (Entity Layer)
- 用例层 (Use Case Layer)
- 转换层 (Conversion Layer)
- 框架与驱动层 (Framework & Driver Layer)

## LOGIC TYPES
- 启动链路逻辑 (Startup Logic)
- 核心业务逻辑 (Core Business Logic)
- 页面逻辑 (Page Logic)

## WHERE TO LOOK
| 任务 | 文件 |
|------|------|
| 执行步骤 | `SKILL.md` |
| 渐进指引 | `GUIDE.md` |

## NOTES
- 任务拆解需基于项目总结和风险报告
- 人工预审核需验证任务合理性
- 任务需明确优先级和依赖关系