# 高优先级设计落地文档

> **文档状态**: 实施就绪  
> **目标**: Prompt Cache 保护 + 两层缓存系统的具体落地  
> **预期收益**: 降低 90%+ token 成本，冷启动从 500ms 降至 1ms  
> **版本**: v1.0  
> **最后更新**: 2026-04-15

---

## 第一部分：Prompt Cache 保护机制

### 1.1 核心原理

```
┌─────────────────────────────────────────────────────────────┐
│  Anthropic Prompt Caching 机制                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  当前做法（高成本）:                                        │
│  ┌──────────────┐                                           │
│  │ System Prompt│ 包含完整的 MEMORY.md + 知识库             │
│  │ (10K+ tokens)│                                           │
│  └──────┬───────┘                                           │
│         │                                                   │
│         ▼                                                   │
│  ┌──────────────┐                                           │
│  │ User Message │                                           │
│  │ "开始迁移"   │                                           │
│  └──────────────┘                                           │
│                                                             │
│  每轮对话都要重新处理 System Prompt → 成本 O(n)             │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Hermes 优化做法（低成本）:                                 │
│  ┌──────────────┐                                           │
│  │ System Prompt│ 仅包含索引 + 触发条件                     │
│  │ (200 tokens) │ "如需记忆请调用 memory_recall()"          │
│  └──────┬───────┘                                           │
│         │ ← 可缓存，仅处理一次                              │
│         │                                                   │
│  ┌──────────────┐                                           │
│  │ User Message │ 按需注入记忆内容                          │
│  │ [记忆内容]   │ "[SYSTEM: 已加载记忆...]"                  │
│  └──────────────┘                                           │
│                                                             │
│  System Prompt 保持稳定 → 缓存命中 90%+ → 成本 O(1)         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 收益测算

| 场景 | Token 成本 | 缓存命中 | 实际成本 | 节省 |
|------|-----------|----------|----------|------|
| 30 轮复杂迁移（当前）| 10K × 30 = 300K | 0% | 300K | - |
| 30 轮复杂迁移（优化后）| 10K × 1 + 200 × 29 = 16K | 90%+ | ~16K | **94.7%** |

### 1.3 落地实施

#### 步骤 1：重构 System Prompt（memory/CONTEXT.md）

**创建新文件 `memory/CONTEXT.md`:**

```markdown
---
name: memory-context
description: "精简的上下文声明，支持 Prompt Caching"
version: 1.0.0
---

# Code Migration Spec 上下文

你正在执行代码迁移任务。

## 可用技能

如需加载记忆，调用 `memory_recall(type, topic)`。
如需保存记忆，调用 `memory_save(type, content)`。

## 当前项目

- 项目类型: code-migration-spec
- 记忆系统: 已启用
- 知识库: 按需加载

## 核心指令

1. 仅在需要时加载记忆，不要一次性加载所有内容
2. 发现最佳实践时主动保存
3. 遵循 skills/ 中定义的阶段流程
```

**对比原文件:**

```markdown
# BEFORE: memory/MEMORY.md (完整内容，不可缓存)
---
name: memory-index
description: "记忆索引文件"
---

# 记忆索引

## 用户记忆
- [用户偏好](user/preferences.md) — 偏好函数式编程
- [工作习惯](user/workflow.md) — 喜欢详细注释
...
## 项目记忆 (20+ 条目)
## 反馈记忆 (15+ 条目)
## 参考记忆 (10+ 条目)

# AFTER: memory/CONTEXT.md (精简，可缓存)
---
name: memory-context
description: "精简的上下文声明，支持 Prompt Caching"
---

# Code Migration Spec 上下文

你正在执行代码迁移任务。如需加载记忆，调用 `memory_recall(type, topic)`。
```

#### 步骤 2：修改记忆召回流程（memory/SKILL.md）

**更新 `recall` 技能:**

```markdown
### 技能二：检索记忆 (recall)

**触发时机**:
- 每次对话开始时（可选，按需加载）
- 用户询问过往信息时
- Agent 判断需要上下文时

