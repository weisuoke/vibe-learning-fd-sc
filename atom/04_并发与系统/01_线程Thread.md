# 线程 Thread

> 🦀 Rust fd 源码学习 - 原子化知识点 01（04_并发与系统）

---

## 1. 【30字核心】

**线程是操作系统最小的执行调度单元，Rust 通过所有权系统在编译期保证线程安全，是 fd 实现高性能并行搜索的基础。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### 线程的第一性原理 🎯

#### 1. 最基础的定义

**线程 = 独立的执行路径**

仅此而已！线程就是程序中可以独立运行的一条执行流。

在操作系统中：
- **进程**是资源分配的基本单位（内存、文件句柄等）
- **线程**是 CPU 调度的基本单位
- 一个进程可以包含多个线程，它们共享进程的资源

```rust
use std::thread;

// 创建一个新线程 = 创建一条新的执行路径
let handle = thread::spawn(|| {
    println!("我是新线程，一条独立的执行路径！");
});
```

#### 2. 为什么需要线程？

**核心矛盾：CPU 性能 vs 程序效率**

现代计算机面临一个根本性问题：

```
单核时代：
├── CPU 执行速度快
├── 程序顺序执行
└── 一次只能做一件事 → 等待 I/O 时 CPU 空闲

多核时代：
├── 多个 CPU 核心
├── 可以同时执行多个任务
└── 问题：如何充分利用多核？→ 答案：多线程
```

**线程解决的三大问题：**

1. **并行计算**：利用多核 CPU 同时处理多个任务
2. **响应性**：主线程不被阻塞，保持响应用户操作
3. **资源共享**：线程间共享内存，通信成本低

#### 3. 线程的三层价值

##### 价值1：并行加速（Parallelism）

多个线程可以在不同 CPU 核心上同时执行：

```rust
use std::thread;
use std::time::Instant;

fn main() {
    let start = Instant::now();

    // 创建 4 个线程并行计算
    let handles: Vec<_> = (0..4)
        .map(|i| {
            thread::spawn(move || {
                // 模拟耗时计算
                let sum: u64 = (i * 1_000_000..(i + 1) * 1_000_000).sum();
                sum
            })
        })
        .collect();

    let total: u64 = handles.into_iter().map(|h| h.join().unwrap()).sum();
    println!("总和: {}, 耗时: {:?}", total, start.elapsed());
}
```

##### 价值2：响应性提升（Responsiveness）

将耗时任务放到后台线程，主线程保持响应：

```rust
// fd 的做法：主线程接收命令，工作线程执行搜索
// 搜索过程中可以随时响应 Ctrl+C 终止信号
```

##### 价值3：资源共享（Resource Sharing）

同一进程内的线程共享内存空间，通信高效：

```rust
use std::sync::Arc;

// 多个线程共享配置（比进程间通信高效得多）
let config = Arc::new(SearchConfig::new());
let config_clone = Arc::clone(&config);

thread::spawn(move || {
    // 访问共享配置
    println!("搜索模式: {}", config_clone.pattern);
});
```

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**
```
1. fd 需要搜索大量文件
   ↓
2. 文件系统遍历是 I/O 密集型任务
   ↓
3. 单线程搜索时，CPU 大部分时间在等待 I/O
   ↓
4. 解决方案：多线程并行搜索不同目录
   ↓
5. 每个线程独立遍历子目录树
   ↓
6. 搜索配置需要共享 → 使用 Arc<Config>
   ↓
7. 搜索结果需要汇总 → 使用 Channel 传递
   ↓
8. 结论：线程 + Arc + Channel = fd 的并行搜索架构
```

**fd 源码中的应用：**
```rust
// fd 使用 ignore crate 的 WalkParallel 进行并行遍历
// 简化版架构示意：
fn search_parallel(config: Arc<Config>) {
    let walker = WalkParallel::new(&config.path);

    walker.run(|| {
        let config = Arc::clone(&config);
        Box::new(move |entry| {
            // 每个工作线程独立处理文件条目
            if matches_pattern(&entry, &config.pattern) {
                // 输出匹配结果
            }
            WalkState::Continue
        })
    });
}
```

#### 5. 一句话总结第一性原理

**线程是解决"CPU 多核并行"问题的基本单元，Rust 通过所有权系统在编译期消除数据竞争，让多线程编程既高效又安全。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：thread::spawn - 创建线程 🚀

**`thread::spawn` 是 Rust 创建新线程的标准方法，接收一个闭包作为线程执行体。**

```rust
use std::thread;

fn main() {
    // 创建新线程
    let handle = thread::spawn(|| {
        println!("Hello from spawned thread!");
    });

    // 等待线程结束
    handle.join().unwrap();
}
```

**函数签名解析：**
```rust
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T,  // 闭包只执行一次
    F: Send + 'static, // 闭包必须可以安全地跨线程传递
    T: Send + 'static, // 返回值必须可以安全地跨线程传递
{
    // ...
}
```

