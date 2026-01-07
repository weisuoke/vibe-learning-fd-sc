# output结果输出

> Rust fd 源码学习 - 原子化知识点 06-04

---

## 1. 【30字核心】

**output 模块是 fd 的结果展示层，负责将搜索结果格式化、着色并输出，支持多种模式（打印、执行命令、批量执行），是用户与搜索结果交互的关键桥梁。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### output 结果输出的第一性原理

#### 1. 最基础的定义

**输出 = 将数据呈现给用户的过程**

仅此而已！无论多复杂的输出系统，本质都是：

```
内部数据 → 转换/格式化 → 呈现给用户
```

在 fd 的上下文中：

```
搜索结果（DirEntry）→ 格式化（路径/颜色）→ 输出（终端/命令）
```

#### 2. 为什么需要专门的 output 模块？

**核心问题：walk 模块遍历到文件后，怎么把结果告诉用户？**

最简单的方式：

```rust
// 直接在 walk 回调中打印
walk.run(|| {
    Box::new(|entry| {
        println!("{}", entry.path().display());  // 最简单
        WalkState::Continue
    })
});
```

**但实际需求复杂得多：**

1. **用户想要颜色**：不同文件类型用不同颜色显示
2. **用户想要不同格式**：相对路径、绝对路径、null 分隔
3. **用户想要执行命令**：`fd .rs --exec wc -l {}`
4. **用户想要批量处理**：`fd .rs --exec-batch cat {}`
5. **用户想要详细信息**：权限、大小、时间
6. **多线程环境**：并发输出不能乱序

**这就是为什么需要专门的 output 模块！**

#### 3. output 模块的三层价值

##### 价值1：统一输出接口（Abstraction）

```
不同输出模式统一抽象：

┌─────────────────────────────────────────────┐
│              OutputMode                      │
├─────────────┬─────────────┬─────────────────┤
│    Print    │    Exec     │   ExecBatch     │
│  直接打印   │  逐个执行   │   批量执行       │
└─────────────┴─────────────┴─────────────────┘
         ↓           ↓             ↓
      stdout      命令1,2,3...   命令(all)
```

##### 价值2：格式化与美化（Formatting）

```
原始数据:
  /Users/demo/project/src/main.rs

格式化后:
  ./src/main.rs              (相对路径)
  src/main.rs                (移除前缀)
  /full/path/src/main.rs     (绝对路径)
  [蓝色]src[/] / [绿色]main.rs[/]  (带颜色)
```

##### 价值3：并发安全输出（Thread Safety）

```
多线程遍历:
Thread 1: 找到 a.rs ──┐
Thread 2: 找到 b.rs ──┼──→ Channel ──→ 收集器 ──→ 有序输出
Thread 3: 找到 c.rs ──┘

不会出现:
a.rb.rss
```

#### 4. 从第一性原理推导 fd 的 output 设计

**推理链：**

```
1. 搜索结果是 DirEntry（文件系统条目）
   ↓
2. 用户需要看到路径 → 需要路径格式化
   ↓
3. 终端支持颜色 → 需要颜色系统
   ↓
4. 用户可能要处理结果 → 需要 --exec 模式
   ↓
5. 逐个执行太慢 → 需要 --exec-batch 模式
   ↓
6. 多线程输出会乱 → 需要并发安全机制
   ↓
7. 不同场景需求不同 → 需要统一的 OutputMode 抽象
```

**fd output 的核心架构：**

```
┌─────────────────────────────────────────────────────────┐
│                   walk.rs 遍历                          │
│                       │                                 │
│                       ▼                                 │
│              ┌─────────────────┐                       │
│              │   DirEntry      │                       │
│              │  (搜索结果)      │                       │
│              └────────┬────────┘                       │
│                       │                                 │
│          ┌────────────┼────────────┐                   │
│          ▼            ▼            ▼                   │
│   ┌───────────┐ ┌───────────┐ ┌───────────┐          │
│   │   Print   │ │   Exec    │ │ ExecBatch │          │
│   │  模式     │ │  模式     │ │  模式     │          │
│   └─────┬─────┘ └─────┬─────┘ └─────┬─────┘          │
│         │             │             │                 │
│         ▼             ▼             ▼                 │
│   ┌───────────────────────────────────────┐          │
│   │           格式化层                      │          │
│   │  • 路径格式化 (相对/绝对)               │          │
│   │  • 颜色渲染 (ls_colors)                │          │
│   │  • 分隔符处理 (\n 或 \0)               │          │
│   └─────────────────────┬─────────────────┘          │
│                         │                             │
│                         ▼                             │
│   ┌───────────────────────────────────────┐          │
│   │           输出层                        │          │
│   │  • stdout / stderr                     │          │
│   │  • 命令执行 (Command::new)             │          │
│   │  • 缓冲控制                            │          │
│   └───────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────┘
```

#### 5. 一句话总结第一性原理

**output 是搜索结果的"翻译官"，将内部的 DirEntry 数据转换成用户能理解和使用的形式，无论是彩色路径还是命令执行。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：输出模式（OutputMode）

**输出模式决定了搜索结果如何呈现给用户。**

#### 三种基本模式

```rust
/// fd 的输出模式枚举
#[derive(Clone, Copy, Debug)]
pub enum OutputMode {
    /// 直接打印路径到 stdout
    Print,
    /// 对每个匹配结果执行命令
    Exec,
    /// 收集所有结果后批量执行命令
    ExecBatch,
}
```

#### 模式对比

```
命令: fd "\.rs$" --exec wc -l {}

Print 模式（默认）:
$ fd "\.rs$"
src/main.rs
src/lib.rs
src/utils.rs

Exec 模式（--exec）:
$ fd "\.rs$" --exec wc -l {}
  42 src/main.rs
  156 src/lib.rs
  89 src/utils.rs
# 每个文件执行一次 wc -l

ExecBatch 模式（--exec-batch）:
$ fd "\.rs$" --exec-batch wc -l {}
  42 src/main.rs
  156 src/lib.rs
  89 src/utils.rs
  287 total
# 所有文件一次性传给 wc -l
```

#### 模式选择逻辑

```rust
/// 根据命令行参数确定输出模式
fn determine_output_mode(args: &Args) -> OutputMode {
    if args.exec_batch.is_some() {
        OutputMode::ExecBatch
    } else if args.exec.is_some() {
        OutputMode::Exec
    } else {
        OutputMode::Print
    }
}
```

