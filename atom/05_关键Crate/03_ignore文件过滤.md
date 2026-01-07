# ignore 文件过滤

> Rust fd 源码学习 - 原子化知识点 03（05_关键Crate）

---

## 1. 【30字核心】

**ignore 是 Rust 的 gitignore 规则处理与并行目录遍历库，fd 用它实现高效的文件过滤和多线程搜索。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### ignore crate 的第一性原理 🎯

#### 1. 最基础的定义

**ignore = gitignore 规则匹配 + 并行目录遍历**

仅此而已！ignore crate 做两件事：
1. 解析和应用 .gitignore 风格的模式匹配规则
2. 提供高性能的并行文件系统遍历

```bash
# fd 使用 ignore crate 的效果
fd "\.rs$"           # 快速搜索，自动跳过 .gitignore 中的文件
fd -H "config"       # -H 包含隐藏文件（ignore 默认排除）
fd --no-ignore "tmp" # --no-ignore 禁用 gitignore 规则

# ignore crate 在幕后做的事：
# 1. 并行遍历目录（多线程）
# 2. 解析每个目录的 .gitignore
# 3. 过滤匹配的文件
# 4. 跳过隐藏文件（可配置）
```

#### 2. 为什么需要 ignore crate？

**核心问题：文件搜索工具需要智能过滤 + 高性能遍历**

```rust
// 没有 ignore crate，手动实现的痛苦

// 痛点1：手动解析 gitignore 规则
fn parse_gitignore(content: &str) -> Vec<Pattern> {
    // .gitignore 语法复杂：
    // - 支持通配符 *, **, ?
    // - 支持否定 !pattern
    // - 支持目录 dir/
    // - 支持注释 # comment
    // - 支持转义 \#
    // 手动实现非常繁琐！
    todo!()
}

// 痛点2：递归遍历 + 规则匹配
fn walk_with_ignore(path: &Path, rules: &[Pattern]) -> Vec<PathBuf> {
    // 需要处理：
    // 1. 每个目录可能有自己的 .gitignore
    // 2. 规则有优先级（子目录覆盖父目录）
    // 3. 全局 gitignore (~/.gitignore)
    // 4. .git/info/exclude
    // 5. 隐藏文件处理
    todo!()
}

// 痛点3：并行遍历需要复杂的同步
fn parallel_walk(path: &Path) -> Vec<PathBuf> {
    // 需要：
    // 1. 线程池管理
    // 2. 工作窃取
    // 3. 结果收集
    // 4. 错误处理
    todo!()
}
```

**ignore crate 解决的三大问题：**

1. **完整的 gitignore 支持**：正确解析所有 gitignore 语法
2. **并行遍历**：内置线程池，自动利用多核
3. **统一接口**：简洁的 API 处理复杂逻辑

#### 3. ignore 的三层价值

##### 价值1：高性能并行遍历

ignore 内置线程池，自动并行遍历不同子目录：

```rust
use ignore::WalkBuilder;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;

fn main() {
    let count = Arc::new(AtomicUsize::new(0));
    let count_clone = count.clone();

    // 并行遍历，自动使用多线程
    WalkBuilder::new(".")
        .threads(num_cpus::get())  // 使用所有 CPU 核心
        .build_parallel()
        .run(|| {
            let count = count_clone.clone();
            Box::new(move |entry| {
                if let Ok(entry) = entry {
                    count.fetch_add(1, Ordering::Relaxed);
                }
                ignore::WalkState::Continue
            })
        });

    println!("遍历了 {} 个文件", count.load(Ordering::Relaxed));
}
```

**性能对比：**
```
walkdir（单线程）: 遍历 100 万文件 ≈ 30 秒
ignore（8线程）:  遍历 100 万文件 ≈ 5 秒
```

##### 价值2：智能文件过滤

自动处理多层级的 gitignore 规则：

```rust
use ignore::WalkBuilder;

fn main() {
    // 自动应用所有 .gitignore 规则
    for entry in WalkBuilder::new(".")
        .git_ignore(true)      // 应用 .gitignore
        .git_global(true)      // 应用全局 gitignore
        .git_exclude(true)     // 应用 .git/info/exclude
        .hidden(false)         // 跳过隐藏文件
        .build()
    {
        if let Ok(entry) = entry {
            println!("{}", entry.path().display());
        }
    }
}
```

##### 价值3：灵活可配置

丰富的配置选项满足各种需求：

```rust
use ignore::WalkBuilder;

fn main() {
    let walker = WalkBuilder::new("src")
        // 过滤配置
        .hidden(true)              // 包含隐藏文件
        .git_ignore(false)         // 禁用 gitignore
        .ignore(true)              // 启用 .ignore 文件
        .parents(true)             // 搜索父目录的 ignore 文件

        // 遍历配置
        .max_depth(Some(5))        // 最大深度 5
        .follow_links(false)       // 不跟随符号链接
        .same_file_system(true)    // 不跨文件系统

        // 性能配置
        .threads(4)                // 4 个工作线程

        .build();

    for entry in walker {
        // ...
    }
}
```

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**
```
1. fd 是一个文件搜索工具
   ↓
2. 需要遍历文件系统（可能是百万级文件）
   ↓
3. 用户期望搜索速度快（利用多核）
   ↓
4. 用户期望尊重 .gitignore（不搜索 node_modules、target 等）
   ↓
5. 手动实现并行 + gitignore 支持太复杂
   ↓
6. ignore crate 来自 ripgrep，经过实战验证
   ↓
7. fd 采用 ignore crate 作为遍历核心
   ↓
8. 结论：ignore 是 fd 高性能文件遍历的基础
```

**fd 源码中的 ignore 应用（简化版）：**
```rust
use ignore::{WalkBuilder, WalkState, DirEntry};
use regex::Regex;
use std::sync::Arc;

/// fd 的核心搜索逻辑（简化版）
pub fn search(
    pattern: &Regex,
    path: &str,
    hidden: bool,
    no_ignore: bool,
    threads: usize,
) {
    WalkBuilder::new(path)
        .hidden(!hidden)           // fd -H 控制隐藏文件
        .git_ignore(!no_ignore)    // fd --no-ignore 控制
        .threads(threads)
        .build_parallel()
        .run(|| {
            let pattern = pattern.clone();
            Box::new(move |entry: Result<DirEntry, _>| {
                if let Ok(entry) = entry {
                    // 获取文件名
                    let filename = entry.file_name().to_string_lossy();

                    // 正则匹配
                    if pattern.is_match(&filename) {
                        println!("{}", entry.path().display());
                    }
                }
                WalkState::Continue
            })
        });
}
```