**关键约束解释：**

| 约束 | 含义 | 为什么需要 |
|------|------|-----------|
| `FnOnce` | 闭包只执行一次 | 线程启动后闭包被消耗 |
| `Send` | 可以安全地跨线程传递 | 确保线程安全 |
| `'static` | 生命周期为整个程序运行期 | 线程可能比创建它的作用域活得更久 |

**在 fd 源码中的应用：**
```rust
// fd 不直接使用 thread::spawn，而是使用 ignore crate 的线程池
// 但原理相同：将搜索任务分发到多个工作线程
```

---

### 核心概念2：JoinHandle - 线程句柄 🎫

**`JoinHandle<T>` 是 `spawn` 返回的句柄，用于等待线程结束并获取返回值。**

```rust
use std::thread;

fn main() {
    // spawn 返回 JoinHandle
    let handle: thread::JoinHandle<i32> = thread::spawn(|| {
        // 线程的返回值
        42
    });

    // join() 等待线程结束，返回 Result<T, Box<dyn Any + Send>>
    let result = handle.join();

    match result {
        Ok(value) => println!("线程返回: {}", value),
        Err(_) => println!("线程发生 panic!"),
    }
}
```

**JoinHandle 的关键方法：**

| 方法 | 作用 | 返回值 |
|------|------|--------|
| `join()` | 阻塞等待线程结束 | `Result<T, Box<dyn Any + Send>>` |
| `thread()` | 获取底层 Thread 引用 | `&Thread` |
| `is_finished()` | 检查线程是否已结束 | `bool` |

**重要：如果 JoinHandle 被 drop 而没有 join，线程会被分离（detach）：**
```rust
fn main() {
    thread::spawn(|| {
        println!("我是分离线程");
    });
    // JoinHandle 被 drop，线程继续运行但无法 join
    // 如果主线程先结束，这个线程会被强制终止！
}
```

**在 fd 源码中的应用：**
```rust
// fd 使用线程池管理线程，不直接操作 JoinHandle
// 但搜索完成后需要等待所有工作线程结束
// WalkParallel::run() 内部会等待所有线程完成
```

---

### 核心概念3：move 闭包 - 所有权转移 📦

**`move` 关键字强制闭包获取捕获变量的所有权，这是线程闭包的常见模式。**

**为什么需要 move？**

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3];

    // 错误！闭包可能比 data 活得更久
    // thread::spawn(|| {
    //     println!("{:?}", data); // 编译错误：borrowed value does not live long enough
    // });

    // 正确：使用 move 转移所有权
    let handle = thread::spawn(move || {
        println!("{:?}", data); // data 的所有权已转移到闭包
    });

    // println!("{:?}", data); // 编译错误：data 已被移动

    handle.join().unwrap();
}
```

**move 的工作原理：**

```
不使用 move：
┌─────────────┐     借用      ┌─────────────┐
│ main 线程   │ ───────────→ │   data      │
└─────────────┘              └─────────────┘
       ↑
       │ 借用
┌─────────────┐
│ 子线程闭包  │  ← 编译错误！子线程可能比 main 活得更久
└─────────────┘

使用 move：
┌─────────────┐
│ main 线程   │  data 不再可用
└─────────────┘

┌─────────────┐     所有      ┌─────────────┐
│ 子线程闭包  │ ───────────→ │   data      │
└─────────────┘              └─────────────┘
```

**在 fd 源码中的应用：**
```rust
// fd 需要将搜索配置传递给工作线程
let config = Arc::new(Config::from_args());

// 每个工作线程需要配置的克隆（Arc::clone 是轻量的引用计数增加）
let config_for_thread = Arc::clone(&config);

thread::spawn(move || {
    // move 将 config_for_thread 的所有权转移到线程
    search_with_config(&config_for_thread);
});
```

---

### 扩展概念4：线程生命周期 ⏳

**线程的生命周期从 `spawn` 开始，到闭包执行完毕结束。**

```rust
use std::thread;
use std::time::Duration;

fn main() {
    println!("1. 主线程开始");

    let handle = thread::spawn(|| {
        println!("2. 子线程开始");
        thread::sleep(Duration::from_millis(100));
        println!("4. 子线程结束");
    });

    println!("3. 主线程继续执行");

    handle.join().unwrap(); // 等待子线程结束

    println!("5. 主线程结束");
}

// 输出顺序：1 → 2/3(并发) → 4 → 5
```

**线程生命周期状态图：**
```
                spawn()
    [未创建] ─────────→ [运行中]
                           │
                    ┌──────┴──────┐
                    │             │
                 正常结束      panic!
                    │             │
                    ▼             ▼
               [已完成]      [已崩溃]
                    │             │
                    └──────┬──────┘
                           │
                      join() 获取结果
                           │
                           ▼
                      [已回收]
```

---

### 扩展概念5：线程 panic 处理 💥

**线程 panic 不会影响其他线程，但可以通过 `join()` 检测。**

```rust
use std::thread;

