# filter过滤逻辑

> Rust fd 源码学习 - 原子化知识点 06-05

---

## 1. 【30字核心】

**filter 模块是 fd 的"筛选器"，通过文件类型、大小、时间、扩展名、正则/glob 等多维条件组合过滤搜索结果，采用短路求值和快速过滤优先策略实现高效精准匹配。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### filter 过滤逻辑的第一性原理

#### 1. 最基础的定义

**过滤 = 根据条件判断是否保留**

仅此而已！任何过滤系统的本质都是：

```
输入数据 → 条件判断 → 保留 / 排除
```

在 fd 的上下文中：

```
文件条目（DirEntry）→ 多条件检查 → 匹配则输出 / 不匹配则跳过
```

#### 2. 为什么需要过滤？

**核心问题：遍历得到成千上万个文件，用户只需要其中一小部分**

考虑一个典型项目：
```
my-project/
├── node_modules/     # 50,000+ 文件
├── target/           # 10,000+ 文件
├── .git/             # 5,000+ 文件
├── src/              # 100 个 .rs 文件
├── docs/             # 50 个 .md 文件
└── tests/            # 30 个 .rs 文件
```

用户需求：**找到所有 .rs 文件**

没有过滤：输出 65,000+ 文件
有过滤：输出 130 个 .rs 文件

**过滤 = 从海量数据中精准定位目标**

#### 3. filter 模块的三层价值

##### 价值1：精准定位（Precision）

```
用户意图: "找大于 1MB 的图片文件"

翻译为过滤条件:
├── 文件类型 = 文件（不是目录）
├── 扩展名 ∈ {jpg, png, gif, webp}
└── 大小 > 1MB
```

##### 价值2：减少噪音（Noise Reduction）

```
搜索 "config" 相关文件:

不过滤:
├── node_modules/pkg1/config.js
├── node_modules/pkg2/config.json
├── ... (成百上千个 node_modules 中的 config)
└── src/config.rs  ← 真正需要的

过滤后 (-E node_modules):
└── src/config.rs  ← 直接定位
```

##### 价值3：提高效率（Efficiency）

```
过滤策略:
1. 快速过滤优先：文件类型检查 O(1) vs 正则匹配 O(n)
2. 短路求值：一旦不匹配立即返回，不继续检查
3. 提前剪枝：跳过整个不需要的目录

结果：减少 90%+ 的无效处理
```

#### 4. 从第一性原理推导 fd 的 filter 设计

**推理链：**

```
1. 用户需要从大量文件中找到特定文件
   ↓
2. 需要多种过滤条件（类型、大小、时间、名称...）
   ↓
3. 每种条件是独立的过滤器
   ↓
4. 多个过滤器需要组合（AND/OR 逻辑）
   ↓
5. 组合顺序影响性能 → 快速过滤优先
   ↓
6. 一旦不匹配应立即返回 → 短路求值
   ↓
7. 正则/glob 需要预编译 → 避免重复编译
   ↓
8. 形成高效的过滤链架构
```

**fd filter 的核心架构：**

```
┌─────────────────────────────────────────────────────────────┐
│                      FilterChain                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   DirEntry ─────────────────────────────────────────────→   │
│       │                                                      │
│       ▼                                                      │
│   ┌─────────────┐  快速                                      │
│   │ 文件类型    │  O(1)    ──× 不匹配 → 返回 false          │
│   │ -t f/d/l    │           │                               │
│   └──────┬──────┘           ✓                               │
│          │                  │                               │
│          ▼                  │                               │
│   ┌─────────────┐  快速     │                               │
│   │ 扩展名      │  O(1)    ──× 不匹配 → 返回 false          │
│   │ -e rs       │           │                               │
│   └──────┬──────┘           ✓                               │
│          │                  │                               │
│          ▼                  │                               │
│   ┌─────────────┐  需要     │                               │
│   │ 大小过滤    │  metadata ──× 不匹配 → 返回 false          │
│   │ -S +1M      │           │                               │
│   └──────┬──────┘           ✓                               │
│          │                  │                               │
│          ▼                  │                               │
│   ┌─────────────┐  需要     │                               │
│   │ 时间过滤    │  metadata ──× 不匹配 → 返回 false          │
│   │ --changed   │           │                               │
│   └──────┬──────┘           ✓                               │
│          │                  │                               │
│          ▼                  │                               │
│   ┌─────────────┐  较慢     │                               │
│   │ 模式匹配    │  O(n)    ──× 不匹配 → 返回 false          │
│   │ regex/glob  │           │                               │
│   └──────┬──────┘           ✓                               │
│          │                  │                               │
│          ▼                  │                               │
│   ┌─────────────┐           │                               │
│   │ 排除过滤    │          ──× 匹配排除 → 返回 false         │
│   │ -E pattern  │           │                               │
│   └──────┬──────┘           ✓                               │
│          │                  │                               │
│          ▼                  │                               │
│      返回 true ← ───────────┘                               │
│      (通过所有过滤)                                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

#### 5. 一句话总结第一性原理

**filter 是从海量数据中精准定位目标的"筛子"，通过多条件组合、短路求值、快速过滤优先策略，在保证精准的同时实现高效过滤。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：文件类型过滤（FileType Filter）

**文件类型过滤是最基础、最快速的过滤条件。**

#### 支持的文件类型

```rust
/// fd 支持的文件类型
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum FileType {
    /// 普通文件 (-t f / --type file)
    File,
    /// 目录 (-t d / --type directory)
    Directory,
    /// 符号链接 (-t l / --type symlink)
    Symlink,
    /// 可执行文件 (-t x / --type executable)
    Executable,
    /// 空文件/空目录 (-t e / --type empty)
    Empty,
    /// Unix 套接字 (-t s / --type socket)
    Socket,
    /// 命名管道 (-t p / --type pipe)
    Pipe,
    /// 块设备 (-t b / --type block-device)  [Unix]
    BlockDevice,
    /// 字符设备 (-t c / --type char-device)  [Unix]
    CharDevice,
}
```

#### 文件类型检测实现

```rust
use std::fs::{FileType as StdFileType, Metadata};
use std::os::unix::fs::{FileTypeExt, PermissionsExt};
use std::path::Path;

impl FileType {
    /// 检查条目是否匹配此文件类型
    pub fn matches(&self, path: &Path, metadata: &Metadata) -> bool {
        let ft = metadata.file_type();

        match self {
            FileType::File => ft.is_file(),
            FileType::Directory => ft.is_dir(),
            FileType::Symlink => ft.is_symlink(),
            FileType::Executable => ft.is_file() && is_executable(metadata),
            FileType::Empty => is_empty(path, metadata),
            #[cfg(unix)]
            FileType::Socket => ft.is_socket(),
            #[cfg(unix)]
            FileType::Pipe => ft.is_fifo(),
            #[cfg(unix)]
            FileType::BlockDevice => ft.is_block_device(),
            #[cfg(unix)]
            FileType::CharDevice => ft.is_char_device(),
            #[cfg(not(unix))]
            _ => false,  // Windows 不支持这些类型
        }
    }
}

/// 检查文件是否可执行
#[cfg(unix)]
fn is_executable(metadata: &Metadata) -> bool {
    metadata.permissions().mode() & 0o111 != 0
}

