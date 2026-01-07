# 文件系统 std::fs

> 🦀 Rust fd 源码学习 - 原子化知识点 04（04_并发与系统）

---

## 1. 【30字核心】

**std::fs 是 Rust 标准库的文件系统操作模块，提供文件读写、目录遍历、元数据访问等同步 API，是 fd 实现文件搜索和过滤的基础设施。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### std::fs 的第一性原理 🎯

#### 1. 最基础的定义

**文件系统 = 数据的持久化层次结构**

仅此而已！文件系统就是操作系统提供的一种将数据组织成文件和目录的机制。

在操作系统中：
- **文件**是数据的基本存储单元
- **目录**是文件的组织容器
- **元数据**是描述文件属性的信息（大小、时间、权限等）

```rust
use std::fs;

// 文件系统的三个核心操作
fs::read_to_string("file.txt")  // 读取数据
fs::write("file.txt", "data")   // 写入数据
fs::metadata("file.txt")        // 获取元数据
```

#### 2. 为什么需要 std::fs？

**核心需求：程序需要与持久化数据交互**

任何实用程序都需要：

```
数据来源：
├── 用户输入（临时）
├── 网络请求（临时）
└── 文件系统（持久）← 最重要的数据来源和存储

fd 的需求：
├── 遍历目录结构 → read_dir
├── 获取文件信息 → metadata
├── 判断文件类型 → FileType
└── 检查文件权限 → Permissions
```

**std::fs 解决的三大问题：**

1. **数据持久化**：将数据保存到磁盘，程序重启后仍然存在
2. **信息获取**：获取文件的元数据（大小、时间、权限）
3. **资源管理**：创建、删除、移动、复制文件和目录

#### 3. std::fs 的三层价值

##### 价值1：数据持久化（读写文件）

文件是程序与外部世界交换数据的主要方式：

```rust
use std::fs;

// 写入数据（持久化）
fs::write("config.json", r#"{"name": "fd"}"#)?;

// 读取数据
let content = fs::read_to_string("config.json")?;
println!("配置: {}", content);
```

##### 价值2：信息获取（元数据）

不读取文件内容，也能知道文件的很多信息：

```rust
use std::fs;

let meta = fs::metadata("file.txt")?;

// 不读取内容就能知道：
println!("大小: {} 字节", meta.len());
println!("是否是目录: {}", meta.is_dir());
println!("是否是文件: {}", meta.is_file());
println!("修改时间: {:?}", meta.modified()?);
```

##### 价值3：资源管理（目录遍历）

遍历和管理整个目录结构：

```rust
use std::fs;

// 遍历目录
for entry in fs::read_dir(".")? {
    let entry = entry?;
    println!("{:?}", entry.path());
}

// 创建目录结构
fs::create_dir_all("a/b/c")?;

// 删除文件
fs::remove_file("temp.txt")?;
```

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**
```
1. fd 是一个文件搜索工具
   ↓
2. 搜索需要遍历目录结构
   ↓
3. 遍历需要 read_dir（或更高效的 walkdir/ignore）
   ↓
4. 搜索需要匹配文件名和属性
   ↓
5. 属性来自 metadata（文件类型、大小、时间、权限）
   ↓
6. fd 支持按类型过滤（-t f/d/l）→ FileType
   ↓
7. fd 支持按大小过滤（--size）→ metadata.len()
   ↓
8. fd 支持按时间过滤（--changed-within）→ metadata.modified()
   ↓
9. 结论：std::fs 是 fd 文件信息获取的基础层
```

**fd 源码中的应用：**
```rust
// fd 使用 ignore crate 进行目录遍历
// ignore 内部使用 std::fs::read_dir 和 std::fs::metadata

// 文件类型过滤示例（简化版）
fn filter_by_type(entry: &DirEntry, file_type: FileType) -> bool {
    match file_type {
        FileType::File => entry.file_type().map(|t| t.is_file()).unwrap_or(false),
        FileType::Directory => entry.file_type().map(|t| t.is_dir()).unwrap_or(false),
        FileType::Symlink => entry.file_type().map(|t| t.is_symlink()).unwrap_or(false),
    }
}

// 文件大小过滤示例（简化版）
fn filter_by_size(entry: &DirEntry, min_size: u64) -> bool {
    entry.metadata()
        .map(|m| m.len() >= min_size)
        .unwrap_or(false)
}
```

#### 5. 一句话总结第一性原理

**std::fs 是程序与文件系统交互的桥梁，提供同步的文件读写、目录遍历、元数据访问功能，fd 依赖它获取文件信息来实现搜索过滤。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：文件读写 📖

**std::fs 提供多种文件读写方式，从简单的一次性读写到流式处理。**

#### 快捷函数（适合小文件）

```rust
use std::fs;

// ===== 读取文件 =====

// 读取为字符串（UTF-8）
let content: String = fs::read_to_string("file.txt")?;

// 读取为字节数组
let bytes: Vec<u8> = fs::read("file.bin")?;

// ===== 写入文件 =====

// 写入字符串
fs::write("output.txt", "Hello, Rust!")?;

// 写入字节
fs::write("output.bin", &[0x48, 0x65, 0x6c, 0x6c, 0x6f])?;
```

#### File 结构体（适合大文件和流式操作）

```rust
use std::fs::File;
use std::io::{Read, Write, BufReader, BufWriter};

// ===== 打开文件 =====

// 只读打开
let file = File::open("file.txt")?;

// 创建/覆盖写入
let file = File::create("output.txt")?;

// 自定义选项打开
use std::fs::OpenOptions;
let file = OpenOptions::new()
    .read(true)
    .write(true)
    .create(true)
    .append(true)  // 追加模式
    .open("log.txt")?;

// ===== 流式读取（适合大文件）=====
let file = File::open("large_file.txt")?;
let mut reader = BufReader::new(file);
let mut line = String::new();
reader.read_line(&mut line)?;

// ===== 流式写入 =====
let file = File::create("output.txt")?;
let mut writer = BufWriter::new(file);
writer.write_all(b"Hello")?;
writer.flush()?;
```

