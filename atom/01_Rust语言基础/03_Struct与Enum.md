# Struct与Enum

> Rust fd 源码学习 - 原子化知识点 03

---

## 1. 【30字核心】

**Struct 是自定义复合数据类型，Enum 是表示多种可能值的类型；两者是 fd 源码中组织数据和表达状态的基础。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### Struct 与 Enum 的第一性原理

#### 1. 最基础的定义

**Struct = 命名字段的集合**

仅此而已！Struct 就是把多个相关的数据"打包"在一起，每个数据都有名字。

**Enum = 多种可能值中的一个**

Enum 表示"这个值可能是 A，可能是 B，可能是 C，但只能是其中之一"。

#### 2. 为什么需要 Struct 和 Enum？

**核心问题1：如何组织相关的数据？**

想象描述一个文件：
```rust
let name = "main.rs";
let size = 1024;
let is_hidden = false;
let created_at = "2024-01-01";
```

问题：这四个变量是分散的，容易搞混。如果有 100 个文件呢？

解决方案：
```rust
struct FileInfo {
    name: String,
    size: u64,
    is_hidden: bool,
    created_at: String,
}

let file = FileInfo {
    name: "main.rs".to_string(),
    size: 1024,
    is_hidden: false,
    created_at: "2024-01-01".to_string(),
};
```

**核心问题2：如何表示"多种可能"？**

文件类型可能是：普通文件、目录、符号链接。用什么表示？

错误方式（其他语言常见）：
```rust
let file_type: i32 = 1;  // 1=文件, 2=目录, 3=链接
// 问题：如果传入 4 会怎样？编译器不知道！
```

正确方式：
```rust
enum FileType {
    File,
    Directory,
    Symlink,
}

let ft = FileType::Directory;
// 只能是这三种之一，编译器保证！
```

#### 3. Struct 与 Enum 的三层价值

##### 价值1：组织（Organization）

把相关数据打包，代码更清晰：
```rust
// 差：参数太多，容易搞错顺序
fn search(pattern: &str, path: &str, depth: usize, hidden: bool, case: bool);

// 好：一个配置结构体，清晰明了
fn search(config: SearchConfig);
```

##### 价值2：安全（Safety）

Enum 让编译器帮你检查所有情况：
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}

match result {
    Ok(value) => use(value),
    Err(e) => handle(e),
}
// 忘记处理 Err？编译错误！
```

##### 价值3：表达力（Expressiveness）

Enum 可以携带不同类型的数据：
```rust
enum Message {
    Quit,                       // 无数据
    Move { x: i32, y: i32 },   // 命名字段
    Write(String),              // 单个数据
    Color(u8, u8, u8),         // 多个数据
}
```

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**
```
1. fd 需要存储搜索配置（模式、路径、选项...）
   ↓
2. 相关数据应该组织在一起 → 用 Struct
   ↓
3. fd 定义了 Config 结构体存储所有配置
   ↓
4. 文件类型有多种可能（文件/目录/链接）
   ↓
5. 需要表示"其中之一" → 用 Enum
   ↓
6. 搜索结果可能成功或失败 → 用 Result 枚举
   ↓
7. fd 的 cli.rs 用 Struct 定义参数，walk.rs 用 Enum 处理不同文件类型
```

#### 5. 一句话总结第一性原理

**Struct 解决"如何组织相关数据"，Enum 解决"如何表示多种可能"，两者结合让 Rust 代码既类型安全又表达力强。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：Struct 三种形式

**Struct 有三种定义方式：命名字段、元组结构体、单元结构体。**

#### 命名字段结构体（最常用）

```rust
// 定义
struct SearchConfig {
    pattern: String,
    path: String,
    max_depth: Option<usize>,
    show_hidden: bool,
}

// 创建实例
let config = SearchConfig {
    pattern: "*.rs".to_string(),
    path: ".".to_string(),
    max_depth: Some(5),
    show_hidden: false,
};

// 访问字段
println!("搜索模式: {}", config.pattern);
println!("最大深度: {:?}", config.max_depth);

// 可变字段
let mut config = config;
config.show_hidden = true;
```

**字段简写语法：**
```rust
let pattern = "*.rs".to_string();
let path = ".".to_string();

// 变量名和字段名相同时可以简写
let config = SearchConfig {
    pattern,  // 等同于 pattern: pattern
    path,     // 等同于 path: path
    max_depth: None,
    show_hidden: false,
};
```

**结构体更新语法：**
```rust
let config1 = SearchConfig {
    pattern: "*.rs".to_string(),
    path: ".".to_string(),
    max_depth: Some(5),
    show_hidden: false,
};

// 基于 config1 创建 config2，只修改部分字段
let config2 = SearchConfig {
    pattern: "*.md".to_string(),
    ..config1  // 其他字段从 config1 复制
};
```

#### 元组结构体

没有字段名，按位置访问：

```rust
// 定义
struct Point(i32, i32, i32);
struct Color(u8, u8, u8);

// 创建
let origin = Point(0, 0, 0);
let red = Color(255, 0, 0);

// 访问（用索引）
println!("x = {}", origin.0);
println!("y = {}", origin.1);
println!("z = {}", origin.2);

// 解构
let Point(x, y, z) = origin;
let Color(r, g, b) = red;
```

**何时使用元组结构体？**
- 字段含义明显，不需要名字（如坐标、颜色）
- 创建新类型包装（newtype pattern）

```rust
// Newtype：为现有类型创建新的语义
struct Meters(f64);
struct Seconds(f64);

fn calculate_speed(distance: Meters, time: Seconds) -> f64 {
    distance.0 / time.0
}

let d = Meters(100.0);
let t = Seconds(10.0);
// calculate_speed(t, d);  // 编译错误！类型不匹配
calculate_speed(d, t);     // OK
```

#### 单元结构体

没有任何字段：

```rust
struct AlwaysEqual;

let eq = AlwaysEqual;
```

**用途**：通常与 Trait 配合，表示一种"行为"而非"数据"。

**在 fd 源码中的应用：**
```rust
// fd 的搜索配置结构体（简化版）
struct Config {
    pattern: Regex,
    search_path: PathBuf,
    file_types: Option<Vec<FileType>>,
    max_depth: Option<usize>,
    min_depth: Option<usize>,
    show_hidden: bool,
    follow_links: bool,
    // ... 更多选项
}
```

---

### 核心概念2：Enum 基础与关联数据

**Enum 定义一组可能的值（变体），每个变体可以携带不同的数据。**

#### 基础枚举

```rust
// 简单枚举（类似其他语言）
enum Direction {
    North,
    South,
    East,
    West,
}

