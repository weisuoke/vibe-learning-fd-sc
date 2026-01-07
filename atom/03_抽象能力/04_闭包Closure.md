# 闭包 Closure

> 第三层抽象能力的第四个知识点：匿名函数与环境捕获

---

## 1. 【30字核心】

**闭包是可以捕获环境变量的匿名函数，通过 Fn/FnMut/FnOnce trait 实现零成本抽象，是 fd 中回调和并行处理的基础。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题

### 闭包的第一性原理 🎯

#### 1. 最基础的定义

**闭包 = 匿名函数 + 环境捕获**

仅此而已！没有更基础的了。

- **匿名函数**：没有名字的函数，可以直接定义在使用的地方
- **环境捕获**：可以"记住"定义时所在作用域的变量

#### 2. 为什么需要闭包？

**核心问题：如何灵活地传递"行为"？**

想象一下这些场景：
- 你想对一个列表的每个元素执行某种操作，但操作内容不确定
- 你想在满足某个条件时执行一段代码，条件由调用者决定
- 你想把一段带状态的逻辑传递给另一个函数

```rust
// 没有闭包：需要为每种情况写不同的函数
fn double(x: i32) -> i32 { x * 2 }
fn triple(x: i32) -> i32 { x * 3 }

// 有闭包：灵活定义行为
let multiplier = 5;
let multiply = |x| x * multiplier;  // 捕获了 multiplier
```

#### 3. 闭包的三层价值

##### 价值1：代码复用 - 行为参数化

闭包让你可以把**行为**当作参数传递：

```rust
fn process_numbers(numbers: Vec<i32>, operation: impl Fn(i32) -> i32) -> Vec<i32> {
    numbers.into_iter().map(operation).collect()
}

let nums = vec![1, 2, 3];
let doubled = process_numbers(nums.clone(), |x| x * 2);
let squared = process_numbers(nums, |x| x * x);
```

##### 价值2：函数式编程 - 链式处理

闭包是迭代器链式调用的灵魂：

```rust
// fd 风格：过滤 + 转换 + 收集
let results: Vec<_> = files
    .iter()
    .filter(|f| f.ends_with(".rs"))      // 闭包：过滤条件
    .map(|f| f.to_uppercase())           // 闭包：转换逻辑
    .collect();
```

##### 价值3：并发处理 - 任务封装

闭包可以封装任务，传递给线程或并行处理器：

```rust
use std::thread;

let data = vec![1, 2, 3];
let handle = thread::spawn(move || {
    // move 闭包：把 data 的所有权移入线程
    data.iter().sum::<i32>()
});
```

#### 4. 从第一性原理推导 fd 中的闭包应用

**推理链：**

```
1. fd 需要搜索文件
   ↓
2. 搜索需要过滤条件（文件名匹配、类型、大小等）
   ↓
3. 过滤条件是"行为"，需要灵活传递
   ↓
4. 闭包可以捕获搜索配置，作为过滤回调
   ↓
5. fd 使用 walkdir 遍历 + 闭包过滤
   ↓
6. fd 用 rayon 并行处理，每个线程执行闭包
   ↓
7. 闭包是 fd 高性能、灵活性的关键
```

#### 5. 一句话总结第一性原理

**闭包是"带环境的行为单元"，让代码可以像数据一样被传递、存储和延迟执行。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：闭包语法 📝

**闭包使用 `|参数| 表达式` 的简洁语法定义。**

```rust
// 最简形式
let add_one = |x| x + 1;

// 多参数
let add = |x, y| x + y;

// 带类型标注
let add_typed: fn(i32, i32) -> i32 = |x: i32, y: i32| -> i32 { x + y };

// 多行闭包（需要花括号）
let complex = |x| {
    let doubled = x * 2;
    let result = doubled + 10;
    result  // 最后一个表达式是返回值
};
```

**与普通函数的对比：**

```rust
// 普通函数
fn add_fn(x: i32, y: i32) -> i32 {
    x + y
}

// 闭包（更简洁）
let add_closure = |x, y| x + y;

// 两者调用方式相同
let result1 = add_fn(1, 2);
let result2 = add_closure(1, 2);
```

**闭包的类型推断：**

```rust
let add = |x, y| x + y;  // 类型未知

let result = add(1, 2);  // 此时推断为 i32
// let result2 = add(1.0, 2.0);  // 错误！类型已固定为 i32
```

**在 fd 源码中的应用：**

```rust
// fd 使用闭包作为文件过滤条件
entries.filter(|entry| {
    let path = entry.path();
    pattern.is_match(path.file_name().unwrap())
})
```

---

### 核心概念2：环境捕获 🔒

**闭包可以捕获定义时所在作用域的变量，有三种捕获方式。**

#### 捕获方式1：不可变借用（&T）

```rust
let name = String::from("rust");
let greet = || println!("Hello, {}", name);  // 借用 name

greet();  // Hello, rust
greet();  // 可以多次调用
println!("{}", name);  // name 仍然可用
```

编译器会自动选择最宽松的捕获方式。只读取变量时，使用不可变借用。

#### 捕获方式2：可变借用（&mut T）

```rust
let mut counter = 0;
let mut increment = || {
    counter += 1;  // 可变借用 counter
    println!("counter: {}", counter);
};

increment();  // counter: 1
increment();  // counter: 2
// println!("{}", counter);  // 错误！counter 被可变借用中
drop(increment);  // 闭包结束后
println!("{}", counter);  // 现在可以了：counter: 2
```

#### 捕获方式3：所有权转移（T）

```rust
let name = String::from("rust");
let consume = || {
    let s = name;  // 移动 name 的所有权
    println!("Consumed: {}", s);
};

consume();
// consume();  // 错误！name 已被消费
// println!("{}", name);  // 错误！name 已移动
```

**可视化理解：**

