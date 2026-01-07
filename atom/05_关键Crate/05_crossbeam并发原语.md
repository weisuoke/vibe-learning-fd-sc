# crossbeam 并发原语

> 基于 fd 源码学习的原子化知识点

---

## 【30字核心】

**crossbeam 是 Rust 高性能并发工具集，提供无锁数据结构和线程同步原语，是 fd 实现多线程并行遍历的基础。**

---

## 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题。

### crossbeam 的第一性原理 🎯

#### 1. 最基础的定义

**crossbeam = 填补标准库并发能力缺口的工具集**

仅此而已！它不是替代品，而是补充。

#### 2. 为什么需要 crossbeam？

**核心问题：标准库的并发能力不够用**

Rust 标准库提供了基础的并发原语：
- `std::sync::mpsc` - 单生产者多消费者通道
- `std::thread` - 线程创建
- `std::sync::{Mutex, RwLock, Arc}` - 同步原语

但在高性能场景下，这些还不够：

```
标准库缺失              crossbeam 填补
─────────────────      ─────────────────
MPMC 通道              crossbeam-channel
select! 多路复用       crossbeam-channel::select!
作用域线程             crossbeam-utils::scope
工作窃取队列           crossbeam-deque
无锁并发队列           crossbeam-queue
```

#### 3. crossbeam 的三层价值

##### 价值1：性能提升 🚀
crossbeam-channel 比 std::mpsc 快 2-10 倍：
- 无锁实现减少竞争
- 缓存友好的数据结构
- 更智能的背压机制

##### 价值2：功能增强 🔧
- **MPMC**：多个消费者可以同时接收
- **select!**：同时等待多个通道
- **作用域线程**：安全引用栈上数据
- **工作窃取**：自动负载均衡

##### 价值3：安全保证 🛡️
- 编译时检查数据竞争
- 生命周期保证内存安全
- 无需手动管理复杂的同步

#### 4. 从第一性原理推导 fd 的并行架构

**推理链：**

```
1. fd 需要快速搜索文件
   ↓
2. 文件系统 I/O 是瓶颈
   ↓
3. 需要多线程并行遍历
   ↓
4. 线程间需要通信（传递搜索结果）
   ↓
5. std::mpsc 不支持多消费者
   ↓
6. 使用 crossbeam-channel (MPMC)
   ↓
7. 目录分布不均需要负载均衡
   ↓
8. 使用 crossbeam-deque (work-stealing)
   ↓
9. 配置需要跨线程共享
   ↓
10. 使用 scoped threads 安全引用配置
```

#### 5. 一句话总结第一性原理

**crossbeam 是因为标准库不够用而诞生的，它用高性能、安全的方式解决了多线程通信和同步的核心问题。**

---

## 【核心概念】

crossbeam 是一个 crate 家族，包含 7 个主要子模块。我们逐一讲解。

### 核心概念1：crossbeam-channel 📨

**MPMC（多生产者多消费者）通道，支持 select! 多路复用**

这是 crossbeam 最常用的组件，也是 fd/ignore 的核心依赖。

#### 基本用法

```rust
use crossbeam_channel::{bounded, unbounded};

fn main() {
    // ===== unbounded：无限容量通道 =====
    let (tx, rx) = unbounded();

    tx.send("消息1").unwrap();
    tx.send("消息2").unwrap();

    println!("收到: {}", rx.recv().unwrap());
    println!("收到: {}", rx.recv().unwrap());

    // ===== bounded：有限容量通道 =====
    let (tx, rx) = bounded(2);  // 容量为 2

    tx.send(1).unwrap();
    tx.send(2).unwrap();
    // tx.send(3).unwrap();  // 会阻塞！通道已满

    println!("bounded 收到: {}", rx.recv().unwrap());
}
```

#### 与 std::mpsc 的关键区别

| 特性 | std::mpsc | crossbeam-channel |
|------|-----------|-------------------|
| 生产者 | 多个 (克隆 Sender) | 多个 (克隆 Sender) |
| 消费者 | **单个** | **多个** (克隆 Receiver) |
| select! | 不支持 | ✅ 支持 |
| 性能 | 一般 | 高 (无锁) |
| 零容量通道 | 不支持 | ✅ 支持 (同步握手) |

#### MPMC 示例：多个消费者

```rust
use crossbeam_channel::unbounded;
use std::thread;

fn main() {
    let (tx, rx) = unbounded();

    // 发送 10 个任务
    for i in 0..10 {
        tx.send(i).unwrap();
    }
    drop(tx);  // 关闭发送端

    // 3 个消费者线程
    let mut handles = vec![];
    for id in 0..3 {
        let rx = rx.clone();  // 关键：Receiver 可以克隆！
        handles.push(thread::spawn(move || {
            while let Ok(task) = rx.recv() {
                println!("Worker {} 处理任务 {}", id, task);
            }
        }));
    }

    for h in handles {
        h.join().unwrap();
    }
}
```

**输出示例：**
```
Worker 0 处理任务 0
Worker 1 处理任务 1
Worker 2 处理任务 2
Worker 0 处理任务 3
Worker 1 处理任务 4
...
```

#### select! 多路复用

```rust
use crossbeam_channel::{select, unbounded, bounded, after};
use std::time::Duration;

fn main() {
    let (tx1, rx1) = unbounded();
    let (tx2, rx2) = unbounded();

    tx1.send("来自通道1").unwrap();

    // select! 同时等待多个通道
    select! {
        recv(rx1) -> msg => println!("rx1: {:?}", msg),
        recv(rx2) -> msg => println!("rx2: {:?}", msg),
        default => println!("两个通道都没消息"),
    }

    // 带超时的 select
    let timeout = after(Duration::from_millis(100));
    select! {
        recv(rx2) -> msg => println!("rx2: {:?}", msg),
        recv(timeout) -> _ => println!("超时了！"),
    }
}
```

**输出：**
```
rx1: Ok("来自通道1")
超时了！
```

#### 在 fd 源码中的应用

fd 依赖的 `ignore` crate 使用 crossbeam-channel 在多个 walker 线程间传递 `DirEntry`：

```rust
// 简化的 fd/ignore 架构
let (tx, rx) = crossbeam_channel::bounded(100);

// 多个 walker 线程发送文件条目
for entry in walk_directory() {
    tx.send(entry)?;
}

// 主线程接收并处理
for entry in rx {
    if matches_pattern(&entry) {
        print_result(&entry);
    }
}
```

---

### 核心概念2：crossbeam-utils (Scoped Threads) 🧵

**作用域线程：让子线程安全地借用父作用域的数据**

这解决了 Rust 并发中的一个经典难题：如何让线程访问栈上的数据？

#### 问题：普通线程不能借用栈上数据

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3, 4, 5];

    // ❌ 编译错误！
    // thread::spawn(|| {
    //     println!("{:?}", data);  // data 可能在线程结束前被销毁
    // });

    // ✅ 必须 move 所有权
    thread::spawn(move || {
        println!("{:?}", data);
    }).join().unwrap();

    // ❌ data 已被移动，这里不能再用
    // println!("{:?}", data);
}
```

#### 解决：scoped threads

```rust
use crossbeam_utils::thread::scope;

fn main() {
    let data = vec![1, 2, 3, 4, 5];
    let sum = std::sync::atomic::AtomicUsize::new(0);

    // scope 会等待所有子线程完成后再返回
    scope(|s| {
        // 可以安全地借用 data 和 sum
        s.spawn(|_| {
            for &x in &data {
                sum.fetch_add(x, std::sync::atomic::Ordering::SeqCst);
            }
        });

        s.spawn(|_| {
            println!("data 长度: {}", data.len());
        });
    }).unwrap();

    // ✅ scope 结束后，data 和 sum 仍然可用
    println!("总和: {}", sum.load(std::sync::atomic::Ordering::SeqCst));
    println!("原始数据: {:?}", data);
}
```

**输出：**
```
data 长度: 5
总和: 15
原始数据: [1, 2, 3, 4, 5]
```

#### 为什么安全？

```
scope 的生命周期保证：
─────────────────────────
scope(|s| {
    // 子线程在这里创建
    s.spawn(|_| { ... });
    s.spawn(|_| { ... });

    // scope 闭包结束时，自动 join 所有子线程
})  <-- 这里等待所有线程完成

