# regex 正则表达式

> Rust fd 源码学习 - 原子化知识点 02（05_关键Crate）

---

## 1. 【30字核心】

**regex 是 Rust 高性能正则表达式库，提供安全、快速的模式匹配，fd 用它实现文件名搜索的核心匹配引擎。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### regex 的第一性原理 🎯

#### 1. 最基础的定义

**正则表达式 = 描述字符串模式的形式化语言**

仅此而已！正则表达式就是一种"模式描述语言"，用来告诉计算机"我要找什么样的字符串"。

```bash
# fd 使用正则表达式的示例
fd "\.rs$"           # 找所有 .rs 结尾的文件
fd "^test_"          # 找所有 test_ 开头的文件
fd "v[0-9]+\.[0-9]+" # 找版本号格式的文件

# 分解：
# \.rs$    → 以 .rs 结尾（\ 转义点，$ 表示结尾）
# ^test_   → 以 test_ 开头（^ 表示开头）
# [0-9]+   → 一个或多个数字
```

#### 2. 为什么需要 regex crate？

**核心问题：手动字符串匹配繁琐且容易出错**

```rust
// 手动匹配的痛苦
fn matches_rs_file(filename: &str) -> bool {
    // 需要手动处理：
    // 1. 大小写（.RS, .Rs, .rs）
    // 2. 边界条件（空字符串）
    // 3. 特殊字符处理
    // 4. 复杂模式组合（或、与、非）
    // 5. 性能优化

    filename.ends_with(".rs")  // 太简单，无法处理复杂模式
}

// 如果要匹配 "test_*.rs 或 spec_*.rs"？
// 手动实现会变得非常复杂！
```

**regex crate 解决的三大问题：**

1. **声明式模式**：用正则语法描述复杂模式，代码简洁
2. **高性能匹配**：基于有限自动机（DFA/NFA），保证线性时间复杂度
3. **安全保证**：防止 ReDoS 攻击，无回溯导致的指数爆炸

#### 3. regex 的三层价值

##### 价值1：高性能匹配引擎

基于有限自动机实现，保证 O(n) 时间复杂度：

```rust
use regex::Regex;

// 即使面对恶意输入也不会卡死
let re = Regex::new(r"a{100}").unwrap();
let text = "a".repeat(1000000);

// 线性时间完成匹配，不会指数爆炸
let matched = re.is_match(&text);
```

##### 价值2：类型安全的 API

编译期检查 + 运行时验证：

```rust
use regex::Regex;

fn search_files(pattern: &str) -> Result<Regex, regex::Error> {
    // 编译正则，失败返回详细错误信息
    let re = Regex::new(pattern)?;

    // 类型系统保证：
    // - re 一定是有效的正则对象
    // - 匹配方法返回明确的类型

    Ok(re)
}

fn main() {
    match search_files(r"[invalid") {
        Ok(re) => println!("Valid regex"),
        Err(e) => println!("Invalid regex: {}", e),
        // 输出：Invalid regex: regex parse error: ...
    }
}
```

##### 价值3：丰富的匹配 API

满足各种匹配需求：

```rust
use regex::Regex;

let re = Regex::new(r"(\w+)@(\w+)\.(\w+)").unwrap();
let text = "Contact: alice@example.com and bob@test.org";

// 1. 判断是否匹配
let has_email = re.is_match(text);  // true

// 2. 找第一个匹配
let first = re.find(text);  // Some(Match { start: 9, end: 26 })

// 3. 找所有匹配
for m in re.find_iter(text) {
    println!("{}", m.as_str());  // alice@example.com, bob@test.org
}

// 4. 提取捕获组
for caps in re.captures_iter(text) {
    println!("User: {}, Domain: {}", &caps[1], &caps[2]);
    // User: alice, Domain: example
    // User: bob, Domain: test
}
```

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**
```
1. fd 是一个文件搜索工具
   ↓
2. 用户需要用模式描述想找的文件
   ↓
3. 模式匹配有两种方式：glob（*.rs）和 regex（\.rs$）
   ↓
4. fd 默认使用正则表达式（更强大）
   ↓
5. 需要高性能正则库（搜索可能涉及百万文件）
   ↓
6. regex crate 是 Rust 生态最成熟的选择
   ↓
7. fd 使用 regex 匹配文件名/路径
   ↓
8. 结论：regex 是 fd 模式匹配的核心引擎
```

**fd 源码中的正则应用（简化版）：**
```rust
use regex::Regex;
use std::path::Path;

/// fd 的文件匹配器（简化版）
pub struct FileMatcher {
    pattern: Regex,
    case_insensitive: bool,
    match_full_path: bool,
}

impl FileMatcher {
    pub fn new(pattern: &str, case_insensitive: bool) -> Result<Self, regex::Error> {
        let regex_pattern = if case_insensitive {
            format!("(?i){}", pattern)  // (?i) 表示大小写不敏感
        } else {
            pattern.to_string()
        };

        let pattern = Regex::new(&regex_pattern)?;

        Ok(FileMatcher {
            pattern,
            case_insensitive,
            match_full_path: false,
        })
    }

    /// 检查文件是否匹配模式
    pub fn matches(&self, path: &Path) -> bool {
        let target = if self.match_full_path {
            path.to_string_lossy()
        } else {
            // 默认只匹配文件名
            path.file_name()
                .map(|n| n.to_string_lossy())
                .unwrap_or_default()
        };

        self.pattern.is_match(&target)
    }
}

// 使用示例
fn main() {
    let matcher = FileMatcher::new(r"\.rs$", false).unwrap();

    assert!(matcher.matches(Path::new("main.rs")));
    assert!(matcher.matches(Path::new("src/lib.rs")));
    assert!(!matcher.matches(Path::new("readme.md")));
}
```

#### 5. 一句话总结第一性原理

**regex 是模式匹配的声明式引擎，将复杂的字符串搜索逻辑转化为简洁的正则语法，fd 依赖它实现高效、灵活的文件名搜索。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：Regex::new() - 编译正则表达式 🔧

**正则表达式在使用前必须编译，`Regex::new()` 将字符串模式编译为内部表示。**

```rust
use regex::Regex;

// 基本用法
let re = Regex::new(r"hello").unwrap();

// 使用原始字符串 r"..." 避免转义地狱
let re = Regex::new(r"\d+").unwrap();      // 匹配数字
let re = Regex::new(r"\.rs$").unwrap();    // 匹配 .rs 结尾

// 等价的非原始字符串（需要双重转义）
let re = Regex::new("\\d+").unwrap();      // 不推荐
```

**编译可能失败，必须处理错误：**

