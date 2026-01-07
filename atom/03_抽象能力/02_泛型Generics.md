# 泛型 Generics

> Rust fd 源码学习 - 原子化知识点 02（抽象能力篇）

---

## 1. 【30字核心】

**泛型是 Rust 的类型参数化机制，让代码能处理多种类型而无需重复编写，通过单态化实现零成本抽象，是 fd 源码复用逻辑的核心工具。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### 泛型的第一性原理 🎯

#### 1. 最基础的定义

**泛型 = 类型的"变量"**

仅此而已！就像变量存储值一样，泛型参数存储类型。

```rust
// 普通变量：存储值
let x: i32 = 42;

// 泛型参数：存储类型
fn identity<T>(x: T) -> T { x }
//          ↑
//          T 是类型的"变量"，调用时被具体类型替换
```

#### 2. 为什么需要泛型？

**核心问题：如何避免为不同类型编写重复的代码？**

想象一下 fd 需要处理不同类型的搜索结果：

```rust
// 没有泛型：需要为每种类型写一遍
fn first_i32(list: &[i32]) -> Option<&i32> {
    list.first()
}

fn first_string(list: &[String]) -> Option<&String> {
    list.first()
}

fn first_path(list: &[PathBuf]) -> Option<&PathBuf> {
    list.first()
}

// 逻辑完全相同，只是类型不同！代码重复了 3 遍
```

有了泛型：

```rust
// 一个函数处理所有类型
fn first<T>(list: &[T]) -> Option<&T> {
    list.first()
}

// 调用时，编译器自动推断类型
first(&[1, 2, 3]);           // T = i32
first(&["a".to_string()]);   // T = String
first(&[PathBuf::new()]);    // T = PathBuf
```

#### 3. 泛型的三层价值

##### 价值1：代码复用（Code Reuse）

一份代码，多种类型：

```rust
// Vec<T> 可以存储任何类型
let numbers: Vec<i32> = vec![1, 2, 3];
let strings: Vec<String> = vec!["a".into(), "b".into()];
let paths: Vec<PathBuf> = vec![PathBuf::from("/home")];

// 同一个 Vec 实现，处理无限种类型
```

##### 价值2：类型安全（Type Safety）

编译时检查，运行时无忧：

```rust
let mut numbers: Vec<i32> = vec![1, 2, 3];

// 编译错误！类型不匹配
// numbers.push("string");  // expected i32, found &str

// 只能放 i32
numbers.push(4);  // OK
```

##### 价值3：零成本抽象（Zero-Cost Abstraction）

泛型代码和手写特定类型代码性能完全相同：

```rust
// 泛型版本
fn add<T: std::ops::Add<Output = T>>(a: T, b: T) -> T {
    a + b
}

// 编译后，相当于：
fn add_i32(a: i32, b: i32) -> i32 { a + b }
fn add_f64(a: f64, b: f64) -> f64 { a + b }

// 编译器为每种使用的类型生成专门的代码（单态化）
// 运行时没有任何类型检查或间接调用的开销
```

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**

```
1. fd 是文件搜索工具，需要处理多种数据类型
   ↓
2. 文件路径、搜索结果、配置选项都需要通用处理
   ↓
3. 定义泛型函数：fn search<P: AsRef<Path>>(path: P) -> Vec<DirEntry>
   ↓
4. 使用 Option<T> 表示可选值（如 max_depth）
   ↓
5. 使用 Result<T, E> 处理可能失败的操作
   ↓
6. ignore crate 用泛型迭代器遍历目录
   ↓
7. 单态化确保性能与手写代码相同
   ↓
8. fd 的高性能和类型安全得以兼顾
```

#### 5. 一句话总结第一性原理

**泛型是"类型的变量"，让代码从"处理特定类型"升级为"处理任意符合条件的类型"，同时保持类型安全和零运行时开销。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：泛型函数 🔧

**泛型函数使用类型参数，可以处理多种类型的输入。**

```rust
// 基本语法：函数名后加 <T>
fn identity<T>(x: T) -> T {
    x
}

// 多个类型参数
fn pair<T, U>(first: T, second: U) -> (T, U) {
    (first, second)
}

fn main() {
    // 编译器自动推断类型
    let a = identity(42);        // T = i32
    let b = identity("hello");   // T = &str

    // 显式指定类型（turbofish 语法）
    let c = identity::<f64>(3.14);

    // 多个类型参数
    let p = pair(1, "one");      // T = i32, U = &str

    println!("{}, {}, {}, {:?}", a, b, c, p);
}
```

**类型推断的工作原理：**

```rust
fn longest<T>(a: &T, b: &T) -> &T
where
    T: PartialOrd
{
    if a > b { a } else { b }
}

fn main() {
    // 编译器根据参数类型推断 T
    let result = longest(&5, &10);  // T = i32
    println!("Longest: {}", result);

    // 错误：类型必须一致
    // let result = longest(&5, &"hello");  // T = i32 还是 &str？
}
```

**在 fd 源码中的应用：**

```rust
// fd 风格：接受任何可转换为 Path 的类型
fn search<P: AsRef<Path>>(path: P) -> Vec<String> {
    let path = path.as_ref();
    // 现在可以用 &str、String、PathBuf 等调用
    vec![path.display().to_string()]
}

fn main() {
    // 全部可以调用同一个函数
    search("/home");                    // &str
    search(String::from("/home"));      // String
    search(PathBuf::from("/home"));     // PathBuf
}
```

---

### 核心概念2：泛型结构体与枚举 📦

**结构体和枚举也可以使用类型参数。**

```rust
// 泛型结构体
struct Point<T> {
    x: T,
    y: T,
}

// 不同字段可以有不同类型
struct Pair<T, U> {
    first: T,
    second: U,
}

// 泛型枚举（标准库中最常见的两个）
enum Option<T> {
    Some(T),
    None,
}

enum Result<T, E> {
    Ok(T),
    Err(E),
}

fn main() {
    // 同一结构体，不同类型
    let int_point = Point { x: 5, y: 10 };
    let float_point = Point { x: 1.0, y: 4.0 };

    // 混合类型
    let mixed = Pair { first: 42, second: "answer" };

    // Option 和 Result
    let some_number: Option<i32> = Some(5);
    let result: Result<i32, String> = Ok(42);
}
```

**为泛型结构体实现方法：**

```rust
struct Wrapper<T> {
    value: T,
}

// 为所有 T 实现的方法
impl<T> Wrapper<T> {
    fn new(value: T) -> Self {
        Wrapper { value }
    }

    fn get(&self) -> &T {
        &self.value
    }
}

// 只为特定类型实现的方法
impl Wrapper<String> {
    fn len(&self) -> usize {
        self.value.len()
    }
}

fn main() {
    let w1 = Wrapper::new(42);
    let w2 = Wrapper::new(String::from("hello"));

    println!("{}", w1.get());     // 42
    println!("{}", w2.get());     // hello
    println!("{}", w2.len());     // 5 (只有 Wrapper<String> 有这个方法)
    // println!("{}", w1.len()); // 错误！Wrapper<i32> 没有 len 方法
}
```

**在 fd 源码中的应用：**