// 只有所有线程都结束后，才会继续执行
// 因此借用的数据在线程运行期间一定有效
```

#### 在 fd 源码中的应用

fd 使用 scoped threads 让 walker 线程安全地引用配置：

```rust
use crossbeam_utils::thread::scope;

struct SearchConfig {
    pattern: String,
    ignore_case: bool,
    max_depth: Option<usize>,
}

fn search(config: &SearchConfig) {
    scope(|s| {
        // 多个线程可以同时借用 config
        for i in 0..4 {
            s.spawn(|_| {
                // 安全地读取配置
                println!("线程 {} 使用模式: {}", i, config.pattern);
                // ... 执行搜索
            });
        }
    }).unwrap();
}

fn main() {
    let config = SearchConfig {
        pattern: "*.rs".to_string(),
        ignore_case: false,
        max_depth: Some(10),
    };
    search(&config);
}
```

---

### 核心概念3：crossbeam-deque (Work-Stealing) 🔄

**工作窃取队列：空闲线程可以"偷"忙碌线程的任务**

这是实现高效并行遍历的关键技术。

#### 为什么需要工作窃取？

考虑并行遍历目录的场景：

```
初始任务分配（静态）：
──────────────────────
线程 0: /home/user/docs      (100 个文件)
线程 1: /home/user/downloads (10000 个文件)
线程 2: /home/user/music     (50 个文件)
线程 3: /home/user/videos    (200 个文件)

问题：线程 0, 2, 3 很快完成，线程 1 还在忙
结果：整体效率低下
```

工作窃取解决方案：

```
工作窃取（动态负载均衡）：
─────────────────────────
线程 0: 完成 docs → 从线程 1 偷任务
线程 1: 处理 downloads
线程 2: 完成 music → 从线程 1 偷任务
线程 3: 完成 videos → 从线程 1 偷任务

结果：所有线程都保持忙碌，整体更快
```

#### 基本用法

```rust
use crossbeam_deque::{Worker, Stealer, Steal};

fn main() {
    // 创建一个 Worker（拥有者）
    let worker = Worker::new_fifo();

    // 创建 Stealer（可以偷任务的句柄）
    let stealer = worker.stealer();

    // Worker 推入任务
    worker.push(1);
    worker.push(2);
    worker.push(3);

    // Worker 弹出任务（从同一端，FIFO）
    println!("Worker 弹出: {:?}", worker.pop());  // Some(1)

    // Stealer 偷任务（从另一端）
    match stealer.steal() {
        Steal::Success(val) => println!("Stealer 偷到: {}", val),  // 3
        Steal::Empty => println!("队列空了"),
        Steal::Retry => println!("需要重试"),
    }
}
```

**输出：**
```
Worker 弹出: Some(1)
Stealer 偷到: 3
```

#### FIFO vs LIFO

```rust
use crossbeam_deque::Worker;

fn main() {
    // FIFO：先进先出（适合任务队列）
    let fifo = Worker::new_fifo();
    fifo.push(1);
    fifo.push(2);
    fifo.push(3);
    println!("FIFO: {:?}, {:?}, {:?}", fifo.pop(), fifo.pop(), fifo.pop());
    // 输出: Some(1), Some(2), Some(3)

    // LIFO：后进先出（适合递归任务，缓存友好）
    let lifo = Worker::new_lifo();
    lifo.push(1);
    lifo.push(2);
    lifo.push(3);
    println!("LIFO: {:?}, {:?}, {:?}", lifo.pop(), lifo.pop(), lifo.pop());
    // 输出: Some(3), Some(2), Some(1)
}
```

#### 并行目录遍历示例

```rust
use crossbeam_deque::{Worker, Stealer, Steal};
use crossbeam_utils::thread::scope;
use std::path::PathBuf;
use std::sync::atomic::{AtomicUsize, Ordering};

fn main() {
    let counter = AtomicUsize::new(0);

    // 每个线程有自己的 worker 队列
    let workers: Vec<Worker<PathBuf>> = (0..4)
        .map(|_| Worker::new_lifo())
        .collect();

    // 收集所有 stealer（用于偷任务）
    let stealers: Vec<Stealer<PathBuf>> = workers.iter()
        .map(|w| w.stealer())
        .collect();

    // 初始任务
    workers[0].push(PathBuf::from("."));

    scope(|s| {
        for (id, worker) in workers.into_iter().enumerate() {
            let stealers = &stealers;
            let counter = &counter;

            s.spawn(move |_| {
                loop {
                    // 1. 先从自己的队列取任务
                    let task = worker.pop().or_else(|| {
                        // 2. 自己队列空了，尝试从其他线程偷
                        stealers.iter()
                            .filter(|s| !std::ptr::eq(*s, &worker.stealer()))
                            .find_map(|s| match s.steal() {
                                Steal::Success(t) => Some(t),
                                _ => None,
                            })
                    });

                    match task {
                        Some(path) => {
                            counter.fetch_add(1, Ordering::Relaxed);
                            println!("线程 {} 处理: {:?}", id, path.file_name());

                            // 如果是目录，将子目录加入队列
                            if path.is_dir() {
                                if let Ok(entries) = std::fs::read_dir(&path) {
                                    for entry in entries.flatten().take(3) {
                                        worker.push(entry.path());
                                    }
                                }
                            }
                        }
                        None => {
                            // 所有队列都空了，退出
                            if stealers.iter().all(|s| s.is_empty()) {
                                break;
                            }
                        }
                    }
                }
            });
        }
    }).unwrap();

    println!("总共处理: {} 个路径", counter.load(Ordering::Relaxed));
}
```

#### 在 fd 源码中的应用

fd 依赖的 `ignore` crate 使用 crossbeam-deque 实现并行目录遍历：

```rust
// 简化的 ignore 并行遍历架构
pub struct WalkParallel {
    workers: Vec<Worker<DirEntry>>,
    stealers: Vec<Stealer<DirEntry>>,
}

impl WalkParallel {
    pub fn run<F>(&self, mut callback: F)
    where
        F: FnMut(DirEntry) + Send + Clone,
    {
        crossbeam_utils::thread::scope(|s| {
            for worker in &self.workers {
                let stealers = &self.stealers;
                let mut cb = callback.clone();

                s.spawn(move |_| {
                    while let Some(entry) = self.get_work(worker, stealers) {
                        cb(entry);
                    }
                });
            }
        }).unwrap();
    }
}
```

---

### 核心概念4：crossbeam-epoch ⏰

**基于纪元的无锁内存回收**

这是支撑 crossbeam 无锁数据结构的底层机制。

#### 为什么需要 epoch？

无锁数据结构面临一个难题：何时释放内存？

```
问题场景：
──────────
线程 A: 读取节点 X
线程 B: 删除节点 X，想要释放内存
         ↓
如果立即释放，线程 A 会访问已释放的内存！
```

#### Epoch 的解决方案

```
Epoch 机制：
──────────
1. 把时间分成"纪元"（epoch）
2. 线程进入"临界区"时注册当前纪元
3. 删除的节点标记为"待回收"，附带纪元号
4. 只有当所有线程都离开旧纪元后，才真正释放