```
┌─────────────────────────────────────────────────────────┐
│                      环境捕获方式                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐  │
│  │  不可变借用  │    │  可变借用   │    │ 所有权转移  │  │
│  │    &T       │    │   &mut T    │    │     T       │  │
│  ├─────────────┤    ├─────────────┤    ├─────────────┤  │
│  │ 只读取变量  │    │ 修改变量    │    │ 消费变量    │  │
│  │ 可多次调用  │    │ 可多次调用  │    │ 只能调用一次│  │
│  │ 原变量可用  │    │ 借用期间    │    │ 原变量不可用│  │
│  │            │    │ 原变量不可用 │    │            │  │
│  └─────────────┘    └─────────────┘    └─────────────┘  │
│                                                         │
│  编译器自动选择最宽松的方式，move 关键字强制转移所有权    │
└─────────────────────────────────────────────────────────┘
```

**在 fd 源码中的应用：**

```rust
// fd 中的过滤闭包捕获配置
let config = SearchConfig { pattern: "*.rs", max_depth: 3 };

// 不可变借用 config
let filter = |entry: &DirEntry| {
    entry.depth() <= config.max_depth &&  // 读取 config
    config.pattern.matches(entry.file_name())
};
```

---

### 核心概念3：Fn/FnMut/FnOnce trait 🔧

**Rust 用三个 trait 来表示闭包的调用方式，它们形成继承关系。**

#### FnOnce：只能调用一次

```rust
// FnOnce: 消费捕获的值
fn call_once<F: FnOnce() -> String>(f: F) -> String {
    f()  // 只能调用一次
}

let name = String::from("rust");
let closure = || name;  // 移动 name

let result = call_once(closure);
// call_once(closure);  // 错误！closure 已被消费
```

#### FnMut：可以修改捕获的值

```rust
// FnMut: 可变借用，可多次调用
fn call_mut<F: FnMut()>(mut f: F) {
    f();
    f();  // 可以多次调用
}

let mut sum = 0;
let mut adder = || sum += 1;

call_mut(adder);
println!("sum: {}", sum);  // sum: 2
```

#### Fn：不修改捕获的值

```rust
// Fn: 不可变借用，可多次调用
fn call_fn<F: Fn() -> i32>(f: F) -> i32 {
    f() + f()  // 可以多次调用
}

let x = 10;
let get_x = || x;  // 不可变借用

let result = call_fn(get_x);  // 20
println!("x is still: {}", x);  // x is still: 10
```

**三者的继承关系：**

```
┌─────────────────────────────────────────────────────────┐
│                  Fn trait 继承关系                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│                    ┌──────────┐                         │
│                    │ FnOnce   │  ← 所有闭包都实现       │
│                    │ 只能调用 │                         │
│                    │ 一次     │                         │
│                    └────┬─────┘                         │
│                         │                               │
│                    ┌────▼─────┐                         │
│                    │ FnMut    │  ← 可多次调用           │
│                    │ 可修改   │     需要 &mut self      │
│                    │ 环境     │                         │
│                    └────┬─────┘                         │
│                         │                               │
│                    ┌────▼─────┐                         │
│                    │ Fn       │  ← 可多次调用           │
│                    │ 不修改   │     只需要 &self        │
│                    │ 环境     │                         │
│                    └──────────┘                         │
│                                                         │
│  Fn: FnMut + FnOnce （实现 Fn 的自动实现 FnMut 和 FnOnce）│
│  FnMut: FnOnce    （实现 FnMut 的自动实现 FnOnce）        │
└─────────────────────────────────────────────────────────┘
```

**在 fd 源码中的应用：**

```rust
// fd 的 walk 模块使用 FnMut 作为过滤回调
// 因为过滤器可能需要更新内部状态（如计数）
pub fn walk<F>(config: &Config, mut filter: F)
where
    F: FnMut(&DirEntry) -> bool
{
    for entry in WalkDir::new(&config.path) {
        if filter(&entry) {
            // 处理匹配的文件
        }
    }
}
```

---

### 扩展概念4：move 关键字 🚚

**`move` 强制闭包获取捕获变量的所有权，即使闭包体只读取它们。**

```rust
// 没有 move：借用
let name = String::from("rust");
let greet = || println!("Hello, {}", name);
greet();
println!("{}", name);  // name 仍可用

// 有 move：强制移动所有权
let name = String::from("rust");
let greet = move || println!("Hello, {}", name);
greet();
// println!("{}", name);  // 错误！name 已移动到闭包中
```

**move 的主要用途：跨线程传递闭包**

```rust
use std::thread;

let data = vec![1, 2, 3];

// 必须使用 move，因为线程可能比当前作用域活得更久
let handle = thread::spawn(move || {
    println!("data: {:?}", data);
});

handle.join().unwrap();
// println!("{:?}", data);  // 错误！data 已移动
```

**move 与 Copy 类型：**

```rust
let x = 42;  // i32 是 Copy 类型
let closure = move || println!("x = {}", x);

closure();
println!("x still works: {}", x);  // x 仍可用，因为 i32 是 Copy
```

**在 fd 源码中的应用：**

```rust
// fd 使用 move 闭包进行并行搜索
let config = Arc::new(config);  // 使用 Arc 共享配置

entries.par_iter().for_each(|entry| {
    let config = Arc::clone(&config);  // 克隆 Arc
    // move 闭包捕获克隆的 Arc
    process_entry(entry, &config);
});
```

---

### 扩展概念5：闭包作为参数和返回值 📦

#### 闭包作为参数（三种方式）

```rust
// 方式1：泛型 + trait bound（推荐，零成本）
fn apply_generic<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 {
    f(x)
}

// 方式2：impl Trait（简洁写法）
fn apply_impl(f: impl Fn(i32) -> i32, x: i32) -> i32 {
    f(x)
}

// 方式3：trait object（动态分发，有运行时开销）
fn apply_dyn(f: &dyn Fn(i32) -> i32, x: i32) -> i32 {
    f(x)
}

// 调用
let double = |x| x * 2;
println!("{}", apply_generic(double, 5));  // 10
println!("{}", apply_impl(double, 5));     // 10
println!("{}", apply_dyn(&double, 5));     // 10
```

