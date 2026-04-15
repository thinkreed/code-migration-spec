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
- 每次对话开始时
- 用户询问过往信息时

**执行步骤**：

1. **读取索引文件**
- 读取 `memory/MEMORY.md`
- 获取所有记忆指针

2. **判断相关性**
- 根据当前查询选择相关记忆
- 最多选择 5 个最相关的记忆

3. **加载主题文件**
- 读取选中的记忆文件
- 注入当前上下文

4. **格式化输出**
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