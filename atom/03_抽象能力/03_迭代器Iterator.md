# 迭代器 Iterator

> 🦀 Rust fd 源码学习 - 原子化知识点 03（抽象能力篇）

---

## 1. 【30字核心】

**迭代器是 Rust 惰性序列处理的核心抽象，通过链式调用实现零成本的函数式数据处理，是 fd 文件遍历的基石。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### 迭代器的第一性原理 🎯

#### 1. 最基础的定义

**迭代器 = 能逐个产生值的对象**

仅此而已！迭代器就是一个实现了 `next()` 方法的对象，每次调用返回下一个值或 `None`。

```rust
// Iterator trait 的核心定义
trait Iterator {
    type Item;  // 产生的值的类型
    fn next(&mut self) -> Option<Self::Item>;  // 核心方法
}
```

这就是迭代器的全部本质——一个能不断产生值直到结束的"值生成器"。

#### 2. 为什么需要迭代器？

**核心问题：如何优雅地处理序列数据？**

没有迭代器时：

```rust
// 传统循环：手动管理索引
let arr = vec![1, 2, 3, 4, 5];
let mut i = 0;
while i < arr.len() {
    let doubled = arr[i] * 2;
    println!("{}", doubled);
    i += 1;
}
// 问题：
// 1. 代码冗长，容易出错（边界问题）
// 2. 无法链式组合操作
// 3. 立即执行，无法延迟计算
```

有迭代器后：

```rust
// 迭代器：声明式、链式、惰性
arr.iter()
    .map(|x| x * 2)
    .filter(|x| *x > 4)
    .for_each(|x| println!("{}", x));
// 优点：
// 1. 代码简洁，意图清晰
// 2. 链式组合，像流水线
// 3. 惰性求值，按需计算
```

#### 3. 迭代器的三层价值

##### 价值1：惰性求值（Lazy Evaluation）

迭代器适配器不立即执行，只有在消费时才计算：

```rust
let numbers = vec![1, 2, 3, 4, 5];

// 这一行不会执行任何计算！只是构建了一个"计划"
let iter = numbers.iter()
    .map(|x| {
        println!("mapping {}", x);  // 不会打印！
        x * 2
    })
    .filter(|x| *x > 4);

// 只有消费时才执行
let result: Vec<_> = iter.collect();  // 现在才打印
```

**为什么惰性求值重要？**
- 避免不必要的计算
- 可以处理无限序列
- 减少中间数据的内存分配

##### 价值2：零成本抽象（Zero-Cost Abstraction）

迭代器链式调用编译后的性能与手写循环相同：

```rust
// 迭代器写法
let sum: i32 = (1..100)
    .filter(|x| x % 2 == 0)
    .map(|x| x * x)
    .sum();

// 编译后等价于手写循环
let mut sum = 0;
for x in 1..100 {
    if x % 2 == 0 {
        sum += x * x;
    }
}
```

Rust 编译器会将迭代器链**内联**成一个高效的循环，没有任何运行时开销。

##### 价值3：组合性（Composability）

迭代器方法可以像乐高一样自由组合：

```rust
// 任意组合适配器，构建复杂的数据处理管道
files.iter()
    .filter(|f| f.is_file())           // 过滤文件
    .map(|f| f.path())                 // 提取路径
    .filter(|p| p.extension() == Some("rs".as_ref()))  // 过滤扩展名
    .take(10)                          // 只取前10个
    .enumerate()                       // 添加索引
    .for_each(|(i, p)| println!("{}: {}", i, p.display()));
```

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**

```
1. fd 需要遍历目录树
   ↓
2. walkdir 库返回目录条目的迭代器
   ↓
3. 需要过滤符合条件的文件 → 使用 filter()
   ↓
4. 需要处理可能的错误 → 使用 filter_map()
   ↓
5. 需要限制结果数量 → 使用 take()
   ↓
6. 需要输出结果 → 使用 for_each() 或 collect()
   ↓
7. fd 的核心就是一个迭代器管道！
```

**fd 源码简化示例：**

```rust
// fd 的核心搜索逻辑（简化）
WalkDir::new(&path)
    .into_iter()
    .filter_map(|entry| entry.ok())  // 过滤错误
    .filter(|entry| matcher.matches(entry))  // 应用匹配器
    .for_each(|entry| output.print(entry));  // 输出结果
```

#### 5. 一句话总结第一性原理

**迭代器是"值的惰性生成器"，通过 `next()` 方法逐个产生值；链式适配器让数据处理像流水线一样组合，编译器保证零运行时开销。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：Iterator trait 与 next() 方法 📐

**Iterator trait 是 Rust 迭代器系统的核心，只需实现一个方法：`next()`。**

```rust
pub trait Iterator {
    type Item;  // 关联类型：迭代器产生的值的类型

    fn next(&mut self) -> Option<Self::Item>;  // 唯一必须实现的方法

    // 下面是几十个有默认实现的方法：map, filter, fold, collect...
}
```

**next() 的语义：**
- 返回 `Some(value)`：还有值
- 返回 `None`：迭代结束

**手动调用 next()：**

```rust
let v = vec![1, 2, 3];
let mut iter = v.iter();

assert_eq!(iter.next(), Some(&1));
assert_eq!(iter.next(), Some(&2));
assert_eq!(iter.next(), Some(&3));
assert_eq!(iter.next(), None);  // 迭代结束
assert_eq!(iter.next(), None);  // 继续返回 None
```

**for 循环的本质：**

```rust
// for 循环
for x in vec![1, 2, 3] {
    println!("{}", x);
}

// 等价于
let mut iter = vec![1, 2, 3].into_iter();
loop {
    match iter.next() {
        Some(x) => println!("{}", x),
        None => break,
    }
}
```

**在 fd 源码中的应用：**

```rust
// fd 中目录遍历的核心
let walker = WalkDir::new(path).into_iter();

// WalkDir 实现了 IntoIterator，返回一个 Iterator
// 每次 next() 返回一个目录条目或 None
for entry in walker {
    // 处理每个条目
}
```

---

### 核心概念2：创建迭代器的三种方式 🔧

**Rust 集合类型通常提供三种创建迭代器的方法：**