#### 闭包作为返回值

```rust
// 返回闭包必须使用 impl Trait 或 Box<dyn>
fn make_adder(x: i32) -> impl Fn(i32) -> i32 {
    move |y| x + y  // 必须 move，否则 x 会被借用
}

let add_5 = make_adder(5);
println!("{}", add_5(3));  // 8

// 返回不同闭包需要 Box<dyn>
fn make_operation(op: &str) -> Box<dyn Fn(i32, i32) -> i32> {
    match op {
        "add" => Box::new(|x, y| x + y),
        "mul" => Box::new(|x, y| x * y),
        _ => Box::new(|x, y| x - y),
    }
}
```

**在 fd 源码中的应用：**

```rust
// fd 的过滤器工厂函数
fn create_filter(config: &Config) -> impl Fn(&DirEntry) -> bool + '_ {
    move |entry| {
        let matches_pattern = config.pattern.is_match(entry.file_name());
        let within_depth = entry.depth() <= config.max_depth;
        matches_pattern && within_depth
    }
}
```

---

### 扩展概念6：闭包与迭代器的结合 🔗

**闭包是迭代器适配器的灵魂，两者配合实现强大的数据处理管道。**

```rust
let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// 链式调用：filter + map + fold
let result = numbers
    .iter()
    .filter(|&x| x % 2 == 0)        // 闭包：过滤偶数
    .map(|x| x * x)                  // 闭包：平方
    .fold(0, |acc, x| acc + x);      // 闭包：累加

println!("偶数平方和: {}", result);  // 220
```

**常用迭代器 + 闭包组合：**

| 适配器 | 闭包签名 | 作用 |
|--------|----------|------|
| `filter` | `Fn(&T) -> bool` | 过滤元素 |
| `map` | `Fn(T) -> U` | 转换元素 |
| `filter_map` | `Fn(T) -> Option<U>` | 过滤并转换 |
| `for_each` | `FnMut(T)` | 消费并执行副作用 |
| `fold` | `Fn(Acc, T) -> Acc` | 累积计算 |
| `find` | `Fn(&T) -> bool` | 查找第一个匹配 |
| `any` | `Fn(T) -> bool` | 是否有任何匹配 |
| `all` | `Fn(T) -> bool` | 是否全部匹配 |

**在 fd 源码中的应用：**

```rust
// fd 的搜索核心逻辑简化版
fn search(path: &Path, pattern: &Regex, config: &Config) -> Vec<PathBuf> {
    WalkDir::new(path)
        .max_depth(config.max_depth)
        .into_iter()
        .filter_entry(|e| !is_hidden(e) || config.show_hidden)  // 过滤隐藏文件
        .filter_map(|e| e.ok())                                  // 过滤错误
        .filter(|e| pattern.is_match(e.file_name().to_str()?))   // 匹配模式
        .map(|e| e.path().to_path_buf())                         // 提取路径
        .collect()
}
```

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 fd 源码阅读：

### 4.1 基本闭包语法

```rust
// 单参数，自动推断类型
let double = |x| x * 2;
println!("{}", double(5));  // 10

// 多参数
let add = |x, y| x + y;
println!("{}", add(3, 4));  // 7

// 无参数
let greet = || println!("Hello!");
greet();
```

### 4.2 捕获环境变量

```rust
let prefix = "File: ";
let format_name = |name| format!("{}{}", prefix, name);  // 捕获 prefix

println!("{}", format_name("test.rs"));  // File: test.rs
```

### 4.3 作为 map/filter 参数

```rust
let files = vec!["main.rs", "lib.rs", "test.txt"];

// filter：过滤 .rs 文件
let rust_files: Vec<_> = files.iter()
    .filter(|f| f.ends_with(".rs"))
    .collect();

// map：转换为大写
let upper: Vec<_> = rust_files.iter()
    .map(|f| f.to_uppercase())
    .collect();

println!("{:?}", upper);  // ["MAIN.RS", "LIB.RS"]
```

### 4.4 move 闭包用于线程

```rust
use std::thread;

let message = String::from("Hello from thread!");

let handle = thread::spawn(move || {
    println!("{}", message);  // 移动 message 到线程
});

handle.join().unwrap();
```

### 4.5 接受闭包的函数

```rust
fn process<F>(items: Vec<i32>, f: F) -> Vec<i32>
where
    F: Fn(i32) -> i32
{
    items.into_iter().map(f).collect()
}

let nums = vec![1, 2, 3];
let doubled = process(nums, |x| x * 2);
println!("{:?}", doubled);  // [2, 4, 6]
```

**这些知识足以：**
- 阅读 fd 源码中的闭包用法
- 使用迭代器 + 闭包处理数据
- 理解并行处理中的 move 闭包
- 编写接受闭包参数的函数

---

## 5. 【1个类比】

### 类比1：闭包 = JavaScript 箭头函数 🎯

**Rust 闭包和 JavaScript 箭头函数几乎一模一样！**

```javascript
// JavaScript 箭头函数
const double = (x) => x * 2;
const add = (x, y) => x + y;
const greet = () => console.log("Hello");

// 多行需要花括号和 return
const complex = (x) => {
    const doubled = x * 2;
    return doubled + 10;
};
```

```rust
// Rust 闭包
let double = |x| x * 2;
let add = |x, y| x + y;
let greet = || println!("Hello");

// 多行需要花括号（最后表达式自动返回）
let complex = |x| {
    let doubled = x * 2;
    doubled + 10
};
```

---

### 类比2：环境捕获 = JavaScript 词法作用域 🔒

