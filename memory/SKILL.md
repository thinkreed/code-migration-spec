---
name: memory-system
description: "通用记忆系统技能，提供保存、检索、整合记忆的能力，支持跨会话持久化上下文"
compatibility: Any LLM/Agent
version: 1.0.0
tags: [memory, persistence, context, llm-agnostic]
metadata:
  domain: general
  memory_types: [user, feedback, project, reference]
  layers: [index, topic, session]
---
# 记忆系统技能

## 技能概述
提供跨会话的持久化记忆能力，包括保存记忆、检索记忆、整合记忆三个核心技能。

## 流程化操作指引

### 技能一：保存记忆 (save)

**触发时机**：
- 用户明确要求"记住 X"
- 了解用户角色/偏好/知识
- 收到工作方法反馈
- 发现项目上下文（非代码可派生）
- 发现外部资源链接

**执行步骤**：

1. **判断是否应该保存**

| 情况 | 是否保存 |
|------|----------|
| 用户说"记住这个" | ✅ 保存 |
| 发现用户偏好 | ✅ 保存（user 类型） |
| 收到工作方法反馈 | ✅ 保存（feedback 类型） |
| 发现项目约束 | ✅ 保存（project 类型） |
| 发现外部资源链接 | ✅ 保存（reference 类型） |
| 代码模式/约定 | ❌ 不保存（可从代码派生） |
| Git 历史 | ❌ 不保存（用 git 命令） |
| 调试方案 | ❌ 不保存（存代码中） |

2. **选择记忆类型**

| 类型 | 判断条件 | 模板 |
|------|----------|------|
| user | 关于用户的信息 | `templates/user_template.md` |
| feedback | 工作方法指导 | `templates/feedback_template.md` |
| project | 项目上下文 | `templates/project_template.md` |
| reference | 外部资源链接 | `templates/reference_template.md` |

3. **创建记忆文件**
- 使用对应模板
- 文件命名：`<type>_<主题>.md`
- 存入目录：`memory/<type>/`

4. **更新索引文件**
- 在 `memory/MEMORY.md` 添加单行指针
- 格式：`- [标题](文件路径) — 一行钩子描述`
- 确保不超过 200 行 / 25KB

5. **通知用户**
- 告知已保存记忆及其类型

### 技能二：检索记忆 (recall)

**触发时机**：
- Agent 判断需要上下文支持时
- 用户询问过往信息时

**执行步骤**：

1. **检查 LRU 缓存**
   - 缓存键: `(memory, type, topic, date)`
   - 命中 → 直接返回（热路径 ~1ms）
   - 未命中 → 继续步骤 2

2. **验证磁盘快照**
   - 读取 `.cache/snapshots/memory_index.json`
   - 对比 mtime + size
   - 有效 → 加载快照并写入 LRU
   - 失效 → 继续步骤 3

3. **读取索引文件**（冷路径）
   - 读取 `memory/MEMORY.md`
   - 解析所有记忆指针
   - 更新磁盘快照
   - 写入 LRU 缓存

4. **判断相关性**
   - 根据当前查询选择相关记忆
   - 最多选择 5 个最相关的记忆

5. **加载主题文件**
   - 读取选中的记忆文件
   - 同样检查 LRU/磁盘快照

6. **User Message 注入** ⭐
   - **关键**：记忆内容作为 User Message 注入，不修改 System Prompt
   - 格式:
     ```
     [SYSTEM: 以下是相关记忆内容...]
     
     ## 记忆: [标题]
     (记忆内容)
     
     来源: [文件路径]
     ```
   - 优势: 保护 Prompt Cache，降低成本 90%+

7. **格式化输出**
   - 展示记忆内容
   - 标注来源文件

### 技能三：整合记忆 (consolidate)

**触发时机**：
- 距上次整合 ≥ 24 小时
- 新会话数 ≥ 5

**执行步骤**：

**Phase 1 — Orient（定向）**
- 列出 memory 目录
- 读取 MEMORY.md
- 浏览现有记忆文件

**Phase 2 — Gather（收集）**
- grep 搜索会话记录
- 检测过时/矛盾记忆
- 识别新模式