**在 fd 源码中的应用：**
```rust
// fd 主要读取文件元数据，很少读取文件内容
// 但在某些场景下会读取文件内容（如 --exec 执行命令）

// 读取 .gitignore 文件来过滤搜索结果
// ignore crate 内部使用 fs::read_to_string 读取 ignore 文件
```

---

### 核心概念2：目录操作 📁

**std::fs 提供完整的目录操作功能，从遍历到创建删除。**

#### 目录遍历

```rust
use std::fs;

// read_dir 返回迭代器，惰性遍历
for entry in fs::read_dir(".")? {
    let entry = entry?;  // DirEntry

    // 获取路径
    let path = entry.path();
    println!("路径: {:?}", path);

    // 获取文件名
    let name = entry.file_name();
    println!("文件名: {:?}", name);

    // 获取文件类型（无需额外系统调用）
    let file_type = entry.file_type()?;
    if file_type.is_file() {
        println!("  是文件");
    } else if file_type.is_dir() {
        println!("  是目录");
    } else if file_type.is_symlink() {
        println!("  是符号链接");
    }

    // 获取元数据
    let metadata = entry.metadata()?;
    println!("  大小: {} 字节", metadata.len());
}
```

#### DirEntry 结构体详解

```rust
use std::fs::{self, DirEntry};

fn process_entry(entry: DirEntry) -> std::io::Result<()> {
    // 常用方法
    let path = entry.path();           // PathBuf - 完整路径
    let name = entry.file_name();      // OsString - 仅文件名
    let file_type = entry.file_type()?;// FileType - 文件类型
    let metadata = entry.metadata()?;  // Metadata - 完整元数据

    Ok(())
}
```

#### 目录创建与删除

```rust
use std::fs;

// 创建单层目录
fs::create_dir("new_dir")?;

// 创建多层目录（类似 mkdir -p）
fs::create_dir_all("a/b/c/d")?;

// 删除空目录
fs::remove_dir("empty_dir")?;

// 递归删除目录（包含所有内容）
fs::remove_dir_all("dir_with_contents")?;
```

**在 fd 源码中的应用：**
```rust
// fd 使用 ignore crate 的 WalkDir/WalkParallel
// 这些是对 std::fs::read_dir 的高级封装

// 简化版 fd 遍历逻辑
fn search_directory(path: &Path, pattern: &str) -> io::Result<()> {
    for entry in fs::read_dir(path)? {
        let entry = entry?;
        let path = entry.path();

        // 检查文件名是否匹配
        if let Some(name) = path.file_name() {
            if name.to_string_lossy().contains(pattern) {
                println!("{}", path.display());
            }
        }

        // 递归进入子目录
        if entry.file_type()?.is_dir() {
            search_directory(&path, pattern)?;
        }
    }
    Ok(())
}
```

---

### 核心概念3：元数据操作 📊

**Metadata 结构体包含文件的所有属性信息，是 fd 过滤功能的核心。**

#### 获取元数据

```rust
use std::fs;

// 方式1：直接获取
let metadata = fs::metadata("file.txt")?;

// 方式2：从 DirEntry 获取（更高效，某些平台可避免额外系统调用）
for entry in fs::read_dir(".")? {
    let entry = entry?;
    let metadata = entry.metadata()?;
}

// 方式3：获取符号链接本身的元数据（不跟踪）
let symlink_meta = fs::symlink_metadata("link")?;
```

#### Metadata 常用方法

```rust
use std::fs;
use std::time::SystemTime;

let meta = fs::metadata("file.txt")?;

// ===== 文件类型判断 =====
meta.is_file()    // 是否是普通文件
meta.is_dir()     // 是否是目录
meta.is_symlink() // 是否是符号链接

// ===== 文件大小 =====
let size: u64 = meta.len();  // 字节数

// ===== 时间戳 =====
let modified: SystemTime = meta.modified()?;   // 修改时间
let accessed: SystemTime = meta.accessed()?;   // 访问时间
let created: SystemTime = meta.created()?;     // 创建时间（部分平台支持）

// ===== 权限（Unix）=====
let permissions = meta.permissions();
let readonly = permissions.readonly();

#[cfg(unix)]
{
    use std::os::unix::fs::PermissionsExt;
    let mode = permissions.mode();  // Unix 权限模式（如 0o755）
}

// ===== 文件类型详情 =====
let file_type = meta.file_type();
file_type.is_file()
file_type.is_dir()
file_type.is_symlink()
```

#### FileType 详解

```rust
use std::fs;

let file_type = fs::metadata("path")?.file_type();

// 三种基本类型
if file_type.is_file() {
    println!("普通文件");
} else if file_type.is_dir() {
    println!("目录");
} else if file_type.is_symlink() {
    println!("符号链接");
}

// 注意：is_symlink() 只在使用 symlink_metadata 时才可能返回 true
// 因为 metadata() 会跟踪符号链接
let meta = fs::metadata("link")?;         // 跟踪链接，获取目标文件信息
let meta = fs::symlink_metadata("link")?; // 获取链接本身信息
```

