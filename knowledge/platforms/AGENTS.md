# Platform Knowledge

## OVERVIEW
平台级映射知识，定义不同平台之间的组件、生命周期、架构映射。

## AVAILABLE MAPPINGS

| 源平台 | 目标平台 | 状态 | 位置 |
|--------|----------|------|------|
| Android | HarmonyOS | ✅ 已定义 | `android-harmonyos/` |
| iOS | Flutter | 📝 待定义 | `ios-flutter/` |
| Web | Mobile | 📝 待定义 | `web-mobile/` |

## PLATFORM MAPPING CATEGORIES

| 类别 | 说明 |
|------|------|
| 生命周期 | Activity/Fragment → Ability/Page |
| UI组件 | RecyclerView → ListContainer |
| 数据存储 | SQLite → Preferences/DataStore |
| 网络 | Retrofit → HTTP Client |
| 导航 | Navigation Component → Router |

## WHERE TO LOOK

| 查询内容 | 位置 |
|----------|------|
| Android→HarmonyOS | `android-harmonyos/AGENTS.md` |

## EXTENSION

添加新平台映射：
1. 创建目录 `knowledge/platforms/<source>-<target>/`
2. 创建 `AGENTS.md` 定义映射规则
3. 添加示例代码

## NOTES

- 平台映射是最顶级的映射
- 需与语言/框架映射配合使用