#### 5. 一句话总结第一性原理

**ignore 是 gitignore 规则与并行遍历的统一抽象，将复杂的文件过滤和多线程遍历封装为简洁 API，fd 依赖它实现高性能文件搜索。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：WalkBuilder - 配置式遍历构建器 🔧

**WalkBuilder 是 ignore crate 的入口，采用 Builder 模式配置遍历行为。**

```rust
use ignore::WalkBuilder;

fn main() {
    // 基本用法
    let walker = WalkBuilder::new(".")
        .build();

    for entry in walker {
        match entry {
            Ok(entry) => println!("{}", entry.path().display()),
            Err(err) => eprintln!("Error: {}", err),
        }
    }
}
```

**关键配置方法：**

```rust
use ignore::WalkBuilder;

fn main() {
    let walker = WalkBuilder::new("src")
        // ===== 过滤相关 =====
        .hidden(false)             // 是否包含隐藏文件（默认不包含）
        .git_ignore(true)          // 是否应用 .gitignore（默认应用）
        .git_global(true)          // 是否应用全局 gitignore
        .git_exclude(true)         // 是否应用 .git/info/exclude
        .ignore(true)              // 是否应用 .ignore 文件
        .parents(true)             // 是否搜索父目录的 ignore 文件

        // ===== 遍历相关 =====
        .max_depth(Some(10))       // 最大遍历深度
        .follow_links(false)       // 是否跟随符号链接
        .same_file_system(true)    // 是否限制在同一文件系统
        .skip_stdout(true)         // 跳过 stdout（避免读取管道）

        // ===== 排序相关 =====
        .sort_by_file_name(|a, b| a.cmp(b))  // 按文件名排序

        // ===== 多路径 =====
        .add("tests")              // 添加额外的搜索路径
        .add("examples")

        .build();

    for entry in walker {
        // 处理每个条目
    }
}
```

**在 fd 源码中的应用：**
```rust
// fd 根据命令行参数配置 WalkBuilder
pub fn build_walker(config: &Config) -> Walk {
    let mut builder = WalkBuilder::new(&config.path);

    // 根据 fd 命令行选项配置
    builder
        .hidden(config.show_hidden)           // fd -H
        .git_ignore(!config.no_ignore)        // fd --no-ignore
        .git_global(!config.no_ignore_global) // fd --no-global-ignore
        .git_exclude(!config.no_ignore)
        .ignore(!config.no_ignore)
        .parents(!config.no_ignore_parent)    // fd --no-ignore-parent
        .max_depth(config.max_depth)          // fd -d/--max-depth
        .follow_links(config.follow_links)    // fd -L/--follow
        .same_file_system(config.one_file_system); // fd --one-file-system

    // 添加额外路径
    for path in &config.paths[1..] {
        builder.add(path);
    }

    builder.build()
}
```

---

### 核心概念2：WalkParallel - 并行遍历执行器 ⚡

**WalkParallel 提供多线程并行遍历，是 ignore crate 的性能核心。**

```rust
use ignore::{WalkBuilder, WalkState};
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::Arc;

fn main() {
    let file_count = Arc::new(AtomicUsize::new(0));

    // 创建并行遍历器
    let walker = WalkBuilder::new(".")
        .threads(4)  // 4 个工作线程
        .build_parallel();

    // run() 接受一个闭包工厂
    // 每个工作线程调用一次工厂，获取自己的处理闭包
    walker.run(|| {
        let count = file_count.clone();

        // 返回处理单个条目的闭包
        Box::new(move |entry| {
            if let Ok(entry) = entry {
                if entry.file_type().map(|t| t.is_file()).unwrap_or(false) {
                    count.fetch_add(1, Ordering::Relaxed);
                }
            }
            WalkState::Continue  // 继续遍历
        })
    });

    println!("共 {} 个文件", file_count.load(Ordering::Relaxed));
}
```

**WalkState 控制遍历流程：**

```rust
use ignore::{WalkBuilder, WalkState, DirEntry};

fn main() {
    WalkBuilder::new(".")
        .build_parallel()
        .run(|| {
            Box::new(|entry: Result<DirEntry, _>| {
                match entry {
                    Ok(entry) => {
                        let path = entry.path();

                        // 跳过 node_modules 目录
                        if path.ends_with("node_modules") {
                            return WalkState::Skip;  // 跳过此目录
                        }

                        // 找到目标后退出
                        if path.ends_with("target.txt") {
                            println!("Found: {}", path.display());
                            return WalkState::Quit;  // 停止所有遍历
                        }

                        println!("{}", path.display());
                        WalkState::Continue  // 继续遍历
                    }
                    Err(err) => {
                        eprintln!("Error: {}", err);
                        WalkState::Continue
                    }
                }
            })
        });
}
```

**WalkState 枚举：**
| 值 | 含义 |
|---|------|
| `Continue` | 继续正常遍历 |
| `Skip` | 跳过当前目录（不进入子目录） |
| `Quit` | 停止所有遍历 |

**在 fd 源码中的应用：**
```rust
use ignore::{WalkBuilder, WalkState, DirEntry};
use regex::Regex;
use std::sync::mpsc;

/// fd 的并行搜索实现（简化版）
pub fn parallel_search(
    pattern: Regex,
    root: &str,
    tx: mpsc::Sender<String>,
) {
    WalkBuilder::new(root)
        .threads(num_cpus::get())
        .build_parallel()
        .run(|| {
            let pattern = pattern.clone();
            let tx = tx.clone();

            Box::new(move |entry: Result<DirEntry, _>| {
                if let Ok(entry) = entry {
                    // 只处理文件
                    if !entry.file_type().map(|t| t.is_file()).unwrap_or(false) {
                        return WalkState::Continue;
                    }

                    let filename = entry.file_name().to_string_lossy();

                    if pattern.is_match(&filename) {
                        // 发送匹配结果到主线程
                        let _ = tx.send(entry.path().display().to_string());
                    }
                }
                WalkState::Continue
            })
        });
}
```

---

### 核心概念3：DirEntry - 目录条目 📁

**DirEntry 代表遍历过程中的单个文件或目录条目。**