**Phase 3 — Consolidate（整合）**
- 合并重复记忆
- 更新过时记忆
- 创建新记忆文件
- 相对日期转为绝对日期
- 删除矛盾内容

**Phase 4 — Prune（修剪）**
- 更新 MEMORY.md
- 保持 < 200 行 / 25KB
- 移除过时指针
- 降级冗长条目

## 资源引用

| 模板 | 路径 | 用途 |
|------|------|------|
| user | `templates/user_template.md` | 用户记忆模板 |
| feedback | `templates/feedback_template.md` | 反馈记忆模板 |
| project | `templates/project_template.md` | 项目记忆模板 |
| reference | `templates/reference_template.md` | 参考记忆模板 |

## 注意事项

### 保存原则
- 不保存可从代码派生的信息
- 记忆内容应简洁，避免冗长

### 索引原则
- MEMORY.md 保持 < 200 行 / 25KB
- 索引条目控制在 150 字符内

### 整合原则
- 相对日期转为绝对日期
- 定期执行 consolidate 保持健康
- 合并重复、删除过时

---

## 缓存实现细节 (Cache Implementation)

### LRU 内存缓存

**缓存结构**:
```
LRU Cache (OrderedDict):
  Key: (memory_dir, type, topic, timestamp)
  Value: 解析后的记忆内容
  Max Size: 50 条目
  淘汰策略: Least Recently Used
```

**操作**:
```
get(key):
  if key in cache:
    move_to_end(key)  # 标记为最近使用
    return cache[key]
  return None  # 未命中

put(key, value):
  if key in cache:
    move_to_end(key)
  elif len(cache) >= 50:
    popitem(last=False)  # 淘汰最久未使用
  cache[key] = value
```

### 磁盘快照

**快照位置**: `.cache/snapshots/memory_index.json`

**快照格式**:
```json
{
  "manifest": {
    "generated_at": "2026-04-15T10:30:00Z",
    "version": "1.0.0"
  },
  "files": {
    "memory/MEMORY.md": {
      "mtime": "2026-04-15T08:00:00Z",
      "size": 4096
    },
    "memory/project/context.md": {
      "mtime": "2026-04-14T15:30:00Z",
      "size": 2048
    }
  },
  "index": {
    "entries": [...]
  }
}
```

**验证逻辑**:
```
validate_snapshot():
  for each file in snapshot:
    current_mtime = get_mtime(file)
    current_size = get_size(file)
    if current_mtime != snapshot[file].mtime or \
       current_size != snapshot[file].size:
      return False  # 快照失效
  return True  # 快照有效
```

**TTL 策略**:
| 缓存类型 | TTL | 清除条件 |
|---------|-----|---------|
| 记忆索引 | 24 小时 | 超时或文件变化 |
| 知识索引 | 24 小时 | 超时或文件变化 |

### 缓存键设计

**记忆缓存键**:
```
key = (
  memory_dir="memory",
  type="project",           # user/feedback/project/reference
  topic="android-harmony",  # 主题标识
  date="2026-04-15"         # 日期（用于 TTL）
)
```

**知识缓存键**:
```
key = (
  knowledge_dir="knowledge",
  platform="android",
  migration_type="full",
  date="2026-04-15"
)
```

---

## 自动改进机制 (Auto-Patch)

### 触发条件

当以下情况发生时，**必须**自动更新知识：

| 触发场景 | 条件 | 动作 |
|---------|------|------|
| 知识过时 | 发现知识中的命令/方法已过时 | 即时 patch 更新 |
| 缺少步骤 | 知识缺少关键步骤导致迁移失败 | 补充缺失内容 |
| 新差异 | 发现新的平台差异未覆盖 | 创建新章节 |

### Patch 流程

**Step 1: 识别过时内容**

```
old_string = "过时的内容（从知识中定位）"
new_string = "更新后的内容"
```

**Step 2: 模糊匹配定位**

由于 LLM 回忆时格式可能有差异，使用模糊匹配：

```
fuzzy_match(old_string, content):
  # 允许以下差异：
  # - 空格/缩进差异
  # - 换行符差异
  # - 标点符号差异
  # - 大小写差异（部分）
  
  if exact_match(old_string, content):
    return position
  
  normalized_old = normalize(old_string)
  normalized_content = normalize(content)
  
  if fuzzy_match(normalized_old, normalized_content, threshold=0.85):
    return position
  
  return None  # 未找到
```