fn main() {
    let handle = thread::spawn(|| {
        panic!("子线程崩溃了！");
    });

    // join() 返回 Err 表示线程 panic
    match handle.join() {
        Ok(_) => println!("线程正常结束"),
        Err(e) => {
            // e 是 Box<dyn Any + Send>，可以尝试转换
            if let Some(s) = e.downcast_ref::<&str>() {
                println!("线程 panic: {}", s);
            } else if let Some(s) = e.downcast_ref::<String>() {
                println!("线程 panic: {}", s);
            } else {
                println!("线程 panic 了，但无法获取消息");
            }
        }
    }

    println!("主线程继续运行！");
}
```

**panic 隔离机制：**
```
┌─────────────────────────────────────────┐
│              进程                        │
│  ┌───────────┐    ┌───────────┐        │
│  │ 主线程    │    │ 子线程    │        │
│  │  正常运行  │    │  panic!   │ ← 不影响其他线程
│  └───────────┘    └───────────┘        │
└─────────────────────────────────────────┘
```

**在 fd 源码中的应用：**
```rust
// fd 的并行遍历中，单个文件处理失败不应该终止整个搜索
// ignore crate 内部会捕获并处理工作线程的错误
```

---

### 扩展概念6：线程局部存储 thread_local! 🗃️

**`thread_local!` 宏定义线程局部变量，每个线程都有自己的独立副本。**

```rust
use std::cell::RefCell;
use std::thread;

// 线程局部变量
thread_local! {
    static COUNTER: RefCell<u32> = RefCell::new(0);
}

fn main() {
    // 主线程修改
    COUNTER.with(|c| {
        *c.borrow_mut() += 1;
    });

    let handle = thread::spawn(|| {
        // 子线程有自己的 COUNTER 副本，初始值为 0
        COUNTER.with(|c| {
            *c.borrow_mut() += 10;
            println!("子线程 COUNTER: {}", c.borrow()); // 10
        });
    });

    handle.join().unwrap();

    COUNTER.with(|c| {
        println!("主线程 COUNTER: {}", c.borrow()); // 1（不受子线程影响）
    });
}
```

**thread_local 的应用场景：**
- 每个线程的缓存
- 线程安全的随机数生成器
- 避免锁竞争的计数器

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 fd 源码阅读：

### 4.1 创建线程 thread::spawn

```rust
use std::thread;

// 最简单的线程创建
let handle = thread::spawn(|| {
    println!("Hello from thread!");
});
```

### 4.2 等待线程 join()

```rust
// 等待线程结束并获取返回值
let result = handle.join().unwrap();
```

### 4.3 move 转移所有权

```rust
let data = String::from("hello");

// move 强制转移所有权到线程
thread::spawn(move || {
    println!("{}", data);
});
```

### 4.4 获取线程返回值

```rust
let handle = thread::spawn(|| {
    42 // 返回值
});

let value = handle.join().unwrap();
println!("返回值: {}", value);
```

### 4.5 处理线程 panic

```rust
match handle.join() {
    Ok(value) => println!("成功: {:?}", value),
    Err(_) => println!("线程 panic 了"),
}
```

**这些知识足以：**
- 理解 fd 源码中的多线程架构
- 创建简单的并行程序
- 为学习 Arc/Mutex/Channel 打基础

---

## 5. 【1个类比】

### 用前端开发理解 Rust 线程

#### 类比1：thread::spawn ≈ new Worker() 🧵

**Rust:**
```rust
use std::thread;

let handle = thread::spawn(|| {
    // 在新线程中执行
    expensive_computation()
});
```

**JavaScript (Web Workers):**
```javascript
// 创建 Web Worker
const worker = new Worker('worker.js');

// worker.js 中执行
self.onmessage = function() {
    expensiveComputation();
};
```

**相似性：**
- 都创建独立的执行环境
- 不阻塞主线程
- 需要特殊方式通信

---

#### 类比2：JoinHandle ≈ Promise 🤝

**Rust:**
```rust
let handle = thread::spawn(|| 42);

// 等待结果（阻塞）
let result = handle.join().unwrap();
```

**JavaScript:**
```javascript
const promise = new Promise((resolve) => {
    // 异步任务
    resolve(42);
});

// 等待结果
const result = await promise;
```

**差异：**
- Rust `join()` 是真正的阻塞
- JS `await` 是非阻塞的异步等待
- Rust 线程是 OS 线程，JS Promise 是事件循环调度

---

#### 类比3：move ≈ postMessage 📬

**Rust:**
```rust
let data = vec![1, 2, 3];

thread::spawn(move || {
    // data 的所有权转移到线程
    println!("{:?}", data);
});
// data 不再可用
```

**JavaScript:**
```javascript
const data = [1, 2, 3];

worker.postMessage(data); // 数据传递给 Worker
// 原始 data 仍可用（JS 是复制或转移）