```rust
use ignore::WalkBuilder;

fn main() {
    for entry in WalkBuilder::new(".").build() {
        if let Ok(entry) = entry {
            // 获取路径
            let path = entry.path();
            println!("路径: {}", path.display());

            // 获取文件名
            let name = entry.file_name();
            println!("文件名: {:?}", name);

            // 获取文件类型
            if let Some(file_type) = entry.file_type() {
                if file_type.is_file() {
                    println!("  -> 是文件");
                } else if file_type.is_dir() {
                    println!("  -> 是目录");
                } else if file_type.is_symlink() {
                    println!("  -> 是符号链接");
                }
            }

            // 获取深度
            let depth = entry.depth();
            println!("深度: {}", depth);

            // 获取元数据（可选，需要额外系统调用）
            if let Ok(metadata) = entry.metadata() {
                println!("大小: {} bytes", metadata.len());
            }
        }
    }
}
```

**DirEntry 关键方法：**

| 方法 | 返回类型 | 说明 |
|-----|---------|------|
| `path()` | `&Path` | 完整路径 |
| `file_name()` | `&OsStr` | 文件名 |
| `file_type()` | `Option<FileType>` | 文件类型 |
| `depth()` | `usize` | 相对于根的深度 |
| `metadata()` | `Result<Metadata>` | 文件元数据 |
| `into_path()` | `PathBuf` | 消费并返回路径 |

**在 fd 源码中的应用：**
```rust
use ignore::DirEntry;
use std::path::Path;

/// fd 的过滤器接口
pub trait Filter {
    fn matches(&self, entry: &DirEntry) -> bool;
}

/// 文件类型过滤器
pub struct TypeFilter {
    file_only: bool,
    dir_only: bool,
}

impl Filter for TypeFilter {
    fn matches(&self, entry: &DirEntry) -> bool {
        let file_type = match entry.file_type() {
            Some(t) => t,
            None => return false,
        };

        if self.file_only && !file_type.is_file() {
            return false;
        }
        if self.dir_only && !file_type.is_dir() {
            return false;
        }
        true
    }
}

/// 深度过滤器
pub struct DepthFilter {
    min_depth: usize,
    max_depth: usize,
}

impl Filter for DepthFilter {
    fn matches(&self, entry: &DirEntry) -> bool {
        let depth = entry.depth();
        depth >= self.min_depth && depth <= self.max_depth
    }
}
```

---

### 扩展概念4：Gitignore 规则 - 模式匹配语法 📜

**ignore crate 完整支持 gitignore 语法。**

```gitignore
# .gitignore 示例

# 注释以 # 开头

# 匹配文件名
*.log           # 所有 .log 文件
*.tmp           # 所有 .tmp 文件

# 匹配目录
node_modules/   # node_modules 目录（末尾 / 表示目录）
target/         # Rust target 目录

# 通配符
*.rs            # * 匹配任意字符（不含 /）
**/*.rs         # ** 匹配任意层级目录
src/**/*.rs     # src 下任意深度的 .rs 文件
test?.txt       # ? 匹配单个字符

# 否定模式
!important.log  # 不忽略 important.log（否定之前的规则）

# 转义
\#file.txt      # 匹配名为 #file.txt 的文件

# 根目录相对
/config.json    # 只匹配根目录的 config.json
```

**使用 ignore crate 直接匹配 gitignore 规则：**

```rust
use ignore::gitignore::{Gitignore, GitignoreBuilder};

fn main() {
    // 从文件构建
    let (gitignore, err) = Gitignore::new(".gitignore");
    if let Some(err) = err {
        eprintln!("Warning: {}", err);
    }

    // 手动构建
    let mut builder = GitignoreBuilder::new(".");
    builder.add_line(None, "*.log").unwrap();
    builder.add_line(None, "target/").unwrap();
    builder.add_line(None, "!important.log").unwrap();
    let gitignore = builder.build().unwrap();

    // 测试匹配
    use std::path::Path;
    use ignore::Match;

    let test_paths = vec![
        "debug.log",
        "important.log",
        "target/release/app",
        "src/main.rs",
    ];

    for path in test_paths {
        let matched = gitignore.matched(Path::new(path), false);
        match matched {
            Match::None => println!("{}: 不匹配任何规则", path),
            Match::Ignore(_) => println!("{}: 被忽略", path),
            Match::Whitelist(_) => println!("{}: 被白名单保护", path),
        }
    }
}
// 输出:
// debug.log: 被忽略
// important.log: 被白名单保护
// target/release/app: 被忽略
// src/main.rs: 不匹配任何规则
```

---

### 扩展概念5：自定义过滤器 - filter_entry 🔍

**WalkBuilder 支持自定义过滤逻辑。**

```rust
use ignore::{WalkBuilder, DirEntry};
use std::ffi::OsStr;

fn main() {
    // 自定义过滤：只遍历 Rust 相关文件
    let walker = WalkBuilder::new(".")
        .filter_entry(|entry: &DirEntry| {
            // 返回 false 跳过此条目
            let name = entry.file_name();

            // 跳过以 . 开头的隐藏文件/目录
            if name.to_string_lossy().starts_with('.') {
                return false;
            }

            // 跳过 target 目录
            if name == OsStr::new("target") {
                return false;
            }

            // 对于文件，只保留 .rs 和 .toml
            if let Some(ft) = entry.file_type() {
                if ft.is_file() {
                    let name_str = name.to_string_lossy();
                    return name_str.ends_with(".rs")
                        || name_str.ends_with(".toml");
                }
            }

            true  // 目录继续遍历
        })
        .build();

    for entry in walker {
        if let Ok(entry) = entry {
            println!("{}", entry.path().display());
        }
    }
}
```

**filter_entry vs gitignore：**

| 特性 | filter_entry | gitignore |
|-----|--------------|-----------|
| 配置方式 | 代码逻辑 | 文件规则 |
| 灵活性 | 完全自定义 | 模式匹配 |
| 性能 | 每个条目调用 | 预编译规则 |
| 使用场景 | 复杂条件过滤 | 标准忽略规则 |

---

### 扩展概念6：多路径遍历 - add() 📂

**WalkBuilder 支持同时遍历多个路径。**

```rust
use ignore::WalkBuilder;

fn main() {
    // 遍历多个目录
    let walker = WalkBuilder::new("src")
        .add("tests")
        .add("examples")
        .add("benches")
        .build();

    for entry in walker {
        if let Ok(entry) = entry {
            println!("{}", entry.path().display());
        }
    }
}
```

**fd 的多路径支持：**
```bash
# fd 支持搜索多个目录
fd "\.rs$" src tests examples

# 等价于 WalkBuilder::new("src").add("tests").add("examples")
```

