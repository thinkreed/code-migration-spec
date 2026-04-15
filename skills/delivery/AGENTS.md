# Delivery Skill

## OVERVIEW
交付阶段技能，完成迁移结果的审核和交付。

## INPUTS
| 名称 | 类型 | 必需 | 说明 |
|------|------|------|------|
| target_code | artifact | ✓ | 迁移后的代码 |
| verification_reports | artifact | ✓ | 验证报告 |

## OUTPUTS
| 名称 | 类型 | 格式 | 说明 |
|------|------|------|------|
| review_report | artifact | markdown | 审核报告 |
| delivery_package | artifact | directory | 交付产物包 |

## STEPS
1. **human_review**: 人工审核（代码评审、架构合理性、业务还原度）
2. **process_result**: 处理评审结果（通过上线/返回修改）
3. **deploy_check**: 完成上线前检查

## REVIEW ITEMS
| 检查项 | 说明 |
|--------|------|
| 代码评审 | 风格、规范、可维护性 |
| 架构合理性 | 架构设计是否合理 |
| 业务还原度 | 业务逻辑是否完整还原 |
| UI还原度 | 界面是否一致 |

## WHERE TO LOOK
| 任务 | 文件 |
|------|------|
| 执行步骤 | `SKILL.md` |
| 渐进指引 | `GUIDE.md` |

## NOTES
- 人工审核需由专业开发人员进行
- 评审结果需详细记录
- 上线前需完成所有检查项