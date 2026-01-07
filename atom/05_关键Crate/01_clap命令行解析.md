# clap 命令行解析

> Rust fd 源码学习 - 原子化知识点 01（05_关键Crate）

---

## 1. 【30字核心】

**clap 是 Rust 最流行的命令行解析库，通过声明式 derive 宏定义参数，fd 用它实现所有 CLI 选项的解析和验证，是构建用户友好命令行工具的基础。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### clap 的第一性原理

#### 1. 最基础的定义

**命令行参数 = 用户与程序交互的文本接口**

仅此而已！命令行参数就是用户在终端输入的文本，用来告诉程序"我要你做什么"。

```bash
# fd 的命令行参数示例
fd pattern path --type f --extension rs --hidden

# 分解：
# fd          → 程序名
# pattern     → 位置参数（搜索模式）
# path        → 位置参数（搜索路径）
# --type f    → 选项参数（文件类型）
# --extension rs → 选项参数（扩展名过滤）
# --hidden    → 标志参数（显示隐藏文件）
```

#### 2. 为什么需要 clap？

**核心问题：手动解析命令行参数繁琐且容易出错**

```rust
// 手动解析的痛苦
fn main() {
    let args: Vec<String> = std::env::args().collect();

    // 需要手动处理：
    // 1. 参数位置和顺序
    // 2. 短选项 (-t) 和长选项 (--type)
    // 3. 参数值的类型转换
    // 4. 必需参数 vs 可选参数
    // 5. 默认值
    // 6. 参数冲突和依赖
    // 7. 帮助信息生成
    // 8. 错误提示

    // 每个程序都要写一遍，而且容易出 bug！
}
```

**clap 解决的三大问题：**

1. **声明式定义**：用结构体和属性宏描述参数，代码即文档
2. **自动验证**：类型检查、必需性检查、值范围检查
3. **帮助信息**：自动生成 `--help` 和 `--version` 输出

#### 3. clap 的三层价值

##### 价值1：声明式定义（代码即文档）

用 Rust 结构体描述命令行接口：

```rust
use clap::Parser;

/// 一个简单的文件搜索工具
#[derive(Parser)]
#[command(name = "fd", about = "A simple file finder")]
struct Cli {
    /// 搜索模式
    pattern: String,

    /// 搜索路径
    #[arg(default_value = ".")]
    path: String,

    /// 只搜索文件
    #[arg(short, long)]
    files_only: bool,
}
```

##### 价值2：自动验证（编译期 + 运行期）

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    /// 必需参数 - 不提供会报错
    pattern: String,

    /// 可选参数 - 有默认值
    #[arg(default_value = "10")]
    limit: u32,

    /// 类型自动转换 - 字符串 → u32
    #[arg(short, long)]
    depth: Option<u32>,
}

fn main() {
    let cli = Cli::parse();  // 自动验证，失败则退出并显示错误
}
```

##### 价值3：帮助信息自动生成

```bash
$ fd --help
A simple file finder

Usage: fd [OPTIONS] <PATTERN> [PATH]

Arguments:
  <PATTERN>  搜索模式
  [PATH]     搜索路径 [default: .]

Options:
  -f, --files-only  只搜索文件
  -h, --help        Print help
  -V, --version     Print version
```

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**
```
1. fd 是一个命令行文件搜索工具
   ↓
2. 用户通过命令行参数指定搜索条件
   ↓
3. 需要解析：搜索模式、路径、类型、扩展名、深度等
   ↓
4. 手动解析太繁琐，需要框架
   ↓
5. clap 是 Rust 生态最成熟的选择
   ↓
6. fd 使用 clap derive 模式定义 CLI
   ↓
7. 所有参数都在一个结构体中声明
   ↓
8. 结论：clap 是 fd 用户界面的核心实现
```

**fd 源码中的 CLI 定义（简化版）：**
```rust
use clap::{Parser, ValueEnum};

#[derive(Parser)]
#[command(name = "fd", about = "A simple, fast and user-friendly alternative to find")]
pub struct Opts {
    /// 搜索模式（正则表达式或 glob）
    #[arg(default_value = "")]
    pub pattern: String,

    /// 搜索路径
    #[arg(default_value = ".")]
    pub path: Vec<PathBuf>,

    /// 文件类型过滤
    #[arg(short = 't', long = "type", value_enum)]
    pub file_type: Option<FileType>,

    /// 扩展名过滤
    #[arg(short = 'e', long = "extension")]
    pub extensions: Vec<String>,

    /// 最大搜索深度
    #[arg(short = 'd', long = "max-depth")]
    pub max_depth: Option<usize>,

    /// 显示隐藏文件
    #[arg(short = 'H', long = "hidden")]
    pub hidden: bool,

    /// 跟踪符号链接
    #[arg(short = 'L', long = "follow")]
    pub follow: bool,
}

#[derive(Clone, ValueEnum)]
pub enum FileType {
    File,
    Directory,
    Symlink,
}
```

#### 5. 一句话总结第一性原理

**clap 是命令行参数解析的声明式框架，将繁琐的手动解析转化为类型安全的结构体定义，fd 依赖它实现所有用户交互的入口。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：Parser derive - 自动生成解析器

**通过 `#[derive(Parser)]` 宏，clap 自动为结构体生成命令行解析代码。**

```rust
use clap::Parser;

// 最简单的 CLI 定义
#[derive(Parser)]
struct Cli {
    name: String,  // 位置参数
}

fn main() {
    let cli = Cli::parse();  // 自动解析 std::env::args()
    println!("Hello, {}!", cli.name);
}
```

**Parser trait 的核心方法：**

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    name: String,
}

fn main() {
    // 方法1：parse() - 解析失败时退出程序
    let cli = Cli::parse();

    // 方法2：try_parse() - 解析失败时返回 Result
    let cli = Cli::try_parse();
    match cli {
        Ok(cli) => println!("Name: {}", cli.name),
        Err(e) => eprintln!("Error: {}", e),
    }

    // 方法3：parse_from() - 从指定迭代器解析（用于测试）
    let cli = Cli::parse_from(["myapp", "Alice"]);
}
```

**command 属性 - 定义程序元信息：**

```rust
use clap::Parser;

