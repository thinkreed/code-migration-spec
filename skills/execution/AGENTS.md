# Execution Skill

## OVERVIEW
执行转换阶段技能，完成代码从源语言/框架到目标语言/框架的转换。支持摘要优先生成策略。

## INPUTS
| 名称 | 类型 | 必需 | 说明 |
|------|------|------|------|
| source_code | artifact | ✓ | 源代码目录 |
| agent_architecture | artifact | ✓ | Agent架构设计 |
| knowledge_base | artifact | ✓ | 迁移知识库 |
| split_index | artifact | - | 大文件分割索引 |
| code_summaries | artifact | - | 分割代码文件摘要集合 |

## OUTPUTS
| 名称 | 类型 | 格式 | 说明 |
|------|------|------|------|
| target_code | artifact | directory | 迁移后的代码 |
| conversion_log | artifact | markdown | 转换过程日志 |
| verification_notes | artifact | markdown | 逻辑验证备注 |

## STEPS
1. **file_analysis**: 文件分析（依赖收集、AST解析、逻辑分析、分割索引检查）
2. **code_generation**: 代码生成（摘要优先策略）★核心
3. **logic_verification**: 逻辑一致性验证 ★新增
4. **module_check**: 模块检查（接口一致性、资源完整性）

## CODE GENERATION STRATEGY

### 普通文件（≤500行）
```
源文件 → 知识库映射 → 目标代码
```

### 大文件（已分割）★摘要优先
```
分割索引 + 摘要
    ↓
框架文件 → 获取结构
    ↓
摘要生成 → 目标代码
    ↓
逻辑验证 ─┬─ 一致 → 完成
          └─ 不一致 → 读取源文件 → 精细微调 → 验证
```

## SUMMARY-FIRST STRATEGY

### 优势
| 项目 | 说明 |
|------|------|
| Token效率 | 摘要通常 100-200 tokens，源文件可能 1000+ tokens |
| 生成速度 | 摘要信息精炼，LLM理解更快 |
| 准确性 | 关键信息已提取，减少理解偏差 |

### 验证要点
| 验证项 | 说明 |
|--------|------|
| 功能一致性 | 摘要描述 vs 生成代码功能 |
| 输入输出 | 参数类型、返回值类型 |
| 异常处理 | 异常类型和条件 |
| 依赖关系 | 外部依赖调用 |

### 统计指标
```
摘要直接生成率 = 摘要直接生成数 / 总函数数
源文件修正率 = 需源文件修正数 / 总函数数
```

## WHERE TO LOOK
| 任务 | 文件 |
|------|------|
| 执行步骤 | `SKILL.md` |
| 渐进指引 | `GUIDE.md` |
| 知识查询 | `knowledge/AGENTS.md` |

## NOTES
- 代码生成需检查分割索引确定策略
- 摘要优先生成可大幅降低token消耗
- 逻辑验证必须执行，不可跳过
- 不一致时必须读取源文件修正
- 知识库映射是代码转换的关键依据