# 预处理阶段渐进式引导

## 📍 当前位置

```
准备 → [预处理] → 拆解 → 设计 → 执行 → 验证 → 交付
          ↑
       当前阶段
```

## 🎯 目标

生成项目总结和风险识别报告：
- 汇总分析结果
- 形成项目总结
- **大文件分割处理** ★新增
- 识别迁移风险

---

## 步骤一：汇总分析

### 整合内容
| 来源 | 内容 |
|------|------|
| 准备阶段 | 架构分析、依赖清单 |
| 知识库 | 业务领域知识 |

### 输出框架
```
项目概述
  - 名称、目的、技术栈
架构设计
  - 模块划分、组件关系
关键业务流程
  - 核心功能、数据流
主要模块说明
  - 各模块职责
```

---

## 步骤二：生成总结

### 使用模板
参考 `templates/summary_template.md`

### 填写内容
- 项目概述
- 架构设计
- 业务流程
- 模块说明

---

## 步骤三：大文件分割处理 ★新增

### 📍 阈值判断

```
文件行数 > 500 行 → 需要分割
文件行数 ≤ 500 行 → 跳过
```

### 📍 处理流程

```
┌─────────────────────────────────────────────────────────────┐
│                    大文件分割处理                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   大文件 (1200行)                                            │
│        │                                                     │
│        ▼                                                     │
│   ┌────────────────────────────────────┐                    │
│   │ 分析文件结构                        │                    │
│   │ - 识别函数/方法边界                 │                    │
│   │ - 分析依赖关系                      │                    │
│   │ - 确定分割方案                      │                    │
│   └────────────────────────────────────┘                    │
│        │                                                     │
│        ▼                                                     │
│   ┌────────────────────────────────────┐                    │
│   │ 执行分割                            │                    │
│   │ - 主文件保留框架和索引              │                    │
│   │ - 核心逻辑抽离为小文件              │                    │
│   └────────────────────────────────────┘                    │
│        │                                                     │
│        ▼                                                     │
│   ┌────────────────────────────────────┐                    │
│   │ 生成摘要                            │                    │
│   │ - 功能描述                          │                    │
│   │ - 输入输出                          │                    │
│   │ - 依赖关系                          │                    │
│   └────────────────────────────────────┘                    │
│        │                                                     │
│        ▼                                                     │
│   小文件集合 (100-200行/个) + 分割索引                       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 📍 分割示例

**原文件：LargeFile.java (1200行)**

```java
// LargeFile.java - 原始大文件
public class LargeFile {
    // 导入声明...
    // 类成员变量...
    
    public ConfigData loadData(String filePath) {
        // 45行代码...
    }
    
    public void processItem(Item item) {
        // 80行代码...
    }
    
    public boolean validateResult(Result result) {
        // 35行代码...
    }
    
    // 更多方法...
}
```

**分割后：**

```
split/LargeFile/
├── LargeFile_framework.java    # 框架文件 (50行)
├── LargeFile_loadData.java     # loadData方法 (45行)
├── LargeFile_processItem.java  # processItem方法 (80行)
└── LargeFile_validateResult.java # validateResult方法 (35行)
```

**主文件（框架）：**

```java
// LargeFile_framework.java
package com.example;

/**
 * 大文件框架 - 详细实现见 split/ 目录
 * 
 * @see LargeFile_loadData - 加载配置数据
 * @see LargeFile_processItem - 处理数据项
 * @see LargeFile_validateResult - 验证结果
 */
public class LargeFile {
    // 成员变量声明
    private ConfigData config;
    private List<Item> items;
    
    // 方法签名 + 实现引用
    public ConfigData loadData(String filePath) {
        // 实现: LargeFile_loadData.java
        return LargeFile_loadData.execute(this, filePath);
    }
    
    public void processItem(Item item) {
        // 实现: LargeFile_processItem.java
        LargeFile_processItem.execute(this, item);
    }
    
    public boolean validateResult(Result result) {
        // 实现: LargeFile_validateResult.java
        return LargeFile_validateResult.execute(this, result);
    }
}
```

**小文件 + 摘要：**

```markdown
# 函数：loadData

## 摘要
**功能**：从配置文件加载用户数据，支持JSON和XML格式
**输入**：filePath (String) - 配置文件路径
**输出**：ConfigData - 解析后的配置对象
**异常**：FileNotFoundException - 文件不存在时抛出
**依赖**：JSONParser, XMLParser
**调用链**：MainApplication.init() → loadData()

## 源代码
```java
public ConfigData loadData(String filePath) throws FileNotFoundException {
    File file = new File(filePath);
    if (!file.exists()) {
        throw new FileNotFoundException("Config file not found: " + filePath);
    }
    
    String extension = getFileExtension(filePath);
    if ("json".equals(extension)) {
        return JSONParser.parse(file, ConfigData.class);
    } else if ("xml".equals(extension)) {
        return XMLParser.parse(file, ConfigData.class);
    }
    
    throw new IllegalArgumentException("Unsupported file format: " + extension);
}
```
```

### 📍 摘要生成要点

| 项目 | 要求 | 示例 |
|------|------|------|
| 功能描述 | 一句话核心功能 | 从配置文件加载用户数据 |
| 输入参数 | 名称+类型+含义 | filePath (String) 配置文件路径 |
| 输出返回 | 类型+含义 | ConfigData 解析后的配置对象 |
| 异常处理 | 异常类型+条件 | FileNotFoundException 文件不存在 |
| 依赖关系 | 外部类/函数 | JSONParser, XMLParser |
| 调用关系 | 调用链 | MainApplication.init() → loadData() |

---

## 步骤四：人工预审核

### 审核要点
| 检查项 | 说明 |
|--------|------|
| 准确性 | 总结是否正确反映项目 |
| 完整性 | 是否遗漏重要内容 |
| 风险识别 | 迁移可能遇到的问题 |
| 工作量 | 预估迁移时间 |
| **分割合理性** | 大文件分割是否合理 |

---

## ✅ 完成确认

| 检查项 | 状态 |
|--------|------|
| 项目总结已生成 | ? |
| 大文件已识别 | ? |
| 大文件已分割 | ? |
| 摘要已生成 | ? |
| 分割索引已生成 | ? |
| 风险已识别 | ? |
| 人工审核完成 | ? |

全部完成后进入「任务拆解阶段」