#[derive(Parser)]
#[command(
    name = "fd",
    version = "8.7.0",
    author = "David Peter",
    about = "A simple, fast and user-friendly alternative to find",
    long_about = "fd is a program to find entries in your filesystem...",
    after_help = "Note: fd uses regular expressions by default."
)]
struct Cli {
    pattern: String,
}
```

**在 fd 源码中的应用：**
```rust
// fd 的主 CLI 结构体
#[derive(Parser)]
#[command(
    name = "fd",
    version,  // 自动从 Cargo.toml 读取
    about = "A simple, fast and user-friendly alternative to 'find'"
)]
pub struct Opts {
    // ... 参数定义
}

fn main() {
    let opts = Opts::parse();
    // 根据 opts 执行搜索
}
```

---

### 核心概念2：参数类型 - positional/flag/option

**clap 支持三种参数类型，对应不同的命令行语法。**

#### 位置参数（Positional）

按位置匹配，不需要 `--` 前缀：

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    /// 第一个位置参数 - 搜索模式
    pattern: String,

    /// 第二个位置参数 - 搜索路径（可选）
    #[arg(default_value = ".")]
    path: String,

    /// 多个位置参数
    #[arg(trailing_var_arg = true)]
    extra_paths: Vec<String>,
}

// 使用：myapp pattern /path /another/path
```

#### 标志参数（Flag）

布尔开关，出现即为 true：

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    /// 显示隐藏文件（-H 或 --hidden）
    #[arg(short = 'H', long)]
    hidden: bool,

    /// 详细输出（-v 或 --verbose）
    #[arg(short, long)]
    verbose: bool,

    /// 可以多次指定的 flag（-v -v -v）
    #[arg(short = 'V', long, action = clap::ArgAction::Count)]
    verbosity: u8,
}

// 使用：myapp -H --verbose -VVV
```

#### 选项参数（Option）

需要值的参数：

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    /// 文件类型（-t file 或 --type=file）
    #[arg(short = 't', long = "type")]
    file_type: Option<String>,

    /// 扩展名过滤（可多次指定）
    #[arg(short, long)]
    extension: Vec<String>,

    /// 最大深度（必需）
    #[arg(short, long)]
    depth: u32,

    /// 带默认值的选项
    #[arg(short, long, default_value = "10")]
    limit: u32,
}

// 使用：myapp -t file -e rs -e toml --depth 5 --limit 100
```

**在 fd 源码中的应用：**
```rust
#[derive(Parser)]
pub struct Opts {
    // 位置参数
    pub pattern: String,
    pub path: Vec<PathBuf>,

    // 标志参数
    #[arg(short = 'H', long)]
    pub hidden: bool,

    #[arg(short = 'I', long)]
    pub no_ignore: bool,

    // 选项参数
    #[arg(short = 't', long = "type")]
    pub file_type: Option<FileType>,

    #[arg(short = 'e', long)]
    pub extensions: Vec<String>,

    #[arg(short = 'd', long)]
    pub max_depth: Option<usize>,
}
```

---

### 核心概念3：参数属性 - short/long/default/value_parser

**`#[arg(...)]` 属性用于配置参数的各种行为。**

#### 短选项和长选项

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    /// 只有短选项（-v）
    #[arg(short)]
    verbose: bool,

    /// 只有长选项（--hidden）
    #[arg(long)]
    hidden: bool,

    /// 短选项和长选项都有（-t 和 --type）
    #[arg(short, long)]
    file_type: Option<String>,

    /// 自定义短选项名（-H 而非 -h）
    #[arg(short = 'H', long)]
    show_hidden: bool,

    /// 自定义长选项名
    #[arg(long = "max-depth")]
    depth: Option<u32>,
}
```

#### 默认值

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    /// 字符串默认值
    #[arg(default_value = ".")]
    path: String,

    /// 数字默认值
    #[arg(short, long, default_value = "10")]
    limit: u32,

    /// 使用函数计算默认值
    #[arg(short, long, default_value_t = default_threads())]
    threads: usize,
}

fn default_threads() -> usize {
    num_cpus::get()
}
```

#### value_parser - 自定义值解析

```rust
use clap::Parser;
use clap::builder::ValueParser;
use std::path::PathBuf;

#[derive(Parser)]
struct Cli {
    /// 自动解析为 PathBuf
    path: PathBuf,

    /// 解析为数字，限制范围
    #[arg(short, long, value_parser = clap::value_parser!(u32).range(1..100))]
    depth: u32,

    /// 自定义解析函数
    #[arg(short, long, value_parser = parse_size)]
    size: u64,
}

fn parse_size(s: &str) -> Result<u64, String> {
    // 支持 "10K", "5M", "1G" 格式
    let s = s.to_uppercase();
    if let Some(n) = s.strip_suffix('K') {
        n.parse::<u64>().map(|n| n * 1024).map_err(|e| e.to_string())
    } else if let Some(n) = s.strip_suffix('M') {
        n.parse::<u64>().map(|n| n * 1024 * 1024).map_err(|e| e.to_string())
    } else {
        s.parse().map_err(|e: std::num::ParseIntError| e.to_string())
    }
}
```

---

### 扩展概念4：Subcommand 子命令

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "cargo", about = "Rust package manager")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// 创建新项目
    New {
        /// 项目名称
        name: String,
        /// 使用库模板
        #[arg(long)]
        lib: bool,
    },
    /// 构建项目
    Build {
        /// 发布模式
        #[arg(long)]
        release: bool,
    },
    /// 运行项目
    Run {
        /// 传递给程序的参数
        #[arg(trailing_var_arg = true)]
        args: Vec<String>,
    },
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::New { name, lib } => {
            println!("Creating project: {}, lib: {}", name, lib);
        }
        Commands::Build { release } => {
            println!("Building, release: {}", release);
        }
        Commands::Run { args } => {
            println!("Running with args: {:?}", args);
        }
    }
}
```

---

### 扩展概念5：ValueEnum 枚举值

```rust
use clap::{Parser, ValueEnum};

#[derive(Parser)]
struct Cli {
    /// 文件类型
    #[arg(short = 't', long = "type", value_enum)]
    file_type: Option<FileType>,

    /// 输出格式
    #[arg(long, value_enum, default_value = "default")]
    format: OutputFormat,
}

#[derive(Clone, ValueEnum)]
enum FileType {
    /// 普通文件
    File,
    /// 目录
    Directory,
    /// 符号链接
    Symlink,
    /// 可执行文件
    Executable,
}

