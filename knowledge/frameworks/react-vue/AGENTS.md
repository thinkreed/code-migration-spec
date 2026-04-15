# React → Vue Knowledge

## OVERVIEW
React 到 Vue 的框架映射知识。

## CORE CONCEPT MAPPING

| React | Vue | Notes |
|-------|-----|-------|
| Component | Component | 组件概念相同 |
| Props | Props | 属性传递 |
| State | Reactive Data | 状态管理 |
| useEffect | watch / onMounted | 副作用处理 |
| Context | Provide/Inject | 跨层级传递 |
| Hooks | Composition API | 组合式 API |

## COMPONENT MAPPING

| React | Vue | Notes |
|-------|-----|-------|
| Class Component | Options API | 类组件 → 选项 API |
| Function Component | Composition API | 函数组件 → 组合 API |
| JSX | Template + SFC | JSX → Vue 模板 |

## LIFECYCLE MAPPING

| React | Vue | Notes |
|-------|-----|-------|
| constructor | created | 创建阶段 |
| componentDidMount | onMounted | 挂载完成 |
| componentDidUpdate | onUpdated | 更新完成 |
| componentWillUnmount | onUnmounted | 卸载前 |
| useEffect(() => {}, []) | onMounted | 初始化副作用 |
| useEffect(() => {}) | watch / onUpdated | 更新副作用 |
| useEffect(() => { return () => {} }) | onUnmounted | 清理副作用 |

## STATE MANAGEMENT MAPPING

| React | Vue | Notes |
|-------|-----|-------|
| useState | ref / reactive | 本地状态 |
| useReducer | Pinia / Vuex | 全局状态 |
| Context + Provider | Provide/Inject | 跨层级状态 |
| Redux | Pinia | 全局状态管理 |

## RENDER MAPPING

| React | Vue | Notes |
|-------|-----|-------|
| JSX | Template | 模板语法 |
| `{expression}` | `{{ expression }}` | 表达式 |
| `className` | `class` | 类名绑定 |
| `style={{ color: 'red' }}` | `:style="{ color: 'red' }"` | 样式绑定 |
| `onClick={handler}` | `@click="handler"` | 事件绑定 |
| `{condition && <A/>}` | `v-if="condition"` | 条件渲染 |
| `{list.map(item => <X key={item.id} />)}` | `v-for="item in list"` | 列表渲染 |

## CODE EXAMPLES

### 组件定义

**React**
```jsx
import React, { useState, useEffect } from 'react';

function Counter({ initialCount }) {
  const [count, setCount] = useState(initialCount);

  useEffect(() => {
    console.log('Mounted');
    return () => console.log('Unmounted');
  }, []);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

**Vue (Composition API)**
```vue
<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const props = defineProps(['initialCount']);
const count = ref(props.initialCount);

const increment = () => {
  count.value++;
};

onMounted(() => console.log('Mounted'));
onUnmounted(() => console.log('Unmounted'));
</script>
```

### 条件和列表渲染

**React**
```jsx
function List({ items, showList }) {
  return (
    <div>
      {showList && (
        <ul>
          {items.map(item => (
            <li key={item.id}>{item.name}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

**Vue**
```vue
<template>
  <div>
    <ul v-if="showList">
      <li v-for="item in items" :key="item.id">
        {{ item.name }}
      </li>
    </ul>
  </div>
</template>

<script setup>
defineProps(['items', 'showList']);
</script>
```

### 状态管理

**React (useState)**
```jsx
const [user, setUser] = useState({ name: 'John', age: 25 });
const updateName = (newName) => {
  setUser({ ...user, name: newName });
};
```

**Vue (reactive)**
```vue
<script setup>
import { reactive } from 'vue';

const user = reactive({ name: 'John', age: 25 });
const updateName = (newName) => {
  user.name = newName;
};
</script>
```

## NOTES

- Vue 使用 Template 语法，React 使用 JSX
- Vue 响应式自动追踪，React 需显式 setState
- Vue Composition API 与 React Hooks 相似
- Vue 单文件组件 (SFC) 整合模板、脚本、样式