#[cfg(windows)]
fn is_executable(path: &Path) -> bool {
    // Windows 通过扩展名判断
    path.extension()
        .and_then(|e| e.to_str())
        .map(|e| matches!(e.to_lowercase().as_str(), "exe" | "bat" | "cmd" | "com"))
        .unwrap_or(false)
}

/// 检查是否为空
fn is_empty(path: &Path, metadata: &Metadata) -> bool {
    if metadata.is_file() {
        metadata.len() == 0
    } else if metadata.is_dir() {
        path.read_dir().map(|mut d| d.next().is_none()).unwrap_or(false)
    } else {
        false
    }
}
```

#### 使用示例

```bash
# 只找文件
fd -t f

# 只找目录
fd -t d

# 找可执行文件
fd -t x

# 找空文件和空目录
fd -t e

# 找文件或目录（OR 逻辑）
fd -t f -t d
```

**在 fd 源码中的应用：**

fd 的文件类型过滤是第一个执行的过滤器，因为它只需要 `file_type()` 调用，不需要完整的 metadata，速度最快。

---

### 核心概念2：模式匹配（Pattern Matching）

**fd 支持正则表达式（默认）和 glob 模式两种匹配方式。**

#### 正则表达式匹配

```rust
use regex::Regex;

/// 正则匹配器
pub struct RegexMatcher {
    pattern: Regex,
    /// 是否匹配完整路径（-p 参数）
    match_full_path: bool,
}

impl RegexMatcher {
    pub fn new(pattern: &str, case_insensitive: bool) -> Result<Self, regex::Error> {
        let regex = regex::RegexBuilder::new(pattern)
            .case_insensitive(case_insensitive)
            .build()?;

        Ok(Self {
            pattern: regex,
            match_full_path: false,
        })
    }

    pub fn matches(&self, path: &Path) -> bool {
        let search_str = if self.match_full_path {
            path.to_string_lossy()
        } else {
            // 默认只匹配文件名
            path.file_name()
                .map(|n| n.to_string_lossy())
                .unwrap_or_default()
        };

        self.pattern.is_match(&search_str)
    }
}
```

#### Glob 模式匹配

```rust
use globset::{Glob, GlobMatcher};

/// Glob 匹配器
pub struct GlobPattern {
    matcher: GlobMatcher,
    match_full_path: bool,
}

impl GlobPattern {
    pub fn new(pattern: &str, case_insensitive: bool) -> Result<Self, globset::Error> {
        let glob = if case_insensitive {
            Glob::new(&pattern.to_lowercase())?
        } else {
            Glob::new(pattern)?
        };

        Ok(Self {
            matcher: glob.compile_matcher(),
            match_full_path: pattern.contains('/') || pattern.contains('\\'),
        })
    }

    pub fn matches(&self, path: &Path) -> bool {
        let search_str = if self.match_full_path {
            path.to_string_lossy().to_string()
        } else {
            path.file_name()
                .map(|n| n.to_string_lossy().to_string())
                .unwrap_or_default()
        };

        self.matcher.is_match(&search_str)
    }
}
```

#### 正则 vs Glob 对比

| 特性 | 正则表达式 | Glob 模式 |
|------|-----------|----------|
| 语法 | `.*\.rs$` | `*.rs` |
| 灵活性 | 高（支持复杂模式）| 中（简单通配）|
| 学习曲线 | 陡峭 | 平缓 |
| 性能 | 编译后快 | 简单模式更快 |
| fd 默认 | ✅ 是 | ❌ 需要 -g |
| 常用场景 | 复杂匹配 | 简单文件名匹配 |

#### 使用示例

```bash
# 正则表达式（默认）
fd ".*\.rs$"           # 匹配以 .rs 结尾的文件
fd "^test_"            # 匹配以 test_ 开头的文件
fd "config.*\.json$"   # 匹配 config*.json

# Glob 模式（-g 参数）
fd -g "*.rs"           # 匹配 .rs 文件
fd -g "test_*"         # 匹配 test_ 开头的文件
fd -g "**/*.json"      # 递归匹配所有 .json 文件

# 大小写控制
fd -i "readme"         # 忽略大小写
fd -s "README"         # 区分大小写（默认智能）

# 匹配完整路径
fd -p "src/.*\.rs$"    # 匹配路径中包含 src/ 的 .rs 文件
```

**在 fd 源码中的应用：**

fd 默认使用"智能大小写"：如果模式全小写则忽略大小写，否则区分大小写。正则表达式在启动时预编译，避免每次匹配都编译。

---

### 核心概念3：过滤链组合（Filter Chain）

**多个过滤器按特定逻辑组合，形成过滤链。**

#### 组合逻辑规则

```rust
/// 过滤器配置
pub struct FilterConfig {
    /// 文件类型列表（OR 逻辑：任一匹配即可）
    pub file_types: Vec<FileType>,
    /// 扩展名列表（OR 逻辑：任一匹配即可）
    pub extensions: Vec<String>,
    /// 大小过滤器列表（AND 逻辑：全部满足）
    pub size_filters: Vec<SizeFilter>,
    /// 时间过滤器（AND 逻辑）
    pub time_filter: Option<TimeFilter>,
    /// 模式匹配器（AND 逻辑）
    pub pattern: Option<Box<dyn Matcher>>,
    /// 排除模式列表（任一匹配则排除）
    pub exclude_patterns: Vec<Box<dyn Matcher>>,
    /// 最大深度
    pub max_depth: Option<usize>,
    /// 最小深度
    pub min_depth: Option<usize>,
}
```

#### 组合逻辑图解

```
过滤器组合逻辑:

┌──────────────────────────────────────────────────────────┐
│                                                          │
│  文件类型: -t f -t d                                      │
│  ┌─────┐   ┌─────┐                                       │
│  │  f  │ OR│  d  │  → 文件或目录都匹配                    │
│  └─────┘   └─────┘                                       │
│                                                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  扩展名: -e rs -e go                                      │
│  ┌─────┐   ┌─────┐                                       │
│  │ .rs │ OR│ .go │  → .rs 或 .go 都匹配                   │
│  └─────┘   └─────┘                                       │
│                                                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  大小: -S +1M -S -10M                                     │
│  ┌──────┐    ┌───────┐                                   │
│  │ >1MB │ AND│ <10MB │  → 必须同时满足（1MB < size < 10MB）│
│  └──────┘    └───────┘                                   │
│                                                          │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  所有过滤器之间是 AND 关系:                                │
│                                                          │
│  (类型匹配) AND (扩展名匹配) AND (大小匹配) AND ...        │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

#### 过滤链实现