**在 fd 源码中的应用：**
```rust
// fd 的 --type 参数使用 FileType 过滤
// fd -t f  → 只显示文件
// fd -t d  → 只显示目录
// fd -t l  → 只显示符号链接

// fd 的 --size 参数使用 metadata.len() 过滤
// fd --size +1M  → 大于 1MB 的文件

// fd 的 --changed-within 参数使用 metadata.modified() 过滤
// fd --changed-within 1d  → 1 天内修改的文件

// 简化版过滤实现
fn matches_filter(entry: &DirEntry, filter: &Filter) -> bool {
    let meta = match entry.metadata() {
        Ok(m) => m,
        Err(_) => return false,
    };

    // 类型过滤
    if let Some(ref file_type) = filter.file_type {
        match file_type {
            FilterType::File => if !meta.is_file() { return false; },
            FilterType::Dir => if !meta.is_dir() { return false; },
            FilterType::Symlink => {
                // 需要使用 symlink_metadata
            },
        }
    }

    // 大小过滤
    if let Some(min_size) = filter.min_size {
        if meta.len() < min_size { return false; }
    }

    // 时间过滤
    if let Some(ref since) = filter.modified_since {
        if let Ok(modified) = meta.modified() {
            if modified < *since { return false; }
        }
    }

    true
}
```

---

### 扩展概念4：符号链接操作 🔗

```rust
use std::fs;

// 创建符号链接（Unix）
#[cfg(unix)]
std::os::unix::fs::symlink("target", "link")?;

// 读取链接目标
let target = fs::read_link("link")?;
println!("链接指向: {:?}", target);

// 获取链接本身的元数据（不跟踪）
let link_meta = fs::symlink_metadata("link")?;
assert!(link_meta.file_type().is_symlink());

// 获取链接目标的元数据（跟踪）
let target_meta = fs::metadata("link")?;
// 返回的是目标文件的元数据
```

---

### 扩展概念5：文件复制与移动 📋

```rust
use std::fs;

// 复制文件
fs::copy("source.txt", "dest.txt")?;

// 重命名/移动文件
fs::rename("old_name.txt", "new_name.txt")?;

// 注意：rename 可能无法跨文件系统
// 跨文件系统移动需要：copy + remove
```

---

### 扩展概念6：权限管理 🔒

```rust
use std::fs;

// 获取权限
let perms = fs::metadata("file.txt")?.permissions();
println!("只读: {}", perms.readonly());

// 设置只读
let mut perms = fs::metadata("file.txt")?.permissions();
perms.set_readonly(true);
fs::set_permissions("file.txt", perms)?;

// Unix 特定权限
#[cfg(unix)]
{
    use std::os::unix::fs::PermissionsExt;

    let perms = fs::metadata("script.sh")?.permissions();
    let mode = perms.mode();
    println!("权限模式: {:o}", mode);  // 如 755

    // 设置可执行权限
    let mut perms = perms;
    perms.set_mode(0o755);
    fs::set_permissions("script.sh", perms)?;
}
```

---

### 扩展概念7：路径规范化 🛤️

```rust
use std::fs;

// 获取绝对路径（规范化，解析符号链接）
let abs_path = fs::canonicalize("./relative/path")?;
println!("绝对路径: {:?}", abs_path);

// 注意：canonicalize 要求路径必须存在
// 如果路径不存在会返回错误
```

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 fd 源码阅读：

### 4.1 快速读写文件

```rust
use std::fs;

// 读取整个文件为字符串
let content = fs::read_to_string("config.txt")?;

// 写入字符串到文件（覆盖）
fs::write("output.txt", "Hello, World!")?;
```

### 4.2 遍历目录

```rust
use std::fs;

for entry in fs::read_dir(".")? {
    let entry = entry?;
    println!("{:?}", entry.path());
}
```

### 4.3 获取文件元数据

```rust
use std::fs;

let meta = fs::metadata("file.txt")?;
println!("大小: {} 字节", meta.len());
println!("是文件: {}", meta.is_file());
println!("是目录: {}", meta.is_dir());
```

### 4.4 判断文件类型

```rust
use std::fs;

let file_type = fs::metadata("path")?.file_type();

if file_type.is_file() {
    println!("普通文件");
} else if file_type.is_dir() {
    println!("目录");
} else if file_type.is_symlink() {
    println!("符号链接");
}
```

### 4.5 错误处理

```rust
use std::fs;
use std::io;

fn read_config() -> io::Result<String> {
    // ? 运算符自动传播错误
    let content = fs::read_to_string("config.txt")?;
    Ok(content)
}

// 或者处理错误
match fs::read_to_string("config.txt") {
    Ok(content) => println!("内容: {}", content),
    Err(e) => {
        match e.kind() {
            io::ErrorKind::NotFound => println!("文件不存在"),
            io::ErrorKind::PermissionDenied => println!("权限不足"),
            _ => println!("其他错误: {}", e),
        }
    }
}
```

**这些知识足以：**
- 理解 fd 源码中的文件操作
- 编写简单的文件处理程序
- 为学习 walkdir/ignore crate 打基础
- 理解 fd 的过滤功能实现

---

## 5. 【1个类比】

### 用前端开发理解 Rust std::fs

#### 类比1：fs::read_to_string ≈ fs.readFileSync 📖

**Rust:**
```rust
use std::fs;

let content = fs::read_to_string("file.txt")?;
println!("{}", content);
```

**Node.js:**
```javascript
const fs = require('fs');

const content = fs.readFileSync('file.txt', 'utf8');
console.log(content);
```

**相似性：**
- 都是同步阻塞读取
- 都返回字符串
- 都会抛出错误（Rust 返回 Result）

---

#### 类比2：fs::write ≈ fs.writeFileSync 📝

**Rust:**
```rust
use std::fs;

fs::write("output.txt", "Hello, Rust!")?;
```

**Node.js:**
```javascript
const fs = require('fs');

fs.writeFileSync('output.txt', 'Hello, Node!');
```

**相似性：**
- 都是同步覆盖写入
- 文件不存在会创建

---

#### 类比3：fs::read_dir ≈ fs.readdirSync 📁

**Rust:**
```rust
use std::fs;

for entry in fs::read_dir(".")? {
    let entry = entry?;
    println!("{:?}", entry.file_name());
}
```

**Node.js:**
```javascript
const fs = require('fs');

const entries = fs.readdirSync('.', { withFileTypes: true });
for (const entry of entries) {
    console.log(entry.name);
}
```

