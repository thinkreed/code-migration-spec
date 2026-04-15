# Hermes 闭环学习循环借鉴设计

> **文档状态**: 架构设计阶段  
> **讨论主题**: 将 Hermes Agent 的 Skills 闭环系统借鉴到 code-migration-spec 项目  
> **目标**: 设计可落地的改进方案，沉淀到 OpenViking 知识库

---

## 1. 背景：Hermes 的 7 阶段闭环

Hermes Agent 的 Skills 闭环系统实现了完整的 **"经验提取 → 知识存储 → 智能检索 → 上下文注入 → 执行验证 → 自动改进"** 闭环。

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Hermes Skills 闭环生命周期                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐        │
│   │ 01 创建  │───▶│ 02 索引  │───▶│ 03 激活  │───▶│ 04 加载  │        │
│   │ Creation │    │  Index   │    │  Filter  │    │  Load    │        │
│   └──────────┘    └──────────┘    └──────────┘    └────┬─────┘        │
│          ▲                                             │              │
│          │                                             │              │
│          │           ┌──────────┐                     │              │
│          │           │ 05 注入  │◀────────────────────┘              │
│          │           │  Inject  │                                    │
│          │           └────┬─────┘                                    │
│          │                │                                          │
│          │           ┌────┴─────┐                                    │
│          │           │ 06 执行  │                                    │
│          │           │ Execute │                                    │
│          │           └────┬─────┘                                    │
│          │                │                                          │
│          └───────────────▶│ 07 改进                                  │
│                           │ Patch                                    │
│                      ┌────┴─────┐                                    │
│                      │ 08 验证  │                                    │
│                      │ Validate│                                    │
│                      └──────────┘                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 当前项目 vs Hermes 对比矩阵

| 维度 | 当前 (code-migration-spec) | Hermes | 差距 |
|------|---------------------------|--------|------|
| **触发机制** | 手动 save/consolidate | 自动判断 (5+ tool calls, 踩坑后) | ❌ 缺失 |
| **索引结构** | MEMORY.md 单层索引 | 两层缓存 + 条件过滤 | ❌ 缺失 |
| **条件激活** | 无，全部加载 | fallback/requires/platforms 过滤 | ❌ 缺失 |
| **渐进披露** | 全部记忆注入 | 索引→内容→支撑文件 三级 | ❌ 缺失 |
| **注入策略** | 直接放在上下文 | User Message 注入，保护 Prompt Cache | ❌ 缺失 |
| **安全验证** | 无系统验证 | 7 道安全关卡 + 90+ 威胁模式 | ❌ 缺失 |
| **自动改进** | 定期 consolidate | 即时 patch + 模糊匹配 | ❌ 缺失 |
| **缓存优化** | 无缓存 | LRU + 磁盘快照(mtime验证) | ❌ 缺失 |
| **信任分级** | 无分级 | builtin/trusted/community/agent-created | ❌ 缺失 |
| **版本管理** | 无版本 | 预留但未实现版本回滚 | ⚠️ 同水平 |

---

## 3. 可借鉴设计详解

### 3.1 自动触发机制（最佳实践沉淀）✅ 高优先级

**Hermes 做法:**
```swift
SKILLS_GUIDANCE = (
    "After completing a complex task (5+ tool calls), fixing a tricky error, "
    "or discovering a non-trivial workflow, save the approach as a "
    "skill with skill_manage so you can reuse it next time.\n"
    "When using a skill and finding it outdated, incomplete, or wrong, "
    "patch it immediately with skill_manage(action='patch') — don't wait to be asked. "
    "Skills that aren't maintained become liabilities."
)
```

**应用到 code-migration-spec:**

```yaml
# 在 SKILL.md 中增加自动触发规则
auto_save_triggers:
  - name: "migration_best_practice"
    condition: "完成一次成功的代码迁移（5+ 文件修改）"
    action: "自动沉淀到 knowledge/platforms/ 或 knowledge/languages/"
    
  - name: "error_solution"
    condition: "成功解决一个 tricky 的迁移错误（踩坑）"
    action: "提取陷阱和解决方案到知识库"
    
  - name: "pattern_discovery"
    condition: "发现新的迁移模式或代码转换规律"
    action: "创建 skill 或更新现有 skill"

auto_patch_triggers:
  - condition: "发现 skill 中的命令/方法已过时"
  - condition: "skill 缺少关键步骤导致执行失败"
  - condition: "发现新的平台差异未在 skill 中覆盖"
```

**具体落地:**
- 在 `skills/execution/SKILL.md` 中增加"执行后自评估"步骤
- 在 `skills/verification/SKILL.md` 中增加"验证成功后的知识提取"步骤
- 创建 `knowledge/best_practices/` 目录专门存放沉淀的最佳实践