```rust
impl FilterConfig {
    /// 检查条目是否通过所有过滤器
    pub fn matches(&self, entry: &DirEntry, depth: usize) -> bool {
        // 0. 深度过滤（最先检查，可以跳过整个子树）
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

        // 获取 metadata（懒加载，只在需要时获取）
        let metadata = match entry.metadata() {
            Ok(m) => m,
            Err(_) => return false,
        };

        // 1. 文件类型过滤（OR 逻辑）- 最快
        if !self.file_types.is_empty() {
            let matches_any = self.file_types.iter()
                .any(|ft| ft.matches(entry.path(), &metadata));
            if !matches_any {
                return false;  // 短路：不匹配任何类型
            }
        }

        // 2. 扩展名过滤（OR 逻辑）- 快
        if !self.extensions.is_empty() {
            let ext = entry.path()
                .extension()
                .and_then(|e| e.to_str())
                .unwrap_or("");
            let matches_any = self.extensions.iter()
                .any(|e| e.eq_ignore_ascii_case(ext));
            if !matches_any {
                return false;  // 短路：不匹配任何扩展名
            }
        }

        // 3. 大小过滤（AND 逻辑）- 需要 metadata
        for size_filter in &self.size_filters {
            if !size_filter.matches(&metadata) {
                return false;  // 短路：大小不满足
            }
        }

        // 4. 时间过滤（AND 逻辑）- 需要 metadata
        if let Some(ref time_filter) = self.time_filter {
            if !time_filter.matches(&metadata) {
                return false;  // 短路：时间不满足
            }
        }

        // 5. 模式匹配 - 较慢
        if let Some(ref pattern) = self.pattern {
            if !pattern.matches(entry.path()) {
                return false;  // 短路：模式不匹配
            }
        }

        // 6. 排除过滤 - 最后检查
        for exclude in &self.exclude_patterns {
            if exclude.matches(entry.path()) {
                return false;  // 短路：被排除
            }
        }

        true  // 通过所有过滤器
    }
}
```

**在 fd 源码中的应用：**

fd 严格按照"快速过滤优先"的顺序执行过滤器，并使用短路求值。metadata 采用懒加载，只有需要大小/时间过滤时才获取。

---

### 扩展覆盖4：扩展名过滤（-e）

**按文件扩展名过滤，支持多个扩展名，大小写不敏感。**

```rust
/// 扩展名过滤器
pub struct ExtensionFilter {
    extensions: Vec<String>,
}

impl ExtensionFilter {
    pub fn new(extensions: Vec<String>) -> Self {
        // 统一转为小写存储
        let extensions = extensions.into_iter()
            .map(|e| e.to_lowercase())
            .collect();
        Self { extensions }
    }

    pub fn matches(&self, path: &Path) -> bool {
        if self.extensions.is_empty() {
            return true;  // 没有扩展名限制
        }

        path.extension()
            .and_then(|e| e.to_str())
            .map(|e| self.extensions.contains(&e.to_lowercase()))
            .unwrap_or(false)
    }
}
```

```bash
# 使用示例
fd -e rs              # 找 .rs 文件
fd -e rs -e go        # 找 .rs 或 .go 文件
fd -e RS              # 大小写不敏感，也能找到 .rs
fd -e jpg -e jpeg -e png  # 找图片文件
```

---

### 扩展覆盖5：大小过滤（-S）

**按文件大小过滤，支持比较运算和单位。**

```rust
/// 大小比较类型
#[derive(Clone, Copy, Debug)]
pub enum SizeComparison {
    Greater,  // +  大于
    Less,     // -  小于
    Equal,    // 无符号，等于
}

/// 大小过滤器
pub struct SizeFilter {
    pub comparison: SizeComparison,
    pub bytes: u64,
}

impl SizeFilter {
    /// 解析大小字符串，如 "+1M", "-100k", "1G"
    pub fn parse(s: &str) -> Result<Self, ParseError> {
        let (comparison, num_str) = if s.starts_with('+') {
            (SizeComparison::Greater, &s[1..])
        } else if s.starts_with('-') {
            (SizeComparison::Less, &s[1..])
        } else {
            (SizeComparison::Equal, s)
        };

        let bytes = parse_size(num_str)?;
        Ok(Self { comparison, bytes })
    }

    pub fn matches(&self, metadata: &Metadata) -> bool {
        let size = metadata.len();
        match self.comparison {
            SizeComparison::Greater => size > self.bytes,
            SizeComparison::Less => size < self.bytes,
            SizeComparison::Equal => size == self.bytes,
        }
    }
}

/// 解析大小单位
fn parse_size(s: &str) -> Result<u64, ParseError> {
    let s = s.trim();
    let (num, unit) = if s.ends_with(|c: char| c.is_alphabetic()) {
        let idx = s.len() - 1;
        (&s[..idx], &s[idx..])
    } else {
        (s, "")
    };

    let num: f64 = num.parse()?;
    let multiplier = match unit.to_lowercase().as_str() {
        "" | "b" => 1,
        "k" | "kb" => 1024,
        "m" | "mb" => 1024 * 1024,
        "g" | "gb" => 1024 * 1024 * 1024,
        "t" | "tb" => 1024 * 1024 * 1024 * 1024,
        _ => return Err(ParseError::InvalidUnit),
    };

    Ok((num * multiplier as f64) as u64)
}
```

```bash
# 使用示例
fd -S +1M             # 大于 1MB
fd -S -100k           # 小于 100KB
fd -S 1G              # 等于 1GB（精确匹配较少用）
fd -S +1M -S -10M     # 1MB < size < 10MB（AND 逻辑）
fd -t f -S +100M      # 找大于 100MB 的文件
```

---

### 扩展覆盖6：时间过滤（--changed-within / --changed-before）

**按文件修改时间过滤。**

```rust
use std::time::{Duration, SystemTime};

/// 时间比较类型
#[derive(Clone, Copy, Debug)]
pub enum TimeComparison {
    /// 在指定时间之后修改（--changed-within）
    After,
    /// 在指定时间之前修改（--changed-before）
    Before,
}

/// 时间过滤器
pub struct TimeFilter {
    pub reference: SystemTime,
    pub comparison: TimeComparison,
}

impl TimeFilter {
    /// 解析相对时间，如 "1d", "2w", "3months"
    pub fn parse_relative(s: &str, comparison: TimeComparison) -> Result<Self, ParseError> {
        let duration = parse_duration(s)?;
        let reference = SystemTime::now() - duration;
        Ok(Self { reference, comparison })
    }

    pub fn matches(&self, metadata: &Metadata) -> bool {
        let mtime = match metadata.modified() {
            Ok(t) => t,
            Err(_) => return false,
        };

        match self.comparison {
            TimeComparison::After => mtime > self.reference,
            TimeComparison::Before => mtime < self.reference,
        }
    }
}

/// 解析时间单位
fn parse_duration(s: &str) -> Result<Duration, ParseError> {
    let s = s.trim();

    // 尝试解析数字和单位
    let mut num_end = 0;
    for (i, c) in s.char_indices() {
        if !c.is_ascii_digit() && c != '.' {
            num_end = i;
            break;
        }
        num_end = i + 1;
    }

    let num: f64 = s[..num_end].parse()?;
    let unit = s[num_end..].trim();

    let seconds = match unit.to_lowercase().as_str() {
        "s" | "sec" | "second" | "seconds" => num,
        "m" | "min" | "minute" | "minutes" => num * 60.0,
        "h" | "hour" | "hours" => num * 3600.0,
        "d" | "day" | "days" => num * 86400.0,
        "w" | "week" | "weeks" => num * 604800.0,
        "month" | "months" => num * 2592000.0,  // 30 天
        "y" | "year" | "years" => num * 31536000.0,  // 365 天
        _ => return Err(ParseError::InvalidUnit),
    };

    Ok(Duration::from_secs_f64(seconds))
}
```

```bash
# 使用示例
fd --changed-within 1d      # 最近 1 天内修改的
fd --changed-within 2weeks  # 最近 2 周内修改的
fd --changed-before 1month  # 1 个月前修改的
fd --changed-within 1h      # 最近 1 小时内修改的

# 组合使用
fd -e rs --changed-within 1d  # 最近修改的 .rs 文件
```

---

### 扩展覆盖7：深度过滤（--max-depth / --min-depth）

**控制目录遍历的深度。**