**差异：**
- Rust `read_dir` 返回惰性迭代器
- Node.js `readdirSync` 返回数组（全部加载到内存）
- Rust 的 DirEntry 类似 Node.js 的 Dirent

---

#### 类比4：fs::metadata ≈ fs.statSync 📊

**Rust:**
```rust
use std::fs;

let meta = fs::metadata("file.txt")?;
println!("大小: {}", meta.len());
println!("是目录: {}", meta.is_dir());
```

**Node.js:**
```javascript
const fs = require('fs');

const stats = fs.statSync('file.txt');
console.log('大小:', stats.size);
console.log('是目录:', stats.isDirectory());
```

**对应关系：**
| Rust Metadata | Node.js Stats |
|---------------|---------------|
| `len()` | `size` |
| `is_file()` | `isFile()` |
| `is_dir()` | `isDirectory()` |
| `is_symlink()` | `isSymbolicLink()` |
| `modified()` | `mtime` |
| `accessed()` | `atime` |
| `created()` | `birthtime` |

---

#### 类比5：File::open/create ≈ fs.createReadStream/WriteStream 🔄

**Rust:**
```rust
use std::fs::File;
use std::io::{BufReader, BufRead};

let file = File::open("large.txt")?;
let reader = BufReader::new(file);

for line in reader.lines() {
    println!("{}", line?);
}
```

**Node.js:**
```javascript
const fs = require('fs');
const readline = require('readline');

const stream = fs.createReadStream('large.txt');
const rl = readline.createInterface({ input: stream });

for await (const line of rl) {
    console.log(line);
}
```

**相似性：**
- 都适合处理大文件
- 流式处理，不会一次性加载到内存
- 需要手动管理缓冲

---

### 类比总结表

| Rust std::fs | Node.js fs | 说明 |
|--------------|------------|------|
| `fs::read_to_string` | `fs.readFileSync` | 读取文件为字符串 |
| `fs::read` | `fs.readFileSync` (Buffer) | 读取文件为字节 |
| `fs::write` | `fs.writeFileSync` | 写入文件 |
| `fs::read_dir` | `fs.readdirSync` | 遍历目录 |
| `fs::metadata` | `fs.statSync` | 获取文件信息 |
| `fs::symlink_metadata` | `fs.lstatSync` | 获取链接信息 |
| `fs::create_dir` | `fs.mkdirSync` | 创建目录 |
| `fs::create_dir_all` | `fs.mkdirSync({recursive:true})` | 递归创建目录 |
| `fs::remove_file` | `fs.unlinkSync` | 删除文件 |
| `fs::remove_dir` | `fs.rmdirSync` | 删除空目录 |
| `fs::remove_dir_all` | `fs.rmSync({recursive:true})` | 递归删除目录 |
| `fs::copy` | `fs.copyFileSync` | 复制文件 |
| `fs::rename` | `fs.renameSync` | 重命名/移动 |
| `fs::canonicalize` | `fs.realpathSync` | 获取绝对路径 |
| `File::open` | `fs.createReadStream` | 打开文件流 |
| `File::create` | `fs.createWriteStream` | 创建文件流 |

**关键差异：**

1. **错误处理**：
   - Rust 使用 `Result<T, io::Error>`，编译器强制处理
   - Node.js 抛出异常或回调 error

2. **异步支持**：
   - Rust std::fs 只有同步 API
   - Node.js 有 sync/callback/promise 三种形式
   - Rust 异步文件操作需要 tokio/async-std

3. **迭代器**：
   - Rust `read_dir` 返回惰性迭代器
   - Node.js `readdirSync` 返回完整数组

---

## 6. 【反直觉点】

### 误区1：std::fs 是异步的 ❌

**错误观点：** "Rust 很现代，std::fs 应该是异步的吧？"

**为什么错？**
- std::fs 的所有函数都是**同步阻塞**的
- 调用 `fs::read_to_string` 时，当前线程会等待 I/O 完成
- 异步文件操作需要 tokio 或 async-std

**为什么人们容易这样错？**
- 现代 JavaScript (Node.js) 推荐异步 API
- Rust 有 async/await，误以为标准库也是异步的
- 不了解 Rust 标准库的设计哲学（最小化、零成本抽象）

**正确理解：**
```rust
use std::fs;
use std::thread;
use std::time::Instant;

fn main() {
    let start = Instant::now();

    // 同步读取 - 会阻塞当前线程
    let content = fs::read_to_string("large_file.txt").unwrap();

    println!("读取完成，耗时: {:?}", start.elapsed());
    // 在读取期间，这个线程什么都做不了
}

// 如果需要异步，使用 tokio
// use tokio::fs;
// let content = fs::read_to_string("file.txt").await?;
```

**fd 的做法：**
```rust
// fd 使用多线程 + 同步 fs 操作
// 每个工作线程独立进行同步的文件操作
// 通过并行弥补单线程阻塞的问题
```

---

### 误区2：read_dir 返回所有文件 ❌

**错误观点：** "调用 read_dir 后，所有文件就都在内存里了。"

**为什么错？**
- `read_dir` 返回的是**惰性迭代器** `ReadDir`
- 文件条目是按需读取的，不是一次性加载
- 遍历时才会逐个从操作系统获取

**为什么人们容易这样错？**
- 其他语言（如 Python `os.listdir`）返回完整列表
- 直觉上认为"读取目录"就是读取全部内容
- 不了解迭代器的惰性特性

**正确理解：**
```rust
use std::fs;

fn main() -> std::io::Result<()> {
    // read_dir 立即返回，此时还没有读取任何条目
    let read_dir = fs::read_dir(".")?;

    println!("read_dir 已返回，但还没有读取条目");

    // 遍历时才逐个读取
    for entry in read_dir {
        let entry = entry?;  // 这里才真正读取一个条目
        println!("{:?}", entry.file_name());

        // 可以在任意时刻停止，不会浪费资源
        // break;
    }

    Ok(())
}
```