**在 fd 源码中的应用：**

fd 在 `config.rs` 中根据命令行参数决定输出模式，然后在 `walk.rs` 的回调中根据模式调用不同的输出处理函数。

---

### 核心概念2：路径格式化（Path Formatting）

**路径格式化控制搜索结果的路径显示方式。**

#### 格式化选项

```rust
/// 路径显示配置
pub struct PathDisplayConfig {
    /// 是否显示绝对路径
    pub absolute: bool,
    /// 是否去除路径前缀
    pub strip_prefix: Option<PathBuf>,
    /// 路径分隔符（换行或 null）
    pub separator: Separator,
    /// 是否跟随符号链接显示真实路径
    pub canonicalize: bool,
}

/// 分隔符类型
#[derive(Clone, Copy)]
pub enum Separator {
    Newline,  // '\n' - 默认
    Null,     // '\0' - 用于 xargs -0
}
```

#### 格式化示例

```rust
use std::path::{Path, PathBuf};

fn format_path(
    path: &Path,
    config: &PathDisplayConfig,
    search_root: &Path,
) -> String {
    let display_path = if config.absolute {
        // 绝对路径
        path.canonicalize().unwrap_or_else(|_| path.to_path_buf())
    } else if let Some(ref prefix) = config.strip_prefix {
        // 去除前缀
        path.strip_prefix(prefix)
            .unwrap_or(path)
            .to_path_buf()
    } else {
        // 相对路径（相对于搜索根目录）
        path.strip_prefix(search_root)
            .unwrap_or(path)
            .to_path_buf()
    };

    display_path.to_string_lossy().to_string()
}
```

#### 常用格式化场景

```
原始路径: /Users/demo/project/src/main.rs
搜索目录: /Users/demo/project

默认输出:           src/main.rs
--absolute:         /Users/demo/project/src/main.rs
--base-directory:   main.rs (相对于 src)
-0 (null分隔):      src/main.rs\0  (用于管道)
```

**在 fd 源码中的应用：**

fd 使用 `--path-separator` 参数允许用户自定义路径分隔符，`--absolute-path` 输出绝对路径，`-0` 使用 null 字符分隔便于与 `xargs -0` 配合。

---

### 核心概念3：颜色处理（Color Handling）

**颜色处理让终端输出更易读，不同文件类型用不同颜色标识。**

#### 颜色系统架构

```
┌─────────────────────────────────────────────────────┐
│                  颜色配置来源                         │
├───────────────┬───────────────┬─────────────────────┤
│   ls_colors   │   fd 内置     │    用户配置          │
│   环境变量    │   默认配色    │   --color 参数       │
└───────┬───────┴───────┬───────┴─────────┬───────────┘
        │               │                 │
        └───────────────┼─────────────────┘
                        ▼
              ┌─────────────────┐
              │  ColorConfig    │
              │  颜色配置结构   │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  is_tty 检测    │
              │  终端能力检测   │
              └────────┬────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
     ┌────────┐   ┌────────┐   ┌────────┐
     │ Always │   │  Auto  │   │ Never  │
     │ 总是   │   │ 自动   │   │ 从不   │
     └────────┘   └────────┘   └────────┘
```

#### 颜色模式

```rust
/// 颜色输出模式
#[derive(Clone, Copy, Debug, Default)]
pub enum ColorMode {
    /// 总是输出颜色
    Always,
    /// 自动检测（默认）：TTY 时输出颜色
    #[default]
    Auto,
    /// 从不输出颜色
    Never,
}

impl ColorMode {
    /// 判断是否应该使用颜色
    pub fn should_use_color(&self, is_tty: bool) -> bool {
        match self {
            ColorMode::Always => true,
            ColorMode::Auto => is_tty && !Self::no_color_env(),
            ColorMode::Never => false,
        }
    }

    /// 检查 NO_COLOR 环境变量
    fn no_color_env() -> bool {
        std::env::var("NO_COLOR").is_ok()
    }
}
```

#### 使用 termcolor 输出颜色

```rust
use termcolor::{Color, ColorChoice, ColorSpec, StandardStream, WriteColor};
use std::io::Write;

fn print_colored_path(path: &str, is_dir: bool) -> std::io::Result<()> {
    let mut stdout = StandardStream::stdout(ColorChoice::Auto);

    // 目录用蓝色
    if is_dir {
        stdout.set_color(ColorSpec::new().set_fg(Some(Color::Blue)).set_bold(true))?;
    } else {
        // 文件用绿色
        stdout.set_color(ColorSpec::new().set_fg(Some(Color::Green)))?;
    }

    writeln!(&mut stdout, "{}", path)?;
    stdout.reset()?;

    Ok(())
}
```

#### ls_colors 兼容

```rust
use lscolors::{LsColors, Style};

fn get_style_for_path(path: &Path, ls_colors: &LsColors) -> Option<Style> {
    // 根据文件类型和扩展名获取样式
    ls_colors.style_for_path(path)
}

fn apply_style(text: &str, style: &Style) -> String {
    // 将 ls_colors 样式转换为 ANSI 转义序列
    style.to_nu_ansi_term_style().paint(text).to_string()
}
```

**在 fd 源码中的应用：**

fd 使用 `lscolors` crate 解析 `LS_COLORS` 环境变量，提供与 `ls` 命令一致的颜色体验。用户可以通过 `--color` 参数控制颜色输出（always/auto/never）。

---

### 扩展概念4：执行命令（--exec / --exec-batch）

**fd 可以对搜索结果执行命令，而不仅仅是打印路径。**

#### --exec 逐个执行

```bash
# 对每个 .rs 文件执行 wc -l
fd "\.rs$" --exec wc -l {}

# {} 是占位符，会被替换为文件路径
# 等价于:
# wc -l src/main.rs
# wc -l src/lib.rs
# wc -l src/utils.rs
```

#### --exec-batch 批量执行

```bash
# 所有 .rs 文件一次性传给 wc -l
fd "\.rs$" --exec-batch wc -l {}

# 等价于:
# wc -l src/main.rs src/lib.rs src/utils.rs
```

#### 占位符系统

