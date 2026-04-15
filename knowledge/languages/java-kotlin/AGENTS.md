# Java → Kotlin Knowledge

## OVERVIEW
Java 到 Kotlin 的语言映射知识。

## SYNTAX MAPPING

| Java | Kotlin | Notes |
|------|--------|-------|
| `class MyClass { }` | `class MyClass` | 默认 public |
| `interface MyInterface { }` | `interface MyInterface` | 相同 |
| `public void method()` | `fun method()` | 函数关键字 |
| `String name;` | `var name: String` | 类型后置 |
| `final String name;` | `val name: String` | 不可变 |
| `null` | `null` / `?` 类型 | 空安全 |

## NULL SAFETY

| Java | Kotlin | Notes |
|------|--------|-------|
| `String name = null;` | `var name: String? = null` | 可空类型 |
| `if (name != null) { }` | `name?.let { }` | 安全调用 |
| `name.toString()` | `name?.toString()` | 安全调用 |
| `name.toString()` | `name!!.toString()` | 强制非空 |

## COLLECTION MAPPING

| Java | Kotlin | Notes |
|------|--------|-------|
| `List<String>` | `List<String>` | 相同 |
| `ArrayList<String>()` | `mutableListOf<String>()` | 可变列表 |
| `Arrays.asList()` | `listOf()` | 不可变列表 |
| `Map<String, Integer>` | `Map<String, Int>` | 相同 |
| `HashMap<String, Integer>()` | `mutableMapOf<String, Int>()` | 可变 Map |

## TYPE MAPPING

| Java | Kotlin | Notes |
|------|--------|-------|
| `int` | `Int` | 基本类型 |
| `long` | `Long` | 基本类型 |
| `double` | `Double` | 基本类型 |
| `float` | `Float` | 基本类型 |
| `boolean` | `Boolean` | 基本类型 |
| `Object` | `Any` | 顶层类型 |
| `void` | `Unit` | 无返回值 |

## FUNCTION MAPPING

| Java | Kotlin | Notes |
|------|--------|-------|
| `public int add(int a, int b)` | `fun add(a: Int, b: Int): Int` | 函数声明 |
| `private void log()` | `private fun log()` | 私有函数 |
| `static void util()` | `fun util()` (顶层函数) | 静态函数 |
| `void onClick(View v)` | `fun onClick(v: View)` | 回调函数 |

## CLASS MAPPING

| Java | Kotlin | Notes |
|------|--------|-------|
| `class Person { String name; }` | `class Person(var name: String)` | 主构造器 |
| `new Person("John")` | `Person("John")` | 无 new 关键字 |
| `getter/setter` | `property` | 自动生成 |
| `equals/hashCode` | `data class` | 自动生成 |

## CODE EXAMPLES

### 类定义

**Java**
```java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }
}
```

**Kotlin**
```kotlin
class Person(var name: String, var age: Int)
// 或
data class Person(var name: String, var age: Int)
```

### 函数定义

**Java**
```java
public int calculate(int a, int b) {
    return a + b;
}

public void print(String message) {
    System.out.println(message);
}
```

**Kotlin**
```kotlin
fun calculate(a: Int, b: Int): Int = a + b

fun print(message: String) {
    println(message)
}
```

### 空安全处理

**Java**
```java
String name = getName();
if (name != null) {
    int length = name.length();
    System.out.println(length);
}
```

**Kotlin**
```kotlin
val name: String? = getName()
name?.let {
    val length = it.length
    println(length)
}
// 或
val length = name?.length ?: 0
```

### 集合操作

**Java**
```java
List<String> names = new ArrayList<>();
names.add("John");
names.add("Jane");
for (String name : names) {
    System.out.println(name);
}
```

**Kotlin**
```kotlin
val names = mutableListOf("John", "Jane")
names.forEach { println(it) }
// 或
names.map { it.toUpperCase() }.forEach { println(it) }
```

## NOTES

- Kotlin 默认空安全，需显式声明可空类型
- Kotlin 简化类定义，支持 data class
- Kotlin 支持顶层函数，无需 static
- Kotlin 类型系统更严格，需注意类型转换