```rust
let v = vec![1, 2, 3];

// 1. iter(): 借用，产生 &T
for x in v.iter() {
    // x 的类型是 &i32
}
// v 仍然可用

// 2. iter_mut(): 可变借用，产生 &mut T
let mut v = vec![1, 2, 3];
for x in v.iter_mut() {
    *x *= 2;  // x 的类型是 &mut i32
}
// v 变成了 [2, 4, 6]

// 3. into_iter(): 获取所有权，产生 T
for x in v.into_iter() {
    // x 的类型是 i32（拥有所有权）
}
// v 已被消耗，不可用
```

**三种方式对比表：**

| 方法 | 产生类型 | 所有权 | 原集合 |
|------|----------|--------|--------|
| `iter()` | `&T` | 借用 | 仍可用 |
| `iter_mut()` | `&mut T` | 可变借用 | 可修改 |
| `into_iter()` | `T` | 转移 | 被消耗 |

**for 循环的隐式转换：**

```rust
let v = vec![1, 2, 3];

// for 循环会调用 into_iter()
for x in v { }  // v 被消耗

// 等价于
for x in v.into_iter() { }

// 如果想保留 v，需要显式借用
for x in &v { }  // 等价于 v.iter()
for x in &mut v { }  // 等价于 v.iter_mut()
```

**在 fd 源码中的应用：**

```rust
// fd 使用 into_iter() 获取所有权，因为每个条目只处理一次
for entry in WalkDir::new(path).into_iter() {
    // entry 是 Result<DirEntry, Error>，拥有所有权
}

// 如果需要多次遍历配置，使用 iter()
for pattern in config.patterns.iter() {
    // pattern 是 &Pattern
}
```

---

### 核心概念3：迭代器适配器（惰性转换）🔄

**适配器是返回新迭代器的方法，它们是惰性的——只有在消费时才执行。**

#### 转换类适配器

**map：转换每个元素**

```rust
let numbers = vec![1, 2, 3];
let doubled: Vec<_> = numbers.iter()
    .map(|x| x * 2)
    .collect();
// [2, 4, 6]
```

**flat_map：转换并展平**

```rust
let words = vec!["hello", "world"];
let chars: Vec<_> = words.iter()
    .flat_map(|s| s.chars())
    .collect();
// ['h', 'e', 'l', 'l', 'o', 'w', 'o', 'r', 'l', 'd']
```

**flatten：展平嵌套迭代器**

```rust
let nested = vec![vec![1, 2], vec![3, 4]];
let flat: Vec<_> = nested.into_iter()
    .flatten()
    .collect();
// [1, 2, 3, 4]
```

#### 过滤类适配器

**filter：保留满足条件的元素**

```rust
let numbers = vec![1, 2, 3, 4, 5];
let evens: Vec<_> = numbers.iter()
    .filter(|x| *x % 2 == 0)
    .collect();
// [&2, &4]
```

**filter_map：过滤 + 转换（常用于处理 Option/Result）**

```rust
let strings = vec!["1", "two", "3"];
let numbers: Vec<_> = strings.iter()
    .filter_map(|s| s.parse::<i32>().ok())
    .collect();
// [1, 3]  // "two" 被过滤掉
```

**take / skip：取前 N 个 / 跳过前 N 个**

```rust
let numbers = vec![1, 2, 3, 4, 5];

let first_three: Vec<_> = numbers.iter().take(3).collect();
// [&1, &2, &3]

let skip_two: Vec<_> = numbers.iter().skip(2).collect();
// [&3, &4, &5]
```

**take_while / skip_while：条件取/跳**

```rust
let numbers = vec![1, 2, 3, 4, 5, 1, 2];

let result: Vec<_> = numbers.iter()
    .take_while(|x| **x < 4)
    .collect();
// [&1, &2, &3]  // 遇到 4 就停止

let result: Vec<_> = numbers.iter()
    .skip_while(|x| **x < 4)
    .collect();
// [&4, &5, &1, &2]  // 跳过直到 >= 4
```

#### 组合类适配器

**chain：连接两个迭代器**

```rust
let a = vec![1, 2];
let b = vec![3, 4];
let combined: Vec<_> = a.iter().chain(b.iter()).collect();
// [&1, &2, &3, &4]
```

**zip：配对两个迭代器**

```rust
let names = vec!["Alice", "Bob"];
let ages = vec![30, 25];
let pairs: Vec<_> = names.iter().zip(ages.iter()).collect();
// [(&"Alice", &30), (&"Bob", &25)]
```

**enumerate：添加索引**

```rust
let chars = vec!['a', 'b', 'c'];
for (i, c) in chars.iter().enumerate() {
    println!("{}: {}", i, c);
}
// 0: a
// 1: b
// 2: c
```

#### 检查类适配器

**inspect：调试用，不改变元素**

```rust
let result: Vec<_> = (1..5)
    .inspect(|x| println!("before filter: {}", x))
    .filter(|x| x % 2 == 0)
    .inspect(|x| println!("after filter: {}", x))
    .collect();
```

**peekable：允许查看下一个元素而不消费**

```rust
let mut iter = vec![1, 2, 3].into_iter().peekable();

assert_eq!(iter.peek(), Some(&1));  // 查看但不消费
assert_eq!(iter.next(), Some(1));   // 现在消费
assert_eq!(iter.peek(), Some(&2));
```

#### 其他常用适配器

**rev：反转迭代器（需要 DoubleEndedIterator）**

```rust
let numbers = vec![1, 2, 3];
let reversed: Vec<_> = numbers.iter().rev().collect();
// [&3, &2, &1]
```

**cloned / copied：将 &T 转换为 T**

```rust
let numbers = vec![1, 2, 3];

// cloned: 调用 clone()
let owned: Vec<_> = numbers.iter().cloned().collect();

// copied: 用于 Copy 类型（更高效）
let owned: Vec<_> = numbers.iter().copied().collect();
```

**在 fd 源码中的应用：**

```rust
// fd 的过滤管道示例
WalkDir::new(path)
    .into_iter()
    .filter_map(|e| e.ok())           // 过滤错误
    .filter(|e| !is_hidden(e))        // 过滤隐藏文件
    .filter(|e| matches_pattern(e))   // 匹配模式
    .take(config.max_results)         // 限制结果数
    .for_each(|e| print_entry(e));    // 输出
```

---

### 核心概念4：消费者方法（触发求值）🔥

**消费者方法会"消费"迭代器，触发实际的计算。**

#### 收集类