```rust
/// 命令占位符
pub enum Placeholder {
    /// {} - 完整路径
    Path,
    /// {/} - 文件名（不含目录）
    Basename,
    /// {//} - 父目录
    Parent,
    /// {.} - 不含扩展名的路径
    NoExtension,
    /// {/.} - 不含扩展名的文件名
    BasenameNoExtension,
}

/// 替换占位符
fn replace_placeholders(cmd: &str, path: &Path) -> String {
    cmd.replace("{}", &path.display().to_string())
       .replace("{/}", path.file_name().unwrap().to_str().unwrap())
       .replace("{//}", path.parent().unwrap().display().to_string().as_str())
       .replace("{.}", path.with_extension("").display().to_string().as_str())
       .replace("{/.}", path.file_stem().unwrap().to_str().unwrap())
}
```

#### 命令执行实现

```rust
use std::process::Command;

fn execute_command(cmd_template: &str, path: &Path) -> std::io::Result<()> {
    let cmd_str = replace_placeholders(cmd_template, path);

    // 使用 shell 执行（跨平台）
    #[cfg(unix)]
    let status = Command::new("sh")
        .arg("-c")
        .arg(&cmd_str)
        .status()?;

    #[cfg(windows)]
    let status = Command::new("cmd")
        .arg("/C")
        .arg(&cmd_str)
        .status()?;

    if !status.success() {
        eprintln!("Command failed: {}", cmd_str);
    }

    Ok(())
}
```

---

### 扩展概念5：详细列表（--list-details）

**类似 `ls -l`，显示文件的详细信息。**

```bash
$ fd --list-details
drwxr-xr-x  4.0K 2024-01-15 10:30 src
-rw-r--r--  1.2K 2024-01-15 10:30 src/main.rs
-rw-r--r--  856B 2024-01-15 09:15 Cargo.toml
```

#### 详细信息结构

```rust
use std::fs::Metadata;
use std::time::SystemTime;

/// 文件详细信息
pub struct FileDetails {
    /// 文件权限（Unix）
    pub permissions: String,
    /// 文件大小（人类可读格式）
    pub size: String,
    /// 修改时间
    pub modified: String,
    /// 文件路径
    pub path: String,
}

impl FileDetails {
    pub fn from_metadata(path: &Path, metadata: &Metadata) -> Self {
        Self {
            permissions: format_permissions(metadata),
            size: format_size(metadata.len()),
            modified: format_time(metadata.modified().ok()),
            path: path.display().to_string(),
        }
    }
}

/// 格式化文件大小
fn format_size(bytes: u64) -> String {
    const KB: u64 = 1024;
    const MB: u64 = KB * 1024;
    const GB: u64 = MB * 1024;

    if bytes >= GB {
        format!("{:.1}G", bytes as f64 / GB as f64)
    } else if bytes >= MB {
        format!("{:.1}M", bytes as f64 / MB as f64)
    } else if bytes >= KB {
        format!("{:.1}K", bytes as f64 / KB as f64)
    } else {
        format!("{}B", bytes)
    }
}
```

---

### 扩展概念6：缓冲输出与并发安全

**多线程环境下的输出必须保证线程安全，避免输出交错。**

#### 问题：多线程输出交错

```rust
// 错误示例：直接 println! 会导致输出交错
walk.run(|| {
    Box::new(|entry| {
        // 多个线程同时 println! 可能输出交错
        println!("{}", entry.path().display());
        WalkState::Continue
    })
});

// 可能的输出（交错）:
// src/maisrc/lib.rsn.rs
```

#### 解决方案1：使用 Channel 收集

```rust
use std::sync::mpsc;
use std::thread;

fn parallel_search_with_channel(root: &Path) {
    let (tx, rx) = mpsc::channel();

    // 启动遍历线程
    let tx_clone = tx.clone();
    thread::spawn(move || {
        // 遍历并发送结果
        for entry in walkdir::WalkDir::new(root) {
            if let Ok(entry) = entry {
                tx_clone.send(entry.path().to_path_buf()).ok();
            }
        }
    });
    drop(tx); // 关闭发送端

    // 主线程接收并输出（保证顺序）
    for path in rx {
        println!("{}", path.display());
    }
}
```

#### 解决方案2：使用互斥锁

```rust
use std::sync::{Arc, Mutex};
use std::io::{self, Write, BufWriter};

fn parallel_search_with_lock(root: &Path) {
    let stdout = Arc::new(Mutex::new(BufWriter::new(io::stdout())));

    // 在并行遍历中使用
    let stdout_clone = Arc::clone(&stdout);
    // ... 在回调中
    {
        let mut out = stdout_clone.lock().unwrap();
        writeln!(out, "{}", path.display()).ok();
    }
}
```

#### 解决方案3：批量缓冲

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

/// 批量输出缓冲器
pub struct BatchBuffer {
    buffer: Mutex<Vec<String>>,
    batch_size: usize,
}

impl BatchBuffer {
    pub fn new(batch_size: usize) -> Self {
        Self {
            buffer: Mutex::new(Vec::with_capacity(batch_size)),
            batch_size,
        }
    }

    pub fn add(&self, item: String) {
        let mut buf = self.buffer.lock().unwrap();
        buf.push(item);

        if buf.len() >= self.batch_size {
            self.flush_locked(&mut buf);
        }
    }

    fn flush_locked(&self, buf: &mut Vec<String>) {
        for item in buf.drain(..) {
            println!("{}", item);
        }
    }

    pub fn flush(&self) {
        let mut buf = self.buffer.lock().unwrap();
        self.flush_locked(&mut buf);
    }
}
```

---

### 扩展概念7：错误处理与静默模式

**输出过程中可能遇到各种错误，需要优雅处理。**

#### 常见错误类型

```rust
/// 输出相关错误
#[derive(Debug)]
pub enum OutputError {
    /// I/O 错误（如管道断开）
    Io(std::io::Error),
    /// 命令执行失败
    CommandFailed { cmd: String, code: i32 },
    /// 路径编码错误
    InvalidPath(String),
}

impl From<std::io::Error> for OutputError {
    fn from(e: std::io::Error) -> Self {
        OutputError::Io(e)
    }
}
```

#### 管道断开处理（SIGPIPE）

```rust
use std::io::{self, Write};

