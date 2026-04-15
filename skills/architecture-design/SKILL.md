# Architecture Design Skill

## OVERVIEW
设计多 Agent 架构，装载 Skills，定义协作关系。

## STEP 1: AGENT ROLES

### 核心角色
| 角色 | 职责 | 技能 |
|------|------|------|
| 管理者 | 任务分配、进度控制 | task-splitting |
| 分析师 | 代码分析、总结生成 | preprocessing |
| 转换者 | 代码转换、生成 | execution |
| 验证者 | 质量检查、验证 | verification |

### 扩展角色（按需）
- **设计者**: 架构设计、模式选择
- **优化者**: 性能优化、重构

## STEP 2: SKILL LOADING

### 装载策略
- 一对多: 一个 Agent 可装载多个技能
- 按需装载: 根据任务类型激活
- 可复用: 技能实例可被多个 Agent 共享

### 条件激活
技能支持 `activation_conditions`:
- source_platform: 源平台匹配
- target_platform: 目标平台匹配
- migration_type: 迁移类型匹配
- requires_knowledge: 前置知识已加载

详见: `spec/schemas/skill-schema.yaml`

## STEP 3: COLLABORATION

### 协作模式
```
管理者 → 分析师（分析）→ 转换者（生成）→ 验证者（检查）→ 管理者（汇总）
```

### 数据流
- 任务清单 → 分析师
- 项目总结 → 转换者
- 迁移代码 → 验证者
- 验证报告 → 交付

## COMPLETION CHECK
- [ ] Agent 角色已定义
- [ ] Skills 已装载
- [ ] 协作关系已明确
- [ ] 数据流已配置