---

### 扩展概念7：符号链接处理 - follow_links 🔗

**ignore crate 提供符号链接处理选项。**

```rust
use ignore::WalkBuilder;

fn main() {
    // 跟随符号链接（默认不跟随）
    let walker = WalkBuilder::new(".")
        .follow_links(true)
        .build();

    for entry in walker {
        if let Ok(entry) = entry {
            // 检查是否是符号链接
            if let Some(ft) = entry.file_type() {
                if ft.is_symlink() {
                    println!("符号链接: {}", entry.path().display());
                }
            }
        }
    }
}
```

**注意事项：**
- 跟随符号链接可能导致循环遍历
- ignore crate 内置循环检测
- fd 通过 `-L/--follow` 选项控制

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 fd 源码阅读：

### 4.1 WalkBuilder 基本创建

```rust
use ignore::WalkBuilder;

// 最简形式
let walker = WalkBuilder::new(".").build();

// 遍历所有条目
for entry in walker {
    if let Ok(entry) = entry {
        println!("{}", entry.path().display());
    }
}
```

### 4.2 常用配置选项

```rust
use ignore::WalkBuilder;

let walker = WalkBuilder::new(".")
    .hidden(true)          // 包含隐藏文件（fd -H）
    .git_ignore(false)     // 禁用 gitignore（fd --no-ignore）
    .max_depth(Some(3))    // 限制深度（fd -d 3）
    .build();
```

### 4.3 并行遍历

```rust
use ignore::{WalkBuilder, WalkState};
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

let count = Arc::new(AtomicUsize::new(0));

WalkBuilder::new(".")
    .threads(4)
    .build_parallel()
    .run(|| {
        let count = count.clone();
        Box::new(move |entry| {
            if entry.is_ok() {
                count.fetch_add(1, Ordering::Relaxed);
            }
            WalkState::Continue
        })
    });

println!("遍历了 {} 个条目", count.load(Ordering::Relaxed));
```

### 4.4 获取文件信息

```rust
use ignore::WalkBuilder;

for entry in WalkBuilder::new(".").build() {
    if let Ok(entry) = entry {
        // 路径
        let path = entry.path();

        // 文件名
        let name = entry.file_name();

        // 是否是文件/目录
        let is_file = entry.file_type()
            .map(|t| t.is_file())
            .unwrap_or(false);

        // 深度
        let depth = entry.depth();
    }
}
```

### 4.5 WalkState 控制流程

```rust
use ignore::{WalkBuilder, WalkState};

WalkBuilder::new(".")
    .build_parallel()
    .run(|| {
        Box::new(|entry| {
            match entry {
                Ok(e) => {
                    if e.path().ends_with("stop.txt") {
                        WalkState::Quit     // 停止所有遍历
                    } else if e.path().ends_with("skip_dir") {
                        WalkState::Skip     // 跳过此目录
                    } else {
                        WalkState::Continue // 继续
                    }
                }
                Err(_) => WalkState::Continue,
            }
        })
    });
```

**这些知识足以：**
- 理解 fd 源码中的 WalkBuilder 配置
- 理解并行遍历的工作方式
- 理解文件过滤的实现原理
- 为学习 fd 的 walk.rs 模块打基础

---

## 5. 【1个类比】

### 类比1：WalkBuilder = Node.js fs-extra 配置对象 🎨

**ignore 的 WalkBuilder 类似于 Node.js 中配置递归读取目录的选项对象。**

```javascript
// Node.js 使用 fs-extra 递归遍历
const fs = require('fs-extra');
const path = require('path');

async function walkDir(dir, options = {}) {
    const {
        hidden = false,      // 类似 .hidden(false)
        maxDepth = Infinity, // 类似 .max_depth()
        followLinks = false, // 类似 .follow_links()
        filter = () => true, // 类似 .filter_entry()
    } = options;

    const files = await fs.readdir(dir, { withFileTypes: true });
    // ...
}
```

```rust
// Rust ignore crate
use ignore::WalkBuilder;

let walker = WalkBuilder::new(".")
    .hidden(false)
    .max_depth(Some(10))
    .follow_links(false)
    .filter_entry(|e| true)
    .build();
```

---

### 类比2：WalkParallel = Web Workers 并行处理 ⚡

**WalkParallel 类似于使用 Web Workers 并行处理任务。**

```javascript
// JavaScript Web Workers 并行处理
const workers = [];
for (let i = 0; i < 4; i++) {
    const worker = new Worker('walker.js');
    worker.onmessage = (e) => {
        console.log('Found:', e.data);
    };
    workers.push(worker);
}

// 分发目录给不同 worker
directories.forEach((dir, i) => {
    workers[i % 4].postMessage(dir);
});
```

```rust
// Rust ignore crate 并行遍历
use ignore::{WalkBuilder, WalkState};

WalkBuilder::new(".")
    .threads(4)  // 4 个工作线程（类似 4 个 Web Workers）
    .build_parallel()
    .run(|| {
        // 每个线程有自己的处理闭包（类似每个 Worker 的 onmessage）
        Box::new(|entry| {
            if let Ok(e) = entry {
                println!("Found: {}", e.path().display());
            }
            WalkState::Continue
        })
    });
```

---

### 类比3：.gitignore = .npmignore / .dockerignore 📝

**gitignore 规则与 npm/docker 的 ignore 文件完全相同。**

```bash
# .npmignore / .gitignore / .dockerignore 语法相同

# 忽略目录
node_modules/
dist/
.cache/

# 忽略文件类型
*.log
*.tmp

# 通配符
**/*.test.js

# 否定
!important.log
```

```rust
// ignore crate 可以解析这些文件
use ignore::WalkBuilder;

let walker = WalkBuilder::new(".")
    .add_ignore(".npmignore")   // 添加自定义 ignore 文件
    .add_ignore(".dockerignore")
    .build();
```

---

### 类比4：DirEntry = Node.js fs.Dirent 📁

**ignore 的 DirEntry 类似于 Node.js 的 fs.Dirent 对象。**

```javascript
// Node.js fs.Dirent
const fs = require('fs');

const files = fs.readdirSync('.', { withFileTypes: true });
for (const dirent of files) {
    console.log(dirent.name);        // 文件名
    console.log(dirent.isFile());    // 是否是文件
    console.log(dirent.isDirectory()); // 是否是目录
}
```

