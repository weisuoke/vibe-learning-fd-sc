# 错误处理 Result/Option

> 🦀 Rust fd 源码学习 - 原子化知识点 04（02_Rust核心机制）

---

## 1. 【30字核心】

**Result/Option 是 Rust 类型安全的错误处理机制，通过编译期强制处理所有可能失败的情况，是 fd 源码中最常见的模式。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### 错误处理的第一性原理 🎯

#### 1. 最基础的定义

**错误处理 = 程序对"非正常情况"的响应方式**

任何程序都可能遇到两类"非正常情况"：

1. **可能失败的操作**：文件可能不存在、网络可能断开、解析可能失败
2. **可能不存在的值**：数组可能为空、配置项可能未设置、查找可能无结果

Rust 的解决方案：
- `Result<T, E>`：表示可能失败的操作（成功返回 `T`，失败返回 `E`）
- `Option<T>`：表示可能不存在的值（存在返回 `Some(T)`，不存在返回 `None`）

```rust
// Result：文件打开可能失败
let file: Result<File, io::Error> = File::open("config.txt");

// Option：查找可能找不到
let found: Option<&str> = vec!["a", "b", "c"].iter().find(|&&x| x == "d");
```

#### 2. 为什么需要 Result/Option？

**核心问题：如何安全地处理"可能失败"和"可能不存在"？**

传统语言的方案及其问题：

```
方案A：返回特殊值（C 语言）
├── 返回 -1 表示错误，返回 NULL 表示不存在
├── 问题：-1 可能是有效值，NULL 容易忘记检查
└── 后果：运行时崩溃、难以调试

方案B：异常机制（Java/Python/JavaScript）
├── throw/try-catch 处理错误
├── 问题：异常是隐式的，看不出函数会抛什么异常
└── 后果：未捕获异常导致程序崩溃

方案C：类型系统（Rust/Haskell）
├── Result/Option 把错误编码到类型中
├── 优点：编译器强制处理，不可能忘记
└── 代价：代码稍微繁琐，但换来绝对安全
```

**Rust 选择方案C：用类型系统在编译期消灭错误处理遗漏。**

#### 3. Result/Option 的三层价值

##### 价值1：编译期安全（Safety）

编译器强制你处理所有可能的情况：

```rust
fn read_config() -> Result<String, io::Error> {
    let content = fs::read_to_string("config.txt")?;
    Ok(content)
}

fn main() {
    let config = read_config();
    // 编译错误！必须处理 Result
    // println!("{}", config);

    // 正确：显式处理
    match config {
        Ok(content) => println!("{}", content),
        Err(e) => eprintln!("读取失败: {}", e),
    }
}
```

##### 价值2：显式错误流（Explicit）

函数签名清晰表明可能的失败：

```rust
// 一眼就能看出这个函数可能失败
fn parse_port(s: &str) -> Result<u16, ParseIntError> { ... }

// 一眼就能看出这个函数可能返回空
fn find_user(id: u64) -> Option<User> { ... }
```

##### 价值3：零运行时开销（Zero-cost）

Result/Option 是零成本抽象：
- 编译后与手动检查 if-else 完全相同
- 没有异常表、没有栈展开开销
- Option 在内存布局上等同于可空指针

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**
```
1. fd 是文件搜索工具
   ↓
2. 文件操作天然可能失败（权限、不存在、IO错误）
   ↓
3. 需要优雅地处理这些错误
   ↓
4. 使用 Result 包装所有文件操作
   ↓
5. 搜索结果可能为空（没找到匹配）
   ↓
6. 使用 Option 表示可选的匹配结果
   ↓
7. ? 操作符实现错误链式传播
   ↓
8. 结论：Result/Option + ? = fd 的错误处理骨架
```

**fd 源码示例：**
```rust
// fd 中读取 .gitignore 的典型模式
fn read_ignore_file(path: &Path) -> Option<Gitignore> {
    // 文件可能不存在，返回 None
    let content = fs::read_to_string(path).ok()?;
    // 解析可能失败，返回 None
    Gitignore::new(&content).ok()
}

// fd 中遍历目录的典型模式
fn walk_directory(root: &Path) -> Result<(), Error> {
    for entry in WalkDir::new(root) {
        let entry = entry?;  // ? 自动传播错误
        process_entry(&entry)?;
    }
    Ok(())
}
```

#### 5. 一句话总结第一性原理

**Result/Option 是 Rust 将错误处理从"运行时可能崩溃"提升到"编译期必须处理"的类型系统解决方案，是 fd 源码中最基础的错误处理模式。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：Result<T, E> - 可能失败的操作 🎯

**Result 表示一个操作要么成功返回值 T，要么失败返回错误 E。**

```rust
enum Result<T, E> {
    Ok(T),   // 成功，包含结果值
    Err(E),  // 失败，包含错误信息
}
```

**基本使用：**

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // 可能失败
    let mut content = String::new();
    file.read_to_string(&mut content)?;  // 可能失败
    Ok(content)  // 成功返回
}