fn safe_println(s: &str) -> bool {
    // 尝试输出，如果管道断开则静默退出
    if let Err(e) = writeln!(io::stdout(), "{}", s) {
        if e.kind() == io::ErrorKind::BrokenPipe {
            // 管道断开，正常退出
            return false;
        }
        // 其他错误，报告但继续
        eprintln!("Write error: {}", e);
    }
    true
}
```

#### 静默模式

```rust
/// 输出配置
pub struct OutputConfig {
    /// 是否静默模式（只返回退出码）
    pub quiet: bool,
    /// 是否忽略错误
    pub ignore_errors: bool,
}

fn output_result(path: &Path, config: &OutputConfig) {
    if config.quiet {
        // 静默模式：不输出任何内容
        // 仅通过退出码表示是否找到匹配
        return;
    }

    if let Err(e) = println_path(path) {
        if !config.ignore_errors {
            eprintln!("Error: {}", e);
        }
    }
}
```

---

## 4. 【最小可用】

掌握以下内容，就能实现基本的文件搜索结果输出：

### 4.1 基本路径输出

```rust
use std::path::Path;

fn print_path(path: &Path) {
    println!("{}", path.display());
}

// 使用 display() 安全处理非 UTF-8 路径
```

### 4.2 带颜色输出（使用 colored crate）

```rust
use colored::*;

fn print_colored(path: &Path, is_dir: bool) {
    if is_dir {
        println!("{}", path.display().to_string().blue().bold());
    } else {
        println!("{}", path.display().to_string().green());
    }
}
```

### 4.3 并发安全输出

```rust
use std::sync::mpsc;
use std::path::PathBuf;

// 使用 channel 收集结果
let (tx, rx) = mpsc::channel::<PathBuf>();

// 遍历线程发送
tx.send(path.to_path_buf()).ok();

// 主线程接收并输出
for path in rx {
    println!("{}", path.display());
}
```

### 4.4 格式控制

```rust
// null 分隔符输出（用于 xargs -0）
fn print_null_separated(path: &Path) {
    print!("{}\0", path.display());
}

// 绝对路径输出
fn print_absolute(path: &Path) -> std::io::Result<()> {
    let abs_path = path.canonicalize()?;
    println!("{}", abs_path.display());
    Ok(())
}
```

**这些知识足以：**
- 实现基本的搜索结果输出
- 添加颜色美化
- 处理多线程并发输出
- 配合其他命令行工具使用

---

## 5. 【1个类比】

用前端开发的概念来理解 fd 的 output 模块：

### 类比1：输出缓冲 = 虚拟 DOM 批量更新

**React/Vue 的虚拟 DOM 不会每次状态变化都直接操作真实 DOM，而是批量收集变化后一次性更新。**

```javascript
// React 批量更新
function handleClick() {
    setCount(c => c + 1);  // 不会立即渲染
    setName('new');        // 不会立即渲染
    setAge(25);            // 不会立即渲染
    // 三次状态变化，批量合并为一次渲染
}
```

```rust
// fd 批量输出
let buffer = BatchBuffer::new(100);
for entry in results {
    buffer.add(entry);  // 不会立即输出
}
buffer.flush();  // 批量输出
```

**相似点：** 都是为了减少 I/O 操作，提高性能。

---

### 类比2：颜色系统 = CSS 样式

**前端用 CSS 给 HTML 元素添加样式，fd 用 ANSI 转义码给终端输出添加颜色。**

```css
/* CSS 样式 */
.directory { color: blue; font-weight: bold; }
.file { color: green; }
.executable { color: red; }
```

```rust
// Rust/fd 颜色样式
fn style_for_entry(entry: &DirEntry) -> ColorSpec {
    if entry.file_type().map_or(false, |t| t.is_dir()) {
        ColorSpec::new().set_fg(Some(Color::Blue)).set_bold(true)
    } else if is_executable(entry) {
        ColorSpec::new().set_fg(Some(Color::Red))
    } else {
        ColorSpec::new().set_fg(Some(Color::Green))
    }
}
```

---

### 类比3：--exec = Web Worker postMessage

**Web Worker 执行任务后，通过 postMessage 将结果返回给主线程处理。**

```javascript
// Web Worker
worker.postMessage({ file: 'data.csv' });
worker.onmessage = (e) => {
    // 处理 worker 返回的结果
    console.log('Processed:', e.data);
};
```

```bash
# fd --exec
fd "\.csv$" --exec process_csv {}
# 找到文件后，调用外部命令处理
```

**相似点：** 都是将任务委托给外部执行者，然后处理结果。

---

### 类比4：输出流 = console.log / process.stdout

```javascript
// Node.js 输出
console.log('Normal output');           // stdout
console.error('Error output');          // stderr
process.stdout.write('No newline');     // 无换行输出
```

```rust
// Rust 输出
println!("Normal output");              // stdout
eprintln!("Error output");              // stderr
print!("No newline");                   // 无换行输出
```

---

### 类比5：格式化器 = 模板字符串

```javascript
// JavaScript 模板字符串
const path = '/home/user/file.txt';
const formatted = `File: ${path.split('/').pop()}`;
// 输出: "File: file.txt"
```

```rust
// Rust 路径格式化
let path = Path::new("/home/user/file.txt");
let formatted = format!("File: {}", path.file_name().unwrap().to_str().unwrap());
// 输出: "File: file.txt"
```

---

### 类比总结表

| fd/Rust 概念 | 前端类比 | 相似点 |
|-------------|---------|--------|
| 输出缓冲 | 虚拟 DOM 批量更新 | 减少 I/O，批量处理 |
| 颜色系统 | CSS 样式 | 视觉美化，类型区分 |
| --exec | Web Worker | 委托外部执行 |
| stdout/stderr | console.log/error | 标准输出流 |
| 路径格式化 | 模板字符串 | 字符串插值和处理 |
| Channel 收集 | Promise.all | 并发结果收集 |
| OutputMode | 渲染模式（SSR/CSR） | 不同的输出策略 |

---

## 6. 【反直觉点】

### 误区1：输出很简单，就是 println!

**为什么错？**

- 多线程环境下 `println!` 会导致输出交错
- 终端可能不支持颜色，需要检测
- 管道场景下（如 `fd | head`），管道断开需要优雅处理
- 不同输出格式（路径、null分隔、详细列表）需要不同处理

**为什么人们容易这样错？**

因为在单线程、简单场景下，`println!` 确实够用。初学者往往从简单场景入手，没有遇到过并发输出、管道断开等问题。

**正确理解：**

```rust
// 简单场景
println!("{}", path.display());  // OK

