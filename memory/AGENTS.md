# Memory System

## OVERVIEW
通用记忆系统，支持跨会话持久化上下文。

**核心原则**: System Prompt 保持精简，记忆作为 User Message 注入。

## ARCHITECTURE

```
System Prompt (< 100 tokens)
        ↓
第一层：MEMORY.md（索引，≤200行）
        ↓ 按需加载
第二层：主题文件 *.md（User Message 注入）
        ↓ 仅搜索
第三层：会话记录（grep 搜索）
```

## MEMORY TYPES

| 类型 | 用途 | 目录 |
|------|------|------|
| user | 用户偏好 | `memory/user/` |
| feedback | 工作指导 | `memory/feedback/` |
| project | 项目上下文 | `memory/project/` |
| reference | 外部资源 | `memory/reference/` |

## OPERATIONS

| 操作 | 说明 | 详见 |
|------|------|------|
| save | 保存新记忆 | `SKILL.md` → SAVE |
| recall | 检索相关记忆 | `SKILL.md` → RECALL |
| consolidate | 整合优化记忆 | `SKILL.md` → CONSOLIDATE |

## STRUCTURE
```
memory/
├── AGENTS.md        # 本文件
├── SKILL.md         # 操作技能
├── GUIDE.md         # 快速指引
├── memory/          # 存储目录
│   ├── MEMORY.md    # 索引文件
│   ├── user/        # 用户记忆
│   ├── feedback/    # 反馈记忆
│   ├── project/     # 项目记忆
│   ├── reference/   # 参考记忆
│   └── sessions/    # 会话记录
└── templates/       # 记忆模板
```

## BENEFITS

✅ System Prompt < 100 tokens  
✅ Prompt Cache 命中率 > 90%  
✅ 多轮对话成本降低 90%+  

详见: `memory/SKILL.md`