fn main() {
    match read_file("config.txt") {
        Ok(content) => println!("内容: {}", content),
        Err(e) => eprintln!("错误: {}", e),
    }
}
```

**可视化理解：**
```
Result<String, Error>
       │
       ├── Ok(String) ──→ 操作成功，取出字符串使用
       │
       └── Err(Error) ──→ 操作失败，处理错误或传播
```

**在 fd 源码中的应用：**

fd 的几乎所有 IO 操作都返回 Result：
- `File::open()` → `Result<File, io::Error>`
- `fs::read_to_string()` → `Result<String, io::Error>`
- `Regex::new()` → `Result<Regex, regex::Error>`

---

### 核心概念2：Option<T> - 可能不存在的值 📦

**Option 表示一个值要么存在，要么不存在，没有中间状态。**

```rust
enum Option<T> {
    Some(T),  // 值存在
    None,     // 值不存在
}
```

**基本使用：**

```rust
fn find_extension(filename: &str) -> Option<&str> {
    // rfind 返回 Option<usize>
    let dot_index = filename.rfind('.')?;
    Some(&filename[dot_index + 1..])
}

fn main() {
    // 使用 if let 简洁处理
    if let Some(ext) = find_extension("photo.jpg") {
        println!("扩展名: {}", ext);
    } else {
        println!("没有扩展名");
    }
}
```

**可视化理解：**
```
Option<User>
      │
      ├── Some(User) ──→ 用户存在，取出使用
      │
      └── None ────────→ 用户不存在，处理缺失情况
```

**在 fd 源码中的应用：**

fd 使用 Option 表示可选配置和搜索结果：
- `--max-depth` 参数：`Option<usize>`（用户可能不指定）
- `--type` 过滤：`Option<FileType>`（可选过滤条件）
- 查找匹配：`Iterator::find()` 返回 `Option<T>`

---

### 核心概念3：? 操作符 - 错误传播语法糖 ❓

**? 操作符自动解包成功值或提前返回错误，是 Rust 错误处理的核心语法。**

```rust
// 没有 ? 的写法（繁琐）
fn read_username_verbose() -> Result<String, io::Error> {
    let file = match File::open("username.txt") {
        Ok(f) => f,
        Err(e) => return Err(e),
    };
    let mut content = String::new();
    match file.read_to_string(&mut content) {
        Ok(_) => Ok(content),
        Err(e) => Err(e),
    }
}

// 使用 ? 的写法（简洁）
fn read_username() -> Result<String, io::Error> {
    let mut file = File::open("username.txt")?;
    let mut content = String::new();
    file.read_to_string(&mut content)?;
    Ok(content)
}
```

**? 的工作原理：**
```
expression?
     │
     ├── 如果是 Ok(value) ──→ 解包，返回 value，继续执行
     │
     └── 如果是 Err(e) ────→ 提前 return Err(e.into())
```

**? 也可用于 Option：**
```rust
fn get_first_char(s: &str) -> Option<char> {
    let first = s.chars().next()?;  // None 时提前返回 None
    Some(first)
}
```

**在 fd 源码中的应用：**

fd 大量使用 ? 实现错误链式传播：
```rust
// fd 风格的目录遍历
fn scan_directory(path: &Path) -> Result<Vec<PathBuf>, io::Error> {
    let mut results = Vec::new();
    for entry in fs::read_dir(path)? {
        let entry = entry?;
        let path = entry.path();
        if path.is_file() {
            results.push(path);
        }
    }
    Ok(results)
}
```

---

### 扩展概念4：unwrap/expect - 强制提取值 ⚠️

**当你确定值存在或想让程序在错误时崩溃时使用。**

```rust
// unwrap：失败时 panic，显示默认消息
let value = some_option.unwrap();

// expect：失败时 panic，显示自定义消息
let value = some_result.expect("配置文件必须存在");

// 适用场景
// 1. 测试代码中
#[test]
fn test_parse() {
    let num: i32 = "42".parse().unwrap();  // 测试中可以 unwrap
    assert_eq!(num, 42);
}

// 2. 程序初始化（失败就应该退出）
fn main() {
    let config = load_config().expect("无法加载配置，程序无法启动");
}

// 3. 逻辑上不可能失败
let num: i32 = "42".parse().unwrap();  // 硬编码的字符串，不会失败
```

**警告**：生产代码中应避免盲目使用 unwrap，优先使用 ? 或显式处理。

---

### 扩展概念5：map/and_then - 链式变换 🔗

**不解包的情况下对内部值进行变换。**

```rust
// map：变换内部值，保持包装类型
let opt: Option<i32> = Some(5);
let doubled: Option<i32> = opt.map(|x| x * 2);  // Some(10)

let result: Result<i32, &str> = Ok(5);
let doubled: Result<i32, &str> = result.map(|x| x * 2);  // Ok(10)

// and_then：变换后返回新的 Option/Result（用于链式操作）
fn parse_and_double(s: &str) -> Option<i32> {
    s.parse::<i32>().ok()  // Result -> Option
        .and_then(|n| {
            if n > 0 { Some(n * 2) } else { None }
        })
}

