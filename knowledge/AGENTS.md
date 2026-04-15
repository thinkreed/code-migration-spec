# Knowledge Library

## OVERVIEW
迁移知识库，存储平台/语言/框架的映射规则和示例。

## STRUCTURE

```
knowledge/
├── AGENTS.md        # 本文件，知识库入口
├── platforms/       # 平台映射知识
│   ├── AGENTS.md
│   └── android-harmonyos/
│       └── AGENTS.md
│
├── languages/       # 语言映射知识
│   ├── AGENTS.md
│   └── java-kotlin/
│       └── AGENTS.md
│
└── frameworks/      # 框架映射知识
│   ├── AGENTS.md
│   └── react-vue/
│       └── AGENTS.md
```

## KNOWLEDGE TYPES

| 目录 | 内容 | 用途 |
|------|------|------|
| `platforms/` | 平台级映射 | Android→HarmonyOS、iOS→Flutter 等 |
| `languages/` | 语言级映射 | Java→Kotlin、JavaScript→TypeScript 等 |
| `frameworks/` | 框架级映射 | React→Vue、Spring→Spring Boot 等 |

## KNOWLEDGE FORMAT

每个知识单元遵循统一格式：

```markdown
# [Source] → [Target] Knowledge

## PLATFORM/LANGUAGE/FRAMEWORK MAPPING
| Source | Target | Notes |
|--------|--------|-------|

## API MAPPING
```yaml
- source: [source_api]
  target: [target_api]
  transform:
    - [source_method] → [target_method]
```

## EXAMPLES
[Source Code Example]
[Target Code Example]
```

## WHERE TO LOOK

| 需求 | 位置 |
|------|------|
| Android→HarmonyOS | `knowledge/platforms/android-harmonyos/` |
| Java→Kotlin | `knowledge/languages/java-kotlin/` |
| React→Vue | `knowledge/frameworks/react-vue/` |

## USAGE

1. 确定迁移源和目标
2. 进入对应知识目录
3. 查询映射规则
4. 参考示例代码

## NOTES

- 知识库可按需扩展
- 每个知识单元独立可读
- 映射规则需定期更新