// 使用 Transferable 实现真正的转移
worker.postMessage(buffer, [buffer]); // buffer 被转移，原始不可用
```

**相似性：**
- 都是将数据"交给"另一个执行环境
- Rust 的 move 是编译期强制的所有权转移
- JS 的 Transferable 是运行时的可选转移

---

#### 类比4：线程池 ≈ Worker Pool 🏊‍♂️

**Rust (使用 rayon 或自定义线程池):**
```rust
// 概念示意
let pool = ThreadPool::new(4);

for task in tasks {
    pool.execute(move || {
        process(task);
    });
}
```

**JavaScript:**
```javascript
// 概念示意
const pool = new WorkerPool(4);

for (const task of tasks) {
    pool.execute(() => process(task));
}
```

**fd 的做法：**
```rust
// fd 使用 ignore crate 的内置并行遍历
// 它内部管理线程池，用户不需要手动创建
WalkParallel::new(&path)
    .threads(num_cpus::get()) // 设置线程数
    .run(|| { /* 回调 */ });
```

---

#### 类比5：主线程 ≈ UI Thread 🖥️

**Rust:**
```rust
fn main() { // 主线程
    let handle = thread::spawn(|| {
        // 后台工作线程
        heavy_computation()
    });

    // 主线程可以继续做其他事
    handle.join().unwrap();
}
```

**JavaScript:**
```javascript
// Main Thread (UI Thread)
function main() {
    const worker = new Worker('heavy.js');

    worker.onmessage = (e) => {
        // 结果回来了，更新 UI
        updateUI(e.data);
    };

    // 主线程保持响应，不被阻塞
}
```

---

### 类比总结表

| Rust 线程概念 | 前端类比 | 相似点 | 差异点 |
|--------------|---------|--------|--------|
| `thread::spawn` | `new Worker()` | 创建独立执行环境 | Rust 是 OS 线程，Worker 是独立进程 |
| `JoinHandle` | `Promise` | 表示异步结果 | Rust 阻塞等待，JS 非阻塞 |
| `move` 闭包 | `postMessage` | 数据传递给另一执行环境 | Rust 编译期强制，JS 运行时 |
| 线程池 | Worker Pool | 复用执行器 | 实现机制不同 |
| 主线程 | UI Thread | 程序入口，需保持响应 | Rust 无事件循环 |
| `thread_local!` | 无直接对应 | - | JS Worker 天然隔离 |

---

## 6. 【反直觉点】

### 误区1：线程越多性能越好 ❌

**错误观点：** "我有 8 核 CPU，创建 100 个线程肯定更快！"

**为什么错？**
- 线程数超过 CPU 核心数后，性能反而下降
- 线程切换有开销（上下文切换）
- 大量线程竞争会导致更多等待

**为什么人们容易这样错？**
- 直觉认为"人多力量大"
- 不了解线程调度的底层机制
- 混淆并发（concurrent）和并行（parallel）

**正确理解：**
```rust
use std::thread;

fn main() {
    // 获取 CPU 核心数
    let num_cpus = std::thread::available_parallelism()
        .map(|n| n.get())
        .unwrap_or(1);

    println!("CPU 核心数: {}", num_cpus);

    // 最佳线程数 ≈ CPU 核心数（CPU 密集型任务）
    // 或稍多一些（I/O 密集型任务，因为线程会等待 I/O）
}
```

**fd 的做法：**
```rust
// fd 默认使用 CPU 核心数作为并行度
// 可以通过 --threads 参数调整
fd --threads 4 pattern
```

---

### 误区2：Rust 线程自动共享数据 ❌

**错误观点：** "同一进程内的线程共享内存，所以数据自动共享。"

**为什么错？**
- Rust 的所有权系统阻止不安全的数据共享
- 跨线程共享数据必须显式使用 `Arc`、`Mutex` 等类型
- 编译器会拒绝任何可能导致数据竞争的代码

**为什么人们容易这样错？**
- 其他语言（C/Java）确实可以直接共享
- 不理解 Rust 的 `Send` 和 `Sync` trait
- 认为共享内存 = 可以随意访问

**正确理解：**
```rust
use std::thread;
use std::sync::Arc;