// 实际应用：fd 风格的文件处理链
fn get_file_size(path: &str) -> Option<u64> {
    fs::metadata(path).ok()           // Result -> Option
        .and_then(|m| {
            if m.is_file() { Some(m.len()) } else { None }
        })
}
```

**map vs and_then：**
```
map：      T -> U        （值到值）
and_then： T -> Option<U> （值到包装值，避免嵌套）

Some(5).map(|x| Some(x * 2))       → Some(Some(10))  // 嵌套了！
Some(5).and_then(|x| Some(x * 2))  → Some(10)        // 扁平化
```

---

### 扩展概念6：ok_or/ok_or_else - Option 转 Result 🔄

**将 Option 转换为 Result，提供错误信息。**

```rust
// ok_or：提供固定错误值
let opt: Option<i32> = None;
let result: Result<i32, &str> = opt.ok_or("值不存在");
// Err("值不存在")

// ok_or_else：惰性计算错误值（推荐，避免不必要的开销）
let result = opt.ok_or_else(|| format!("找不到值"));

// 实际应用：参数验证
fn get_required_arg(args: &[String], index: usize) -> Result<&str, String> {
    args.get(index)
        .map(|s| s.as_str())
        .ok_or_else(|| format!("缺少第 {} 个参数", index))
}
```

**反向转换：Result 转 Option**
```rust
let result: Result<i32, &str> = Err("error");
let opt: Option<i32> = result.ok();   // None（丢弃错误信息）
let opt: Option<&str> = result.err(); // Some("error")（取出错误）
```

---

### 扩展概念7：unwrap_or/unwrap_or_default - 提供默认值 🎁

**失败时返回默认值而不是 panic。**

```rust
// unwrap_or：提供固定默认值
let port: u16 = env::var("PORT")
    .ok()
    .and_then(|s| s.parse().ok())
    .unwrap_or(8080);  // 默认端口 8080

// unwrap_or_else：惰性计算默认值
let config = load_config().unwrap_or_else(|_| Config::default());

// unwrap_or_default：使用类型的 Default trait
let name: String = get_name().unwrap_or_default();  // 空字符串 ""
let count: i32 = get_count().unwrap_or_default();   // 0

// 实际应用：fd 配置默认值
struct SearchConfig {
    max_depth: Option<usize>,
    threads: usize,
}

impl SearchConfig {
    fn effective_max_depth(&self) -> usize {
        self.max_depth.unwrap_or(usize::MAX)  // 不限深度
    }
}
```

---

### 扩展概念8：map_err - 错误类型转换 🔧

**转换错误类型，用于统一错误处理。**

```rust
use std::num::ParseIntError;

#[derive(Debug)]
enum AppError {
    IoError(String),
    ParseError(String),
}

fn read_number(path: &str) -> Result<i32, AppError> {
    let content = fs::read_to_string(path)
        .map_err(|e| AppError::IoError(e.to_string()))?;

    let number = content.trim().parse::<i32>()
        .map_err(|e| AppError::ParseError(e.to_string()))?;

    Ok(number)
}

// fd 中的错误转换模式
fn compile_pattern(pattern: &str) -> Result<Regex, String> {
    Regex::new(pattern)
        .map_err(|e| format!("无效的正则表达式: {}", e))
}
```

---

## 4. 【最小可用】

掌握以下内容，就能读懂 fd 源码中 90% 的错误处理代码：

### 4.1 Result 基本用法

```rust
use std::fs;

fn read_config() -> Result<String, std::io::Error> {
    fs::read_to_string("config.txt")
}

fn main() {
    match read_config() {
        Ok(content) => println!("配置: {}", content),
        Err(e) => eprintln!("错误: {}", e),
    }
}
```

### 4.2 Option 基本用法

```rust
fn find_user(id: u64) -> Option<String> {
    if id == 1 { Some("Alice".to_string()) } else { None }
}

fn main() {
    if let Some(user) = find_user(1) {
        println!("找到: {}", user);
    }
}
```

### 4.3 ? 操作符传播

```rust
fn process() -> Result<(), std::io::Error> {
    let content = fs::read_to_string("input.txt")?;
    fs::write("output.txt", content.to_uppercase())?;
    Ok(())
}
```

### 4.4 提供默认值

```rust
let port = env::var("PORT").ok()
    .and_then(|s| s.parse().ok())
    .unwrap_or(3000);
```

### 4.5 if let 简单匹配

```rust
if let Ok(file) = File::open("optional.txt") {
    // 文件存在时处理
}

if let Some(first) = list.first() {
    // 列表非空时处理
}
```

**这些知识足以：**
- ✅ 读懂 fd 源码中的错误处理
- ✅ 编写基本的文件操作代码
- ✅ 使用 ? 链式传播错误
- ✅ 为后续学习自定义错误类型打基础

---

## 5. 【1个类比】

### 类比总览：前端视角理解 Result/Option

Rust 的错误处理与前端的异步处理有惊人的相似性。

### 类比1：Result ≈ Promise 🎯

```javascript
// JavaScript Promise
async function fetchUser() {
  const response = await fetch('/api/user');  // 可能失败
  return response.json();                      // 可能失败
}