```rust
// fd 风格：泛型搜索配置
#[derive(Debug, Clone)]
struct SearchConfig<P> {
    path: P,
    pattern: String,
    max_depth: Option<usize>,
    case_sensitive: bool,
}

impl<P: AsRef<Path>> SearchConfig<P> {
    fn new(path: P, pattern: &str) -> Self {
        SearchConfig {
            path,
            pattern: pattern.to_string(),
            max_depth: None,
            case_sensitive: true,
        }
    }

    fn get_path(&self) -> &Path {
        self.path.as_ref()
    }
}

fn main() {
    // 可以用不同类型创建配置
    let config1 = SearchConfig::new("/home", "*.rs");
    let config2 = SearchConfig::new(PathBuf::from("/home"), "*.rs");

    println!("Path: {:?}", config1.get_path());
}
```

---

### 核心概念3：Trait Bounds（特征约束）🔒

**Trait Bound 限制泛型类型必须实现某些 trait。**

```rust
use std::fmt::Display;

// 没有约束：T 可以是任何类型，但无法使用任何方法
fn print_unconstrained<T>(item: T) {
    // println!("{}", item);  // 错误！T 可能没有 Display
}

// 有约束：T 必须实现 Display
fn print_constrained<T: Display>(item: T) {
    println!("{}", item);  // OK！T 保证有 Display
}

fn main() {
    print_constrained(42);       // OK
    print_constrained("hello");  // OK
    // print_constrained(vec![1, 2, 3]);  // 错误！Vec<i32> 没有 Display
}
```

**多种约束语法：**

```rust
use std::fmt::{Debug, Display};

// 语法1：冒号约束
fn method1<T: Display + Clone>(item: T) {
    let copy = item.clone();
    println!("{}", copy);
}

// 语法2：where 子句（更清晰）
fn method2<T>(item: T)
where
    T: Display + Clone,
{
    let copy = item.clone();
    println!("{}", copy);
}

// 复杂约束用 where 更好
fn complex<T, U>(t: T, u: U) -> String
where
    T: Display + Clone,
    U: Debug + Default,
{
    format!("{} {:?}", t.clone(), u)
}

// 约束返回类型
fn create_default<T: Default>() -> T {
    T::default()
}

fn main() {
    let s: String = create_default();  // 返回空字符串
    let n: i32 = create_default();     // 返回 0
    println!("String: '{}', i32: {}", s, n);
}
```

**常用 Trait Bound 组合：**

```rust
// 可打印调试信息
fn debug_print<T: Debug>(item: &T) {
    println!("{:?}", item);
}

// 可比较大小
fn max<T: PartialOrd>(a: T, b: T) -> T {
    if a > b { a } else { b }
}

// 可克隆和比较
fn find_max<T: Clone + PartialOrd>(items: &[T]) -> Option<T> {
    items.iter().max_by(|a, b| a.partial_cmp(b).unwrap()).cloned()
}

// 可在线程间传递（fd 多线程搜索必需）
fn spawn_task<T: Send + 'static>(value: T) {
    std::thread::spawn(move || {
        println!("Got value in new thread");
    });
}

// 可在线程间共享
fn share_across_threads<T: Sync>(value: &T) {
    // 可以安全地在多个线程中引用
}
```

**在 fd 源码中的应用：**

```rust
use std::path::Path;

// fd 风格：文件过滤器必须支持多线程
trait FileFilter: Send + Sync {
    fn matches(&self, path: &Path) -> bool;
}

// 泛型搜索函数，要求过滤器支持多线程
fn parallel_search<F>(filter: F, paths: Vec<PathBuf>)
where
    F: FileFilter + Clone,
{
    // 可以安全地在多线程中使用 filter
    for path in paths {
        if filter.matches(&path) {
            println!("Match: {:?}", path);
        }
    }
}
```

---

### 扩展概念4：单态化（Monomorphization）⚡

**单态化是编译器将泛型代码转换为具体类型代码的过程。**

```rust
// 泛型代码
fn double<T: std::ops::Add<Output = T> + Copy>(x: T) -> T {
    x + x
}

fn main() {
    double(5);      // 使用 i32
    double(3.14);   // 使用 f64
}

// 编译后，相当于生成了两个函数：
// fn double_i32(x: i32) -> i32 { x + x }
// fn double_f64(x: f64) -> f64 { x + x }
```

**单态化的优缺点：**

| 优点 | 缺点 |
|------|------|
| 零运行时开销 | 编译时间增加 |
| 可以内联优化 | 二进制体积可能增大 |
| 类型完全确定 | 编译错误信息复杂 |

```rust
// 示例：Vec<T> 的单态化
fn main() {
    let v1: Vec<i32> = vec![1, 2, 3];
    let v2: Vec<String> = vec!["a".into()];
    let v3: Vec<f64> = vec![1.0, 2.0];

    // 编译器生成：
    // Vec<i32> 的完整实现
    // Vec<String> 的完整实现
    // Vec<f64> 的完整实现
    // 每个都是独立的、优化过的代码
}
```

**与动态分发的对比：**

```rust
use std::fmt::Display;

// 静态分发（单态化）：编译时确定类型
fn static_print<T: Display>(item: T) {
    println!("{}", item);  // 直接调用，可内联
}

// 动态分发（trait object）：运行时确定类型
fn dynamic_print(item: &dyn Display) {
    println!("{}", item);  // 通过虚表间接调用
}

fn main() {
    static_print(42);       // 编译为 static_print_i32
    static_print("hello");  // 编译为 static_print_str

    dynamic_print(&42);     // 运行时查虚表
    dynamic_print(&"hello"); // 运行时查虚表
}
```

---

### 扩展概念5：where 子句高级用法 📝

**where 子句可以表达复杂的类型约束。**

```rust
use std::fmt::Debug;

// 约束关联类型
fn print_iter<I>(iter: I)
where
    I: Iterator,
    I::Item: Debug,  // 约束迭代器的 Item 类型
{
    for item in iter {
        println!("{:?}", item);
    }
}

// 约束引用类型
fn process<'a, T>(items: &'a [T])
where
    T: Debug + 'a,  // T 必须活得和 'a 一样长
{
    for item in items {
        println!("{:?}", item);
    }
}

// 条件实现
struct Pair<T> {
    x: T,
    y: T,
}

// 只有当 T 实现 Display 时，Pair<T> 才有 display 方法
impl<T> Pair<T>
where
    T: std::fmt::Display,
{
    fn display(&self) {
        println!("({}, {})", self.x, self.y);
    }
}

// 只有当 T 实现 PartialOrd 时，才有 cmp_display 方法
impl<T> Pair<T>
where
    T: std::fmt::Display + PartialOrd,
{
    fn cmp_display(&self) {
        if self.x >= self.y {
            println!("x is larger: {}", self.x);
        } else {
            println!("y is larger: {}", self.y);
        }
    }
}

fn main() {
    let pair = Pair { x: 5, y: 10 };
    pair.display();      // OK
    pair.cmp_display();  // OK

    print_iter(vec![1, 2, 3].into_iter());
}
```

---

### 扩展概念6：关联类型 vs 泛型参数 🏷️

**关联类型是 trait 内部的类型占位符，泛型参数是外部指定的类型。**

