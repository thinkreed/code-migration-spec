# Framework Knowledge

## OVERVIEW
框架级映射知识，定义不同框架之间的组件、API、架构映射。

## AVAILABLE MAPPINGS

| 源框架 | 目标框架 | 状态 | 位置 |
|--------|----------|------|------|
| React | Vue | 📝 待定义 | `react-vue/` |
| Spring | Spring Boot | 📝 待定义 | `spring-springboot/` |
| RxJava | Coroutines | 📝 待定义 | `rxjava-coroutines/` |

## FRAMEWORK MAPPING CATEGORIES

| 类别 | 说明 |
|------|------|
| 核心概念 | 框架核心概念对应 |
| API映射 | 主要API对应关系 |
| 状态管理 | 状态管理方案映射 |
| 依赖注入 | DI方案映射 |

## WHERE TO LOOK

| 查询内容 | 位置 |
|----------|------|
| React→Vue | `react-vue/AGENTS.md` |

## EXTENSION

添加新框架映射：
1. 创建目录 `knowledge/frameworks/<source>-<target>/`
2. 创建 `AGENTS.md` 定义映射规则
3. 添加 API 和架构示例

## NOTES

- 框架映射关注 API 和架构
- 需与平台/语言映射配合使用