let dir = Direction::North;

// 使用 match
match dir {
    Direction::North => println!("向北"),
    Direction::South => println!("向南"),
    Direction::East => println!("向东"),
    Direction::West => println!("向西"),
}
```

#### 带关联数据的枚举（Rust 独有！）

```rust
// 每个变体可以携带不同类型和数量的数据
enum FileType {
    File,                           // 无数据
    Directory,                      // 无数据
    Symlink(String),               // 携带目标路径
}

enum Message {
    Quit,                           // 无数据
    Move { x: i32, y: i32 },       // 命名字段（类似结构体）
    Write(String),                  // 单个值
    ChangeColor(u8, u8, u8),       // 多个值（元组形式）
}

// 创建
let msg1 = Message::Quit;
let msg2 = Message::Move { x: 10, y: 20 };
let msg3 = Message::Write("Hello".to_string());
let msg4 = Message::ChangeColor(255, 0, 0);

// 模式匹配提取数据
match msg2 {
    Message::Quit => println!("退出"),
    Message::Move { x, y } => println!("移动到 ({}, {})", x, y),
    Message::Write(text) => println!("写入: {}", text),
    Message::ChangeColor(r, g, b) => println!("颜色: RGB({}, {}, {})", r, g, b),
}
```

#### 为什么这很强大？

```rust
// 其他语言需要类继承或联合类型
// Rust 用 Enum 一步到位

enum SearchResult {
    Found { path: String, line: usize },
    NotFound,
    Error(String),
}

fn search(pattern: &str) -> SearchResult {
    if pattern.is_empty() {
        SearchResult::Error("模式不能为空".to_string())
    } else if pattern == "test" {
        SearchResult::Found {
            path: "src/main.rs".to_string(),
            line: 42
        }
    } else {
        SearchResult::NotFound
    }
}

// 使用
match search("test") {
    SearchResult::Found { path, line } => {
        println!("找到: {}:{}", path, line);
    }
    SearchResult::NotFound => {
        println!("未找到");
    }
    SearchResult::Error(msg) => {
        eprintln!("错误: {}", msg);
    }
}
```

**在 fd 源码中的应用：**
```rust
// fd 处理不同类型的搜索目标
enum EntryType {
    File,
    Directory,
    Symlink,
    BlockDevice,
    CharDevice,
    Fifo,
    Socket,
}

// 根据类型决定处理方式
fn should_include(entry_type: &EntryType, config: &Config) -> bool {
    match entry_type {
        EntryType::File => config.include_files,
        EntryType::Directory => config.include_dirs,
        EntryType::Symlink => config.follow_links,
        _ => false,
    }
}
```

---

### 核心概念3：impl 方法定义

**使用 `impl` 块为 Struct 和 Enum 添加方法。**

#### 基本方法

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // 方法：第一个参数是 &self、&mut self 或 self
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }

    // 可变方法
    fn scale(&mut self, factor: u32) {
        self.width *= factor;
        self.height *= factor;
    }
}

// 使用
let rect = Rectangle { width: 10, height: 20 };
println!("面积: {}", rect.area());

let mut rect2 = Rectangle { width: 5, height: 10 };
rect2.scale(2);
```

#### 关联函数（类似静态方法）

```rust
impl Rectangle {
    // 关联函数：没有 self 参数
    // 通常用于构造函数
    fn new(width: u32, height: u32) -> Rectangle {
        Rectangle { width, height }
    }

    fn square(size: u32) -> Rectangle {
        Rectangle { width: size, height: size }
    }
}

// 使用 :: 调用
let rect = Rectangle::new(10, 20);
let square = Rectangle::square(10);
```

#### 为 Enum 实现方法

```rust
enum FileType {
    File,
    Directory,
    Symlink(String),
}

impl FileType {
    fn is_file(&self) -> bool {
        matches!(self, FileType::File)
    }

    fn is_directory(&self) -> bool {
        matches!(self, FileType::Directory)
    }

    fn icon(&self) -> &str {
        match self {
            FileType::File => "📄",
            FileType::Directory => "📁",
            FileType::Symlink(_) => "🔗",
        }
    }

    fn description(&self) -> String {
        match self {
            FileType::File => "普通文件".to_string(),
            FileType::Directory => "目录".to_string(),
            FileType::Symlink(target) => format!("符号链接 -> {}", target),
        }
    }
}

// 使用
let ft = FileType::Symlink("/usr/bin".to_string());
println!("{} {}", ft.icon(), ft.description());
// 输出: 🔗 符号链接 -> /usr/bin
```

**在 fd 源码中的应用：**
```rust
// fd 的 Config 实现（简化版）
impl Config {
    pub fn new(pattern: &str, path: &str) -> Result<Config, Error> {
        let regex = Regex::new(pattern)?;
        Ok(Config {
            pattern: regex,
            search_path: PathBuf::from(path),
            // ...
        })
    }

    pub fn should_ignore(&self, path: &Path) -> bool {
        // 判断是否应该忽略该路径
        if !self.show_hidden && is_hidden(path) {
            return true;
        }
        false
    }
}
```

---

### 扩展覆盖：#[derive] 派生宏

**`#[derive]` 自动为类型实现常用 Trait。**

```rust
// 常用派生宏
#[derive(Debug, Clone, PartialEq, Eq, Hash, Default)]
struct Config {
    name: String,
    value: i32,
}

#[derive(Debug, Clone, Copy, PartialEq)]
enum Status {
    Active,
    Inactive,
    Pending,
}
```

#### 常用派生宏说明

| 派生宏 | 作用 | 示例 |
|--------|------|------|
| `Debug` | 调试打印（`{:?}`） | `println!("{:?}", config)` |
| `Clone` | 深拷贝（`.clone()`） | `let c2 = config.clone()` |
| `Copy` | 按位复制（自动） | 只能用于简单类型 |
| `PartialEq` | 相等比较（`==`） | `if a == b` |
| `Eq` | 完全相等 | 配合 `PartialEq` |
| `Hash` | 哈希计算 | 用于 `HashMap` 的键 |
| `Default` | 默认值 | `Config::default()` |
| `PartialOrd` | 部分排序（`<`, `>`） | `if a < b` |
| `Ord` | 完全排序 | 配合 `PartialOrd` |

