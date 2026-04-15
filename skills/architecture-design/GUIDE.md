# 架构设计阶段渐进式引导

## 📍 当前位置

```
准备 → 预处理 → 拆解 → [设计] → 执行 → 验证 → 交付
                          ↑
                       当前阶段
```

## 🎯 目标

设计迁移执行架构：
- 多Agent架构设计
- Skills装载
- 协作关系定义

---

## 步骤一：设计Agent架构

### 四种角色

```
┌─────────────────────────────────────────┐
│           Orchestrator                   │
│         任务分配、进度管理                │
└─────────────────┬───────────────────────┘
                  ↓
    ┌─────────────┼─────────────┐
    ↓             ↓             ↓
┌─────────┐ ┌───────────┐ ┌───────────┐
│ Analyst │ │ Converter │ │ Validator │
│ 分析师  │ │  转换者   │ │  验证者   │
└─────────┘ └───────────┘ └───────────┘
```

### 各角色职责
| 角色 | 输入 | 输出 |
|------|------|------|
| Orchestrator | 任务计划 | 任务分配 |
| Analyst | 源代码 | 分析报告 |
| Converter | 分析报告 | 目标代码 |
| Validator | 目标代码 | 验证报告 |

---

## 步骤二：装载Skills

### 技能映射
| Agent | 技能 |
|-------|------|
| Orchestrator | task-management, progress-tracking |
| Analyst | code-analysis, architecture-assessment |
| Converter | code-conversion, language-migration |
| Validator | code-verification, testing |

### 加载顺序
```
优先本地 → 其次搜索 → 最后创建
```

---

## 步骤三：定义协作关系

### 数据流转
```
任务计划 → Orchestrator → Analyst → Converter → Validator → 结果
```

### 异常处理
- 分析失败 → 返回 Orchestrator 重分配
- 转换失败 → 返回 Analyst 补充分析
- 验证失败 → 返回 Converter 修正

---

## ✅ 完成确认

| 检查项 | 状态 |
|--------|------|
| Agent架构已设计 | ? |
| Skills已装载 | ? |
| 协作关系已定义 | ? |

全部完成后进入「执行转换阶段」