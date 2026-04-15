# Skills Library

## OVERVIEW
技能库，包含代码迁移 7 个阶段的技能定义。每个技能遵循三文件结构。

## STRUCTURE

```
skills/
├── AGENTS.md            # 本文件，技能索引
│
├── preparation/         # 准备阶段
│   ├── AGENTS.md
│   ├── SKILL.md
│   └── GUIDE.md
│
├── preprocessing/       # 预处理阶段
│   ├── AGENTS.md
│   ├── SKILL.md
│   └── GUIDE.md
│
├── task-splitting/      # 任务拆解
│   ├── AGENTS.md
│   ├── SKILL.md
│   └── GUIDE.md
│
├── architecture-design/ # 架构设计
│   ├── AGENTS.md
│   ├── SKILL.md
│   └── GUIDE.md
│
├── execution/           # 执行转换
│   ├── AGENTS.md
│   ├── SKILL.md
│   └── GUIDE.md
│
├── verification/        # 验证阶段
│   ├── AGENTS.md
│   ├── SKILL.md
│   └── GUIDE.md
│
└── delivery/            # 交付阶段
│   ├── AGENTS.md
│   ├── SKILL.md
│   └── GUIDE.md
```

## SKILL METADATA EXTENSIONS

### 条件激活元数据（新增）

每个技能的 YAML frontmatter 现在支持 `activation_conditions` 字段：

```yaml
---
name: skill-name
activation_conditions:
  source_platform: [android]           # 仅当源平台为 Android 时激活
  target_platform: [harmonyos]         # 仅当目标平台为 HarmonyOS 时激活
  migration_type: [full, incremental]  # 支持的迁移类型
  requires_knowledge: [android-sdk]    # 需要的前置知识
fallback_for:
  - when: "source_platform in [ios]"
    suggest: "use ios-to-harmony-migration instead"
---
```

**激活逻辑**:
```
if (all activation_conditions met) and
   (not in fallback_for list):
  activate skill
else:
  hide skill (suggest alternative if available)
```

**详见**: `spec/schemas/skill-schema.yaml`

## SKILLS INDEX

| Skill | 阶段 | 输入 | 输出 | 说明 |
|-------|------|------|------|------|
| preparation | 准备 | 仓库地址 | 源码+知识库 | 克隆仓库、加载知识、代码阅读 |
| preprocessing | 预处理 | 源码 | 项目总结 | AI 项目总结、人工预审核 |
| task-splitting | 拆解 | 项目总结 | 任务清单 | 架构迁移、逻辑迁移拆分 |
| architecture-design | 设计 | 任务清单 | Agent架构 | 多 Agent 架构、Skills 装载 |
| execution | 执行 | Agent架构 | 迁移代码 | 文件分析、代码生成、模块检查 |
| verification | 验证 | 迁移代码 | 验证报告 | 模块验证、集成检查 |
| delivery | 交付 | 验证报告 | 交付产物 | 人工审核、评审结果 |

## DEPENDENCIES

```
preparation → preprocessing → task-splitting → architecture-design → execution → verification → delivery
```

## WHERE TO LOOK

| 需求 | 位置 |
|------|------|
| 开始迁移 | `skills/preparation/SKILL.md` |
| 项目分析 | `skills/preprocessing/SKILL.md` |
| 任务规划 | `skills/task-splitting/SKILL.md` |
| 架构设计 | `skills/architecture-design/SKILL.md` |
| 代码转换 | `skills/execution/SKILL.md` |
| 结果验证 | `skills/verification/SKILL.md` |
| 项目交付 | `skills/delivery/SKILL.md` |

## USAGE

1. 按阶段顺序进入对应目录
2. 阅读 `AGENTS.md` 了解技能概况
3. 阅读 `SKILL.md` 了解执行步骤
4. 阅读 `GUIDE.md` 获取渐进式指引

## NOTES

- 每个技能独立可执行
- 前一阶段产出是后一阶段输入
- 可跳过已完成的阶段