```rust
use regex::Regex;

fn compile_pattern(pattern: &str) -> Result<Regex, String> {
    Regex::new(pattern)
        .map_err(|e| format!("Invalid regex '{}': {}", pattern, e))
}

fn main() {
    // 有效正则
    match compile_pattern(r"\d+") {
        Ok(re) => println!("Compiled: {:?}", re),
        Err(e) => println!("Error: {}", e),
    }

    // 无效正则
    match compile_pattern(r"[invalid") {
        Ok(re) => println!("Compiled: {:?}", re),
        Err(e) => println!("Error: {}", e),
        // Error: Invalid regex '[invalid': regex parse error: ...
    }
}
```

**在 fd 源码中的应用：**
```rust
// fd 在启动时编译用户提供的正则模式
// 如果编译失败，直接报错退出
pub fn build_regex(pattern: &str, config: &Config) -> Result<Regex> {
    let pattern = if config.fixed_strings {
        // -F/--fixed-strings: 将模式当作字面字符串
        regex::escape(pattern)
    } else {
        pattern.to_string()
    };

    RegexBuilder::new(&pattern)
        .case_insensitive(config.ignore_case)
        .build()
        .map_err(|e| anyhow!("Invalid pattern: {}", e))
}
```

---

### 核心概念2：匹配方法 - is_match/find/captures 🔍

**regex 提供多种匹配方法，适用于不同场景。**

#### is_match() - 判断是否匹配

最简单、最快的匹配方法：

```rust
use regex::Regex;

let re = Regex::new(r"\.rs$").unwrap();

// 返回 bool
assert!(re.is_match("main.rs"));
assert!(re.is_match("src/lib.rs"));
assert!(!re.is_match("readme.md"));
```

#### find() - 找到第一个匹配

返回匹配的位置信息：

```rust
use regex::Regex;

let re = Regex::new(r"\d+").unwrap();
let text = "abc123def456";

// 返回 Option<Match>
if let Some(m) = re.find(text) {
    println!("Found: '{}' at {}..{}", m.as_str(), m.start(), m.end());
    // Found: '123' at 3..6
}
```

#### find_iter() - 找到所有匹配

迭代所有匹配：

```rust
use regex::Regex;

let re = Regex::new(r"\d+").unwrap();
let text = "abc123def456ghi789";

for m in re.find_iter(text) {
    println!("Found: '{}' at {}", m.as_str(), m.start());
}
// Found: '123' at 3
// Found: '456' at 9
// Found: '789' at 15
```

#### captures() - 提取捕获组

获取括号内匹配的内容：

```rust
use regex::Regex;

// 捕获文件名的各个部分
let re = Regex::new(r"^(.+)\.(\w+)$").unwrap();

if let Some(caps) = re.captures("main.rs") {
    println!("Full match: {}", &caps[0]);  // main.rs
    println!("Name: {}", &caps[1]);        // main
    println!("Extension: {}", &caps[2]);   // rs
}

// 使用命名捕获组
let re = Regex::new(r"^(?P<name>.+)\.(?P<ext>\w+)$").unwrap();

if let Some(caps) = re.captures("test_utils.rs") {
    println!("Name: {}", &caps["name"]);   // test_utils
    println!("Ext: {}", &caps["ext"]);     // rs
}
```

**在 fd 源码中的应用：**
```rust
// fd 主要使用 is_match() 进行文件名过滤
impl FileMatcher {
    pub fn matches(&self, filename: &str) -> bool {
        self.pattern.is_match(filename)
    }
}

// 遍历时的过滤逻辑
for entry in walkdir::WalkDir::new(path) {
    let entry = entry?;
    let filename = entry.file_name().to_string_lossy();

    if matcher.matches(&filename) {
        println!("{}", entry.path().display());
    }
}
```

---

### 核心概念3：RegexBuilder - 配置选项 ⚙️

**RegexBuilder 提供链式 API 配置正则行为。**

```rust
use regex::RegexBuilder;

// 基本用法
let re = RegexBuilder::new(r"hello")
    .case_insensitive(true)  // 大小写不敏感
    .build()
    .unwrap();

assert!(re.is_match("HELLO"));
assert!(re.is_match("Hello"));
assert!(re.is_match("hello"));
```

**常用配置选项：**

```rust
use regex::RegexBuilder;

let re = RegexBuilder::new(r"^hello.world$")
    // 大小写不敏感 (等价于 (?i))
    .case_insensitive(true)

    // 多行模式：^ 和 $ 匹配每行的开头和结尾
    .multi_line(true)

    // . 匹配换行符
    .dot_matches_new_line(true)

    // 忽略模式中的空白和注释
    .ignore_whitespace(true)

    // Unicode 支持
    .unicode(true)

    // 设置大小限制（防止 DoS）
    .size_limit(10 * (1 << 20))  // 10 MB

    .build()
    .unwrap();
```

**在 fd 源码中的应用：**
```rust
// fd 的正则构建（简化版）
pub fn build_regex(pattern: &str, config: &Config) -> Result<Regex> {
    RegexBuilder::new(pattern)
        // -i/--ignore-case 选项
        .case_insensitive(config.ignore_case)
        // -s/--case-sensitive 选项（覆盖智能大小写）
        // fd 的智能大小写：模式全小写时忽略大小写
        .build()
        .map_err(|e| anyhow!("Invalid regex: {}", e))
}

// fd 的智能大小写逻辑
fn determine_case_sensitivity(pattern: &str, config: &Config) -> bool {
    if config.case_sensitive {
        false  // 强制大小写敏感
    } else if config.ignore_case {
        true   // 强制忽略大小写
    } else {
        // 智能模式：如果模式包含大写字母，则大小写敏感
        !pattern.chars().any(|c| c.is_uppercase())
    }
}
```

---

### 扩展概念4：RegexSet - 多模式匹配 📚

**同时匹配多个正则模式，比单独匹配更高效。**

```rust
use regex::RegexSet;

// 一次编译多个模式
let set = RegexSet::new(&[
    r"\.rs$",    // Rust 源文件
    r"\.toml$",  // TOML 配置
    r"\.md$",    // Markdown
]).unwrap();

// 检查匹配了哪些模式
let matches: Vec<_> = set.matches("Cargo.toml").into_iter().collect();
println!("{:?}", matches);  // [1] - 匹配了第 2 个模式（索引 1）

// 检查是否匹配任意模式
assert!(set.is_match("main.rs"));
assert!(set.is_match("README.md"));
assert!(!set.is_match("image.png"));

// 获取所有匹配的模式索引
let text = "main.rs";
for index in set.matches(text) {
    println!("Matched pattern {}", index);
}
```