```rust
/// 深度过滤器
pub struct DepthFilter {
    pub max_depth: Option<usize>,
    pub min_depth: Option<usize>,
}

impl DepthFilter {
    pub fn matches(&self, depth: usize) -> bool {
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
        true
    }

    /// 是否应该跳过此目录的子目录
    pub fn should_skip_children(&self, depth: usize) -> bool {
        self.max_depth.map_or(false, |max| depth >= max)
    }
}
```

```bash
# 使用示例
fd --max-depth 1         # 只搜索当前目录（不递归）
fd --max-depth 2         # 最多递归 2 层
fd --min-depth 2         # 至少 2 层深度
fd --exact-depth 3       # 精确 3 层深度（等价于 --min-depth 3 --max-depth 3）
fd -d 1                  # --max-depth 的简写
```

---

### 扩展覆盖8：排除过滤（-E）

**排除匹配特定模式的文件或目录。**

```rust
/// 排除过滤器
pub struct ExcludeFilter {
    patterns: Vec<Box<dyn Matcher>>,
}

impl ExcludeFilter {
    pub fn new() -> Self {
        Self { patterns: Vec::new() }
    }

    pub fn add_pattern(&mut self, pattern: &str, is_glob: bool) -> Result<(), Error> {
        let matcher: Box<dyn Matcher> = if is_glob {
            Box::new(GlobPattern::new(pattern, false)?)
        } else {
            Box::new(RegexMatcher::new(pattern, false)?)
        };
        self.patterns.push(matcher);
        Ok(())
    }

    /// 如果任一排除模式匹配，返回 true（应排除）
    pub fn should_exclude(&self, path: &Path) -> bool {
        self.patterns.iter().any(|p| p.matches(path))
    }
}
```

```bash
# 使用示例
fd -E node_modules           # 排除 node_modules 目录
fd -E "*.bak"                # 排除 .bak 文件
fd -E node_modules -E target # 排除多个目录
fd -E "*.min.js"             # 排除压缩的 JS 文件

# 与其他过滤器组合
fd -e js -E node_modules -E "*.min.js"  # 找 JS 文件，排除 node_modules 和压缩文件
```

---

### 扩展覆盖9：所有者过滤（--owner）[Unix]

**按文件所有者（用户/组）过滤。**

```rust
#[cfg(unix)]
use std::os::unix::fs::MetadataExt;

/// 所有者过滤器
#[cfg(unix)]
pub struct OwnerFilter {
    pub uid: Option<u32>,
    pub gid: Option<u32>,
}

#[cfg(unix)]
impl OwnerFilter {
    /// 解析 "user:group" 格式
    pub fn parse(s: &str) -> Result<Self, ParseError> {
        let parts: Vec<&str> = s.split(':').collect();

        let uid = if !parts[0].is_empty() {
            Some(parse_user(parts[0])?)
        } else {
            None
        };

        let gid = if parts.len() > 1 && !parts[1].is_empty() {
            Some(parse_group(parts[1])?)
        } else {
            None
        };

        Ok(Self { uid, gid })
    }

    pub fn matches(&self, metadata: &Metadata) -> bool {
        if let Some(uid) = self.uid {
            if metadata.uid() != uid {
                return false;
            }
        }
        if let Some(gid) = self.gid {
            if metadata.gid() != gid {
                return false;
            }
        }
        true
    }
}

#[cfg(unix)]
fn parse_user(s: &str) -> Result<u32, ParseError> {
    // 尝试解析为数字
    if let Ok(uid) = s.parse::<u32>() {
        return Ok(uid);
    }
    // 尝试解析为用户名
    users::get_user_by_name(s)
        .map(|u| u.uid())
        .ok_or(ParseError::InvalidUser)
}
```

```bash
# 使用示例（Unix/Linux/macOS）
fd --owner root              # 属于 root 用户的文件
fd --owner :wheel            # 属于 wheel 组的文件
fd --owner root:wheel        # 属于 root 用户且 wheel 组的文件
fd --owner 1000              # 属于 UID 1000 的文件
fd --owner 1000:1000         # 属于 UID 1000, GID 1000 的文件
```

---

### 扩展覆盖10：隐藏文件过滤（-H）

**控制是否搜索隐藏文件和目录。**

```rust
/// 隐藏文件检测
pub fn is_hidden(path: &Path) -> bool {
    path.file_name()
        .and_then(|n| n.to_str())
        .map(|n| n.starts_with('.'))
        .unwrap_or(false)
}

/// 隐藏文件过滤配置
pub struct HiddenFilter {
    /// 是否包含隐藏文件（-H 参数）
    pub show_hidden: bool,
}

impl HiddenFilter {
    pub fn matches(&self, path: &Path) -> bool {
        if self.show_hidden {
            true  // 显示所有文件
        } else {
            !is_hidden(path)  // 排除隐藏文件
        }
    }
}
```

```bash
# 使用示例
fd                    # 默认不搜索隐藏文件
fd -H                 # 包含隐藏文件
fd -H "^\."           # 只搜索隐藏文件
fd -HI                # 包含隐藏文件，且不遵守 .gitignore
```

---

## 4. 【最小可用】

掌握以下内容，就能进行大部分文件搜索过滤：

### 4.1 文件类型过滤

```bash
fd -t f "pattern"     # 只找文件
fd -t d "pattern"     # 只找目录
fd -t l               # 只找符号链接
fd -t x               # 只找可执行文件
```

### 4.2 扩展名过滤

```bash
fd -e rs              # 找 .rs 文件
fd -e rs -e go        # 找 .rs 或 .go 文件
fd -e jpg -e png      # 找图片
```

### 4.3 基本模式匹配

```bash
# 正则表达式（默认）
fd "test"             # 包含 "test" 的文件
fd "^test"            # 以 "test" 开头
fd "\.rs$"            # 以 .rs 结尾

# Glob 模式
fd -g "*.rs"          # .rs 文件
fd -g "test_*"        # test_ 开头的文件
```

### 4.4 排除规则

```bash
fd -E node_modules    # 排除 node_modules
fd -E "*.bak"         # 排除 .bak 文件
fd -E target -E dist  # 排除多个目录
```

### 4.5 深度控制

```bash
fd -d 1               # 只在当前目录
fd -d 3               # 最多 3 层深
```

**这些知识足以：**
- 完成 90% 的日常文件搜索任务
- 精准定位目标文件
- 排除干扰目录
- 控制搜索范围

---

## 5. 【1个类比】

用前端开发的概念来理解 fd 的 filter 模块：

### 类比1：过滤链 = Array.filter() 链式调用

```javascript
// JavaScript 过滤链
const results = files
    .filter(f => f.type === 'file')           // 类型过滤
    .filter(f => f.extension === '.js')       // 扩展名过滤
    .filter(f => f.size > 1024)               // 大小过滤
    .filter(f => !f.name.includes('test'));   // 排除过滤
```

```rust
// fd 过滤链（概念类似）
fn filter_entry(entry: &DirEntry, config: &FilterConfig) -> bool {
    // 每个过滤器是一个 filter 调用
    config.type_filter.matches(entry)
        && config.extension_filter.matches(entry)
        && config.size_filter.matches(entry)
        && !config.exclude_filter.matches(entry)
}
```

**相似点：** 都是链式条件检查，短路求值。

---

### 类比2：文件类型过滤 = typeof 类型检查