```rust
// Rust ignore DirEntry
use ignore::WalkBuilder;

for entry in WalkBuilder::new(".").build() {
    if let Ok(entry) = entry {
        println!("{:?}", entry.file_name());  // 文件名
        let is_file = entry.file_type()
            .map(|t| t.is_file())
            .unwrap_or(false);
        let is_dir = entry.file_type()
            .map(|t| t.is_dir())
            .unwrap_or(false);
    }
}
```

---

### 类比5：WalkState = Promise 链控制 🔄

**WalkState 控制遍历流程，类似于 Promise 链的流程控制。**

```javascript
// JavaScript Promise 链控制
async function processItems(items) {
    for (const item of items) {
        if (shouldSkip(item)) {
            continue;  // 类似 WalkState::Skip
        }
        if (shouldStop(item)) {
            break;     // 类似 WalkState::Quit
        }
        await process(item);  // 类似 WalkState::Continue
    }
}
```

```rust
// Rust WalkState
use ignore::{WalkBuilder, WalkState};

WalkBuilder::new(".")
    .build_parallel()
    .run(|| {
        Box::new(|entry| {
            if should_skip(&entry) {
                WalkState::Skip     // 跳过此目录
            } else if should_stop(&entry) {
                WalkState::Quit     // 停止遍历
            } else {
                process(&entry);
                WalkState::Continue // 继续
            }
        })
    });
```

---

### 类比总结表

| ignore 概念 | 前端/Node.js 类比 | 相似点 |
|------------|------------------|-------|
| WalkBuilder | fs-extra 配置对象 | Builder 模式配置 |
| WalkParallel | Web Workers | 并行任务处理 |
| .gitignore | .npmignore/.dockerignore | 相同的语法规则 |
| DirEntry | fs.Dirent | 文件条目信息 |
| WalkState | Promise 流程控制 | Continue/Skip/Stop |
| filter_entry | Array.filter() | 条件过滤 |
| max_depth | 递归深度限制 | 防止无限递归 |

---

## 6. 【反直觉点】

### 误区1："ignore crate 只是读取 .gitignore 文件" ❌

**为什么错？**
- ignore crate 的核心价值是**并行目录遍历**
- gitignore 支持只是功能之一
- 即使不需要 gitignore，ignore 的并行遍历也比 walkdir 快

**为什么人们容易这样错？**
- crate 名字叫 "ignore"，暗示只做忽略/过滤
- 文档首先介绍 gitignore 功能
- 没有深入了解 WalkParallel 的能力

**正确理解：**
```rust
// ignore crate 的两大核心能力

// 能力1：gitignore 规则（不是全部）
use ignore::gitignore::Gitignore;

// 能力2：并行遍历（常被忽视但更重要！）
use ignore::{WalkBuilder, WalkState};

// 对比：即使禁用所有 ignore 规则，ignore crate 仍然有价值
let walker = WalkBuilder::new(".")
    .git_ignore(false)      // 禁用 gitignore
    .hidden(true)           // 包含隐藏文件
    .ignore(false)          // 禁用 .ignore
    .threads(8)             // 但仍然使用并行遍历！
    .build_parallel();
```

---

### 误区2："WalkParallel 的回调在主线程执行" ❌

**为什么错？**
- 闭包工厂在主线程调用，但返回的闭包在工作线程执行
- 每个工作线程有自己的闭包实例
- 共享状态需要使用 Arc/Mutex 等同步原语

**为什么人们容易这样错？**
- 其他语言（如 JavaScript）的回调通常在主线程
- 代码看起来像普通回调模式
- 没注意到闭包工厂模式

**正确理解：**
```rust
use ignore::{WalkBuilder, WalkState};
use std::sync::{Arc, Mutex};

fn main() {
    // ❌ 错误：直接使用非线程安全的类型
    // let results = Vec::new();  // 编译错误！

    // ✅ 正确：使用 Arc<Mutex<T>> 共享状态
    let results = Arc::new(Mutex::new(Vec::new()));

    WalkBuilder::new(".")
        .threads(4)
        .build_parallel()
        .run(|| {
            // 这个闭包工厂在主线程调用 4 次
            // 每次返回一个新的闭包给工作线程

            let results = results.clone();  // 克隆 Arc

            Box::new(move |entry| {
                // 这个闭包在工作线程执行！
                if let Ok(e) = entry {
                    let path = e.path().to_string_lossy().to_string();

                    // 需要加锁访问共享数据
                    results.lock().unwrap().push(path);
                }
                WalkState::Continue
            })
        });

    println!("找到 {} 个文件", results.lock().unwrap().len());
}
```

---

### 误区3："ignore 比 walkdir 慢（因为要解析 gitignore 规则）" ❌

**为什么错？**
- 并行遍历带来的加速远超规则解析的开销
- gitignore 规则只在进入目录时解析一次
- 规则匹配是 O(n) 复杂度，n 是规则数量

**为什么人们容易这样错？**
- 直觉上"多做事情 = 更慢"
- 没有实际测试性能
- 忽略了并行化的威力

**正确理解：**
```rust
// 性能对比测试

use ignore::WalkBuilder;
use walkdir::WalkDir;
use std::time::Instant;

fn main() {
    let path = "/path/to/large/directory";

    // walkdir 单线程
    let start = Instant::now();
    let count1: usize = WalkDir::new(path).into_iter().count();
    let walkdir_time = start.elapsed();

    // ignore 并行（禁用 gitignore 以公平对比）
    let start = Instant::now();
    let count2 = std::sync::atomic::AtomicUsize::new(0);
    WalkBuilder::new(path)
        .git_ignore(false)
        .threads(8)
        .build_parallel()
        .run(|| {
            let count = &count2;
            Box::new(move |_| {
                count.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
                ignore::WalkState::Continue
            })
        });
    let ignore_time = start.elapsed();

    println!("walkdir: {:?} ({} entries)", walkdir_time, count1);
    println!("ignore:  {:?} ({} entries)", ignore_time,
             count2.load(std::sync::atomic::Ordering::Relaxed));

    // 典型结果（8核 CPU，100万文件）：
    // walkdir: 25s
    // ignore:  4s (快 6 倍！)
}
```

**性能对比总结：**

| 场景 | walkdir | ignore (8 threads) |
|-----|---------|-------------------|
| 小目录（< 1000 文件）| ~相同 | ~相同 |
| 中目录（1万-10万文件）| 1x | 3-5x 更快 |
| 大目录（> 100万文件）| 1x | 5-8x 更快 |

---

## 7. 【实战代码】