```rust
#[derive(Debug, Clone, Default)]
struct SearchConfig {
    pattern: String,
    max_depth: Option<usize>,
    show_hidden: bool,
}

let config = SearchConfig::default();
println!("{:?}", config);
// 输出: SearchConfig { pattern: "", max_depth: None, show_hidden: false }

let config2 = config.clone();
```

---

### 扩展覆盖：Option 和 Result

**标准库中最重要的两个枚举，贯穿整个 Rust 生态。**

#### Option<T> - 表示"可能有值"

```rust
// 定义（标准库已内置）
enum Option<T> {
    Some(T),
    None,
}

// 使用
fn find_file(name: &str) -> Option<String> {
    if name == "main.rs" {
        Some("/src/main.rs".to_string())
    } else {
        None
    }
}

// 处理 Option
let result = find_file("main.rs");

// 方法1：match
match result {
    Some(path) => println!("找到: {}", path),
    None => println!("未找到"),
}

// 方法2：if let
if let Some(path) = find_file("lib.rs") {
    println!("找到: {}", path);
}

// 方法3：unwrap（谨慎使用，None 时 panic）
let path = find_file("main.rs").unwrap();

// 方法4：unwrap_or（提供默认值）
let path = find_file("test.rs").unwrap_or("default.rs".to_string());

// 方法5：map（转换内部值）
let upper = find_file("main.rs").map(|p| p.to_uppercase());

// 方法6：and_then（链式 Option）
let first_char = find_file("main.rs")
    .and_then(|p| p.chars().next());

// 方法7：?（在返回 Option 的函数中使用）
fn get_extension(filename: &str) -> Option<&str> {
    let path = filename.strip_prefix("./")?;
    path.split('.').last()
}
```

#### Result<T, E> - 表示"可能失败"

```rust
// 定义（标准库已内置）
enum Result<T, E> {
    Ok(T),
    Err(E),
}

// 使用
use std::fs::File;
use std::io::{self, Read};

fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // ? 自动处理错误
    let mut content = String::new();
    file.read_to_string(&mut content)?;
    Ok(content)
}

// 处理 Result
match read_file("config.toml") {
    Ok(content) => println!("内容: {}", content),
    Err(e) => eprintln!("错误: {}", e),
}

// 其他方法类似 Option
let content = read_file("config.toml")
    .unwrap_or_else(|_| "默认内容".to_string());
```

**在 fd 源码中的应用：**
```rust
// fd 大量使用 Result 处理 IO 操作
fn walk_directory(path: &Path) -> Result<Vec<PathBuf>, io::Error> {
    let mut results = Vec::new();

    for entry in fs::read_dir(path)? {
        let entry = entry?;
        results.push(entry.path());
    }

    Ok(results)
}

// Option 用于可选配置
struct Config {
    max_depth: Option<usize>,      // 可能不设置深度限制
    file_extension: Option<String>, // 可能不过滤扩展名
}
```

---

### 扩展覆盖：模式匹配与解构

**Struct 和 Enum 都支持强大的解构语法。**

#### Struct 解构

```rust
struct Point {
    x: i32,
    y: i32,
}

let p = Point { x: 10, y: 20 };

// let 解构
let Point { x, y } = p;
println!("x = {}, y = {}", x, y);

// 重命名
let Point { x: a, y: b } = p;
println!("a = {}, b = {}", a, b);

// 部分解构
let Point { x, .. } = p;  // 只关心 x

// 在 match 中解构
fn describe_point(p: Point) {
    match p {
        Point { x: 0, y: 0 } => println!("原点"),
        Point { x: 0, y } => println!("y 轴上，y = {}", y),
        Point { x, y: 0 } => println!("x 轴上，x = {}", x),
        Point { x, y } => println!("点 ({}, {})", x, y),
    }
}
```

#### Enum 解构

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    Color(u8, u8, u8),
}

fn process(msg: Message) {
    match msg {
        Message::Quit => {
            println!("退出");
        }
        Message::Move { x, y } => {
            println!("移动到 ({}, {})", x, y);
        }
        Message::Write(text) => {
            println!("写入: {}", text);
        }
        Message::Color(r, g, b) => {
            println!("颜色: RGB({}, {}, {})", r, g, b);
        }
    }
}

// if let 解构单个变体
let msg = Message::Write("Hello".to_string());
if let Message::Write(text) = msg {
    println!("消息内容: {}", text);
}

// while let 循环解构
let mut messages = vec![
    Message::Write("1".to_string()),
    Message::Write("2".to_string()),
];
while let Some(Message::Write(text)) = messages.pop() {
    println!("处理: {}", text);
}
```

#### 嵌套解构

```rust
struct Config {
    output: OutputConfig,
}

struct OutputConfig {
    format: OutputFormat,
    color: bool,
}

enum OutputFormat {
    Plain,
    Json,
    Custom(String),
}

let config = Config {
    output: OutputConfig {
        format: OutputFormat::Custom("xml".to_string()),
        color: true,
    },
};

// 嵌套解构
match config {
    Config {
        output: OutputConfig {
            format: OutputFormat::Custom(fmt),
            color: true
        }
    } => {
        println!("自定义格式: {}，带颜色", fmt);
    }
    _ => println!("其他配置"),
}
```

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 fd 源码阅读：

### 4.1 定义命名字段 Struct

```rust
struct Config {
    pattern: String,
    path: String,
    hidden: bool,
}

let config = Config {
    pattern: "*.rs".to_string(),
    path: ".".to_string(),
    hidden: false,
};

println!("{}", config.pattern);
```

### 4.2 定义带数据的 Enum

```rust
enum FileType {
    File,
    Directory,
    Symlink(String),
}

let ft = FileType::Symlink("/usr".to_string());
```

### 4.3 impl 添加方法

```rust
impl Config {
    fn new(pattern: &str) -> Config {
        Config {
            pattern: pattern.to_string(),
            path: ".".to_string(),
            hidden: false,
        }
    }

    fn is_valid(&self) -> bool {
        !self.pattern.is_empty()
    }
}

let config = Config::new("*.rs");
println!("有效: {}", config.is_valid());
```

### 4.4 match 解构 Enum

```rust
match ft {
    FileType::File => println!("文件"),
    FileType::Directory => println!("目录"),
    FileType::Symlink(target) => println!("链接 -> {}", target),
}
```

### 4.5 常用 derive

```rust
#[derive(Debug, Clone, PartialEq)]
struct Config { /* ... */ }