---

### 3.2 条件激活机制（智能可见性控制）✅ 高优先级

**Hermes 做法:**
```yaml
---
name: deploy-nextjs
metadata:
  hermes:
    requires_toolsets: [terminal]      # 需要 terminal 工具
    fallback_for_toolsets: [web]       # 当 web 工具可用时隐藏
platforms: [macos, linux]              # 平台限制
---
```

**应用到 code-migration-spec:**

```yaml
# 为每个 skill 增加条件激活元数据
---
name: android-to-harmony-migration
compatibility: Any LLM/Agent
activation_conditions:
  source_platform: [android]           # 仅当源平台为 Android 时激活
  target_platform: [harmonyos]         # 仅当目标平台为 HarmonyOS 时激活
  migration_type: [full, incremental]  # 支持的迁移类型
  requires_knowledge: [android-sdk, harmonyos-api]  # 需要的前置知识
  
fallback_for:
  - when: "source_platform in [ios]"   # 当源平台是 iOS 时，此 skill 隐藏
    suggest: "use ios-to-harmony-migration instead"
---
```

**具体落地:**
- 扩展 YAML frontmatter 格式，增加 `activation_conditions` 字段
- 在 `AGENTS.md` 中增加条件过滤逻辑
- 创建 `spec/schemas/skill-schema.yaml` 定义完整格式

---

### 3.3 渐进式披露（三级加载）✅ 中优先级

**Hermes 做法:**
```
Tier 1: System Prompt 索引 (20 tokens/skill)
Tier 2: Agent 调用 skill_view() 加载完整内容
Tier 3: 按需加载支撑文件 (API 文档、模板等)
```

**应用到 code-migration-spec:**

```
当前: memory/MEMORY.md 始终加载 (可能膨胀)
改进:
  Tier 1: AGENTS.md 中的技能索引 (仅名称+描述)
  Tier 2: 按需加载 SKILL.md 完整内容
  Tier 3: 按需加载 knowledge/ 中的详细映射
```

**具体结构:**

```
memory/
├── MEMORY.md              # Tier 1: 索引 (始终加载)
│   └── - [android-harmony-migration](skills/execution/SKILL.md) — Android 到鸿蒙迁移
│
├── user/                  # Tier 2: 按需加载
├── feedback/
├── project/
│
└── knowledge_cache/       # Tier 3: 按需加载详细知识
    ├── android-sdk-28.md
    ├── harmonyos-api-5.md
    └── react-to-arkui.md
```

---

### 3.4 用户消息注入策略（Prompt Cache 保护）🔴 高优先级

**Hermes 做法:**
```python
def build_skill_invocation_message(skill_name, ...):
    activation_note = (
        f'[SYSTEM: The user has invoked the "{skill_name}" skill, ...]'
    )
    # 作为 User Message 注入，而非修改 System Prompt
    return build_skill_message(...)
```

**应用到 code-migration-spec:**

```markdown
# 当前做法
System Prompt 中始终包含 MEMORY.md 内容

# 改进做法
System Prompt 只包含: "当前项目为 code-migration-spec，如需记忆请调用 memory_recall()"

当 Agent 判断需要时:
1. 调用 memory_recall(type="project", topic="migration-context")
2. 以 User Message 形式注入记忆内容
3. 保护 System Prompt 不被修改，支持 Prompt Caching
```

**立即落地:**
- 重构 `memory/AGENTS.md` 中的上下文加载逻辑
- 创建 `memory/CONTEXT.md` 作为精简的上下文声明
- 修改 `SKILL.md` 中的 recall 流程，明确 User Message 注入方式

---

### 3.5 安全验证机制（知识免疫系统）✅ 低优先级

**Hermes 做法:**
- 7 道安全关卡: 名称、分类、Frontmatter、大小、冲突、原子写入、安全扫描
- 90+ 威胁模式检测
- 信任分级: builtin/trusted/community/agent-created

**应用到 code-migration-spec:**

由于本项目是纯规范项目（无执行代码），安全需求较低，但仍可借鉴:

```yaml
# 创建 skills/guard/SKILL.md
skill_guard:
  validations:
    - name: frontmatter_check      # 确保 YAML frontmatter 格式正确
    - name: cross_reference_check  # 检查链接是否有效
    - name: schema_validation      # 验证符合 JSON Schema
    - name: duplicate_check        # 检查重复定义
```

---

### 3.6 Fuzzy Match 自动改进（知识进化）✅ 高优先级

