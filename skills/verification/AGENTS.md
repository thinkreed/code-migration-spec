# Verification Skill

## OVERVIEW
验证阶段技能，确保迁移后的代码符合规范、安全可靠、能够正常运行。

## INPUTS
| 名称 | 类型 | 必需 | 说明 |
|------|------|------|------|
| target_code | artifact | ✓ | 迁移后的代码 |
| conversion_log | artifact | ✓ | 转换过程日志 |
| source_ui_design | artifact | - | 源项目UI设计稿（用于UI还原度检查） |

## OUTPUTS
| 名称 | 类型 | 格式 | 说明 |
|------|------|------|------|
| module_report | artifact | markdown | 模块验证报告 |
| security_report | artifact | markdown | 安全检查报告 |
| integration_report | artifact | markdown | 集成检查报告 |
| ui_comparison_report | artifact | markdown | UI还原度对比报告 |
| test_report | artifact | markdown | 测试执行报告 |

## STEPS
1. **module_verify**: 模块验证（代码规范、编译验证、业务逻辑）
2. **security_check**: 安全检查（漏洞扫描、敏感信息检测、权限检查）★新增
3. **integration_check**: 集成检查（项目编译、测试执行）
4. **ui_comparison**: UI还原度检查（使用 glm-5v-turbo 模型）★指定模型
5. **performance_analysis**: 性能分析

## SECURITY CHECK ITEMS

| 检查项 | 说明 | 严重等级 |
|--------|------|----------|
| 漏洞扫描 | 已知安全漏洞 | 高 |
| 敏感信息检测 | 硬编码密钥、密码 | 高 |
| 权限检查 | 权限配置合理性 | 中 |
| 输入验证 | SQL注入、XSS | 高 |
| 加密检查 | 加密实现正确性 | 高 |
| API安全 | API调用安全性 | 高 |

## UI COMPARISON MODEL
**指定模型**：`glm-5v-turbo`

此模型具备 UI 设计稿理解能力，可用于：
- 布局对比分析
- 颜色方案对比
- 字体样式对比
- 组件映射验证
- 交互效果对比

## UI RESTORATION DIMENSIONS

| 维度 | 权重 | 说明 |
|------|------|------|
| 布局还原 | 30% | 页面结构一致性 |
| 颜色还原 | 20% | 颜色方案一致性 |
| 字体还原 | 15% | 字体大小、样式 |
| 组件还原 | 25% | UI组件正确映射 |
| 交互还原 | 10% | 交互效果一致 |

## WHERE TO LOOK
| 任务 | 文件 |
|------|------|
| 执行步骤 | `SKILL.md` |
| 渐进指引 | `GUIDE.md` |

## NOTES
- 模块验证需在代码转换完成后执行
- 安全检查需优先执行，严重问题阻断交付
- **UI还原度检查必须使用 glm-5v-turbo 模型**
- 集成检查需在所有模块验证通过后执行
- 性能分析需在测试环境中进行