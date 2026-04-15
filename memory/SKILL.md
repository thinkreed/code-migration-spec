# Memory Skill

## OVERVIEW
记忆系统操作：save / recall / consolidate。

**核心原则**: 记忆作为 User Message 注入，不修改 System Prompt。

## OPERATION: SAVE

### 何时保存
- 会话结束时
- 用户明确要求时
- 发现重要新信息时

### 何时不保存
- ❌ 可从代码派生的信息
- ❌ Git 历史信息
- ❌ 临时调试方案
- ❌ 重复的已有记忆

### 保存流程
```
判断类型 → 选择模板 → 填写内容 → 写入文件 → 更新索引
```

**记忆类型**:
| 类型 | 用途 | 目录 |
|------|------|------|
| user | 用户偏好、角色 | `memory/user/` |
| feedback | 工作指导 | `memory/feedback/` |
| project | 项目上下文 | `memory/project/` |
| reference | 外部资源 | `memory/reference/` |

**模板**: `memory/templates/`

### 格式要求
```markdown
---
name: 记忆标题
type: user|feedback|project|reference
created: YYYY-MM-DD
tags: [标签1, 标签2]
---

# 记忆标题

内容...
```

**限制**: MEMORY.md 不超过 200 行 / 25KB

## OPERATION: RECALL

### 何时检索
- 需要用户偏好时
- 需要项目上下文时
- 需要外部资源引用时

### 检索流程
```
读取 MEMORY.md → 匹配主题 → 加载文件 → 注入 User Message
```

### 注入示例
```
User: "帮我迁移 Android Activity 到 HarmonyOS"

Agent:
  1. 识别需要项目上下文
  2. 检索: memory_recall(type="project", topic="android-harmonyos")
  3. 系统加载: memory/project/android-harmonyos-context.md
  4. 作为 User Message 注入
```

## OPERATION: CONSOLIDATE

### 何时整合
- ≥24 小时未整合
- ≥5 个新会话
- MEMORY.md 接近限制时

### 整合操作
```
扫描记忆 → 识别重复 → 合并优化 → 删除过时 → 更新索引
```

### 整合规则
- 合并重复内容
- 删除过时信息
- 更新日期标记
- 保持索引简洁

## INJECTION STRATEGY

### ✅ 正确做法
```
System Prompt: 保持精简（< 100 tokens）
记忆注入: 作为 User Message 按需加载
优势: Prompt Cache 命中率 > 90%
```

### ❌ 错误做法
```
System Prompt: 包含完整 MEMORY.md 内容
问题: 随记忆增长而膨胀，破坏 Prompt Caching
```

## CACHE OPTIMIZATION

### 索引缓存
- 缓存 MEMORY.md 解析结果
- TTL: 文件变化时失效
- 位置: `.cache/memory_index.json`

### 知识缓存
- 按需缓存大文件
- TTL: 24 小时
- 缓存键: `(type, topic, timestamp)`

## QUICK REFERENCE

| 操作 | 触发 | 位置 |
|------|------|------|
| 保存 | 会话结束/用户请求 | 本节 SAVE |
| 检索 | 需要上下文 | 本节 RECALL |
| 整合 | 定期执行 | 本节 CONSOLIDATE |
| 索引 | 查看已有记忆 | `memory/memory/MEMORY.md` |
| 模板 | 新建记忆 | `memory/templates/` |