**collect：收集到集合中**

```rust
// 收集到 Vec
let v: Vec<_> = (1..5).collect();

// 收集到 HashSet
use std::collections::HashSet;
let s: HashSet<_> = (1..5).collect();

// 收集到 String
let s: String = ['h', 'e', 'l', 'l', 'o'].iter().collect();

// Turbofish 语法
let v = (1..5).collect::<Vec<_>>();
```

**collect 处理 Result：**

```rust
let strings = vec!["1", "2", "3"];

// 将 Vec<Result<T, E>> 转换为 Result<Vec<T>, E>
let numbers: Result<Vec<i32>, _> = strings.iter()
    .map(|s| s.parse::<i32>())
    .collect();
// Ok([1, 2, 3])

let strings = vec!["1", "two", "3"];
let numbers: Result<Vec<i32>, _> = strings.iter()
    .map(|s| s.parse::<i32>())
    .collect();
// Err(ParseIntError)  // 遇到第一个错误就停止
```

#### 归约类

**fold：带初始值的归约**

```rust
let numbers = vec![1, 2, 3, 4, 5];

let sum = numbers.iter().fold(0, |acc, x| acc + x);
// 15

let product = numbers.iter().fold(1, |acc, x| acc * x);
// 120

// 可以改变类型
let concatenated = numbers.iter()
    .fold(String::new(), |acc, x| format!("{}{}", acc, x));
// "12345"
```

**reduce：无初始值的归约**

```rust
let numbers = vec![1, 2, 3, 4, 5];

let sum = numbers.iter().copied().reduce(|acc, x| acc + x);
// Some(15)

let empty: Vec<i32> = vec![];
let sum = empty.iter().copied().reduce(|acc, x| acc + x);
// None  // 空迭代器返回 None
```

**sum / product：数值归约**

```rust
let numbers = vec![1, 2, 3, 4, 5];

let sum: i32 = numbers.iter().sum();
// 15

let product: i32 = numbers.iter().product();
// 120
```

#### 查找类

**find：查找第一个满足条件的元素**

```rust
let numbers = vec![1, 2, 3, 4, 5];

let first_even = numbers.iter().find(|x| *x % 2 == 0);
// Some(&2)
```

**position：查找第一个满足条件的索引**

```rust
let numbers = vec![1, 2, 3, 4, 5];

let pos = numbers.iter().position(|x| *x == 3);
// Some(2)
```

**any / all：存在/全部检查**

```rust
let numbers = vec![1, 2, 3, 4, 5];

let has_even = numbers.iter().any(|x| x % 2 == 0);
// true

let all_positive = numbers.iter().all(|x| *x > 0);
// true
```

#### 其他消费者

**count：计数**

```rust
let count = (1..100).filter(|x| x % 2 == 0).count();
// 49
```

**for_each：遍历执行**

```rust
(1..5).for_each(|x| println!("{}", x));
// 比 for 循环更适合链式调用
```

**last / nth：获取特定位置**

```rust
let numbers = vec![1, 2, 3, 4, 5];

let last = numbers.iter().last();
// Some(&5)

let third = numbers.iter().nth(2);
// Some(&3)
```

**max / min：最值**

```rust
let numbers = vec![3, 1, 4, 1, 5, 9];

let max = numbers.iter().max();
// Some(&9)

let min = numbers.iter().min();
// Some(&1)

// 自定义比较
let max_by_abs = [-5, 3, -2].iter()
    .max_by_key(|x| x.abs());
// Some(&-5)
```

**在 fd 源码中的应用：**

```rust
// fd 使用 for_each 输出结果
entries.iter()
    .filter(|e| matcher.matches(e))
    .for_each(|e| printer.print(e));

// fd 使用 any 检查是否有匹配
let has_match = entries.iter()
    .any(|e| matcher.matches(e));

// fd 使用 count 统计结果数
let match_count = entries.iter()
    .filter(|e| matcher.matches(e))
    .count();
```

---

### 扩展覆盖：IntoIterator trait

**`IntoIterator` 让类型可以用在 for 循环中：**

```rust
trait IntoIterator {
    type Item;
    type IntoIter: Iterator<Item = Self::Item>;

    fn into_iter(self) -> Self::IntoIter;
}
```

**三种引用形式：**

```rust
// Vec<T> 实现了三种 IntoIterator
impl<T> IntoIterator for Vec<T>         // into_iter() -> T
impl<T> IntoIterator for &Vec<T>        // into_iter() -> &T
impl<T> IntoIterator for &mut Vec<T>    // into_iter() -> &mut T

// 所以 for 循环可以这样写
for x in vec { }       // T，消耗 vec
for x in &vec { }      // &T，借用 vec
for x in &mut vec { }  // &mut T，可变借用 vec
```

---

### 扩展覆盖：自定义迭代器

```rust
struct Counter {
    count: u32,
    max: u32,
}

impl Counter {
    fn new(max: u32) -> Self {
        Counter { count: 0, max }
    }
}

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        if self.count < self.max {
            self.count += 1;
            Some(self.count)
        } else {
            None
        }
    }
}

fn main() {
    let counter = Counter::new(5);
    let sum: u32 = counter.sum();
    // 1 + 2 + 3 + 4 + 5 = 15

    // 自动获得所有适配器方法
    let doubled: Vec<_> = Counter::new(3)
        .map(|x| x * 2)
        .collect();
    // [2, 4, 6]
}
```

---

## 4. 【最小可用】

掌握以下内容，就能开始阅读 fd 源码中的迭代器代码：

### 4.1 三种创建方式

```rust
let v = vec![1, 2, 3];

v.iter()      // &T，借用
v.iter_mut()  // &mut T，可变借用
v.into_iter() // T，获取所有权

// for 循环
for x in &v { }      // 等价于 v.iter()
for x in &mut v { }  // 等价于 v.iter_mut()
for x in v { }       // 等价于 v.into_iter()
```

### 4.2 最常用的链式调用

```rust
// 80% 场景只用这几个
let result: Vec<_> = items.iter()
    .filter(|x| /* 过滤条件 */)
    .map(|x| /* 转换 */)
    .collect();
```

### 4.3 filter_map 处理 Option/Result

```rust
// 过滤 None/Err，只保留 Some/Ok 的值
let valid: Vec<_> = items.iter()
    .filter_map(|x| some_fallible_op(x).ok())
    .collect();
```