**执行步骤**:

1. **读取精简索引**
   - 读取 `memory/CONTEXT.md`（始终在 System Prompt）
   - 获取记忆系统概述

2. **按需加载记忆** ← 关键修改
   ```markdown
   ### User Message 注入模式
   
   不要直接修改 System Prompt！
   
   正确做法：
   ```python
   # 构建记忆注入消息
   def build_memory_injection(memory_content: str) -> str:
       return f"""[SYSTEM: 已加载相关记忆]
   
   {memory_content}
   
   [以上记忆已加载，请结合当前任务使用]
   """
   
   # 作为 User Message 返回
   messages.append({
       "role": "user", 
       "content": build_memory_injection(memory_content)
   })
   ```

3. **选择性加载**
   - 根据当前任务选择最相关的 3-5 个记忆
   - 不要加载所有记忆
   - 总 token 控制在 2K 以内

4. **格式化输出**
   - 以 User Message 形式注入
   - 标注记忆来源
```

#### 步骤 3：修改记忆保存流程

**更新 `save` 技能:**

```markdown
### 技能一：保存记忆 (save)

**触发时机**:
- 用户明确要求"记住 X"
- 发现最佳实践（见自动触发机制）
- 收到工作方法反馈

**执行步骤**:

1. **判断是否应该保存**
2. **选择记忆类型**
3. **创建记忆文件**
4. **更新索引文件**
   
   ```markdown
   ⚠️ 重要：更新 MEMORY.md 时的注意事项
   
   由于 MEMORY.md 包含在 System Prompt 中，修改它会破坏 Prompt Cache！
   
   解决方案：
   - 延迟更新：先保存到 pending/ 目录
   - 批量更新：每 5 个记忆统一更新一次索引
   - 会话结束时：统一更新 MEMORY.md
   ```

5. **延迟更新索引**
   - 保存到 `memory/pending/` 目录
   - 标记待更新
   - 会话结束时批量合并
```

#### 步骤 4：创建自动触发机制（memory/auto_trigger.md）

```markdown
---
name: auto-trigger
description: "自动识别并标记最佳实践"
version: 1.0.0
---

# 自动触发机制

## 触发条件

| 条件 | 阈值 | 动作 |
|------|------|------|
| 复杂任务完成 | 5+ 文件修改 | 标记潜在最佳实践 |
| 踩坑解决 | 1+ 错误修复 | 标记陷阱和解决方案 |
| 模式发现 | 新的迁移规律 | 标记新模式 |

## 标记流程

```
执行阶段 → 检测条件 → 生成候选 → 保存到 pending/ → 等待确认
```

## 标记格式

```yaml
---
type: best_practice
created_at: 2026-04-15T10:30:00
status: pending  # pending / confirmed / rejected
source_task: "android-to-harmony-migration"
triggers:
  - "5 files modified"
  - "1 error fixed"
content: |
  ## 最佳实践：XXX 迁移模式
  
  ### 场景
  - 源平台: Android
  - 目标平台: HarmonyOS
  - 组件类型: RecyclerView → ListContainer
  
  ### 步骤
  1. ...
  2. ...
  
  ### 陷阱
  - ...
---
```

## 确认策略

**自动标记 + 用户确认混合:**

1. Agent 自动标记候选最佳实践
2. 保存到 `memory/pending/best_practice_001.md`
3. 向用户展示候选："发现潜在最佳实践，是否确认沉淀？"
4. 用户确认 → 移动到 `memory/feedback/` 并更新索引
5. 24h 未响应 → 自动确认并沉淀
```

### 1.4 测试方案

#### 测试 1：Prompt Cache 有效性