**Hermes 做法:**
```python
def patch_skill(name, old_string, new_string, ...):
    # 使用模糊匹配处理 LLM 回忆时的格式差异
    new_content, match_count, strategy, error = fuzzy_find_and_replace(
        content, old_string, new_string, replace_all
    )
```

**应用到 code-migration-spec:**

```markdown
# 在 memory/SKILL.md 中增加自动 patch 机制

## 自动改进 (auto-patch)

当以下情况发生时，自动更新知识:
1. 发现知识中的命令/方法已过时
2. 知识缺少关键步骤导致迁移失败
3. 发现新的平台差异未在知识中覆盖

改进流程:
1. 识别过时内容 (old_string)
2. 生成新内容 (new_string)
3. 使用模糊匹配定位并替换
4. 保留原文件备份 (.backup/)
```

---

### 3.7 两层缓存系统（性能优化）🔴 高优先级

**Hermes 做法:**
```python
# Layer 1: LRU 进程内缓存
SKILLS_PROMPT_CACHE: OrderedDict[tuple, str]

# Layer 2: 磁盘快照 (mtime+size 验证)
def load_skills_snapshot(skills_dir: Path) -> Optional[dict]:
    if snapshot["manifest"] != build_skills_manifest(skills_dir):
        return None  # 文件变化，快照失效
```

**应用到 code-migration-spec:**

```markdown
# 对于大型知识库，增加缓存机制

## 索引缓存
- 内存缓存: 最近访问的 MEMORY.md 解析结果
- 磁盘快照: 存储在 .cache/memory_index.json
- 验证: 对比 mtime + size，变化时重新扫描

## 知识缓存
- 按需缓存 knowledge/ 中的大文件
- TTL 策略: 24小时或手动清除
```

**立即落地:**
- 创建 `.cache/` 目录结构
- 实现 `memory/cache.py` (或 SKILL.md 中的缓存逻辑)
- 缓存键设计: `(memory_dir, platform, migration_type, timestamp)`
- 磁盘快照格式: JSON with mtime+size manifest

---

## 4. 记忆 vs 技能的分工（已存在，可优化）

**Hermes 的清晰分工:**

| 维度 | Memory (记忆) | Skill (技能) |
|------|---------------|--------------|
| 回答 | "是什么" | "怎么做" |
| 内容 | 用户偏好、环境细节 | 任务执行步骤 |
| 示例 | "用户偏好函数式编程" | "React 转 ArkUI 的步骤" |
| 持久化 | 事实性信息 | 程序性知识 |

**当前项目分工:**

| 类型 | 当前用途 | Hermes 对应 |
|------|----------|-------------|
| user | 用户偏好 | Memory |
| feedback | 工作方法指导 | Memory |
| project | 项目上下文 | Memory |
| reference | 外部资源 | Memory |
| skills/ | 迁移步骤 | Skill |
| knowledge/ | 平台/语言知识 | Skill |

**优化建议:**
- 明确区分: memory/ = 事实性记忆, knowledge/ = 程序性知识
- memory/ 回答 "用户是谁", knowledge/ 回答 "如何迁移"

---

## 5. 实施路线图

### Phase 1: 核心触发机制（立即实施）
1. ☐ 在 `skills/execution/SKILL.md` 增加"执行后最佳实践沉淀"
2. ☐ 创建 `knowledge/best_practices/` 目录
3. ☐ 定义最佳实践提取的 prompt 模板

### Phase 2: Prompt Cache 保护 + 缓存机制（立即实施）🔴
1. ☐ 重构 `memory/AGENTS.md` 实现 User Message 注入模式
2. ☐ 创建 `.cache/` 目录和缓存结构
3. ☐ 实现 LRU 内存缓存 + 磁盘快照机制
4. ☐ 更新 `memory/SKILL.md` 注入策略文档

### Phase 3: 条件激活（短期）
1. ☐ 扩展 YAML frontmatter，增加 `activation_conditions`
2. ☐ 更新 `AGENTS.md` 增加条件过滤逻辑
3. ☐ 创建 `spec/schemas/skill-schema.yaml`

### Phase 3: 渐进式披露（中期）
1. ☐ 重构 memory/ 为三级结构
2. ☐ 实现按需加载机制
3. ☐ 更新 `memory/SKILL.md`

### Phase 4: 自动改进（中期）
1. ☐ 实现模糊匹配 patch 机制
2. ☐ 增加自动备份逻辑
3. ☐ 集成到验证阶段

### Phase 5: 性能优化（长期）
1. ☐ 实现 LRU 缓存
2. ☐ 实现磁盘快照
3. ☐ 性能基准测试

---

## 6. 关键设计决策

### 决策 1: 何时自动沉淀最佳实践？

