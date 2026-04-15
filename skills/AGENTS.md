# Skills Library

## OVERVIEW
代码迁移 7 阶段的技能定义。每个技能遵循三文件结构（AGENTS.md + SKILL.md + GUIDE.md）。

## STRUCTURE
```
skills/
├── preparation/         # 准备：克隆源码、加载知识
├── preprocessing/       # 预处理：代码分析、项目总结
├── task-splitting/      # 拆解：任务清单生成
├── architecture-design/ # 设计：Agent 架构
├── execution/           # 执行：代码转换
├── verification/        # 验证：质量检查
└── delivery/            # 交付：审核上线
```

## DEPENDENCY CHAIN
```
preparation → preprocessing → task-splitting → architecture-design → execution → verification → delivery
```

## SKILL METADATA

技能支持条件激活（`activation_conditions`）：
- source_platform: 源平台匹配
- target_platform: 目标平台匹配
- migration_type: 迁移类型
- requires_knowledge: 前置知识

详见: `spec/schemas/skill-schema.yaml`

## USAGE

1. 按阶段顺序进入对应目录
2. 阅读 SKILL.md 了解步骤
3. 阅读 GUIDE.md 获取指引
4. 确认 COMPLETION CHECK 后继续