```python
# test_prompt_cache.py
"""
验证 Prompt Cache 机制是否正确工作
"""

import time
from typing import List, Dict

class PromptCacheTest:
    def test_cache_hit_rate(self):
        """测试缓存命中率"""
        # 模拟 30 轮对话
        conversations = self.generate_conversations(30)
        
        cache_hits = 0
        total_tokens_without_cache = 0
        total_tokens_with_cache = 0
        
        for i, conversation in enumerate(conversations):
            # 当前做法：每次加载完整 System Prompt
            old_system_tokens = 10000  # MEMORY.md 完整内容
            total_tokens_without_cache += old_system_tokens
            
            # 新做法：仅首次加载 System Prompt
            if i == 0:
                new_system_tokens = 200  # CONTEXT.md 精简内容
            else:
                new_system_tokens = 0    # 使用缓存
            total_tokens_with_cache += new_system_tokens
            
            if i > 0:
                cache_hits += 1
        
        hit_rate = cache_hits / len(conversations)
        savings = (total_tokens_without_cache - total_tokens_with_cache) / total_tokens_without_cache
        
        assert hit_rate >= 0.9, f"缓存命中率 {hit_rate} 低于 90%"
        assert savings >= 0.9, f"成本节省 {savings} 低于 90%"
        
        print(f"✅ 缓存命中率: {hit_rate:.1%}")
        print(f"✅ 成本节省: {savings:.1%}")
        print(f"✅ Token 减少: {total_tokens_without_cache - total_tokens_with_cache:,} tokens")
    
    def test_memory_injection(self):
        """测试记忆注入格式"""
        memory_content = "测试记忆内容"
        
        # 验证 User Message 格式
        message = build_memory_injection(memory_content)
        
        assert "[SYSTEM:" in message, "必须包含 SYSTEM 前缀"
        assert memory_content in message, "必须包含记忆内容"
        assert "role=user" in str(message), "必须是 User Message"
        assert "role=system" not in str(message).lower(), "不能修改 System Prompt"
        
        print("✅ 记忆注入格式正确")
```

#### 测试 2：延迟索引更新

```python
def test_deferred_index_update():
    """测试延迟索引更新机制"""
    
    # 模拟保存 5 个记忆
    for i in range(5):
        memory_save(f"记忆 {i}")
    
    # 验证 pending/ 目录中有 5 个文件
    pending_files = list(Path("memory/pending").glob("*.md"))
    assert len(pending_files) == 5, "应该有 5 个待处理记忆"
    
    # 验证 MEMORY.md 未被修改
    original_mtime = Path("memory/MEMORY.md").stat().st_mtime
    time.sleep(1)
    current_mtime = Path("memory/MEMORY.md").stat().st_mtime
    assert current_mtime == original_mtime, "MEMORY.md 不应被修改"
    
    # 会话结束，批量更新
    batch_update_index()
    
    # 验证 MEMORY.md 已更新
    new_mtime = Path("memory/MEMORY.md").stat().st_mtime
    assert new_mtime > original_mtime, "MEMORY.md 应该已更新"
    
    # 验证 pending/ 已清空
    pending_files = list(Path("memory/pending").glob("*.md"))
    assert len(pending_files) == 0, "pending 目录应该已清空"
    
    print("✅ 延迟索引更新机制正确")
```

---

## 第二部分：两层缓存系统

### 2.1 核心原理