### 4.4 collect 需要类型注解

```rust
// 方式1：变量类型注解
let v: Vec<i32> = iter.collect();

// 方式2：Turbofish 语法
let v = iter.collect::<Vec<i32>>();

// 方式3：部分类型推断
let v: Vec<_> = iter.collect();
```

### 4.5 for_each vs for 循环

```rust
// 链式调用用 for_each
items.iter()
    .filter(|x| x.is_valid())
    .for_each(|x| process(x));

// 需要 break/continue 用 for
for x in items.iter().filter(|x| x.is_valid()) {
    if should_stop(x) { break; }
    process(x);
}
```

**这些知识足以：**
- 读懂 fd 源码中 90% 的迭代器用法
- 编写基本的数据处理管道
- 理解惰性求值的概念

---

## 5. 【1个类比】

### 用前端开发者熟悉的概念理解迭代器

### 类比1：Iterator ≈ Array.prototype 方法链 🔗

**JavaScript 数组方法：**
```javascript
const numbers = [1, 2, 3, 4, 5];

const result = numbers
    .filter(x => x % 2 === 0)
    .map(x => x * 2);
// [4, 8]
```

**Rust 迭代器：**
```rust
let numbers = vec![1, 2, 3, 4, 5];

let result: Vec<_> = numbers.iter()
    .filter(|x| *x % 2 == 0)
    .map(|x| x * 2)
    .collect();
// [4, 8]
```

**关键区别：**
- **JS 立即执行**：每个方法都产生新数组
- **Rust 惰性执行**：只有 `collect()` 时才计算

---

### 类比2：惰性求值 ≈ RxJS Observable 🌊

**RxJS（惰性）：**
```javascript
const observable = from([1, 2, 3])
    .pipe(
        filter(x => x > 1),
        map(x => x * 2)
    );

// 不 subscribe 就不执行！
observable.subscribe(x => console.log(x));
```

**Rust 迭代器（惰性）：**
```rust
let iter = vec![1, 2, 3].into_iter()
    .filter(|x| *x > 1)
    .map(|x| x * 2);

// 不消费就不执行！
iter.for_each(|x| println!("{}", x));
```

**相似之处：**
- 都是惰性的
- 都支持链式操作
- 都需要"订阅/消费"才执行

---

### 类比3：map ≈ Array.map() 🗺️

```javascript
// JavaScript
[1, 2, 3].map(x => x * 2)  // [2, 4, 6]
```

```rust
// Rust
vec![1, 2, 3].iter()
    .map(|x| x * 2)
    .collect::<Vec<_>>()  // [2, 4, 6]
```

---

### 类比4：filter ≈ Array.filter() 🔍

```javascript
// JavaScript
[1, 2, 3, 4].filter(x => x % 2 === 0)  // [2, 4]
```

```rust
// Rust
vec![1, 2, 3, 4].iter()
    .filter(|x| *x % 2 == 0)
    .collect::<Vec<_>>()  // [&2, &4]
```

---

### 类比5：fold ≈ Array.reduce() 📊

```javascript
// JavaScript
[1, 2, 3, 4].reduce((acc, x) => acc + x, 0)  // 10
```

```rust
// Rust（参数顺序不同！）
vec![1, 2, 3, 4].iter()
    .fold(0, |acc, x| acc + x)  // 10
```

**注意参数顺序：**
- JS: `reduce(callback, initialValue)`
- Rust: `fold(initialValue, callback)`

---

### 类比6：collect ≈ 展开运算符 [...] 📦

```javascript
// JavaScript
const iter = someGenerator();
const array = [...iter];  // 收集到数组
```

```rust
// Rust
let iter = some_iterator();
let vec: Vec<_> = iter.collect();  // 收集到 Vec
```

---

### 类比7：IntoIterator ≈ Symbol.iterator 🔁

```javascript
// JavaScript：实现 Symbol.iterator 让对象可迭代
const obj = {
    data: [1, 2, 3],
    [Symbol.iterator]() {
        let i = 0;
        return {
            next: () => ({
                value: this.data[i],
                done: i++ >= this.data.length
            })
        };
    }
};

for (const x of obj) { console.log(x); }
```

```rust
// Rust：实现 IntoIterator 让类型可用于 for
impl IntoIterator for MyType {
    type Item = i32;
    type IntoIter = std::vec::IntoIter<i32>;

    fn into_iter(self) -> Self::IntoIter {
        self.data.into_iter()
    }
}

for x in my_value { println!("{}", x); }
```

---

### 类比总结表

| Rust | JavaScript | 关键区别 |
|------|------------|---------|
| `.iter().map()` | `.map()` | Rust 惰性，JS 立即执行 |
| `.filter()` | `.filter()` | 几乎一样 |
| `.fold(init, f)` | `.reduce(f, init)` | 参数顺序不同 |
| `.find()` | `.find()` | 一样 |
| `.any()` | `.some()` | 方法名不同 |
| `.all()` | `.every()` | 方法名不同 |
| `.collect::<Vec<_>>()` | `[...iter]` | Rust 需指定类型 |
| `IntoIterator` | `Symbol.iterator` | 概念相同 |
| `.flat_map()` | `.flatMap()` | 一样 |
| `.take(n)` | `.slice(0, n)` | 功能相似 |

---

## 6. 【反直觉点】

### 误区1："迭代器适配器会立即执行" ❌

**错误观点：**"调用 `.map()` 或 `.filter()` 后，转换就已经发生了"

**为什么错？**

迭代器适配器是**惰性**的，只是构建了一个"执行计划"：

```rust
let numbers = vec![1, 2, 3, 4, 5];

// 这一行不会打印任何东西！
let iter = numbers.iter()
    .map(|x| {
        println!("processing {}", x);  // 不执行！
        x * 2
    });

println!("迭代器已创建");

// 只有消费时才执行
let result: Vec<_> = iter.collect();
// 现在才打印 "processing 1" ... "processing 5"
```

**为什么人们容易这样错？**
- JavaScript 的 `Array.map()` 是立即执行的
- 代码看起来像是在"调用函数"
- 没有看到显式的"延迟"语法

**正确理解：**

```rust
// 迭代器链 = 构建计划
let plan = data.iter()
    .filter(...)  // 添加过滤步骤
    .map(...)     // 添加转换步骤
    .take(10);    // 添加限制步骤

// 消费 = 执行计划
let result = plan.collect::<Vec<_>>();
```

