# Hermes-Inspired Optimization

## OVERVIEW
基于 Hermes 论文的记忆系统优化设计，已在项目中落地实施。

## CORE INSIGHTS FROM HERMES

### 关键设计原则
1. **System Prompt 精简**: 保持 < 100 tokens
2. **记忆按需加载**: 作为 User Message 注入
3. **三层记忆架构**: 索引 → 主题文件 → 会话记录
4. **缓存优化**: Prompt Cache 命中率 > 90%

### 与默认做法的对比

| 维度 | 默认做法 | Hermes 优化 |
|------|---------|------------|
| System Prompt | 包含所有记忆 | 仅声明能力 |
| 记忆加载 | 始终全量加载 | 按需检索 |
| Cache 命中率 | < 50% | > 90% |
| 多轮成本 | 线性增长 | 降低 90%+ |

## IMPLEMENTED FEATURES

### ✅ 已落地

#### 1. 记忆注入策略
- 类型: user / feedback / project / reference
- 位置: `memory/` 目录
- 注入: User Message（非 System Prompt）
- 索引: `memory/memory/MEMORY.md`

#### 2. 缓存优化
- 索引缓存: `.cache/memory_index.json`
- 知识缓存: 24 小时 TTL
- 验证: mtime + size 对比

#### 3. 操作接口
- save: 保存新记忆
- recall: 检索相关记忆
- consolidate: 整合优化

详见: `memory/SKILL.md`

## DESIGN DECISIONS

### 为什么选择 User Message 注入

**问题**: System Prompt 包含记忆导致
- 随记忆增长而膨胀
- 每次修改都破坏 Prompt Cache
- API 成本线性增长

**解决**: 记忆作为 User Message
- System Prompt 保持 < 100 tokens
- Prompt Cache 持续生效
- 多轮对话成本降低 90%+

### 为什么三层架构

**第一层: MEMORY.md（索引）**
- 单行指针索引
- 限制: 200 行 / 25KB
- 按需读取

**第二层: 主题文件**
- 按主题组织
- User Message 注入
- 4 类分类

**第三层: 会话记录**
- 原始对话历史
- 仅 grep 搜索
- 不完全读取

## PERFORMANCE IMPACT

| 指标 | 优化前 | 优化后 | 改进 |
|------|--------|--------|------|
| System Prompt 大小 | 500+ tokens | < 100 tokens | -80% |
| Cache 命中率 | ~40% | > 90% | +125% |
| 多轮对话成本 | 基准 | -90% | 显著降低 |

## FUTURE WORK

### 潜在改进
- [ ] 自动记忆去重
- [ ] 语义相似度检索
- [ ] 跨项目记忆共享
- [ ] 记忆质量评估

### 参考资料
- 原始设计: `docs/hermes-inspired-learning-loop.md`（归档）
- 实施细节: `docs/hermes-optimization-implementation.md`（归档）