**JavaScript 的闭包也能捕获外部变量：**

```javascript
// JavaScript：词法作用域捕获
function makeCounter() {
    let count = 0;  // 外部变量
    return () => {
        count += 1;  // 捕获并修改
        return count;
    };
}

const counter = makeCounter();
console.log(counter());  // 1
console.log(counter());  // 2
```

```rust
// Rust：环境捕获
fn make_counter() -> impl FnMut() -> i32 {
    let mut count = 0;  // 外部变量
    move || {
        count += 1;  // 捕获并修改（move 转移所有权）
        count
    }
}

let mut counter = make_counter();
println!("{}", counter());  // 1
println!("{}", counter());  // 2
```

**关键区别：**
- JavaScript：自动捕获，GC 管理内存
- Rust：显式区分借用/移动，编译期检查

---

### 类比3：Fn/FnMut/FnOnce = 函数副作用等级 📊

**可以类比 JavaScript 中函数的"纯度"：**

```javascript
// 纯函数：无副作用 → 对应 Fn
const double = x => x * 2;

// 有副作用但不消耗：→ 对应 FnMut
let count = 0;
const increment = () => { count += 1; };

// 只能用一次：→ 对应 FnOnce
const consumeArray = (arr) => {
    const result = arr.pop();  // 修改原数组
    return result;
};
```

```rust
// Fn：纯函数，只读取
let x = 10;
let double = || x * 2;

// FnMut：有副作用，可修改
let mut count = 0;
let mut increment = || count += 1;

// FnOnce：消费捕获的值
let data = vec![1, 2, 3];
let consume = || {
    drop(data);  // 消费 data
};
```

---

### 类比4：move 闭包 = 显式克隆到闭包 🚚

```javascript
// JavaScript：需要手动克隆避免引用共享
const data = { value: 42 };

setTimeout(() => {
    console.log(data.value);  // 可能被外部修改
}, 1000);

// 安全做法：克隆
const dataCopy = { ...data };  // 显式克隆
setTimeout(() => {
    console.log(dataCopy.value);  // 安全
}, 1000);
```

```rust
// Rust：move 自动处理所有权转移
let data = String::from("hello");

std::thread::spawn(move || {
    println!("{}", data);  // data 所有权转移到线程
});

// data 在这里不再可用 - 编译器保证安全
```

---

### 类比5：迭代器 + 闭包 = Array 方法链 🔗

```javascript
// JavaScript：Array 方法链
const files = ['main.rs', 'lib.rs', 'test.txt', 'readme.md'];

const rustFiles = files
    .filter(f => f.endsWith('.rs'))    // 过滤
    .map(f => f.toUpperCase())          // 转换
    .slice(0, 5);                        // 限制数量

console.log(rustFiles);  // ['MAIN.RS', 'LIB.RS']
```

```rust
// Rust：迭代器 + 闭包
let files = vec!["main.rs", "lib.rs", "test.txt", "readme.md"];

let rust_files: Vec<_> = files
    .iter()
    .filter(|f| f.ends_with(".rs"))    // 过滤
    .map(|f| f.to_uppercase())          // 转换
    .take(5)                             // 限制数量
    .collect();

println!("{:?}", rust_files);  // ["MAIN.RS", "LIB.RS"]
```

---

### 类比6：回调函数 = 事件处理器 🎮

```javascript
// JavaScript：事件回调
button.addEventListener('click', (event) => {
    console.log('Clicked!', event.target);
});

// 或 Promise 回调
fetch('/api/data')
    .then(response => response.json())
    .then(data => console.log(data));
```

```rust
// Rust：闭包作为回调
fn on_file_found<F>(path: &Path, callback: F)
where
    F: Fn(&Path)
{
    callback(path);
}

on_file_found(Path::new("test.rs"), |path| {
    println!("Found: {:?}", path);
});
```

---

### 类比总结表

| Rust 闭包概念 | JavaScript/前端对应 | 关键区别 |
|--------------|---------------------|----------|
| `\|x\| x + 1` | `(x) => x + 1` | 语法相似 |
| 环境捕获 | 词法作用域闭包 | Rust 区分借用/移动 |
| Fn | 纯函数 | 只读取环境 |
| FnMut | 有副作用的函数 | 可修改环境 |
| FnOnce | 一次性消费函数 | 消费捕获的值 |
| `move` 关键字 | 显式克隆 `{...obj}` | Rust 编译期检查 |
| 迭代器 + 闭包 | Array.map/filter | Rust 惰性求值 |
| 闭包参数 | 回调函数/高阶函数 | Rust 有 trait bound |

---

## 6. 【反直觉点】

### 误区1：闭包总是堆分配，性能差 ❌

**为什么错？**
- Rust 闭包默认在**栈上分配**，大小在编译期确定
- 只有 `Box<dyn Fn()>` 才需要堆分配
- Rust 闭包是**零成本抽象**，与手写代码性能一致

**为什么人们容易这样错？**
- 其他语言（如 Java）的闭包/lambda 通常需要堆分配
- JavaScript 闭包依赖 GC
- "闭包 = 匿名对象"的思维定式

**正确理解：**

```rust
// 闭包被编译成一个匿名结构体
let x = 10;
let add_x = |y| x + y;

// 编译器生成类似这样的代码：
// struct AnonymousClosure { x: i32 }
// impl Fn(i32) -> i32 for AnonymousClosure {
//     fn call(&self, y: i32) -> i32 { self.x + y }
// }

// 大小在编译期已知，栈分配
println!("闭包大小: {} bytes", std::mem::size_of_val(&add_x));  // 通常 4-8 bytes
```

---

### 误区2：Fn、FnMut、FnOnce 是互斥的 ❌

**为什么错？**
- 它们是**继承关系**，不是互斥关系
- 实现 `Fn` 的闭包自动实现 `FnMut` 和 `FnOnce`
- 实现 `FnMut` 的闭包自动实现 `FnOnce`