**选项 A**: 每次迁移完成后自动沉淀（激进）
- 优点: 最大化知识积累
- 缺点: 可能积累低质量知识

**选项 B**: 仅当用户确认后沉淀（保守）
- 优点: 质量保证
- 缺点: 需要用户参与

**建议**: 采用 **选项 B + 自动标记** 混合策略
- 执行后 Agent 自动标记"潜在最佳实践"
- 等待用户确认或 24h 后自动沉淀
- 沉淀到 `knowledge/best_practices/pending/` 目录

### 决策 2: 条件激活的实现方式？

**选项 A**: 静态过滤 (基于 YAML frontmatter)
- 优点: 简单、可预测
- 缺点: 不够灵活

**选项 B**: 动态过滤 (Agent 判断)
- 优点: 灵活、智能
- 缺点: 需要额外 LLM 调用

**建议**: 采用 **选项 A 为主，选项 B 为辅**
- 主要过滤由 frontmatter 完成
- 复杂场景由 Agent 二次判断

### 决策 3: 版本控制策略？

**Hermes 的不足**: 无版本回滚
**建议**: 集成 Git
- 每次 patch 自动 commit
- 保留完整历史
- 支持回滚到任意版本

---

## 7. 与其他系统的集成

### 与 OpenViking 的集成

```
code-migration-spec/          # 规范定义
└── knowledge/
    └── best_practices/       # 沉淀的最佳实践
        └── auto-generated/   # 自动生成的知识
            
openviking/                   # 实际执行
└── skills/
    └── migration/            # 使用沉淀的知识
        └── load_from_spec()  # 从 spec 加载知识
```

### 数据流

```
迁移执行 → 发现最佳实践 → 沉淀到 spec → OpenViking 加载 → 下次使用
```

---

## 8. 总结

### 最值得借鉴的 5 个设计（按优先级）

1. **Prompt Cache 保护** ⭐⭐⭐ 🔴 高优先级
   - 解决: System Prompt 膨胀导致 API 成本激增
   - 落地: 记忆作为 User Message 注入，System Prompt 保持精简稳定
   - 收益: 降低 90%+ token 成本（多轮对话场景）

2. **两层缓存系统** ⭐⭐⭐ 🔴 高优先级
   - 解决: 每次重新扫描知识库的性能瓶颈
   - 落地: LRU 内存缓存 + 磁盘快照(mtime+size验证)
   - 收益: 冷启动从 500ms 降至 1ms，热路径几乎零开销

3. **自动触发机制** ⭐⭐⭐
   - 解决: 用户不知道何时保存最佳实践
   - 落地: 执行后自动识别并标记潜在最佳实践
   - 策略: 自动标记 + 用户确认混合

4. **条件激活机制** ⭐⭐⭐
   - 解决: 知识库膨胀，加载无关知识
   - 落地: 基于平台/类型过滤 skill 可见性

5. **Fuzzy Match 自动改进** ⭐⭐
   - 解决: 知识过时，手动更新成本高
   - 落地: 发现问题时即时 patch，模糊匹配定位

### 暂不实施的设计

- ~~安全扫描~~ (纯规范项目，无执行风险)
- ~~渐进式披露 Tier 3~~ (当前文件规模不大，可先实施 Tier 1-2)

### 已提升优先级的落地项

| 设计 | 原优先级 | 新优先级 | 原因 |
|------|----------|----------|------|
| Prompt Cache 保护 | 中 | 🔴 **高** | 成本控制关键 |
| 两层缓存系统 | 中 | 🔴 **高** | 性能瓶颈解决 |
| 自动触发机制 | 高 | 🔴 **高** | 核心需求不变 |
| 条件激活 | 高 | ✅ **中** | 可暂缓 |
| Fuzzy Match | 中 | ✅ **中** | 可暂缓 |

---

## 9. 下一步行动

1. **讨论确认**: 确认本设计文档中的决策是否正确
2. **优先级排序**: 根据 OpenViking 实际需求调整优先级
3. **试点实施**: 选择 1-2 个 skill 进行试点
4. **反馈迭代**: 根据实际使用效果调整设计

---

## 附录: 参考文档

- [Hermes Agent 源码分析](https://mp.weixin.qq.com/s/yHva-zLaRTxe8b4HSUr86Q)
- [Nous Research Hermes GitHub](https://github.com/NousResearch)
- [Voyager 论文 - Skill Library 概念](https://arxiv.org/abs/2305.16291)

---

**文档版本**: v1.1  
**最后更新**: 2026-04-15  
**作者**: Sisyphus Agent  
**状态**: 已评审 - 优先级已调整