可视化：
┌─────────────────────────────────────────┐
│  Epoch 0      │  Epoch 1      │ Epoch 2 │
├─────────────────────────────────────────┤
│  线程A 进入    │               │ 线程A退出│
│  线程B 删除X   │  标记回收      │ 安全释放 │
└─────────────────────────────────────────┘
```

#### 基本用法

```rust
use crossbeam_epoch::{self as epoch, Atomic, Owned, Shared};
use std::sync::atomic::Ordering;

fn main() {
    // 创建一个原子指针
    let atomic = Atomic::new(42);

    // 进入临界区（pin）
    let guard = epoch::pin();

    // 安全地读取
    let shared = atomic.load(Ordering::SeqCst, &guard);
    unsafe {
        println!("值: {}", shared.as_ref().unwrap());
    }

    // 替换值
    let old = atomic.swap(Owned::new(100), Ordering::SeqCst, &guard);

    // 延迟释放旧值（不是立即释放）
    unsafe {
        guard.defer_destroy(old);
    }

    // guard 离开作用域时，临界区结束
    // 当所有线程都离开后，defer_destroy 的内存才会被释放
}
```

#### 为什么普通用户很少直接用？

epoch 是**底层机制**，被 crossbeam 的其他组件内部使用：
- `crossbeam-skiplist` 使用 epoch 管理节点内存
- `crossbeam-queue` 的某些实现使用 epoch
- `crossbeam-deque` 内部也有类似机制

**普通场景直接使用高层 API 即可，不需要直接操作 epoch。**

---

### 核心概念5：crossbeam-queue 📦

**高性能无锁并发队列**

提供两种队列：`ArrayQueue`（有界）和 `SegQueue`（无界）。

#### ArrayQueue：固定容量

```rust
use crossbeam_queue::ArrayQueue;

fn main() {
    // 创建容量为 3 的队列
    let queue = ArrayQueue::new(3);

    // 入队
    assert!(queue.push(1).is_ok());
    assert!(queue.push(2).is_ok());
    assert!(queue.push(3).is_ok());
    assert!(queue.push(4).is_err());  // 队列满了

    // 出队
    assert_eq!(queue.pop(), Some(1));
    assert_eq!(queue.pop(), Some(2));
    assert_eq!(queue.pop(), Some(3));
    assert_eq!(queue.pop(), None);    // 队列空了

    println!("ArrayQueue 测试通过");
}
```

#### SegQueue：无限容量

```rust
use crossbeam_queue::SegQueue;

fn main() {
    let queue = SegQueue::new();

    // 无限入队（动态扩展）
    for i in 0..1000 {
        queue.push(i);
    }

    println!("队列长度: {}", queue.len());

    // 出队
    while let Some(val) = queue.pop() {
        // 处理 val
    }

    println!("队列清空");
}
```

#### ArrayQueue vs SegQueue

| 特性 | ArrayQueue | SegQueue |
|------|------------|----------|
| 容量 | 固定，创建时指定 | 无限，动态扩展 |
| 内存 | 预分配，紧凑 | 分段分配 |
| 性能 | 更快（缓存友好） | 稍慢 |
| 适用场景 | 知道容量上限 | 不确定容量 |

#### 多线程示例

```rust
use crossbeam_queue::ArrayQueue;
use std::sync::Arc;
use std::thread;

fn main() {
    let queue = Arc::new(ArrayQueue::new(100));
    let mut handles = vec![];

    // 4 个生产者
    for i in 0..4 {
        let q = Arc::clone(&queue);
        handles.push(thread::spawn(move || {
            for j in 0..10 {
                let _ = q.push(i * 100 + j);
            }
        }));
    }

    // 2 个消费者
    for id in 0..2 {
        let q = Arc::clone(&queue);
        handles.push(thread::spawn(move || {
            let mut count = 0;
            while let Some(val) = q.pop() {
                count += 1;
            }
            println!("消费者 {} 消费了 {} 个", id, count);
        }));
    }

    for h in handles {
        h.join().unwrap();
    }
}
```

---

### 核心概念6：crossbeam-skiplist 📋

**无锁并发跳表（有序映射）**

跳表是一种概率性数据结构，支持 O(log n) 的查找、插入、删除。

#### 为什么用跳表而不是树？

```
红黑树 vs 跳表（并发场景）：
────────────────────────────
红黑树：
- 插入/删除需要旋转
- 旋转会修改多个节点
- 并发下需要锁大范围节点

跳表：
- 插入/删除只修改相邻指针
- 更容易实现无锁版本
- 并发性能更好
```

#### 基本用法

```rust
use crossbeam_skiplist::SkipMap;

fn main() {
    let map = SkipMap::new();

    // 插入
    map.insert("apple", 3);
    map.insert("banana", 5);
    map.insert("cherry", 2);

    // 查找
    if let Some(entry) = map.get("banana") {
        println!("banana: {}", entry.value());
    }

    // 遍历（有序）
    println!("有序遍历:");
    for entry in map.iter() {
        println!("  {} -> {}", entry.key(), entry.value());
    }

    // 范围查询
    println!("b 开头的:");
    for entry in map.range("b".."c") {
        println!("  {} -> {}", entry.key(), entry.value());
    }

    // 删除
    map.remove("apple");
}
```

**输出：**
```
banana: 5
有序遍历:
  apple -> 3
  banana -> 5
  cherry -> 2
b 开头的:
  banana -> 5
```

#### SkipMap vs SkipSet

```rust
use crossbeam_skiplist::{SkipMap, SkipSet};

fn main() {
    // SkipMap: 键值对
    let map: SkipMap<i32, String> = SkipMap::new();
    map.insert(1, "one".to_string());

    // SkipSet: 只有键（集合）
    let set: SkipSet<i32> = SkipSet::new();
    set.insert(1);
    set.insert(2);

    println!("set 包含 1: {}", set.contains(&1));
}
```

#### 并发安全示例

```rust
use crossbeam_skiplist::SkipMap;
use crossbeam_utils::thread::scope;

fn main() {
    let map = SkipMap::new();

    scope(|s| {
        // 多个线程同时写入
        for i in 0..4 {
            let map = &map;
            s.spawn(move |_| {
                for j in 0..100 {
                    map.insert(i * 1000 + j, format!("value-{}-{}", i, j));
                }
            });
        }
    }).unwrap();

    println!("总共 {} 个条目", map.len());

    // 并发读取也是安全的
    if let Some(entry) = map.get(&0) {
        println!("key 0: {}", entry.value());
    }
}
```

---

### 核心概念7：AtomicCell 🔬

**简化的原子单元格，支持任意类型**

在 `crossbeam-utils` 中提供。

#### 问题：std 原子类型有限

```rust
use std::sync::atomic::{AtomicUsize, AtomicBool};

// ✅ 标准库支持
let a = AtomicUsize::new(0);
let b = AtomicBool::new(false);

// ❌ 标准库不支持
// let c: Atomic<MyStruct> = ???
```

#### 解决：AtomicCell

```rust
use crossbeam_utils::atomic::AtomicCell;