**惰性迭代器的优势：**
```rust
use std::fs;

// 只需要前 10 个文件
let first_ten: Vec<_> = fs::read_dir(".")?
    .take(10)          // 只读取 10 个
    .filter_map(|e| e.ok())
    .collect();

// 如果目录有 100 万个文件，也只读取 10 个！
```

---

### 误区3：metadata 总是跟踪符号链接 ❌

**错误观点：** "用 metadata 可以判断是否是符号链接。"

**为什么错？**
- `fs::metadata` 会**跟踪**（follow）符号链接
- 它返回的是链接**目标**的元数据
- 要获取链接本身的信息，需要 `fs::symlink_metadata`

**为什么人们容易这样错？**
- 函数名是 metadata，直觉上应该返回该路径的信息
- 不了解符号链接的跟踪行为
- 很多操作系统命令默认跟踪链接

**正确理解：**
```rust
use std::fs;

fn main() -> std::io::Result<()> {
    // 假设 link 是指向 target.txt 的符号链接

    // metadata 跟踪链接，返回 target.txt 的信息
    let meta = fs::metadata("link")?;
    println!("is_symlink: {}", meta.file_type().is_symlink());  // false!
    println!("is_file: {}", meta.is_file());  // true（因为 target.txt 是文件）

    // symlink_metadata 不跟踪，返回 link 本身的信息
    let link_meta = fs::symlink_metadata("link")?;
    println!("is_symlink: {}", link_meta.file_type().is_symlink());  // true!

    Ok(())
}
```

**fd 的处理：**
```rust
// fd 有 -L/--follow 选项控制是否跟踪符号链接
// fd -L pattern  → 使用 metadata，跟踪链接
// fd pattern     → 使用 symlink_metadata，不跟踪

// fd -t l pattern  → 只搜索符号链接
// 必须使用 symlink_metadata 才能识别符号链接
```

---

## 7. 【实战代码】

```rust
use std::fs::{self, File, DirEntry};
use std::io::{self, Read, Write, BufReader, BufRead};
use std::path::{Path, PathBuf};
use std::time::SystemTime;

fn main() -> io::Result<()> {
    // ===== 场景1：文件读写基础 =====
    println!("===== 场景1：文件读写基础 =====\n");

    // 写入文件
    let test_content = "Hello, Rust fs!\n这是测试内容。\n第三行。";
    fs::write("test_file.txt", test_content)?;
    println!("  写入文件: test_file.txt");

    // 读取文件
    let content = fs::read_to_string("test_file.txt")?;
    println!("  读取内容:\n{}", content);

    // 追加写入
    let mut file = fs::OpenOptions::new()
        .append(true)
        .open("test_file.txt")?;
    writeln!(file, "追加的第四行。")?;
    println!("  追加完成");

    // 再次读取验证
    let content = fs::read_to_string("test_file.txt")?;
    println!("  追加后内容:\n{}\n", content);

    // ===== 场景2：目录遍历 =====
    println!("===== 场景2：目录遍历 =====\n");

    // 创建测试目录结构
    fs::create_dir_all("test_dir/subdir1")?;
    fs::create_dir_all("test_dir/subdir2")?;
    fs::write("test_dir/file1.txt", "content1")?;
    fs::write("test_dir/file2.rs", "fn main() {}")?;
    fs::write("test_dir/subdir1/nested.txt", "nested")?;
    println!("  创建测试目录结构完成");

    // 遍历目录（单层）
    println!("\n  遍历 test_dir:");
    for entry in fs::read_dir("test_dir")? {
        let entry = entry?;
        let file_type = entry.file_type()?;
        let type_str = if file_type.is_dir() {
            "[目录]"
        } else if file_type.is_file() {
            "[文件]"
        } else {
            "[其他]"
        };
        println!("    {} {:?}", type_str, entry.file_name());
    }

    // ===== 场景3：获取文件元数据 =====
    println!("\n===== 场景3：文件元数据 =====\n");

    let meta = fs::metadata("test_file.txt")?;
    println!("  文件: test_file.txt");
    println!("  大小: {} 字节", meta.len());
    println!("  是文件: {}", meta.is_file());
    println!("  是目录: {}", meta.is_dir());
    println!("  只读: {}", meta.permissions().readonly());

    if let Ok(modified) = meta.modified() {
        println!("  修改时间: {:?}", modified);
    }

    // ===== 场景4：递归遍历目录树 =====
    println!("\n===== 场景4：递归遍历目录树 =====\n");

    fn visit_dirs(dir: &Path, depth: usize) -> io::Result<()> {
        let indent = "  ".repeat(depth);

        for entry in fs::read_dir(dir)? {
            let entry = entry?;
            let path = entry.path();
            let name = entry.file_name();

            if entry.file_type()?.is_dir() {
                println!("{}📁 {:?}", indent, name);
                visit_dirs(&path, depth + 1)?;
            } else {
                println!("{}📄 {:?}", indent, name);
            }
        }
        Ok(())
    }

    println!("  目录树:");
    visit_dirs(Path::new("test_dir"), 2)?;

    // ===== 场景5：模拟 fd 文件过滤 =====
    println!("\n===== 场景5：模拟 fd 文件过滤 =====\n");

    #[derive(Debug)]
    struct FileFilter {
        extension: Option<String>,
        min_size: Option<u64>,
        file_type: Option<String>,  // "f", "d", "l"
    }

    fn matches_filter(entry: &DirEntry, filter: &FileFilter) -> bool {
        let path = entry.path();

        // 扩展名过滤
        if let Some(ref ext) = filter.extension {
            match path.extension() {
                Some(e) if e == ext.as_str() => {}
                _ => return false,
            }
        }

        // 文件类型过滤
        if let Some(ref ft) = filter.file_type {
            let file_type = match entry.file_type() {
                Ok(t) => t,
                Err(_) => return false,
            };

            match ft.as_str() {
                "f" if !file_type.is_file() => return false,
                "d" if !file_type.is_dir() => return false,
                _ => {}
            }
        }

        // 大小过滤
        if let Some(min_size) = filter.min_size {
            let size = match entry.metadata() {
                Ok(m) => m.len(),
                Err(_) => return false,
            };
            if size < min_size {
                return false;
            }
        }

        true
    }

    fn search_with_filter(dir: &Path, filter: &FileFilter, results: &mut Vec<PathBuf>) -> io::Result<()> {
        for entry in fs::read_dir(dir)? {
            let entry = entry?;
            let path = entry.path();

            if matches_filter(&entry, filter) {
                results.push(path.clone());
            }

            if entry.file_type()?.is_dir() {
                search_with_filter(&path, filter, results)?;
            }
        }
        Ok(())
    }

    // 搜索所有 .txt 文件
    let filter = FileFilter {
        extension: Some("txt".to_string()),
        min_size: None,
        file_type: Some("f".to_string()),
    };

    let mut results = Vec::new();
    search_with_filter(Path::new("test_dir"), &filter, &mut results)?;

    println!("  过滤条件: {:?}", filter);
    println!("  搜索结果:");
    for path in &results {
        println!("    {:?}", path);
    }

    // ===== 场景6：错误处理最佳实践 =====
    println!("\n===== 场景6：错误处理 =====\n");

    // 处理不存在的文件
    match fs::read_to_string("nonexistent.txt") {
        Ok(content) => println!("  内容: {}", content),
        Err(e) => {
            match e.kind() {
                io::ErrorKind::NotFound => println!("  错误: 文件不存在"),
                io::ErrorKind::PermissionDenied => println!("  错误: 权限不足"),
                _ => println!("  错误: {}", e),
            }
        }
    }

    // 使用 unwrap_or_default 提供默认值
    let content = fs::read_to_string("config.txt").unwrap_or_default();
    println!("  配置内容（默认空）: '{}'", content);

    // 使用 ? 传播错误
    fn read_config() -> io::Result<String> {
        let content = fs::read_to_string("config.txt")?;
        Ok(content)
    }

    match read_config() {
        Ok(c) => println!("  配置: {}", c),
        Err(_) => println!("  使用默认配置"),
    }

    // ===== 场景7：大文件流式处理 =====
    println!("\n===== 场景7：流式处理 =====\n");

    // 创建一个多行文件
    let lines = (1..=100).map(|i| format!("Line {}", i)).collect::<Vec<_>>().join("\n");
    fs::write("lines.txt", &lines)?;

    // 流式逐行读取
    let file = File::open("lines.txt")?;
    let reader = BufReader::new(file);

    println!("  前 5 行:");
    for (i, line) in reader.lines().take(5).enumerate() {
        println!("    {}: {}", i + 1, line?);
    }

    // ===== 清理测试文件 =====
    println!("\n===== 清理测试文件 =====\n");

    fs::remove_file("test_file.txt")?;
    fs::remove_file("lines.txt")?;
    fs::remove_dir_all("test_dir")?;
    println!("  清理完成");

    println!("\n===== 所有场景演示完毕 =====");

    Ok(())
}
```