```rust
//! ignore crate 实战示例
//!
//! 运行: cargo run
//!
//! Cargo.toml 依赖:
//! [dependencies]
//! ignore = "0.4"
//! regex = "1"
//! num_cpus = "1"

use ignore::{WalkBuilder, WalkState, DirEntry};
use regex::Regex;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::{Arc, Mutex};
use std::time::Instant;

fn main() {
    println!("===== ignore crate 实战示例 =====\n");

    // ===== 1. 基本遍历 =====
    println!("--- 1. 基本遍历（顺序）---");
    basic_walk();

    // ===== 2. 并行遍历 =====
    println!("\n--- 2. 并行遍历 ---");
    parallel_walk();

    // ===== 3. 带过滤的遍历 =====
    println!("\n--- 3. 带过滤的遍历 ---");
    filtered_walk();

    // ===== 4. 模拟 fd 搜索 =====
    println!("\n--- 4. 模拟 fd 搜索 ---");
    fd_like_search();

    // ===== 5. 性能对比 =====
    println!("\n--- 5. 性能对比 ---");
    performance_comparison();

    // ===== 6. gitignore 规则示例 =====
    println!("\n--- 6. gitignore 规则 ---");
    gitignore_demo();
}

/// 1. 基本顺序遍历
fn basic_walk() {
    let mut count = 0;

    for entry in WalkBuilder::new(".")
        .max_depth(Some(2))  // 限制深度为 2
        .hidden(false)       // 不包含隐藏文件
        .build()
    {
        if let Ok(entry) = entry {
            if count < 5 {  // 只打印前 5 个
                println!("  {}", entry.path().display());
            }
            count += 1;
        }
    }

    println!("  ... 共 {} 个条目", count);
}

/// 2. 并行遍历
fn parallel_walk() {
    let file_count = Arc::new(AtomicUsize::new(0));
    let dir_count = Arc::new(AtomicUsize::new(0));

    let fc = file_count.clone();
    let dc = dir_count.clone();

    WalkBuilder::new(".")
        .hidden(false)
        .threads(num_cpus::get())
        .build_parallel()
        .run(|| {
            let fc = fc.clone();
            let dc = dc.clone();

            Box::new(move |entry: Result<DirEntry, _>| {
                if let Ok(entry) = entry {
                    if let Some(ft) = entry.file_type() {
                        if ft.is_file() {
                            fc.fetch_add(1, Ordering::Relaxed);
                        } else if ft.is_dir() {
                            dc.fetch_add(1, Ordering::Relaxed);
                        }
                    }
                }
                WalkState::Continue
            })
        });

    println!("  文件: {} 个", file_count.load(Ordering::Relaxed));
    println!("  目录: {} 个", dir_count.load(Ordering::Relaxed));
}

/// 3. 带过滤的遍历
fn filtered_walk() {
    let mut rs_files = Vec::new();

    for entry in WalkBuilder::new(".")
        .hidden(false)
        .filter_entry(|e| {
            // 跳过 target 目录
            let name = e.file_name().to_string_lossy();
            !name.starts_with("target")
        })
        .build()
    {
        if let Ok(entry) = entry {
            let path = entry.path();

            // 只收集 .rs 文件
            if path.extension().map(|e| e == "rs").unwrap_or(false) {
                rs_files.push(path.display().to_string());
            }
        }
    }

    println!("  找到 {} 个 .rs 文件:", rs_files.len());
    for (i, file) in rs_files.iter().take(5).enumerate() {
        println!("    {}. {}", i + 1, file);
    }
    if rs_files.len() > 5 {
        println!("    ... 还有 {} 个", rs_files.len() - 5);
    }
}

/// 4. 模拟 fd 搜索逻辑
fn fd_like_search() {
    // 模拟 fd 命令: fd "\.md$" --type f
    let pattern = Regex::new(r"\.md$").unwrap();
    let results = Arc::new(Mutex::new(Vec::new()));

    let results_clone = results.clone();

    WalkBuilder::new(".")
        .hidden(false)
        .git_ignore(true)
        .threads(num_cpus::get())
        .build_parallel()
        .run(|| {
            let pattern = pattern.clone();
            let results = results_clone.clone();

            Box::new(move |entry: Result<DirEntry, _>| {
                if let Ok(entry) = entry {
                    // 只处理文件
                    let is_file = entry.file_type()
                        .map(|t| t.is_file())
                        .unwrap_or(false);

                    if is_file {
                        let filename = entry.file_name().to_string_lossy();

                        // 正则匹配
                        if pattern.is_match(&filename) {
                            let path = entry.path().display().to_string();
                            results.lock().unwrap().push(path);
                        }
                    }
                }
                WalkState::Continue
            })
        });

    let results = results.lock().unwrap();
    println!("  搜索结果 (*.md 文件):");
    for (i, path) in results.iter().take(10).enumerate() {
        println!("    {}. {}", i + 1, path);
    }
    if results.len() > 10 {
        println!("    ... 还有 {} 个", results.len() - 10);
    }
}

/// 5. 性能对比
fn performance_comparison() {
    let path = ".";

    // 顺序遍历
    let start = Instant::now();
    let seq_count: usize = WalkBuilder::new(path)
        .hidden(true)
        .git_ignore(false)
        .build()
        .count();
    let seq_time = start.elapsed();

    // 并行遍历
    let start = Instant::now();
    let par_count = AtomicUsize::new(0);
    WalkBuilder::new(path)
        .hidden(true)
        .git_ignore(false)
        .threads(num_cpus::get())
        .build_parallel()
        .run(|| {
            let count = &par_count;
            Box::new(move |_| {
                count.fetch_add(1, Ordering::Relaxed);
                WalkState::Continue
            })
        });
    let par_time = start.elapsed();

    println!("  顺序遍历: {:?} ({} 条目)", seq_time, seq_count);
    println!("  并行遍历: {:?} ({} 条目)", par_time,
             par_count.load(Ordering::Relaxed));
    println!("  使用 {} 个 CPU 核心", num_cpus::get());

    if seq_time > par_time {
        let speedup = seq_time.as_secs_f64() / par_time.as_secs_f64();
        println!("  并行加速比: {:.2}x", speedup);
    }
}

/// 6. gitignore 规则演示
fn gitignore_demo() {
    use ignore::gitignore::GitignoreBuilder;
    use std::path::Path;

    // 手动构建 gitignore 规则
    let mut builder = GitignoreBuilder::new(".");
    builder.add_line(None, "*.log").unwrap();
    builder.add_line(None, "target/").unwrap();
    builder.add_line(None, "node_modules/").unwrap();
    builder.add_line(None, "!important.log").unwrap();

    let gitignore = builder.build().unwrap();

    // 测试匹配
    let test_cases = vec![
        ("debug.log", false),        // 是目录吗？否
        ("important.log", false),    // 被 ! 排除
        ("target/release", true),    // 是目录
        ("src/main.rs", false),      // 不匹配任何规则
    ];

    println!("  gitignore 规则测试:");
    for (path, is_dir) in test_cases {
        let matched = gitignore.matched(Path::new(path), is_dir);
        let status = match matched {
            ignore::Match::None => "不忽略",
            ignore::Match::Ignore(_) => "被忽略",
            ignore::Match::Whitelist(_) => "白名单",
        };
        println!("    {} -> {}", path, status);
    }
}
```