fn main() {
    let data = vec![1, 2, 3];

    // 错误：不能直接共享
    // let handle = thread::spawn(|| {
    //     println!("{:?}", data); // 编译错误
    // });

    // 正确方式 1：move 转移所有权（不是共享）
    let handle = thread::spawn(move || {
        println!("{:?}", data); // data 被转移到这里
    });
    handle.join().unwrap();

    // 正确方式 2：Arc 共享（只读）
    let data = Arc::new(vec![1, 2, 3]);
    let data_clone = Arc::clone(&data);

    let handle = thread::spawn(move || {
        println!("{:?}", data_clone); // 通过 Arc 共享
    });

    println!("{:?}", data); // 主线程也能访问
    handle.join().unwrap();
}
```

---

### 误区3：子线程会随主线程优雅退出 ❌

**错误观点：** "主线程结束时，子线程会完成手头工作后再退出。"

**为什么错？**
- 主线程结束 → 进程结束 → 所有子线程被**强制终止**
- 子线程没有机会执行清理代码
- 可能导致数据丢失或资源泄漏

**为什么人们容易这样错？**
- 期望有类似"优雅关闭"的机制
- 其他语言可能有不同的行为
- 没有明确 join 的习惯

**正确理解：**
```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        println!("子线程开始");
        thread::sleep(Duration::from_secs(2)); // 模拟耗时工作
        println!("子线程结束"); // 可能永远不会执行！
    });

    // 错误：主线程立即结束
    // println!("主线程结束");
    // 子线程被强制终止，"子线程结束"不会打印

    // 正确：等待子线程完成
    handle.join().unwrap();
    println!("主线程结束");
}
```

**fd 的做法：**
```rust
// fd 确保在退出前等待所有搜索线程完成
// 或者响应 Ctrl+C 时优雅地终止搜索
```

---

## 7. 【实战代码】

```rust
use std::thread;
use std::sync::mpsc;
use std::time::{Duration, Instant};
use std::path::PathBuf;

fn main() {
    // ===== 场景1：基础线程创建与 join =====
    println!("===== 场景1：基础线程创建 =====\n");

    let handle = thread::spawn(|| {
        println!("  子线程: 开始执行");
        thread::sleep(Duration::from_millis(100));
        println!("  子线程: 执行完毕");
        42 // 返回值
    });

    println!("  主线程: 继续执行其他工作...");

    let result = handle.join().unwrap();
    println!("  子线程返回值: {}\n", result);

    // ===== 场景2：move 闭包传递数据 =====
    println!("===== 场景2：move 闭包 =====\n");

    let message = String::from("Hello from main thread!");
    let numbers = vec![1, 2, 3, 4, 5];

    let handle = thread::spawn(move || {
        println!("  收到消息: {}", message);
        println!("  收到数据: {:?}", numbers);
        numbers.iter().sum::<i32>() // 返回求和结果
    });

    // message 和 numbers 已被 move，这里不能再使用
    let sum = handle.join().unwrap();
    println!("  求和结果: {}\n", sum);

    // ===== 场景3：多线程并行计算 =====
    println!("===== 场景3：并行计算 =====\n");

    let start = Instant::now();

    // 将计算任务分成 4 份
    let chunk_size = 25_000_000;
    let mut handles = vec![];

    for i in 0..4 {
        let start_num = i * chunk_size;
        let end_num = start_num + chunk_size;

        let handle = thread::spawn(move || {
            let sum: u64 = (start_num..end_num)
                .map(|n| (n % 100) as u64)
                .sum();
            println!("  线程 {} 完成，范围 {}..{}", i, start_num, end_num);
            sum
        });
        handles.push(handle);
    }

    // 收集所有结果
    let total: u64 = handles
        .into_iter()
        .map(|h| h.join().unwrap())
        .sum();

    println!("  总计算结果: {}", total);
    println!("  并行耗时: {:?}\n", start.elapsed());

    // ===== 场景4：线程间通信（Channel 预览）=====
    println!("===== 场景4：线程间通信 =====\n");

    let (tx, rx) = mpsc::channel();

    // 生产者线程
    let producer = thread::spawn(move || {
        let messages = vec!["消息1", "消息2", "消息3"];
        for msg in messages {
            tx.send(msg).unwrap();
            println!("  发送: {}", msg);
            thread::sleep(Duration::from_millis(50));
        }
        println!("  发送完毕");
    });

    // 主线程作为消费者
    println!("  主线程开始接收...");
    for received in rx {
        println!("  接收: {}", received);
    }

    producer.join().unwrap();
    println!();

    // ===== 场景5：模拟 fd 并行搜索架构 =====
    println!("===== 场景5：模拟 fd 并行搜索 =====\n");

    // 模拟的目录结构
    let directories = vec![
        PathBuf::from("/home/user/documents"),
        PathBuf::from("/home/user/downloads"),
        PathBuf::from("/home/user/projects"),
        PathBuf::from("/home/user/pictures"),
    ];

    // 搜索模式
    let pattern = "test";

    // 结果收集通道
    let (result_tx, result_rx) = mpsc::channel();

    // 为每个目录创建搜索线程
    let mut search_handles = vec![];

    for dir in directories {
        let tx = result_tx.clone();
        let pattern = pattern.to_string();

        let handle = thread::spawn(move || {
            println!("  搜索线程启动: {:?}", dir);

            // 模拟搜索过程
            thread::sleep(Duration::from_millis(50));

            // 模拟找到的文件
            let found_files = vec![
                dir.join(format!("{}_file1.txt", pattern)),
                dir.join(format!("{}_file2.rs", pattern)),
            ];

            for file in found_files {
                tx.send(file).unwrap();
            }

            println!("  搜索完成: {:?}", dir);
        });
        search_handles.push(handle);
    }

    // 关闭发送端（重要！否则接收端会一直等待）
    drop(result_tx);

    // 收集搜索结果
    println!("\n  搜索结果:");
    let mut count = 0;
    for file in result_rx {
        println!("    找到: {:?}", file);
        count += 1;
    }
    println!("  共找到 {} 个文件", count);

    // 等待所有搜索线程结束
    for handle in search_handles {
        handle.join().unwrap();
    }

    // ===== 场景6：处理线程 panic =====
    println!("\n===== 场景6：线程 panic 处理 =====\n");

    let handle = thread::spawn(|| {
        println!("  子线程: 即将 panic...");
        panic!("故意触发的 panic！");
    });

    match handle.join() {
        Ok(_) => println!("  线程正常结束"),
        Err(e) => {
            if let Some(msg) = e.downcast_ref::<&str>() {
                println!("  捕获到线程 panic: {}", msg);
            } else {
                println!("  线程 panic 了（无法获取消息）");
            }
        }
    }

    println!("  主线程继续运行！\n");

    // ===== 场景7：命名线程 =====
    println!("===== 场景7：命名线程 =====\n");

    let builder = thread::Builder::new()
        .name("worker-1".into())
        .stack_size(32 * 1024); // 32KB 栈大小

    let handle = builder.spawn(|| {
        let current = thread::current();
        println!("  当前线程名: {:?}", current.name());
        println!("  线程 ID: {:?}", current.id());
    }).unwrap();

    handle.join().unwrap();

    println!("\n===== 所有场景演示完毕 =====");
}
```

**运行输出示例：**
```
===== 场景1：基础线程创建 =====

  主线程: 继续执行其他工作...
  子线程: 开始执行
  子线程: 执行完毕
  子线程返回值: 42