// 生产环境需要考虑更多
fn safe_output(path: &Path, config: &OutputConfig) -> Result<(), OutputError> {
    // 1. 检查是否应该输出颜色
    let use_color = config.color.should_use_color(atty::is(atty::Stream::Stdout));

    // 2. 格式化路径
    let formatted = format_path(path, config);

    // 3. 应用颜色（如果需要）
    let output = if use_color {
        apply_color(&formatted, path)
    } else {
        formatted
    };

    // 4. 安全输出（处理管道断开）
    match writeln!(io::stdout(), "{}", output) {
        Ok(_) => Ok(()),
        Err(e) if e.kind() == io::ErrorKind::BrokenPipe => {
            // 管道断开，正常退出
            std::process::exit(0);
        }
        Err(e) => Err(OutputError::Io(e)),
    }
}
```

---

### 误区2：颜色输出只是添加 ANSI 转义码

**为什么错？**

- 不是所有终端都支持颜色
- 用户可能设置了 `NO_COLOR` 环境变量
- 管道输出时应该禁用颜色（除非明确要求）
- Windows 终端需要特殊处理

**为什么人们容易这样错？**

在自己的开发环境（通常是支持颜色的现代终端）测试时，直接输出 ANSI 码确实能工作。但生产环境千差万别。

**正确理解：**

```rust
fn should_use_color(color_mode: ColorMode) -> bool {
    match color_mode {
        ColorMode::Always => true,
        ColorMode::Never => false,
        ColorMode::Auto => {
            // 1. 检查是否是 TTY
            let is_tty = atty::is(atty::Stream::Stdout);

            // 2. 检查 NO_COLOR 环境变量
            let no_color = std::env::var("NO_COLOR").is_ok();

            // 3. 检查 TERM 环境变量（某些终端不支持颜色）
            let dumb_term = std::env::var("TERM")
                .map(|t| t == "dumb")
                .unwrap_or(false);

            is_tty && !no_color && !dumb_term
        }
    }
}
```

---

### 误区3：--exec 每找到一个文件就执行一次命令，--exec-batch 只是换个参数

**为什么错？**

两者有本质区别：

| 特性 | --exec | --exec-batch |
|------|--------|--------------|
| 执行次数 | N 次（每个文件一次）| 1 次（所有文件一起）|
| 并行性 | 可以并行执行 | 只能串行执行 |
| 内存使用 | 低（流式处理）| 高（需要收集所有结果）|
| 适用场景 | 独立处理每个文件 | 批量处理所有文件 |

**为什么人们容易这样错？**

命令行参数看起来很相似，容易误以为只是执行方式的小差异。实际上在实现上完全不同。

**正确理解：**

```rust
// --exec 模式：边遍历边执行
fn exec_mode(cmd: &str, entry: &DirEntry) {
    let cmd_str = replace_placeholders(cmd, entry.path());
    Command::new("sh").arg("-c").arg(&cmd_str).status().ok();
    // 每找到一个文件就执行一次
}

// --exec-batch 模式：收集所有结果后一次性执行
fn exec_batch_mode(cmd: &str, entries: &[PathBuf]) {
    // 必须先收集所有匹配结果
    let paths: Vec<String> = entries.iter()
        .map(|p| p.display().to_string())
        .collect();

    // 所有路径作为参数传给命令
    let cmd_str = cmd.replace("{}", &paths.join(" "));
    Command::new("sh").arg("-c").arg(&cmd_str).status().ok();
}
```

```bash
# 区别示例
# 假设找到 3 个文件

# --exec: 执行 3 次命令
fd "\.rs$" --exec echo {}
# echo src/main.rs
# echo src/lib.rs
# echo src/utils.rs

# --exec-batch: 执行 1 次命令
fd "\.rs$" --exec-batch echo {}
# echo src/main.rs src/lib.rs src/utils.rs
```

---

## 7. 【实战代码】

以下是一个完整可运行的示例，演示 fd 输出模块的核心功能：

```rust
//! fd 输出模块教学示例
//!
//! 运行方式:
//! 1. 创建 Cargo.toml，添加依赖：
//!    [dependencies]
//!    walkdir = "2"
//!    termcolor = "1"
//!    atty = "0.2"
//!
//! 2. cargo run

use std::env;
use std::fs::Metadata;
use std::io::{self, Write};
use std::path::{Path, PathBuf};
use std::process::Command;
use std::sync::mpsc;
use std::thread;
use std::time::SystemTime;
use termcolor::{Color, ColorChoice, ColorSpec, StandardStream, WriteColor};
use walkdir::WalkDir;

// ===== 1. 输出模式枚举 =====

#[derive(Clone, Debug)]
enum OutputMode {
    Print,
    Exec(String),
    ExecBatch(String),
}

// ===== 2. 颜色配置 =====

#[derive(Clone, Copy, Debug)]
enum ColorMode {
    Always,
    Auto,
    Never,
}

impl ColorMode {
    fn should_use_color(&self) -> bool {
        match self {
            ColorMode::Always => true,
            ColorMode::Never => false,
            ColorMode::Auto => {
                atty::is(atty::Stream::Stdout) && env::var("NO_COLOR").is_err()
            }
        }
    }
}

// ===== 3. 输出配置 =====

struct OutputConfig {
    mode: OutputMode,
    color: ColorMode,
    absolute_path: bool,
    null_separator: bool,
    list_details: bool,
}

impl Default for OutputConfig {
    fn default() -> Self {
        Self {
            mode: OutputMode::Print,
            color: ColorMode::Auto,
            absolute_path: false,
            null_separator: false,
            list_details: false,
        }
    }
}

// ===== 4. 输出器 =====

struct Outputter {
    config: OutputConfig,
    stdout: StandardStream,
}

impl Outputter {
    fn new(config: OutputConfig) -> Self {
        let color_choice = if config.color.should_use_color() {
            ColorChoice::Auto
        } else {
            ColorChoice::Never
        };

        Self {
            config,
            stdout: StandardStream::stdout(color_choice),
        }
    }

    /// 输出单个路径
    fn output_path(&mut self, path: &Path, metadata: Option<&Metadata>) -> io::Result<()> {
        match &self.config.mode {
            OutputMode::Print => self.print_path(path, metadata),
            OutputMode::Exec(cmd) => self.exec_path(cmd, path),
            OutputMode::ExecBatch(_) => {
                // ExecBatch 需要收集所有结果，这里只做打印
                self.print_path(path, metadata)
            }
        }
    }