// 使用
fetchUser()
  .then(user => console.log(user))   // 成功
  .catch(err => console.error(err)); // 失败
```

```rust
// Rust Result
fn fetch_user() -> Result<User, Error> {
    let response = http::get("/api/user")?;  // 可能失败
    let user = response.json()?;              // 可能失败
    Ok(user)
}

// 使用
match fetch_user() {
    Ok(user) => println!("{:?}", user),  // 成功
    Err(e) => eprintln!("{}", e),        // 失败
}
```

**对应关系：**
| Promise | Result |
|---------|--------|
| resolve(value) | Ok(value) |
| reject(error) | Err(error) |
| await | ? |
| .then() | .map() / .and_then() |
| .catch() | match Err / .map_err() |

---

### 类比2：Option ≈ 可选链 ?. 📦

```javascript
// JavaScript 可选链
const user = { profile: { name: "Alice" } };
const name = user?.profile?.name;  // "Alice"
const age = user?.profile?.age;    // undefined

// 空值合并
const displayName = name ?? "Anonymous";
```

```rust
// Rust Option
struct User { profile: Option<Profile> }
struct Profile { name: Option<String>, age: Option<u32> }

fn get_name(user: &User) -> Option<&str> {
    user.profile.as_ref()?.name.as_deref()
}

// 提供默认值
let display_name = get_name(&user).unwrap_or("Anonymous");
```

**对应关系：**
| JavaScript | Rust |
|------------|------|
| value \|\| default | value.unwrap_or(default) |
| value ?? default | value.unwrap_or(default) |
| obj?.prop | obj.as_ref()? |
| undefined | None |
| 有值 | Some(value) |

---

### 类比3：? 操作符 ≈ await 错误传播 ❓

```javascript
// JavaScript async/await 自动传播错误
async function processData() {
  const raw = await readFile('data.txt');   // 失败则抛出
  const parsed = JSON.parse(raw);            // 失败则抛出
  return transform(parsed);
}
```

```rust
// Rust ? 自动传播错误
fn process_data() -> Result<Data, Error> {
    let raw = fs::read_to_string("data.txt")?;  // 失败则返回 Err
    let parsed: Value = serde_json::from_str(&raw)?;  // 失败则返回 Err
    Ok(transform(parsed))
}
```

**核心相似点：**
- 都让错误自动向上传播
- 都让代码看起来像"正常路径"
- 都避免了层层嵌套的错误检查

---

### 类比4：map/and_then ≈ .then() 链式调用 🔗

```javascript
// JavaScript Promise 链
fetch('/api/user')
  .then(res => res.json())
  .then(user => user.name)
  .then(name => name.toUpperCase())
  .catch(err => 'ANONYMOUS');
```

```rust
// Rust Result/Option 链
http::get("/api/user")
    .and_then(|res| res.json::<User>())
    .map(|user| user.name)
    .map(|name| name.to_uppercase())
    .unwrap_or_else(|_| "ANONYMOUS".to_string())
```

**对应关系：**
| Promise | Result/Option |
|---------|---------------|
| .then(x => y) | .map(x -> y) |
| .then(x => Promise) | .and_then(x -> Result) |
| .catch(e => value) | .unwrap_or_else(\|e\| value) |
| .finally() | （drop 时自动执行） |

---

### 类比5：unwrap ≈ throw if null ⚠️

```javascript
// JavaScript 强制要求值存在
function requireUser(user) {
  if (!user) throw new Error('User is required');
  return user;
}

const user = getUser();
const validUser = requireUser(user);  // 可能抛出异常
```

```rust
// Rust unwrap/expect
let user = get_user().expect("User is required");  // 可能 panic
```

**区别：**
- JavaScript 的异常可以被 catch，程序可以继续
- Rust 的 panic 默认会终止程序（除非配置为 catch_unwind）
- 因此 Rust 中应该更谨慎使用 unwrap

---

### 类比总结表

| Rust 概念 | 前端类比 | 核心功能 |
|-----------|----------|----------|
| Result<T, E> | Promise<T> | 成功/失败二元状态 |
| Option<T> | T \| undefined | 有/无二元状态 |
| Ok(v) | resolve(v) | 包装成功值 |
| Err(e) | reject(e) | 包装错误 |
| Some(v) | v（非空） | 包装存在的值 |
| None | undefined/null | 表示不存在 |
| ? | await | 自动传播错误 |
| .map() | .then(x => y) | 变换内部值 |
| .and_then() | .then(x => Promise) | 链式异步操作 |
| .unwrap_or() | ?? / \|\| | 提供默认值 |
| .ok() | try { } catch { undefined } | 忽略错误返回 Option |
| .expect() | throw if null | 强制要求存在 |

---

## 6. 【反直觉点】

### 误区1："unwrap 是处理错误的正确方式" ❌

**为什么错？**

unwrap 在遇到 Err/None 时会 panic，导致程序崩溃。它不是"处理"错误，而是"放弃处理"。

```rust
// 危险代码
fn process_file(path: &str) {
    let content = fs::read_to_string(path).unwrap();  // 文件不存在就崩溃
    println!("{}", content);
}
```

**为什么人们容易这样错？**

1. **学习曲线**：初学者想快速跑通代码，unwrap 最简单
2. **IDE 提示**：自动补全常常建议 unwrap
3. **示例代码**：很多教程为了简洁使用 unwrap
4. **Python/JS 习惯**：这些语言中异常可以被捕获，Rust 的 panic 不一样

**正确理解：**

```rust
// 方案1：传播错误（推荐）
fn process_file(path: &str) -> Result<(), io::Error> {
    let content = fs::read_to_string(path)?;
    println!("{}", content);
    Ok(())
}

