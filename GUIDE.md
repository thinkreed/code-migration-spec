# Code Migration Guide

## OVERVIEW
7 阶段迁移流程的渐进式指引。

## MIGRATION FLOW

```
准备 → 预处理 → 拆解 → 设计 → 执行 → 验证 → 交付
```

| 阶段 | 何时执行 | 关键产出 | 技能目录 |
|------|----------|----------|----------|
| 准备 | 开始迁移前 | 源码+知识库 | `skills/preparation/` |
| 预处理 | 获取源码后 | 项目总结 | `skills/preprocessing/` |
| 拆解 | 分析完成后 | 任务清单 | `skills/task-splitting/` |
| 设计 | 任务明确后 | Agent架构 | `skills/architecture-design/` |
| 执行 | 架构确定后 | 迁移代码 | `skills/execution/` |
| 验证 | 代码完成后 | 验证报告 | `skills/verification/` |
| 交付 | 验证通过后 | 交付产物 | `skills/delivery/` |

## STAGE QUICK REF

每个阶段遵循相同模式：
1. 阅读 `SKILL.md` 了解执行步骤
2. 阅读 `GUIDE.md` 获取快速指引
3. 确认 COMPLETION CHECK 所有项
4. 进入下一阶段

## MEMORY SYSTEM

### 快速操作
| 操作 | 触发 | 详见 |
|------|------|------|
| 保存 | 会话结束/用户请求 | `memory/SKILL.md` → SAVE |
| 检索 | 需要上下文 | `memory/SKILL.md` → RECALL |
| 整合 | 定期执行 | `memory/SKILL.md` → CONSOLIDATE |

### 记忆类型
- **user**: 用户偏好
- **feedback**: 工作指导
- **project**: 项目上下文
- **reference**: 外部资源

详见: `memory/AGENTS.md`

## KNOWLEDGE BASE

### 结构
| 目录 | 内容 |
|------|------|
| `knowledge/platforms/` | 平台映射（Android→HarmonyOS） |
| `knowledge/languages/` | 语言映射（Java→Kotlin） |
| `knowledge/frameworks/` | 框架映射（React→Vue） |
| `knowledge/best_practices/` | 最佳实践 |

### 添加知识
1. 在对应目录创建文件
2. 遵循 `knowledge/AGENTS.md` 格式
3. 定义映射规则和示例

## TEMPLATES

| 模板 | 阶段 | 用途 |
|------|------|------|
| `project_summary.md` | 预处理 | 项目总结 |
| `task_template.md` | 拆解 | 任务清单 |
| `agent_config_template.yaml` | 设计 | Agent配置 |
| `security_checklist.md` | 验证 | 安全检查 |
| `review_template.md` | 交付 | 审核报告 |

详见: `templates/AGENTS.md`

## FAQ

**Q: 可以跳过某个阶段吗？**  
A: 不建议。每个阶段产出是下一阶段输入。如产出已存在可直接使用。

**Q: 知识库没有需要的映射怎么办？**  
A: 补充 `knowledge/` 目录，遵循格式创建。

**Q: 记忆太多索引过长怎么办？**  
A: 执行 consolidate 整合，合并重复、删除过时。