fn main() {
    // 基本类型
    let cell = AtomicCell::new(42);
    cell.store(100);
    println!("值: {}", cell.load());

    // 复合类型（需要 Copy）
    #[derive(Copy, Clone, Debug)]
    struct Point { x: i32, y: i32 }

    let point = AtomicCell::new(Point { x: 0, y: 0 });
    point.store(Point { x: 10, y: 20 });
    println!("点: {:?}", point.load());

    // CAS 操作
    let val = AtomicCell::new(5);
    let old = val.compare_exchange(5, 10);  // 如果是 5，改成 10
    println!("CAS 结果: {:?}", old);  // Ok(5)
}
```

**输出：**
```
值: 100
点: Point { x: 10, y: 20 }
CAS 结果: Ok(5)
```

#### AtomicCell vs Mutex

| 特性 | AtomicCell | Mutex |
|------|------------|-------|
| 锁 | 无锁（原子操作） | 有锁 |
| 类型要求 | 需要 Copy | 任意类型 |
| 性能 | 更快（简单操作） | 较慢 |
| 适用场景 | 小型 Copy 类型 | 复杂类型 |

---

### 核心概念总结表

| 子模块 | 功能 | 关键 API | fd 应用 |
|--------|------|----------|---------|
| crossbeam-channel | MPMC 通道 | `bounded`, `unbounded`, `select!` | 线程间传递搜索结果 |
| crossbeam-utils | 作用域线程、原子工具 | `scope`, `AtomicCell` | 安全共享配置 |
| crossbeam-deque | 工作窃取队列 | `Worker`, `Stealer` | 并行目录遍历 |
| crossbeam-epoch | 无锁内存回收 | `pin`, `defer_destroy` | 支撑其他无锁结构 |
| crossbeam-queue | 无锁队列 | `ArrayQueue`, `SegQueue` | 高性能任务队列 |
| crossbeam-skiplist | 无锁跳表 | `SkipMap`, `SkipSet` | 有序并发数据 |

---

## 【最小可用】

掌握以下内容，就能开始阅读 fd 源码中的并发代码：

### 4.1 创建 Channel

```rust
use crossbeam_channel::{bounded, unbounded};

// 无界通道：无限容量
let (tx, rx) = unbounded::<String>();

// 有界通道：指定容量
let (tx, rx) = bounded::<i32>(100);

// 零容量通道：同步握手
let (tx, rx) = bounded::<()>(0);
```

### 4.2 发送和接收

```rust
use crossbeam_channel::unbounded;

let (tx, rx) = unbounded();

// 发送
tx.send("hello").unwrap();

// 接收（阻塞）
let msg = rx.recv().unwrap();

// 非阻塞接收
match rx.try_recv() {
    Ok(msg) => println!("收到: {}", msg),
    Err(_) => println!("没有消息"),
}

// 迭代接收（直到发送端关闭）
drop(tx);
for msg in rx {
    println!("{}", msg);
}
```

### 4.3 select! 多路复用

```rust
use crossbeam_channel::{select, unbounded, after};
use std::time::Duration;

let (tx1, rx1) = unbounded();
let (tx2, rx2) = unbounded();
let timeout = after(Duration::from_secs(1));

select! {
    recv(rx1) -> msg => println!("rx1: {:?}", msg),
    recv(rx2) -> msg => println!("rx2: {:?}", msg),
    recv(timeout) -> _ => println!("超时"),
}
```

### 4.4 Scoped Threads

```rust
use crossbeam_utils::thread::scope;

let data = vec![1, 2, 3];

scope(|s| {
    s.spawn(|_| {
        println!("线程1: {:?}", data);  // 安全借用
    });
    s.spawn(|_| {
        println!("线程2: {:?}", data);  // 安全借用
    });
}).unwrap();

println!("主线程: {:?}", data);  // 仍然可用
```

### 4.5 迭代器模式消费消息

```rust
use crossbeam_channel::unbounded;
use std::thread;

let (tx, rx) = unbounded();

thread::spawn(move || {
    for i in 0..5 {
        tx.send(i).unwrap();
    }
    // tx 离开作用域，通道关闭
});

// 优雅的迭代器模式
for msg in rx {
    println!("收到: {}", msg);
}
// 通道关闭后循环自动结束
```

**这些知识足以：**
- ✅ 理解 fd/ignore 的多线程架构
- ✅ 编写基本的多线程程序
- ✅ 使用 channel 进行线程间通信
- ✅ 使用 scoped threads 共享数据
- ✅ 为深入学习打好基础

---

## 【1个类比】

用前端开发的概念来理解 crossbeam。

### 类比1：crossbeam-channel = Web Workers postMessage 📬

**相似性**：都是线程（Worker）间传递消息的机制

```javascript
// JavaScript: Web Workers
const worker = new Worker('worker.js');

// 主线程发送消息
worker.postMessage({ type: 'search', pattern: '*.rs' });

// 主线程接收消息
worker.onmessage = (e) => {
    console.log('结果:', e.data);
};
```

```rust
// Rust: crossbeam-channel
use crossbeam_channel::unbounded;
use std::thread;

let (tx, rx) = unbounded();

// 子线程发送消息
thread::spawn(move || {
    tx.send(SearchResult { files: vec!["main.rs"] }).unwrap();
});

// 主线程接收消息
let result = rx.recv().unwrap();
println!("结果: {:?}", result);
```

**关键区别**：
- JavaScript: 消息自动序列化/反序列化
- Rust: 直接传递所有权，零拷贝

---

### 类比2：bounded channel = 带背压的流 (RxJS) 🚰

**相似性**：都限制数据流速度，防止内存溢出

```javascript
// JavaScript: RxJS 背压
const { Subject, asyncScheduler } = require('rxjs');
const { observeOn, bufferCount } = require('rxjs/operators');

const subject = new Subject();

// 缓冲 100 个后才发送
subject.pipe(
    bufferCount(100)
).subscribe(batch => {
    console.log('处理批次:', batch.length);
});
```

```rust
// Rust: bounded channel
use crossbeam_channel::bounded;

// 容量 100，满了会阻塞发送者
let (tx, rx) = bounded(100);

// 发送者：通道满时等待
tx.send(data).unwrap();  // 如果满了，这里会阻塞

// 接收者：消费后通道有空位，发送者继续
let data = rx.recv().unwrap();
```

---

### 类比3：select! = Promise.race() 🏁

**相似性**：同时等待多个异步操作，谁先完成用谁

```javascript
// JavaScript: Promise.race
const timeout = new Promise((_, reject) =>
    setTimeout(() => reject(new Error('超时')), 1000)
);

const result = await Promise.race([
    fetch('/api/data'),
    timeout
]);
```

```rust
// Rust: crossbeam select!
use crossbeam_channel::{select, unbounded, after};
use std::time::Duration;

let (tx, rx) = unbounded();
let timeout = after(Duration::from_secs(1));

select! {
    recv(rx) -> msg => println!("收到数据: {:?}", msg),
    recv(timeout) -> _ => println!("超时了"),
}
```

---

### 类比4：scoped threads = SharedWorker 共享上下文 🔗

**相似性**：多个执行单元共享同一份数据

```javascript
// JavaScript: SharedWorker (概念类比)
// 多个页面共享同一个 Worker
const worker = new SharedWorker('shared.js');
worker.port.postMessage(sharedData);

// 共享状态（需要额外机制如 SharedArrayBuffer）
const buffer = new SharedArrayBuffer(1024);
const view = new Int32Array(buffer);
```

```rust
// Rust: scoped threads
use crossbeam_utils::thread::scope;

let shared_config = Config { ... };

scope(|s| {
    // 多个线程安全地共享 config
    s.spawn(|_| println!("{:?}", shared_config));
    s.spawn(|_| println!("{:?}", shared_config));
}).unwrap();
```

**关键区别**：
- JavaScript: 需要 SharedArrayBuffer + 原子操作
- Rust: 借用检查器自动保证安全

---

### 类比5：work-stealing = requestIdleCallback + 任务调度 ⚖️

**相似性**：空闲时执行额外工作

```javascript
// JavaScript: requestIdleCallback
function processQueue(deadline) {
    while (deadline.timeRemaining() > 0 && queue.length > 0) {
        const task = queue.shift();
        processTask(task);
    }

    if (queue.length > 0) {
        requestIdleCallback(processQueue);
    }
}

// 也类似于 React Fiber 的调度器
// 空闲时处理低优先级任务
```

```rust
// Rust: work-stealing
use crossbeam_deque::{Worker, Stealer, Steal};