// 方案2：提供默认值
let content = fs::read_to_string(path).unwrap_or_default();

// 方案3：显式处理
match fs::read_to_string(path) {
    Ok(content) => println!("{}", content),
    Err(e) => eprintln!("无法读取文件: {}", e),
}

// unwrap 只在以下场景使用：
// 1. 测试代码
// 2. 程序初始化（失败应该退出）
// 3. 逻辑上 100% 不会失败（如硬编码的正则）
```

---

### 误区2："Option 就是 null 的另一种写法" ❌

**为什么错？**

Option 不只是 null 的包装，它是**类型系统的一部分**，强制你在编译期处理"不存在"的情况。

```rust
// 在 C/Java 中，null 检查是可选的
User user = getUser();
String name = user.getName();  // 可能 NullPointerException

// 在 Rust 中，Option 强制你处理
let user: Option<User> = get_user();
// let name = user.name;  // 编译错误！不能直接访问

// 必须显式处理
let name = match user {
    Some(u) => u.name,
    None => "Anonymous".to_string(),
};
```

**为什么人们容易这样错？**

1. **表面相似**：None 看起来就像 null
2. **功能重叠**：都表示"没有值"
3. **忽略本质**：没有意识到类型系统的强制性

**正确理解：**

```
null（其他语言）：          Option（Rust）：
┌─────────────────┐        ┌─────────────────┐
│ 任何引用类型    │        │ Option<T>       │
│ 都可能是 null   │   vs   │ 只有 Option 可能为空 │
│ 编译器不检查    │        │ 编译器强制检查   │
└─────────────────┘        └─────────────────┘

Option 的本质：用类型系统消灭 NullPointerException
```

---

### 误区3："? 只能用在返回 Result 的函数中" ❌

**为什么错？**

? 也可以用在返回 Option 的函数中，还可以在 main 函数中使用（Rust 1.26+）。

```rust
// ? 用于 Option
fn first_even(numbers: &[i32]) -> Option<i32> {
    let first = numbers.first()?;  // None 则提前返回 None
    if first % 2 == 0 {
        Some(*first)
    } else {
        None
    }
}

// ? 用于 main 函数
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let content = fs::read_to_string("config.txt")?;
    println!("{}", content);
    Ok(())
}

// ? 在闭包中也能用（需要闭包返回 Option/Result）
let numbers = vec!["1", "2", "three"];
let parsed: Option<Vec<i32>> = numbers.iter()
    .map(|s| s.parse().ok())
    .collect();
```

**为什么人们容易这样错？**

1. **早期限制**：Rust 早期版本确实只支持 Result
2. **文档侧重**：大多数教程以 Result 为例
3. **使用频率**：Result + ? 的组合确实更常见

**正确理解：**

```rust
// ? 的完整规则：
// 1. 函数返回 Result<T, E> → ? 可用于 Result<U, E>（E 需兼容）
// 2. 函数返回 Option<T> → ? 可用于 Option<U>
// 3. 不能混用：返回 Result 的函数中不能对 Option 用 ?（除非转换）

// Option 转 Result 后使用 ?
fn get_config_value(key: &str) -> Result<String, &'static str> {
    let value = env::var(key).ok()
        .ok_or("环境变量未设置")?;  // Option -> Result
    Ok(value)
}
```

---

## 7. 【实战代码】

```rust
//! 一个简化版的文件搜索工具，展示 Result/Option 的实际应用
//! 模拟 fd 的核心错误处理模式

use std::env;
use std::fs::{self, DirEntry};
use std::io;
use std::path::{Path, PathBuf};

// ===== 1. 自定义错误类型 =====

#[derive(Debug)]
enum SearchError {
    IoError(io::Error),
    InvalidPattern(String),
    PathNotFound(PathBuf),
}

impl From<io::Error> for SearchError {
    fn from(err: io::Error) -> Self {
        SearchError::IoError(err)
    }
}

impl std::fmt::Display for SearchError {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        match self {
            SearchError::IoError(e) => write!(f, "IO 错误: {}", e),
            SearchError::InvalidPattern(p) => write!(f, "无效模式: {}", p),
            SearchError::PathNotFound(p) => write!(f, "路径不存在: {:?}", p),
        }
    }
}