#[derive(Clone, ValueEnum, Default)]
enum OutputFormat {
    #[default]
    Default,
    Json,
    Null,  // 用 \0 分隔
}

// 使用：myapp -t file --format json
// 可用值会自动显示在帮助信息中
```

**在 fd 源码中的应用：**
```rust
#[derive(Clone, ValueEnum)]
pub enum FileType {
    #[value(alias = "f")]
    File,
    #[value(alias = "d")]
    Directory,
    #[value(alias = "l")]
    Symlink,
    #[value(alias = "x")]
    Executable,
    #[value(alias = "e")]
    Empty,
    #[value(alias = "s")]
    Socket,
    #[value(alias = "p")]
    Pipe,
}

// 使用：fd -t f（或 fd -t file）
```

---

### 扩展概念6：参数验证与转换

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    /// 端口号（1-65535）
    #[arg(short, long, value_parser = clap::value_parser!(u16).range(1..))]
    port: u16,

    /// 文件路径（必须存在）
    #[arg(short, long, value_parser = validate_file_exists)]
    file: std::path::PathBuf,

    /// 正则表达式
    #[arg(value_parser = validate_regex)]
    pattern: String,
}

fn validate_file_exists(s: &str) -> Result<std::path::PathBuf, String> {
    let path = std::path::PathBuf::from(s);
    if path.exists() {
        Ok(path)
    } else {
        Err(format!("File does not exist: {}", s))
    }
}

fn validate_regex(s: &str) -> Result<String, String> {
    regex::Regex::new(s)
        .map(|_| s.to_string())
        .map_err(|e| format!("Invalid regex: {}", e))
}
```

---

### 扩展概念7：帮助信息定制

```rust
use clap::Parser;

#[derive(Parser)]
#[command(
    name = "fd",
    about = "A simple, fast and user-friendly alternative to find",
    long_about = "fd is a program to find entries in your filesystem.\n\n\
                  It is a simple, fast and user-friendly alternative to 'find'.",
    after_help = "Examples:\n  fd pattern\n  fd -e rs\n  fd -t f -e py",
    help_template = "{name} {version}\n{author}\n\n{about}\n\n{usage}\n\n{all-args}"
)]
struct Cli {
    /// 搜索模式
    ///
    /// 支持正则表达式（默认）或 glob 模式（使用 -g 选项）
    #[arg(help = "The search pattern", long_help = "The search pattern (regex by default)")]
    pattern: String,

    /// 隐藏参数（不显示在帮助中）
    #[arg(long, hide = true)]
    debug: bool,

    /// 参数分组
    #[arg(short, long, help_heading = "Search Options")]
    hidden: bool,

    #[arg(short, long, help_heading = "Search Options")]
    no_ignore: bool,

    #[arg(short, long, help_heading = "Output Options")]
    list_details: bool,
}
```

---

### 扩展概念8：参数组与冲突

```rust
use clap::{Parser, ArgGroup};

#[derive(Parser)]
#[command(group(
    ArgGroup::new("color")
        .args(["color_always", "color_never", "color_auto"])
))]
struct Cli {
    /// 总是使用颜色
    #[arg(long = "color-always")]
    color_always: bool,

    /// 从不使用颜色
    #[arg(long = "color-never")]
    color_never: bool,

    /// 自动检测颜色支持
    #[arg(long = "color-auto")]
    color_auto: bool,

    /// 互斥参数（不能同时使用）
    #[arg(short, long, conflicts_with = "glob")]
    regex: bool,

    #[arg(short, long)]
    glob: bool,

    /// 依赖参数（使用 a 必须同时使用 b）
    #[arg(short, long, requires = "output")]
    json: bool,

    #[arg(short, long)]
    output: Option<String>,
}
```

---

## 4. 【最小可用】

掌握以下内容，就能开始阅读 fd 源码的 CLI 定义：

### 4.1 基本 Parser derive

```rust
use clap::Parser;

#[derive(Parser)]
#[command(name = "myapp", about = "My application")]
struct Cli {
    /// 位置参数（必需）
    name: String,

    /// 位置参数（可选，有默认值）
    #[arg(default_value = ".")]
    path: String,
}

fn main() {
    let cli = Cli::parse();
    println!("Name: {}, Path: {}", cli.name, cli.path);
}
```

### 4.2 短选项和长选项

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    /// 短选项 -v，长选项 --verbose
    #[arg(short, long)]
    verbose: bool,

    /// 自定义短选项 -H
    #[arg(short = 'H', long)]
    hidden: bool,

    /// 带值的选项
    #[arg(short, long)]
    output: Option<String>,
}
```

### 4.3 必需参数与可选参数

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    /// 必需参数（String 类型）
    required: String,

    /// 可选参数（Option<T> 类型）
    #[arg(short, long)]
    optional: Option<String>,

    /// 带默认值的参数
    #[arg(short, long, default_value = "10")]
    limit: u32,

    /// 可多次指定的参数
    #[arg(short, long)]
    extensions: Vec<String>,
}
```

### 4.4 ValueEnum 枚举

```rust
use clap::{Parser, ValueEnum};

#[derive(Parser)]
struct Cli {
    #[arg(short = 't', long, value_enum)]
    file_type: Option<FileType>,
}

#[derive(Clone, ValueEnum)]
enum FileType {
    File,
    Directory,
    Symlink,
}
```

### 4.5 运行和测试

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    pattern: String,
}

fn main() {
    // 正常运行
    let cli = Cli::parse();

    // 测试时使用
    let cli = Cli::parse_from(["myapp", "test_pattern"]);
    assert_eq!(cli.pattern, "test_pattern");
}
```

**这些知识足以：**
- 理解 fd 源码中的 CLI 定义
- 为自己的 CLI 工具定义参数
- 阅读使用 clap 的其他 Rust 项目

---

## 5. 【1个类比】

### 用 Node.js commander.js 理解 Rust clap

#### 类比1：Parser ≈ program

**Rust clap:**
```rust
use clap::Parser;

#[derive(Parser)]
#[command(name = "myapp", version = "1.0.0", about = "My application")]
struct Cli {
    name: String,
}

fn main() {
    let cli = Cli::parse();
}
```

**Node.js commander:**
```javascript
const { program } = require('commander');

program
  .name('myapp')
  .version('1.0.0')
  .description('My application')
  .argument('<name>')
  .parse();