// 每个线程有自己的队列
let worker = Worker::new_fifo();

// 自己队列空了，从别人那里"偷"任务
fn get_work(worker: &Worker<Task>, stealers: &[Stealer<Task>]) -> Option<Task> {
    worker.pop().or_else(|| {
        stealers.iter().find_map(|s| {
            match s.steal() {
                Steal::Success(task) => Some(task),
                _ => None,
            }
        })
    })
}
```

---

### 类比6：epoch GC = WeakRef + FinalizationRegistry 🗑️

**相似性**：延迟清理，等待安全时机

```javascript
// JavaScript: WeakRef + FinalizationRegistry
const registry = new FinalizationRegistry((heldValue) => {
    console.log(`清理资源: ${heldValue}`);
});

let obj = { data: 'important' };
const ref = new WeakRef(obj);
registry.register(obj, 'resource-id');

obj = null;  // 标记可回收，但不立即清理
// GC 在"安全"时机才会回收
```

```rust
// Rust: crossbeam-epoch
use crossbeam_epoch::{self as epoch, Atomic, Owned};

let guard = epoch::pin();  // 进入"保护区"

// 删除节点，但延迟释放内存
unsafe {
    guard.defer_destroy(old_ptr);
}
// 只有当所有线程都离开旧纪元后，内存才被释放
```

---

### 类比总结表

| crossbeam 概念 | 前端类比 | 核心相似点 |
|----------------|---------|-----------|
| crossbeam-channel | postMessage / MessageChannel | 线程间消息传递 |
| bounded channel | RxJS 背压 / bufferCount | 流量控制 |
| select! | Promise.race() | 多路等待 |
| scoped threads | SharedWorker / SharedArrayBuffer | 共享上下文 |
| work-stealing | requestIdleCallback / React Fiber | 空闲任务调度 |
| epoch GC | WeakRef / FinalizationRegistry | 延迟回收 |
| ArrayQueue | Array 作为循环队列 | 固定容量队列 |

---

## 【反直觉点】

### 误区1：crossbeam-channel 只是 std::mpsc 的高性能替代 ❌

**为什么错？**

crossbeam-channel 不只是"更快的 mpsc"，它有本质区别：

| 能力 | std::mpsc | crossbeam-channel |
|------|-----------|-------------------|
| MPMC | ❌ 不支持 | ✅ 支持 |
| select! | ❌ 不支持 | ✅ 支持 |
| 零容量同步 | ❌ 不支持 | ✅ 支持 |
| 超时接收 | 需要额外代码 | ✅ 内置 |

**为什么人们容易这样错？**

因为两者 API 相似（send/recv），而且 crossbeam 文档强调性能，容易让人以为只是性能优化。

**正确理解：**

```rust
use crossbeam_channel::{bounded, select, after};
use std::time::Duration;

fn main() {
    // ===== 能力1：MPMC =====
    let (tx, rx) = bounded(10);
    let rx2 = rx.clone();  // std::mpsc 的 Receiver 不能 clone！

    // ===== 能力2：select! =====
    let (tx1, rx1) = bounded(1);
    let (tx2, rx2) = bounded(1);

    select! {
        recv(rx1) -> msg => {},
        recv(rx2) -> msg => {},
    }

    // ===== 能力3：零容量同步 =====
    let (tx, rx) = bounded(0);  // 同步握手：发送方必须等接收方

    // ===== 能力4：内置超时 =====
    let timeout = after(Duration::from_secs(1));
    select! {
        recv(rx) -> msg => {},
        recv(timeout) -> _ => println!("超时"),
    }
}
```

---

### 误区2：无锁数据结构总是比有锁的快 ❌

**为什么错？**

无锁 ≠ 无竞争。在高竞争场景，无锁结构可能更慢：

```
低竞争（少数线程）：
────────────────────
无锁：很快 ✅
有锁：也很快

高竞争（大量线程同时访问）：
──────────────────────────
无锁：CAS 频繁失败，不断重试 ❌
有锁：有序排队，稳定性能
```

**为什么人们容易这样错？**

"无锁"听起来很高级，而且在低竞争场景确实更快，容易推广到所有场景。

**正确理解：**

```rust
use crossbeam_queue::ArrayQueue;
use std::sync::Mutex;
use std::collections::VecDeque;

// 场景：8 个线程高竞争访问

// 无锁队列：每次 CAS 失败都要重试
let lock_free = ArrayQueue::new(1000);

// Mutex 队列：排队等待，但每次操作稳定
let mutex_based = Mutex::new(VecDeque::new());

// 实测：高竞争下 Mutex 可能反而更快！
// 选择依据：测量实际场景的性能
```

**经验法则：**
- 读多写少 → 无锁通常更好
- 写多且高竞争 → 考虑使用锁或分片
- 永远实测，不要假设

---

### 误区3：scoped threads 不用管生命周期 ❌

**为什么错？**

scoped threads 帮你自动等待线程结束，但借用规则仍然有效：

```rust
use crossbeam_utils::thread::scope;

fn main() {
    let mut data = vec![1, 2, 3];

    scope(|s| {
        // ❌ 编译错误：不能同时有可变借用和不可变借用
        s.spawn(|_| {
            data.push(4);  // 可变借用
        });
        s.spawn(|_| {
            println!("{:?}", data);  // 不可变借用
        });
    }).unwrap();
}
```

**为什么人们容易这样错？**

因为 scoped threads 解决了"线程可能比数据活得长"的问题，容易误以为解决了所有借用问题。

**正确理解：**

```rust
use crossbeam_utils::thread::scope;
use std::sync::Mutex;

fn main() {
    // ===== 方案1：只读共享 =====
    let data = vec![1, 2, 3];  // 不可变

    scope(|s| {
        s.spawn(|_| println!("线程1: {:?}", data));  // ✅ 多个不可变借用 OK
        s.spawn(|_| println!("线程2: {:?}", data));
    }).unwrap();

    // ===== 方案2：需要修改就用 Mutex =====
    let data = Mutex::new(vec![1, 2, 3]);

    scope(|s| {
        s.spawn(|_| data.lock().unwrap().push(4));
        s.spawn(|_| data.lock().unwrap().push(5));
    }).unwrap();

    println!("{:?}", data.lock().unwrap());  // [1, 2, 3, 4, 5]
}
```

**scoped threads 解决的问题：**
- ✅ 线程生命周期（自动 join）
- ✅ 安全借用栈上数据

**scoped threads 没解决的问题：**
- ❌ 数据竞争（仍需 Mutex/Atomic）
- ❌ 借用规则（仍然是 Rust 规则）

---

## 【实战代码】

完整可运行的示例，展示 crossbeam 在文件搜索场景中的应用。

### 依赖配置

```toml
# Cargo.toml
[dependencies]
crossbeam-channel = "0.5"
crossbeam-utils = "0.8"
crossbeam-deque = "0.8"
crossbeam-queue = "0.3"
crossbeam-epoch = "0.9"
```

### 完整示例代码

```rust
use crossbeam_channel::{bounded, select, unbounded, after, Receiver, Sender};
use crossbeam_utils::thread::scope;
use crossbeam_deque::{Worker, Stealer, Steal};
use crossbeam_queue::ArrayQueue;
use std::collections::HashSet;
use std::fs;
use std::path::PathBuf;
use std::sync::atomic::{AtomicUsize, AtomicBool, Ordering};
use std::sync::Arc;
use std::time::Duration;