#[derive(Debug, Clone, Copy)]
enum Status { Active, Inactive }
```

**这些知识足以：**
- 阅读 fd 源码中 90% 的类型定义
- 理解配置结构体和状态枚举
- 跟踪方法调用链
- 为后续学习 Trait 打基础

---

## 5. 【1个类比】

### 类比1：Struct = TypeScript interface/type

**Rust Struct 类似 TypeScript 的 interface 或 type。**

```typescript
// TypeScript
interface SearchConfig {
  pattern: string;
  path: string;
  maxDepth?: number;  // 可选
  showHidden: boolean;
}

const config: SearchConfig = {
  pattern: "*.rs",
  path: ".",
  showHidden: false,
};
```

```rust
// Rust
struct SearchConfig {
    pattern: String,
    path: String,
    max_depth: Option<usize>,  // 用 Option 表示可选
    show_hidden: bool,
}

let config = SearchConfig {
    pattern: "*.rs".to_string(),
    path: ".".to_string(),
    max_depth: None,
    show_hidden: false,
};
```

**关键区别：**
- TypeScript 可选用 `?`，Rust 用 `Option<T>`
- Rust 字段默认不可变
- Rust 需要显式 `.to_string()` 转换

---

### 类比2：Enum = TypeScript 联合类型 + 标签联合

**Rust Enum 类似 TypeScript 的判别联合类型（Discriminated Union）。**

```typescript
// TypeScript
type Message =
  | { type: 'quit' }
  | { type: 'move'; x: number; y: number }
  | { type: 'write'; text: string };

function process(msg: Message) {
  switch (msg.type) {
    case 'quit':
      console.log('退出');
      break;
    case 'move':
      console.log(`移动到 (${msg.x}, ${msg.y})`);
      break;
    case 'write':
      console.log(`写入: ${msg.text}`);
      break;
  }
}
```

```rust
// Rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
}

fn process(msg: Message) {
    match msg {
        Message::Quit => println!("退出"),
        Message::Move { x, y } => println!("移动到 ({}, {})", x, y),
        Message::Write(text) => println!("写入: {}", text),
    }
}
```

**Rust 优势：**
- 不需要手动加 `type` 字段
- 编译器强制穷尽所有情况
- 内存布局更紧凑

---

### 类比3：impl = class 方法

**Rust impl 类似 TypeScript/JavaScript 类的方法。**

```typescript
// TypeScript
class Rectangle {
  constructor(public width: number, public height: number) {}

  area(): number {
    return this.width * this.height;
  }

  static square(size: number): Rectangle {
    return new Rectangle(size, size);
  }
}

const rect = new Rectangle(10, 20);
console.log(rect.area());
const sq = Rectangle.square(10);
```

```rust
// Rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }

    fn square(size: u32) -> Rectangle {
        Rectangle { width: size, height: size }
    }
}

let rect = Rectangle { width: 10, height: 20 };
println!("{}", rect.area());
let sq = Rectangle::square(10);
```

**关键区别：**
- Rust 没有构造函数语法，用关联函数（如 `new`）
- Rust 方法第一个参数是 `&self`（借用）或 `self`（移动）
- Rust 关联函数用 `::` 调用，方法用 `.` 调用

---

### 类比4：Option = T | undefined

**Rust Option 类似 TypeScript 的可选值。**

```typescript
// TypeScript
function find(id: number): User | undefined {
  return users.find(u => u.id === id);
}

const user = find(1);
if (user) {
  console.log(user.name);  // TypeScript 自动收窄类型
}

// 可选链
const name = find(1)?.name ?? 'Unknown';
```

```rust
// Rust
fn find(id: i32) -> Option<User> {
    users.iter().find(|u| u.id == id).cloned()
}

let user = find(1);
if let Some(u) = user {
    println!("{}", u.name);
}

// 类似可选链
let name = find(1).map(|u| u.name).unwrap_or("Unknown".to_string());
```

**关键区别：**
- Rust `Option` 是显式类型，不是隐式 undefined
- Rust 必须显式处理 `None` 的情况
- TypeScript 有 `?.` 语法，Rust 用 `map`/`and_then`

---

### 类比5：derive = 装饰器

**Rust derive 类似 TypeScript/Python 的装饰器。**

```typescript
// TypeScript（伪代码，实际需要库支持）
@Serializable()
@Comparable()
class Config {
  pattern: string;
  depth: number;
}
```

```rust
// Rust
#[derive(Debug, Clone, PartialEq, Serialize)]
struct Config {
    pattern: String,
    depth: usize,
}
```

**关键区别：**
- Rust derive 在编译期生成代码
- TypeScript 装饰器在运行时执行
- Rust derive 是标准语法，不需要额外库

---

### 类比总结表

| Rust | 前端（JS/TS） | 说明 |
|------|---------------|------|
| `struct Name { }` | `interface Name { }` | 命名字段结构 |
| `struct Name(T)` | 无直接对应 | 元组结构体 |
| `enum Name { A, B }` | `type Name = 'A' \| 'B'` | 简单枚举 |
| `enum { A(T) }` | 判别联合类型 | 带数据枚举 |
| `impl Name { }` | `class Name { }` | 方法定义 |
| `fn new() -> Self` | `constructor()` | 构造函数 |
| `&self` 方法 | 实例方法 | 借用 self |
| 关联函数 | 静态方法 | 无 self |
| `Option<T>` | `T \| undefined` | 可选值 |
| `Result<T, E>` | `Promise<T>` 或 try-catch | 错误处理 |
| `#[derive(...)]` | 装饰器 | 自动实现 |

---

## 6. 【反直觉点】

### 误区1："Enum 就是常量枚举，像 C/Java 那样" ❌

**为什么错？**
- Rust Enum 可以**携带不同类型的数据**
- 每个变体可以有完全不同的结构
- 是代数数据类型（ADT），不是简单的整数枚举

**为什么人们容易这样错？**
- 其他语言的 enum 确实只是命名常量
- Rust 复用了 "enum" 这个名字
- 第一印象被其他语言影响