**运行输出示例：**
```
===== ignore crate 实战示例 =====

--- 1. 基本遍历（顺序）---
  .
  ./Cargo.toml
  ./src
  ./src/main.rs
  ./README.md
  ... 共 42 个条目

--- 2. 并行遍历 ---
  文件: 35 个
  目录: 7 个

--- 3. 带过滤的遍历 ---
  找到 3 个 .rs 文件:
    1. ./src/main.rs
    2. ./src/lib.rs
    3. ./tests/integration.rs

--- 4. 模拟 fd 搜索 ---
  搜索结果 (*.md 文件):
    1. ./README.md
    2. ./docs/guide.md
    3. ./CHANGELOG.md

--- 5. 性能对比 ---
  顺序遍历: 12ms (42 条目)
  并行遍历: 5ms (42 条目)
  使用 8 个 CPU 核心
  并行加速比: 2.40x

--- 6. gitignore 规则 ---
  gitignore 规则测试:
    debug.log -> 被忽略
    important.log -> 白名单
    target/release -> 被忽略
    src/main.rs -> 不忽略
```

---

## 8. 【面试必问】

### 问题："ignore crate 和 walkdir 的区别是什么？为什么 fd 选择 ignore？"

**普通回答（❌ 不出彩）：**
> "ignore 支持 .gitignore，walkdir 不支持。fd 需要忽略 gitignore 里的文件，所以用 ignore。"

**出彩回答（✅ 推荐）：**

> **ignore 和 walkdir 有三个关键区别：**
>
> **1. 并行遍历能力**
>
> walkdir 是单线程顺序遍历，ignore 内置并行遍历支持。在大型代码库中，ignore 可以利用多核 CPU，性能提升 3-8 倍。fd 作为高性能工具，这是选择 ignore 的主要原因。
>
> ```rust
> // walkdir - 单线程
> for entry in WalkDir::new(path) { ... }
>
> // ignore - 多线程
> WalkBuilder::new(path)
>     .threads(8)
>     .build_parallel()
>     .run(|| { ... });
> ```
>
> **2. gitignore 集成**
>
> ignore 原生支持 .gitignore、.git/info/exclude、全局 gitignore，而且正确处理规则优先级和否定模式。用 walkdir 要手动实现这些，代码量大且容易出错。
>
> **3. 来源和可靠性**
>
> ignore 是从 ripgrep 提取的库，经过大规模实战验证。ripgrep 和 fd 是同一作者，他们共享这个基础设施是很自然的选择。
>
> **fd 的技术栈：**
> ```
> fd CLI
>   ├── ignore crate (遍历 + 过滤)
>   │     └── walkdir crate (底层遍历)
>   ├── regex crate (模式匹配)
>   └── clap crate (命令行解析)
> ```
>
> 实际上 ignore 内部也使用 walkdir 作为顺序遍历的后端，所以它是 walkdir 的增强版，不是替代品。

**为什么这个回答出彩？**
1. ✅ 指出并行遍历是主要区别（不只是 gitignore）
2. ✅ 提供了代码对比
3. ✅ 说明了技术选型的背景（ripgrep 作者）
4. ✅ 展示了对 fd 架构的理解

---

## 9. 【化骨绵掌】

### 卡片1：ignore crate 是什么 🎯

**一句话：** ignore 是 Rust 的文件系统遍历库，提供 gitignore 规则支持和并行遍历能力。

**来源：** 从 ripgrep 项目提取，fd 和 ripgrep 共用这个库。

**核心能力：**
```rust
use ignore::WalkBuilder;

// 两大能力：
// 1. gitignore 规则 - 自动过滤
// 2. 并行遍历 - 利用多核
let walker = WalkBuilder::new(".")
    .git_ignore(true)   // 能力1
    .threads(8)         // 能力2
    .build_parallel();
```

**应用：** fd 用 ignore 遍历文件系统，是搜索的核心引擎。

---

### 卡片2：WalkBuilder 基础 🔧

**一句话：** WalkBuilder 是配置遍历行为的入口，采用 Builder 模式。

**基本用法：**
```rust
use ignore::WalkBuilder;

// 最简形式
let walker = WalkBuilder::new(".").build();

// 配置形式
let walker = WalkBuilder::new(".")
    .hidden(true)           // 包含隐藏文件
    .max_depth(Some(5))     // 最大深度
    .git_ignore(false)      // 禁用 gitignore
    .build();

for entry in walker {
    // 处理每个条目
}
```

**应用：** fd 根据命令行参数（-H, --no-ignore, -d）配置 WalkBuilder。

---

### 卡片3：并行遍历原理 ⚡

**一句话：** WalkParallel 使用工作线程池并行遍历不同子目录。

**关键模式：闭包工厂**
```rust
use ignore::{WalkBuilder, WalkState};

WalkBuilder::new(".")
    .threads(4)
    .build_parallel()
    .run(|| {
        // 这是闭包工厂，被调用 4 次
        // 每个线程获得自己的闭包实例

        Box::new(|entry| {
            // 这个闭包在工作线程执行
            if let Ok(e) = entry {
                println!("{}", e.path().display());
            }
            WalkState::Continue
        })
    });
```

**注意：** 共享状态需要 Arc/Mutex，因为闭包在不同线程执行。

---

### 卡片4：DirEntry 使用 📁

**一句话：** DirEntry 是单个文件/目录条目，提供路径、类型、深度等信息。