```rust
// 泛型参数：一个类型可以对多种参数实现同一个 trait
trait Add<RHS> {
    fn add(&self, rhs: RHS) -> Self;
}

// i32 可以和 i32 相加
impl Add<i32> for i32 {
    fn add(&self, rhs: i32) -> Self { self + rhs }
}

// i32 也可以和 i64 相加（返回 i32）
impl Add<i64> for i32 {
    fn add(&self, rhs: i64) -> Self { self + (rhs as i32) }
}

// 关联类型：一个类型对一个 trait 只有一种实现
trait Iterator {
    type Item;  // 关联类型
    fn next(&mut self) -> Option<Self::Item>;
}

// Vec<i32> 的迭代器只能产出 i32
struct VecIterator {
    data: Vec<i32>,
    index: usize,
}

impl Iterator for VecIterator {
    type Item = i32;  // 确定关联类型
    fn next(&mut self) -> Option<Self::Item> {
        if self.index < self.data.len() {
            let val = self.data[self.index];
            self.index += 1;
            Some(val)
        } else {
            None
        }
    }
}
```

**选择原则：**

| 场景 | 选择 | 原因 |
|------|------|------|
| 一个类型可能有多种实现 | 泛型参数 | 如 `Add<i32>` 和 `Add<f64>` |
| 一个类型只有一种实现 | 关联类型 | 如 `Iterator::Item` |
| 调用者需要指定类型 | 泛型参数 | 类型在外部决定 |
| 实现者决定类型 | 关联类型 | 类型在实现时确定 |

---

### 扩展概念7：默认类型参数 🎯

**泛型参数可以有默认值。**

```rust
// 标准库的 Add trait 使用默认类型参数
trait Add<RHS = Self> {  // 默认 RHS = Self
    type Output;
    fn add(self, rhs: RHS) -> Self::Output;
}

// 实现时可以省略 RHS，默认为 Self
impl Add for i32 {
    type Output = i32;
    fn add(self, rhs: Self) -> Self::Output {
        self + rhs
    }
}

// 也可以显式指定不同的类型
impl Add<f64> for i32 {
    type Output = f64;
    fn add(self, rhs: f64) -> Self::Output {
        (self as f64) + rhs
    }
}

// 自定义结构体使用默认类型参数
struct Container<T = i32> {
    value: T,
}

fn main() {
    let c1: Container = Container { value: 42 };       // T = i32（默认）
    let c2: Container<String> = Container { value: "hello".into() };

    println!("{}, {}", c1.value, c2.value);
}
```

---

### 扩展概念8：const 泛型 🔢

**const 泛型允许使用常量值作为泛型参数（Rust 1.51+）。**

```rust
// 数组长度作为泛型参数
fn print_array<T: std::fmt::Debug, const N: usize>(arr: [T; N]) {
    println!("{:?}", arr);
}

// 固定大小的缓冲区
struct Buffer<const SIZE: usize> {
    data: [u8; SIZE],
}

impl<const SIZE: usize> Buffer<SIZE> {
    fn new() -> Self {
        Buffer { data: [0; SIZE] }
    }

    fn capacity(&self) -> usize {
        SIZE
    }
}

fn main() {
    print_array([1, 2, 3]);          // N = 3
    print_array([1, 2, 3, 4, 5]);    // N = 5

    let small: Buffer<64> = Buffer::new();
    let large: Buffer<1024> = Buffer::new();

    println!("Small: {}, Large: {}", small.capacity(), large.capacity());
}
```

**在 fd 源码中的潜在应用：**

```rust
// 固定大小的路径缓冲区（避免堆分配）
struct PathBuffer<const N: usize> {
    data: [u8; N],
    len: usize,
}

impl<const N: usize> PathBuffer<N> {
    fn new() -> Self {
        PathBuffer { data: [0; N], len: 0 }
    }

    fn push(&mut self, byte: u8) -> bool {
        if self.len < N {
            self.data[self.len] = byte;
            self.len += 1;
            true
        } else {
            false
        }
    }
}
```

---

### 扩展概念9：生命周期作为泛型参数 ⏳

**生命周期也是一种泛型参数，用于标注引用的有效范围。**

```rust
// 生命周期参数
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

// 结构体中的生命周期
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }

    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("Attention: {}", announcement);
        self.part
    }
}

// 泛型类型 + 生命周期
fn find_match<'a, T>(items: &'a [T], predicate: fn(&T) -> bool) -> Option<&'a T>
where
    T: std::fmt::Debug,
{
    for item in items {
        if predicate(item) {
            return Some(item);
        }
    }
    None
}

fn main() {
    let s1 = String::from("long string");
    let s2 = "short";

    let result = longest(&s1, s2);
    println!("Longest: {}", result);

    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().unwrap();
    let excerpt = ImportantExcerpt { part: first_sentence };
    println!("Excerpt: {}", excerpt.part);
}
```

---

### 扩展概念10：PhantomData 👻

**PhantomData 是零大小的标记类型，用于告诉编译器类型拥有某些泛型参数。**

```rust
use std::marker::PhantomData;

// 单位系统：编译时检查单位是否匹配
struct Meters;
struct Seconds;

struct Measurement<T, Unit> {
    value: T,
    _unit: PhantomData<Unit>,  // 不占用内存，只用于类型标记
}

impl<T, Unit> Measurement<T, Unit> {
    fn new(value: T) -> Self {
        Measurement {
            value,
            _unit: PhantomData,
        }
    }
}

// 只允许相同单位的测量值相加
impl<T: std::ops::Add<Output = T>, Unit> std::ops::Add for Measurement<T, Unit> {
    type Output = Self;
    fn add(self, other: Self) -> Self {
        Measurement::new(self.value + other.value)
    }
}

fn main() {
    let distance1: Measurement<f64, Meters> = Measurement::new(100.0);
    let distance2: Measurement<f64, Meters> = Measurement::new(50.0);
    let total = distance1 + distance2;
    println!("Total distance: {} meters", total.value);

    let time: Measurement<f64, Seconds> = Measurement::new(10.0);
    // let invalid = distance2 + time;  // 编译错误！不能把米和秒相加
}
```

**在 fd 源码中的潜在应用：**

```rust
// 类型安全的句柄
struct FileHandle<T> {
    id: u64,
    _type: PhantomData<T>,
}

struct Regular;
struct Directory;

impl FileHandle<Regular> {
    fn read(&self) -> String {
        format!("Reading file {}", self.id)
    }
}

impl FileHandle<Directory> {
    fn list(&self) -> Vec<String> {
        vec![format!("Contents of dir {}", self.id)]
    }
}

fn main() {
    let file: FileHandle<Regular> = FileHandle { id: 1, _type: PhantomData };
    let dir: FileHandle<Directory> = FileHandle { id: 2, _type: PhantomData };

    println!("{}", file.read());
    // file.list();  // 错误！Regular 文件没有 list 方法

    println!("{:?}", dir.list());
    // dir.read();  // 错误！Directory 没有 read 方法
}
```

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 fd 源码阅读：

### 4.1 泛型函数基本语法

```rust
// 定义泛型函数
fn identity<T>(x: T) -> T {
    x
}

// 调用（类型自动推断）
let a = identity(42);       // T = i32
let b = identity("hello");  // T = &str

// 显式指定类型（turbofish 语法）
let c = identity::<f64>(3.14);
```