**运行输出示例：**
```
===== 场景1：文件读写基础 =====

  写入文件: test_file.txt
  读取内容:
Hello, Rust fs!
这是测试内容。
第三行。
  追加完成
  追加后内容:
Hello, Rust fs!
这是测试内容。
第三行。
追加的第四行。

===== 场景2：目录遍历 =====

  创建测试目录结构完成

  遍历 test_dir:
    [目录] "subdir1"
    [目录] "subdir2"
    [文件] "file1.txt"
    [文件] "file2.rs"

===== 场景3：文件元数据 =====

  文件: test_file.txt
  大小: 67 字节
  是文件: true
  是目录: false
  只读: false
  修改时间: SystemTime { tv_sec: ..., tv_nsec: ... }

===== 场景4：递归遍历目录树 =====

  目录树:
    📁 "subdir1"
      📄 "nested.txt"
    📁 "subdir2"
    📄 "file1.txt"
    📄 "file2.rs"

===== 场景5：模拟 fd 文件过滤 =====

  过滤条件: FileFilter { extension: Some("txt"), min_size: None, file_type: Some("f") }
  搜索结果:
    "test_dir/file1.txt"
    "test_dir/subdir1/nested.txt"

===== 场景6：错误处理 =====

  错误: 文件不存在
  配置内容（默认空）: ''
  使用默认配置

===== 场景7：流式处理 =====

  前 5 行:
    1: Line 1
    2: Line 2
    3: Line 3
    4: Line 4
    5: Line 5

===== 清理测试文件 =====

  清理完成

===== 所有场景演示完毕 =====
```

---

## 8. 【面试必问】

### 问题1："Rust std::fs 和其他语言的文件操作有什么区别？"

**普通回答（❌ 不出彩）：**
"Rust 的 std::fs 是标准库的文件操作模块，提供读写文件、遍历目录等功能。"

**出彩回答（✅ 推荐）：**