    /// 打印路径（带颜色和格式化）
    fn print_path(&mut self, path: &Path, metadata: Option<&Metadata>) -> io::Result<()> {
        // 格式化路径
        let display_path = if self.config.absolute_path {
            path.canonicalize().unwrap_or_else(|_| path.to_path_buf())
        } else {
            path.to_path_buf()
        };

        // 判断是否是目录
        let is_dir = metadata.map_or(false, |m| m.is_dir());

        // 详细列表模式
        if self.config.list_details {
            if let Some(meta) = metadata {
                self.print_details(meta)?;
            }
        }

        // 设置颜色
        if self.config.color.should_use_color() {
            if is_dir {
                self.stdout
                    .set_color(ColorSpec::new().set_fg(Some(Color::Blue)).set_bold(true))?;
            } else {
                self.stdout
                    .set_color(ColorSpec::new().set_fg(Some(Color::Green)))?;
            }
        }

        // 输出路径
        write!(&mut self.stdout, "{}", display_path.display())?;

        // 重置颜色
        if self.config.color.should_use_color() {
            self.stdout.reset()?;
        }

        // 分隔符
        if self.config.null_separator {
            write!(&mut self.stdout, "\0")?;
        } else {
            writeln!(&mut self.stdout)?;
        }

        Ok(())
    }

    /// 打印详细信息
    fn print_details(&mut self, metadata: &Metadata) -> io::Result<()> {
        let size = format_size(metadata.len());
        let modified = format_time(metadata.modified().ok());

        write!(&mut self.stdout, "{:>8} {:>16} ", size, modified)?;
        Ok(())
    }

    /// 执行命令（--exec 模式）
    fn exec_path(&self, cmd_template: &str, path: &Path) -> io::Result<()> {
        let cmd = replace_placeholders(cmd_template, path);

        println!(">>> Executing: {}", cmd);

        let status = if cfg!(unix) {
            Command::new("sh").arg("-c").arg(&cmd).status()?
        } else {
            Command::new("cmd").arg("/C").arg(&cmd).status()?
        };

        if !status.success() {
            eprintln!("Command failed with status: {:?}", status.code());
        }

        Ok(())
    }

    /// 批量执行命令（--exec-batch 模式）
    fn exec_batch(&self, cmd_template: &str, paths: &[PathBuf]) -> io::Result<()> {
        let paths_str: Vec<String> = paths.iter().map(|p| p.display().to_string()).collect();

        let cmd = cmd_template.replace("{}", &paths_str.join(" "));

        println!(">>> Executing batch: {}", cmd);

        let status = if cfg!(unix) {
            Command::new("sh").arg("-c").arg(&cmd).status()?
        } else {
            Command::new("cmd").arg("/C").arg(&cmd).status()?
        };

        if !status.success() {
            eprintln!("Batch command failed with status: {:?}", status.code());
        }

        Ok(())
    }
}

// ===== 5. 辅助函数 =====

/// 替换命令占位符
fn replace_placeholders(cmd: &str, path: &Path) -> String {
    let path_str = path.display().to_string();
    let basename = path
        .file_name()
        .and_then(|s| s.to_str())
        .unwrap_or_default();
    let parent = path
        .parent()
        .map(|p| p.display().to_string())
        .unwrap_or_default();
    let stem = path.file_stem().and_then(|s| s.to_str()).unwrap_or_default();
    let no_ext = path.with_extension("").display().to_string();

    cmd.replace("{}", &path_str)
        .replace("{/}", basename)
        .replace("{//}", &parent)
        .replace("{/.}", stem)
        .replace("{.}", &no_ext)
}

/// 格式化文件大小
fn format_size(bytes: u64) -> String {
    const KB: u64 = 1024;
    const MB: u64 = KB * 1024;
    const GB: u64 = MB * 1024;

    if bytes >= GB {
        format!("{:.1}G", bytes as f64 / GB as f64)
    } else if bytes >= MB {
        format!("{:.1}M", bytes as f64 / MB as f64)
    } else if bytes >= KB {
        format!("{:.1}K", bytes as f64 / KB as f64)
    } else {
        format!("{}B", bytes)
    }
}

/// 格式化时间
fn format_time(time: Option<SystemTime>) -> String {
    time.and_then(|t| t.duration_since(SystemTime::UNIX_EPOCH).ok())
        .map(|d| {
            let secs = d.as_secs();
            let datetime = chrono_lite(secs);
            datetime
        })
        .unwrap_or_else(|| "Unknown".to_string())
}

/// 简单的时间格式化（避免引入 chrono 依赖）
fn chrono_lite(secs: u64) -> String {
    // 简化实现，仅用于演示
    let days = secs / 86400;
    let years = 1970 + days / 365;
    let remaining_days = days % 365;
    let months = remaining_days / 30 + 1;
    let day = remaining_days % 30 + 1;
    format!("{:04}-{:02}-{:02}", years, months, day)
}

// ===== 6. 并发安全输出示例 =====

fn parallel_search_demo(root: &Path) {
    println!("\n=== 并发安全输出示例 ===\n");

    let (tx, rx) = mpsc::channel::<(PathBuf, Metadata)>();

    // 启动遍历线程
    let root = root.to_path_buf();
    thread::spawn(move || {
        for entry in WalkDir::new(&root).max_depth(2) {
            if let Ok(entry) = entry {
                if let Ok(meta) = entry.metadata() {
                    tx.send((entry.path().to_path_buf(), meta)).ok();
                }
            }
        }
    });

    // 主线程接收并输出
    let config = OutputConfig {
        color: ColorMode::Auto,
        ..Default::default()
    };
    let mut outputter = Outputter::new(config);

    for (path, metadata) in rx {
        outputter.output_path(&path, Some(&metadata)).ok();
    }
}

// ===== 7. 主函数 =====