**fd 应用场景：**
```rust
// fd 的 --extension 选项可以指定多个扩展名
// fd -e rs -e toml -e md

fn build_extension_matcher(extensions: &[String]) -> Result<RegexSet> {
    let patterns: Vec<String> = extensions
        .iter()
        .map(|ext| format!(r"\.{}$", regex::escape(ext)))
        .collect();

    RegexSet::new(&patterns)
        .map_err(|e| anyhow!("Invalid extension pattern: {}", e))
}
```

---

### 扩展概念5：Captures 深入 - 捕获组详解 🎯

```rust
use regex::Regex;

// 命名捕获组
let re = Regex::new(r"(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})").unwrap();

let text = "Date: 2024-01-15";
if let Some(caps) = re.captures(text) {
    // 通过索引访问
    println!("Full: {}", &caps[0]);   // 2024-01-15

    // 通过名称访问
    println!("Year: {}", &caps["year"]);   // 2024
    println!("Month: {}", &caps["month"]); // 01
    println!("Day: {}", &caps["day"]);     // 15

    // 使用 get() 处理可选捕获
    if let Some(m) = caps.get(1) {
        println!("Year at {}..{}", m.start(), m.end());
    }
}

// 可选捕获组
let re = Regex::new(r"(\w+)(?:\.(\w+))?").unwrap();

// 匹配 "file" (无扩展名)
if let Some(caps) = re.captures("file") {
    println!("Name: {}", &caps[1]);           // file
    println!("Ext: {:?}", caps.get(2));       // None
}

// 匹配 "file.txt" (有扩展名)
if let Some(caps) = re.captures("file.txt") {
    println!("Name: {}", &caps[1]);           // file
    println!("Ext: {}", caps.get(2).map(|m| m.as_str()).unwrap_or("")); // txt
}
```

---

### 扩展概念6：Replace - 替换操作 🔄

```rust
use regex::Regex;

let re = Regex::new(r"\d+").unwrap();

// 替换第一个匹配
let result = re.replace("abc123def456", "XXX");
println!("{}", result);  // abcXXXdef456

// 替换所有匹配
let result = re.replace_all("abc123def456", "XXX");
println!("{}", result);  // abcXXXdefXXX

// 使用捕获组进行替换
let re = Regex::new(r"(\w+)\.rs").unwrap();
let result = re.replace_all("main.rs lib.rs", "${1}_test.rs");
println!("{}", result);  // main_test.rs lib_test.rs

// 使用闭包进行复杂替换
let re = Regex::new(r"\d+").unwrap();
let result = re.replace_all("a1b22c333", |caps: &regex::Captures| {
    let num: i32 = caps[0].parse().unwrap();
    (num * 2).to_string()
});
println!("{}", result);  // a2b44c666
```

---

### 扩展概念7：正则缓存 - lazy_static/once_cell 🚀

**正则编译是昂贵操作，应该缓存重复使用的正则。**

```rust
// 方法1：使用 lazy_static
use lazy_static::lazy_static;
use regex::Regex;

lazy_static! {
    static ref EMAIL_RE: Regex = Regex::new(
        r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
    ).unwrap();

    static ref PHONE_RE: Regex = Regex::new(
        r"^\d{3}-\d{4}-\d{4}$"
    ).unwrap();
}

fn is_valid_email(s: &str) -> bool {
    EMAIL_RE.is_match(s)  // 复用已编译的正则
}

// 方法2：使用 once_cell（更现代）
use once_cell::sync::Lazy;
use regex::Regex;

static EMAIL_REGEX: Lazy<Regex> = Lazy::new(|| {
    Regex::new(r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$").unwrap()
});

fn validate_email(s: &str) -> bool {
    EMAIL_REGEX.is_match(s)
}

// 方法3：使用 std::sync::OnceLock（Rust 1.70+）
use std::sync::OnceLock;
use regex::Regex;

static PATTERN: OnceLock<Regex> = OnceLock::new();

fn get_pattern() -> &'static Regex {
    PATTERN.get_or_init(|| Regex::new(r"\d+").unwrap())
}
```

**在 fd 源码中的应用：**
```rust
// fd 在程序启动时编译正则，然后在整个搜索过程中复用
pub struct Searcher {
    pattern: Regex,  // 编译一次，使用多次
    // ...
}

impl Searcher {
    pub fn new(pattern: &str, config: &Config) -> Result<Self> {
        let regex = build_regex(pattern, config)?;
        Ok(Searcher { pattern: regex, /* ... */ })
    }

    pub fn matches(&self, filename: &str) -> bool {
        self.pattern.is_match(filename)  // 复用已编译的正则
    }
}
```

---

## 4. 【最小可用】

掌握以下内容，就能开始阅读 fd 源码的正则匹配部分：

### 4.1 编译正则表达式

```rust
use regex::Regex;

// 基本编译
let re = Regex::new(r"pattern").unwrap();

// 处理编译错误
let re = Regex::new(r"[invalid")?;  // 使用 ? 传播错误

// 使用原始字符串避免转义
let re = Regex::new(r"\.rs$").unwrap();   // 推荐
let re = Regex::new("\\.rs$").unwrap();   // 不推荐
```

### 4.2 判断是否匹配

```rust
use regex::Regex;

let re = Regex::new(r"\.rs$").unwrap();

if re.is_match("main.rs") {
    println!("It's a Rust file!");
}
```

### 4.3 查找匹配位置

```rust
use regex::Regex;

let re = Regex::new(r"\d+").unwrap();

// 第一个匹配
if let Some(m) = re.find("abc123def") {
    println!("Found: {} at {}", m.as_str(), m.start());
}

// 所有匹配
for m in re.find_iter("a1b2c3") {
    println!("{}", m.as_str());  // 1, 2, 3
}
```

### 4.4 提取捕获组

```rust
use regex::Regex;

let re = Regex::new(r"^(.+)\.(\w+)$").unwrap();

if let Some(caps) = re.captures("test.rs") {
    println!("Name: {}", &caps[1]);  // test
    println!("Ext: {}", &caps[2]);   // rs
}
```

### 4.5 大小写不敏感匹配

```rust
use regex::RegexBuilder;

let re = RegexBuilder::new(r"hello")
    .case_insensitive(true)
    .build()
    .unwrap();

assert!(re.is_match("HELLO"));
assert!(re.is_match("Hello"));
```

**这些知识足以：**
- 理解 fd 源码中的正则匹配逻辑
- 为自己的 CLI 工具添加模式匹配功能
- 阅读使用 regex 的其他 Rust 项目

---

## 5. 【1个类比】

### 用 JavaScript RegExp 理解 Rust regex