### 4.2 Trait Bound 约束

```rust
use std::fmt::Display;

// 要求 T 实现 Display trait
fn print<T: Display>(item: T) {
    println!("{}", item);
}

// 多个约束
fn process<T: Display + Clone>(item: T) {
    let copy = item.clone();
    println!("{}", copy);
}

// where 子句（复杂约束更清晰）
fn complex<T, U>(t: T, u: U)
where
    T: Display + Clone,
    U: Debug + Default,
{
    // ...
}
```

### 4.3 泛型结构体

```rust
// 定义
struct Wrapper<T> {
    value: T,
}

// 实现方法
impl<T> Wrapper<T> {
    fn new(value: T) -> Self {
        Wrapper { value }
    }

    fn get(&self) -> &T {
        &self.value
    }
}

// 使用
let w = Wrapper::new(42);
println!("{}", w.get());
```

### 4.4 常用泛型类型

```rust
// Option<T>：可选值
let some: Option<i32> = Some(5);
let none: Option<i32> = None;

// Result<T, E>：可能失败的操作
let ok: Result<i32, String> = Ok(42);
let err: Result<i32, String> = Err("failed".into());

// Vec<T>：动态数组
let numbers: Vec<i32> = vec![1, 2, 3];

// HashMap<K, V>：哈希表
use std::collections::HashMap;
let mut map: HashMap<String, i32> = HashMap::new();
map.insert("one".into(), 1);
```

### 4.5 常用 Trait Bounds

```rust
// 常用约束一览
fn example<T>()
where
    T: Clone,           // 可克隆
    T: Debug,           // 可调试打印
    T: Default,         // 有默认值
    T: Send,            // 可发送到其他线程
    T: Sync,            // 可在线程间共享
    T: 'static,         // 生命周期为 'static
{
    // ...
}

// AsRef<Path>：接受任何可转换为 Path 的类型
use std::path::Path;

fn read_file<P: AsRef<Path>>(path: P) {
    let path = path.as_ref();
    println!("Reading: {:?}", path);
}

// 可以传入 &str, String, PathBuf 等
read_file("/home/user");
read_file(String::from("/home/user"));
```

**这些知识足以：**
- 理解 fd 源码中的泛型函数和结构体
- 读懂 trait bound 约束的含义
- 理解 `Option<T>` 和 `Result<T, E>` 的使用
- 为后续学习迭代器、闭包打基础

---

## 5. 【1个类比】

### 类比1：泛型函数 ≈ TypeScript 泛型函数 🎨

**几乎相同的语法：**

```typescript
// TypeScript
function identity<T>(x: T): T {
    return x;
}

let a = identity<number>(42);
let b = identity("hello");  // 类型推断
```

```rust
// Rust
fn identity<T>(x: T) -> T {
    x
}

let a = identity::<i32>(42);
let b = identity("hello");  // 类型推断
```

**关键区别：**
- TypeScript：类型在运行时被擦除
- Rust：类型在编译时被单态化（生成具体代码）

---

### 类比2：Trait Bound ≈ TypeScript extends 约束 🔒

```typescript
// TypeScript：T 必须有 length 属性
interface Lengthwise {
    length: number;
}

function logLength<T extends Lengthwise>(arg: T): T {
    console.log(arg.length);
    return arg;
}

logLength("hello");  // OK, string 有 length
logLength([1, 2]);   // OK, array 有 length
// logLength(42);    // 错误！number 没有 length
```

```rust
// Rust：T 必须实现 Display trait
use std::fmt::Display;

fn print<T: Display>(arg: T) {
    println!("{}", arg);
}

print("hello");  // OK
print(42);       // OK
// print(vec![1, 2]);  // 错误！Vec<i32> 没有 Display
```

---

### 类比3：Option<T> ≈ T | null / T | undefined 📦

```typescript
// TypeScript
function findUser(id: number): User | null {
    if (id === 1) return { name: "Alice" };
    return null;
}

const user = findUser(1);
if (user !== null) {
    console.log(user.name);  // 必须先检查
}

// 或使用可选链
console.log(user?.name);
```

```rust
// Rust
fn find_user(id: i32) -> Option<User> {
    if id == 1 {
        Some(User { name: "Alice".into() })
    } else {
        None
    }
}

let user = find_user(1);
if let Some(u) = user {
    println!("{}", u.name);  // 必须先解包
}

// 或使用 ? 运算符（在返回 Option 的函数中）
let name = find_user(1)?.name;
```

---

### 类比4：Result<T, E> ≈ Promise<T> / try-catch 🎯

```typescript
// TypeScript/JavaScript
async function fetchData(): Promise<Data> {
    try {
        const response = await fetch("/api");
        return response.json();
    } catch (error) {
        throw new Error("Failed to fetch");
    }
}

// 使用
fetchData()
    .then(data => console.log(data))
    .catch(err => console.error(err));
```

```rust
// Rust
fn read_file(path: &str) -> Result<String, std::io::Error> {
    std::fs::read_to_string(path)
}

// 使用
match read_file("data.txt") {
    Ok(content) => println!("{}", content),
    Err(e) => eprintln!("Error: {}", e),
}

// 或使用 ? 运算符
fn process() -> Result<(), std::io::Error> {
    let content = read_file("data.txt")?;  // 自动传播错误
    println!("{}", content);
    Ok(())
}
```

---

### 类比5：Vec<T> ≈ Array<T> 📚

```typescript
// TypeScript
const numbers: Array<number> = [1, 2, 3];
numbers.push(4);
console.log(numbers.length);

const mapped: Array<string> = numbers.map(n => n.toString());
```

```rust
// Rust
let mut numbers: Vec<i32> = vec![1, 2, 3];
numbers.push(4);
println!("{}", numbers.len());

let mapped: Vec<String> = numbers.iter().map(|n| n.to_string()).collect();
```

---

### 类比6：单态化 ≈ 编译时模板展开（与类型擦除相反）🔧

```typescript
// TypeScript：类型擦除
// 编译后泛型类型信息消失
function identity<T>(x: T): T {
    return x;
}

// 编译为 JavaScript 后：
// function identity(x) { return x; }
// 所有类型信息都没了！
```

```rust
// Rust：单态化
fn identity<T>(x: T) -> T {
    x
}

identity(42);      // T = i32
identity("hello"); // T = &str

// 编译后生成两个函数：
// fn identity_i32(x: i32) -> i32 { x }
// fn identity_str(x: &str) -> &str { x }
// 每种类型都有专门的、优化过的代码！
```

---

### 类比总结表

| Rust | TypeScript/JavaScript | 说明 |
|------|----------------------|------|
| `fn foo<T>(x: T)` | `function foo<T>(x: T)` | 泛型函数 |
| `T: Display` | `T extends Displayable` | 类型约束 |
| `Option<T>` | `T \| null` | 可选值 |
| `Result<T, E>` | `Promise<T>` / try-catch | 错误处理 |
| `Vec<T>` | `Array<T>` | 动态数组 |
| 单态化 | 类型擦除（相反） | 泛型处理方式 |
| `impl<T> Foo<T>` | `class Foo<T>` | 泛型实现 |
| `where T: Clone` | `<T extends Clonable>` | 复杂约束 |
| `PhantomData<T>` | 类型标记（无直接对应） | 零大小类型标记 |