> **Rust std::fs 有三个核心特点：**
>
> 1. **同步 API + 显式异步**：
>    - std::fs 是纯同步 API，调用会阻塞当前线程
>    - 异步需要显式使用 tokio::fs 或 async-std
>    - 这与 Node.js 的 callback/promise 默认异步不同
>    - 设计哲学：Rust 标准库追求最小化和零成本抽象
>
> 2. **强制错误处理**：
>    - 所有操作返回 `io::Result<T>`
>    - 编译器强制处理错误，不能忽略
>    - 比 try-catch 更安全，错误不会被意外吞掉
>
> 3. **零成本抽象**：
>    - `read_dir` 返回惰性迭代器，按需读取
>    - `File` 实现了 `Read`/`Write` trait，支持泛型编程
>    - 与 OS API 一一对应，无额外开销
>
> **与其他语言的对比：**
>
> | 特性 | Rust std::fs | Node.js fs | Python os/pathlib |
> |------|--------------|------------|-------------------|
> | 默认模式 | 同步 | 异步 | 同步 |
> | 错误处理 | Result（强制） | 异常（可忽略） | 异常（可忽略） |
> | 目录遍历 | 惰性迭代器 | 数组 | 生成器/列表 |
> | 类型安全 | 编译期 | 无 | 运行期 |
>
> **在 fd 中的应用**：fd 选择多线程 + 同步 fs 而不是 async，因为文件遍历是 CPU/IO 混合型任务，多线程更高效且代码更简单。

**为什么这个回答出彩？**
1. ✅ 分析了设计哲学而非只列举功能
2. ✅ 与其他语言对比，展示了全面理解
3. ✅ 解释了"为什么这样设计"
4. ✅ 联系实际项目说明应用场景

---

### 问题2："如何高效地遍历大型目录结构？"

**普通回答（❌ 不出彩）：**
"用 fs::read_dir 递归遍历就行了。"

**出彩回答（✅ 推荐）：**

> **高效遍历大型目录有几个层次的优化：**
>
> 1. **基础方案：std::fs::read_dir 递归**
>    ```rust
>    fn visit(path: &Path) -> io::Result<()> {
>        for entry in fs::read_dir(path)? {
>            let entry = entry?;
>            if entry.file_type()?.is_dir() {
>                visit(&entry.path())?;
>            }
>        }
>        Ok(())
>    }
>    ```
>    - 优点：简单，无依赖
>    - 缺点：单线程，栈深度受限
>
> 2. **进阶方案：walkdir crate**
>    ```rust
>    use walkdir::WalkDir;
>    for entry in WalkDir::new(".").max_depth(10) {
>        // ...
>    }
>    ```
>    - 迭代器而非递归，避免栈溢出
>    - 支持深度限制、跟踪符号链接等选项
>
> 3. **高效方案：ignore crate（fd 使用）**
>    ```rust
>    use ignore::WalkBuilder;
>    WalkBuilder::new(".")
>        .hidden(false)
>        .git_ignore(true)
>        .threads(num_cpus::get())
>        .build_parallel()
>        .run(|| { /* 并行处理 */ });
>    ```
>    - 支持 .gitignore 规则
>    - 内置多线程并行遍历
>    - 自动跳过隐藏文件
>
> 4. **性能优化技巧**：
>    - 使用 `entry.file_type()` 而非 `entry.metadata()`（更少系统调用）
>    - 提前过滤，减少不必要的递归
>    - 多线程并行遍历不同子目录
>
> **fd 的做法**：使用 ignore crate 的 WalkParallel，结合多线程实现每秒数万文件的遍历速度。

**为什么这个回答出彩？**
1. ✅ 分层次从简单到高效
2. ✅ 提供了实际代码示例
3. ✅ 分析了各方案的优缺点
4. ✅ 联系 fd 说明工业级实践

---

## 9. 【化骨绵掌】

### 卡片1：std::fs 模块概览 🗂️

**一句话：** std::fs 是 Rust 标准库的文件系统操作模块，提供同步的文件读写、目录操作和元数据访问。

**核心 API：**
```rust
// 文件读写
fs::read_to_string / fs::read / fs::write

// 目录操作
fs::read_dir / fs::create_dir / fs::remove_dir

// 元数据
fs::metadata / fs::symlink_metadata

// 文件操作
fs::copy / fs::rename / fs::remove_file
```

**应用：** fd 底层依赖 std::fs 获取文件信息，上层使用 ignore crate 实现高效遍历。

---

### 卡片2：文件读取三种方式 📖

**一句话：** 根据文件大小和需求选择不同的读取方式。

**三种方式：**
```rust
// 1. 一次性读取为字符串（小文件）
let content = fs::read_to_string("file.txt")?;

// 2. 一次性读取为字节（二进制文件）
let bytes = fs::read("file.bin")?;

// 3. 流式读取（大文件）
let file = File::open("large.txt")?;
let reader = BufReader::new(file);
for line in reader.lines() {
    // 逐行处理
}
```

**应用：** fd 主要读取元数据，很少读取文件内容；ignore crate 读取 .gitignore 文件使用 read_to_string。

---

### 卡片3：文件写入与创建 📝

**一句话：** fs::write 快速写入，File::create + OpenOptions 精细控制。

**写入方式：**
```rust
// 快速写入（覆盖）
fs::write("file.txt", "content")?;

// 创建文件并写入
let mut file = File::create("file.txt")?;
file.write_all(b"content")?;

// 追加写入
let mut file = OpenOptions::new()
    .append(true)
    .open("file.txt")?;
writeln!(file, "new line")?;
```

**应用：** fd 本身不写入文件，但其 --exec 功能可能执行写入操作的命令。

---

### 卡片4：目录遍历基础 📁

**一句话：** read_dir 返回惰性迭代器，每次迭代返回 DirEntry。

**基础遍历：**
```rust
for entry in fs::read_dir(".")? {
    let entry = entry?;      // DirEntry
    let path = entry.path(); // PathBuf
    let name = entry.file_name(); // OsString
    let ft = entry.file_type()?;  // FileType
}
```

**关键：** read_dir 是惰性的，不会一次性加载所有文件！

**应用：** fd 使用 ignore crate 的 WalkParallel，底层基于 read_dir 实现。

---

### 卡片5：Metadata 详解 📊

**一句话：** Metadata 包含文件的所有属性信息，无需读取内容。