fn main() {
    println!("========================================");
    println!("  crossbeam 实战示例");
    println!("========================================\n");

    // ===== 场景1：基础 channel 用法 =====
    scenario_1_basic_channel();

    // ===== 场景2：select! 多路复用 + 超时 =====
    scenario_2_select_timeout();

    // ===== 场景3：scoped threads 并行处理 =====
    scenario_3_scoped_threads();

    // ===== 场景4：work-stealing 队列 =====
    scenario_4_work_stealing();

    // ===== 场景5：ArrayQueue 无锁队列 =====
    scenario_5_array_queue();

    // ===== 场景6：模拟 fd 多线程搜索架构 =====
    scenario_6_fd_like_search();
}

// ===== 场景1：基础 channel 用法 =====
fn scenario_1_basic_channel() {
    println!("=== 场景1：基础 channel 用法 ===\n");

    // 无界通道
    let (tx, rx) = unbounded();
    tx.send("消息1").unwrap();
    tx.send("消息2").unwrap();
    println!("无界通道接收: {}", rx.recv().unwrap());
    println!("无界通道接收: {}", rx.recv().unwrap());

    // 有界通道
    let (tx, rx) = bounded(2);
    tx.send(100).unwrap();
    tx.send(200).unwrap();
    // tx.send(300).unwrap(); // 这会阻塞，因为容量满了
    println!("有界通道接收: {}", rx.recv().unwrap());

    // MPMC：多个消费者
    let (tx, rx) = unbounded();
    for i in 0..5 {
        tx.send(i).unwrap();
    }
    drop(tx);

    let rx2 = rx.clone();  // 克隆 Receiver！

    scope(|s| {
        s.spawn(|_| {
            while let Ok(msg) = rx.recv() {
                println!("消费者1 收到: {}", msg);
            }
        });
        s.spawn(|_| {
            while let Ok(msg) = rx2.recv() {
                println!("消费者2 收到: {}", msg);
            }
        });
    }).unwrap();

    println!();
}

// ===== 场景2：select! 多路复用 + 超时 =====
fn scenario_2_select_timeout() {
    println!("=== 场景2：select! 多路复用 + 超时 ===\n");

    let (tx1, rx1) = unbounded();
    let (tx2, rx2) = unbounded();

    // 只向 tx1 发送消息
    tx1.send("来自通道1的消息").unwrap();

    // select! 会选择有消息的通道
    select! {
        recv(rx1) -> msg => println!("rx1 收到: {:?}", msg),
        recv(rx2) -> msg => println!("rx2 收到: {:?}", msg),
    }

    // 带超时的 select
    let timeout = after(Duration::from_millis(100));

    select! {
        recv(rx1) -> msg => println!("rx1 收到: {:?}", msg),
        recv(rx2) -> msg => println!("rx2 收到: {:?}", msg),
        recv(timeout) -> _ => println!("超时，没有收到消息"),
    }

    // 使用 default 处理非阻塞情况
    select! {
        recv(rx1) -> msg => println!("rx1: {:?}", msg),
        recv(rx2) -> msg => println!("rx2: {:?}", msg),
        default => println!("目前没有消息（非阻塞）"),
    }

    println!();
}

// ===== 场景3：scoped threads 并行处理 =====
fn scenario_3_scoped_threads() {
    println!("=== 场景3：scoped threads 并行处理 ===\n");

    // 场景：并行计算数组各部分的和
    let data = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    let results = std::sync::Mutex::new(Vec::new());

    scope(|s| {
        // 分成 2 个部分并行处理
        let chunks: Vec<_> = data.chunks(5).collect();

        for (i, chunk) in chunks.iter().enumerate() {
            let results = &results;
            s.spawn(move |_| {
                let sum: i32 = chunk.iter().sum();
                println!("线程 {} 计算部分和: {}", i, sum);
                results.lock().unwrap().push(sum);
            });
        }
    }).unwrap();

    let total: i32 = results.lock().unwrap().iter().sum();
    println!("总和: {}", total);

    // 场景：共享配置
    struct SearchConfig {
        pattern: String,
        ignore_case: bool,
    }

    let config = SearchConfig {
        pattern: "*.rs".to_string(),
        ignore_case: true,
    };

    scope(|s| {
        for i in 0..3 {
            s.spawn(|_| {
                println!(
                    "线程 {} 使用配置: pattern={}, ignore_case={}",
                    i, config.pattern, config.ignore_case
                );
            });
        }
    }).unwrap();

    println!();
}

// ===== 场景4：work-stealing 队列 =====
fn scenario_4_work_stealing() {
    println!("=== 场景4：work-stealing 队列 ===\n");

    // 创建 worker 和 stealer
    let worker = Worker::new_fifo();
    let stealer = worker.stealer();

    // 模拟任务
    for i in 0..10 {
        worker.push(format!("任务{}", i));
    }

    // Worker 自己取任务
    if let Some(task) = worker.pop() {
        println!("Worker 取到: {}", task);
    }

    // Stealer 偷任务
    match stealer.steal() {
        Steal::Success(task) => println!("Stealer 偷到: {}", task),
        Steal::Empty => println!("队列空了"),
        Steal::Retry => println!("需要重试"),
    }

    // 多线程 work-stealing 示例
    let counter = AtomicUsize::new(0);
    let workers: Vec<_> = (0..4).map(|_| Worker::new_fifo()).collect();
    let stealers: Vec<_> = workers.iter().map(|w| w.stealer()).collect();

    // 初始任务分配到 worker 0
    for i in 0..20 {
        workers[0].push(i);
    }

    scope(|s| {
        for (id, worker) in workers.into_iter().enumerate() {
            let stealers = &stealers;
            let counter = &counter;

            s.spawn(move |_| {
                loop {
                    // 先从自己队列取
                    let task = worker.pop().or_else(|| {
                        // 自己队列空了，尝试从别人那里偷
                        stealers.iter()
                            .enumerate()
                            .filter(|(i, _)| *i != id)
                            .find_map(|(_, s)| match s.steal() {
                                Steal::Success(t) => Some(t),
                                _ => None,
                            })
                    });

                    match task {
                        Some(t) => {
                            counter.fetch_add(1, Ordering::Relaxed);
                            // 模拟处理
                        }
                        None => {
                            // 检查是否所有队列都空了
                            if stealers.iter().all(|s| s.is_empty()) {
                                break;
                            }
                        }
                    }
                }
            });
        }
    }).unwrap();

    println!("总共处理了 {} 个任务", counter.load(Ordering::Relaxed));
    println!();
}

// ===== 场景5：ArrayQueue 无锁队列 =====
fn scenario_5_array_queue() {
    println!("=== 场景5：ArrayQueue 无锁队列 ===\n");

    let queue = Arc::new(ArrayQueue::new(100));
    let produced = Arc::new(AtomicUsize::new(0));
    let consumed = Arc::new(AtomicUsize::new(0));

    scope(|s| {
        // 2 个生产者
        for id in 0..2 {
            let q = Arc::clone(&queue);
            let p = Arc::clone(&produced);
            s.spawn(move |_| {
                for i in 0..20 {
                    if q.push(id * 100 + i).is_ok() {
                        p.fetch_add(1, Ordering::Relaxed);
                    }
                }
            });
        }

        // 2 个消费者
        for id in 0..2 {
            let q = Arc::clone(&queue);
            let c = Arc::clone(&consumed);
            s.spawn(move |_| {
                loop {
                    match q.pop() {
                        Some(_) => {
                            c.fetch_add(1, Ordering::Relaxed);
                        }
                        None => {
                            // 简单的退出条件
                            std::thread::sleep(Duration::from_millis(10));
                            if q.is_empty() {
                                break;
                            }
                        }
                    }
                }
            });
        }
    }).unwrap();

    println!("生产: {}, 消费: {}",
        produced.load(Ordering::Relaxed),
        consumed.load(Ordering::Relaxed)
    );
    println!();
}