---

## 6. 【反直觉点】

### 误区1："泛型有运行时性能开销" ❌

**为什么错？**
- Rust 泛型在编译时单态化，生成具体类型的代码
- 运行时没有任何类型检查或间接调用
- 性能与手写特定类型代码完全相同

**为什么人们容易这样错？**
- Java 泛型使用类型擦除，运行时需要类型检查
- C++ 模板虽然也单态化，但"模板 = 慢编译"的印象深刻
- 误以为"通用 = 慢"

**正确理解：**

```rust
// 泛型版本
fn add<T: std::ops::Add<Output = T>>(a: T, b: T) -> T {
    a + b
}

fn main() {
    let result = add(1, 2);  // 调用 add::<i32>
}

// 编译后，与这段代码完全等价：
fn add_i32(a: i32, b: i32) -> i32 {
    a + b  // 直接的机器码加法，无任何开销
}

// 实际上，编译器可能还会内联，变成：
// let result = 1 + 2;
// 甚至直接优化为：
// let result = 3;
```

**性能对比：**

```rust
// 方案1：泛型（零开销）
fn max_generic<T: PartialOrd>(a: T, b: T) -> T {
    if a > b { a } else { b }
}

// 方案2：trait object（有开销）
fn max_dynamic(a: &dyn PartialOrd<i32>, b: &dyn PartialOrd<i32>) -> &dyn PartialOrd<i32> {
    // 需要虚表查找
    if a >= b { a } else { b }
}

// 泛型版本编译后与手写 max_i32 性能相同
// trait object 版本有虚表查找开销
```

---

### 误区2："泛型 = 可以接受任何类型" ❌

**为什么错？**
- 没有约束的泛型确实可以接受任何类型
- 但无法对类型做任何有意义的操作
- 实际使用中几乎总是需要 trait bound

**为什么人们容易这样错？**
- 看到 `<T>` 以为 T 可以是任何类型
- 忽略了 trait bound 的重要性
- 来自动态语言的背景（JS/Python 可以对任何类型调用方法）

**正确理解：**

```rust
// 没有约束：只能做极少的事
fn useless<T>(x: T) {
    // let y = x + x;      // 错误！T 可能没有 + 运算
    // println!("{}", x);  // 错误！T 可能没有 Display
    // let z = x.clone();  // 错误！T 可能没有 Clone

    // 只能做：
    let _moved = x;         // 移动
    drop(x);                // 丢弃（但 x 已被移动）
}

// 有约束：才能做有意义的操作
fn useful<T: std::fmt::Display + Clone>(x: T) {
    let y = x.clone();      // OK，因为 T: Clone
    println!("{}", y);      // OK，因为 T: Display
}

// fd 中的实际例子
fn search<P: AsRef<Path>>(path: P) {
    let path = path.as_ref();  // 只有 AsRef<Path> 才能调用 as_ref
    // ...
}
```

---

### 误区3："Trait Bound 越多越好，越安全" ❌

**为什么错？**
- 过多的约束限制了函数的通用性
- 增加了调用者的负担
- 可能导致不必要的 derive 或实现

**为什么人们容易这样错？**
- "安全第一"的思维
- 习惯性添加常用 trait（Debug, Clone 等）
- 没有思考"这个函数真正需要什么能力"

**正确理解：**

```rust
// ❌ 过度约束
fn process_bad<T: Debug + Clone + Default + PartialEq + Send + Sync>(x: T) {
    println!("{:?}", x);  // 只用到了 Debug！
}

// ✅ 最小约束
fn process_good<T: Debug>(x: T) {
    println!("{:?}", x);  // 只要求真正需要的
}

// 调用者的区别：
struct MyType;  // 假设只实现了 Debug

impl std::fmt::Debug for MyType {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "MyType")
    }
}

fn main() {
    let my = MyType;
    // process_bad(my);   // 错误！MyType 没有 Clone, Default 等
    process_good(my);     // OK！只需要 Debug
}
```

**最小约束原则：**

```rust
// 只要求函数真正使用的能力
fn find_first<T>(items: &[T], predicate: fn(&T) -> bool) -> Option<&T> {
    // 不需要 T 实现任何 trait！
    items.iter().find(|&x| predicate(x))
}

fn find_and_clone<T: Clone>(items: &[T], predicate: fn(&T) -> bool) -> Option<T> {
    // 需要 Clone，因为要返回拥有的值
    items.iter().find(|&x| predicate(x)).cloned()
}

fn find_and_print<T: Debug>(items: &[T], predicate: fn(&T) -> bool) {
    // 需要 Debug，因为要打印
    if let Some(item) = items.iter().find(|&x| predicate(x)) {
        println!("Found: {:?}", item);
    }
}
```

---

## 7. 【实战代码】