===== 场景2：move 闭包 =====

  收到消息: Hello from main thread!
  收到数据: [1, 2, 3, 4, 5]
  求和结果: 15

===== 场景3：并行计算 =====

  线程 0 完成，范围 0..25000000
  线程 2 完成，范围 50000000..75000000
  线程 1 完成，范围 25000000..50000000
  线程 3 完成，范围 75000000..100000000
  总计算结果: 4950000000
  并行耗时: 156.234ms

===== 场景4：线程间通信 =====

  主线程开始接收...
  发送: 消息1
  接收: 消息1
  发送: 消息2
  接收: 消息2
  发送: 消息3
  接收: 消息3
  发送完毕

===== 场景5：模拟 fd 并行搜索 =====

  搜索线程启动: "/home/user/documents"
  搜索线程启动: "/home/user/downloads"
  搜索线程启动: "/home/user/projects"
  搜索线程启动: "/home/user/pictures"

  搜索结果:
    找到: "/home/user/documents/test_file1.txt"
    找到: "/home/user/documents/test_file2.rs"
    找到: "/home/user/downloads/test_file1.txt"
    ...
  共找到 8 个文件
  搜索完成: "/home/user/documents"
  ...

===== 场景6：线程 panic 处理 =====

  子线程: 即将 panic...
  捕获到线程 panic: 故意触发的 panic！
  主线程继续运行！

===== 场景7：命名线程 =====

  当前线程名: Some("worker-1")
  线程 ID: ThreadId(8)