**正确理解：**
```rust
// C/Java 风格的枚举（Rust 也支持）
enum Color {
    Red,
    Green,
    Blue,
}

// Rust 独有：带数据的枚举
enum WebEvent {
    PageLoad,                        // 无数据
    KeyPress(char),                  // 单个数据
    Click { x: i64, y: i64 },       // 命名字段
    Paste(String),                   // 字符串数据
}

// 一个变量可以是任何变体
let event1 = WebEvent::PageLoad;
let event2 = WebEvent::Click { x: 100, y: 200 };

// 必须用 match 处理所有可能
match event2 {
    WebEvent::PageLoad => println!("页面加载"),
    WebEvent::KeyPress(c) => println!("按键: {}", c),
    WebEvent::Click { x, y } => println!("点击: ({}, {})", x, y),
    WebEvent::Paste(text) => println!("粘贴: {}", text),
}

// 这才是 Rust Enum 的真正威力！
// 它可以替代其他语言的类继承
```

---

### 误区2："Struct 和 class 一样，可以继承" ❌

**为什么错？**
- Rust **没有继承**
- Struct 只有数据，行为通过 impl 和 Trait 添加
- 代码复用用**组合**和 **Trait**，而非继承

**为什么人们容易这样错？**
- OOP 语言（Java、C++、Python）都有类继承
- 习惯了"子类继承父类"的思维
- Struct + impl 看起来很像 class

**正确理解：**
```rust
// 错误思维：想用继承
// class Animal { fn speak() }
// class Dog extends Animal { fn speak() { "Woof" } }

// Rust 方式1：组合
struct Dog {
    name: String,
    breed: String,
}

struct Person {
    name: String,
    dog: Option<Dog>,  // 组合：Person 包含 Dog
}

// Rust 方式2：Trait（行为抽象）
trait Animal {
    fn speak(&self) -> &str;
}

impl Animal for Dog {
    fn speak(&self) -> &str {
        "Woof!"
    }
}

struct Cat {
    name: String,
}

impl Animal for Cat {
    fn speak(&self) -> &str {
        "Meow!"
    }
}

// 使用 trait 对象实现多态
fn make_speak(animal: &dyn Animal) {
    println!("{}", animal.speak());
}

// 为什么 Rust 选择这种设计？
// 1. 避免菱形继承问题
// 2. 更灵活的组合
// 3. 更清晰的代码组织
```

---

### 误区3："Option 和 null/undefined 差不多，随便用" ❌

**为什么错？**
- `Option` 是**类型**，不是特殊值
- 必须**显式处理** `None` 的情况
- 编译器**强制**你处理空值，不会有空指针异常

**为什么人们容易这样错？**
- 其他语言的 null 是隐式的
- 习惯了 `if (x != null)` 的检查
- 没意识到"忘记检查 null"的危害

**正确理解：**
```rust
// JavaScript 的问题
// const user = getUser(id);
// console.log(user.name);  // 如果 user 是 null？运行时崩溃！

// Rust 的解决方案
fn get_user(id: i32) -> Option<User> {
    // ...
}

let user = get_user(1);

// 编译错误！不能直接访问
// println!("{}", user.name);  // Option<User> 没有 name 字段

// 必须处理 None 的情况
match user {
    Some(u) => println!("{}", u.name),
    None => println!("用户不存在"),
}

// 或者使用方法
let name = user.map(|u| u.name).unwrap_or("Unknown".to_string());

// 如果你确定不是 None（通常不推荐）
let name = user.unwrap().name;  // None 时 panic！

// 在 fd 源码中
// Option<usize> 表示可选的深度限制
// 必须处理"有限制"和"无限制"两种情况
struct Config {
    max_depth: Option<usize>,
}

fn should_descend(depth: usize, max: Option<usize>) -> bool {
    match max {
        Some(m) => depth < m,
        None => true,  // 无限制
    }
}
```

**Rust 的"百万美元错误"解决方案：**
- Tony Hoare 称 null 引用是他的"十亿美元错误"
- Rust 用 `Option<T>` 在**类型系统层面**解决这个问题
- 编译期捕获所有空值错误，运行时零成本

---

## 7. 【实战代码】