---

### 误区2："collect() 会自动推断类型" ❌

**错误观点：**"直接写 `iter.collect()` 就行了，Rust 会推断类型"

**为什么错？**

`collect()` 可以收集到多种类型，编译器无法推断你想要哪种：

```rust
let numbers = vec![1, 2, 3];

// ❌ 编译错误：type annotations needed
// let result = numbers.iter().collect();

// ✅ 方式1：变量类型注解
let result: Vec<_> = numbers.iter().collect();

// ✅ 方式2：Turbofish 语法
let result = numbers.iter().collect::<Vec<_>>();

// ✅ 方式3：完整类型
let result: Vec<i32> = numbers.iter().copied().collect();
```

**为什么人们容易这样错？**
- Rust 的类型推断很强大，但不是万能的
- JavaScript 等动态语言不需要类型注解
- 认为"编译器应该知道我想要数组"

**正确理解：**

`collect()` 可以收集到：
- `Vec<T>`
- `HashSet<T>`
- `HashMap<K, V>`
- `String`
- `Result<Vec<T>, E>`
- ...还有更多！

编译器需要知道你想要哪种。

---

### 误区3："into_iter() 和 iter() 一样" ❌

**错误观点：**"这两个方法都返回迭代器，用哪个都行"

**为什么错？**

它们的所有权语义完全不同：

```rust
let v = vec![String::from("hello")];

// iter(): 借用，原集合仍可用
for s in v.iter() {
    // s 是 &String
}
println!("{:?}", v);  // ✅ v 仍然可用

// into_iter(): 获取所有权，原集合被消耗
let v = vec![String::from("hello")];
for s in v.into_iter() {
    // s 是 String（拥有所有权）
}
// println!("{:?}", v);  // ❌ 编译错误！v 已被消耗
```

**为什么人们容易这样错？**
- 两者在简单场景下结果相同
- 没有注意到元素类型的区别（`&T` vs `T`）
- JavaScript 等语言没有这种区分

**正确理解：**

```rust
// 选择原则：
// - 只读访问 → iter()
// - 需要修改 → iter_mut()
// - 需要获取所有权 → into_iter()

// 实际例子
let strings = vec![String::from("a"), String::from("b")];

// ❌ 这样会消耗 strings
// for s in strings { ... }

// ✅ 如果还需要 strings，用借用
for s in &strings { ... }

// ✅ 如果不再需要 strings，可以消耗
for s in strings {
    // 可以直接 move s 到其他地方
}
```

---

## 7. 【实战代码】