===== 所有场景演示完毕 =====
```

---

## 8. 【面试必问】

### 问题1："Rust 的线程模型有什么特点？相比其他语言有什么优势？"

**普通回答（❌ 不出彩）：**
"Rust 使用 std::thread 创建线程，用 join 等待线程结束。Rust 的线程是操作系统线程。"

**出彩回答（✅ 推荐）：**

> **Rust 线程模型有三个核心特点：**
>
> 1. **编译期线程安全保证**：
>    - `Send` trait 标记可以安全传递给其他线程的类型
>    - `Sync` trait 标记可以安全地被多线程共享的类型
>    - 编译器在编译期就能发现数据竞争，而不是在运行时
>
> 2. **所有权系统的自然延伸**：
>    - 线程闭包需要 `move` 来获取数据所有权
>    - 跨线程共享需要显式使用 `Arc<T>`
>    - 可变共享需要 `Arc<Mutex<T>>` 组合
>
> 3. **1:1 线程模型**：
>    - 每个 Rust 线程对应一个 OS 线程
>    - 没有绿色线程/协程的运行时开销
>    - 与 C 库线程模型兼容
>
> **相比其他语言的优势**：
> - vs C/C++：编译期保证，不需要人工检查数据竞争
> - vs Java/Go：无 GC 暂停，线程性能可预测
> - vs Python：无 GIL 限制，真正的并行执行
>
> **在 fd 中的体现**：fd 使用多线程并行遍历文件系统，通过 Arc 共享搜索配置，通过 Channel 收集结果，编译器确保了整个过程的线程安全。

**为什么这个回答出彩？**
1. ✅ 分层次回答（特点、对比、实际应用）
2. ✅ 提到了 Send/Sync 这样的核心机制
3. ✅ 与其他语言对比，展示了深度理解
4. ✅ 联系实际项目（fd）说明应用场景

---

### 问题2："thread::spawn 的闭包为什么需要 move？什么时候可以不用？"

**普通回答（❌ 不出彩）：**
"因为线程可能比创建它的函数活得更久，所以需要 move 把数据移到线程里。"

**出彩回答（✅ 推荐）：**

> **需要 move 的根本原因是生命周期约束：**
>
> `thread::spawn` 的签名要求闭包是 `'static` 生命周期：
> ```rust
> pub fn spawn<F, T>(f: F) -> JoinHandle<T>
> where
>     F: FnOnce() -> T + Send + 'static
> ```
>
> 这意味着闭包必须能独立存活，不能借用任何可能提前被释放的数据。
>
> **三种处理方式：**
>
> 1. **使用 move**（最常见）：
> ```rust
> let data = vec![1, 2, 3];
> thread::spawn(move || {
>     println!("{:?}", data); // 所有权转移
> });
> ```
>
> 2. **使用 Arc 共享**（需要多线程访问同一数据）：
> ```rust
> let data = Arc::new(vec![1, 2, 3]);
> let data_clone = Arc::clone(&data);
> thread::spawn(move || {
>     println!("{:?}", data_clone); // move 的是 Arc 的克隆
> });
> println!("{:?}", data); // 原始 Arc 仍可用
> ```
>
> 3. **使用 scoped threads**（Rust 1.63+ 或 crossbeam）：
> ```rust
> let data = vec![1, 2, 3];
> thread::scope(|s| {
>     s.spawn(|| {
>         println!("{:?}", data); // 可以借用！
>     });
> }); // scope 结束前所有线程都会 join
> ```
>
> **什么时候"看起来"不需要 move：**
> - 只捕获了 `Copy` 类型（如 i32），编译器自动复制
> - 闭包内不使用任何外部变量
> - 使用 scoped threads（允许借用）
>
> **fd 的做法**：使用 Arc 共享配置，每个工作线程 move 一个 Arc 的克隆。

**为什么这个回答出彩？**
1. ✅ 从根本原因（`'static` 约束）出发
2. ✅ 提供了多种解决方案
3. ✅ 提到了 scoped threads 这个进阶知识点
4. ✅ 解释了 Copy 类型的特殊情况

---

## 9. 【化骨绵掌】

### 卡片1：什么是线程 🧵

**一句话：** 线程是程序中独立执行的最小单元，允许多个任务"同时"运行。

**举例：**
```rust
// 单线程：一次只能做一件事
做饭();  // 等做饭完
洗衣服(); // 才能洗衣服

// 多线程：可以同时进行
thread::spawn(|| 做饭());
thread::spawn(|| 洗衣服()); // 两件事同时进行
```

**应用：** fd 创建多个线程同时搜索不同目录，大大提升搜索速度。

---

### 卡片2：thread::spawn 基础 🚀

**一句话：** `thread::spawn(闭包)` 创建新线程，返回 `JoinHandle` 句柄。

**举例：**
```rust
use std::thread;

let handle = thread::spawn(|| {
    println!("我在新线程中运行！");
    42 // 返回值
});

let result = handle.join().unwrap(); // 等待并获取返回值
```

**应用：** fd 内部使用线程池（基于 spawn）来并行处理文件遍历任务。

---

### 卡片3：JoinHandle 详解 🎫

**一句话：** `JoinHandle` 是线程的"票根"，用于等待线程结束和获取结果。

**举例：**
```rust
let handle = thread::spawn(|| "完成");

// 三种操作：
handle.join()        // 阻塞等待，返回 Result
handle.is_finished() // 检查是否结束（非阻塞）
handle.thread()      // 获取 Thread 引用
```

**应用：** 如果不 join，主线程结束时子线程会被强制终止！

---

### 卡片4：move 闭包原理 📦

**一句话：** `move` 强制闭包获取捕获变量的所有权，是线程闭包的标配。

**举例：**
```rust
let data = String::from("hello");

// 错误：data 可能比线程活得短
// thread::spawn(|| println!("{}", data));

// 正确：move 转移所有权
thread::spawn(move || println!("{}", data));
// data 不能再使用
```

**应用：** 线程需要 `'static` 生命周期，move 是最直接的满足方式。

---

### 卡片5：线程返回值 📤

**一句话：** 线程闭包的返回值通过 `join().unwrap()` 获取。

**举例：**
```rust
let handle = thread::spawn(|| {
    let sum: i32 = (1..=100).sum();
    sum // 返回计算结果
});

let result = handle.join().unwrap();
println!("1+2+...+100 = {}", result); // 5050
```

**应用：** fd 的工作线程返回搜索到的文件列表，主线程汇总输出。

---

### 卡片6：线程 panic 处理 💥

**一句话：** 线程 panic 不会崩溃整个程序，`join()` 返回 `Err` 表示 panic。