#### 类比1：Regex::new() ≈ new RegExp() 🔨

**Rust regex:**
```rust
use regex::Regex;

// 编译正则表达式
let re = Regex::new(r"\d+").unwrap();

// 使用
let matched = re.is_match("abc123");
```

**JavaScript:**
```javascript
// 编译正则表达式
const re = new RegExp('\\d+');
// 或字面量
const re = /\d+/;

// 使用
const matched = re.test('abc123');
```

**关键差异：**
- Rust 用 `r"..."` 原始字符串，JS 用 `/.../` 字面量
- Rust 编译可能失败（返回 Result），JS 抛异常

---

#### 类比2：is_match() ≈ test() ✓

**Rust regex:**
```rust
let re = Regex::new(r"\d+").unwrap();
let matched: bool = re.is_match("abc123");  // true
```

**JavaScript:**
```javascript
const re = /\d+/;
const matched = re.test('abc123');  // true
```

**完全等价！** 都是返回布尔值的简单匹配判断。

---

#### 类比3：find() ≈ match()[0] 🔍

**Rust regex:**
```rust
let re = Regex::new(r"\d+").unwrap();
if let Some(m) = re.find("abc123def") {
    println!("{}", m.as_str());  // "123"
    println!("{}", m.start());   // 3
    println!("{}", m.end());     // 6
}
```

**JavaScript:**
```javascript
const re = /\d+/;
const m = 'abc123def'.match(re);
if (m) {
    console.log(m[0]);     // "123"
    console.log(m.index);  // 3
}
```

---

#### 类比4：find_iter() ≈ matchAll() 🔄

**Rust regex:**
```rust
let re = Regex::new(r"\d+").unwrap();
for m in re.find_iter("a1b2c3") {
    println!("{}", m.as_str());
}
// 输出: 1, 2, 3
```

**JavaScript:**
```javascript
const re = /\d+/g;  // 注意需要 g 标志
for (const m of 'a1b2c3'.matchAll(re)) {
    console.log(m[0]);
}
// 输出: 1, 2, 3
```

**关键差异：** JS 需要 `g` 标志，Rust 的 `find_iter()` 天然支持全局匹配。

---

#### 类比5：captures() ≈ exec() 捕获组 📦

**Rust regex:**
```rust
let re = Regex::new(r"(\w+)@(\w+)\.(\w+)").unwrap();
if let Some(caps) = re.captures("alice@example.com") {
    println!("Full: {}", &caps[0]);  // alice@example.com
    println!("User: {}", &caps[1]);  // alice
    println!("Domain: {}", &caps[2]); // example
}
```

**JavaScript:**
```javascript
const re = /(\w+)@(\w+)\.(\w+)/;
const caps = re.exec('alice@example.com');
if (caps) {
    console.log('Full:', caps[0]);   // alice@example.com
    console.log('User:', caps[1]);   // alice
    console.log('Domain:', caps[2]); // example
}
```

---

#### 类比6：RegexBuilder flags ≈ RegExp flags 🎌

**Rust regex:**
```rust
use regex::RegexBuilder;

let re = RegexBuilder::new(r"hello")
    .case_insensitive(true)  // i 标志
    .multi_line(true)        // m 标志
    .dot_matches_new_line(true) // s 标志
    .build()
    .unwrap();
```

**JavaScript:**
```javascript
const re = /hello/ims;  // i: 忽略大小写, m: 多行, s: dotAll
```

---

### 类比总结表

| 功能 | Rust regex | JavaScript RegExp |
|------|-----------|-------------------|
| 创建正则 | `Regex::new(r"pattern")` | `new RegExp('pattern')` 或 `/pattern/` |
| 原始字符串 | `r"\d+"` | 无（需要 `"\\d+"`） |
| 判断匹配 | `re.is_match(text)` | `re.test(text)` |
| 第一个匹配 | `re.find(text)` | `text.match(re)` |
| 所有匹配 | `re.find_iter(text)` | `text.matchAll(re)` (需 g 标志) |
| 捕获组 | `re.captures(text)` | `re.exec(text)` |
| 替换 | `re.replace(text, repl)` | `text.replace(re, repl)` |
| 全部替换 | `re.replace_all(text, repl)` | `text.replaceAll(re, repl)` 或 g 标志 |
| 忽略大小写 | `.case_insensitive(true)` | `/pattern/i` |
| 多行模式 | `.multi_line(true)` | `/pattern/m` |

**关键差异：**

1. **编译检查**：
   - Rust 编译正则返回 `Result<Regex, Error>`，必须处理
   - JS 编译失败抛异常

2. **全局匹配**：
   - Rust 的 `find_iter()` 天然全局
   - JS 需要 `g` 标志

3. **性能保证**：
   - Rust regex 保证 O(n) 时间，无回溯
   - JS 可能有回溯，可被 ReDoS 攻击

4. **类型安全**：
   - Rust 返回类型明确（`Option<Match>`、`Captures`）
   - JS 返回 null 或数组

---

## 6. 【反直觉点】

### 误区1：Regex::new() 很快，可以随便调用 ❌

**错误观点：** "正则表达式编译很快，每次需要匹配时直接 `Regex::new()` 就行。"

**为什么错？**
- `Regex::new()` 需要解析模式、构建自动机，是 **O(m)** 操作（m = 模式长度）
- 对于复杂模式，编译可能占用数毫秒
- 在循环中反复编译会严重拖慢性能

**为什么人们容易这样错？**
- JS 的 `/pattern/` 字面量在引擎层面会缓存
- 简单模式编译确实很快，容易忽略
- 没有意识到正则编译的复杂性

**正确理解：**
```rust
use regex::Regex;

// ❌ 错误：在循环中编译正则
fn bad_search(filenames: &[String]) {
    for name in filenames {
        let re = Regex::new(r"\.rs$").unwrap();  // 每次都编译！
        if re.is_match(name) {
            println!("{}", name);
        }
    }
}

// ✅ 正确：编译一次，复用多次
fn good_search(filenames: &[String]) {
    let re = Regex::new(r"\.rs$").unwrap();  // 只编译一次
    for name in filenames {
        if re.is_match(name) {
            println!("{}", name);
        }
    }
}

// ✅ 更好：使用全局缓存
use once_cell::sync::Lazy;

static RS_PATTERN: Lazy<Regex> = Lazy::new(|| {
    Regex::new(r"\.rs$").unwrap()
});

fn best_search(filenames: &[String]) {
    for name in filenames {
        if RS_PATTERN.is_match(name) {
            println!("{}", name);
        }
    }
}
```

