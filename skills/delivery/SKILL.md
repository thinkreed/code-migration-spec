# Delivery Skill

## OVERVIEW
组织人工审核，完成交付。

## STEP 1: CODE REVIEW

### 审核内容
| 维度 | 检查项 |
|------|--------|
| 代码质量 | 规范、风格、注释 |
| 架构合理性 | 模块划分、依赖关系 |
| 业务还原度 | 功能等价、逻辑正确 |

## STEP 2: REVIEW RESULTS

### 处理方式
| 结果 | 操作 |
|------|------|
| 通过 | 准备上线 |
| 需修改 | 返回执行阶段 |
| 需重构 | 重新设计架构 |

## STEP 3: DEPLOYMENT CHECK

### 检查清单
- [ ] 编译通过
- [ ] 测试通过
- [ ] 性能达标
- [ ] 安全无风险
- [ ] 文档完整

**模板**: `templates/deployment_checklist.md`

## COMPLETION CHECK
- [ ] 审核已完成
- [ ] 问题已修复或记录
- [ ] 上线检查通过
- [ ] 交付产物已打包