**常用方法：**
```rust
let meta = fs::metadata("file")?;

meta.len()          // 文件大小（字节）
meta.is_file()      // 是否是文件
meta.is_dir()       // 是否是目录
meta.modified()?    // 修改时间
meta.permissions()  // 权限信息
meta.file_type()    // FileType
```

**应用：** fd 的 --size、--changed-within 等过滤选项都依赖 Metadata。

---

### 卡片6：FileType 文件类型判断 🏷️

**一句话：** FileType 区分普通文件、目录和符号链接。

**三种类型：**
```rust
let ft = fs::metadata("path")?.file_type();

ft.is_file()    // 普通文件
ft.is_dir()     // 目录
ft.is_symlink() // 符号链接（需用 symlink_metadata）
```

**注意：** `metadata` 跟踪符号链接，`symlink_metadata` 不跟踪。

**应用：** fd -t f/d/l 分别过滤文件/目录/符号链接。

---

### 卡片7：Permissions 权限处理 🔒

**一句话：** Permissions 表示文件权限，跨平台支持 readonly，Unix 支持完整模式。

**权限操作：**
```rust
let perms = fs::metadata("file")?.permissions();

// 跨平台
perms.readonly()  // 是否只读

// Unix 专用
#[cfg(unix)]
{
    use std::os::unix::fs::PermissionsExt;
    perms.mode()  // 如 0o755
}
```

**应用：** fd 可以通过 --exec 结合 chmod 修改权限。

---

### 卡片8：符号链接处理 🔗

**一句话：** 处理符号链接需要区分 metadata 和 symlink_metadata。

**关键区别：**
```rust
// 跟踪链接，获取目标信息
let meta = fs::metadata("link")?;

// 不跟踪，获取链接本身信息
let link_meta = fs::symlink_metadata("link")?;

// 读取链接目标
let target = fs::read_link("link")?;
```

**应用：** fd 默认不跟踪符号链接，-L 选项启用跟踪。

---

### 卡片9：递归目录操作 🔄

**一句话：** 递归遍历目录树是文件搜索的基础。

**递归模式：**
```rust
fn visit(path: &Path) -> io::Result<()> {
    for entry in fs::read_dir(path)? {
        let entry = entry?;
        let path = entry.path();

        println!("{}", path.display());

        if entry.file_type()?.is_dir() {
            visit(&path)?;  // 递归
        }
    }
    Ok(())
}
```

**注意：** 深目录树可能栈溢出，生产环境用 walkdir/ignore。

**应用：** fd 使用 ignore crate 避免手写递归。

---

### 卡片10：fd 源码应用总结 🎯

**一句话：** std::fs 是 fd 文件信息获取的基础层。

**fd 中 std::fs 的应用：**
```
┌─────────────────────────────────┐
│           fd 命令行              │
├─────────────────────────────────┤
│         ignore crate            │ ← 并行遍历 + .gitignore
├─────────────────────────────────┤
│         walkdir crate           │ ← 递归遍历封装
├─────────────────────────────────┤
│          std::fs                │ ← 底层文件操作
│  read_dir | metadata | FileType │
└─────────────────────────────────┘
```

**关键点：**
- fd 不直接递归调用 read_dir
- 使用 ignore crate 实现并行和过滤
- std::fs 提供元数据用于过滤匹配

---

## 10. 【一句话总结】

**std::fs 是 Rust 标准库的同步文件系统操作模块，提供文件读写、目录遍历、元数据访问等功能，fd 通过它获取文件类型、大小、时间等信息实现搜索过滤，是理解 fd 文件处理逻辑的基础。**

---

## 附录

### 学习检查清单

- [ ] 能用 `fs::read_to_string` / `fs::write` 读写文件
- [ ] 能用 `fs::read_dir` 遍历目录
- [ ] 理解 `Metadata` 的常用方法
- [ ] 区分 `metadata` 和 `symlink_metadata`
- [ ] 了解 `FileType` 的三种类型
- [ ] 掌握文件操作的错误处理
- [ ] 理解 fd 如何使用文件元数据进行过滤

### 下一步学习

1. **05_路径处理std::path**：Path/PathBuf 的使用
2. **walkdir crate**：高效递归遍历
3. **ignore crate**：并行遍历 + gitignore 支持
4. **fd 源码 filter 模块**：实际的过滤实现

### 快速参考

```rust
// ===== 读写文件 =====
fs::read_to_string("file")?     // 读取为字符串
fs::read("file")?               // 读取为字节
fs::write("file", content)?     // 写入文件

// ===== 目录操作 =====
fs::read_dir("dir")?            // 遍历目录
fs::create_dir("dir")?          // 创建目录
fs::create_dir_all("a/b/c")?    // 递归创建
fs::remove_dir("dir")?          // 删除空目录
fs::remove_dir_all("dir")?      // 递归删除

// ===== 元数据 =====
fs::metadata("path")?           // 获取元数据（跟踪链接）
fs::symlink_metadata("path")?   // 获取元数据（不跟踪）

// ===== 文件操作 =====
fs::copy("src", "dst")?         // 复制文件
fs::rename("old", "new")?       // 重命名/移动
fs::remove_file("file")?        // 删除文件
fs::canonicalize("path")?       // 获取绝对路径

// ===== Metadata 方法 =====
meta.len()                      // 文件大小
meta.is_file() / is_dir()       // 类型判断
meta.modified()?                // 修改时间
meta.permissions()              // 权限

// ===== File 操作 =====
File::open("file")?             // 只读打开
File::create("file")?           // 创建/覆盖
OpenOptions::new()
    .read(true).write(true)
    .create(true).append(true)
    .open("file")?              // 自定义打开
```

### 参考资源

- [std::fs 官方文档](https://doc.rust-lang.org/std/fs/)
- [std::io 官方文档](https://doc.rust-lang.org/std/io/)
- [walkdir crate](https://docs.rs/walkdir)
- [ignore crate](https://docs.rs/ignore)
- [fd 源码](https://github.com/sharkdp/fd)