**性能对比：**
```
搜索 100,000 个文件：
- 每次编译：~500ms
- 编译一次：~10ms
- 差距 50 倍！
```

---

### 误区2：Rust regex 和 PCRE 语法完全一样 ❌

**错误观点：** "我会 Perl/Python/JS 的正则，Rust 的正则应该完全一样。"

**为什么错？**
- Rust regex 使用 RE2 风格语法，**不支持回溯特性**
- 不支持：反向引用 `\1`、环视 `(?=...)`、原子组 `(?>...)`
- 这是为了保证 O(n) 时间复杂度

**为什么人们容易这样错？**
- 大多数语言的正则都是 PCRE 兼容的
- 回溯特性在其他语言很常用
- 没有意识到"高性能"意味着功能取舍

**正确理解：**
```rust
use regex::Regex;

// ❌ 不支持：反向引用
// let re = Regex::new(r"(\w+)\s+\1");  // 编译错误！

// ❌ 不支持：正向环视
// let re = Regex::new(r"foo(?=bar)");  // 编译错误！

// ✅ 支持：基本捕获组
let re = Regex::new(r"(\w+)\s+(\w+)").unwrap();

// ✅ 支持：非捕获组
let re = Regex::new(r"(?:foo|bar)").unwrap();

// ✅ 支持：命名捕获组
let re = Regex::new(r"(?P<name>\w+)").unwrap();

// 如果需要完整 PCRE 功能，使用 fancy-regex crate
// 但会牺牲性能保证
```

**Rust regex 支持的语法：**
```
字符类：    [abc], [^abc], [a-z], \d, \w, \s
量词：      *, +, ?, {n}, {n,}, {n,m}
锚点：      ^, $, \b, \B
分组：      (...), (?:...), (?P<name>...)
或：        |
Unicode：   \p{L}, \p{Greek}
```

**不支持的语法（PCRE 特有）：**
```
反向引用：  \1, \2
环视：      (?=...), (?!...), (?<=...), (?<!...)
原子组：    (?>...)
条件：      (?(cond)yes|no)
递归：      (?R)
```

---

### 误区3：`.` 匹配所有字符 ❌

**错误观点：** "`.` 可以匹配任意字符，包括换行符。"

**为什么错？**
- 默认情况下，`.` **不匹配** 换行符 `\n`
- 这是正则表达式的传统行为
- 需要显式启用 "单行模式" 才能匹配换行

**为什么人们容易这样错？**
- "任意字符"的直觉理解是"真的任意"
- 在大多数场景下不涉及换行，没有察觉
- 忘记了正则的历史：面向"行"处理

**正确理解：**
```rust
use regex::{Regex, RegexBuilder};

let text = "hello\nworld";

// ❌ 默认 . 不匹配换行
let re = Regex::new(r"hello.world").unwrap();
assert!(!re.is_match(text));  // false！

// ✅ 方法1：使用 (?s) 内联标志
let re = Regex::new(r"(?s)hello.world").unwrap();
assert!(re.is_match(text));  // true

// ✅ 方法2：使用 RegexBuilder
let re = RegexBuilder::new(r"hello.world")
    .dot_matches_new_line(true)
    .build()
    .unwrap();
assert!(re.is_match(text));  // true

// ✅ 方法3：显式匹配换行
let re = Regex::new(r"hello[\s\S]world").unwrap();
assert!(re.is_match(text));  // true

// 在 fd 中：通常匹配文件名，不涉及换行，所以默认行为没问题
let re = Regex::new(r".*\.rs").unwrap();
assert!(re.is_match("main.rs"));  // 文件名没有换行
```

---

## 7. 【实战代码】

