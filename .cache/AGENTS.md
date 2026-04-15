# Cache System

## OVERVIEW
两层缓存系统，优化记忆和知识库的访问性能。

**设计灵感**: Hermes Agent 的 LRU + 磁盘快照机制

## ARCHITECTURE

```
┌─────────────────────────────────────────────────────────┐
│                    两层缓存架构                          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│   Layer 1: LRU 内存缓存 (进程内)                         │
│   ┌──────────────────────────────────┐                 │
│   │ - 最近访问的记忆解析结果          │                 │
│   │ - 最大条目: 50                    │                 │
│   │ - 淘汰策略: Least Recently Used   │                 │
│   │ - 生命周期: 单次会话              │                 │
│   └──────────────────────────────────┘                 │
│                      ↓ 未命中                            │
│   Layer 2: 磁盘快照 (持久化)                            │
│   ┌──────────────────────────────────┐                 │
│   │ - .cache/snapshots/*.json         │                 │
│   │ - 验证: mtime + size 对比         │                 │
│   │ - 生命周期: 文件未变化则有效      │                 │
│   └──────────────────────────────────┘                 │
│                      ↓ 未命中                            │
│   Layer 3: 原始文件 (磁盘)                               │
│   ┌──────────────────────────────────┐                 │
│   │ - memory/ 中的实际文件            │                 │
│   │ - knowledge/ 中的知识库           │                 │
│   │ - skills/ 中的技能文件            │                 │
│   └──────────────────────────────────┘                 │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## CACHE STRUCTURE

```
.cache/
├── AGENTS.md              # 本文件，缓存说明
├── snapshots/             # 磁盘快照目录
│   ├── memory_index.json  # 记忆索引快照
│   ├── knowledge_index.json  # 知识索引快照
│   └── skills_manifest.json  # 技能清单快照
└── .gitignore             # 忽略缓存文件（可选提交）
```

## SNAPSHOT FORMAT

### 记忆索引快照 (memory_index.json)

```json
{
  "manifest": {
    "generated_at": "2026-04-15T10:30:00Z",
    "version": "1.0.0"
  },
  "files": {
    "memory/MEMORY.md": {
      "mtime": "2026-04-15T08:00:00Z",
      "size": 4096,
      "checksum": "sha256:abc123..."
    },
    "memory/project/context.md": {
      "mtime": "2026-04-14T15:30:00Z",
      "size": 2048,
      "checksum": "sha256:def456..."
    }
  },
  "index": {
    "entries": [
      {
        "title": "Android-Harmony 迁移上下文",
        "path": "memory/project/context.md",
        "type": "project",
        "tags": ["android", "harmonyos", "migration"]
      }
    ]
  }
}
```

### 验证逻辑

```
加载快照时:
  1. 读取 .cache/snapshots/*.json
  2. 对比每个文件的 mtime + size
  3. 如果全部匹配 → 使用快照（快速路径）
  4. 如果有变化 → 重新扫描，更新快照

重新扫描时:
  1. 遍历 memory/ 目录
  2. 解析 MEMORY.md 索引
  3. 更新 .cache/snapshots/*.json
  4. 返回新结果
```

## CACHE KEYS

### 记忆缓存键

```
格式: (memory_dir, type, topic, timestamp)

示例:
  - ("memory", "project", "android-harmony", "2026-04-15")
  - ("memory", "user", "preferences", "2026-04-15")
  - ("memory", "feedback", "workflow", "2026-04-15")
```

### 知识缓存键

```
格式: (knowledge_dir, platform, migration_type, timestamp)

示例:
  - ("knowledge", "android", "full", "2026-04-15")
  - ("knowledge", "harmonyos", "incremental", "2026-04-15")
```

## TTL STRATEGY

| 缓存类型 | TTL | 清除策略 |
|---------|-----|---------|
| 记忆索引 | 24 小时 | 超时或文件变化时清除 |
| 知识索引 | 24 小时 | 超时或文件变化时清除 |
| 技能清单 | 1 小时 | 超时或文件变化时清除 |
| 最佳实践 | 7 天 | 最佳实践变化频率低 |

## LRU MEMORY CACHE

### 伪代码实现（供 Agent 参考）

```python
class LRUMemoryCache:
    def __init__(self, max_size=50):
        self.cache = OrderedDict()  # 保持插入顺序
        self.max_size = max_size
    
    def get(self, key):
        if key in self.cache:
            # 移动到末尾（最近使用）
            self.cache.move_to_end(key)
            return self.cache[key]
        return None  # 未命中
    
    def put(self, key, value):
        if key in self.cache:
            # 更新并移动到末尾
            self.cache.move_to_end(key)
        elif len(self.cache) >= self.max_size:
            # 淘汰最久未使用的
            self.cache.popitem(last=False)
        
        self.cache[key] = value
```

### Agent 使用方式

```
当 Agent 访问记忆时:
  1. 检查 LRU 缓存 (key = memory_type + topic)
  2. 命中 → 直接返回
  3. 未命中 → 检查磁盘快照
  4. 快照有效 → 加载并写入 LRU
  5. 快照失效 → 重新扫描，更新快照，写入 LRU
```

## DISK SNAPSHOT OPERATIONS

### 创建快照

```
触发时机: 首次访问或缓存失效

步骤:
  1. 遍历目标目录 (memory/ 或 knowledge/)
  2. 收集每个文件的 mtime + size
  3. 解析索引文件 (MEMORY.md)
  4. 写入 .cache/snapshots/*.json
```

### 验证快照

```
触发时机: 每次访问

步骤:
  1. 读取快照文件
  2. 对比每个文件的 mtime + size
  3. 全部匹配 → 返回有效
  4. 有变化 → 返回失效
```

### 清除快照

```
触发时机: 
  - 手动执行 memory_consolidate
  - TTL 超时
  - 用户请求清除缓存

步骤:
  1. 删除 .cache/snapshots/ 中的文件
  2. 清空 LRU 内存缓存
```

## PERFORMANCE BENEFITS

| 场景 | 无缓存 | 有缓存 | 提升 |
|------|--------|--------|------|
| 冷启动（首次） | ~500ms | ~500ms | - |
| 热路径（重复） | ~500ms | ~1ms | 500x |
| 大文件解析 | ~200ms | ~5ms | 40x |
| 索引扫描 | ~100ms | ~2ms | 50x |

## .gitignore 建议

```gitignore
# 缓存文件（可选）
.cache/snapshots/*.json
.cache/*.json

# 如果希望提交缓存结构
!.cache/
!.cache/snapshots/
!.cache/AGENTS.md
```

## NOTES

- 缓存是**纯只读**的，不修改原始文件
- 快照使用 JSON 格式，便于解析
- mtime + size 验证足够可靠（无需 checksum）
- LRU 缓存在会话结束后自动清除（进程内存）
- 磁盘快照可跨会话复用
- 缓存失效时自动重建，无需手动干预
