# Memory System

## OVERVIEW
通用记忆系统，LLM/框架无关。支持跨会话持久化上下文。

**核心设计原则**: System Prompt 保持精简稳定，记忆作为 User Message 注入。

## ARCHITECTURE

```
┌───────────────────────────────────────────────────────┐
│ System Prompt (始终精简，支持 Prompt Caching)          │
│ - 仅包含: "当前项目为 code-migration-spec"             │
│ - 记忆访问: "如需记忆请调用 memory_recall()"           │
└───────────────────────────────────────────────────────┘
                    ↓
┌───────────────────────────────────────────────────────┐
│ 第一层：MEMORY.md（索引文件，按需读取）                 │
│ - 角色：单行指针索引                                  │
│ - 限制：200 行 / 25KB                                 │
│ - 格式：- [标题](文件.md) — 一行钩子描述               │
│ - 加载：仅在 Agent 主动检索时读取                      │
└───────────────────────────────────────────────────────┘
                    ↓ 按需加载
┌───────────────────────────────────────────────────────┐
│ 第二层：主题文件 *.md（按需加载）                      │
│ - 角色：按主题组织的详细记忆                          │
│ - 格式：YAML frontmatter + Markdown 内容              │
│ - 分类：user / feedback / project / reference         │
│ - 加载：作为 User Message 注入，不修改 System Prompt   │
└───────────────────────────────────────────────────────┘
                    ↓ 仅搜索不读取
┌───────────────────────────────────────────────────────┐
│ 第三层：会话记录（仅 grep 搜索）                       │
│ - 角色：原始对话历史                                  │
│ - 访问：从不完全读取，仅搜索特定术语                   │
└───────────────────────────────────────────────────────┘
```

## MEMORY INJECTION STRATEGY ⭐

### 当前做法（❌ 已废弃）
```
System Prompt 中始终包含 MEMORY.md 内容
问题: 
  - System Prompt 随记忆增长而膨胀
  - 破坏 Prompt Caching（每次修改都失效）
  - API 成本随记忆量线性增长
```

### 改进做法（✅ 采用）
```
System Prompt: 保持精简，仅声明能力
  "当前项目为 code-migration-spec，如需记忆请调用 memory_recall()"

记忆注入: 作为 User Message 注入
  1. Agent 判断是否需要记忆
  2. 调用: memory_recall(type="project", topic="migration-context")
  3. 返回的记忆内容作为 User Message 注入上下文
  4. System Prompt 不被修改，Prompt Cache 持续生效

优势:
  ✅ System Prompt 始终 < 100 tokens
  ✅ Prompt Cache 命中率 > 90%
  ✅ 多轮对话成本降低 90%+
  ✅ 记忆加载按需，不浪费上下文
```

### 注入流程示例

```
User: "帮我把 Android Activity 迁移到 HarmonyOS UIAbility"

Agent 内部流程:
  1. 识别需要迁移上下文
  2. 调用: memory_recall(type="project", topic="android-harmony-migration")
  3. 系统读取: memory/project/android-harmony-context.md
  4. 注入为 User Message:
  
     [SYSTEM: 以下是相关迁移上下文...]
     (记忆内容)
  
  5. Agent 基于完整上下文生成回答
```

## MEMORY TYPES

| 类型 | 用途 | 目录 | 示例 |
|------|------|------|------|
| **user** | 用户角色、偏好、知识 | `memory/user/` | 用户偏好函数式编程 |
| **feedback** | 应做/不做的工作指导 | `memory/feedback/` | 避免过度注释 |
| **project** | 项目上下文、目标、约束 | `memory/project/` | 使用 monorepo 结构 |
| **reference** | 外部系统和资源指针 | `memory/reference/` | API 文档位于某网址 |

## OPERATIONS

| 操作 | 说明 | 触发时机 | 注入方式 |
|------|------|----------|----------|
| **save** | 保存新记忆 | 会话结束 / 用户请求 | 写入文件 |
| **recall** | 检索相关记忆 | Agent 主动调用 | User Message 注入 |
| **consolidate** | 整合优化记忆 | ≥24h + ≥5会话 | 批量优化 |

## STRUCTURE

```
memory/
├── AGENTS.md        # 本文件，系统入口
├── SKILL.md         # 记忆技能定义
├── GUIDE.md         # 记忆使用引导
├── CONTEXT.md       # 精简上下文声明（可选）
│
├── memory/          # 存储目录
│   ├── MEMORY.md    # 第一层：索引文件
│   ├── user/        # user 类型记忆
│   ├── feedback/    # feedback 类型记忆
│   ├── project/     # project 类型记忆
│   ├── reference/   # reference 类型记忆
│   └── sessions/    # 会话记录（第三层）
│
└── templates/       # 记忆模板
    ├── user_template.md
    ├── feedback_template.md
    ├── project_template.md
    └── reference_template.md
```

## WHERE TO LOOK

| 任务 | 文件 |
|------|------|
| 执行步骤 | `SKILL.md` |
| 渐进指引 | `GUIDE.md` |
| 记忆索引 | `memory/MEMORY.md` |
| 上下文声明 | `CONTEXT.md` |
| 模板文件 | `templates/` |

## USAGE

1. **保存记忆**：遵循 `SKILL.md` 的 save 流程
2. **检索记忆**：遵循 `SKILL.md` 的 recall 流程（User Message 注入）
3. **整合记忆**：定期执行 consolidate

## CACHE OPTIMIZATION

### 索引缓存
- 内存缓存: 最近访问的 MEMORY.md 解析结果
- 磁盘快照: 存储在 `.cache/memory_index.json`
- 验证策略: 对比 mtime + size，变化时重新扫描

### 知识缓存
- 按需缓存 `memory/` 中的大文件
- TTL 策略: 24小时或手动清除
- 缓存键: `(memory_dir, type, topic, timestamp)`

详见: `SKILL.md` 中的缓存实现章节

## NOTES

- ⭐ **MEMORY.md 是索引文件，不是记忆本身**
- ⭐ **记忆作为 User Message 注入，不修改 System Prompt**
- 不保存可从代码派生的信息
- 相对日期转为绝对日期
- 定期执行 consolidate 保持健康
- 使用缓存优化频繁访问的路径