```rust
use regex::{Regex, RegexBuilder, RegexSet};
use std::path::Path;

fn main() {
    println!("===== 场景1：基本匹配 =====\n");
    basic_matching();

    println!("\n===== 场景2：文件名过滤（fd 场景）=====\n");
    filename_filtering();

    println!("\n===== 场景3：捕获组提取 =====\n");
    capture_groups();

    println!("\n===== 场景4：大小写不敏感匹配 =====\n");
    case_insensitive();

    println!("\n===== 场景5：多模式匹配 =====\n");
    multiple_patterns();

    println!("\n===== 场景6：fd 风格的文件搜索器 =====\n");
    fd_style_searcher();

    println!("\n===== 所有场景演示完毕 =====");
}

// 场景1：基本匹配
fn basic_matching() {
    let re = Regex::new(r"\d+").unwrap();
    let text = "There are 42 apples and 17 oranges";

    // is_match - 判断是否匹配
    println!("Contains number? {}", re.is_match(text));

    // find - 第一个匹配
    if let Some(m) = re.find(text) {
        println!("First number: '{}' at position {}", m.as_str(), m.start());
    }

    // find_iter - 所有匹配
    print!("All numbers: ");
    for m in re.find_iter(text) {
        print!("{} ", m.as_str());
    }
    println!();
}

// 场景2：文件名过滤（fd 核心场景）
fn filename_filtering() {
    let files = vec![
        "main.rs",
        "lib.rs",
        "Cargo.toml",
        "README.md",
        "test_utils.rs",
        ".gitignore",
        "build.rs",
    ];

    // 匹配 Rust 源文件
    let rust_re = Regex::new(r"\.rs$").unwrap();
    println!("Rust files:");
    for f in &files {
        if rust_re.is_match(f) {
            println!("  {}", f);
        }
    }

    // 匹配 test_ 开头的文件
    let test_re = Regex::new(r"^test_").unwrap();
    println!("\nTest files:");
    for f in &files {
        if test_re.is_match(f) {
            println!("  {}", f);
        }
    }

    // 匹配隐藏文件（以 . 开头）
    let hidden_re = Regex::new(r"^\.").unwrap();
    println!("\nHidden files:");
    for f in &files {
        if hidden_re.is_match(f) {
            println!("  {}", f);
        }
    }
}

// 场景3：捕获组提取
fn capture_groups() {
    // 提取文件名和扩展名
    let re = Regex::new(r"^(?P<name>.+)\.(?P<ext>\w+)$").unwrap();

    let files = vec!["main.rs", "Cargo.toml", "README.md", "no_extension"];

    for f in files {
        if let Some(caps) = re.captures(f) {
            println!(
                "File: {} → name='{}', ext='{}'",
                f,
                &caps["name"],
                &caps["ext"]
            );
        } else {
            println!("File: {} → no extension", f);
        }
    }

    // 提取版本号
    println!("\nVersion extraction:");
    let version_re = Regex::new(r"v(?P<major>\d+)\.(?P<minor>\d+)\.(?P<patch>\d+)").unwrap();
    let text = "Current version: v1.2.3, previous: v1.2.0";

    for caps in version_re.captures_iter(text) {
        println!(
            "  Version: {}.{}.{}",
            &caps["major"],
            &caps["minor"],
            &caps["patch"]
        );
    }
}

// 场景4：大小写不敏感匹配
fn case_insensitive() {
    // 使用 RegexBuilder
    let re = RegexBuilder::new(r"readme")
        .case_insensitive(true)
        .build()
        .unwrap();

    let files = vec!["README.md", "readme.txt", "Readme.rst", "other.md"];

    println!("Case-insensitive 'readme' match:");
    for f in &files {
        if re.is_match(f) {
            println!("  ✓ {}", f);
        } else {
            println!("  ✗ {}", f);
        }
    }

    // 使用内联标志 (?i)
    let re = Regex::new(r"(?i)cargo").unwrap();
    println!("\nUsing (?i) flag:");
    println!("  'CARGO.toml' matches: {}", re.is_match("CARGO.toml"));
    println!("  'cargo.toml' matches: {}", re.is_match("cargo.toml"));
}

// 场景5：多模式匹配
fn multiple_patterns() {
    // RegexSet: 同时匹配多个模式
    let extensions = RegexSet::new(&[
        r"\.rs$",   // Rust
        r"\.toml$", // TOML
        r"\.md$",   // Markdown
    ])
    .unwrap();

    let files = vec![
        "main.rs",
        "Cargo.toml",
        "README.md",
        "script.py",
        "style.css",
    ];

    println!("Files matching Rust/TOML/Markdown:");
    for f in &files {
        if extensions.is_match(f) {
            let matches: Vec<_> = extensions.matches(f).into_iter().collect();
            let types: Vec<&str> = matches
                .iter()
                .map(|i| match i {
                    0 => "Rust",
                    1 => "TOML",
                    2 => "Markdown",
                    _ => "Unknown",
                })
                .collect();
            println!("  {} → {:?}", f, types);
        }
    }
}

// 场景6：fd 风格的文件搜索器
fn fd_style_searcher() {
    // 模拟 fd 的文件匹配器
    struct FdMatcher {
        pattern: Regex,
        match_full_path: bool,
    }

    impl FdMatcher {
        fn new(pattern: &str, ignore_case: bool) -> Result<Self, regex::Error> {
            let re = RegexBuilder::new(pattern)
                .case_insensitive(ignore_case)
                .build()?;

            Ok(FdMatcher {
                pattern: re,
                match_full_path: false,
            })
        }

        fn matches(&self, path: &Path) -> bool {
            let target = if self.match_full_path {
                path.to_string_lossy()
            } else {
                path.file_name()
                    .map(|n| n.to_string_lossy())
                    .unwrap_or_default()
            };

            self.pattern.is_match(&target)
        }
    }

    // 模拟文件列表
    let files = vec![
        Path::new("src/main.rs"),
        Path::new("src/lib.rs"),
        Path::new("src/utils/helpers.rs"),
        Path::new("tests/test_main.rs"),
        Path::new("Cargo.toml"),
        Path::new("README.md"),
    ];

    // fd "\.rs$" - 搜索 Rust 文件
    println!("fd '\\.rs$':");
    let matcher = FdMatcher::new(r"\.rs$", false).unwrap();
    for f in &files {
        if matcher.matches(f) {
            println!("  {}", f.display());
        }
    }

    // fd -i "test" - 大小写不敏感搜索
    println!("\nfd -i 'test':");
    let matcher = FdMatcher::new(r"test", true).unwrap();
    for f in &files {
        if matcher.matches(f) {
            println!("  {}", f.display());
        }
    }

    // fd "^lib" - 搜索以 lib 开头的文件
    println!("\nfd '^lib':");
    let matcher = FdMatcher::new(r"^lib", false).unwrap();
    for f in &files {
        if matcher.matches(f) {
            println!("  {}", f.display());
        }
    }

    // 模拟 fd 的错误处理
    println!("\nError handling:");
    match FdMatcher::new(r"[invalid", false) {
        Ok(_) => println!("  Unexpected success"),
        Err(e) => println!("  Error: {}", e),
    }
}
```

**运行输出示例：**
```
===== 场景1：基本匹配 =====

Contains number? true
First number: '42' at position 10
All numbers: 42 17

===== 场景2：文件名过滤（fd 场景）=====

Rust files:
  main.rs
  lib.rs
  test_utils.rs
  build.rs

Test files:
  test_utils.rs

Hidden files:
  .gitignore

===== 场景3：捕获组提取 =====

File: main.rs → name='main', ext='rs'
File: Cargo.toml → name='Cargo', ext='toml'
File: README.md → name='README', ext='md'
File: no_extension → no extension

Version extraction:
  Version: 1.2.3
  Version: 1.2.0

===== 场景4：大小写不敏感匹配 =====

Case-insensitive 'readme' match:
  ✓ README.md
  ✓ readme.txt
  ✓ Readme.rst
  ✗ other.md

Using (?i) flag:
  'CARGO.toml' matches: true
  'cargo.toml' matches: true

===== 场景5：多模式匹配 =====

Files matching Rust/TOML/Markdown:
  main.rs → ["Rust"]
  Cargo.toml → ["TOML"]
  README.md → ["Markdown"]

===== 场景6：fd 风格的文件搜索器 =====

fd '\.rs$':
  src/main.rs
  src/lib.rs
  src/utils/helpers.rs
  tests/test_main.rs

fd -i 'test':
  tests/test_main.rs

fd '^lib':
  src/lib.rs

Error handling:
  Error: regex parse error: ...

===== 所有场景演示完毕 =====
```

---

## 8. 【面试必问】

### 问题1："为什么要缓存 Regex 对象？Regex::new() 有什么开销？"

**普通回答（❌ 不出彩）：**
"因为编译正则表达式比较慢，所以要缓存。"

**出彩回答（✅ 推荐）：**

> **`Regex::new()` 的开销主要来自三个方面：**
>
> 1. **解析开销**：将正则表达式字符串解析为 AST
>    - 需要词法分析、语法分析
>    - 时间复杂度 O(m)，m 为模式长度
>
> 2. **编译开销**：将 AST 编译为有限自动机
>    - 构建 NFA（非确定性有限自动机）
>    - 可能进一步编译为 DFA（确定性有限自动机）
>    - 涉及内存分配和复杂的状态转换表构建
>
> 3. **优化开销**：regex crate 会进行多种优化
>    - 前缀/后缀字面量提取
>    - 自动机状态最小化
>    - SIMD 加速准备
>
> **实际影响：**
> ```rust
> // 在 100,000 次迭代中：
> // - 每次编译：~500ms
> // - 编译一次：~10ms
> // 性能差距 50 倍！
> ```
>
> **最佳实践：**
> ```rust
> // 使用 once_cell 或 lazy_static 缓存全局正则
> use once_cell::sync::Lazy;
> static PATTERN: Lazy<Regex> = Lazy::new(|| Regex::new(r"\.rs$").unwrap());
> ```
>
> **fd 的做法：** 在程序启动时编译一次用户提供的正则模式，然后在整个搜索过程中复用这个编译后的 `Regex` 对象。