```rust
//! 模拟 fd 的泛型设计模式
//! 展示泛型在实际项目中的应用
//! 运行方式：cargo run

use std::path::{Path, PathBuf};
use std::fmt::Debug;

// ===== 1. 泛型搜索配置 =====

/// 搜索配置，使用泛型路径类型
#[derive(Debug, Clone)]
struct SearchConfig<P> {
    path: P,
    pattern: String,
    max_depth: Option<usize>,
    case_sensitive: bool,
}

impl<P: AsRef<Path>> SearchConfig<P> {
    /// 创建新配置
    fn new(path: P, pattern: &str) -> Self {
        SearchConfig {
            path,
            pattern: pattern.to_string(),
            max_depth: None,
            case_sensitive: true,
        }
    }

    /// 设置最大深度
    fn max_depth(mut self, depth: usize) -> Self {
        self.max_depth = Some(depth);
        self
    }

    /// 设置大小写敏感
    fn case_sensitive(mut self, sensitive: bool) -> Self {
        self.case_sensitive = sensitive;
        self
    }

    /// 获取路径引用
    fn get_path(&self) -> &Path {
        self.path.as_ref()
    }
}

// ===== 2. 泛型结果容器 =====

/// 搜索结果，使用泛型存储不同类型的匹配项
#[derive(Debug)]
struct SearchResults<T> {
    items: Vec<T>,
    total_scanned: usize,
}

impl<T> SearchResults<T> {
    fn new() -> Self {
        SearchResults {
            items: Vec::new(),
            total_scanned: 0,
        }
    }

    fn add(&mut self, item: T) {
        self.items.push(item);
    }

    fn scanned(&mut self) {
        self.total_scanned += 1;
    }

    fn count(&self) -> usize {
        self.items.len()
    }
}

// 为可迭代的结果添加方法
impl<T: Clone> SearchResults<T> {
    fn get_all(&self) -> Vec<T> {
        self.items.clone()
    }
}

// 为可打印的结果添加方法
impl<T: Debug> SearchResults<T> {
    fn print_all(&self) {
        for (i, item) in self.items.iter().enumerate() {
            println!("  {}. {:?}", i + 1, item);
        }
    }
}

// ===== 3. 泛型过滤器 trait =====

/// 文件过滤器 trait
trait FileFilter {
    fn matches(&self, path: &Path) -> bool;
    fn name(&self) -> &str;
}

/// 扩展名过滤器
struct ExtensionFilter {
    extensions: Vec<String>,
}

impl ExtensionFilter {
    fn new(exts: &[&str]) -> Self {
        ExtensionFilter {
            extensions: exts.iter().map(|s| s.to_string()).collect(),
        }
    }
}

impl FileFilter for ExtensionFilter {
    fn matches(&self, path: &Path) -> bool {
        path.extension()
            .and_then(|e| e.to_str())
            .map(|e| self.extensions.iter().any(|ext| ext == e))
            .unwrap_or(false)
    }

    fn name(&self) -> &str {
        "ExtensionFilter"
    }
}

/// 模式过滤器
struct PatternFilter {
    pattern: String,
    case_sensitive: bool,
}

impl PatternFilter {
    fn new(pattern: &str, case_sensitive: bool) -> Self {
        PatternFilter {
            pattern: if case_sensitive {
                pattern.to_string()
            } else {
                pattern.to_lowercase()
            },
            case_sensitive,
        }
    }
}

impl FileFilter for PatternFilter {
    fn matches(&self, path: &Path) -> bool {
        let name = path.file_name()
            .and_then(|n| n.to_str())
            .unwrap_or("");

        let name = if self.case_sensitive {
            name.to_string()
        } else {
            name.to_lowercase()
        };

        name.contains(&self.pattern)
    }

    fn name(&self) -> &str {
        "PatternFilter"
    }
}

// ===== 4. 泛型搜索函数 =====

/// 使用泛型过滤器搜索
fn search_with_filter<F: FileFilter>(
    paths: &[PathBuf],
    filter: &F,
) -> SearchResults<PathBuf> {
    let mut results = SearchResults::new();

    for path in paths {
        results.scanned();
        if filter.matches(path) {
            results.add(path.clone());
        }
    }

    results
}

/// 使用多个过滤器（泛型 + trait bound）
fn search_with_filters<F1, F2>(
    paths: &[PathBuf],
    filter1: &F1,
    filter2: &F2,
) -> SearchResults<PathBuf>
where
    F1: FileFilter,
    F2: FileFilter,
{
    let mut results = SearchResults::new();

    for path in paths {
        results.scanned();
        if filter1.matches(path) && filter2.matches(path) {
            results.add(path.clone());
        }
    }

    results
}

// ===== 5. 泛型工具函数 =====

/// 泛型 first 函数
fn first<T>(items: &[T]) -> Option<&T> {
    items.first()
}

/// 泛型 find 函数
fn find<T, F>(items: &[T], predicate: F) -> Option<&T>
where
    F: Fn(&T) -> bool,
{
    items.iter().find(|&x| predicate(x))
}

/// 泛型 map 函数
fn map<T, U, F>(items: &[T], mapper: F) -> Vec<U>
where
    F: Fn(&T) -> U,
{
    items.iter().map(mapper).collect()
}

/// 泛型比较函数
fn max_by_key<T, K, F>(items: &[T], key_fn: F) -> Option<&T>
where
    K: Ord,
    F: Fn(&T) -> K,
{
    items.iter().max_by_key(|x| key_fn(x))
}

// ===== 6. 泛型构建器模式 =====

/// 泛型构建器
struct Builder<T> {
    value: Option<T>,
    validated: bool,
}

impl<T> Builder<T> {
    fn new() -> Self {
        Builder {
            value: None,
            validated: false,
        }
    }

    fn set(mut self, value: T) -> Self {
        self.value = Some(value);
        self
    }

    fn validate(mut self) -> Self {
        self.validated = true;
        self
    }

    fn build(self) -> Option<T> {
        if self.validated {
            self.value
        } else {
            None
        }
    }
}

// 为实现 Default 的类型添加额外方法
impl<T: Default> Builder<T> {
    fn set_default(mut self) -> Self {
        self.value = Some(T::default());
        self
    }
}

// ===== 7. const 泛型示例 =====

/// 固定大小的缓冲区
struct Buffer<const N: usize> {
    data: [u8; N],
    len: usize,
}

impl<const N: usize> Buffer<N> {
    fn new() -> Self {
        Buffer {
            data: [0; N],
            len: 0,
        }
    }

    fn push(&mut self, byte: u8) -> bool {
        if self.len < N {
            self.data[self.len] = byte;
            self.len += 1;
            true
        } else {
            false
        }
    }

    fn capacity(&self) -> usize {
        N
    }

    fn len(&self) -> usize {
        self.len
    }
}

// ===== 主函数 =====

fn main() {
    println!("===== Rust 泛型实战演示 =====\n");

    // 模拟文件列表
    let test_files: Vec<PathBuf> = vec![
        "src/main.rs",
        "src/lib.rs",
        "tests/test_search.rs",
        "Cargo.toml",
        "README.md",
        "config.json",
        "data.txt",
    ].into_iter().map(PathBuf::from).collect();

    // ===== 演示1：泛型搜索配置 =====
    println!("--- 1. 泛型搜索配置 ---\n");

    // 可以用不同类型创建配置
    let config1 = SearchConfig::new("/home/user", "*.rs")
        .max_depth(5)
        .case_sensitive(false);

    let config2 = SearchConfig::new(PathBuf::from("/var/log"), "error");

    let config3 = SearchConfig::new(String::from("/tmp"), "test");

    println!("Config1 path: {:?}", config1.get_path());
    println!("Config2 path: {:?}", config2.get_path());
    println!("Config3 path: {:?}", config3.get_path());
    println!();

    // ===== 演示2：泛型过滤器 =====
    println!("--- 2. 泛型过滤器搜索 ---\n");

    let ext_filter = ExtensionFilter::new(&["rs", "toml"]);
    let results = search_with_filter(&test_files, &ext_filter);

    println!("ExtensionFilter 结果 (扫描 {} 个, 匹配 {} 个):",
             results.total_scanned, results.count());
    results.print_all();
    println!();

    let pattern_filter = PatternFilter::new("test", false);
    let results = search_with_filter(&test_files, &pattern_filter);

    println!("PatternFilter 结果 (扫描 {} 个, 匹配 {} 个):",
             results.total_scanned, results.count());
    results.print_all();
    println!();

    // ===== 演示3：组合多个过滤器 =====
    println!("--- 3. 组合多个泛型过滤器 ---\n");

    let ext_filter = ExtensionFilter::new(&["rs"]);
    let pattern_filter = PatternFilter::new("test", false);

    let results = search_with_filters(&test_files, &ext_filter, &pattern_filter);
    println!(".rs 文件 + 包含 'test' (匹配 {} 个):", results.count());
    results.print_all();
    println!();

    // ===== 演示4：泛型工具函数 =====
    println!("--- 4. 泛型工具函数 ---\n");

    let numbers = vec![3, 1, 4, 1, 5, 9, 2, 6];

    // first
    println!("First: {:?}", first(&numbers));

    // find
    let found = find(&numbers, |&x| x > 5);
    println!("First > 5: {:?}", found);

    // map
    let doubled: Vec<i32> = map(&numbers, |&x| x * 2);
    println!("Doubled: {:?}", doubled);

    // max_by_key
    let strings = vec!["short", "very long string", "medium"];
    let longest = max_by_key(&strings, |s| s.len());
    println!("Longest string: {:?}", longest);
    println!();

    // ===== 演示5：泛型构建器 =====
    println!("--- 5. 泛型构建器模式 ---\n");

    // 构建 i32
    let num: Option<i32> = Builder::new()
        .set(42)
        .validate()
        .build();
    println!("Built number: {:?}", num);

    // 构建 String
    let text: Option<String> = Builder::new()
        .set(String::from("Hello"))
        .validate()
        .build();
    println!("Built string: {:?}", text);

    // 使用默认值
    let default_str: Option<String> = Builder::new()
        .set_default()  // 只有 T: Default 时才有这个方法
        .validate()
        .build();
    println!("Built with default: {:?}", default_str);

    // 未验证的构建器
    let unvalidated: Option<i32> = Builder::new()
        .set(100)
        .build();  // 没有调用 validate()
    println!("Unvalidated: {:?}", unvalidated);
    println!();

    // ===== 演示6：const 泛型 =====
    println!("--- 6. const 泛型缓冲区 ---\n");

    let mut small_buf: Buffer<8> = Buffer::new();
    let mut large_buf: Buffer<1024> = Buffer::new();

    for i in 0..10 {
        let pushed = small_buf.push(i as u8);
        if !pushed {
            println!("Small buffer full at index {}", i);
            break;
        }
    }

    for i in 0..5 {
        large_buf.push(i as u8);
    }

    println!("Small buffer: capacity={}, len={}", small_buf.capacity(), small_buf.len());
    println!("Large buffer: capacity={}, len={}", large_buf.capacity(), large_buf.len());
    println!();

    // ===== 演示7：类型推断 =====
    println!("--- 7. 类型推断演示 ---\n");

    // 编译器自动推断类型
    let v1 = vec![1, 2, 3];           // Vec<i32>
    let v2 = vec!["a", "b", "c"];     // Vec<&str>

    // turbofish 语法显式指定
    let v3 = vec![1, 2, 3].into_iter().collect::<Vec<_>>();
    let sum = [1, 2, 3].iter().sum::<i32>();

    println!("v1: {:?}", v1);
    println!("v2: {:?}", v2);
    println!("v3: {:?}", v3);
    println!("sum: {}", sum);

    println!("\n✅ 所有演示完成！");
}
```