**为什么人们容易这样错？**
- 名字暗示它们是三种不同的东西
- 其他语言没有这种区分
- 没有理解 trait 继承关系

**正确理解：**

```rust
// 一个 Fn 闭包可以用在任何需要 FnMut 或 FnOnce 的地方
fn need_fn_once<F: FnOnce() -> i32>(f: F) -> i32 { f() }
fn need_fn_mut<F: FnMut() -> i32>(mut f: F) -> i32 { f() }
fn need_fn<F: Fn() -> i32>(f: F) -> i32 { f() }

let x = 42;
let get_x = || x;  // 这是一个 Fn 闭包

// 可以传给所有三种函数！
println!("{}", need_fn(get_x));       // 42
println!("{}", need_fn_mut(get_x));   // 42
println!("{}", need_fn_once(get_x));  // 42
```

```
继承关系：
FnOnce (最宽松) ← FnMut ← Fn (最严格)

所有闭包都是 FnOnce
只读闭包同时是 Fn + FnMut + FnOnce
```

---

### 误区3：move 总是移动所有权 ❌

**为什么错？**
- `move` 对于 `Copy` 类型会**复制**而不是移动
- `move` 只是告诉编译器"转移所有权"，而非"强制移动"
- `Copy` 类型的语义是复制，所以 `move` 后原变量仍可用

**为什么人们容易这样错？**
- `move` 这个词暗示"移动"
- 没有区分 `Copy` 和 `non-Copy` 类型
- 其他语言没有这种细微区别

**正确理解：**

```rust
// Copy 类型：move 实际上是复制
let x = 42;  // i32 是 Copy
let closure = move || println!("x = {}", x);

closure();
println!("x still works: {}", x);  // x = 42，仍然可用！

// non-Copy 类型：move 真正移动
let s = String::from("hello");  // String 不是 Copy
let closure = move || println!("s = {}", s);

closure();
// println!("{}", s);  // 错误！s 已被移动
```

```
move 的真正含义：
- Copy 类型：复制到闭包中（原变量可用）
- non-Copy 类型：移动到闭包中（原变量不可用）
```

---

## 7. 【实战代码】