```javascript
// JavaScript 类型检查
if (typeof value === 'string') { ... }
if (typeof value === 'number') { ... }
if (Array.isArray(value)) { ... }
```

```bash
# fd 文件类型检查
fd -t f   # 类型是"文件"
fd -t d   # 类型是"目录"
fd -t l   # 类型是"符号链接"
```

---

### 类比3：正则匹配 = RegExp.test()

```javascript
// JavaScript 正则匹配
const pattern = /test.*\.js$/;
if (pattern.test(filename)) {
    console.log('匹配!');
}
```

```bash
# fd 正则匹配
fd "test.*\.js$"
```

---

### 类比4：Glob 模式 = minimatch/glob 库

```javascript
// JavaScript (使用 minimatch)
const minimatch = require('minimatch');
if (minimatch(filename, '*.js')) {
    console.log('匹配!');
}
if (minimatch(filepath, 'src/**/*.ts')) {
    console.log('匹配!');
}
```

```bash
# fd glob 模式
fd -g "*.js"
fd -g "src/**/*.ts"
```

---

### 类比5：短路求值 = && / || 运算

```javascript
// JavaScript 短路求值
if (isFile && matchesPattern && !isExcluded) {
    // 只有前面都为 true 才继续检查
}

// 或者
const result = checkType() && checkSize() && checkPattern();
```

```rust
// fd 短路求值
fn matches(&self, entry: &DirEntry) -> bool {
    self.type_filter.matches(entry)      // false → 立即返回
        && self.size_filter.matches(entry)   // false → 立即返回
        && self.pattern.matches(entry)       // false → 立即返回
}
```

---

### 类比6：排除模式 = .gitignore / .eslintignore

```
# .gitignore
node_modules/
*.log
dist/
```

```bash
# fd 排除（类似效果）
fd -E node_modules -E "*.log" -E dist
```

---

### 类比总结表

| fd/Rust 概念 | 前端类比 | 相似点 |
|-------------|---------|--------|
| 过滤链 | Array.filter() 链 | 链式条件过滤 |
| 文件类型过滤 | typeof 检查 | 类型判断 |
| 正则匹配 | RegExp.test() | 模式匹配 |
| Glob 模式 | minimatch/glob | 通配符匹配 |
| 短路求值 | && 运算符 | 提前返回 |
| 排除模式 | .gitignore | 忽略规则 |
| OR 逻辑 | \|\| 或 .some() | 任一匹配 |
| AND 逻辑 | && 或 .every() | 全部匹配 |

---

## 6. 【反直觉点】

### 误区1：正则表达式匹配整个路径

**为什么错？**

- fd 默认只匹配**文件名**，不是完整路径
- 需要 `-p` 参数才匹配完整路径

**为什么人们容易这样错？**

很多工具（如 grep）默认匹配整行，用户习惯性地认为正则会匹配完整路径。

**正确理解：**

```bash
# 目录结构
src/
  utils/
    helper.rs

# 错误期望：匹配 src 下的文件
fd "src/.*\.rs$"        # ❌ 找不到！默认只匹配文件名 "helper.rs"

# 正确做法
fd -p "src/.*\.rs$"     # ✅ -p 表示匹配完整路径
fd "\.rs$" src/         # ✅ 或者指定搜索目录
```

---

### 误区2：多个 -t 参数是 AND 关系

**为什么错？**

- 多个 `-t` 是 **OR** 关系，不是 AND
- `-t f -t d` 意思是"文件**或**目录"

**为什么人们容易这样错？**

大多数命令行工具的多个参数是 AND 关系（如 grep 的多个 -e）。

**正确理解：**

```bash
# 错误期望：找到既是文件又是目录的条目
fd -t f -t d          # ❌ 实际是：文件 OR 目录（几乎所有条目）

# 同类 OR 逻辑的还有扩展名
fd -e rs -e go        # rs OR go，不是 rs AND go

# AND 逻辑的例子：大小过滤
fd -S +1M -S -10M     # 大于 1M AND 小于 10M（范围过滤）
```

**记忆规则：**
- 同类过滤器（类型、扩展名）= OR
- 不同类过滤器（类型 + 大小 + 时间）= AND
- 同一过滤器多次（大小）= AND

---

### 误区3：Glob 模式比正则表达式更快

**为什么错？**

- 正则表达式经过**预编译**后非常高效
- 简单正则可能比复杂 glob 更快
- fd 在启动时编译正则，运行时只是匹配

**为什么人们容易这样错？**

Glob 语法简单，给人一种"简单=快"的直觉。但编译优化的正则引擎非常高效。

**正确理解：**

```rust
// 正则预编译
let regex = Regex::new(r"\.rs$").unwrap();  // 编译一次

// 运行时只是匹配，非常快
for file in files {
    if regex.is_match(file) {  // O(n) 但常数因子很小
        // ...
    }
}
```

```bash
# 性能对比（实际差异不大）
fd "\.rs$"            # 正则
fd -g "*.rs"          # Glob

# 选择依据应该是：
# - 需要复杂匹配 → 正则
# - 简单通配符 → Glob（更易读）
```

---

## 7. 【实战代码】

以下是一个完整可运行的示例，演示 fd 过滤器系统的核心功能：