fn main() {
    println!("========================================");
    println!("   fd Output 模块教学示例");
    println!("========================================\n");

    // 获取当前目录
    let current_dir = env::current_dir().expect("无法获取当前目录");

    // ===== 示例1：基本输出 =====
    println!("=== 1. 基本输出（带颜色）===\n");

    let config = OutputConfig {
        color: ColorMode::Auto,
        ..Default::default()
    };
    let mut outputter = Outputter::new(config);

    for entry in WalkDir::new(&current_dir).max_depth(1) {
        if let Ok(entry) = entry {
            if let Ok(meta) = entry.metadata() {
                outputter.output_path(entry.path(), Some(&meta)).ok();
            }
        }
    }

    // ===== 示例2：绝对路径输出 =====
    println!("\n=== 2. 绝对路径输出 ===\n");

    let config = OutputConfig {
        absolute_path: true,
        color: ColorMode::Auto,
        ..Default::default()
    };
    let mut outputter = Outputter::new(config);

    for entry in WalkDir::new(&current_dir).max_depth(1).into_iter().take(3) {
        if let Ok(entry) = entry {
            if let Ok(meta) = entry.metadata() {
                outputter.output_path(entry.path(), Some(&meta)).ok();
            }
        }
    }

    // ===== 示例3：详细列表 =====
    println!("\n=== 3. 详细列表（--list-details）===\n");

    let config = OutputConfig {
        list_details: true,
        color: ColorMode::Auto,
        ..Default::default()
    };
    let mut outputter = Outputter::new(config);

    for entry in WalkDir::new(&current_dir).max_depth(1).into_iter().take(5) {
        if let Ok(entry) = entry {
            if let Ok(meta) = entry.metadata() {
                outputter.output_path(entry.path(), Some(&meta)).ok();
            }
        }
    }

    // ===== 示例4：占位符替换演示 =====
    println!("\n=== 4. 占位符替换演示 ===\n");

    let test_path = Path::new("/home/user/project/src/main.rs");
    let cmd_templates = vec![
        ("echo {}", "完整路径"),
        ("echo {/}", "文件名"),
        ("echo {//}", "父目录"),
        ("echo {.}", "无扩展名路径"),
        ("echo {/.}", "无扩展名文件名"),
    ];

    for (template, desc) in cmd_templates {
        let result = replace_placeholders(template, test_path);
        println!("{:20} → {}", desc, result);
    }

    // ===== 示例5：并发安全输出 =====
    parallel_search_demo(&current_dir);

    // ===== 示例6：--exec 模式演示（仅打印，不实际执行）=====
    println!("\n=== 6. --exec 模式演示 ===\n");
    println!("模拟命令: fd .rs --exec wc -l {{}}\n");

    let rs_files = vec![
        PathBuf::from("src/main.rs"),
        PathBuf::from("src/lib.rs"),
        PathBuf::from("src/utils.rs"),
    ];

    for path in &rs_files {
        let cmd = replace_placeholders("wc -l {}", path);
        println!("Would execute: {}", cmd);
    }

    // ===== 示例7：--exec-batch 模式演示 =====
    println!("\n=== 7. --exec-batch 模式演示 ===\n");
    println!("模拟命令: fd .rs --exec-batch wc -l {{}}\n");

    let all_paths: Vec<String> = rs_files.iter().map(|p| p.display().to_string()).collect();
    let batch_cmd = format!("wc -l {}", all_paths.join(" "));
    println!("Would execute: {}", batch_cmd);

    println!("\n========================================");
    println!("   示例运行完成！");
    println!("========================================");
}
```

**运行输出示例：**

```
========================================
   fd Output 模块教学示例
========================================

=== 1. 基本输出（带颜色）===

[蓝色].[/]
[绿色]Cargo.toml[/]
[蓝色]src[/]
[绿色]README.md[/]

=== 2. 绝对路径输出 ===

/Users/demo/project
/Users/demo/project/Cargo.toml
/Users/demo/project/src

=== 3. 详细列表（--list-details）===

    4.0K       2024-01-15 .
    1.2K       2024-01-14 Cargo.toml
    4.0K       2024-01-15 src

=== 4. 占位符替换演示 ===

完整路径             → echo /home/user/project/src/main.rs
文件名               → echo main.rs
父目录               → echo /home/user/project/src
无扩展名路径         → echo /home/user/project/src/main
无扩展名文件名       → echo main

=== 5. 并发安全输出示例 ===

[输出当前目录内容...]

=== 6. --exec 模式演示 ===

模拟命令: fd .rs --exec wc -l {}

Would execute: wc -l src/main.rs
Would execute: wc -l src/lib.rs
Would execute: wc -l src/utils.rs

=== 7. --exec-batch 模式演示 ===

模拟命令: fd .rs --exec-batch wc -l {}

Would execute: wc -l src/main.rs src/lib.rs src/utils.rs

========================================
   示例运行完成！
========================================
```

---

## 8. 【面试必问】

### 问题："fd 是如何实现高效的结果输出的？"

**普通回答（不出彩）：**

"fd 使用 println! 输出搜索结果，支持颜色显示和不同的输出格式。"

**出彩回答（推荐）：**

> **fd 的输出系统有三个层次的设计：**
>
> 1. **输出模式抽象**：fd 将输出分为 Print、Exec、ExecBatch 三种模式。Print 直接输出路径；Exec 对每个结果执行命令，支持并行执行；ExecBatch 收集所有结果后批量执行，减少进程创建开销。
>
> 2. **格式化层**：支持相对路径、绝对路径、自定义分隔符（换行或 null）。颜色系统兼容 ls_colors 环境变量，并通过检测 TTY、NO_COLOR 环境变量来智能决定是否输出颜色。
>
> 3. **并发安全**：由于 fd 使用多线程并行遍历，直接 println! 会导致输出交错。fd 使用 channel 收集结果，或在需要排序时先缓冲再输出，保证输出的一致性和完整性。
>
> **与传统 find 的区别**：find 是单线程逐行输出，fd 需要额外处理多线程同步问题。但这个代价换来了显著的搜索速度提升。
>
> **实际应用场景**：
> - `-0` 配合 `xargs -0` 处理含空格的文件名
> - `--exec` 批量处理文件，如 `fd .rs --exec rustfmt {}`
> - `--color=always` 保持管道中的颜色输出

**为什么这个回答出彩？**

1. ✅ 分层解析，展示系统性思考
2. ✅ 涵盖了输出模式、格式化、并发安全三个核心方面
3. ✅ 对比了传统工具，展示理解深度
4. ✅ 给出了实际应用场景，体现实战经验

---

## 9. 【化骨绵掌】

### 卡片1：输出的本质

**一句话：** 输出是将内部数据转换成用户可理解形式的过程。

**举例：**
```rust
// 内部数据
let entry: DirEntry = ...;