```rust
use std::collections::HashMap;
use std::path::{Path, PathBuf};

fn main() {
    // ===== 1. 基本闭包语法 =====
    println!("===== 1. 基本闭包语法 =====");

    // 单参数闭包
    let double = |x| x * 2;
    println!("double(5) = {}", double(5));  // 10

    // 多参数闭包
    let add = |x, y| x + y;
    println!("add(3, 4) = {}", add(3, 4));  // 7

    // 多行闭包
    let complex = |x: i32| {
        let step1 = x * 2;
        let step2 = step1 + 10;
        step2 * 3
    };
    println!("complex(5) = {}", complex(5));  // 60

    // ===== 2. 三种捕获方式演示 =====
    println!("\n===== 2. 三种捕获方式 =====");

    // 2.1 不可变借用
    let name = String::from("Rust");
    let greet = || println!("Hello, {}", name);  // 借用 name
    greet();
    greet();  // 可多次调用
    println!("name still available: {}", name);

    // 2.2 可变借用
    let mut counter = 0;
    let mut increment = || {
        counter += 1;
        println!("counter = {}", counter);
    };
    increment();  // counter = 1
    increment();  // counter = 2
    drop(increment);  // 释放借用
    println!("final counter: {}", counter);

    // 2.3 所有权转移
    let data = vec![1, 2, 3];
    let sum_data = || {
        let sum: i32 = data.into_iter().sum();  // 消费 data
        println!("sum = {}", sum);
    };
    sum_data();
    // sum_data();  // 错误！data 已被消费

    // ===== 3. move 关键字 =====
    println!("\n===== 3. move 关键字 =====");

    // Copy 类型：move 后原变量仍可用
    let x = 42;
    let print_x = move || println!("x = {}", x);
    print_x();
    println!("x still works: {}", x);

    // non-Copy 类型：move 后原变量不可用
    let message = String::from("Hello, world!");
    let print_msg = move || println!("{}", message);
    print_msg();
    // println!("{}", message);  // 错误！已移动

    // ===== 4. Fn/FnMut/FnOnce 演示 =====
    println!("\n===== 4. Fn/FnMut/FnOnce =====");

    // Fn：只读取环境
    fn call_fn<F: Fn() -> i32>(f: F) -> i32 {
        f() + f()  // 可多次调用
    }
    let value = 10;
    let get_value = || value;
    println!("call_fn result: {}", call_fn(get_value));  // 20

    // FnMut：修改环境
    fn call_fn_mut<F: FnMut() -> i32>(mut f: F) -> i32 {
        let a = f();
        let b = f();
        a + b
    }
    let mut count = 0;
    let mut counter_fn = || {
        count += 1;
        count
    };
    // 注意：这里我们手动调用
    let result = {
        let a = counter_fn();
        let b = counter_fn();
        a + b
    };
    println!("FnMut result: {}", result);  // 3 (1 + 2)

    // FnOnce：消费环境
    fn call_fn_once<F: FnOnce() -> String>(f: F) -> String {
        f()  // 只能调用一次
    }
    let s = String::from("consumed");
    let consume = || s;
    println!("FnOnce result: {}", call_fn_once(consume));

    // ===== 5. 迭代器 + 闭包链式调用 =====
    println!("\n===== 5. 迭代器 + 闭包 =====");

    let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

    // filter + map + fold
    let even_squares_sum: i32 = numbers
        .iter()
        .filter(|&&x| x % 2 == 0)    // 偶数
        .map(|&x| x * x)              // 平方
        .fold(0, |acc, x| acc + x);   // 求和

    println!("偶数平方和: {}", even_squares_sum);  // 4+16+36+64+100 = 220

    // filter_map 组合
    let strings = vec!["1", "two", "3", "four", "5"];
    let parsed: Vec<i32> = strings
        .iter()
        .filter_map(|s| s.parse::<i32>().ok())  // 过滤 + 转换
        .collect();
    println!("解析成功的数字: {:?}", parsed);  // [1, 3, 5]

    // ===== 6. 闭包作为参数和返回值 =====
    println!("\n===== 6. 闭包作为参数和返回值 =====");

    // 闭包作为参数
    fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 {
        f(x)
    }
    let triple = |x| x * 3;
    println!("apply triple to 7: {}", apply(triple, 7));  // 21

    // 闭包作为返回值
    fn make_multiplier(factor: i32) -> impl Fn(i32) -> i32 {
        move |x| x * factor
    }
    let times_5 = make_multiplier(5);
    println!("times_5(8) = {}", times_5(8));  // 40

    // ===== 7. fd 风格的文件过滤器 =====
    println!("\n===== 7. fd 风格文件过滤 =====");

    // 模拟文件列表
    #[derive(Debug)]
    struct FileEntry {
        name: String,
        size: u64,
        is_dir: bool,
    }

    let entries = vec![
        FileEntry { name: "main.rs".into(), size: 1024, is_dir: false },
        FileEntry { name: "lib.rs".into(), size: 2048, is_dir: false },
        FileEntry { name: "test.txt".into(), size: 512, is_dir: false },
        FileEntry { name: "src".into(), size: 0, is_dir: true },
        FileEntry { name: "Cargo.toml".into(), size: 256, is_dir: false },
        FileEntry { name: "README.md".into(), size: 4096, is_dir: false },
    ];

    // 创建过滤器闭包
    let extension = "rs";
    let min_size = 1000;

    let filter = |entry: &FileEntry| {
        !entry.is_dir &&                          // 不是目录
        entry.name.ends_with(extension) &&        // 匹配扩展名
        entry.size >= min_size                     // 大于最小大小
    };

    // 应用过滤器
    let filtered: Vec<_> = entries.iter().filter(|e| filter(e)).collect();
    println!("过滤结果:");
    for entry in &filtered {
        println!("  {:?}", entry);
    }

    // ===== 8. 高级：闭包工厂模式 =====
    println!("\n===== 8. 闭包工厂模式 =====");

    // 创建不同的过滤器
    fn create_extension_filter(ext: &str) -> impl Fn(&str) -> bool + '_ {
        move |filename| filename.ends_with(ext)
    }

    let is_rust = create_extension_filter(".rs");
    let is_toml = create_extension_filter(".toml");

    let files = ["main.rs", "lib.rs", "Cargo.toml", "test.txt"];

    println!("Rust 文件: {:?}", files.iter().filter(|f| is_rust(f)).collect::<Vec<_>>());
    println!("TOML 文件: {:?}", files.iter().filter(|f| is_toml(f)).collect::<Vec<_>>());

    // ===== 9. 闭包与状态管理 =====
    println!("\n===== 9. 闭包状态管理 =====");

    // 使用闭包实现简单的计数器
    fn make_counter(start: i32) -> impl FnMut() -> i32 {
        let mut count = start;
        move || {
            count += 1;
            count
        }
    }

    let mut counter1 = make_counter(0);
    let mut counter2 = make_counter(100);

    println!("counter1: {}, {}, {}", counter1(), counter1(), counter1());  // 1, 2, 3
    println!("counter2: {}, {}, {}", counter2(), counter2(), counter2());  // 101, 102, 103

    // ===== 10. fd 源码应用示例：搜索管道 =====
    println!("\n===== 10. fd 风格搜索管道 =====");

    // 模拟 fd 的搜索配置
    struct SearchConfig {
        pattern: String,
        extensions: Vec<String>,
        max_depth: usize,
        show_hidden: bool,
    }

    let config = SearchConfig {
        pattern: "test".into(),
        extensions: vec!["rs".into(), "txt".into()],
        max_depth: 3,
        show_hidden: false,
    };

    // 模拟目录条目
    struct DirEntry {
        path: PathBuf,
        depth: usize,
        is_hidden: bool,
    }

    let mock_entries = vec![
        DirEntry { path: "src/main.rs".into(), depth: 1, is_hidden: false },
        DirEntry { path: "src/test_utils.rs".into(), depth: 1, is_hidden: false },
        DirEntry { path: "tests/test_basic.rs".into(), depth: 1, is_hidden: false },
        DirEntry { path: ".hidden/test.rs".into(), depth: 1, is_hidden: true },
        DirEntry { path: "deep/nested/very/test.txt".into(), depth: 4, is_hidden: false },
        DirEntry { path: "test_data.txt".into(), depth: 0, is_hidden: false },
    ];

    // fd 风格的搜索管道
    let results: Vec<_> = mock_entries
        .iter()
        // 过滤隐藏文件
        .filter(|e| config.show_hidden || !e.is_hidden)
        // 过滤深度
        .filter(|e| e.depth <= config.max_depth)
        // 匹配文件名
        .filter(|e| {
            let file_name = e.path.file_name()
                .and_then(|n| n.to_str())
                .unwrap_or("");
            file_name.contains(&config.pattern)
        })
        // 匹配扩展名
        .filter(|e| {
            let ext = e.path.extension()
                .and_then(|e| e.to_str())
                .unwrap_or("");
            config.extensions.iter().any(|allowed| allowed == ext)
        })
        // 提取路径
        .map(|e| &e.path)
        .collect();

    println!("搜索结果 (pattern='{}', ext={:?}):", config.pattern, config.extensions);
    for path in results {
        println!("  {:?}", path);
    }
}
```

**运行输出示例：**

