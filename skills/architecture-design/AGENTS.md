# Architecture Design Skill

## OVERVIEW
架构设计阶段技能，设计多Agent架构并装载相关Skills。

## INPUTS
| 名称 | 类型 | 必需 | 说明 |
|------|------|------|------|
| task_plan | artifact | ✓ | 任务拆解阶段的任务计划 |
| architecture_tasks | artifact | ✓ | 架构迁移任务清单 |

## OUTPUTS
| 名称 | 类型 | 格式 | 说明 |
|------|------|------|------|
| agent_architecture | artifact | markdown | Agent架构设计文档 |
| skill_mapping | artifact | yaml | Agent与Skill映射配置 |

## AGENT ROLES
| 角色 | 职责 |
|------|------|
| Orchestrator | 任务分配与进度管理 |
| Analyst | 代码分析与知识提取 |
| Converter | 代码转换与重构 |
| Validator | 迁移结果验证与测试 |

## STEPS
1. **design_agents**: 设计多Agent架构
2. **load_skills**: 装载Skills（一对多关联）
3. **define_workflow**: 定义Agent协作关系

## WHERE TO LOOK
| 任务 | 文件 |
|------|------|
| 执行步骤 | `SKILL.md` |
| 渐进指引 | `GUIDE.md` |

## NOTES
- 多Agent架构需根据任务拆分结果设计
- Skills装载需确保每个Agent拥有对应技能
- Skills优先本地加载，如无则寻找合适技能