```rust
//! fd 过滤器系统教学示例
//!
//! 运行方式:
//! 1. 创建 Cargo.toml，添加依赖：
//!    [dependencies]
//!    walkdir = "2"
//!    regex = "1"
//!    globset = "0.4"
//!
//! 2. cargo run

use std::fs::Metadata;
use std::path::{Path, PathBuf};
use std::time::{Duration, SystemTime};
use globset::{Glob, GlobMatcher};
use regex::Regex;
use walkdir::WalkDir;

// ===== 1. 文件类型枚举 =====

#[derive(Clone, Copy, Debug, PartialEq)]
enum FileType {
    File,
    Directory,
    Symlink,
}

impl FileType {
    fn matches(&self, metadata: &Metadata) -> bool {
        match self {
            FileType::File => metadata.is_file(),
            FileType::Directory => metadata.is_dir(),
            FileType::Symlink => metadata.file_type().is_symlink(),
        }
    }

    fn from_str(s: &str) -> Option<Self> {
        match s {
            "f" | "file" => Some(FileType::File),
            "d" | "directory" => Some(FileType::Directory),
            "l" | "symlink" => Some(FileType::Symlink),
            _ => None,
        }
    }
}

// ===== 2. 大小过滤器 =====

#[derive(Clone, Copy, Debug)]
enum SizeComparison {
    Greater,
    Less,
    Equal,
}

#[derive(Clone, Debug)]
struct SizeFilter {
    comparison: SizeComparison,
    bytes: u64,
}

impl SizeFilter {
    fn parse(s: &str) -> Option<Self> {
        let (comparison, num_str) = if s.starts_with('+') {
            (SizeComparison::Greater, &s[1..])
        } else if s.starts_with('-') {
            (SizeComparison::Less, &s[1..])
        } else {
            (SizeComparison::Equal, s)
        };

        let bytes = Self::parse_size(num_str)?;
        Some(Self { comparison, bytes })
    }

    fn parse_size(s: &str) -> Option<u64> {
        let s = s.trim().to_lowercase();
        let (num, unit) = if s.ends_with(|c: char| c.is_alphabetic()) {
            let idx = s.len() - 1;
            (&s[..idx], &s[idx..])
        } else {
            (s.as_str(), "")
        };

        let num: f64 = num.parse().ok()?;
        let multiplier: u64 = match unit {
            "" | "b" => 1,
            "k" => 1024,
            "m" => 1024 * 1024,
            "g" => 1024 * 1024 * 1024,
            _ => return None,
        };

        Some((num * multiplier as f64) as u64)
    }

    fn matches(&self, metadata: &Metadata) -> bool {
        let size = metadata.len();
        match self.comparison {
            SizeComparison::Greater => size > self.bytes,
            SizeComparison::Less => size < self.bytes,
            SizeComparison::Equal => size == self.bytes,
        }
    }
}

// ===== 3. 时间过滤器 =====

#[derive(Clone, Copy, Debug)]
enum TimeComparison {
    After,   // --changed-within
    Before,  // --changed-before
}

#[derive(Clone, Debug)]
struct TimeFilter {
    reference: SystemTime,
    comparison: TimeComparison,
}

impl TimeFilter {
    fn parse(s: &str, comparison: TimeComparison) -> Option<Self> {
        let duration = Self::parse_duration(s)?;
        let reference = SystemTime::now() - duration;
        Some(Self { reference, comparison })
    }

    fn parse_duration(s: &str) -> Option<Duration> {
        let s = s.trim().to_lowercase();
        let mut num_end = 0;
        for (i, c) in s.char_indices() {
            if !c.is_ascii_digit() {
                num_end = i;
                break;
            }
            num_end = i + 1;
        }

        let num: u64 = s[..num_end].parse().ok()?;
        let unit = &s[num_end..];

        let seconds = match unit {
            "s" | "sec" => num,
            "m" | "min" => num * 60,
            "h" | "hour" => num * 3600,
            "d" | "day" => num * 86400,
            "w" | "week" => num * 604800,
            _ => return None,
        };

        Some(Duration::from_secs(seconds))
    }

    fn matches(&self, metadata: &Metadata) -> bool {
        let mtime = match metadata.modified() {
            Ok(t) => t,
            Err(_) => return false,
        };

        match self.comparison {
            TimeComparison::After => mtime > self.reference,
            TimeComparison::Before => mtime < self.reference,
        }
    }
}

// ===== 4. 模式匹配器 Trait =====

trait Matcher: Send + Sync {
    fn matches(&self, path: &Path) -> bool;
}

// ===== 5. 正则匹配器 =====

struct RegexMatcher {
    pattern: Regex,
    match_full_path: bool,
}

impl RegexMatcher {
    fn new(pattern: &str, case_insensitive: bool, match_full_path: bool) -> Option<Self> {
        let regex = regex::RegexBuilder::new(pattern)
            .case_insensitive(case_insensitive)
            .build()
            .ok()?;
        Some(Self { pattern: regex, match_full_path })
    }
}

impl Matcher for RegexMatcher {
    fn matches(&self, path: &Path) -> bool {
        let search_str = if self.match_full_path {
            path.to_string_lossy()
        } else {
            path.file_name()
                .map(|n| n.to_string_lossy())
                .unwrap_or_default()
        };
        self.pattern.is_match(&search_str)
    }
}

// ===== 6. Glob 匹配器 =====

struct GlobPattern {
    matcher: GlobMatcher,
    match_full_path: bool,
}

impl GlobPattern {
    fn new(pattern: &str) -> Option<Self> {
        let glob = Glob::new(pattern).ok()?;
        let match_full_path = pattern.contains('/');
        Some(Self {
            matcher: glob.compile_matcher(),
            match_full_path,
        })
    }
}

impl Matcher for GlobPattern {
    fn matches(&self, path: &Path) -> bool {
        let search_str = if self.match_full_path {
            path.to_string_lossy().to_string()
        } else {
            path.file_name()
                .map(|n| n.to_string_lossy().to_string())
                .unwrap_or_default()
        };
        self.matcher.is_match(&search_str)
    }
}

// ===== 7. 过滤器配置 =====

struct FilterConfig {
    file_types: Vec<FileType>,
    extensions: Vec<String>,
    size_filters: Vec<SizeFilter>,
    time_filter: Option<TimeFilter>,
    pattern: Option<Box<dyn Matcher>>,
    exclude_patterns: Vec<Box<dyn Matcher>>,
    max_depth: Option<usize>,
    show_hidden: bool,
}

impl Default for FilterConfig {
    fn default() -> Self {
        Self {
            file_types: Vec::new(),
            extensions: Vec::new(),
            size_filters: Vec::new(),
            time_filter: None,
            pattern: None,
            exclude_patterns: Vec::new(),
            max_depth: None,
            show_hidden: false,
        }
    }
}

impl FilterConfig {
    /// 检查条目是否通过所有过滤器（短路求值）
    fn matches(&self, path: &Path, metadata: &Metadata, depth: usize) -> bool {
        // 0. 深度检查
        if let Some(max) = self.max_depth {
            if depth > max {
                return false;
            }
        }

        // 1. 隐藏文件检查
        if !self.show_hidden && is_hidden(path) {
            return false;
        }

        // 2. 文件类型过滤（OR 逻辑）
        if !self.file_types.is_empty() {
            let matches_any = self.file_types.iter().any(|ft| ft.matches(metadata));
            if !matches_any {
                return false;
            }
        }

        // 3. 扩展名过滤（OR 逻辑）
        if !self.extensions.is_empty() {
            let ext = path.extension()
                .and_then(|e| e.to_str())
                .unwrap_or("");
            let matches_any = self.extensions.iter()
                .any(|e| e.eq_ignore_ascii_case(ext));
            if !matches_any {
                return false;
            }
        }

        // 4. 大小过滤（AND 逻辑）
        for sf in &self.size_filters {
            if !sf.matches(metadata) {
                return false;
            }
        }

        // 5. 时间过滤
        if let Some(ref tf) = self.time_filter {
            if !tf.matches(metadata) {
                return false;
            }
        }

        // 6. 模式匹配
        if let Some(ref pattern) = self.pattern {
            if !pattern.matches(path) {
                return false;
            }
        }

        // 7. 排除检查
        for exclude in &self.exclude_patterns {
            if exclude.matches(path) {
                return false;
            }
        }

        true
    }
}

/// 检查是否是隐藏文件
fn is_hidden(path: &Path) -> bool {
    path.file_name()
        .and_then(|n| n.to_str())
        .map(|n| n.starts_with('.'))
        .unwrap_or(false)
}

// ===== 8. 搜索函数 =====

fn search(root: &Path, config: &FilterConfig) -> Vec<PathBuf> {
    let mut results = Vec::new();

    for entry in WalkDir::new(root)
        .max_depth(config.max_depth.unwrap_or(usize::MAX))
        .into_iter()
        .filter_entry(|e| {
            // 对目录提前过滤（剪枝）
            if e.file_type().is_dir() {
                if !config.show_hidden && is_hidden(e.path()) {
                    return false;
                }
                // 检查是否被排除
                for exclude in &config.exclude_patterns {
                    if exclude.matches(e.path()) {
                        return false;
                    }
                }
            }
            true
        })
    {
        let entry = match entry {
            Ok(e) => e,
            Err(_) => continue,
        };

        let metadata = match entry.metadata() {
            Ok(m) => m,
            Err(_) => continue,
        };

        let depth = entry.depth();

        if config.matches(entry.path(), &metadata, depth) {
            results.push(entry.path().to_path_buf());
        }
    }

    results
}

// ===== 9. 主函数 =====

fn main() {
    println!("========================================");
    println!("   fd Filter 模块教学示例");
    println!("========================================\n");

    let current_dir = std::env::current_dir().expect("无法获取当前目录");

    // ===== 示例1：文件类型过滤 =====
    println!("=== 1. 文件类型过滤 ===\n");

    let config = FilterConfig {
        file_types: vec![FileType::File],
        max_depth: Some(1),
        show_hidden: false,
        ..Default::default()
    };

    println!("过滤条件: 只找文件 (-t f), 深度 1");
    let results = search(&current_dir, &config);
    for path in results.iter().take(5) {
        println!("  {}", path.display());
    }
    println!("  ... 共 {} 个结果\n", results.len());

    // ===== 示例2：扩展名过滤 =====
    println!("=== 2. 扩展名过滤 ===\n");

    let config = FilterConfig {
        extensions: vec!["md".to_string(), "toml".to_string()],
        max_depth: Some(2),
        show_hidden: false,
        ..Default::default()
    };

    println!("过滤条件: .md 或 .toml 文件 (-e md -e toml)");
    let results = search(&current_dir, &config);
    for path in &results {
        println!("  {}", path.display());
    }
    println!();

    // ===== 示例3：大小过滤 =====
    println!("=== 3. 大小过滤 ===\n");

    let config = FilterConfig {
        file_types: vec![FileType::File],
        size_filters: vec![
            SizeFilter::parse("+1k").unwrap(),
        ],
        max_depth: Some(2),
        show_hidden: false,
        ..Default::default()
    };

    println!("过滤条件: 大于 1KB 的文件 (-S +1k)");
    let results = search(&current_dir, &config);
    for path in results.iter().take(5) {
        if let Ok(meta) = std::fs::metadata(path) {
            println!("  {} ({} bytes)", path.display(), meta.len());
        }
    }
    println!("  ... 共 {} 个结果\n", results.len());

    // ===== 示例4：正则匹配 =====
    println!("=== 4. 正则表达式匹配 ===\n");

    let config = FilterConfig {
        pattern: Some(Box::new(
            RegexMatcher::new(r"\.md$", true, false).unwrap()
        )),
        max_depth: Some(3),
        show_hidden: false,
        ..Default::default()
    };

    println!(r#"过滤条件: 正则 "\.md$" (匹配 .md 结尾)"#);
    let results = search(&current_dir, &config);
    for path in &results {
        println!("  {}", path.display());
    }
    println!();

    // ===== 示例5：Glob 模式 =====
    println!("=== 5. Glob 模式匹配 ===\n");

    let config = FilterConfig {
        pattern: Some(Box::new(
            GlobPattern::new("*.md").unwrap()
        )),
        max_depth: Some(3),
        show_hidden: false,
        ..Default::default()
    };

    println!("过滤条件: Glob \"*.md\" (-g *.md)");
    let results = search(&current_dir, &config);
    for path in &results {
        println!("  {}", path.display());
    }
    println!();

    // ===== 示例6：排除过滤 =====
    println!("=== 6. 排除过滤 ===\n");

    let config = FilterConfig {
        exclude_patterns: vec![
            Box::new(GlobPattern::new("target").unwrap()),
            Box::new(GlobPattern::new("node_modules").unwrap()),
        ],
        file_types: vec![FileType::Directory],
        max_depth: Some(2),
        show_hidden: false,
        ..Default::default()
    };

    println!("过滤条件: 目录，排除 target 和 node_modules");
    let results = search(&current_dir, &config);
    for path in results.iter().take(10) {
        println!("  {}", path.display());
    }
    println!();

    // ===== 示例7：组合过滤 =====
    println!("=== 7. 组合过滤（多条件）===\n");

    let config = FilterConfig {
        file_types: vec![FileType::File],
        extensions: vec!["rs".to_string(), "md".to_string()],
        size_filters: vec![SizeFilter::parse("+100").unwrap()],
        exclude_patterns: vec![
            Box::new(GlobPattern::new("target").unwrap()),
        ],
        max_depth: Some(5),
        show_hidden: false,
        ..Default::default()
    };

    println!("过滤条件: .rs 或 .md 文件，大于 100 字节，排除 target");
    let results = search(&current_dir, &config);
    for path in results.iter().take(10) {
        println!("  {}", path.display());
    }
    println!("  ... 共 {} 个结果\n", results.len());

    // ===== 示例8：过滤器组合逻辑演示 =====
    println!("=== 8. 过滤器组合逻辑 ===\n");

    println!("同类过滤器（类型/扩展名）= OR 逻辑:");
    println!("  -t f -t d   → 文件 OR 目录");
    println!("  -e rs -e go → .rs OR .go\n");

    println!("不同类过滤器 = AND 逻辑:");
    println!("  -t f -e rs  → 文件 AND .rs 扩展名");
    println!("  -S +1M -S -10M → 大于1M AND 小于10M\n");

    println!("排除过滤器 = OR 逻辑（任一匹配则排除）:");
    println!("  -E node_modules -E target → 排除 node_modules OR target\n");

    println!("========================================");
    println!("   示例运行完成！");
    println!("========================================");
}
```

