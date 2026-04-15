# Preparation Skill

## OVERVIEW
准备阶段技能，完成代码迁移的前期准备工作。

## INPUTS
| 名称 | 类型 | 必需 | 说明 |
|------|------|------|------|
| repo_url | string | ✓ | 源码仓库地址 |
| target_dir | string | ✓ | 本地存放路径 |
| domain_knowledge | artifact | - | 业务领域知识文档 |

## OUTPUTS
| 名称 | 类型 | 格式 | 说明 |
|------|------|------|------|
| source_code | artifact | directory | 克隆的源码目录 |
| knowledge_base | artifact | directory | 构建的知识库 |
| analysis_notes | artifact | markdown | 代码阅读笔记 |

## STEPS
1. **clone_repo**: 克隆源码仓库
2. **load_knowledge**: 加载业务领域知识
3. **read_code**: 进行代码阅读分析

## RESOURCES
| 资源 | 路径 | 用途 |
|------|------|------|
| 知识模板 | `templates/knowledge_template.md` | 业务知识格式 |

## WHERE TO LOOK
| 任务 | 文件 |
|------|------|
| 执行步骤 | `SKILL.md` |
| 渐进指引 | `GUIDE.md` |

## NOTES
- 确保 Git 已安装且配置正确权限
- 业务领域知识文档使用 Markdown 格式
- 代码阅读分模块进行，逐步沉淀结果