// ===== 2. 搜索配置（使用 Option 表示可选参数） =====

struct SearchConfig {
    pattern: String,
    root: PathBuf,
    max_depth: Option<usize>,      // 可选：最大搜索深度
    file_type: Option<FileType>,    // 可选：文件类型过滤
}

#[derive(Clone, Copy, PartialEq)]
enum FileType {
    File,
    Directory,
}

// ===== 3. 核心搜索逻辑（使用 Result 处理错误） =====

fn search(config: &SearchConfig) -> Result<Vec<PathBuf>, SearchError> {
    // 验证根路径存在
    if !config.root.exists() {
        return Err(SearchError::PathNotFound(config.root.clone()));
    }

    let mut results = Vec::new();
    search_recursive(&config.root, config, 0, &mut results)?;
    Ok(results)
}

fn search_recursive(
    dir: &Path,
    config: &SearchConfig,
    depth: usize,
    results: &mut Vec<PathBuf>,
) -> Result<(), SearchError> {
    // 检查深度限制（Option 的典型用法）
    if let Some(max) = config.max_depth {
        if depth > max {
            return Ok(());
        }
    }

    // 遍历目录（? 自动传播 io::Error）
    for entry in fs::read_dir(dir)? {
        let entry = entry?;
        let path = entry.path();

        // 检查是否匹配
        if matches_pattern(&entry, config) {
            results.push(path.clone());
        }

        // 递归搜索子目录
        if path.is_dir() {
            // 忽略无法访问的目录，继续搜索
            let _ = search_recursive(&path, config, depth + 1, results);
        }
    }

    Ok(())
}

// ===== 4. 匹配检查（使用 Option 的 map/and_then） =====

fn matches_pattern(entry: &DirEntry, config: &SearchConfig) -> bool {
    // 获取文件名（Option 链式处理）
    let name = entry.file_name()
        .to_str()
        .map(|s| s.to_lowercase());

    let name = match name {
        Some(n) => n,
        None => return false,  // 无效 UTF-8 文件名，跳过
    };

    // 检查模式匹配
    if !name.contains(&config.pattern.to_lowercase()) {
        return false;
    }

    // 检查文件类型（Option 的典型用法）
    if let Some(file_type) = config.file_type {
        let is_dir = entry.path().is_dir();
        match file_type {
            FileType::File if is_dir => return false,
            FileType::Directory if !is_dir => return false,
            _ => {}
        }
    }

    true
}

// ===== 5. 解析命令行参数（Result + Option 综合使用） =====

fn parse_args() -> Result<SearchConfig, SearchError> {
    let args: Vec<String> = env::args().collect();

    // 模式参数（必需）
    let pattern = args.get(1)
        .ok_or_else(|| SearchError::InvalidPattern("请提供搜索模式".into()))?
        .clone();

    // 根路径（可选，默认当前目录）
    let root = args.get(2)
        .map(PathBuf::from)
        .unwrap_or_else(|| PathBuf::from("."));

    // 最大深度（可选）
    let max_depth = args.iter()
        .position(|a| a == "--max-depth")
        .and_then(|i| args.get(i + 1))
        .and_then(|s| s.parse().ok());

    // 文件类型（可选）
    let file_type = args.iter()
        .find(|a| a.starts_with("--type="))
        .and_then(|a| a.strip_prefix("--type="))
        .and_then(|t| match t {
            "f" | "file" => Some(FileType::File),
            "d" | "dir" => Some(FileType::Directory),
            _ => None,
        });

    Ok(SearchConfig {
        pattern,
        root,
        max_depth,
        file_type,
    })
}

// ===== 6. 主函数（展示 main 中使用 Result） =====

fn main() -> Result<(), SearchError> {
    let config = parse_args()?;

    println!("搜索 '{}' 在 {:?}", config.pattern, config.root);
    if let Some(depth) = config.max_depth {
        println!("最大深度: {}", depth);
    }

    let results = search(&config)?;

    if results.is_empty() {
        println!("未找到匹配项");
    } else {
        println!("\n找到 {} 个匹配:", results.len());
        for path in &results {
            println!("  {}", path.display());
        }
    }

    Ok(())
}

// ===== 7. 单元测试（展示测试中的 unwrap 用法） =====

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_matches_pattern() {
        // 测试代码中可以使用 unwrap
        let temp_dir = env::temp_dir();
        let config = SearchConfig {
            pattern: "test".into(),
            root: temp_dir,
            max_depth: None,
            file_type: None,
        };

        // 这里只是示例，实际测试需要创建测试文件
        assert!(config.pattern.contains("test"));
    }
}
```

**运行示例：**

```bash
# 编译
$ rustc search.rs -o search

# 搜索当前目录下包含 "rust" 的文件
$ ./search rust

# 搜索指定目录，限制深度
$ ./search main /home/user/projects --max-depth 2

# 只搜索目录
$ ./search src --type=d
```

**预期输出：**

```
搜索 'rust' 在 "."
最大深度: 2

找到 3 个匹配:
  ./rust_project
  ./learn_rust.md
  ./rust_notes.txt