**为什么这个回答出彩？**
1. ✅ 解释了具体的开销来源
2. ✅ 给出了量化的性能对比
3. ✅ 提供了实际代码示例
4. ✅ 联系了 fd 的实际应用

---

### 问题2："Rust 的 regex crate 和其他语言的正则有什么区别？"

**普通回答（❌ 不出彩）：**
"Rust 的正则更快，而且是安全的。"

**出彩回答（✅ 推荐）：**

> **Rust regex crate 有三个关键特点：**
>
> 1. **保证线性时间复杂度**
>    - 基于有限自动机（RE2 风格），不使用回溯
>    - 匹配时间 O(n)，n 为输入长度
>    - 防止 ReDoS（正则表达式拒绝服务）攻击
>
>    ```rust
>    // 这个模式在其他语言可能导致指数级回溯
>    let re = Regex::new(r"(a+)+b").unwrap();
>    let text = "a".repeat(100);
>    // Rust: 毫秒级完成
>    // Python/JS: 可能卡死
>    ```
>
> 2. **语法限制换取性能**
>    - 不支持反向引用：`\1`, `\2`
>    - 不支持环视：`(?=...)`, `(?!...)`
>    - 不支持原子组：`(?>...)`
>
>    ```rust
>    // ❌ 这些在 Rust regex 中不可用
>    // Regex::new(r"(\w+)\s+\1")  // 反向引用
>    // Regex::new(r"foo(?=bar)")  // 正向环视
>    ```
>
> 3. **类型安全的 API**
>    - 编译返回 `Result<Regex, Error>`
>    - 匹配返回 `Option<Match>`
>    - 强制处理错误情况
>
> **与其他语言对比：**
>
> | 特性 | Rust regex | Python re | JavaScript |
> |-----|-----------|----------|------------|
> | 时间复杂度 | O(n) 保证 | 可能指数级 | 可能指数级 |
> | 反向引用 | ❌ | ✅ | ✅ |
> | 环视 | ❌ | ✅ | ✅ |
> | ReDoS 安全 | ✅ | ❌ | ❌ |
> | 类型安全 | ✅ | ❌ | ❌ |
>
> **选择建议：**
> - 需要高性能和安全：用 Rust regex
> - 需要完整 PCRE 功能：用 `fancy-regex` crate（牺牲性能保证）

**为什么这个回答出彩？**
1. ✅ 对比了具体的技术差异
2. ✅ 解释了设计取舍的原因
3. ✅ 提供了代码示例
4. ✅ 给出了实用的选择建议

---

## 9. 【化骨绵掌】

### 卡片1：regex 概述与安装 📦

**一句话：** regex 是 Rust 最流行的正则表达式库，提供高性能、安全的模式匹配。

**安装：**
```toml
# Cargo.toml
[dependencies]
regex = "1"
```

**最小示例：**
```rust
use regex::Regex;

let re = Regex::new(r"\d+").unwrap();
let matched = re.is_match("abc123");  // true
```

**应用：** fd 使用 regex 实现文件名模式匹配，是搜索功能的核心引擎。

---

### 卡片2：Regex::new() 基础 🔧

**一句话：** `Regex::new()` 将正则模式字符串编译为可执行的匹配引擎。

**基本用法：**
```rust
use regex::Regex;

// 推荐：使用原始字符串 r"..."
let re = Regex::new(r"\.rs$").unwrap();

// 编译可能失败，返回 Result
let result = Regex::new(r"[invalid");
match result {
    Ok(re) => println!("OK"),
    Err(e) => println!("Error: {}", e),
}
```

**重要：** 编译是昂贵操作，应缓存正则对象复用！

**应用：** fd 在启动时编译用户模式，搜索过程中复用。

---

### 卡片3：匹配判断 is_match() ✓

**一句话：** `is_match()` 是最简单快速的匹配方法，返回布尔值。

**用法：**
```rust
let re = Regex::new(r"\.rs$").unwrap();

assert!(re.is_match("main.rs"));    // true
assert!(!re.is_match("Cargo.toml")); // false
```

**特点：**
- 只判断是否匹配，不返回位置
- 最快的匹配方法
- fd 的主要匹配方式

**应用：** fd 遍历文件时用 `is_match()` 过滤匹配项。

---

### 卡片4：查找匹配 find/find_iter 🔍

**一句话：** `find()` 返回第一个匹配，`find_iter()` 迭代所有匹配。

**用法：**
```rust
let re = Regex::new(r"\d+").unwrap();
let text = "a1b22c333";

// 第一个匹配
if let Some(m) = re.find(text) {
    println!("{} at {}", m.as_str(), m.start());
    // "1" at 1
}

// 所有匹配
for m in re.find_iter(text) {
    println!("{}", m.as_str());
}
// 1, 22, 333
```

**应用：** 当需要知道匹配位置时使用，fd 主要用 `is_match()`。

---

### 卡片5：捕获组 captures 📦

**一句话：** `captures()` 提取正则中括号匹配的内容。

**用法：**
```rust
let re = Regex::new(r"^(.+)\.(\w+)$").unwrap();

if let Some(caps) = re.captures("main.rs") {
    println!("Full: {}", &caps[0]);  // main.rs
    println!("Name: {}", &caps[1]);  // main
    println!("Ext: {}", &caps[2]);   // rs
}

// 命名捕获组
let re = Regex::new(r"(?P<name>.+)\.(?P<ext>\w+)").unwrap();
if let Some(caps) = re.captures("test.rs") {
    println!("{}", &caps["name"]);   // test
}
```

**应用：** 从文件名提取特定部分（如扩展名）。

---

### 卡片6：RegexBuilder 配置 ⚙️

**一句话：** `RegexBuilder` 提供链式 API 配置正则行为。

**常用配置：**
```rust
use regex::RegexBuilder;

let re = RegexBuilder::new(r"hello")
    .case_insensitive(true)   // 忽略大小写
    .multi_line(true)         // ^ $ 匹配每行
    .dot_matches_new_line(true) // . 匹配换行
    .build()
    .unwrap();

// 等价内联标志
let re = Regex::new(r"(?i)hello").unwrap();
```