```rust
//! 模拟 fd 的文件搜索迭代器管道
//! 展示迭代器在实际项目中的应用
//! 运行方式：cargo run

use std::path::{Path, PathBuf};

// ===== 1. 模拟文件条目 =====
#[derive(Debug, Clone)]
struct FileEntry {
    path: PathBuf,
    is_dir: bool,
    size: u64,
    hidden: bool,
}

impl FileEntry {
    fn new(path: &str, is_dir: bool, size: u64, hidden: bool) -> Self {
        Self {
            path: PathBuf::from(path),
            is_dir,
            size,
            hidden,
        }
    }

    fn extension(&self) -> Option<&str> {
        self.path.extension().and_then(|e| e.to_str())
    }

    fn file_name(&self) -> &str {
        self.path.file_name()
            .and_then(|n| n.to_str())
            .unwrap_or("")
    }
}

// ===== 2. 模拟文件系统 =====
fn get_mock_files() -> Vec<FileEntry> {
    vec![
        FileEntry::new("src/main.rs", false, 1024, false),
        FileEntry::new("src/lib.rs", false, 2048, false),
        FileEntry::new("src/utils/mod.rs", false, 512, false),
        FileEntry::new("src/utils/helper.rs", false, 768, false),
        FileEntry::new("tests/test_main.rs", false, 1536, false),
        FileEntry::new("Cargo.toml", false, 256, false),
        FileEntry::new("Cargo.lock", false, 8192, false),
        FileEntry::new("README.md", false, 4096, false),
        FileEntry::new(".gitignore", false, 128, true),
        FileEntry::new(".git", true, 0, true),
        FileEntry::new("target", true, 0, false),
        FileEntry::new("src", true, 0, false),
        FileEntry::new("docs/guide.md", false, 2048, false),
        FileEntry::new("docs/api.md", false, 3072, false),
        FileEntry::new("config.json", false, 512, false),
        FileEntry::new(".env", false, 64, true),
    ]
}

// ===== 3. 自定义迭代器 =====
/// 计数器迭代器
struct Counter {
    current: u32,
    max: u32,
}

impl Counter {
    fn new(max: u32) -> Self {
        Counter { current: 0, max }
    }
}

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        if self.current < self.max {
            self.current += 1;
            Some(self.current)
        } else {
            None
        }
    }
}

fn main() {
    println!("===== Rust 迭代器实战演示 =====\n");

    let files = get_mock_files();

    // ===== 演示1：基础迭代器操作 =====
    println!("--- 1. 基础迭代器：iter() / into_iter() ---\n");

    // iter(): 借用元素
    println!("所有文件（借用）：");
    for (i, file) in files.iter().enumerate().take(5) {
        println!("  {}: {}", i, file.path.display());
    }
    println!("  ... 共 {} 个文件\n", files.len());

    // ===== 演示2：filter 和 map =====
    println!("--- 2. filter + map 链式调用 ---\n");

    let rust_files: Vec<_> = files.iter()
        .filter(|f| !f.is_dir)                    // 只要文件
        .filter(|f| f.extension() == Some("rs"))  // 只要 .rs
        .map(|f| f.path.display().to_string())    // 提取路径
        .collect();

    println!("Rust 源文件：");
    for path in &rust_files {
        println!("  ✓ {}", path);
    }
    println!();

    // ===== 演示3：filter_map 处理 Option =====
    println!("--- 3. filter_map 处理 Option ---\n");

    let extensions: Vec<_> = files.iter()
        .filter(|f| !f.is_dir)
        .filter_map(|f| f.extension())  // 过滤 None，提取 Some
        .collect();

    println!("文件扩展名: {:?}\n", extensions);

    // ===== 演示4：fold 归约 =====
    println!("--- 4. fold 归约操作 ---\n");

    let total_size: u64 = files.iter()
        .filter(|f| !f.is_dir)
        .map(|f| f.size)
        .sum();

    println!("文件总大小: {} bytes", total_size);

    // 使用 fold 实现同样功能
    let total_size_fold: u64 = files.iter()
        .filter(|f| !f.is_dir)
        .fold(0, |acc, f| acc + f.size);

    println!("使用 fold: {} bytes\n", total_size_fold);

    // ===== 演示5：take, skip, enumerate =====
    println!("--- 5. take / skip / enumerate ---\n");

    println!("跳过前 2 个，取 3 个：");
    files.iter()
        .skip(2)
        .take(3)
        .enumerate()
        .for_each(|(i, f)| println!("  {}: {}", i, f.path.display()));
    println!();

    // ===== 演示6：chain 连接迭代器 =====
    println!("--- 6. chain 连接迭代器 ---\n");

    let rs_files = files.iter().filter(|f| f.extension() == Some("rs"));
    let md_files = files.iter().filter(|f| f.extension() == Some("md"));

    let combined: Vec<_> = rs_files.chain(md_files)
        .map(|f| f.file_name())
        .collect();

    println!("Rust + Markdown 文件: {:?}\n", combined);

    // ===== 演示7：zip 配对 =====
    println!("--- 7. zip 配对迭代器 ---\n");

    let names = vec!["Alice", "Bob", "Charlie"];
    let scores = vec![95, 87, 92];

    let results: Vec<_> = names.iter()
        .zip(scores.iter())
        .map(|(name, score)| format!("{}: {}分", name, score))
        .collect();

    println!("成绩单: {:?}\n", results);

    // ===== 演示8：any / all / find =====
    println!("--- 8. any / all / find ---\n");

    let has_hidden = files.iter().any(|f| f.hidden);
    println!("存在隐藏文件: {}", has_hidden);

    let all_small = files.iter()
        .filter(|f| !f.is_dir)
        .all(|f| f.size < 10000);
    println!("所有文件都小于 10KB: {}", all_small);

    let large_file = files.iter()
        .filter(|f| !f.is_dir)
        .find(|f| f.size > 5000);
    println!("大于 5KB 的文件: {:?}\n", large_file.map(|f| f.file_name()));

    // ===== 演示9：fd 风格的文件过滤管道 =====
    println!("--- 9. fd 风格文件过滤管道 ---\n");

    struct SearchConfig {
        pattern: String,
        hidden: bool,
        max_results: Option<usize>,
        file_type: Option<bool>, // Some(true) = 只要文件, Some(false) = 只要目录
    }

    fn search(files: &[FileEntry], config: &SearchConfig) -> Vec<&FileEntry> {
        let mut iter: Box<dyn Iterator<Item = &FileEntry>> = Box::new(files.iter());

        // 过滤隐藏文件
        if !config.hidden {
            iter = Box::new(iter.filter(|f| !f.hidden));
        }

        // 过滤文件类型
        if let Some(is_file) = config.file_type {
            iter = Box::new(iter.filter(move |f| f.is_dir != is_file));
        }

        // 模式匹配
        let pattern = config.pattern.clone();
        iter = Box::new(iter.filter(move |f| {
            f.file_name().contains(&pattern)
        }));

        // 限制结果数
        if let Some(max) = config.max_results {
            iter = Box::new(iter.take(max));
        }

        iter.collect()
    }

    let config = SearchConfig {
        pattern: "mod".to_string(),
        hidden: false,
        max_results: Some(5),
        file_type: Some(true), // 只要文件
    };

    println!("搜索配置: pattern='{}', hidden={}, max={:?}",
             config.pattern, config.hidden, config.max_results);

    let results = search(&files, &config);
    println!("搜索结果:");
    for f in &results {
        println!("  ✓ {}", f.path.display());
    }
    println!();

    // ===== 演示10：自定义迭代器 =====
    println!("--- 10. 自定义迭代器 ---\n");

    let counter = Counter::new(5);
    let squares: Vec<_> = counter
        .map(|x| x * x)
        .collect();

    println!("1-5 的平方: {:?}", squares);

    // 使用自定义迭代器的各种方法
    let sum: u32 = Counter::new(10).sum();
    println!("1-10 的和: {}", sum);

    let product: u32 = Counter::new(5).product();
    println!("1-5 的积: {}", product);

    println!();

    // ===== 演示11：collect 到不同类型 =====
    println!("--- 11. collect 到不同类型 ---\n");

    use std::collections::{HashSet, HashMap};

    // 收集到 Vec
    let vec: Vec<_> = (1..=5).collect();
    println!("Vec: {:?}", vec);

    // 收集到 HashSet
    let set: HashSet<_> = vec![1, 2, 2, 3, 3, 3].into_iter().collect();
    println!("HashSet: {:?}", set);

    // 收集到 HashMap
    let map: HashMap<_, _> = vec![("a", 1), ("b", 2)].into_iter().collect();
    println!("HashMap: {:?}", map);

    // 收集到 String
    let s: String = vec!['R', 'u', 's', 't'].into_iter().collect();
    println!("String: {}", s);

    // 收集 Result
    let numbers: Result<Vec<i32>, _> = vec!["1", "2", "3"]
        .iter()
        .map(|s| s.parse::<i32>())
        .collect();
    println!("Result<Vec>: {:?}", numbers);

    println!();

    // ===== 演示12：惰性求值证明 =====
    println!("--- 12. 惰性求值证明 ---\n");

    println!("创建迭代器链（不执行）...");
    let iter = (1..=5)
        .inspect(|x| println!("  [inspect] 看到: {}", x))
        .map(|x| {
            println!("  [map] 处理: {}", x);
            x * 2
        })
        .filter(|x| {
            println!("  [filter] 检查: {}", x);
            *x > 4
        });

    println!("迭代器已创建，开始消费...\n");

    let result: Vec<_> = iter.collect();
    println!("\n结果: {:?}", result);

    println!("\n===== 演示完成 =====");
}
```

**运行输出示例：**