**运行输出示例：**

```
========================================
   fd Filter 模块教学示例
========================================

=== 1. 文件类型过滤 ===

过滤条件: 只找文件 (-t f), 深度 1
  ./Cargo.toml
  ./README.md
  ... 共 5 个结果

=== 2. 扩展名过滤 ===

过滤条件: .md 或 .toml 文件 (-e md -e toml)
  ./Cargo.toml
  ./README.md
  ./docs/guide.md

=== 3. 大小过滤 ===

过滤条件: 大于 1KB 的文件 (-S +1k)
  ./src/main.rs (2048 bytes)
  ./README.md (1536 bytes)
  ... 共 8 个结果

=== 4. 正则表达式匹配 ===

过滤条件: 正则 "\.md$" (匹配 .md 结尾)
  ./README.md
  ./docs/guide.md

=== 5. Glob 模式匹配 ===

过滤条件: Glob "*.md" (-g *.md)
  ./README.md
  ./docs/guide.md

=== 6. 排除过滤 ===

过滤条件: 目录，排除 target 和 node_modules
  ./src
  ./docs
  ./tests

=== 7. 组合过滤（多条件）===

过滤条件: .rs 或 .md 文件，大于 100 字节，排除 target
  ./src/main.rs
  ./src/lib.rs
  ./README.md
  ... 共 12 个结果

=== 8. 过滤器组合逻辑 ===

同类过滤器（类型/扩展名）= OR 逻辑:
  -t f -t d   → 文件 OR 目录
  -e rs -e go → .rs OR .go

不同类过滤器 = AND 逻辑:
  -t f -e rs  → 文件 AND .rs 扩展名
  -S +1M -S -10M → 大于1M AND 小于10M

排除过滤器 = OR 逻辑（任一匹配则排除）:
  -E node_modules -E target → 排除 node_modules OR target

========================================
   示例运行完成！
========================================
```

---

## 8. 【面试必问】

### 问题："fd 是如何实现高效的多条件过滤的？"

**普通回答（不出彩）：**

"fd 使用过滤器检查每个文件是否符合条件，不符合就排除。"

**出彩回答（推荐）：**