**举例：**
```rust
let handle = thread::spawn(|| {
    panic!("出错了！");
});

match handle.join() {
    Ok(_) => println!("正常"),
    Err(e) => println!("线程崩溃: {:?}", e),
}
// 主线程继续运行
```

**应用：** fd 的单个文件处理失败不会终止整个搜索任务。

---

### 卡片7：线程数量控制 🎚️

**一句话：** 最佳线程数 ≈ CPU 核心数（CPU 密集型）或更多（I/O 密集型）。

**举例：**
```rust
// 获取 CPU 核心数
let cpus = std::thread::available_parallelism()
    .map(|n| n.get())
    .unwrap_or(1);

// 创建合适数量的线程
let pool_size = cpus; // 或 cpus * 2 对于 I/O 任务
```

**应用：** fd 默认使用 CPU 核心数，可通过 `--threads` 参数调整。

---

### 卡片8：线程 vs 异步 ⚖️

**一句话：** 线程是 OS 级并行，异步是单线程内的任务切换。

**对比：**
| 特性 | 线程 | 异步 |
|-----|------|------|
| 创建开销 | 较大（~8KB 栈） | 极小（几十字节） |
| 切换开销 | OS 上下文切换 | 用户态，极快 |
| 适用场景 | CPU 密集型 | I/O 密集型 |
| fd 选择 | ✓ 使用多线程 | - |

**应用：** fd 是 CPU 密集型（文件遍历），选择多线程而非 async。

---

### 卡片9：fd 中的多线程架构 🏗️

**一句话：** fd 使用 `ignore` crate 的 `WalkParallel` 实现并行文件遍历。

**架构：**
```
┌─────────────┐
│  主线程     │ ← 解析参数，启动搜索
└─────┬───────┘
      │ spawn
      ▼
┌─────────────────────────────────────┐
│           线程池                     │
│ ┌───────┐ ┌───────┐ ┌───────┐      │
│ │Worker1│ │Worker2│ │Worker3│ ...  │ ← 并行遍历不同目录
│ └───┬───┘ └───┬───┘ └───┬───┘      │
└─────┼─────────┼─────────┼──────────┘
      │         │         │
      └─────────┼─────────┘
                ▼
        ┌───────────────┐
        │ 结果输出/收集  │
        └───────────────┘
```

**应用：** 理解这个架构是读懂 fd 源码 `walk.rs` 的关键。

---

### 卡片10：最佳实践总结 ✅

**一句话：** 记住这些原则，避免 90% 的多线程问题。

**清单：**
```
1. ✅ 始终 join 线程，避免意外终止
2. ✅ 使用 move 转移所有权
3. ✅ 用 Arc 共享数据，Mutex 保护可变数据
4. ✅ 线程数 ≈ CPU 核心数
5. ✅ 处理 join 返回的 Result（panic 检测）
6. ❌ 不要创建过多线程
7. ❌ 不要在线程间共享裸指针
8. ❌ 不要忽视编译器的借用检查错误
```

**应用：** 这些原则在阅读和编写任何 Rust 多线程代码时都适用。

---

## 10. 【一句话总结】

**线程是操作系统的最小调度单元，Rust 通过所有权系统和 Send/Sync trait 在编译期保证线程安全，fd 利用多线程并行遍历文件系统实现高性能搜索，是理解 fd 源码架构的核心基础。**

---

## 附录

### 学习检查清单

- [ ] 能用 `thread::spawn` 创建线程
- [ ] 理解 `JoinHandle` 的作用和 `join()` 方法
- [ ] 掌握 `move` 闭包的使用场景
- [ ] 了解线程 panic 的处理方式
- [ ] 知道最佳线程数的选择原则
- [ ] 理解 fd 的多线程搜索架构

### 下一步学习

1. **Arc 与 Mutex**：如何在线程间安全地共享数据
2. **Channel**：线程间的消息传递机制
3. **fd 源码 walk.rs**：实际的并行遍历实现

### 快速参考

```rust
// 创建线程
let handle = thread::spawn(move || { /* ... */ });

// 等待线程
let result = handle.join().unwrap();

// 获取 CPU 核心数
let cpus = thread::available_parallelism().unwrap().get();

// 命名线程
let handle = thread::Builder::new()
    .name("worker".into())
    .spawn(|| {}).unwrap();

// Scoped threads (Rust 1.63+)
thread::scope(|s| {
    s.spawn(|| { /* 可以借用外部变量 */ });
});
```

### 参考资源

- [Rust Book - Fearless Concurrency](https://doc.rust-lang.org/book/ch16-00-concurrency.html)
- [std::thread 文档](https://doc.rust-lang.org/std/thread/)
- [fd 源码 - walk.rs](https://github.com/sharkdp/fd/blob/master/src/walk.rs)
- [ignore crate - WalkParallel](https://docs.rs/ignore/latest/ignore/struct.WalkParallel.html)