```
===== Rust 迭代器实战演示 =====

--- 1. 基础迭代器：iter() / into_iter() ---

所有文件（借用）：
  0: src/main.rs
  1: src/lib.rs
  2: src/utils/mod.rs
  3: src/utils/helper.rs
  4: tests/test_main.rs
  ... 共 16 个文件

--- 2. filter + map 链式调用 ---

Rust 源文件：
  ✓ src/main.rs
  ✓ src/lib.rs
  ✓ src/utils/mod.rs
  ✓ src/utils/helper.rs
  ✓ tests/test_main.rs

--- 3. filter_map 处理 Option ---

文件扩展名: ["rs", "rs", "rs", "rs", "rs", "toml", "lock", "md", "md", "md", "json"]

--- 4. fold 归约操作 ---

文件总大小: 24256 bytes
使用 fold: 24256 bytes

--- 5. take / skip / enumerate ---

跳过前 2 个，取 3 个：
  0: src/utils/mod.rs
  1: src/utils/helper.rs
  2: tests/test_main.rs

--- 6. chain 连接迭代器 ---

Rust + Markdown 文件: ["main.rs", "lib.rs", "mod.rs", "helper.rs", "test_main.rs", "README.md", "guide.md", "api.md"]

--- 7. zip 配对迭代器 ---

成绩单: ["Alice: 95分", "Bob: 87分", "Charlie: 92分"]

--- 8. any / all / find ---

存在隐藏文件: true
所有文件都小于 10KB: true
大于 5KB 的文件: Some("Cargo.lock")

--- 9. fd 风格文件过滤管道 ---

搜索配置: pattern='mod', hidden=false, max=Some(5)
搜索结果:
  ✓ src/utils/mod.rs

--- 10. 自定义迭代器 ---

1-5 的平方: [1, 4, 9, 16, 25]
1-10 的和: 55
1-5 的积: 120

--- 11. collect 到不同类型 ---

Vec: [1, 2, 3, 4, 5]
HashSet: {1, 2, 3}
HashMap: {"a": 1, "b": 2}
String: Rust
Result<Vec>: Ok([1, 2, 3])

--- 12. 惰性求值证明 ---

创建迭代器链（不执行）...
迭代器已创建，开始消费...

  [inspect] 看到: 1
  [map] 处理: 1
  [filter] 检查: 2
  [inspect] 看到: 2
  [map] 处理: 2
  [filter] 检查: 4
  [inspect] 看到: 3
  [map] 处理: 3
  [filter] 检查: 6
  [inspect] 看到: 4
  [map] 处理: 4
  [filter] 检查: 8
  [inspect] 看到: 5
  [map] 处理: 5
  [filter] 检查: 10

结果: [6, 8, 10]

===== 演示完成 =====
```

---

## 8. 【面试必问】

### 问题1："Rust 迭代器的惰性求值是如何实现的？"

**普通回答（❌ 不出彩）：**
"迭代器是惰性的，只有调用 collect 才执行。"

**出彩回答（✅ 推荐）：**

> **Rust 迭代器的惰性求值通过"适配器结构体"实现：**
>
> **原理：**
> 1. 每个适配器方法（如 `map`、`filter`）返回一个新的**结构体**，而不是立即执行
> 2. 这个结构体包含原迭代器和闭包，实现了 `Iterator` trait
> 3. 只有调用 `next()` 时才实际执行闭包
>
> ```rust
> // map() 返回的结构体（简化）
> struct Map<I, F> {
>     iter: I,      // 原迭代器
>     f: F,         // 转换闘包
> }
>
> impl<I, F, B> Iterator for Map<I, F>
> where
>     I: Iterator,
>     F: FnMut(I::Item) -> B,
> {
>     type Item = B;
>
>     fn next(&mut self) -> Option<B> {
>         // 只有调用 next() 时才执行闭包
>         self.iter.next().map(&mut self.f)
>     }
> }
> ```
>
> **关键点：**
> - 链式调用只是"嵌套包装"，构建执行计划
> - 消费者方法（如 `collect`）循环调用 `next()`，触发整条链执行
> - 编译器会**内联优化**，消除中间结构体的开销
>
> **实际例子：**
> ```rust
> // 这个链条实际构建的是：
> // Filter { iter: Map { iter: vec.iter(), f: |x| x*2 }, pred: |x| x>4 }
> vec.iter().map(|x| x * 2).filter(|x| *x > 4)
> ```
>
> **与 JavaScript 的区别：**
> - JS 的 `Array.map()` 立即返回新数组
> - Rust 的 `iter().map()` 返回 Map 结构体，延迟执行

**为什么这个回答出彩？**
1. ✅ 解释了底层实现原理（适配器结构体）
2. ✅ 提供了简化的源码示例
3. ✅ 说明了编译器优化
4. ✅ 对比了其他语言

---

### 问题2："iter()、into_iter()、iter_mut() 有什么区别？"

**普通回答（❌ 不出彩）：**
"iter 是借用，into_iter 是获取所有权，iter_mut 是可变借用。"

**出彩回答（✅ 推荐）：**

> **三者的核心区别在于元素的所有权语义：**
>
> | 方法 | 产生类型 | 原集合 | 使用场景 |
> |------|----------|--------|---------|
> | `iter()` | `&T` | 保留 | 只读遍历 |
> | `iter_mut()` | `&mut T` | 可修改 | 原地修改 |
> | `into_iter()` | `T` | 被消耗 | 需要所有权 |
>
> **实际例子：**
> ```rust
> let mut strings = vec![String::from("a"), String::from("b")];
>
> // iter(): 借用，strings 仍可用
> for s in strings.iter() {
>     println!("{}", s);  // s 是 &String
> }
> println!("{:?}", strings);  // ✅ strings 还在
>
> // iter_mut(): 原地修改
> for s in strings.iter_mut() {
>     s.push_str("!");  // s 是 &mut String
> }
> // strings 变成 ["a!", "b!"]
>
> // into_iter(): 获取所有权
> for s in strings.into_iter() {
>     let owned: String = s;  // s 是 String
> }
> // strings 已被消耗，不可用
> ```
>
> **for 循环的语法糖：**
> ```rust
> for x in v { }       // 等价于 v.into_iter()
> for x in &v { }      // 等价于 v.iter()
> for x in &mut v { }  // 等价于 v.iter_mut()
> ```
>
> **选择原则：**
> - 默认用 `iter()`（最安全）
> - 需要修改元素用 `iter_mut()`
> - 需要 move 元素到别处用 `into_iter()`
>
> **fd 中的例子：**
> fd 使用 `into_iter()` 遍历目录，因为每个 DirEntry 只处理一次就丢弃。

