# 记忆系统渐进式引导

## 🎯 快速开始

| 你想做什么 | 去哪里 |
|------------|--------|
| 保存一条记忆 | 查看「保存记忆」章节 |
| 查找过往记忆 | 查看「检索记忆」章节 |
| 整理记忆库 | 查看「整合记忆」章节 |

---

## 💾 保存记忆

### 📍 判断是否应该保存

```
用户说"记住这个" → ✅ 保存
发现用户偏好 → ✅ 保存（user 类型）
收到工作方法反馈 → ✅ 保存（feedback 类型）
发现项目约束 → ✅ 保存（project 类型）
发现外部资源链接 → ✅ 保存（reference 类型）

代码模式/约定 → ❌ 不保存（可从代码派生）
Git 历史 → ❌ 不保存（用 git 命令）
调试方案 → ❌ 不保存（存代码中）
```

### 📍 选择记忆类型

| 类型 | 判断条件 | 模板 |
|------|----------|------|
| user | 关于用户的信息 | `templates/user_template.md` |
| feedback | 工作方法指导 | `templates/feedback_template.md` |
| project | 项目上下文 | `templates/project_template.md` |
| reference | 外部资源链接 | `templates/reference_template.md` |

### 📝 执行保存

```
1. 读取模板 → templates/<type>_template.md
2. 填写内容 → 遵循模板格式
3. 写入文件 → memory/<type>/<主题>.md
4. 更新索引 → 在 MEMORY.md 添加一行指针
5. 通知用户 → 告知已保存
```

### ✅ 完成确认

告知用户：已保存 `<标题>` 到 `<类型>` 记忆

---

## 🔍 检索记忆

### 📍 当前位置

```
[对话开始] → 检索相关记忆 → 注入上下文 → 回答用户
      ↑
   当前阶段
```

### 📝 执行检索

```
1. 读取索引 → memory/MEMORY.md
2. 判断相关性 → 根据当前对话选择 5 个相关记忆
3. 加载文件 → 读取选中的记忆文件
4. 注入上下文 → 将记忆内容加入当前对话
```

### 输出格式

```markdown
## 相关记忆
- [[记忆A]]: 简要说明
- [[记忆B]]: 简要说明

## 来源
- 基于 X 条记忆库条目
```

---

## 🔄 整合记忆

### 📍 触发条件

```
距上次整合 ≥ 24 小时
新会话数 ≥ 5
```

### 📝 执行整合

**Phase 1 — Orient（定向）**
```
列出 memory/ 目录
读取 MEMORY.md
浏览现有记忆文件
```

**Phase 2 — Gather（收集）**
```
grep 搜索会话记录
检测过时/矛盾记忆
识别新模式
```

**Phase 3 — Consolidate（整合）**
```
合并重复记忆
更新过时记忆
创建新记忆文件
相对日期 → 绝对日期
删除矛盾内容
```

**Phase 4 — Prune（修剪）**
```
更新 MEMORY.md
保持 < 200 行 / 25KB
移除过时指针
降级冗长条目
```

---

## 📚 记忆模板示例

### user 模板
```markdown
---
name: 用户偏好-代码风格
description: 用户偏好简洁的函数式编程风格
type: user
created: 2026-04-06
---
用户偏好函数式编程，避免过度使用类。
倾向于使用纯函数和不可变数据结构。
```

### feedback 模板
```markdown
---
name: 反馈-代码注释
description: 避免过度注释，代码应自解释
type: feedback
created: 2026-04-06
---
**Why**: 过度注释增加维护成本，且容易与代码脱节
**How to apply**: 仅在复杂逻辑处添加注释，说明"为什么"
```

### project 模板
```markdown
---
name: 项目-架构约束
description: 使用 monorepo 结构，包管理器为 pnpm
type: project
created: 2026-04-06
---
项目采用 monorepo 结构，使用 pnpm workspaces。
每个包独立发布，遵循语义化版本。
```

### reference 模板
```markdown
---
name: 参考-API文档
description: API 文档位于 Confluence
type: reference
created: 2026-04-06
---
API 文档：https://confluence.example.com/api-docs
更新频率：每周
负责人：架构组
```

---

## ❓ 常见问题

**Q: 记忆太多怎么办？**
A: 定期执行 consolidate，合并重复、删除过时

**Q: 记忆之间矛盾怎么办？**
A: consolidate 时识别矛盾，保留最新/最准确的

**Q: 如何跨项目共享记忆？**
A: user 类型记忆可放在全局目录，其他项目引用

**Q: MEMORY.md 超过限制怎么办？**
A: consolidate 时修剪，移除过时指针、降级冗长条目