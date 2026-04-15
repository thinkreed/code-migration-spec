# Code Migration Spec

## OVERVIEW
通用代码迁移规范，LLM/框架无关。Agent 读取此文件即可理解并执行迁移。

## ARCHITECTURE

```
code-migration-spec/
├── AGENTS.md           # 项目总入口（本文件）
├── SKILL.md            # 规范技能定义
├── GUIDE.md            # 渐进式使用引导
├── spec/               # 规范定义（Schema）
├── skills/             # 技能库（7 阶段）
├── knowledge/          # 迁移知识库
├── memory/             # 记忆系统
├── templates/          # 输出模板库
└── docs/               # 设计文档
```

## 7-STAGE FLOW

```
准备 → 预处理 → 拆解 → 设计 → 执行 → 验证 → 交付
```

详见: `GUIDE.md`

## WHERE TO LOOK

| 需求 | 位置 |
|------|------|
| 执行迁移 | `GUIDE.md` + `skills/` |
| 操作记忆 | `memory/AGENTS.md` |
| 查询知识 | `knowledge/AGENTS.md` |
| 使用模板 | `templates/AGENTS.md` |
| 验证格式 | `spec/AGENTS.md` |

## CONVENTIONS

- **格式**: Markdown + YAML frontmatter
- **三文件结构**: AGENTS.md + SKILL.md + GUIDE.md
- **LLM 无关**: 纯文本，任何 LLM 可读
- **记忆分层**: 索引 → 主题 → 会话

## ANTI-PATTERNS

- ❌ 在 AGENTS.md 写执行细节（放 SKILL.md）
- ❌ 保存可从代码派生的记忆
- ❌ 完全读取会话记录（仅 grep）
- ❌ MEMORY.md 超过 200 行

## NOTES

- 7 阶段按序执行，可跳过已完成
- knowledge/ 可按需扩展
- memory/ 支持跨会话复用