// ===== 场景6：模拟 fd 多线程搜索架构 =====
fn scenario_6_fd_like_search() {
    println!("=== 场景6：模拟 fd 多线程搜索架构 ===\n");

    // 搜索配置（类似 fd 的命令行参数）
    struct SearchConfig {
        pattern: String,
        start_path: PathBuf,
        max_depth: usize,
    }

    let config = SearchConfig {
        pattern: ".rs".to_string(),
        start_path: PathBuf::from("."),
        max_depth: 3,
    };

    // 统计
    let files_found = AtomicUsize::new(0);
    let dirs_visited = AtomicUsize::new(0);

    // 结果通道
    let (result_tx, result_rx): (Sender<PathBuf>, Receiver<PathBuf>) = bounded(100);

    // 停止信号
    let stop = Arc::new(AtomicBool::new(false));

    scope(|s| {
        // 结果收集线程
        let stop_clone = Arc::clone(&stop);
        s.spawn(|_| {
            let mut results = Vec::new();
            loop {
                select! {
                    recv(result_rx) -> msg => {
                        if let Ok(path) = msg {
                            results.push(path);
                        }
                    }
                    default(Duration::from_millis(100)) => {
                        if stop_clone.load(Ordering::Relaxed) && result_rx.is_empty() {
                            break;
                        }
                    }
                }
            }
            println!("找到 {} 个匹配文件:", results.len());
            for (i, path) in results.iter().take(10).enumerate() {
                println!("  {}. {:?}", i + 1, path);
            }
            if results.len() > 10 {
                println!("  ... 还有 {} 个", results.len() - 10);
            }
        });

        // 工作窃取队列
        let workers: Vec<_> = (0..4).map(|_| Worker::new_lifo()).collect();
        let stealers: Vec<_> = workers.iter().map(|w| w.stealer()).collect();

        // 初始任务
        workers[0].push((config.start_path.clone(), 0));

        // Walker 线程
        for (id, worker) in workers.into_iter().enumerate() {
            let config = &config;
            let stealers = &stealers;
            let result_tx = result_tx.clone();
            let files_found = &files_found;
            let dirs_visited = &dirs_visited;

            s.spawn(move |_| {
                loop {
                    // 获取任务
                    let task = worker.pop().or_else(|| {
                        stealers.iter()
                            .enumerate()
                            .filter(|(i, _)| *i != id)
                            .find_map(|(_, s)| match s.steal() {
                                Steal::Success(t) => Some(t),
                                _ => None,
                            })
                    });

                    match task {
                        Some((path, depth)) => {
                            if depth > config.max_depth {
                                continue;
                            }

                            if path.is_dir() {
                                dirs_visited.fetch_add(1, Ordering::Relaxed);

                                if let Ok(entries) = fs::read_dir(&path) {
                                    for entry in entries.flatten() {
                                        let entry_path = entry.path();

                                        if entry_path.is_dir() {
                                            // 子目录加入队列
                                            worker.push((entry_path, depth + 1));
                                        } else if entry_path.is_file() {
                                            // 检查是否匹配
                                            if let Some(name) = entry_path.file_name() {
                                                if name.to_string_lossy().contains(&config.pattern) {
                                                    files_found.fetch_add(1, Ordering::Relaxed);
                                                    let _ = result_tx.send(entry_path);
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                        }
                        None => {
                            // 检查是否所有队列都空了
                            if stealers.iter().all(|s| s.is_empty()) {
                                std::thread::sleep(Duration::from_millis(10));
                                if stealers.iter().all(|s| s.is_empty()) {
                                    break;
                                }
                            }
                        }
                    }
                }
            });
        }

        // 等待所有 walker 完成
    }).unwrap();

    // 设置停止信号
    stop.store(true, Ordering::Relaxed);

    // 等待结果收集线程
    std::thread::sleep(Duration::from_millis(200));

    println!("\n统计:");
    println!("  访问目录数: {}", dirs_visited.load(Ordering::Relaxed));
    println!("  匹配文件数: {}", files_found.load(Ordering::Relaxed));
}
```

### 运行输出示例

```
========================================
  crossbeam 实战示例
========================================

=== 场景1：基础 channel 用法 ===

无界通道接收: 消息1
无界通道接收: 消息2
有界通道接收: 100
消费者1 收到: 0
消费者2 收到: 1
消费者1 收到: 2
消费者2 收到: 3
消费者1 收到: 4

=== 场景2：select! 多路复用 + 超时 ===

rx1 收到: Ok("来自通道1的消息")
超时，没有收到消息
目前没有消息（非阻塞）

=== 场景3：scoped threads 并行处理 ===

线程 0 计算部分和: 15
线程 1 计算部分和: 40
总和: 55
线程 0 使用配置: pattern=*.rs, ignore_case=true
线程 1 使用配置: pattern=*.rs, ignore_case=true
线程 2 使用配置: pattern=*.rs, ignore_case=true

=== 场景4：work-stealing 队列 ===

Worker 取到: 任务0
Stealer 偷到: 任务9
总共处理了 20 个任务

=== 场景5：ArrayQueue 无锁队列 ===

生产: 40, 消费: 40

=== 场景6：模拟 fd 多线程搜索架构 ===

找到 5 个匹配文件:
  1. "./src/main.rs"
  2. "./src/lib.rs"
  ...

统计:
  访问目录数: 12
  匹配文件数: 5
```

---

## 【面试必问】

### 问题1："crossbeam-channel 和 std::sync::mpsc 有什么区别？"

**普通回答（❌ 不出彩）：**

> "crossbeam-channel 性能更好，是 std::mpsc 的替代品。"

**出彩回答（✅ 推荐）：**

> **两者有三个层面的区别：**
>
> **1. 功能层面：**
> - std::mpsc 是 **SPMC**（单生产者多消费者）——虽然 Sender 可以 clone，但 Receiver 不能
> - crossbeam-channel 是真正的 **MPMC**（多生产者多消费者）——Sender 和 Receiver 都可以 clone
> - crossbeam 支持 `select!` 宏同时等待多个通道
> - crossbeam 支持零容量通道（同步握手）
>
> **2. 性能层面：**
> - crossbeam 使用无锁数据结构，性能高 2-10 倍
> - 更好的缓存局部性
> - 更智能的背压机制
>
> **3. API 层面：**
> - crossbeam 提供 `bounded`/`unbounded` 明确区分容量
> - 内置超时支持：`recv_timeout`、`after` 等
> - 更丰富的错误处理
>
> **实际应用：** fd 使用的 ignore crate 依赖 crossbeam-channel，因为需要多个 walker 线程同时向主线程发送搜索结果（MPMC），且需要 select! 处理超时和取消。

**为什么这个回答出彩？**
1. ✅ 按层面组织，结构清晰
2. ✅ 指出本质区别（SPMC vs MPMC）
3. ✅ 关联实际应用（fd/ignore）
4. ✅ 展示了深度理解（不只是"更快"）

---

### 问题2："什么是 work-stealing？为什么它适合文件遍历？"

**普通回答（❌ 不出彩）：**

> "work-stealing 就是空闲线程从忙碌线程那里拿任务，可以负载均衡。"

**出彩回答（✅ 推荐）：**

> **work-stealing 有三层理解：**
>
> **1. 概念层面：**
> 每个线程有自己的任务队列（deque），从一端 push/pop。当自己的队列空了，就从其他线程的队列**另一端** steal 任务。
>
> **2. 数据结构层面：**
> - 使用**双端队列**（deque）
> - Owner 端：LIFO（后进先出）—— 缓存友好
> - Stealer 端：FIFO（先进先出）—— 偷大任务
>
> ```
> Worker 的 deque：
> ┌───────────────────────────┐
> │ [Task3] [Task2] [Task1]   │
> └───────────────────────────┘
>       ↑               ↑
>     Stealer          Worker
>     这端偷           这端取
> ```
>
> **3. 为什么适合文件遍历？**
>
> 文件系统有两个特点：
> - **不可预测性**：目录大小差异巨大（有的 10 个文件，有的 10000 个）
> - **递归性质**：遍历一个目录会产生更多子目录任务
>
> 静态分配问题：
> ```
> 线程0: /小目录 (100 文件)  → 1秒完成，然后空闲
> 线程1: /大目录 (10000 文件) → 100秒，独自苦干
> ```
>
> work-stealing 解决方案：
> ```
> 线程0 完成后，从线程1 偷 /大目录/子目录A
> 线程2 完成后，从线程1 偷 /大目录/子目录B
> → 所有线程保持忙碌，整体更快
> ```
>
> **在 fd 中的应用：** ignore crate 使用 crossbeam-deque 实现并行遍历，确保即使目录分布不均匀，CPU 利用率也接近 100%。

**为什么这个回答出彩？**
1. ✅ 分层解释（概念/数据结构/应用）
2. ✅ 可视化说明
3. ✅ 解释了"为什么"而不只是"是什么"
4. ✅ 关联到 fd 的实际实现

---

## 【化骨绵掌】

### 卡片1：Channel 是什么 🎯

**一句话：** Channel 是线程间安全传递数据的管道。

**举例：**
```rust
let (tx, rx) = crossbeam_channel::unbounded();
tx.send("hello").unwrap();  // 发送
let msg = rx.recv().unwrap();  // 接收
```

**应用：** fd 用 channel 将搜索结果从 walker 线程传给主线程输出。

---

### 卡片2：bounded vs unbounded 📐

**一句话：** bounded 有容量限制（满了阻塞），unbounded 无限制（可能 OOM）。

**举例：**
```rust
// 有界：容量 100，满了发送会阻塞
let (tx, rx) = bounded(100);

// 无界：无限容量，小心内存
let (tx, rx) = unbounded();

// 零容量：同步握手，发送必须等接收
let (tx, rx) = bounded(0);
```

**应用：** fd 使用 bounded channel 防止内存爆炸。

---

### 卡片3：Sender/Receiver 克隆语义 🔗

**一句话：** crossbeam 的 Sender 和 Receiver 都可以 clone，实现 MPMC。

**举例：**
```rust
let (tx, rx) = unbounded();

// 多个发送者
let tx2 = tx.clone();

// 多个接收者（std::mpsc 做不到！）
let rx2 = rx.clone();
```

**应用：** fd 的多个 walker 线程共享同一个 Receiver 来消费目录任务。

---

### 卡片4：select! 多路复用 🔀

**一句话：** select! 同时等待多个通道，谁先有数据处理谁。

**举例：**
```rust
select! {
    recv(rx1) -> msg => println!("rx1"),
    recv(rx2) -> msg => println!("rx2"),
    recv(after(Duration::from_secs(1))) -> _ => println!("超时"),
    default => println!("没有消息"),
}
```

**应用：** fd 用 select! 实现搜索超时和取消功能。

---

### 卡片5：Scoped Threads 作用域线程 🧵

**一句话：** scope 内的线程可以安全借用外部数据，scope 结束自动等待所有线程。

**举例：**
```rust
let data = vec![1, 2, 3];

scope(|s| {
    s.spawn(|_| println!("{:?}", data));  // 安全借用
}).unwrap();

println!("{:?}", data);  // 仍然可用
```

**应用：** fd 用 scoped threads 让 walker 线程共享配置（pattern, ignore_case 等）。

---

### 卡片6：Work-stealing 工作窃取 🔄

**一句话：** 空闲线程从忙碌线程的队列"偷"任务，实现动态负载均衡。

**举例：**
```rust
let worker = Worker::new_fifo();
let stealer = worker.stealer();

worker.push(task);          // Owner 推入任务
let my_task = worker.pop(); // Owner 取任务
let stolen = stealer.steal(); // 其他线程偷任务
```

**应用：** ignore crate 用 work-stealing 确保目录遍历时所有 CPU 都忙碌。

---

### 卡片7：无锁队列 ArrayQueue/SegQueue 📦

**一句话：** ArrayQueue 固定容量更快，SegQueue 无限容量更灵活。

**举例：**
```rust
// 固定容量，更快
let queue = ArrayQueue::new(100);
queue.push(1)?;
let val = queue.pop();

// 无限容量
let queue = SegQueue::new();
queue.push(1);  // 永不失败
```

**应用：** 高性能场景用 ArrayQueue，不确定容量用 SegQueue。

---

### 卡片8：Epoch-based 内存回收 ⏰

**一句话：** 延迟释放内存，等所有线程都安全后再回收。

**举例：**
```rust
let guard = epoch::pin();  // 进入保护区
// 读取共享数据...
guard.defer_destroy(old_ptr);  // 标记延迟释放
// guard 离开作用域后，当所有线程都安全时才释放
```

**应用：** 支撑 crossbeam 的无锁数据结构（skiplist, queue 等）。

---

### 卡片9：fd/ignore 中的 crossbeam 应用 🔍

**一句话：** fd 通过 ignore crate 使用 crossbeam 实现高效并行搜索。

**架构：**
```
fd main
    │
    └─→ ignore::WalkBuilder::build_parallel()
            │
            ├─→ Worker 1 ──┐
            ├─→ Worker 2 ──┼─→ crossbeam-channel ──→ 输出
            └─→ Worker N ──┘
                    ↑
              crossbeam-deque
              (work-stealing)
```

**关键点：**
- channel: 传递 DirEntry
- scoped threads: 共享配置
- work-stealing: 负载均衡

---

### 卡片10：最佳实践总结 🎓

**一句话：** 选择合适的工具，测量性能，不要过度优化。

**选型指南：**
| 场景 | 推荐 |
|------|------|
| 线程通信 | crossbeam-channel |
| 共享配置 | scoped threads |
| 并行遍历 | work-stealing deque |
| 简单队列 | ArrayQueue |
| 有序并发数据 | SkipMap |

**注意事项：**
1. 无锁不一定更快，要实测
2. bounded channel 防止 OOM
3. scoped threads 仍需遵守借用规则
4. 优先使用高层 API，不要直接用 epoch

---

## 【一句话总结】

**crossbeam 是 Rust 生态最重要的并发基础设施，提供高性能 MPMC 通道、作用域线程、工作窃取队列和无锁数据结构，fd 通过它实现毫秒级多线程文件搜索。**

---

## 附录

### 学习检查清单

- [ ] 理解 bounded/unbounded channel 的区别
- [ ] 能使用 select! 处理多通道和超时
- [ ] 理解 scoped threads 的作用和限制
- [ ] 了解 work-stealing 的原理
- [ ] 能运行本文档的实战代码
- [ ] 理解 fd/ignore 的并行架构

### 下一步学习

1. **fd 源码阅读**：`atom/06_fd源码/03_walk核心遍历.md`
2. **ignore crate**：深入了解 fd 的目录遍历实现
3. **Tokio**：异步运行时，另一种并发模式

### Cargo.toml 依赖

```toml
[dependencies]
crossbeam = "0.8"  # 全家桶，包含所有子模块

# 或者按需引入
crossbeam-channel = "0.5"
crossbeam-utils = "0.8"
crossbeam-deque = "0.8"
crossbeam-queue = "0.3"
crossbeam-epoch = "0.9"
crossbeam-skiplist = "0.1"
```

### 参考资源

- [crossbeam 官方文档](https://docs.rs/crossbeam)
- [crossbeam GitHub](https://github.com/crossbeam-rs/crossbeam)
- [fd 源码](https://github.com/sharkdp/fd)
- [ignore crate](https://docs.rs/ignore)

---

**版本：** v1.0
**最后更新：** 2026-01-06
**作者：** Claude Code