const name = program.args[0];
```

---

#### 类比2：#[arg(short, long)] ≈ .option()

**Rust clap:**
```rust
#[derive(Parser)]
struct Cli {
    #[arg(short, long)]
    verbose: bool,

    #[arg(short = 't', long = "type")]
    file_type: Option<String>,

    #[arg(short, long, default_value = "10")]
    limit: u32,
}
```

**Node.js commander:**
```javascript
program
  .option('-v, --verbose', 'verbose output')
  .option('-t, --type <type>', 'file type')
  .option('-l, --limit <number>', 'limit', '10')
  .parse();
```

---

#### 类比3：位置参数 ≈ .argument()

**Rust clap:**
```rust
#[derive(Parser)]
struct Cli {
    /// 必需的位置参数
    pattern: String,

    /// 可选的位置参数
    #[arg(default_value = ".")]
    path: String,

    /// 多个位置参数
    extra: Vec<String>,
}
```

**Node.js commander:**
```javascript
program
  .argument('<pattern>', 'search pattern')
  .argument('[path]', 'search path', '.')
  .argument('[extra...]', 'extra paths')
  .parse();
```

---

#### 类比4：Subcommand ≈ .command()

**Rust clap:**
```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Add { name: String },
    Remove { name: String },
}
```

**Node.js commander:**
```javascript
program
  .command('add <name>')
  .description('Add item')
  .action((name) => console.log('Adding:', name));

program
  .command('remove <name>')
  .description('Remove item')
  .action((name) => console.log('Removing:', name));
```

---

#### 类比5：ValueEnum ≈ .choices()

**Rust clap:**
```rust
use clap::{Parser, ValueEnum};

#[derive(Clone, ValueEnum)]
enum Format {
    Json,
    Yaml,
    Toml,
}

#[derive(Parser)]
struct Cli {
    #[arg(short, long, value_enum)]
    format: Format,
}
```

**Node.js commander:**
```javascript
program
  .option('-f, --format <type>', 'output format')
  .choices(['json', 'yaml', 'toml'])
  .parse();
```

---

### 类比总结表

| 功能 | Rust clap | Node.js commander |
|------|-----------|-------------------|
| 程序定义 | `#[derive(Parser)]` | `program` |
| 程序名 | `#[command(name = "x")]` | `.name("x")` |
| 版本号 | `#[command(version)]` | `.version("1.0")` |
| 描述 | `#[command(about)]` | `.description()` |
| 位置参数 | `name: String` | `.argument('<name>')` |
| 可选参数 | `Option<String>` | `.argument('[name]')` |
| 选项 | `#[arg(short, long)]` | `.option('-s, --short')` |
| 默认值 | `default_value = "x"` | 第三个参数 |
| 子命令 | `#[command(subcommand)]` | `.command()` |
| 枚举值 | `#[derive(ValueEnum)]` | `.choices([])` |
| 解析 | `Cli::parse()` | `.parse()` |

**关键差异：**

1. **类型系统**：
   - clap 使用 Rust 类型系统，编译期检查
   - commander 运行时检查

2. **声明方式**：
   - clap 使用结构体 + 属性宏（声明式）
   - commander 使用链式调用（命令式）

3. **验证**：
   - clap 自动验证类型，可自定义 value_parser
   - commander 需要手动验证

4. **帮助信息**：
   - clap 从文档注释 `///` 自动生成
   - commander 需要手动指定描述

---

## 6. 【反直觉点】

### 误区1：Option<T> 就是可选参数

**错误观点：** "字段类型是 `Option<T>` 就表示参数是可选的。"

**为什么错？**
- `Option<T>` 确实表示值可以不存在
- 但"可选"还涉及是否有默认值、是否可以省略
- 有些情况下 `Option<T>` 仍然是"必需"的

**为什么人们容易这样错？**
- Rust 的 Option 语义是"可能有值"
- 直觉上"可选参数"就是"可能有值的参数"
- 没有区分"参数是否必须提供"和"值是否存在"

**正确理解：**
```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    // Option<T> 类型 - 参数可选，不提供时为 None
    #[arg(short, long)]
    optional: Option<String>,  // -o value 或不提供

    // 有默认值 - 参数可选，不提供时使用默认值
    #[arg(short, long, default_value = ".")]
    path: String,  // 总是有值

    // required = true + Option<T> - 参数必须提供，但可以显式传空
    // （这种组合不常见，但存在）

    // Vec<T> - 参数可多次提供，不提供时为空 Vec
    #[arg(short, long)]
    extensions: Vec<String>,  // 总是有值（可能为空）
}

// 真正的"可选"语义：
// 1. Option<T> - 可能没有值
// 2. 有 default_value - 总有值，但可以不提供参数
// 3. Vec<T> - 总有值（可能为空），可以不提供参数
```

---

### 误区2：布尔 flag 和 Option<bool> 是一样的

**错误观点：** "`verbose: bool` 和 `verbose: Option<bool>` 效果一样。"

**为什么错？**
- `bool` 类型的 flag：出现即为 true，不出现为 false
- `Option<bool>` 需要显式传值：`--verbose true` 或 `--verbose false`

**为什么人们容易这样错？**
- 其他语言（如 Python argparse）的布尔参数可以接受值
- 没有注意 clap 对 `bool` 的特殊处理

**正确理解：**
```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    // bool - 标志参数，出现即为 true
    #[arg(short, long)]
    verbose: bool,
    // 使用：myapp --verbose（true）或 myapp（false）

    // Option<bool> - 选项参数，需要传值
    #[arg(long)]
    color: Option<bool>,
    // 使用：myapp --color true 或 --color false 或不提供

    // 如果想要三态（true/false/auto），用枚举
    #[arg(long, value_enum)]
    color_mode: Option<ColorMode>,
}

#[derive(Clone, clap::ValueEnum)]
enum ColorMode {
    Always,
    Never,
    Auto,
}
```

---

### 误区3：Vec<T> 参数只能用一次

**错误观点：** "`extensions: Vec<String>` 意味着一次提供多个值，如 `--ext rs,toml`。"

**为什么错？**
- clap 的 `Vec<T>` 默认行为是：可以**多次提供**同一选项
- 每次提供添加一个值到 Vec 中
- 不是逗号分隔的单次提供

**为什么人们容易这样错？**
- 很多 CLI 工具使用逗号分隔
- 直觉上 Vec 就是"多个值一起提供"