```
===== 1. 基本闭包语法 =====
double(5) = 10
add(3, 4) = 7
complex(5) = 60

===== 2. 三种捕获方式 =====
Hello, Rust
Hello, Rust
name still available: Rust
counter = 1
counter = 2
final counter: 2
sum = 6

===== 3. move 关键字 =====
x = 42
x still works: 42
Hello, world!

===== 4. Fn/FnMut/FnOnce =====
call_fn result: 20
FnMut result: 3
FnOnce result: consumed

===== 5. 迭代器 + 闭包 =====
偶数平方和: 220
解析成功的数字: [1, 3, 5]

===== 6. 闭包作为参数和返回值 =====
apply triple to 7: 21
times_5(8) = 40

===== 7. fd 风格文件过滤 =====
过滤结果:
  FileEntry { name: "main.rs", size: 1024, is_dir: false }
  FileEntry { name: "lib.rs", size: 2048, is_dir: false }

===== 8. 闭包工厂模式 =====
Rust 文件: ["main.rs", "lib.rs"]
TOML 文件: ["Cargo.toml"]

===== 9. 闭包状态管理 =====
counter1: 1, 2, 3
counter2: 101, 102, 103

===== 10. fd 风格搜索管道 =====
搜索结果 (pattern='test', ext=["rs", "txt"]):
  "src/test_utils.rs"
  "tests/test_basic.rs"
  "test_data.txt"
```

---

## 8. 【面试必问】

### 问题："Fn、FnMut、FnOnce 有什么区别？什么时候用哪个？"

**普通回答（❌ 不出彩）：**

> "Fn 是可以多次调用的闭包，FnMut 是可以修改环境的闭包，FnOnce 是只能调用一次的闭包。用 Fn 最多，FnOnce 最少。"

**出彩回答（✅ 推荐）：**

> **这三个 trait 代表闭包的三种调用约定，它们形成继承关系：**
>
> 1. **从调用方式理解：**
>    - `Fn`：通过 `&self` 调用，不修改环境，可无限次调用
>    - `FnMut`：通过 `&mut self` 调用，可修改环境，可多次调用
>    - `FnOnce`：通过 `self` 调用，消费自身，只能调用一次
>
> 2. **从继承关系理解：**
>    - 所有闭包都实现 `FnOnce`（因为至少能调用一次）
>    - 实现 `FnMut` 的自动实现 `FnOnce`
>    - 实现 `Fn` 的自动实现 `FnMut` 和 `FnOnce`
>    - 所以：`Fn ⊂ FnMut ⊂ FnOnce`
>
> 3. **选择建议：**
>    - 接受闭包参数时，用**最宽松**的约束（优先 `FnOnce`），给调用者最大灵活性
>    - 需要多次调用时用 `FnMut`
>    - 需要 `Fn` 时才用 `Fn`（如存储在结构体中反复调用）
>
> **在实际项目中的应用：**
>
> 以 fd 源码为例，文件过滤器使用 `FnMut`，因为：
> - 过滤器可能需要更新内部状态（如计数已处理的文件）
> - 需要多次调用（每个文件都要过滤）
> - 不需要 `Fn` 的纯函数保证
>
> ```rust
> // fd 风格
> fn walk<F: FnMut(&DirEntry) -> bool>(mut filter: F) {
>     for entry in entries {
>         if filter(&entry) { /* ... */ }
>     }
> }
> ```

**为什么这个回答出彩？**

1. ✅ 从多个角度解释（调用方式、继承关系、选择建议）
2. ✅ 强调了继承关系这个容易被忽视的关键点
3. ✅ 给出了实用的选择建议
4. ✅ 用 fd 源码举例，展示实际应用

---

### 问题："move 闭包和普通闭包有什么区别？"

**普通回答（❌ 不出彩）：**

> "move 闭包会把变量移动到闭包里，普通闭包只是借用。"

**出彩回答（✅ 推荐）：**

> **move 关键字改变的是闭包的捕获方式，而不是调用方式：**
>
> 1. **普通闭包**：编译器自动选择**最小权限**的捕获方式
>    - 只读取 → 不可变借用 `&T`
>    - 需要修改 → 可变借用 `&mut T`
>    - 需要消费 → 所有权转移 `T`
>
> 2. **move 闭包**：强制将所有捕获的变量的**所有权转移**到闭包中
>    - 即使只是读取，也会转移所有权
>    - Copy 类型会被复制（不是移动），原变量仍可用
>
> 3. **什么时候必须用 move？**
>    - **跨线程**：闭包传给 `thread::spawn`，必须拥有数据所有权
>    - **返回闭包**：从函数返回闭包时，必须拥有捕获变量
>    - **延长生命周期**：闭包比捕获变量活得更久时
>
> **关键区别示意：**
> ```rust
> let s = String::from("hello");
>
> // 普通闭包：借用 s
> let borrow = || println!("{}", s);
> borrow();
> println!("{}", s);  // s 仍可用
>
> // move 闭包：转移 s 的所有权
> let own = move || println!("{}", s);
> own();
> // println!("{}", s);  // 错误！s 已移动
> ```

---

## 9. 【化骨绵掌】

### 卡片1：闭包是什么 🎯

**一句话：** 闭包是可以捕获环境变量的匿名函数。

**举例：**
```rust
let name = "Rust";
let greet = || println!("Hello, {}", name);  // 捕获了 name
greet();  // Hello, Rust
```

**应用：** fd 中的文件过滤条件就是闭包，捕获搜索配置来判断文件是否匹配。

---

### 卡片2：闭包语法 📝

**一句话：** 闭包使用 `|参数| 表达式` 语法，比函数更简洁。

**举例：**
```rust
let double = |x| x * 2;          // 单参数
let add = |x, y| x + y;          // 多参数
let greet = || println!("Hi");   // 无参数
let typed = |x: i32| -> i32 { x + 1 };  // 显式类型
```

**应用：** fd 的迭代器链中，`filter(|e| ...)` 和 `map(|e| ...)` 都是闭包语法。