```

---

## 8. 【面试必问】

### 问题："Rust 如何处理错误？与其他语言的异常机制有什么区别？"

**普通回答（❌ 不出彩）：**

"Rust 用 Result 和 Option 处理错误，不用 try-catch。Result 有 Ok 和 Err 两种状态，用 match 来匹配处理。"

**出彩回答（✅ 推荐）：**

> **Rust 的错误处理有三个核心特点：**
>
> **1. 类型化错误**
> - 用 `Result<T, E>` 表示可能失败的操作
> - 用 `Option<T>` 表示可能不存在的值
> - 错误类型在函数签名中显式声明，调用者一眼就知道会遇到什么错误
>
> **2. 编译期强制处理**
> - 不处理 Result/Option 会触发编译警告（unused_must_use）
> - 无法"忘记"处理错误，编译器会提醒你
> - 与异常机制相比：异常是隐式的，你不知道一个函数会抛什么异常
>
> **3. 零运行时开销**
> - 没有异常表、没有栈展开
> - 编译后与手写 if-else 检查完全等价
> - `?` 操作符是纯语法糖，没有任何性能损失
>
> **与异常的关键区别：**
>
> | 特性 | Rust Result | 异常（Java/Python） |
> |------|-------------|---------------------|
> | 显式性 | 函数签名声明 | 隐式（除非看文档） |
> | 强制处理 | 编译期检查 | 可以完全忽略 |
> | 性能 | 零开销 | 栈展开开销 |
> | 控制流 | 返回值 | 跳转到 catch |
>
> **在实际项目中**，比如 fd 文件搜索工具，几乎所有 IO 操作都返回 Result，配合 `?` 操作符实现优雅的错误链式传播，既安全又简洁。

**为什么这个回答出彩？**

1. ✅ 回答了"是什么"（三个特点）
2. ✅ 对比了"有什么不同"（表格对比）
3. ✅ 解释了"为什么这样设计"（类型安全、零开销）
4. ✅ 联系了实际项目（fd 源码）
5. ✅ 展示了系统性思考

---

## 9. 【化骨绵掌】

### 卡片1：Result 直觉理解 🎯

**一句话：** Result 就是"要么成功，要么失败"的容器。

**举例：**
```rust
// 打开文件：要么成功拿到 File，要么失败拿到错误
let file: Result<File, io::Error> = File::open("config.txt");
```

**类比：** 就像快递签收：要么收到包裹（Ok），要么收到拒收通知（Err）。

**应用：** fd 中所有文件操作都返回 Result，因为文件可能不存在、没权限、被锁定。

---

### 卡片2：Option 直觉理解 📦

**一句话：** Option 就是"要么有值，要么没有"的容器。

**举例：**
```rust
// 在列表中查找：要么找到，要么没找到
let found: Option<&str> = vec!["a", "b"].iter().find(|&&x| x == "c");
// found = None
```

**类比：** 就像在抽屉里找东西：要么找到（Some），要么抽屉是空的（None）。

**应用：** fd 的可选参数如 `--max-depth` 用 `Option<usize>` 表示，用户可能不指定。

---

### 卡片3：? 操作符精讲 ❓

**一句话：** ? 是"成功则继续，失败则返回"的快捷写法。

**举例：**
```rust
fn read_config() -> Result<String, io::Error> {
    let content = fs::read_to_string("config.txt")?;
    //                                            ^ 失败则提前 return Err
    Ok(content)
}
```

**展开形式：**
```rust
let content = match fs::read_to_string("config.txt") {
    Ok(c) => c,
    Err(e) => return Err(e),
};
```

**应用：** fd 源码中随处可见 `?`，使错误处理代码简洁流畅。

---

### 卡片4：unwrap 系列方法 ⚠️

**一句话：** unwrap 家族用于"我确定有值，直接取出来"。

**方法对比：**
```rust
let opt: Option<i32> = Some(42);

opt.unwrap()              // 42，None 时 panic
opt.expect("必须有值")    // 42，None 时带消息 panic
opt.unwrap_or(0)          // 42，None 时返回 0
opt.unwrap_or_default()   // 42，None 时返回类型默认值
opt.unwrap_or_else(|| compute_default())  // 惰性计算默认值
```

**应用：** fd 初始化时用 `expect` 加载必需配置，失败就应该退出。

---

### 卡片5：map/and_then 链式操作 🔗

**一句话：** map 变换内部值，and_then 链式调用返回 Option/Result 的函数。

**举例：**
```rust
// map：值 -> 值
Some(5).map(|x| x * 2)  // Some(10)

// and_then：值 -> Option
Some("42").and_then(|s| s.parse::<i32>().ok())  // Some(42)
```

**区别：**
```rust
Some(5).map(|x| Some(x * 2))       // Some(Some(10)) 嵌套了！
Some(5).and_then(|x| Some(x * 2))  // Some(10) 扁平化
```

**应用：** fd 解析参数链：`arg.and_then(|s| s.parse().ok()).unwrap_or(default)`

---

### 卡片6：错误类型转换 🔧

**一句话：** `map_err` 和 `ok_or` 用于在不同错误类型间转换。

**举例：**
```rust
// Result 错误转换
fs::read_to_string("file.txt")
    .map_err(|e| format!("读取失败: {}", e))?;

