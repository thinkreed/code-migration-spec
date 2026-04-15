# Task Splitting Skill

## OVERVIEW
将项目总结拆解为可执行的迁移任务清单。

## STEP 1: ARCHITECTURE TASKS

按四层架构拆解：
| 层次 | 内容 | 示例 |
|------|------|------|
| 实体层 | 数据模型、DTO | Java Bean → Kotlin Data Class |
| 用例层 | 业务逻辑 | UseCase → 对应平台实现 |
| 转换层 | 适配器、映射 | ViewModel 转换 |
| 框架层 | 基础设施 | DI、路由 |

## STEP 2: LOGIC TASKS

按三类逻辑拆解：
| 类型 | 内容 | 检查点 |
|------|------|--------|
| 启动链路 | App 初始化 | 依赖顺序 |
| 核心业务 | 主要功能流 | 等价性 |
| 页面逻辑 | UI 交互流 | 还原度 |

## STEP 3: TASK ORGANIZATION

### 任务格式
```yaml
id: task-001
type: architecture|logic
layer: entity|usecase|transform|framework
source: path/to/source
target: path/to/target
priority: high|medium|low
dependencies: [task-000]
```

### 优先级规则
- **high**: 核心模型、基础框架
- **medium**: 业务逻辑、页面实现
- **low**: 工具类、辅助功能

## COMPLETION CHECK
- [ ] 所有架构任务已识别
- [ ] 所有逻辑任务已识别
- [ ] 依赖关系已明确
- [ ] 优先级已分配
- [ ] 任务清单已生成

**模板**: `templates/task_template.md`