---

## 9. 【化骨绵掌】

### 卡片1：迭代器是什么 🎯

**一句话：** 迭代器是一个能逐个产生值的对象，实现 `Iterator` trait 即可。

**举例：**
```rust
let v = vec![1, 2, 3];
let mut iter = v.iter();
iter.next();  // Some(&1)
iter.next();  // Some(&2)
iter.next();  // Some(&3)
iter.next();  // None
```

**应用：** fd 的 `WalkDir` 返回迭代器，逐个产生目录条目。

---

### 卡片2：Iterator trait 定义 📐

**一句话：** 只需实现 `next()` 方法，就能获得几十个免费方法。

**核心：**
```rust
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
    // map, filter, fold... 都是默认实现
}
```

**应用：** 实现一次 `next()`，自动获得 `map()`、`filter()`、`collect()` 等。

---

### 卡片3：三种创建方式 🔧

**一句话：** `iter()` 借用，`iter_mut()` 可变借用，`into_iter()` 获取所有权。

**速记：**
```rust
for x in &v { }      // iter(), &T
for x in &mut v { }  // iter_mut(), &mut T
for x in v { }       // into_iter(), T
```

**应用：** 只读用 `iter()`，需要所有权用 `into_iter()`。

---

### 卡片4：惰性求值 💤

**一句话：** 适配器不立即执行，只有消费时才计算。

**证明：**
```rust
let iter = (1..5)
    .map(|x| { println!("计算"); x * 2 });
// 不打印！
let result: Vec<_> = iter.collect();
// 现在打印 4 次"计算"
```

**应用：** 可以构建复杂管道而不浪费计算。

---

### 卡片5：常用适配器 map/filter 🗺️

**一句话：** `map` 转换每个元素，`filter` 筛选元素。

**用法：**
```rust
vec![1, 2, 3, 4, 5].iter()
    .filter(|x| *x % 2 == 0)  // 保留偶数
    .map(|x| x * 10)          // 乘以 10
    .collect::<Vec<_>>()      // [20, 40]
```

**应用：** fd 用 filter 过滤文件类型，map 提取路径。

---

### 卡片6：take/skip/enumerate 🔢

**一句话：** 控制迭代范围和添加索引。

**用法：**
```rust
vec![1, 2, 3, 4, 5].iter()
    .skip(1)       // 跳过 1 个 → [2, 3, 4, 5]
    .take(2)       // 取 2 个 → [2, 3]
    .enumerate()   // 添加索引 → [(0, 2), (1, 3)]
```

**应用：** fd 用 `take()` 限制搜索结果数量。

---

### 卡片7：消费者 collect/fold 📦

**一句话：** `collect` 收集到集合，`fold` 归约到单个值。

**用法：**
```rust
// collect
let v: Vec<_> = (1..5).collect();

// fold
let sum = (1..5).fold(0, |acc, x| acc + x);  // 10
```

**应用：** fd 用 `for_each` 输出结果，用 `count` 统计匹配数。

---

### 卡片8：filter_map 处理 Option 🔍

**一句话：** 过滤 None，提取 Some 的值，一步到位。

**用法：**
```rust
vec!["1", "two", "3"].iter()
    .filter_map(|s| s.parse::<i32>().ok())
    .collect::<Vec<_>>()  // [1, 3]
```

**应用：** fd 用 `filter_map(|e| e.ok())` 过滤目录遍历错误。

---

### 卡片9：fd 源码中的迭代器 🔍

**一句话：** fd 的核心就是一个迭代器管道。

**简化代码：**
```rust
WalkDir::new(path)
    .into_iter()
    .filter_map(|e| e.ok())      // 过滤错误
    .filter(|e| !is_hidden(e))   // 过滤隐藏
    .filter(|e| matches(e))      // 匹配模式
    .for_each(|e| print(e));     // 输出
```

**应用：** 目录遍历 → 过滤 → 输出，完全通过迭代器实现。

---

### 卡片10：并行迭代器 rayon ⚡

**一句话：** 把 `iter()` 换成 `par_iter()` 就能并行处理。

**用法：**
```rust
use rayon::prelude::*;

let sum: i32 = (1..1000000)
    .into_par_iter()  // 并行迭代器
    .filter(|x| x % 2 == 0)
    .sum();
```

**应用：** fd 使用 rayon 并行遍历目录，大幅提升搜索速度。

---

## 10. 【一句话总结】

**迭代器是 Rust 惰性序列处理的核心抽象，通过 Iterator trait 的 `next()` 方法统一遍历接口；链式适配器（map/filter/take）惰性构建执行计划，消费者方法（collect/fold/for_each）触发实际计算；fd 用迭代器构建目录遍历-过滤-输出的高效管道，实现零成本的函数式数据处理。**

---

## 📋 学习检查清单

- [ ] 理解 Iterator trait 的核心是 `next()` 方法
- [ ] 能区分 `iter()`、`iter_mut()`、`into_iter()`
- [ ] 理解惰性求值：适配器不立即执行
- [ ] 能使用 `map`、`filter`、`filter_map`
- [ ] 能使用 `take`、`skip`、`enumerate`
- [ ] 能使用 `collect` 收集到不同类型
- [ ] 能使用 `fold`、`sum`、`count` 等归约方法
- [ ] 能实现自定义迭代器
- [ ] 能读懂 fd 源码中的迭代器管道

---

## 🚀 下一步学习

完成本知识点后，建议学习：

1. **闭包 Closure**（04）：迭代器适配器的参数就是闭包
2. **04_并发与系统 - 线程**：了解并行迭代器（rayon）的基础
3. **05_关键Crate - walkdir**：fd 使用的目录遍历库

这些知识将帮助你理解 fd 源码中的高效文件搜索实现。

---

## 📚 参考资源

- [The Rust Book - Iterators](https://doc.rust-lang.org/book/ch13-02-iterators.html)
- [Rust by Example - Iterators](https://doc.rust-lang.org/rust-by-example/trait/iter.html)
- [Iterator trait 文档](https://doc.rust-lang.org/std/iter/trait.Iterator.html)
- [fd GitHub 仓库](https://github.com/sharkdp/fd)
- [rayon 并行迭代器](https://docs.rs/rayon/)

---

*版本：v1.0 | 最后更新：2026-01-05*