**正确理解：**
```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    // 多次提供选项
    #[arg(short, long)]
    extensions: Vec<String>,
    // 使用：myapp -e rs -e toml -e py
    // 或：myapp --extension rs --extension toml

    // 如果想要逗号分隔，需要自定义解析
    #[arg(short, long, value_delimiter = ',')]
    tags: Vec<String>,
    // 使用：myapp -t tag1,tag2,tag3

    // 位置参数的多值
    #[arg(trailing_var_arg = true)]
    files: Vec<String>,
    // 使用：myapp file1 file2 file3
}

fn main() {
    // 测试多次提供
    let cli = Cli::parse_from(["app", "-e", "rs", "-e", "toml"]);
    assert_eq!(cli.extensions, vec!["rs", "toml"]);

    // 测试逗号分隔
    let cli = Cli::parse_from(["app", "-t", "a,b,c"]);
    assert_eq!(cli.tags, vec!["a", "b", "c"]);
}
```

**fd 的做法：**
```rust
// fd 的扩展名参数可以多次指定
// fd -e rs -e toml pattern
#[arg(short = 'e', long = "extension")]
pub extensions: Vec<String>,
```

---

## 7. 【实战代码】

```rust
use clap::{Parser, Subcommand, ValueEnum};
use std::path::PathBuf;

// ===== 场景1：基本参数定义 =====

/// 一个简单的文件搜索工具（类似 fd）
#[derive(Parser, Debug)]
#[command(
    name = "mini-fd",
    version = "1.0.0",
    about = "A minimal fd-like file finder",
    long_about = "mini-fd is a simple, fast file finder.\n\n\
                  It searches for entries in your filesystem."
)]
struct Cli {
    /// 搜索模式（正则表达式）
    #[arg(default_value = "")]
    pattern: String,

    /// 搜索路径
    #[arg(default_value = ".")]
    path: PathBuf,

    // ===== 搜索选项 =====

    /// 文件类型过滤
    #[arg(short = 't', long = "type", value_enum, help_heading = "Filter Options")]
    file_type: Option<FileType>,

    /// 扩展名过滤（可多次指定）
    #[arg(short = 'e', long = "extension", help_heading = "Filter Options")]
    extensions: Vec<String>,

    /// 最大搜索深度
    #[arg(short = 'd', long = "max-depth", help_heading = "Filter Options")]
    max_depth: Option<usize>,

    /// 显示隐藏文件
    #[arg(short = 'H', long = "hidden", help_heading = "Filter Options")]
    hidden: bool,

    /// 跟踪符号链接
    #[arg(short = 'L', long = "follow", help_heading = "Filter Options")]
    follow: bool,

    // ===== 输出选项 =====

    /// 输出格式
    #[arg(long, value_enum, default_value = "default", help_heading = "Output Options")]
    format: OutputFormat,

    /// 只显示文件名
    #[arg(long = "name-only", help_heading = "Output Options")]
    name_only: bool,

    /// 详细输出
    #[arg(short, long, help_heading = "Output Options")]
    verbose: bool,

    /// 限制输出数量
    #[arg(short = 'n', long, help_heading = "Output Options")]
    limit: Option<usize>,
}

#[derive(Clone, Debug, ValueEnum)]
enum FileType {
    /// 普通文件
    #[value(alias = "f")]
    File,
    /// 目录
    #[value(alias = "d")]
    Directory,
    /// 符号链接
    #[value(alias = "l")]
    Symlink,
}

#[derive(Clone, Debug, ValueEnum, Default)]
enum OutputFormat {
    #[default]
    Default,
    Json,
    /// 用 null 字符分隔
    Null,
}

fn main() {
    println!("===== 场景1：基本参数解析 =====\n");

    // 模拟命令行参数
    let cli = Cli::parse_from([
        "mini-fd",
        "*.rs",           // pattern
        "./src",          // path
        "-t", "file",     // file type
        "-e", "rs",       // extension
        "-e", "toml",     // another extension
        "-d", "3",        // max depth
        "-H",             // hidden
        "--format", "json",
        "-v",
    ]);

    println!("解析结果：");
    println!("  Pattern: {}", cli.pattern);
    println!("  Path: {:?}", cli.path);
    println!("  File Type: {:?}", cli.file_type);
    println!("  Extensions: {:?}", cli.extensions);
    println!("  Max Depth: {:?}", cli.max_depth);
    println!("  Hidden: {}", cli.hidden);
    println!("  Follow: {}", cli.follow);
    println!("  Format: {:?}", cli.format);
    println!("  Verbose: {}", cli.verbose);

    // ===== 场景2：帮助信息 =====
    println!("\n===== 场景2：帮助信息 =====\n");

    // 获取帮助信息（不退出程序）
    let help = Cli::command().render_help();
    println!("{}", help);

    // ===== 场景3：错误处理 =====
    println!("\n===== 场景3：错误处理 =====\n");

    // 使用 try_parse_from 处理错误
    let result = Cli::try_parse_from(["mini-fd", "--type", "invalid"]);
    match result {
        Ok(cli) => println!("解析成功: {:?}", cli),
        Err(e) => println!("解析错误:\n{}", e),
    }

    // ===== 场景4：参数验证 =====
    println!("\n===== 场景4：参数验证 =====\n");

    demo_validation();

    // ===== 场景5：子命令 =====
    println!("\n===== 场景5：子命令 =====\n");

    demo_subcommand();

    // ===== 场景6：模拟 fd 搜索 =====
    println!("\n===== 场景6：模拟搜索 =====\n");

    simulate_search(&cli);

    println!("\n===== 所有场景演示完毕 =====");
}

// 场景4：参数验证示例
fn demo_validation() {
    use clap::Parser;

    #[derive(Parser, Debug)]
    struct ValidatedCli {
        /// 端口号（1-65535）
        #[arg(short, long, value_parser = clap::value_parser!(u16).range(1..))]
        port: u16,

        /// 搜索深度（1-100）
        #[arg(short, long, value_parser = clap::value_parser!(u32).range(1..=100))]
        depth: u32,

        /// 文件大小（支持 K/M/G 后缀）
        #[arg(short, long, value_parser = parse_size)]
        size: Option<u64>,
    }

    fn parse_size(s: &str) -> Result<u64, String> {
        let s = s.to_uppercase();
        let (num, multiplier) = if let Some(n) = s.strip_suffix('G') {
            (n, 1024 * 1024 * 1024)
        } else if let Some(n) = s.strip_suffix('M') {
            (n, 1024 * 1024)
        } else if let Some(n) = s.strip_suffix('K') {
            (n, 1024)
        } else {
            (s.as_str(), 1)
        };

        num.parse::<u64>()
            .map(|n| n * multiplier)
            .map_err(|_| format!("Invalid size: {}", s))
    }

    // 有效参数
    let cli = ValidatedCli::parse_from(["app", "-p", "8080", "-d", "10", "-s", "5M"]);
    println!("有效参数:");
    println!("  Port: {}", cli.port);
    println!("  Depth: {}", cli.depth);
    println!("  Size: {:?} bytes", cli.size);

    // 无效端口
    let result = ValidatedCli::try_parse_from(["app", "-p", "0", "-d", "10"]);
    if let Err(e) = result {
        println!("\n无效端口错误: {}", e.kind());
    }

    // 无效深度
    let result = ValidatedCli::try_parse_from(["app", "-p", "8080", "-d", "999"]);
    if let Err(e) = result {
        println!("无效深度错误: {}", e.kind());
    }
}

// 场景5：子命令示例
fn demo_subcommand() {
    use clap::{Parser, Subcommand};

    #[derive(Parser, Debug)]
    #[command(name = "cargo-like")]
    struct CargoCli {
        #[command(subcommand)]
        command: CargoCommand,
    }

    #[derive(Subcommand, Debug)]
    enum CargoCommand {
        /// 创建新项目
        New {
            /// 项目名称
            name: String,
            /// 使用库模板
            #[arg(long)]
            lib: bool,
        },
        /// 构建项目
        Build {
            /// 发布模式
            #[arg(long)]
            release: bool,
            /// 目标平台
            #[arg(long)]
            target: Option<String>,
        },
        /// 运行测试
        Test {
            /// 测试名称过滤
            name: Option<String>,
        },
    }

    // 模拟不同的子命令
    let commands = [
        vec!["cargo", "new", "my-project", "--lib"],
        vec!["cargo", "build", "--release"],
        vec!["cargo", "test", "integration"],
    ];

    for args in commands {
        let cli = CargoCli::parse_from(&args);
        println!("命令: {:?}", args);
        match cli.command {
            CargoCommand::New { name, lib } => {
                println!("  → 创建项目 '{}', lib={}", name, lib);
            }
            CargoCommand::Build { release, target } => {
                println!("  → 构建项目, release={}, target={:?}", release, target);
            }
            CargoCommand::Test { name } => {
                println!("  → 运行测试, filter={:?}", name);
            }
        }
        println!();
    }
}

// 场景6：模拟搜索
fn simulate_search(cli: &Cli) {
    println!("搜索配置：");
    println!("  模式: '{}'", cli.pattern);
    println!("  路径: {:?}", cli.path);

    if let Some(ref ft) = cli.file_type {
        println!("  类型过滤: {:?}", ft);
    }

    if !cli.extensions.is_empty() {
        println!("  扩展名: {:?}", cli.extensions);
    }

    if let Some(depth) = cli.max_depth {
        println!("  最大深度: {}", depth);
    }

    println!("  显示隐藏: {}", cli.hidden);
    println!("  跟踪链接: {}", cli.follow);

    // 模拟搜索结果
    let mock_results = vec![
        "./src/main.rs",
        "./src/lib.rs",
        "./src/cli.rs",
    ];

    println!("\n模拟搜索结果：");
    for (i, result) in mock_results.iter().enumerate() {
        if let Some(limit) = cli.limit {
            if i >= limit {
                println!("  ... (已达到限制 {})", limit);
                break;
            }
        }

        match cli.format {
            OutputFormat::Default => {
                if cli.name_only {
                    println!("  {}", result.split('/').last().unwrap());
                } else {
                    println!("  {}", result);
                }
            }
            OutputFormat::Json => {
                println!("  {{\"path\": \"{}\"}}", result);
            }
            OutputFormat::Null => {
                print!("{}\0", result);
            }
        }
    }
}
```