```rust
//! 模拟 fd 的核心数据结构
//! 展示 Struct 和 Enum 在实际场景中的应用

use std::path::PathBuf;

fn main() {
    // ===== 1. 基本 Struct 定义 =====
    println!("===== 1. 基本 Struct 定义 =====\n");

    #[derive(Debug, Clone)]
    struct SearchConfig {
        pattern: String,
        path: PathBuf,
        max_depth: Option<usize>,
        show_hidden: bool,
        case_sensitive: bool,
    }

    let config = SearchConfig {
        pattern: "*.rs".to_string(),
        path: PathBuf::from("."),
        max_depth: Some(5),
        show_hidden: false,
        case_sensitive: true,
    };

    println!("搜索配置: {:?}", config);
    println!("模式: {}", config.pattern);
    println!("最大深度: {:?}", config.max_depth);

    // ===== 2. Struct 更新语法 =====
    println!("\n===== 2. Struct 更新语法 =====\n");

    // 基于现有配置创建新配置
    let config2 = SearchConfig {
        pattern: "*.md".to_string(),
        show_hidden: true,
        ..config.clone()
    };

    println!("新配置模式: {}", config2.pattern);
    println!("显示隐藏: {}", config2.show_hidden);
    println!("路径不变: {:?}", config2.path);

    // ===== 3. 元组结构体 =====
    println!("\n===== 3. 元组结构体 =====\n");

    #[derive(Debug)]
    struct FileSize(u64);

    #[derive(Debug)]
    struct Depth(usize);

    impl FileSize {
        fn human_readable(&self) -> String {
            let size = self.0;
            if size < 1024 {
                format!("{} B", size)
            } else if size < 1024 * 1024 {
                format!("{:.1} KB", size as f64 / 1024.0)
            } else {
                format!("{:.1} MB", size as f64 / 1024.0 / 1024.0)
            }
        }
    }

    let size = FileSize(1536);
    println!("文件大小: {} = {}", size.0, size.human_readable());

    let depth = Depth(3);
    println!("搜索深度: {}", depth.0);

    // ===== 4. 基本 Enum =====
    println!("\n===== 4. 基本 Enum =====\n");

    #[derive(Debug, Clone, Copy, PartialEq)]
    enum FileType {
        File,
        Directory,
        Symlink,
        Unknown,
    }

    impl FileType {
        fn icon(&self) -> &str {
            match self {
                FileType::File => "📄",
                FileType::Directory => "📁",
                FileType::Symlink => "🔗",
                FileType::Unknown => "❓",
            }
        }

        fn description(&self) -> &str {
            match self {
                FileType::File => "普通文件",
                FileType::Directory => "目录",
                FileType::Symlink => "符号链接",
                FileType::Unknown => "未知类型",
            }
        }
    }

    let types = [FileType::File, FileType::Directory, FileType::Symlink];
    for ft in types {
        println!("{} {:?} - {}", ft.icon(), ft, ft.description());
    }

    // ===== 5. 带数据的 Enum =====
    println!("\n===== 5. 带数据的 Enum =====\n");

    #[derive(Debug)]
    enum SearchResult {
        Found { path: PathBuf, file_type: FileType },
        NotFound,
        Error(String),
        PermissionDenied(PathBuf),
    }

    impl SearchResult {
        fn is_success(&self) -> bool {
            matches!(self, SearchResult::Found { .. })
        }

        fn report(&self) {
            match self {
                SearchResult::Found { path, file_type } => {
                    println!("✅ 找到: {} {}", file_type.icon(), path.display());
                }
                SearchResult::NotFound => {
                    println!("❌ 未找到匹配项");
                }
                SearchResult::Error(msg) => {
                    println!("⚠️ 错误: {}", msg);
                }
                SearchResult::PermissionDenied(path) => {
                    println!("🚫 权限不足: {}", path.display());
                }
            }
        }
    }

    let results = vec![
        SearchResult::Found {
            path: PathBuf::from("src/main.rs"),
            file_type: FileType::File
        },
        SearchResult::Found {
            path: PathBuf::from("src"),
            file_type: FileType::Directory
        },
        SearchResult::NotFound,
        SearchResult::Error("正则表达式无效".to_string()),
        SearchResult::PermissionDenied(PathBuf::from("/root/secret")),
    ];

    for result in &results {
        result.report();
    }

    // ===== 6. impl 方法块 =====
    println!("\n===== 6. impl 方法块 =====\n");

    #[derive(Debug)]
    struct FileEntry {
        name: String,
        path: PathBuf,
        size: u64,
        file_type: FileType,
        hidden: bool,
    }

    impl FileEntry {
        // 关联函数（构造器）
        fn new(name: &str, path: PathBuf, size: u64, file_type: FileType) -> Self {
            let hidden = name.starts_with('.');
            FileEntry {
                name: name.to_string(),
                path,
                size,
                file_type,
                hidden,
            }
        }

        // 方法
        fn is_large(&self) -> bool {
            self.size > 1024 * 1024  // > 1MB
        }

        fn matches_pattern(&self, pattern: &str) -> bool {
            self.name.contains(pattern)
        }

        fn display(&self) -> String {
            format!(
                "{} {} ({}) - {}",
                self.file_type.icon(),
                self.name,
                FileSize(self.size).human_readable(),
                if self.hidden { "隐藏" } else { "可见" }
            )
        }
    }

    let entries = vec![
        FileEntry::new("main.rs", PathBuf::from("src/main.rs"), 2048, FileType::File),
        FileEntry::new(".gitignore", PathBuf::from(".gitignore"), 256, FileType::File),
        FileEntry::new("src", PathBuf::from("src"), 4096, FileType::Directory),
    ];

    for entry in &entries {
        println!("{}", entry.display());
    }

    // ===== 7. Option 和 Result 使用 =====
    println!("\n===== 7. Option 和 Result 使用 =====\n");

    fn find_entry<'a>(entries: &'a [FileEntry], name: &str) -> Option<&'a FileEntry> {
        entries.iter().find(|e| e.name == name)
    }

    fn validate_pattern(pattern: &str) -> Result<String, String> {
        if pattern.is_empty() {
            Err("模式不能为空".to_string())
        } else if pattern.contains("**") {
            Err("不支持 ** 语法".to_string())
        } else {
            Ok(pattern.to_string())
        }
    }

    // Option 使用
    println!("查找 'main.rs':");
    match find_entry(&entries, "main.rs") {
        Some(entry) => println!("  找到: {}", entry.display()),
        None => println!("  未找到"),
    }

    println!("查找 'lib.rs':");
    if let Some(entry) = find_entry(&entries, "lib.rs") {
        println!("  找到: {}", entry.display());
    } else {
        println!("  未找到");
    }

    // Result 使用
    println!("\n验证模式:");
    for pattern in ["*.rs", "", "**/*.rs"] {
        match validate_pattern(pattern) {
            Ok(p) => println!("  '{}' ✅ 有效", p),
            Err(e) => println!("  '{}' ❌ {}", pattern, e),
        }
    }

    // ===== 8. 模式匹配与解构 =====
    println!("\n===== 8. 模式匹配与解构 =====\n");

    // Struct 解构
    let entry = &entries[0];
    let FileEntry { name, size, file_type, .. } = entry;
    println!("解构: {} ({} bytes) - {:?}", name, size, file_type);

    // Enum 解构
    fn classify_result(result: &SearchResult) -> &'static str {
        match result {
            SearchResult::Found { file_type: FileType::Directory, .. } => "目录结果",
            SearchResult::Found { file_type: FileType::File, .. } => "文件结果",
            SearchResult::Found { .. } => "其他结果",
            SearchResult::NotFound => "无结果",
            SearchResult::Error(_) | SearchResult::PermissionDenied(_) => "错误",
        }
    }

    for result in &results {
        println!("分类: {:?} -> {}", result, classify_result(result));
    }

    // ===== 9. fd 风格的完整示例 =====
    println!("\n===== 9. fd 风格完整示例 =====\n");

    #[derive(Debug)]
    struct FdConfig {
        pattern: String,
        search_path: PathBuf,
        file_types: Option<Vec<FileType>>,
        max_depth: Option<usize>,
        min_depth: Option<usize>,
        show_hidden: bool,
        case_sensitive: bool,
    }

    impl FdConfig {
        fn new(pattern: &str) -> Self {
            FdConfig {
                pattern: pattern.to_string(),
                search_path: PathBuf::from("."),
                file_types: None,
                max_depth: None,
                min_depth: None,
                show_hidden: false,
                case_sensitive: true,
            }
        }

        fn with_path(mut self, path: &str) -> Self {
            self.search_path = PathBuf::from(path);
            self
        }

        fn with_max_depth(mut self, depth: usize) -> Self {
            self.max_depth = Some(depth);
            self
        }

        fn include_hidden(mut self) -> Self {
            self.show_hidden = true;
            self
        }

        fn should_include(&self, entry: &FileEntry, depth: usize) -> bool {
            // 检查隐藏文件
            if !self.show_hidden && entry.hidden {
                return false;
            }

            // 检查深度
            if let Some(max) = self.max_depth {
                if depth > max {
                    return false;
                }
            }
            if let Some(min) = self.min_depth {
                if depth < min {
                    return false;
                }
            }

            // 检查文件类型
            if let Some(ref types) = self.file_types {
                if !types.contains(&entry.file_type) {
                    return false;
                }
            }

            // 检查模式匹配
            entry.matches_pattern(&self.pattern)
        }
    }

    // 使用 Builder 模式创建配置
    let fd_config = FdConfig::new("main")
        .with_path("src")
        .with_max_depth(3)
        .include_hidden();

    println!("fd 配置:");
    println!("  模式: {}", fd_config.pattern);
    println!("  路径: {:?}", fd_config.search_path);
    println!("  最大深度: {:?}", fd_config.max_depth);
    println!("  显示隐藏: {}", fd_config.show_hidden);

    // 模拟搜索
    println!("\n搜索结果:");
    for entry in &entries {
        let include = fd_config.should_include(entry, 1);
        println!(
            "  {} {} -> {}",
            entry.file_type.icon(),
            entry.name,
            if include { "✅ 包含" } else { "❌ 排除" }
        );
    }

    println!("\n✅ 所有示例运行完成！");
}
```