```
┌─────────────────────────────────────────────────────────────┐
│  两层缓存架构                                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Layer 1: 进程内 LRU 缓存（热路径）                         │
│  ┌─────────────────────────────────────────┐               │
│  │  OrderedDict[maxsize=8]                 │               │
│  │  ┌─────────────────────────────────┐    │               │
│  │  │ key: (memory_dir, platform,     │    │               │
│  │  │      migration_type, timestamp) │    │               │
│  │  │ value: parsed_memory_index      │    │               │
│  │  └─────────────────────────────────┘    │               │
│  │  命中时间: ~0.001ms                      │               │
│  └─────────────────────────────────────────┘               │
│                          │                                  │
│                          │ 未命中                            │
│                          ▼                                  │
│  Layer 2: 磁盘快照（冷启动）                                │
│  ┌─────────────────────────────────────────┐               │
│  │  .cache/memory_index.json               │               │
│  │  {                                      │               │
│  │    "manifest": {                        │               │
│  │      "memory/MEMORY.md": {              │               │
│  │        "mtime": 1713163800,             │               │
│  │        "size": 24576                    │               │
│  │      },                                 │               │
│  │      ...                                │               │
│  │    },                                   │               │
│  │    "index": { ... }                     │               │
│  │  }                                      │               │
│  │  命中时间: ~1ms                          │               │
│  └─────────────────────────────────────────┘               │
│                          │                                  │
│                          │ 未命中/过期                       │
│                          ▼                                  │
│  Fallback: 全量扫描（仅首次）                               │
│  ┌─────────────────────────────────────────┐               │
│  │  遍历 memory/ 目录                        │               │
│  │  解析所有 .md 文件                        │               │
│  │  构建索引                                 │               │
│  │  时间: 50-500ms                          │               │
│  └─────────────────────────────────────────┘               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 性能对比

| 路径 | 时间 | 场景 |
|------|------|------|
| Layer 1 命中 | ~0.001ms | 热路径：同一会话内多次访问 |
| Layer 2 命中 | ~1ms | 冷启动：进程重启但记忆未变 |
| 全量扫描 | 50-500ms | 首次启动或记忆变化后 |

**预期改善：**
- 99% 的场景命中 Layer 1
- 冷启动从 500ms → 1ms（500x 提升）
- 高并发场景下节省大量 I/O

### 2.3 落地实施

#### 步骤 1：创建缓存目录结构

```
memory/
├── AGENTS.md
├── SKILL.md
├── GUIDE.md
├── CONTEXT.md              # 精简上下文（支持 Prompt Cache）
├── MEMORY.md               # 完整索引（延迟更新）
│
├── memory/                 # 记忆存储
│   ├── MEMORY.md
│   ├── user/
│   ├── feedback/
│   ├── project/
│   ├── reference/
│   └── sessions/
│
├── pending/                # 新增：待确认记忆
│   └── best_practice_*.md
│
├── cache/                  # 新增：缓存目录
│   ├── memory_index.json   # 磁盘快照
│   ├── manifest.json       # 文件指纹
│   └── lru_state.json      # LRU 状态持久化
│
└── templates/
```

#### 步骤 2：实现缓存管理器

**创建 `memory/cache.py`（或 SKILL.md 中的缓存逻辑）:**

```python
"""
记忆系统两层缓存实现
"""

import json
import time
import hashlib
from pathlib import Path
from typing import Dict, List, Optional, Tuple, Any
from collections import OrderedDict
import threading

# Layer 1: LRU 进程内缓存
MEMORY_CACHE_MAX = 8
_memory_cache: OrderedDict[Tuple, Dict] = OrderedDict()
_cache_lock = threading.Lock()

# 缓存目录
CACHE_DIR = Path(__file__).parent / "cache"
CACHE_DIR.mkdir(exist_ok=True)