// Option 转 Result
let port = env::var("PORT").ok()  // Result -> Option
    .ok_or("PORT 环境变量未设置")?;  // Option -> Result
```

**应用：** fd 将各种库错误转换为统一的 `SearchError` 类型。

---

### 卡片7：自定义错误类型 🏗️

**一句话：** 项目通常定义枚举来统一所有错误类型。

**举例：**
```rust
#[derive(Debug)]
enum AppError {
    Io(io::Error),
    Parse(ParseIntError),
    NotFound(String),
}

impl From<io::Error> for AppError {
    fn from(e: io::Error) -> Self { AppError::Io(e) }
}
```

**好处：**
- 所有函数返回统一类型
- 调用者只需处理一种错误
- ? 可以自动转换（通过 From trait）

**应用：** fd 定义了统一的错误类型处理 IO、正则、参数等各种错误。

---

### 卡片8：Result vs Option 对比 ⚖️

**一句话：** Result 携带错误信息，Option 只表示有/无。

**选择指南：**
```
用 Result 当：
├── 需要知道为什么失败
├── 调用者可能想恢复或报告错误
└── 示例：文件操作、网络请求、解析

用 Option 当：
├── 只需要知道有没有
├── "没有"不算错误
└── 示例：查找、可选配置、默认值
```

**转换：**
```rust
result.ok()           // Result -> Option（丢弃错误）
option.ok_or(err)     // Option -> Result（添加错误）
```

---

### 卡片9：fd 源码中的错误处理 📂

**一句话：** fd 大量使用 Result + ? 实现优雅的错误传播。

**典型模式：**
```rust
// 1. 配置加载
let config = Config::from_args()
    .map_err(|e| { eprintln!("{}", e); std::process::exit(1) })?;

// 2. 目录遍历
for entry in WalkDir::new(&root) {
    let entry = entry?;  // 跳过无法访问的条目
    process(&entry);
}

// 3. 正则编译
let regex = Regex::new(&pattern)
    .map_err(|e| format!("无效正则: {}", e))?;
```

**错误处理策略：**
- IO 错误：打印警告，继续搜索
- 参数错误：打印帮助，退出
- 正则错误：打印错误，退出

---

### 卡片10：最佳实践总结 ✅

**一句话：** 优先传播错误，其次提供默认值，最后才 unwrap。

**黄金法则：**
```rust
// 1. 优先：传播错误（让调用者决定）
fn read_file(path: &str) -> Result<String, io::Error> {
    fs::read_to_string(path)
}

// 2. 其次：提供默认值（适合可选配置）
let timeout = config.timeout.unwrap_or(Duration::from_secs(30));

// 3. 最后：unwrap（仅用于不可能失败或测试）
let regex = Regex::new(r"^\d+$").unwrap();  // 硬编码不会失败
```

**禁忌：**
- ❌ 生产代码中随意 unwrap
- ❌ 忽略 Result（用 `let _ =` 时要三思）
- ❌ 过早捕获错误（应该传播到顶层统一处理）

---

## 10. 【一句话总结】

**Result/Option 是 Rust 将错误处理纳入类型系统的创新方案，通过 Result<T, E> 表示可能失败的操作、Option<T> 表示可能不存在的值、? 操作符实现错误传播，在编译期强制处理所有异常情况，是 fd 源码中文件操作、参数解析、目录遍历等核心功能的错误处理基石。**

---

## 附录

### 学习检查清单

完成本知识点学习后，你应该能够：

- [ ] 解释 Result 和 Option 的区别
- [ ] 使用 ? 操作符传播错误
- [ ] 使用 map/and_then 进行链式操作
- [ ] 使用 unwrap_or 提供默认值
- [ ] 将 Option 转换为 Result
- [ ] 定义自定义错误类型
- [ ] 读懂 fd 源码中的错误处理代码

### 下一步学习

- **前置知识**：✅ 所有权、借用、生命周期
- **当前知识**：✅ 错误处理 Result/Option
- **后续学习**：Trait 系统（`std::error::Error` trait、`From` trait）

### 快速参考

```rust
// Result 基础
Ok(value)           // 成功
Err(error)          // 失败
result?             // 传播错误
result.unwrap()     // 强制取值
result.ok()         // 转 Option

// Option 基础
Some(value)         // 有值
None                // 无值
option?             // 传播 None
option.unwrap()     // 强制取值
option.ok_or(err)   // 转 Result

// 变换操作
.map(|v| ...)       // 变换值
.and_then(|v| ...)  // 链式调用
.map_err(|e| ...)   // 变换错误

// 提供默认值
.unwrap_or(default)
.unwrap_or_default()
.unwrap_or_else(|| ...)
```

---

*状态：✅ 已完成*
*最后更新：2026-01-05*