**运行输出示例：**

```
===== Rust 泛型实战演示 =====

--- 1. 泛型搜索配置 ---

Config1 path: "/home/user"
Config2 path: "/var/log"
Config3 path: "/tmp"

--- 2. 泛型过滤器搜索 ---

ExtensionFilter 结果 (扫描 7 个, 匹配 4 个):
  1. "src/main.rs"
  2. "src/lib.rs"
  3. "tests/test_search.rs"
  4. "Cargo.toml"

PatternFilter 结果 (扫描 7 个, 匹配 1 个):
  1. "tests/test_search.rs"

--- 3. 组合多个泛型过滤器 ---

.rs 文件 + 包含 'test' (匹配 1 个):
  1. "tests/test_search.rs"

--- 4. 泛型工具函数 ---

First: Some(3)
First > 5: Some(9)
Doubled: [6, 2, 8, 2, 10, 18, 4, 12]
Longest string: Some("very long string")

--- 5. 泛型构建器模式 ---

Built number: Some(42)
Built string: Some("Hello")
Built with default: Some("")
Unvalidated: None

--- 6. const 泛型缓冲区 ---

Small buffer full at index 8
Small buffer: capacity=8, len=8
Large buffer: capacity=1024, len=5

--- 7. 类型推断演示 ---

v1: [1, 2, 3]
v2: ["a", "b", "c"]
v3: [1, 2, 3]
sum: 6

✅ 所有演示完成！
```

---

## 8. 【面试必问】

### 问题1："Rust 泛型和 Java/Go 泛型有什么区别？"

**普通回答（❌ 不出彩）：**
"都是类型参数化，Rust 用 `<T>`，Java 也用 `<T>`。"

**出彩回答（✅ 推荐）：**

> **Rust 泛型和 Java/Go 泛型有三个根本区别：**
>
> 1. **实现机制：单态化 vs 类型擦除**
>    - Rust：编译时单态化，为每种类型生成专门代码
>    - Java：运行时类型擦除，泛型信息在运行时消失
>    - Go（1.18+）：字典传递或单态化，取决于编译器优化
>    ```rust
>    // Rust：编译后生成 foo_i32 和 foo_string
>    fn foo<T: Display>(x: T) { println!("{}", x); }
>    foo(42);       // 调用 foo_i32
>    foo("hello");  // 调用 foo_str
>    ```
>    ```java
>    // Java：编译后只有一个 foo，运行时类型检查
>    <T> void foo(T x) { System.out.println(x); }
>    ```
>
> 2. **性能影响：零成本抽象 vs 装箱开销**
>    - Rust：泛型代码性能与手写特定类型代码完全相同
>    - Java：基本类型需要装箱（int → Integer），有内存和性能开销
>    ```rust
>    // Rust：Vec<i32> 直接存储 i32
>    let v: Vec<i32> = vec![1, 2, 3];
>    ```
>    ```java
>    // Java：ArrayList<Integer> 存储的是对象引用
>    List<Integer> v = List.of(1, 2, 3);  // 装箱！
>    ```
>
> 3. **约束表达：Trait Bound vs 接口约束**
>    - Rust：trait bound 更灵活，支持关联类型、默认实现
>    - Java/Go：接口约束相对简单
>    ```rust
>    // Rust：可以约束关联类型
>    fn process<I: Iterator<Item = i32>>(iter: I) { ... }
>    ```
>
> **在 fd 源码中的应用**：fd 大量使用泛型实现高性能的文件搜索。`AsRef<Path>` 约束让函数可以接受 `&str`、`String`、`PathBuf` 等多种路径类型，同时通过单态化保证零运行时开销。

**为什么这个回答出彩？**
1. ✅ 指出了根本区别（实现机制）
2. ✅ 分析了性能影响
3. ✅ 有代码对比
4. ✅ 联系了实际项目

---

### 问题2："什么是单态化？它有什么优缺点？"

**普通回答（❌ 不出彩）：**
"单态化就是编译器把泛型代码变成具体类型的代码。"

**出彩回答（✅ 推荐）：**

> **单态化（Monomorphization）是编译器处理泛型的核心机制：**
>
> **原理：**
> ```rust
> // 源代码
> fn add<T: std::ops::Add<Output = T>>(a: T, b: T) -> T {
>     a + b
> }
>
> fn main() {
>     add(1, 2);      // T = i32
>     add(1.0, 2.0);  // T = f64
> }
>
> // 编译后（概念上）
> fn add_i32(a: i32, b: i32) -> i32 { a + b }
> fn add_f64(a: f64, b: f64) -> f64 { a + b }
>
> fn main() {
>     add_i32(1, 2);
>     add_f64(1.0, 2.0);
> }
> ```
>
> **优点：**
>
> | 优点 | 说明 |
> |------|------|
> | 零运行时开销 | 没有类型检查、虚表查找 |
> | 可以内联 | 编译器可以优化整个调用链 |
> | 类型完全确定 | 运行时没有任何不确定性 |
>
> **缺点：**
>
> | 缺点 | 说明 |
> |------|------|
> | 编译时间增加 | 每种类型组合都要编译 |
> | 二进制膨胀 | 代码重复多份 |
> | 错误信息复杂 | 模板实例化错误难读 |
>
> **与 trait object 的取舍：**
> ```rust
> // 单态化：性能优先
> fn process<T: Display>(item: T) { ... }
>
> // Trait object：灵活性优先
> fn process(item: &dyn Display) { ... }
> ```
>
> **fd 的选择**：核心搜索循环使用泛型（性能），过滤器集合使用 trait object（灵活组合不同类型的过滤器）。