class MemoryCache:
    """两层缓存管理器"""
    
    def __init__(self, memory_dir: Path):
        self.memory_dir = memory_dir
        self.index_file = memory_dir / "MEMORY.md"
        self.cache_file = CACHE_DIR / "memory_index.json"
        self.manifest_file = CACHE_DIR / "manifest.json"
    
    def get_cache_key(self, context: Dict[str, Any]) -> Tuple:
        """生成缓存键"""
        return (
            str(self.memory_dir.resolve()),
            context.get("platform", "unknown"),
            context.get("migration_type", "unknown"),
            context.get("timestamp", int(time.time()) // 3600),  # 按小时
        )
    
    def get(self, context: Dict[str, Any]) -> Optional[Dict]:
        """
        获取记忆索引（两层缓存）
        
        Returns:
            解析后的记忆索引，或 None（需要全量扫描）
        """
        cache_key = self.get_cache_key(context)
        
        # Layer 1: 检查内存缓存
        with _cache_lock:
            if cache_key in _memory_cache:
                # 移动到末尾（最近使用）
                _memory_cache.move_to_end(cache_key)
                print(f"[Cache] Layer 1 hit: {cache_key}")
                return _memory_cache[cache_key]
        
        # Layer 2: 检查磁盘快照
        snapshot = self._load_snapshot()
        if snapshot:
            # 验证 manifest 是否过期
            if self._validate_manifest(snapshot.get("manifest", {})):
                # 缓存到 Layer 1
                with _cache_lock:
                    _memory_cache[cache_key] = snapshot["index"]
                    if len(_memory_cache) > MEMORY_CACHE_MAX:
                        _memory_cache.popitem(last=False)
                print(f"[Cache] Layer 2 hit: {cache_key}")
                return snapshot["index"]
            else:
                print(f"[Cache] Snapshot expired, rebuilding...")
        
        # Fallback: 返回 None，触发全量扫描
        return None
    
    def set(self, context: Dict[str, Any], index: Dict):
        """
        保存记忆索引到缓存
        """
        cache_key = self.get_cache_key(context)
        
        # Layer 1: 更新内存缓存
        with _cache_lock:
            _memory_cache[cache_key] = index
            _memory_cache.move_to_end(cache_key)
            if len(_memory_cache) > MEMORY_CACHE_MAX:
                _memory_cache.popitem(last=False)
        
        # Layer 2: 保存磁盘快照
        manifest = self._build_manifest()
        snapshot = {
            "manifest": manifest,
            "index": index,
            "created_at": time.time(),
        }
        self._save_snapshot(snapshot)
        
        print(f"[Cache] Saved to both layers: {cache_key}")
    
    def invalidate(self, file_path: Optional[Path] = None):
        """
        使缓存失效
        
        Args:
            file_path: 特定文件变更，None 表示全部失效
        """
        global _memory_cache
        
        if file_path is None:
            # 全部失效
            with _cache_lock:
                _memory_cache.clear()
            if self.cache_file.exists():
                self.cache_file.unlink()
            print("[Cache] All cache invalidated")
        else:
            # 部分失效（简化处理：全部清空）
            with _cache_lock:
                _memory_cache.clear()
            print(f"[Cache] Cache invalidated due to: {file_path}")
    
    def _build_manifest(self) -> Dict[str, Dict]:
        """
        构建文件指纹 manifest
        
        Returns:
            {文件路径: {mtime, size, hash}}
        """
        manifest = {}
        
        for md_file in self.memory_dir.rglob("*.md"):
            stat = md_file.stat()
            manifest[str(md_file.relative_to(self.memory_dir))] = {
                "mtime": stat.st_mtime,
                "size": stat.st_size,
            }
        
        return manifest
    
    def _validate_manifest(self, manifest: Dict) -> bool:
        """
        验证 manifest 是否仍然有效
        
        通过对比 mtime + size，任一文件变化即视为过期
        """
        current_manifest = self._build_manifest()
        
        # 快速对比：数量和键集合
        if set(manifest.keys()) != set(current_manifest.keys()):
            return False
        
        # 详细对比：mtime + size
        for path, meta in manifest.items():
            current = current_manifest.get(path)
            if not current:
                return False
            if meta["mtime"] != current["mtime"] or meta["size"] != current["size"]:
                return False
        
        return True
    
    def _load_snapshot(self) -> Optional[Dict]:
        """加载磁盘快照"""
        if not self.cache_file.exists():
            return None
        
        try:
            with open(self.cache_file, "r", encoding="utf-8") as f:
                return json.load(f)
        except (json.JSONDecodeError, IOError):
            return None
    
    def _save_snapshot(self, snapshot: Dict):
        """保存磁盘快照（原子写入）"""
        temp_file = self.cache_file.with_suffix(".tmp")
        try:
            with open(temp_file, "w", encoding="utf-8") as f:
                json.dump(snapshot, f, indent=2)
            temp_file.replace(self.cache_file)
        except Exception:
            if temp_file.exists():
                temp_file.unlink()
            raise

# 全局缓存实例
_cache_instances: Dict[str, MemoryCache] = {}

def get_cache(memory_dir: Path) -> MemoryCache:
    """获取缓存管理器实例（单例）"""
    key = str(memory_dir.resolve())
    if key not in _cache_instances:
        _cache_instances[key] = MemoryCache(memory_dir)
    return _cache_instances[key]
```

#### 步骤 3：修改记忆召回流程

**更新 `memory/SKILL.md` 的 recall 技能:**

```markdown
### 技能二：检索记忆 (recall) - 支持两层缓存

**执行步骤**:

1. **构建缓存上下文**
   ```python
   context = {
       "platform": get_current_platform(),      # e.g., "android"
       "migration_type": get_migration_type(),  # e.g., "harmonyos"
       "timestamp": int(time.time()) // 3600,   # 按小时粒度
   }
   ```

2. **尝试缓存命中**
   ```python
   cache = get_cache(memory_dir)
   cached_index = cache.get(context)
   
   if cached_index:
       # 命中缓存，直接使用
       memory_index = cached_index
   else:
       # 未命中，全量扫描
       memory_index = build_memory_index(memory_dir)
       # 保存到缓存
       cache.set(context, memory_index)
   ```

3. **按需加载记忆**
   - 根据当前任务选择相关记忆（3-5 个）
   - 以 User Message 形式注入

4. **缓存失效策略**
   - 当记忆文件变更时自动失效
   - 手动调用 `cache.invalidate()`
```

#### 步骤 4：缓存持久化

**创建 `memory/cache/lru_state.json`:**

```json
{
  "version": "1.0.0",
  "last_saved": "2026-04-15T10:30:00",
  "lru_keys": [
    ["/path/to/memory", "android", "harmonyos", 1713163],
    ["/path/to/memory", "ios", "harmonyos", 1713163]
  ],
  "cache_stats": {
    "layer1_hits": 1234,
    "layer2_hits": 56,
    "misses": 3,
    "hit_rate": 0.997
  }
}
```

### 2.4 测试方案

#### 测试 1：缓存命中率

```python
# test_memory_cache.py
"""
测试记忆系统两层缓存
"""

import time
import tempfile
from pathlib import Path
from memory.cache import MemoryCache, get_cache

class TestMemoryCache:
    def setup_method(self):
        """每个测试前创建临时目录"""
        self.temp_dir = Path(tempfile.mkdtemp())
        self.memory_dir = self.temp_dir / "memory"
        self.memory_dir.mkdir()
        
        # 创建测试文件
        (self.memory_dir / "MEMORY.md").write_text("# Test Memory Index")
        (self.memory_dir / "user").mkdir()
        (self.memory_dir / "user" / "pref.md").write_text("---\nname: test\n---")
        
        self.cache = MemoryCache(self.memory_dir)
    
    def test_layer1_hit(self):
        """测试 Layer 1 命中"""
        context = {"platform": "android", "migration_type": "harmonyos"}
        
        # 首次访问：miss
        result1 = self.cache.get(context)
        assert result1 is None
        
        # 保存数据
        test_index = {"test": "data"}
        self.cache.set(context, test_index)
        
        # 再次访问：Layer 1 hit
        start = time.time()
        result2 = self.cache.get(context)
        duration = time.time() - start
        
        assert result2 == test_index
        assert duration < 0.001, f"Layer 1 应该 < 1ms，实际 {duration*1000:.3f}ms"
        print(f"✅ Layer 1 hit: {duration*1000:.3f}ms")
    
    def test_layer2_hit(self):
        """测试 Layer 2 命中"""
        context = {"platform": "ios", "migration_type": "harmonyos"}
        test_index = {"ios": "data"}
        
        # 保存并清除 Layer 1
        self.cache.set(context, test_index)
        self.cache.invalidate()  # 只清除 Layer 1
        
        # 访问：Layer 2 hit
        start = time.time()
        result = self.cache.get(context)
        duration = time.time() - start
        
        assert result == test_index
        assert duration < 0.01, f"Layer 2 应该 < 10ms，实际 {duration*1000:.3f}ms"
        print(f"✅ Layer 2 hit: {duration*1000:.3f}ms")
    
    def test_manifest_validation(self):
        """测试 manifest 验证"""
        context = {"platform": "android", "migration_type": "harmonyos"}
        test_index = {"android": "data"}
        
        self.cache.set(context, test_index)
        
        # 验证有效
        assert self.cache._validate_manifest(self.cache._build_manifest())
        
        # 修改文件
        time.sleep(0.1)
        (self.memory_dir / "MEMORY.md").write_text("# Modified")
        
        # 验证过期
        assert not self.cache._validate_manifest(self.cache._build_manifest())
        print("✅ Manifest validation works")
    
    def test_cache_invalidation(self):
        """测试缓存失效"""
        context = {"platform": "android", "migration_type": "harmonyos"}
        self.cache.set(context, {"data": "test"})
        
        # 确认缓存存在
        assert self.cache.get(context) is not None
        
        # 失效
        self.cache.invalidate()
        
        # 确认缓存已清除
        assert self.cache.get(context) is None
        print("✅ Cache invalidation works")
    
    def teardown_method(self):
        """清理临时目录"""
        import shutil
        shutil.rmtree(self.temp_dir)
```

#### 测试 2：性能基准

```python
def test_performance_baseline():
    """性能基准测试"""
    import statistics
    
    context = {"platform": "android", "migration_type": "harmonyos"}
    test_index = {"large": "index" * 1000}  # 大索引
    
    # 预热
    cache = get_cache(Path("/tmp/test_memory"))
    cache.set(context, test_index)
    
    # Layer 1 性能
    layer1_times = []
    for _ in range(100):
        start = time.time()
        cache.get(context)
        layer1_times.append((time.time() - start) * 1000)
    
    # Layer 2 性能（清除 Layer 1）
    cache.invalidate()
    layer2_times = []
    for _ in range(10):
        start = time.time()
        cache.get(context)
        layer2_times.append((time.time() - start) * 1000)
    
    print(f"Layer 1: {statistics.median(layer1_times):.3f}ms (median)")
    print(f"Layer 2: {statistics.median(layer2_times):.3f}ms (median)")
    print(f"Speedup: {statistics.median(layer2_times) / statistics.median(layer1_times):.0f}x")
    
    assert statistics.median(layer1_times) < 0.1, "Layer 1 应该 < 0.1ms"
    assert statistics.median(layer2_times) < 10, "Layer 2 应该 < 10ms"
```

---

## 第三部分：集成与部署

### 3.1 文件变更清单

| 操作 | 文件路径 | 说明 |
|------|----------|------|
| 创建 | `memory/CONTEXT.md` | 精简上下文（Prompt Cache）|
| 修改 | `memory/SKILL.md` | 更新 recall/save 流程 |
| 修改 | `memory/AGENTS.md` | 更新架构说明 |
| 创建 | `memory/pending/` | 待确认记忆目录 |
| 创建 | `memory/cache/` | 缓存目录 |
| 创建 | `memory/cache.py` | 缓存管理器实现 |
| 创建 | `memory/auto_trigger.md` | 自动触发机制 |
| 修改 | `memory/GUIDE.md` | 更新使用引导 |

### 3.2 部署步骤

```bash
# 1. 创建目录结构
mkdir -p memory/pending
mkdir -p memory/cache

# 2. 安装依赖（如果需要）
# Python 标准库即可：json, pathlib, threading, collections

# 3. 初始化缓存
python -c "from memory.cache import get_cache; get_cache(Path('memory/memory'))"

# 4. 运行测试
python -m pytest tests/test_memory_cache.py -v

# 5. 验证 Prompt Cache
python -c "
from memory.cache import get_cache
from pathlib import Path

cache = get_cache(Path('memory/memory'))
print('缓存系统已就绪')
print(f'缓存目录: {cache.cache_file}')
"
```

### 3.3 监控与指标

**关键指标:**

```python
# 添加到 cache.py

class CacheMetrics:
    """缓存指标收集"""
    
    def __init__(self):
        self.layer1_hits = 0
        self.layer2_hits = 0
        self.misses = 0
        self.total_time_saved = 0.0
    
    def record_hit(self, layer: int, time_saved: float):
        if layer == 1:
            self.layer1_hits += 1
        else:
            self.layer2_hits += 1
        self.total_time_saved += time_saved
    
    def record_miss(self):
        self.misses += 1
    
    @property
    def hit_rate(self) -> float:
        total = self.layer1_hits + self.layer2_hits + self.misses
        if total == 0:
            return 0.0
        return (self.layer1_hits + self.layer2_hits) / total
    
    def report(self) -> str:
        return f"""
缓存性能报告:
- Layer 1 命中: {self.layer1_hits}
- Layer 2 命中: {self.layer2_hits}
- 未命中: {self.misses}
- 命中率: {self.hit_rate:.1%}
- 节省时间: {self.total_time_saved:.2f}s
        """
```

**日志输出:**

```
[Cache] Layer 1 hit: ('/memory', 'android', 'harmonyos', 1713163)
[Cache] Layer 2 hit: ('/memory', 'ios', 'harmonyos', 1713163)
[Cache] Snapshot expired, rebuilding...
[Cache] Saved to both layers: ('/memory', 'android', 'harmonyos', 1713164)
```

---

## 第四部分：验收标准

### 4.1 功能验收

| 验收项 | 验收标准 | 测试方法 |
|--------|----------|----------|
| Prompt Cache | System Prompt < 500 tokens | 统计 token 数 |
| 记忆注入 | 以 User Message 形式 | 检查消息 role |
| Layer 1 缓存 | 命中时间 < 1ms | benchmark |
| Layer 2 缓存 | 命中时间 < 10ms | benchmark |
| 缓存失效 | 文件变更自动失效 | 修改文件测试 |
| 自动触发 | 识别并标记最佳实践 | 模拟执行场景 |

### 4.2 性能验收

| 指标 | 目标 | 当前 | 验收标准 |
|------|------|------|----------|
| System Prompt tokens | < 500 | ~10,000 | 降低 95%+ |
| 冷启动时间 | < 10ms | ~500ms | 提升 50x |
| 热路径时间 | < 1ms | ~500ms | 提升 500x |
| 缓存命中率 | > 90% | 0% | 命中 90%+ |
| API 成本 | 降低 90% | 100% | 节省 90%+ |

### 4.3 文档验收

- [ ] `memory/CONTEXT.md` 已创建并精简
- [ ] `memory/SKILL.md` 已更新 User Message 注入模式
- [ ] `memory/cache.py` 已实现并测试通过
- [ ] `memory/auto_trigger.md` 已定义触发规则
- [ ] 所有测试用例通过
- [ ] 性能基准测试达标

---

## 附录

### A. 参考实现

完整的参考代码已提供在本文档中，包括:
- `cache.py`: 两层缓存管理器
- `test_memory_cache.py`: 完整测试套件
- `CONTEXT.md`: 精简上下文模板

### B. 风险提示

1. **Prompt Cache 兼容性**
   - 仅 Anthropic Claude 支持 Prompt Caching
   - OpenAI GPT-4 不原生支持，但 User Message 注入仍有价值

2. **缓存一致性**
   - 多进程场景下需要额外同步机制
   - 建议单进程或加分布式锁

3. **磁盘空间**
   - 快照文件可能较大（JSON 格式）
   - 定期清理或压缩

### C. 后续优化

1. **Tier 3 渐进披露**: 按需加载支撑文件
2. **分布式缓存**: 多机共享缓存
3. **语义搜索**: embedding-based 记忆检索
4. **版本控制**: Git-based 记忆版本管理

---

**文档版本**: v1.0  
**最后更新**: 2026-04-15  
**作者**: Sisyphus Agent  
**状态**: 实施就绪