**Step 3: 原子写入**

```
patch_file(file_path, old_string, new_string):
  # 1. 读取原文件
  content = read(file_path)
  
  # 2. 模糊匹配定位
  position = fuzzy_match(old_string, content)
  if position is None:
    raise Error("无法定位要修改的内容")
  
  # 3. 创建备份
  backup_path = file_path + ".backup." + timestamp()
  copy(file_path, backup_path)
  
  # 4. 替换内容
  new_content = content.replace(old_string, new_string, count=1)
  
  # 5. 原子写入（先写临时文件，再重命名）
  temp_path = file_path + ".tmp"
  write(temp_path, new_content)
  rename(temp_path, file_path)
  
  # 6. 清除备份（成功后）
  remove(backup_path)
```

**Step 4: 更新索引**

```
更新 memory/MEMORY.md（如有必要）
更新 .cache/snapshots/（清除相关快照）
```

### 备份策略

```
备份位置: <原文件>.backup.<timestamp>
保留时间: 7 天
自动清理: consolidate 时清理旧备份
```

### 安全验证

在 patch 前检查：
- [ ] new_string 是否包含恶意代码？
- [ ] old_string 是否唯一匹配？（避免误替换）
- [ ] 替换后文件格式是否有效？（YAML frontmatter 完整）
- [ ] 是否已创建备份？

### 回滚机制

如果 patch 后发现问题：
```
1. 从备份恢复
   rename(file_path + ".backup.<timestamp>", file_path)

2. 清除快照（强制下次重新扫描）
   remove(".cache/snapshots/memory_index.json")

3. 记录失败日志
   记录到 memory/.patches/failed/<timestamp>.md
```

---

## User Message 注入策略 ⭐

### 核心原则

**System Prompt 保持精简稳定**，记忆内容作为 **User Message** 注入。

### 为什么？

| 维度 | System Prompt 注入 | User Message 注入 |
|------|-------------------|-------------------|
| Prompt Cache | 每次修改都失效 | 持续有效 |
| Token 成本 | 线性增长 | 按需加载 |
| 多轮对话 | 成本高昂 | 成本降低 90%+ |
| 灵活性 | 修改困难 | 灵活注入 |

### 注入流程

```
1. Agent 判断需要记忆上下文
   ↓
2. 调用: memory_recall(type="project", topic="migration-context")
   ↓
3. 系统检查缓存
   - LRU 命中 → 直接返回
   - 磁盘快照有效 → 加载快照
   - 都未命中 → 重新扫描
   ↓
4. 读取相关记忆文件
   ↓
5. 格式化为 User Message:
   
   [SYSTEM: 以下是相关记忆内容，供本次对话参考...]
   
   ## 记忆: Android-Harmony 迁移上下文
   (记忆内容)
   
   来源: memory/project/android-harmony-context.md
   类型: project
   最后更新: 2026-04-15
   
   ↓
6. User Message 注入上下文
   ↓
7. Agent 基于完整上下文生成回答
```

### 注入格式模板

```markdown
[SYSTEM: 记忆系统提供以下上下文供参考...]

---
## 📝 记忆: {{title}}

{{memory_content}}

**来源**: {{file_path}}
**类型**: {{type}}
**标签**: {{tags}}
**最后更新**: {{last_modified}}
---

（以上记忆作为本次对话的参考上下文）
```

### System Prompt 声明

System Prompt 中只需声明：
```
当前项目为 code-migration-spec。
如需记忆上下文，请调用 memory_recall() 技能。
记忆将作为 User Message 注入，不影响 Prompt Cache。
```

### 性能收益

| 场景 | System Prompt 注入 | User Message 注入 | 收益 |
|------|-------------------|-------------------|------|
| 10 个记忆 (5KB) | 5000 tokens/轮 | 5000 tokens (仅首次) | 第 2-N 轮节省 90% |
| 50 轮对话 | 250,000 tokens | 5000 + 49*100 tokens | 节省 ~98% |
| API 成本 | $0.625 | $0.015 | 降低 97.6% |