**运行输出示例：**
```
===== 场景1：基本参数解析 =====

解析结果：
  Pattern: *.rs
  Path: "./src"
  File Type: Some(File)
  Extensions: ["rs", "toml"]
  Max Depth: Some(3)
  Hidden: true
  Follow: false
  Format: Json
  Verbose: true

===== 场景2：帮助信息 =====

A minimal fd-like file finder

Usage: mini-fd [OPTIONS] [PATTERN] [PATH]

Arguments:
  [PATTERN]  搜索模式（正则表达式） [default: ]
  [PATH]     搜索路径 [default: .]

Filter Options:
  -t, --type <FILE_TYPE>       文件类型过滤 [possible values: file, directory, symlink]
  -e, --extension <EXTENSIONS> 扩展名过滤（可多次指定）
  -d, --max-depth <MAX_DEPTH>  最大搜索深度
  -H, --hidden                 显示隐藏文件
  -L, --follow                 跟踪符号链接

Output Options:
      --format <FORMAT>        输出格式 [default: default] [possible values: default, json, null]
      --name-only              只显示文件名
  -v, --verbose                详细输出
  -n, --limit <LIMIT>          限制输出数量

Options:
  -h, --help     Print help
  -V, --version  Print version

===== 场景3：错误处理 =====

解析错误:
error: invalid value 'invalid' for '--type <FILE_TYPE>'
  [possible values: file, directory, symlink]

===== 场景4：参数验证 =====

有效参数:
  Port: 8080
  Depth: 10
  Size: Some(5242880) bytes

无效端口错误: ValueValidation
无效深度错误: ValueValidation

===== 场景5：子命令 =====

命令: ["cargo", "new", "my-project", "--lib"]
  → 创建项目 'my-project', lib=true

命令: ["cargo", "build", "--release"]
  → 构建项目, release=true, target=None

命令: ["cargo", "test", "integration"]
  → 运行测试, filter=Some("integration")

===== 场景6：模拟搜索 =====

搜索配置：
  模式: '*.rs'
  路径: "./src"
  类型过滤: File
  扩展名: ["rs", "toml"]
  最大深度: 3
  显示隐藏: true
  跟踪链接: false

模拟搜索结果：
  {"path": "./src/main.rs"}
  {"path": "./src/lib.rs"}
  {"path": "./src/cli.rs"}

===== 所有场景演示完毕 =====
```