**常用方法：**
```rust
use ignore::WalkBuilder;

for entry in WalkBuilder::new(".").build() {
    if let Ok(entry) = entry {
        let path = entry.path();           // 完整路径
        let name = entry.file_name();      // 文件名
        let depth = entry.depth();         // 相对深度

        // 文件类型
        if let Some(ft) = entry.file_type() {
            if ft.is_file() { /* ... */ }
            if ft.is_dir() { /* ... */ }
        }

        // 元数据（需要额外系统调用）
        if let Ok(meta) = entry.metadata() {
            let size = meta.len();
        }
    }
}
```

**应用：** fd 用 DirEntry 获取文件名进行正则匹配。

---

### 卡片5：gitignore 规则 📜

**一句话：** ignore crate 完整支持 gitignore 语法，包括通配符、否定、目录匹配。

**语法速查：**
```gitignore
*.log         # 匹配所有 .log 文件
target/       # 匹配 target 目录
**/test.rs    # 任意深度的 test.rs
!important.*  # 否定（不忽略）
\#file        # 转义
```

**规则优先级：**
```
1. 命令行 --ignore-file
2. 当前目录 .gitignore
3. 父目录 .gitignore（向上查找）
4. .git/info/exclude
5. 全局 ~/.gitignore
```

**应用：** fd 默认尊重所有 gitignore 规则，--no-ignore 禁用。

---

### 卡片6：隐藏文件处理 👁️

**一句话：** hidden() 方法控制是否遍历以 `.` 开头的隐藏文件/目录。

**配置方式：**
```rust
use ignore::WalkBuilder;

// 默认不包含隐藏文件
let walker = WalkBuilder::new(".")
    .hidden(false)  // 默认值，跳过隐藏文件
    .build();

// 包含隐藏文件
let walker = WalkBuilder::new(".")
    .hidden(true)   // 包含 .git, .env 等
    .build();
```

**fd 对应选项：**
```bash
fd pattern        # 默认跳过隐藏文件
fd -H pattern     # -H/--hidden 包含隐藏文件
```

---

### 卡片7：深度和过滤控制 📏

**一句话：** max_depth() 限制遍历深度，filter_entry() 自定义过滤逻辑。

**深度控制：**
```rust
use ignore::WalkBuilder;

let walker = WalkBuilder::new(".")
    .max_depth(Some(3))  // 最多遍历 3 层
    .build();
```

**自定义过滤：**
```rust
use ignore::WalkBuilder;

let walker = WalkBuilder::new(".")
    .filter_entry(|entry| {
        let name = entry.file_name().to_string_lossy();
        // 返回 false 跳过
        !name.contains("test")
    })
    .build();
```

**fd 对应选项：**
```bash
fd -d 3 pattern   # --max-depth 3
fd -E "*.test.*"  # --exclude 排除模式
```

---

### 卡片8：WalkState 状态控制 🚦

**一句话：** WalkState 枚举控制遍历流程：继续、跳过、退出。

**三种状态：**
```rust
use ignore::{WalkBuilder, WalkState};

WalkBuilder::new(".")
    .build_parallel()
    .run(|| {
        Box::new(|entry| {
            if let Ok(e) = entry {
                let path = e.path();

                // 跳过 node_modules（不进入子目录）
                if path.ends_with("node_modules") {
                    return WalkState::Skip;
                }

                // 找到目标后退出
                if path.ends_with("target.txt") {
                    return WalkState::Quit;
                }
            }

            WalkState::Continue  // 继续正常遍历
        })
    });
```

**应用：** fd 在找到足够结果后可以提前退出（--max-results）。

---

### 卡片9：fd 中的应用 🔍

**一句话：** fd 使用 ignore crate 作为遍历核心，结合 regex 实现文件搜索。

**fd 架构简图：**
```
命令行参数 (clap)
       ↓
WalkBuilder 配置
       ↓
并行遍历 (ignore)
       ↓
正则匹配 (regex)
       ↓
结果输出
```

**简化的 fd 核心逻辑：**
```rust
use ignore::{WalkBuilder, WalkState};
use regex::Regex;

pub fn fd_search(pattern: &str, path: &str, hidden: bool) {
    let regex = Regex::new(pattern).unwrap();

    WalkBuilder::new(path)
        .hidden(hidden)
        .threads(num_cpus::get())
        .build_parallel()
        .run(|| {
            let re = regex.clone();
            Box::new(move |entry| {
                if let Ok(e) = entry {
                    let name = e.file_name().to_string_lossy();
                    if re.is_match(&name) {
                        println!("{}", e.path().display());
                    }
                }
                WalkState::Continue
            })
        });
}
```

---

### 卡片10：性能优化技巧 🚀

**一句话：** 合理配置线程数、减少锁竞争、使用 channel 是并行遍历的优化关键。

**技巧1：线程数配置**
```rust
// 使用 CPU 核心数
.threads(num_cpus::get())

// 对于 IO 密集型，可以超配
.threads(num_cpus::get() * 2)
```

**技巧2：减少锁竞争**
```rust
// ❌ 频繁加锁
results.lock().unwrap().push(path);

// ✅ 使用 channel，无锁
tx.send(path).unwrap();
```

**技巧3：批量处理**
```rust
// ❌ 每个文件单独处理
for entry in walker { process(entry); }

// ✅ 收集后批量处理
let paths: Vec<_> = walker.collect();
paths.par_iter().for_each(|p| process(p));
```

**fd 的优化：**
- 使用 channel 收集结果（避免锁）
- 批量排序输出（减少 IO）
- 延迟计算（只在需要时获取 metadata）

---

## 10. 【一句话总结】

**ignore 是 Rust 的 gitignore 规则处理与并行目录遍历库，提供高性能的文件系统遍历和智能过滤能力，fd 依赖它实现每秒数万文件的搜索速度和自动 .gitignore 支持。**

---

## 附录

### 学习检查清单

- [ ] 理解 WalkBuilder 的配置选项
- [ ] 掌握 WalkParallel 的闭包工厂模式
- [ ] 能使用 DirEntry 获取文件信息
- [ ] 了解 WalkState 控制遍历流程
- [ ] 理解 gitignore 规则语法
- [ ] 能编写并行文件搜索代码
- [ ] 理解 ignore vs walkdir 的区别

### 下一步学习

1. **walkdir crate**：了解底层遍历实现
2. **crossbeam crate**：更高级的并发原语
3. **fd 源码 walk.rs**：看真实的搜索实现

### 参考资源

- [ignore crate 文档](https://docs.rs/ignore)
- [fd 源码](https://github.com/sharkdp/fd)
- [ripgrep 源码](https://github.com/BurntSushi/ripgrep)
- [gitignore 语法](https://git-scm.com/docs/gitignore)