// 转换为用户可理解的形式
let output = entry.path().display().to_string();
println!("{}", output);
```

**应用：** fd 的 output 模块就是这个"翻译"过程的实现，将 DirEntry 转换为终端输出。

---

### 卡片2：三种输出模式

**一句话：** fd 支持 Print（打印）、Exec（逐个执行）、ExecBatch（批量执行）三种模式。

**举例：**
```bash
fd .rs                    # Print: 打印所有 .rs 文件
fd .rs --exec wc -l {}    # Exec: 对每个文件执行 wc -l
fd .rs --exec-batch wc -l # ExecBatch: 所有文件一起传给 wc -l
```

**应用：** 不同场景选择不同模式。统计行数用 ExecBatch 更高效，格式化每个文件用 Exec。

---

### 卡片3：路径格式化选项

**一句话：** fd 支持相对路径、绝对路径、去除前缀等多种路径显示方式。

**举例：**
```bash
fd main                   # ./src/main.rs (相对路径)
fd main --absolute-path   # /full/path/src/main.rs
fd main -0                # ./src/main.rs\0 (null分隔)
```

**应用：** `-0` 配合 `xargs -0` 可以安全处理含空格或特殊字符的文件名。

---

### 卡片4：颜色系统实现

**一句话：** fd 使用 ls_colors 兼容的颜色系统，通过 ANSI 转义码给不同文件类型添加颜色。

**举例：**
```rust
// 检查是否应该使用颜色
let use_color = is_tty && !no_color_env;

// 应用颜色
if is_directory {
    print!("\x1b[34m{}\x1b[0m", path);  // 蓝色
}
```

**应用：** fd 读取 LS_COLORS 环境变量，提供与 ls 命令一致的颜色体验。

---

### 卡片5：终端检测与适配

**一句话：** fd 通过检测 TTY、NO_COLOR、TERM 来决定是否输出颜色。

**举例：**
```rust
fn should_use_color() -> bool {
    let is_tty = atty::is(atty::Stream::Stdout);
    let no_color = std::env::var("NO_COLOR").is_ok();
    is_tty && !no_color
}
```

**应用：** 管道输出时自动禁用颜色（除非 `--color=always`），避免污染下游命令的输入。

---

### 卡片6：--exec 命令执行

**一句话：** --exec 对每个匹配结果执行指定命令，{} 是路径占位符。

**举例：**
```bash
# 格式化所有 Rust 文件
fd .rs --exec rustfmt {}

# 查看每个 JSON 文件内容
fd .json --exec cat {}
```

**应用：** fd 支持多种占位符：`{}`（完整路径）、`{/}`（文件名）、`{//}`（父目录）、`{.}`（无扩展名）。

---

### 卡片7：--exec-batch 批量执行

**一句话：** --exec-batch 收集所有结果后一次性传给命令，减少进程创建开销。

**举例：**
```bash
# 一次性统计所有 .rs 文件的行数
fd .rs --exec-batch wc -l

# 输出:
#   42 src/main.rs
#  156 src/lib.rs
#  198 total  # wc 提供的汇总
```

**应用：** 当命令支持多个文件参数时，ExecBatch 比 Exec 更高效。但要注意命令行长度限制。

---

### 卡片8：并发输出与缓冲

**一句话：** 多线程环境下，fd 使用 channel 或锁来保证输出不会交错。

**举例：**
```rust
// 使用 channel 收集结果
let (tx, rx) = mpsc::channel();

// 工作线程发送结果
tx.send(path).ok();

// 主线程顺序输出
for path in rx {
    println!("{}", path.display());
}
```

**应用：** 当需要排序输出时（`--sort`），fd 会先收集所有结果再排序输出。

---

### 卡片9：在 fd 源码中的应用

**一句话：** fd 的 output 模块与 walk 模块紧密协作，在遍历回调中处理输出。

**架构：**
```
walk.rs
  │
  ├─→ 匹配成功 ─→ output 模块
  │                    │
  │                    ├─→ Print: 直接输出
  │                    ├─→ Exec: 执行命令
  │                    └─→ ExecBatch: 收集后执行
  │
  └─→ 匹配失败 ─→ 继续遍历
```

**应用：** 理解这个架构有助于修改或扩展 fd 的输出功能。

---

### 卡片10：总结与延伸

**一句话：** output 模块是 fd 的"最后一公里"，将搜索结果以用户期望的方式呈现。

**核心要点：**
1. 三种输出模式适应不同场景
2. 智能颜色系统提升可读性
3. 并发安全保证输出正确性
4. 丰富的占位符支持灵活的命令执行

**延伸学习：**
- `lscolors` crate：颜色解析
- `termcolor` crate：跨平台终端颜色
- `atty` crate：终端检测

---

## 10. 【一句话总结】

**output 模块是 fd 的结果展示层，它将并行搜索得到的 DirEntry 转换为格式化的、带颜色的路径输出，或委托给外部命令执行，通过模式抽象和并发安全机制，为用户提供高效、灵活、美观的搜索结果呈现。**

---

## 学习检查清单

### 核心概念
- [ ] 理解三种输出模式（Print/Exec/ExecBatch）的区别
- [ ] 掌握路径格式化的各种选项
- [ ] 理解颜色系统的工作原理
- [ ] 了解并发输出的挑战和解决方案

### 实践技能
- [ ] 能使用 termcolor 实现带颜色的输出
- [ ] 能实现线程安全的并发输出
- [ ] 能使用占位符系统执行命令
- [ ] 能处理管道断开等边缘情况

### fd 源码
- [ ] 了解 output 模块在 fd 架构中的位置
- [ ] 理解 walk 模块与 output 模块的协作方式
- [ ] 能追踪一个搜索结果从发现到输出的完整流程

---

## 下一步学习

完成本知识点后，建议学习：

1. **05_filter过滤逻辑**：理解搜索结果如何被过滤
2. **回顾 03_walk核心遍历**：深入理解 walk 与 output 的协作
3. **实践**：尝试修改 fd 源码，添加自定义输出格式

---

## 参考资源

- [fd GitHub 仓库](https://github.com/sharkdp/fd)
- [termcolor 文档](https://docs.rs/termcolor)
- [lscolors 文档](https://docs.rs/lscolors)
- [atty 文档](https://docs.rs/atty)
- [NO_COLOR 标准](https://no-color.org/)