**运行输出示例：**
```
===== 1. 基本 Struct 定义 =====

搜索配置: SearchConfig { pattern: "*.rs", path: ".", max_depth: Some(5), show_hidden: false, case_sensitive: true }
模式: *.rs
最大深度: Some(5)

===== 2. Struct 更新语法 =====

新配置模式: *.md
显示隐藏: true
路径不变: "."

===== 3. 元组结构体 =====

文件大小: 1536 = 1.5 KB
搜索深度: 3

===== 4. 基本 Enum =====

📄 File - 普通文件
📁 Directory - 目录
🔗 Symlink - 符号链接

===== 5. 带数据的 Enum =====

✅ 找到: 📄 src/main.rs
✅ 找到: 📁 src
❌ 未找到匹配项
⚠️ 错误: 正则表达式无效
🚫 权限不足: /root/secret

===== 6. impl 方法块 =====

📄 main.rs (2.0 KB) - 可见
📄 .gitignore (256 B) - 隐藏
📁 src (4.0 KB) - 可见

===== 7. Option 和 Result 使用 =====

查找 'main.rs':
  找到: 📄 main.rs (2.0 KB) - 可见
查找 'lib.rs':
  未找到

验证模式:
  '*.rs' ✅ 有效
  '' ❌ 模式不能为空
  '**/*.rs' ❌ 不支持 ** 语法

===== 8. 模式匹配与解构 =====

解构: main.rs (2048 bytes) - File
分类: Found { path: "src/main.rs", file_type: File } -> 文件结果
分类: Found { path: "src", file_type: Directory } -> 目录结果
分类: NotFound -> 无结果
分类: Error("正则表达式无效") -> 错误
分类: PermissionDenied("/root/secret") -> 错误

===== 9. fd 风格完整示例 =====

fd 配置:
  模式: main
  路径: "src"
  最大深度: Some(3)
  显示隐藏: true

搜索结果:
  📄 main.rs -> ✅ 包含
  📄 .gitignore -> ❌ 排除
  📁 src -> ❌ 排除

✅ 所有示例运行完成！
```

---

## 8. 【面试必问】

### 问题1："Rust 的 Enum 和 C/Java 的 enum 有什么不同？"

**普通回答（❌ 不出彩）：**
"Rust Enum 可以携带数据。"

**出彩回答（✅ 推荐）：**

> **Rust Enum 是代数数据类型（ADT），有三个核心区别：**
>
> 1. **携带数据**：每个变体可以携带不同类型和数量的数据，而 C/Java enum 只是命名的整数常量。
>    ```rust
>    enum Message {
>        Quit,                    // 无数据
>        Move { x: i32, y: i32 }, // 命名字段
>        Write(String),           // 字符串数据
>    }
>    ```
>
> 2. **类型安全的模式匹配**：配合 match 使用，编译器强制处理所有变体。C/Java 的 switch 可能漏掉情况。
>    ```rust
>    // 漏掉任何变体都是编译错误
>    match msg {
>        Message::Quit => {},
>        Message::Move { x, y } => {},
>        Message::Write(s) => {},
>    }
>    ```
>
> 3. **替代空值和异常**：标准库的 `Option<T>` 和 `Result<T, E>` 都是 Enum。Rust 没有 null 和异常，用 Enum 在类型系统层面表达"可能为空"和"可能失败"。
>
> **在 fd 源码中的应用**：文件类型用 Enum（File/Directory/Symlink），搜索结果用 Result。每种情况都必须处理，不会有遗漏。

**为什么这个回答出彩？**
1. ✅ 用"代数数据类型"展示理论深度
2. ✅ 三个区别结构清晰
3. ✅ 代码示例具体
4. ✅ 联系 Option/Result 展示实际应用
5. ✅ 提到 fd 源码的具体应用

---

### 问题2："如何在 Rust 中实现面向对象的多态？"

**普通回答（❌ 不出彩）：**
"用 Trait。"

**出彩回答（✅ 推荐）：**

> **Rust 没有传统的类继承，用 Trait + Enum 实现多态：**
>
> **方式1：Trait 对象（动态分派）**
> ```rust
> trait Drawable {
>     fn draw(&self);
> }
>
> struct Circle { radius: f64 }
> struct Square { side: f64 }
>
> impl Drawable for Circle {
>     fn draw(&self) { println!("画圆"); }
> }
> impl Drawable for Square {
>     fn draw(&self) { println!("画方"); }
> }
>
> // 运行时多态
> fn draw_all(shapes: Vec<Box<dyn Drawable>>) {
>     for shape in shapes {
>         shape.draw();
>     }
> }
> ```
>
> **方式2：Enum（编译时确定）**
> ```rust
> enum Shape {
>     Circle { radius: f64 },
>     Square { side: f64 },
> }
>
> impl Shape {
>     fn draw(&self) {
>         match self {
>             Shape::Circle { radius } => println!("画半径 {} 的圆", radius),
>             Shape::Square { side } => println!("画边长 {} 的方", side),
>         }
>     }
> }
> ```
>
> **何时用哪个？**
> - **Enum**：变体数量固定、已知时（如 fd 的 FileType）
> - **Trait 对象**：需要扩展、变体数量不定时（如插件系统）
>
> **fd 源码的选择**：文件类型用 Enum（有限的几种），输出格式用 Trait（可能扩展）。