---

## 8. 【面试必问】

### 问题1："clap 的 derive 模式和 builder 模式有什么区别？什么时候用哪个？"

**普通回答（不出彩）：**
"derive 模式用宏自动生成，builder 模式手动构建。derive 更简洁。"

**出彩回答（推荐）：**

> **clap 提供两种 API 风格，各有适用场景：**
>
> 1. **Derive 模式（推荐）**
>    ```rust
>    #[derive(Parser)]
>    struct Cli {
>        #[arg(short, long)]
>        verbose: bool,
>    }
>    ```
>    - 优点：声明式、类型安全、代码即文档、IDE 支持好
>    - 缺点：编译时间略长、动态配置不灵活
>    - 适用：大多数 CLI 工具
>
> 2. **Builder 模式**
>    ```rust
>    let matches = Command::new("myapp")
>        .arg(Arg::new("verbose")
>            .short('v')
>            .long("verbose")
>            .action(ArgAction::SetTrue))
>        .get_matches();
>    ```
>    - 优点：运行时动态构建、完全控制
>    - 缺点：代码冗长、类型不安全
>    - 适用：参数结构需要动态决定的场景
>
> **选择建议：**
> - 默认使用 derive 模式（95% 的情况）
> - 只有当参数结构需要运行时决定时才用 builder
> - 可以混合使用：derive 为主，builder 补充动态部分
>
> **fd 的做法**：使用 derive 模式，因为 CLI 结构是静态的，derive 提供更好的类型安全和可维护性。

**为什么这个回答出彩？**
1. 对比了两种模式的具体代码
2. 分析了各自的优缺点
3. 给出了明确的选择建议
4. 联系实际项目说明应用

---

### 问题2："如何实现自定义参数验证？"

**普通回答（不出彩）：**
"用 value_parser 属性指定验证函数。"

**出彩回答（推荐）：**

> **clap 提供多种自定义验证方式：**
>
> 1. **value_parser 函数**
>    ```rust
>    #[arg(value_parser = validate_port)]
>    port: u16,
>
>    fn validate_port(s: &str) -> Result<u16, String> {
>        let port: u16 = s.parse().map_err(|_| "Invalid number")?;
>        if port == 0 {
>            Err("Port cannot be 0".to_string())
>        } else {
>            Ok(port)
>        }
>    }
>    ```
>
> 2. **范围验证（内置）**
>    ```rust
>    #[arg(value_parser = clap::value_parser!(u16).range(1..=65535))]
>    port: u16,
>    ```
>
> 3. **验证后处理（在 main 中）**
>    ```rust
>    fn main() {
>        let cli = Cli::parse();
>
>        // 复杂的跨字段验证
>        if cli.min > cli.max {
>            eprintln!("Error: min must be <= max");
>            std::process::exit(1);
>        }
>    }
>    ```
>
> 4. **实现 FromStr trait**
>    ```rust
>    struct Size(u64);
>
>    impl std::str::FromStr for Size {
>        type Err = String;
>        fn from_str(s: &str) -> Result<Self, Self::Err> {
>            // 解析 "10K", "5M" 等格式
>            Ok(Size(parse_size(s)?))
>        }
>    }
>    ```
>
> **最佳实践：**
> - 简单验证：用 value_parser 范围
> - 复杂转换：用自定义函数
> - 跨字段验证：在 main 中处理
> - 可复用类型：实现 FromStr

**为什么这个回答出彩？**
1. 提供了多种验证方式
2. 每种方式都有代码示例
3. 给出了选择建议
4. 覆盖了不同复杂度的场景

---

## 9. 【化骨绵掌】

### 卡片1：clap 概述与安装

**一句话：** clap 是 Rust 最流行的命令行解析库，使用 derive 宏声明式定义参数。

**安装：**
```toml
# Cargo.toml
[dependencies]
clap = { version = "4", features = ["derive"] }
```

**最小示例：**
```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    name: String,
}

fn main() {
    let cli = Cli::parse();
    println!("Hello, {}!", cli.name);
}
```

**应用：** fd 使用 clap 4.x derive 模式定义所有命令行参数。

---

### 卡片2：Parser derive 基础

**一句话：** `#[derive(Parser)]` 自动为结构体生成命令行解析代码。

**基本用法：**
```rust
#[derive(Parser)]
#[command(name = "myapp", about = "Description")]
struct Cli {
    /// 文档注释自动成为帮助信息
    name: String,
}

let cli = Cli::parse();  // 解析 std::env::args()
```

**常用方法：**
- `parse()` - 解析，失败则退出
- `try_parse()` - 解析，失败返回 Result
- `parse_from(iter)` - 从指定迭代器解析

**应用：** fd 的 `Opts` 结构体使用 `#[derive(Parser)]`。

---

### 卡片3：短选项与长选项

**一句话：** `#[arg(short, long)]` 自动生成 `-x` 和 `--xxx` 形式的选项。

**示例：**
```rust
#[derive(Parser)]
struct Cli {
    #[arg(short, long)]        // -v, --verbose
    verbose: bool,

    #[arg(short = 'H', long)]  // -H, --hidden
    hidden: bool,

    #[arg(long = "max-depth")] // --max-depth
    depth: Option<u32>,
}
```

**命名规则：**
- `short` - 使用字段名首字母
- `long` - 使用字段名（下划线变连字符）
- 可以自定义：`short = 'x'`, `long = "xxx"`

**应用：** fd 的 `-H/--hidden`, `-t/--type` 等。

---

### 卡片4：位置参数

**一句话：** 没有 `short`/`long` 属性的字段成为位置参数。

**示例：**
```rust
#[derive(Parser)]
struct Cli {
    /// 第一个位置参数（必需）
    pattern: String,

    /// 第二个位置参数（可选，有默认值）
    #[arg(default_value = ".")]
    path: String,

    /// 多个位置参数
    #[arg(trailing_var_arg = true)]
    extra: Vec<String>,
}
// 使用：myapp pattern /path extra1 extra2
```

**应用：** fd 的 `pattern` 和 `path` 参数。

---

### 卡片5：默认值与必需性

**一句话：** 类型决定必需性：`String` 必需，`Option<T>` 可选，`default_value` 提供默认。