> **fd 的过滤系统有三个核心设计：**
>
> 1. **短路求值**：过滤器按顺序执行，一旦任何一个不匹配就立即返回 false，不继续检查后续条件。这避免了不必要的计算。
>
> 2. **快速过滤优先**：过滤器按"快到慢"排序：
>    - 文件类型检查 O(1) → 最先执行
>    - 扩展名检查 O(1) → 其次
>    - 大小/时间检查（需要 metadata）→ 中间
>    - 正则/glob 匹配 O(n) → 最后
>    - 这样大部分不匹配的文件在早期就被排除
>
> 3. **预编译正则**：正则表达式在程序启动时编译一次，运行时只执行匹配操作。避免了对每个文件重复编译的开销。
>
> **组合逻辑设计**：
> - 同类过滤器（类型、扩展名）是 OR 关系，灵活
> - 不同类过滤器是 AND 关系，精确
> - 这个设计符合用户直觉："-t f -t d" 是文件或目录，"-t f -e rs" 是 .rs 文件
>
> **性能优化还包括**：
> - 目录级剪枝：如果整个目录被排除（如 node_modules），连子目录都不遍历
> - Metadata 懒加载：只有需要大小/时间过滤时才获取 metadata

**为什么这个回答出彩？**

1. ✅ 展示了对短路求值的理解
2. ✅ 说明了过滤器排序的性能考量
3. ✅ 解释了 OR/AND 逻辑设计的原因
4. ✅ 提到了预编译和剪枝等优化策略

---

## 9. 【化骨绵掌】

### 卡片1：过滤的本质

**一句话：** 过滤是根据条件判断是否保留数据的过程。

**举例：**
```rust
// 最简单的过滤
fn filter(items: Vec<Item>, predicate: fn(&Item) -> bool) -> Vec<Item> {
    items.into_iter().filter(predicate).collect()
}
```

**应用：** fd 的过滤就是对每个 DirEntry 应用多个 predicate（条件判断）。

---

### 卡片2：文件类型过滤器

**一句话：** 最快的过滤器，只需要 file_type() 调用，O(1) 时间复杂度。

**举例：**
```bash
fd -t f     # 只找文件
fd -t d     # 只找目录
fd -t f -t d  # 文件或目录（OR 逻辑）
```

**应用：** 文件类型过滤总是第一个执行，快速排除大量不匹配的条目。

---

### 卡片3：扩展名过滤器

**一句话：** 按文件扩展名过滤，多个扩展名是 OR 逻辑，大小写不敏感。

**举例：**
```bash
fd -e rs           # 找 .rs 文件
fd -e jpg -e png   # 找 jpg 或 png
```

**应用：** 扩展名检查是简单的字符串比较，速度很快，适合作为早期过滤器。

---

### 卡片4：大小过滤器

**一句话：** 按文件大小过滤，支持 +（大于）、-（小于）、无符号（等于），多个是 AND 逻辑。

**举例：**
```bash
fd -S +1M          # 大于 1MB
fd -S -100k        # 小于 100KB
fd -S +1M -S -10M  # 1MB < size < 10MB
```

**应用：** 大小过滤需要读取 metadata，所以放在类型/扩展名过滤之后。

---

### 卡片5：时间过滤器

**一句话：** 按文件修改时间过滤，支持相对时间（1d, 2w）和 within/before 两种模式。

**举例：**
```bash
fd --changed-within 1d   # 最近 1 天修改的
fd --changed-before 1w   # 1 周前修改的
```

**应用：** 快速找到最近修改的文件，或归档旧文件。

---

### 卡片6：正则表达式匹配

**一句话：** fd 默认使用正则表达式匹配文件名（不是完整路径），支持预编译优化。

**举例：**
```bash
fd "test.*\.rs$"   # 匹配 test*.rs
fd -p "src/.*"     # -p 匹配完整路径
fd -i "readme"     # -i 忽略大小写
```

**应用：** 正则提供最强大的匹配能力，但要注意默认只匹配文件名。

---

### 卡片7：Glob 模式匹配

**一句话：** 使用 -g 启用 glob 模式，语法更简单，适合日常使用。

**举例：**
```bash
fd -g "*.rs"       # 匹配 .rs 文件
fd -g "test_*"     # 匹配 test_ 开头
fd -g "**/*.json"  # 递归匹配所有 .json
```

**应用：** 对于简单的通配符匹配，glob 比正则更直观易读。

---

### 卡片8：排除过滤器

**一句话：** -E 排除匹配的文件/目录，多个排除规则是 OR 逻辑（任一匹配则排除）。

**举例：**
```bash
fd -E node_modules        # 排除 node_modules
fd -E "*.bak" -E "*.tmp"  # 排除备份和临时文件
```

**应用：** 排除过滤器最后执行，确保排除规则覆盖所有之前匹配的结果。

---

### 卡片9：过滤链组合与优化

**一句话：** 过滤器按"快速优先"排序，使用短路求值，一旦不匹配立即返回。

**优化策略：**
```
执行顺序（快 → 慢）:
1. 深度检查    - O(1)
2. 隐藏文件    - O(1)
3. 文件类型    - O(1)
4. 扩展名      - O(1)
5. 大小/时间   - 需要 metadata
6. 模式匹配    - O(n)
7. 排除检查    - O(n)
```

**应用：** 这个顺序确保大部分不匹配的文件在早期被排除，减少昂贵操作的执行次数。

---

### 卡片10：在 fd 源码中的应用

**一句话：** fd 的 filter 模块与 walk 模块紧密协作，在遍历回调中执行过滤。

**架构：**
```
walk.rs 遍历
    │
    ├─→ 目录级过滤（剪枝）→ 跳过整个目录
    │
    └─→ 文件级过滤
            │
            ├─→ 通过 → output 模块
            │
            └─→ 不通过 → 丢弃
```

**应用：** 理解 filter 与 walk、output 的协作关系，有助于理解 fd 的整体架构。

---

## 10. 【一句话总结】

**filter 模块是 fd 搜索引擎的"筛子"，通过文件类型、扩展名、大小、时间、正则/glob 等 10 种过滤器的智能组合，采用短路求值和快速过滤优先策略，在 walk 遍历的海量文件中精准、高效地定位用户需要的目标文件。**

---

## 学习检查清单

### 核心概念
- [ ] 理解 10 种过滤器的用法和实现
- [ ] 掌握过滤器的组合逻辑（OR vs AND）
- [ ] 理解短路求值和快速过滤优先策略
- [ ] 了解正则表达式和 glob 模式的区别

### 实践技能
- [ ] 能使用 -t 进行文件类型过滤
- [ ] 能使用 -e 进行扩展名过滤
- [ ] 能使用 -S 进行大小过滤
- [ ] 能使用正则和 glob 进行模式匹配
- [ ] 能使用 -E 排除不需要的文件

### fd 源码
- [ ] 了解 filter 模块在 fd 架构中的位置
- [ ] 理解 filter 与 walk 模块的协作方式
- [ ] 能追踪一个过滤条件从解析到执行的完整流程

---

## 下一步学习

完成本知识点后，建议：

1. **回顾 03_walk核心遍历**：理解 walk 如何调用 filter
2. **回顾 04_output结果输出**：理解 filter 后的输出流程
3. **实践**：尝试组合多个过滤条件解决实际问题

---

## 参考资源

- [fd GitHub 仓库](https://github.com/sharkdp/fd)
- [regex 文档](https://docs.rs/regex)
- [globset 文档](https://docs.rs/globset)
- [Rust 正则表达式教程](https://rust-lang-nursery.github.io/rust-cookbook/text/regex.html)