---

## 9. 【化骨绵掌】

### 卡片1：Struct 是什么

**一句话：** Struct 是自定义的复合数据类型，把相关数据组织在一起。

**举例：**
```rust
struct Person {
    name: String,
    age: u32,
}
let p = Person { name: "Alice".to_string(), age: 30 };
```

**应用：** fd 的 Config 结构体存储所有搜索配置（模式、路径、选项等）。

---

### 卡片2：命名字段结构体

**一句话：** 最常用的 Struct 形式，每个字段都有名字和类型。

**举例：**
```rust
struct FileInfo {
    name: String,
    size: u64,
    hidden: bool,
}
let f = FileInfo { name: "a.rs".to_string(), size: 1024, hidden: false };
println!("{}", f.name);  // 用 .字段名 访问
```

**应用：** fd 的参数定义、搜索结果都用命名字段结构体。

---

### 卡片3：元组结构体与 Newtype

**一句话：** 没有字段名的结构体，用位置访问；常用于类型包装。

**举例：**
```rust
struct Meters(f64);
struct Seconds(f64);

let d = Meters(100.0);
println!("{}", d.0);  // 用 .索引 访问

// 类型安全：不能混用
fn speed(d: Meters, t: Seconds) -> f64 { d.0 / t.0 }
```

**应用：** fd 可能用 `Depth(usize)` 来区分深度和普通数字。

---

### 卡片4：Enum 是什么

**一句话：** Enum 定义一个类型可能的多种取值（变体），只能是其中之一。

**举例：**
```rust
enum Status {
    Active,
    Inactive,
    Pending,
}
let s = Status::Active;
```

**应用：** fd 用 Enum 表示文件类型（File/Directory/Symlink）。

---

### 卡片5：Enum 关联数据

**一句话：** Rust Enum 的每个变体可以携带不同类型的数据。

**举例：**
```rust
enum Message {
    Text(String),
    Image { width: u32, height: u32 },
    Quit,
}
let m = Message::Text("Hello".to_string());
```

**应用：** fd 的 SearchResult 可能有 Found(path)、NotFound、Error(msg) 等变体。

---

### 卡片6：impl 方法块

**一句话：** 用 impl 为 Struct/Enum 添加方法和关联函数。

**举例：**
```rust
impl Rectangle {
    fn new(w: u32, h: u32) -> Self { Rectangle { width: w, height: h } }
    fn area(&self) -> u32 { self.width * self.height }
}
```

**应用：** fd 的 Config 有 `new()`、`should_include()` 等方法。

---

### 卡片7：Self 和 self

**一句话：** `Self` 是类型别名，`self` 是实例引用；`&self` 借用，`&mut self` 可变借用。

**举例：**
```rust
impl Config {
    fn new() -> Self { /* Self = Config */ }
    fn validate(&self) -> bool { /* &self = &Config */ }
    fn update(&mut self) { /* &mut self = &mut Config */ }
}
```

**应用：** fd 方法大多用 `&self`（只读），修改配置用 `&mut self`。

---

### 卡片8：#[derive] 派生宏

**一句话：** 自动为类型实现常用 Trait，如 Debug、Clone、PartialEq。

**举例：**
```rust
#[derive(Debug, Clone, PartialEq)]
struct Config { /* ... */ }

println!("{:?}", config);       // Debug
let c2 = config.clone();        // Clone
if config == c2 { /* ... */ }   // PartialEq
```

**应用：** fd 的数据结构基本都有 `#[derive(Debug, Clone)]`。

---

### 卡片9：Option 枚举

**一句话：** 标准库枚举，表示"可能有值"（Some）或"无值"（None），替代 null。

**举例：**
```rust
fn find(name: &str) -> Option<String> {
    if found { Some(path) } else { None }
}

match find("a.rs") {
    Some(p) => println!("{}", p),
    None => println!("未找到"),
}
```

**应用：** fd 的 `max_depth: Option<usize>` 表示深度限制是可选的。

---

### 卡片10：Struct/Enum 在 fd 中的应用

**一句话：** fd 用 Struct 组织配置数据，用 Enum 表示状态和结果。

**举例：**
```rust
// 配置用 Struct
struct Config {
    pattern: Regex,
    path: PathBuf,
    max_depth: Option<usize>,
}

// 文件类型用 Enum
enum FileType { File, Directory, Symlink }

// 搜索结果用 Enum
enum SearchResult {
    Found(PathBuf),
    Error(String),
}
```

**应用：** 理解 Struct 和 Enum，就能看懂 fd 90% 的类型定义。

---

## 10. 【一句话总结】

**Struct 是 Rust 组织相关数据的方式，Enum 是表达多种可能性的方式；两者配合 impl 方法和 match 模式匹配，构成了 fd 源码中数据建模的基石——无类继承，用组合与类型安全实现强大的表达力。**

---

## 📋 学习检查清单

- [ ] 能定义命名字段结构体并创建实例
- [ ] 理解元组结构体和 Newtype 模式
- [ ] 能定义带关联数据的枚举
- [ ] 能用 impl 为类型添加方法和关联函数
- [ ] 理解 `&self`、`&mut self`、`Self` 的含义
- [ ] 能使用 match 解构 Struct 和 Enum
- [ ] 知道常用 derive 宏的作用（Debug、Clone、PartialEq）
- [ ] 能正确使用 Option 和 Result 处理可选值和错误

---

## 🚀 下一步学习

完成本知识点后，建议学习：

1. **所有权 Ownership**（02_Rust核心机制/01）：理解 Struct 字段的所有权规则
2. **Trait 系统**（03_抽象能力/01）：为 Struct/Enum 实现自定义行为

这些知识将帮助你理解 fd 源码中的数据流转和接口抽象。

---

## 📚 参考资源

- [The Rust Book - Structs](https://doc.rust-lang.org/book/ch05-00-structs.html)
- [The Rust Book - Enums](https://doc.rust-lang.org/book/ch06-00-enums.html)
- [fd GitHub 仓库](https://github.com/sharkdp/fd)

---

*版本：v1.0 | 最后更新：2026-01-04*