**规则：**
```rust
#[derive(Parser)]
struct Cli {
    required: String,           // 必需，不提供报错

    #[arg(short)]
    optional: Option<String>,   // 可选，不提供为 None

    #[arg(default_value = ".")]
    with_default: String,       // 可选，不提供使用默认值

    #[arg(short)]
    multi: Vec<String>,         // 可选，不提供为空 Vec
}
```

**应用：** fd 的 `path` 默认为 `.`。

---

### 卡片6：参数类型转换

**一句话：** clap 自动将字符串转换为目标类型，支持自定义 value_parser。

**内置转换：**
```rust
#[derive(Parser)]
struct Cli {
    #[arg(short)]
    count: u32,        // 自动 parse::<u32>()

    #[arg(short)]
    path: PathBuf,     // 自动转 PathBuf
}
```

**自定义转换：**
```rust
#[arg(value_parser = parse_size)]
size: u64,

fn parse_size(s: &str) -> Result<u64, String> {
    // 支持 "10K", "5M" 格式
    // ...
}
```

**应用：** fd 的 `--size` 参数支持 `+1M`, `-500K` 格式。

---

### 卡片7：布尔 flag

**一句话：** `bool` 类型是特殊的 flag，出现即为 true，不需要值。

**示例：**
```rust
#[derive(Parser)]
struct Cli {
    #[arg(short, long)]
    verbose: bool,      // --verbose（无值）→ true

    #[arg(short, long, action = clap::ArgAction::Count)]
    debug: u8,          // -ddd → 3
}
```

**注意：**
- `bool` 不需要传值
- `Option<bool>` 需要传值（`--flag true`）
- 用 `ArgAction::Count` 实现计数 flag

**应用：** fd 的 `-H/--hidden`, `-I/--no-ignore`。

---

### 卡片8：Vec 多值参数

**一句话：** `Vec<T>` 类型可以多次指定同一选项，或使用分隔符。

**多次指定：**
```rust
#[arg(short, long)]
extensions: Vec<String>,
// 使用：-e rs -e toml
```

**分隔符：**
```rust
#[arg(short, long, value_delimiter = ',')]
tags: Vec<String>,
// 使用：-t a,b,c
```

**应用：** fd 的 `-e/--extension` 可多次指定。

---

### 卡片9：子命令

**一句话：** 使用 `#[command(subcommand)]` 和 `enum` 定义子命令。

**示例：**
```rust
#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Add { name: String },
    Remove { name: String },
}
// 使用：myapp add item / myapp remove item
```

**应用：** fd 没有子命令，但 cargo、git 等工具广泛使用。

---

### 卡片10：fd CLI 结构分析

**一句话：** fd 使用 clap derive 定义了丰富的搜索和输出选项。

**fd 核心参数：**
```rust
#[derive(Parser)]
pub struct Opts {
    // 位置参数
    pub pattern: String,
    pub path: Vec<PathBuf>,

    // 搜索选项
    #[arg(short = 't', long, value_enum)]
    pub file_type: Option<FileType>,

    #[arg(short = 'e', long)]
    pub extensions: Vec<String>,

    #[arg(short = 'd', long)]
    pub max_depth: Option<usize>,

    #[arg(short = 'H', long)]
    pub hidden: bool,

    // 输出选项
    #[arg(short = 'l', long)]
    pub list_details: bool,

    #[arg(short = 'x', long)]
    pub exec: Option<String>,
}
```

**关键点：**
- 使用 ValueEnum 限制文件类型
- Vec 支持多扩展名
- Option 实现可选参数
- bool 实现开关

---

## 10. 【一句话总结】

**clap 是 Rust 声明式命令行解析库，通过 derive 宏将结构体字段映射为命令行参数，fd 用它定义 pattern、path、--type、--extension、--hidden 等所有 CLI 选项，实现类型安全、用户友好的文件搜索接口。**

---

## 附录

### 学习检查清单

- [ ] 能用 `#[derive(Parser)]` 定义基本 CLI
- [ ] 理解位置参数、flag、option 三种类型
- [ ] 能用 `#[arg(short, long)]` 定义选项
- [ ] 理解 `Option<T>`、`Vec<T>`、默认值的区别
- [ ] 能用 `ValueEnum` 定义枚举参数
- [ ] 能用 `value_parser` 自定义验证
- [ ] 理解 fd 的 CLI 结构

### 下一步学习

1. **02_regex正则表达式**：fd 的模式匹配引擎
2. **03_ignore文件过滤**：fd 的目录遍历实现
3. **fd 源码 cli.rs**：实际的参数定义
4. **fd 源码 main.rs**：参数如何被使用

### 快速参考

```rust
// ===== 基本结构 =====
#[derive(Parser)]
#[command(name = "app", about = "description")]
struct Cli { ... }

// ===== 参数类型 =====
name: String,                    // 位置参数（必需）
#[arg(default_value = ".")]
path: String,                    // 位置参数（有默认值）
#[arg(short, long)]
flag: bool,                      // 标志（-f, --flag）
#[arg(short, long)]
option: Option<String>,          // 选项（-o val）
#[arg(short, long)]
multi: Vec<String>,              // 多值（-m a -m b）

// ===== 常用属性 =====
#[arg(short)]                    // 短选项 -x
#[arg(long)]                     // 长选项 --xxx
#[arg(short = 'H', long)]        // 自定义短选项
#[arg(default_value = "10")]     // 默认值
#[arg(value_enum)]               // 枚举值
#[arg(value_parser = func)]      // 自定义解析

// ===== ValueEnum =====
#[derive(Clone, ValueEnum)]
enum Type { File, Dir }

// ===== 子命令 =====
#[command(subcommand)]
cmd: Commands,

#[derive(Subcommand)]
enum Commands { Add { name: String } }

// ===== 解析 =====
Cli::parse()                     // 解析 env::args
Cli::try_parse()                 // 返回 Result
Cli::parse_from(["app", "arg"])  // 测试用
```

### 参考资源

- [clap 官方文档](https://docs.rs/clap/latest/clap/)
- [clap derive 教程](https://docs.rs/clap/latest/clap/_derive/_tutorial/index.html)
- [clap cookbook](https://docs.rs/clap/latest/clap/_derive/_cookbook/index.html)
- [fd 源码](https://github.com/sharkdp/fd)
- [fd cli.rs](https://github.com/sharkdp/fd/blob/master/src/cli.rs)