---

## 9. 【化骨绵掌】

### 卡片1：泛型是什么 🎯

**一句话：** 泛型是"类型的变量"，让函数和数据结构可以处理多种类型。

**举例：**
```rust
fn identity<T>(x: T) -> T { x }

identity(42);       // T = i32
identity("hello");  // T = &str
```

**应用：** fd 用泛型让同一搜索函数处理 `&str`、`String`、`PathBuf` 等路径类型。

---

### 卡片2：泛型语法 📐

**一句话：** `<T>` 声明类型参数，使用时编译器自动推断或用 `::<Type>` 显式指定。

**举例：**
```rust
// 声明
fn foo<T>(x: T) -> T { x }
struct Point<T> { x: T, y: T }

// 使用
foo(42);              // 自动推断
foo::<f64>(3.14);     // 显式指定（turbofish）
```

**应用：** `.collect::<Vec<_>>()` 是常见的显式类型指定场景。

---

### 卡片3：Trait Bound 基础 🔒

**一句话：** `T: Trait` 约束 T 必须实现指定的 trait，否则无法使用 trait 的方法。

**举例：**
```rust
// 没有约束：无法使用任何方法
fn print_bad<T>(x: T) {
    // println!("{}", x);  // 错误！
}

// 有约束：可以使用 Display
fn print_good<T: Display>(x: T) {
    println!("{}", x);  // OK
}
```

**应用：** fd 要求过滤器实现 `Send + Sync` 以支持多线程。

---

### 卡片4：where 子句 📝

**一句话：** 复杂约束使用 where 子句更清晰，支持约束关联类型。

**举例：**
```rust
fn complex<T, U>(t: T, u: U)
where
    T: Display + Clone,
    U: Debug + Default,
{
    // ...
}
```

**应用：** 函数签名复杂时，where 让代码更易读。

---

### 卡片5：单态化 ⚡

**一句话：** 编译器为每种使用的类型生成专门的代码，实现零运行时开销。

**举例：**
```rust
fn add<T: Add<Output=T>>(a: T, b: T) -> T { a + b }

add(1, 2);    // 生成 add_i32
add(1.0, 2.0); // 生成 add_f64
```

**应用：** fd 的泛型搜索函数通过单态化获得与手写代码相同的性能。

---

### 卡片6：泛型结构体 📦

**一句话：** 结构体可以有类型参数，实现方法时用 `impl<T> Struct<T>` 语法。

**举例：**
```rust
struct Wrapper<T> { value: T }

impl<T> Wrapper<T> {
    fn new(value: T) -> Self {
        Wrapper { value }
    }
}
```

**应用：** `Vec<T>`、`Option<T>`、`Result<T, E>` 都是泛型结构体/枚举。

---

### 卡片7：静态分发 vs 动态分发 🔀

**一句话：** 泛型是静态分发（编译时确定），trait object 是动态分发（运行时确定）。

**对比：**
```rust
// 静态：零开销，可内联
fn foo<T: Display>(x: T) { ... }

// 动态：有虚表开销，更灵活
fn foo(x: &dyn Display) { ... }
```

**应用：** fd 核心循环用泛型，过滤器集合用 trait object。

---

### 卡片8：常用泛型类型 🧰

**一句话：** `Option<T>`、`Result<T, E>`、`Vec<T>` 是最常用的泛型类型。

**速查：**
```rust
Option<T>      // 可选值：Some(T) | None
Result<T, E>   // 结果：Ok(T) | Err(E)
Vec<T>         // 动态数组
HashMap<K, V>  // 哈希表
```

**应用：** fd 用 `Option<usize>` 表示可选的最大深度。

---

### 卡片9：const 泛型 🔢

**一句话：** const 泛型允许使用常量值作为类型参数（Rust 1.51+）。

**举例：**
```rust
struct Buffer<const N: usize> {
    data: [u8; N],
}

let buf: Buffer<1024> = Buffer::new();
```

**应用：** 固定大小的数组、编译时确定的容量限制。

---

### 卡片10：泛型设计原则 🎨

**一句话：** 最小约束原则——只要求函数真正需要的 trait。

**原则：**
```rust
// ❌ 过度约束
fn foo<T: Debug + Clone + Default>(x: T) {
    println!("{:?}", x);  // 只用了 Debug
}

// ✅ 最小约束
fn foo<T: Debug>(x: T) {
    println!("{:?}", x);
}
```

**应用：** 让函数尽可能通用，不给调用者增加不必要的负担。

---

## 10. 【一句话总结】

**泛型是 Rust 的类型参数化机制，通过 Trait Bound 约束类型能力，编译时单态化实现零成本抽象；fd 源码大量使用泛型构建高性能、类型安全的文件搜索系统，是理解 Rust 代码复用的核心概念。**

---

## 📋 学习检查清单

- [ ] 能定义和使用泛型函数 `fn foo<T>(x: T)`
- [ ] 理解 Trait Bound 语法（`T: Display`、`where` 子句）
- [ ] 能定义泛型结构体并实现方法
- [ ] 理解单态化的原理和优缺点
- [ ] 区分静态分发（泛型）和动态分发（trait object）
- [ ] 熟悉常用泛型类型（`Option<T>`、`Result<T, E>`、`Vec<T>`）
- [ ] 理解 `AsRef<Path>` 等常用 trait bound 的用途
- [ ] 能使用 turbofish 语法 `::<Type>` 显式指定类型
- [ ] 理解最小约束原则
- [ ] 能读懂 fd 源码中的泛型代码

---

## 🚀 下一步学习

完成本知识点后，建议学习：

1. **迭代器 Iterator**（03）：泛型在迭代器中的深度应用
2. **闭包 Closure**（04）：Fn trait 家族与泛型的结合
3. **生命周期 Lifetime**（02_Rust核心机制）：生命周期作为泛型参数

这些知识将帮助你理解 fd 源码中更复杂的泛型模式。

---

## 📚 参考资源

- [The Rust Book - Generic Types](https://doc.rust-lang.org/book/ch10-01-syntax.html)
- [The Rust Book - Traits as Parameters](https://doc.rust-lang.org/book/ch10-02-traits.html#traits-as-parameters)
- [Rust by Example - Generics](https://doc.rust-lang.org/rust-by-example/generics.html)
- [fd GitHub 仓库](https://github.com/sharkdp/fd)
- [Rust Reference - Generics](https://doc.rust-lang.org/reference/items/generics.html)

---

*版本：v1.0 | 最后更新：2026-01-05*