**应用：** fd 的 `-i/--ignore-case` 选项使用此功能。

---

### 卡片7：RegexSet 多模式 📚

**一句话：** `RegexSet` 同时匹配多个正则模式，比单独匹配更高效。

**用法：**
```rust
use regex::RegexSet;

let set = RegexSet::new(&[
    r"\.rs$",
    r"\.toml$",
    r"\.md$",
]).unwrap();

// 检查是否匹配任一模式
assert!(set.is_match("main.rs"));

// 获取匹配的模式索引
let matches: Vec<_> = set.matches("file.rs").into_iter().collect();
// [0] - 匹配第一个模式
```

**应用：** fd 的多扩展名过滤 `-e rs -e toml`。

---

### 卡片8：替换操作 replace 🔄

**一句话：** `replace()` 和 `replace_all()` 用新内容替换匹配部分。

**用法：**
```rust
let re = Regex::new(r"\d+").unwrap();

// 替换第一个
let s = re.replace("a1b2", "X");  // "aXb2"

// 替换全部
let s = re.replace_all("a1b2", "X");  // "aXbX"

// 使用捕获组
let re = Regex::new(r"(\w+)\.rs").unwrap();
let s = re.replace_all("main.rs", "${1}_test.rs");
// "main_test.rs"
```

**应用：** fd 主要用于匹配而非替换，但替换在文本处理中常用。

---

### 卡片9：性能优化 - 缓存正则 🚀

**一句话：** 正则编译昂贵，应使用 `lazy_static` 或 `once_cell` 缓存。

**三种缓存方式：**
```rust
// 方法1：lazy_static
use lazy_static::lazy_static;
lazy_static! {
    static ref RE: Regex = Regex::new(r"\d+").unwrap();
}

// 方法2：once_cell（推荐）
use once_cell::sync::Lazy;
static RE: Lazy<Regex> = Lazy::new(|| Regex::new(r"\d+").unwrap());

// 方法3：std::sync::OnceLock（Rust 1.70+）
use std::sync::OnceLock;
static RE: OnceLock<Regex> = OnceLock::new();
fn get_re() -> &'static Regex {
    RE.get_or_init(|| Regex::new(r"\d+").unwrap())
}
```

**应用：** fd 在启动时编译正则，整个搜索过程复用。

---

### 卡片10：fd 中的 regex 应用 🔎

**一句话：** fd 使用 regex 作为文件名匹配的默认模式引擎。

**fd 的正则用法：**
```rust
// fd 的文件匹配器（简化版）
pub struct Matcher {
    pattern: Regex,
    match_path: bool,
}

impl Matcher {
    pub fn new(pattern: &str, ignore_case: bool) -> Result<Self> {
        let re = RegexBuilder::new(pattern)
            .case_insensitive(ignore_case)
            .build()?;
        Ok(Matcher { pattern: re, match_path: false })
    }

    pub fn matches(&self, filename: &str) -> bool {
        self.pattern.is_match(filename)
    }
}

// 使用示例
// fd "\.rs$"        → 正则模式（默认）
// fd -g "*.rs"      → glob 模式
// fd -i "readme"    → 大小写不敏感
// fd -F "main.rs"   → 固定字符串
```

**fd 正则相关选项：**
- 默认：正则模式
- `-g/--glob`：切换为 glob 模式
- `-i/--ignore-case`：忽略大小写
- `-s/--case-sensitive`：强制大小写敏感
- `-F/--fixed-strings`：将模式当作字面字符串

---

## 10. 【一句话总结】

**regex 是 Rust 高性能正则表达式库，提供 O(n) 时间保证和类型安全的 API，fd 用它实现文件名的模式匹配，支持正则搜索、大小写控制和多模式过滤等核心功能。**

---

## 附录

### 学习检查清单

- [ ] 能用 `Regex::new()` 编译正则表达式
- [ ] 理解 `is_match()`、`find()`、`captures()` 的区别
- [ ] 能用 `RegexBuilder` 配置大小写不敏感
- [ ] 理解为什么要缓存正则对象
- [ ] 知道 Rust regex 不支持反向引用和环视
- [ ] 能用 `RegexSet` 进行多模式匹配
- [ ] 理解 fd 中正则的应用场景

### 下一步学习

1. **03_ignore文件过滤**：fd 的目录遍历和 gitignore 规则
2. **04_walkdir目录遍历**：递归遍历目录结构
3. **fd 源码**：实际的正则匹配实现
4. **fancy-regex**：需要完整 PCRE 功能时的替代方案

### 快速参考

```rust
// ===== 基本用法 =====
use regex::Regex;
let re = Regex::new(r"pattern").unwrap();

// ===== 匹配方法 =====
re.is_match("text")              // 判断是否匹配
re.find("text")                  // 第一个匹配
re.find_iter("text")             // 所有匹配
re.captures("text")              // 捕获组
re.captures_iter("text")         // 所有捕获

// ===== 替换 =====
re.replace("text", "repl")       // 替换第一个
re.replace_all("text", "repl")   // 替换全部

// ===== RegexBuilder =====
use regex::RegexBuilder;
RegexBuilder::new(r"pattern")
    .case_insensitive(true)      // (?i)
    .multi_line(true)            // (?m)
    .dot_matches_new_line(true)  // (?s)
    .build()
    .unwrap();

// ===== RegexSet =====
use regex::RegexSet;
let set = RegexSet::new(&[r"a", r"b"]).unwrap();
set.is_match("text")             // 匹配任一
set.matches("text")              // 匹配哪些

// ===== 缓存正则 =====
use once_cell::sync::Lazy;
static RE: Lazy<Regex> = Lazy::new(|| Regex::new(r"pattern").unwrap());

// ===== 常用正则语法 =====
.       // 任意字符（不含换行）
\d      // 数字 [0-9]
\w      // 单词字符 [a-zA-Z0-9_]
\s      // 空白字符
^       // 行开头
$       // 行结尾
*       // 0 或多个
+       // 1 或多个
?       // 0 或 1 个
{n,m}   // n 到 m 个
[abc]   // 字符类
(...)   // 捕获组
(?:...) // 非捕获组
(?P<n>) // 命名捕获
|       // 或
```

### 参考资源

- [regex 官方文档](https://docs.rs/regex/latest/regex/)
- [regex 语法参考](https://docs.rs/regex/latest/regex/#syntax)
- [Rust regex 性能指南](https://docs.rs/regex/latest/regex/#performance)
- [fd 源码](https://github.com/sharkdp/fd)
- [正则表达式在线测试](https://regex101.com/)（选择 Rust flavor）