---

### 卡片3：不可变借用捕获 📖

**一句话：** 只读取环境变量时，闭包以不可变借用（`&T`）方式捕获。

**举例：**
```rust
let x = 10;
let print_x = || println!("x = {}", x);  // &x
print_x();
print_x();  // 可多次调用
println!("{}", x);  // x 仍可用
```

**应用：** fd 的过滤闭包通常只读取配置，使用不可变借用。

---

### 卡片4：可变借用捕获 ✏️

**一句话：** 修改环境变量时，闭包以可变借用（`&mut T`）方式捕获。

**举例：**
```rust
let mut count = 0;
let mut inc = || {
    count += 1;  // &mut count
    println!("{}", count);
};
inc();  // 1
inc();  // 2
```

**应用：** fd 中带计数功能的过滤器需要可变借用来更新统计数据。

---

### 卡片5：所有权转移捕获 🚚

**一句话：** 消费环境变量时，闭包获取其所有权（`T`）。

**举例：**
```rust
let s = String::from("hello");
let consume = || {
    drop(s);  // 消费 s
};
consume();
// consume();  // 错误！s 已被消费
```

**应用：** 单次处理场景，如将数据发送到通道后不再使用。

---

### 卡片6：move 关键字 🔒

**一句话：** `move` 强制闭包获取所有捕获变量的所有权。

**举例：**
```rust
let s = String::from("hello");
let owned = move || println!("{}", s);  // 强制移动 s
owned();
// println!("{}", s);  // 错误！s 已移动

// Copy 类型：move 后仍可用
let x = 42;
let copy_it = move || x;
println!("{}", x);  // x 仍可用（被复制了）
```

**应用：** fd 的多线程搜索必须使用 `move` 将数据传给线程。

---

### 卡片7：Fn/FnMut/FnOnce trait 🔧

**一句话：** 三个 trait 表示闭包的调用方式，形成继承关系：`Fn ⊂ FnMut ⊂ FnOnce`。

**对比：**
```rust
// Fn: &self，可无限调用，不修改环境
// FnMut: &mut self，可多次调用，可修改环境
// FnOnce: self，只能调用一次，消费自身
```

**应用：** fd 的过滤器参数是 `FnMut`，允许更新内部状态同时多次调用。

---

### 卡片8：闭包作为参数 📦

**一句话：** 用泛型 + trait bound 或 `impl Trait` 接受闭包参数。

**举例：**
```rust
// 泛型方式（推荐，零成本）
fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 {
    f(x)
}

// impl Trait 方式（简洁）
fn apply2(f: impl Fn(i32) -> i32, x: i32) -> i32 {
    f(x)
}
```

**应用：** fd 的 `walk` 函数接受 `FnMut` 类型的过滤器闭包。

---

### 卡片9：闭包与迭代器 🔗

**一句话：** 闭包是迭代器适配器的灵魂，两者配合实现数据处理管道。

**举例：**
```rust
let nums = vec![1, 2, 3, 4, 5];
let result: i32 = nums
    .iter()
    .filter(|&&x| x % 2 == 0)  // 闭包过滤
    .map(|&x| x * x)           // 闭包转换
    .sum();                     // 收集
// result = 4 + 16 = 20
```

**应用：** fd 的搜索核心就是 `WalkDir.iter().filter().map().collect()` 管道。

---

### 卡片10：fd 中的闭包应用 🔍

**一句话：** fd 使用闭包实现灵活的文件过滤、并行处理和输出格式化。

**核心应用：**
```rust
// 1. 文件过滤
entries.filter(|e| pattern.is_match(e.file_name()))

// 2. 并行处理
entries.par_iter().for_each(|e| process(e))

// 3. 结果转换
results.map(|e| format_output(e, &config))
```

**总结：** 闭包让 fd 的搜索逻辑高度可配置，同时保持零成本抽象的性能优势。

---

## 10. 【一句话总结】

**闭包是 Rust 中可捕获环境变量的匿名函数，通过 Fn/FnMut/FnOnce trait 实现零成本抽象，在 fd 源码中广泛用于文件过滤回调、迭代器链式处理和并行搜索任务封装。**

---

## 📋 学习检查清单

### 基础掌握
- [ ] 能写出基本闭包语法 `|x| x + 1`
- [ ] 理解三种捕获方式（借用/可变借用/所有权转移）
- [ ] 知道 `move` 关键字的作用和使用场景

### 进阶理解
- [ ] 理解 Fn/FnMut/FnOnce 的区别和继承关系
- [ ] 能编写接受闭包参数的函数
- [ ] 能返回闭包（使用 `impl Fn` 或 `Box<dyn Fn>`）

### 实战应用
- [ ] 熟练使用迭代器 + 闭包组合
- [ ] 能在多线程场景正确使用 `move` 闭包
- [ ] 能阅读 fd 源码中的闭包用法

---

## 🚀 下一步学习

完成闭包学习后，建议：

1. **进入 `04_并发与系统`**
   - 线程 Thread：闭包在多线程中的应用
   - Arc/Mutex：闭包与共享状态
   - Channel：闭包与消息传递

2. **进入 `05_关键Crate`**
   - rayon：并行迭代器 + 闭包
   - walkdir：目录遍历 + 过滤闭包

3. **阅读 fd 源码**
   - `src/walk.rs`：核心遍历逻辑中的闭包
   - `src/filter/`：过滤器闭包实现

---

## 📚 参考资源

- [The Rust Book - Closures](https://doc.rust-lang.org/book/ch13-01-closures.html)
- [Rust by Example - Closures](https://doc.rust-lang.org/rust-by-example/fn/closures.html)
- [fd 源码 - GitHub](https://github.com/sharkdp/fd)

---

*版本：v1.0 | 最后更新：2026-01-05 | 适用于 fd 源码学习*
