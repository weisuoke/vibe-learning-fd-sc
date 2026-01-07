# Arc 与 Mutex

> Rust fd 源码学习 - 原子化知识点 02（04_并发与系统）

---

## 1. 【30字核心】

**Arc 是线程安全的引用计数智能指针实现共享所有权，Mutex 是互斥锁保护可变数据，二者组合是 fd 实现多线程共享配置的核心模式。**

---

## 2. 【第一性原理】

### 什么是第一性原理？

**第一性原理**：回到事物最基本的真理，从源头思考问题，而不是通过类比或经验。

### Arc 与 Mutex 的第一性原理 🎯

#### 1. 最基础的定义

**Arc = Atomic Reference Counting（原子引用计数）**

- 允许多个所有者共享同一份数据
- 通过原子操作计数，线程安全

**Mutex = Mutual Exclusion（互斥锁）**

- 保证同一时刻只有一个线程能访问数据
- 通过锁机制实现独占访问

```rust
use std::sync::{Arc, Mutex};

// Arc：多个线程共享同一份配置
let config = Arc::new(SearchConfig::new());

// Mutex：保护可变数据
let counter = Arc::new(Mutex::new(0));
```

#### 2. 为什么需要 Arc 和 Mutex？

**核心矛盾：共享 vs 安全**

Rust 的所有权系统有一个根本规则：

```
要么：一个可变引用（&mut T）
要么：多个不可变引用（&T）
绝不能同时存在！
```

但多线程编程常常需要：
- 多个线程访问同一份数据（共享）
- 某些线程需要修改数据（可变）

**这看起来是不可调和的矛盾！**

**解决方案：**
```
┌─────────────────────────────────────────────────────┐
│                    Rust 并发安全                      │
├─────────────────────────────────────────────────────┤
│  问题1：多线程如何共享同一份数据？                      │
│  答案：Arc<T> - 原子引用计数，多个所有者              │
├─────────────────────────────────────────────────────┤
│  问题2：共享数据如何安全修改？                         │
│  答案：Mutex<T> - 互斥锁，同一时刻只有一个写者         │
├─────────────────────────────────────────────────────┤
│  组合解法：Arc<Mutex<T>>                             │
│  多个线程共享 + 独占访问修改 = 线程安全的共享可变状态   │
└─────────────────────────────────────────────────────┘
```

#### 3. Arc 与 Mutex 的三层价值

##### 价值1：共享所有权（Arc）

单线程中 `Rc<T>` 可以实现共享所有权，但不能跨线程：

```rust
use std::rc::Rc;
use std::sync::Arc;

// Rc - 单线程共享所有权（非线程安全）
let rc_data = Rc::new(vec![1, 2, 3]);

// Arc - 多线程共享所有权（线程安全）
let arc_data = Arc::new(vec![1, 2, 3]);

// Rc 不能发送到其他线程（编译错误）
// thread::spawn(move || { println!("{:?}", rc_data); }); // 错误！

// Arc 可以安全地跨线程共享
let arc_clone = Arc::clone(&arc_data);
thread::spawn(move || {
    println!("{:?}", arc_clone); // 正确！
});
```

##### 价值2：独占访问（Mutex）

Mutex 确保同一时刻只有一个线程能访问数据：

```rust
use std::sync::Mutex;

let data = Mutex::new(5);

{
    let mut guard = data.lock().unwrap();
    *guard += 1; // 独占访问，安全修改
} // guard 离开作用域，自动释放锁

// 其他线程现在可以获取锁
```

##### 价值3：组合模式（Arc<Mutex<T>>）

fd 源码中的典型模式：

```rust
use std::sync::{Arc, Mutex};
use std::thread;

// 多线程共享的计数器
let counter = Arc::new(Mutex::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let counter = Arc::clone(&counter);
    let handle = thread::spawn(move || {
        let mut num = counter.lock().unwrap();
        *num += 1;
    });
    handles.push(handle);
}

for handle in handles {
    handle.join().unwrap();
}

println!("结果: {}", *counter.lock().unwrap()); // 10
```

#### 4. 从第一性原理推导 fd 源码应用

**推理链：**
```
1. fd 需要在多个工作线程间共享搜索配置
   ↓
2. 配置数据需要被多个线程同时读取
   ↓
3. 单一所有权模型不适用 → 需要共享所有权
   ↓
4. Rc<T> 不是线程安全的 → 需要 Arc<T>
   ↓
5. 搜索配置在运行时不需要修改 → Arc<Config> 足够
   ↓
6. 如果需要收集统计信息（如匹配数量）→ Arc<Mutex<Stats>>
   ↓
7. 但频繁加锁影响性能 → fd 使用 Channel 传递结果更高效
   ↓
8. 结论：只读配置用 Arc<T>，需要汇总的数据用 Channel
```

**fd 源码中的应用：**
```rust
// fd 的简化架构
pub struct Config {
    pub pattern: Regex,
    pub path: PathBuf,
    pub max_depth: Option<usize>,
    // ... 其他配置
}

fn run_search() {
    // 配置被 Arc 包装，多线程共享
    let config = Arc::new(Config::from_args());

    // ignore crate 的 WalkParallel 会在内部
    // 为每个工作线程克隆 Arc
    WalkParallel::new(&config.path)
        .threads(num_cpus::get())
        .run(|| {
            let config = Arc::clone(&config);
            Box::new(move |entry| {
                // 每个线程用自己的 Arc 克隆访问配置
                if matches(&entry, &config.pattern) {
                    // 处理匹配结果
                }
                WalkState::Continue
            })
        });
}
```

#### 5. 一句话总结第一性原理

**Arc 解决"多线程共享所有权"，Mutex 解决"共享数据的独占修改"，组合使用 `Arc<Mutex<T>>` 是 Rust 安全并发的核心模式。**

---

## 3. 【核心概念（全面覆盖）】

### 核心概念1：Arc<T> - 原子引用计数 🔢

**`Arc<T>` 是 `Atomic Reference Counted` 的缩写，提供线程安全的共享所有权。**

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    // 创建 Arc 包装的数据
    let data = Arc::new(vec![1, 2, 3, 4, 5]);

    // 引用计数：1
    println!("初始引用计数: {}", Arc::strong_count(&data));

    // 克隆 Arc（仅增加计数，不复制数据）
    let data_clone = Arc::clone(&data);

    // 引用计数：2
    println!("克隆后引用计数: {}", Arc::strong_count(&data));

    let handle = thread::spawn(move || {
        // data_clone 被 move 到线程
        println!("线程中的数据: {:?}", data_clone);
        // 线程结束时，data_clone 的引用计数减 1
    });

    handle.join().unwrap();

    // 引用计数：1（线程中的 clone 已释放）
    println!("线程结束后引用计数: {}", Arc::strong_count(&data));

    // 原始 data 仍然可用
    println!("原始数据: {:?}", data);
}
```

**Arc vs Rc 对比：**

| 特性 | `Rc<T>` | `Arc<T>` |
|------|---------|----------|
| 线程安全 | 否 | 是 |
| 计数操作 | 普通加减 | 原子操作 |
| 性能 | 更快 | 略慢（原子操作开销） |
| 使用场景 | 单线程 | 多线程 |
| Send + Sync | 否 | 是（如果 T 是） |

**Arc 的关键方法：**

```rust
// 创建
let arc = Arc::new(value);

// 克隆（增加引用计数）
let clone = Arc::clone(&arc);
// 或等价的
let clone = arc.clone();

// 获取引用计数
let count = Arc::strong_count(&arc);

// 尝试获取内部值（仅当引用计数为 1 时成功）
let value = Arc::try_unwrap(arc).ok();

// 获取可变引用（仅当引用计数为 1 时成功）
let mut_ref = Arc::get_mut(&mut arc);
```

**在 fd 源码中的应用：**
```rust
// fd 使用 Arc 共享搜索配置
// 每个工作线程都持有配置的 Arc 克隆
// 由于配置是只读的，不需要 Mutex
let config = Arc::new(Config {
    pattern: regex,
    ignore_case: true,
    // ...
});

// 多个线程共享同一配置
for _ in 0..num_threads {
    let config = Arc::clone(&config);
    thread::spawn(move || {
        search_directory(&config);
    });
}
```

---

### 核心概念2：Mutex<T> - 互斥锁 🔐

**`Mutex<T>` 提供互斥访问，确保同一时刻只有一个线程能访问内部数据。**

```rust
use std::sync::Mutex;

fn main() {
    let data = Mutex::new(5);

    // 获取锁
    {
        let mut guard = data.lock().unwrap();

        // guard 实现了 Deref 和 DerefMut
        // 可以像操作 &mut T 一样操作数据
        *guard += 1;
        println!("修改后的值: {}", *guard);

        // guard 离开作用域时自动释放锁
    }

    // 此时其他线程可以获取锁
    let value = data.lock().unwrap();
    println!("最终值: {}", *value);
}
```

**Mutex 的工作原理：**

```
线程 A                          线程 B
   │                               │
   ├── lock() ─────────────────────┤
   │   获取锁成功 ✓                 │
   │                               ├── lock()
   │   操作数据...                  │   等待锁... ⏳
   │                               │
   ├── guard 离开作用域             │
   │   释放锁                       │
   │                               ├── 获取锁成功 ✓
   │                               │   操作数据...
   │                               │
   │                               ├── guard 离开作用域
   │                               │   释放锁
```

**Mutex 的关键方法：**

```rust
use std::sync::Mutex;

let mutex = Mutex::new(0);

// lock() - 阻塞获取锁，返回 Result<MutexGuard<T>, PoisonError>
let guard = mutex.lock().unwrap();

// try_lock() - 非阻塞尝试获取锁，立即返回
match mutex.try_lock() {
    Ok(guard) => println!("获取锁成功: {}", *guard),
    Err(_) => println!("锁被占用"),
}

// into_inner() - 消费 Mutex，返回内部数据
let value = mutex.into_inner().unwrap();

// get_mut() - 获取可变引用（需要 &mut self）
let mut mutex = Mutex::new(0);
let value = mutex.get_mut().unwrap();
```

**在 fd 源码中的应用：**
```rust
// 如果 fd 需要统计匹配文件数量
// 可以使用 Arc<Mutex<usize>> 或 AtomicUsize
let match_count = Arc::new(Mutex::new(0usize));

for _ in 0..num_threads {
    let count = Arc::clone(&match_count);
    thread::spawn(move || {
        // 找到匹配时
        let mut guard = count.lock().unwrap();
        *guard += 1;
    });
}

// 注意：fd 实际上使用 Channel 传递结果
// 这样更高效，避免频繁加锁
```

---

### 核心概念3：MutexGuard<T> - RAII 锁守卫 🛡️

**`MutexGuard<T>` 是 `lock()` 返回的智能指针，实现了 RAII 模式自动管理锁的释放。**

```rust
use std::sync::Mutex;

fn main() {
    let mutex = Mutex::new(String::from("hello"));

    {
        // lock() 返回 MutexGuard
        let mut guard: std::sync::MutexGuard<'_, String> = mutex.lock().unwrap();

        // MutexGuard 实现了 Deref<Target = T>
        println!("长度: {}", guard.len()); // 自动解引用

        // MutexGuard 实现了 DerefMut
        guard.push_str(" world"); // 自动解引用为 &mut String

        println!("修改后: {}", *guard);

        // guard 离开作用域
        // Drop trait 自动调用，释放锁
    }

    // 锁已释放，可以再次获取
    println!("最终值: {}", *mutex.lock().unwrap());
}
```

**RAII 模式的优势：**

```rust
// 传统方式（C/C++）- 容易忘记释放锁
void unsafe_function() {
    mutex.lock();
    // ... 操作 ...
    if (error) {
        return; // 忘记 unlock！死锁！
    }
    mutex.unlock();
}

// Rust RAII 方式 - 不可能忘记释放
fn safe_function() {
    let guard = mutex.lock().unwrap();
    // ... 操作 ...
    if error {
        return; // guard 自动 drop，锁自动释放！
    }
    // guard 离开作用域，锁自动释放
}
```

**MutexGuard 的生命周期陷阱：**

```rust
use std::sync::Mutex;

fn main() {
    let mutex = Mutex::new(0);

    // 陷阱：guard 的生命周期过长
    // let guard = mutex.lock().unwrap();
    // do_something(*guard); // guard 仍持有锁
    // do_other_thing(); // 其他线程无法获取锁

    // 正确：用花括号限制 guard 生命周期
    {
        let mut guard = mutex.lock().unwrap();
        *guard += 1;
    } // guard 在这里释放

    // 或者使用 drop 显式释放
    let mut guard = mutex.lock().unwrap();
    *guard += 1;
    drop(guard); // 显式释放锁

    // 现在其他线程可以获取锁
}
```

---

### 扩展概念4：RwLock<T> - 读写锁 📖

**`RwLock<T>` 允许多个读者同时访问，或单个写者独占访问。**

```rust
use std::sync::RwLock;

fn main() {
    let lock = RwLock::new(5);

    // 多个读者可以同时获取读锁
    {
        let r1 = lock.read().unwrap();
        let r2 = lock.read().unwrap();
        println!("读者1: {}, 读者2: {}", *r1, *r2);
        // 两个读锁可以同时存在
    }

    // 写者需要独占访问
    {
        let mut w = lock.write().unwrap();
        *w += 1;
        // 此时没有任何读者或其他写者
    }

    println!("最终值: {}", *lock.read().unwrap());
}
```

**Mutex vs RwLock 对比：**

| 场景 | Mutex | RwLock |
|------|-------|--------|
| 读多写少 | 一般 | 更好（读者可并发） |
| 写多读少 | 更好 | 一般 |
| 简单场景 | 更简单 | 稍复杂 |
| 性能 | 固定开销 | 读快写慢 |

**在 fd 源码场景中的应用：**
```rust
// fd 的配置是只读的，用 Arc<Config> 就足够
// 如果配置需要动态修改，可以用 Arc<RwLock<Config>>

let config = Arc::new(RwLock::new(Config::default()));

// 多个工作线程可以同时读取配置
let config_clone = Arc::clone(&config);
thread::spawn(move || {
    let config = config_clone.read().unwrap();
    // 读取配置...
});

// 主线程可以在需要时更新配置
{
    let mut config = config.write().unwrap();
    config.max_depth = Some(10);
}
```

---

### 扩展概念5：Weak<T> - 弱引用 🔗

**`Weak<T>` 是 `Arc<T>` 的非所有权版本，不增加引用计数，用于打破循环引用。**

```rust
use std::sync::{Arc, Weak};

fn main() {
    let strong = Arc::new(String::from("hello"));

    // 创建弱引用
    let weak: Weak<String> = Arc::downgrade(&strong);

    println!("强引用计数: {}", Arc::strong_count(&strong)); // 1
    println!("弱引用计数: {}", Arc::weak_count(&strong));   // 1

    // 弱引用需要升级为强引用才能使用
    if let Some(strong_ref) = weak.upgrade() {
        println!("数据: {}", strong_ref);
    }

    // 释放强引用
    drop(strong);

    // 数据已释放，弱引用升级失败
    assert!(weak.upgrade().is_none());
}
```

**Weak 的应用场景：**

```rust
use std::sync::{Arc, Weak, Mutex};

// 父子关系中避免循环引用
struct Node {
    value: i32,
    parent: Weak<Mutex<Node>>,      // 弱引用父节点
    children: Vec<Arc<Mutex<Node>>>, // 强引用子节点
}

// 缓存场景：缓存不应该阻止对象被释放
struct Cache {
    items: Mutex<Vec<Weak<Item>>>,
}
```

---

### 扩展概念6：Mutex 中毒（Poisoning）☠️

**当持有锁的线程 panic 时，Mutex 会被"毒化"，防止其他线程访问可能不一致的数据。**

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let data = Arc::new(Mutex::new(vec![1, 2, 3]));

    let data_clone = Arc::clone(&data);
    let handle = thread::spawn(move || {
        let mut guard = data_clone.lock().unwrap();
        guard.push(4);
        panic!("故意 panic！"); // panic 时持有锁
    });

    let _ = handle.join(); // 忽略 panic

    // Mutex 现在被毒化了
    match data.lock() {
        Ok(guard) => println!("正常: {:?}", *guard),
        Err(poisoned) => {
            println!("Mutex 被毒化！");
            // 仍然可以获取数据（如果你确定数据状态是可接受的）
            let guard = poisoned.into_inner();
            println!("数据: {:?}", *guard); // [1, 2, 3, 4]
        }
    }
}
```

**处理中毒的策略：**

```rust
// 策略1：忽略中毒（如果数据不一致可接受）
let guard = mutex.lock().unwrap_or_else(|e| e.into_inner());

// 策略2：panic（默认行为，调用 unwrap）
let guard = mutex.lock().unwrap();

// 策略3：返回错误
let guard = mutex.lock()?;

// 策略4：清除中毒状态
mutex.clear_poison();
```

---

### 扩展概念7：死锁（Deadlock）💀

**死锁是多个线程互相等待对方释放锁，导致所有线程永久阻塞。**

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let resource_a = Arc::new(Mutex::new(0));
    let resource_b = Arc::new(Mutex::new(0));

    let a1 = Arc::clone(&resource_a);
    let b1 = Arc::clone(&resource_b);

    let a2 = Arc::clone(&resource_a);
    let b2 = Arc::clone(&resource_b);

    // 线程1：先锁 A，再锁 B
    let handle1 = thread::spawn(move || {
        let _a = a1.lock().unwrap();
        println!("线程1: 获取了 A");
        thread::sleep(std::time::Duration::from_millis(100));
        let _b = b1.lock().unwrap(); // 等待 B
        println!("线程1: 获取了 B");
    });

    // 线程2：先锁 B，再锁 A
    let handle2 = thread::spawn(move || {
        let _b = b2.lock().unwrap();
        println!("线程2: 获取了 B");
        thread::sleep(std::time::Duration::from_millis(100));
        let _a = a2.lock().unwrap(); // 等待 A - 死锁！
        println!("线程2: 获取了 A");
    });

    // 这两个 join 永远不会返回（死锁）
    // handle1.join().unwrap();
    // handle2.join().unwrap();
}
```

**死锁预防策略：**

```rust
// 策略1：固定锁顺序
// 所有线程都先锁 A，再锁 B
let _a = resource_a.lock().unwrap();
let _b = resource_b.lock().unwrap();

// 策略2：使用 try_lock + 超时
match resource_a.try_lock() {
    Ok(guard) => { /* 成功 */ }
    Err(_) => { /* 重试或放弃 */ }
}

// 策略3：减少锁粒度
// 用多个小锁代替一个大锁

// 策略4：使用 Channel 代替共享状态
// fd 的做法：工作线程通过 Channel 发送结果，避免共享可变状态
```

---

## 4. 【最小可用】

掌握以下内容，就能开始进行 fd 源码阅读：

### 4.1 创建 Arc

```rust
use std::sync::Arc;

// 创建 Arc 包装的数据
let data = Arc::new(vec![1, 2, 3]);

// 克隆 Arc（轻量操作，只增加引用计数）
let data_clone = Arc::clone(&data);
```

### 4.2 多线程共享数据

```rust
use std::sync::Arc;
use std::thread;

let data = Arc::new(String::from("shared"));

let handles: Vec<_> = (0..3)
    .map(|i| {
        let data = Arc::clone(&data);
        thread::spawn(move || {
            println!("线程 {}: {}", i, data);
        })
    })
    .collect();

for h in handles {
    h.join().unwrap();
}
```

### 4.3 创建可变共享数据

```rust
use std::sync::{Arc, Mutex};

// Arc<Mutex<T>> 是多线程共享可变数据的标准模式
let counter = Arc::new(Mutex::new(0));
```

### 4.4 修改共享数据

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let counter = Arc::new(Mutex::new(0));

let handles: Vec<_> = (0..10)
    .map(|_| {
        let counter = Arc::clone(&counter);
        thread::spawn(move || {
            // 获取锁
            let mut num = counter.lock().unwrap();
            // 修改数据
            *num += 1;
            // 锁在这里自动释放
        })
    })
    .collect();

for h in handles {
    h.join().unwrap();
}

println!("结果: {}", *counter.lock().unwrap());
```

### 4.5 读写锁基础

```rust
use std::sync::RwLock;

let lock = RwLock::new(5);

// 读取（多个读者可并发）
let r = lock.read().unwrap();
println!("值: {}", *r);
drop(r); // 释放读锁

// 写入（独占）
let mut w = lock.write().unwrap();
*w += 1;
```

**这些知识足以：**
- 理解 fd 源码中的 `Arc<Config>` 模式
- 在多线程间安全共享数据
- 实现线程安全的计数器、缓存等
- 为学习 Channel 消息传递打基础

---

## 5. 【1个类比】

### 用前端开发理解 Arc 与 Mutex

#### 类比1：Arc ≈ Redux Store 引用 🏪

**Rust:**
```rust
use std::sync::Arc;

// 创建共享配置
let config = Arc::new(Config { theme: "dark" });

// 多个组件（线程）共享同一配置
let config_for_worker1 = Arc::clone(&config);
let config_for_worker2 = Arc::clone(&config);
```

**JavaScript (Redux):**
```javascript
// 创建 store
const store = createStore(reducer);

// 多个组件共享同一 store
// Component1
const theme = useSelector(state => state.theme);

// Component2
const theme = useSelector(state => state.theme);

// 都是访问同一份数据
```

**相似性：**
- 都是多个消费者共享同一份数据
- 数据本身不被复制
- 消费者持有"引用"而非数据本身

---

#### 类比2：Mutex ≈ 数据库事务锁 🔒

**Rust:**
```rust
use std::sync::Mutex;

let balance = Mutex::new(1000);

// 线程 A
{
    let mut guard = balance.lock().unwrap();
    *guard -= 100; // 扣款
} // 释放锁

// 线程 B 现在可以操作
```

**JavaScript (数据库事务):**
```javascript
// 使用数据库事务确保原子性
async function transfer(fromId, toId, amount) {
    const transaction = await db.beginTransaction();
    try {
        await db.query('UPDATE accounts SET balance = balance - ? WHERE id = ?', [amount, fromId]);
        await db.query('UPDATE accounts SET balance = balance + ? WHERE id = ?', [amount, toId]);
        await transaction.commit();
    } catch (e) {
        await transaction.rollback();
    }
}
```

**相似性：**
- 都确保同一时刻只有一个操作者修改数据
- 都有"获取锁"和"释放锁"的概念
- 都防止并发导致的数据不一致

---

#### 类比3：Arc<Mutex<T>> ≈ React Context + useState 🎭

**Rust:**
```rust
use std::sync::{Arc, Mutex};
use std::thread;

// 共享的可变状态
let state = Arc::new(Mutex::new(AppState { count: 0 }));

// 多个线程更新状态
let state_clone = Arc::clone(&state);
thread::spawn(move || {
    let mut state = state_clone.lock().unwrap();
    state.count += 1;
});
```

**JavaScript (React):**
```javascript
// Context 提供共享
const AppContext = createContext();

function AppProvider({ children }) {
    const [state, setState] = useState({ count: 0 });

    return (
        <AppContext.Provider value={{ state, setState }}>
            {children}
        </AppContext.Provider>
    );
}

// 子组件更新状态
function Counter() {
    const { state, setState } = useContext(AppContext);

    const increment = () => {
        // React 确保状态更新的原子性
        setState(prev => ({ count: prev.count + 1 }));
    };

    return <button onClick={increment}>{state.count}</button>;
}
```

**相似性：**
- 都是共享 + 可变的组合
- Arc/Context 提供共享机制
- Mutex/setState 确保更新安全

---

#### 类比4：RwLock ≈ 数据库读写分离 📊

**Rust:**
```rust
use std::sync::RwLock;

let data = RwLock::new(vec![1, 2, 3]);

// 多个读者可并发
let r1 = data.read().unwrap();
let r2 = data.read().unwrap(); // 同时存在

// 写者需要独占
let mut w = data.write().unwrap();
```

**数据库读写分离概念:**
```javascript
// 多个读请求可以并发到只读副本
const readData = await readReplica.query('SELECT * FROM users');

// 写请求必须到主库，且互斥
const writeResult = await master.query('UPDATE users SET ...');
```

**相似性：**
- 读操作可以并发（多个读者）
- 写操作需要独占（单个写者）
- 读写不能同时进行

---

#### 类比5：引用计数 ≈ JavaScript 垃圾回收 🗑️

**Rust (Arc):**
```rust
let data = Arc::new(vec![1, 2, 3]);
// 引用计数 = 1

let clone1 = Arc::clone(&data);
// 引用计数 = 2

drop(clone1);
// 引用计数 = 1

drop(data);
// 引用计数 = 0，数据被释放
```

**JavaScript (隐式引用计数):**
```javascript
let data = [1, 2, 3];
// 引用计数 = 1（隐式）

let ref1 = data;
// 引用计数 = 2

ref1 = null;
// 引用计数 = 1

data = null;
// 引用计数 = 0，等待 GC 回收
```

**相似性：**
- 都通过计数跟踪数据的使用者
- 计数归零时释放资源
- 差异：Rust 是确定性释放，JS 是 GC 异步回收

---

### 类比总结表

| Rust 概念 | 前端类比 | 相似点 | 差异点 |
|----------|---------|--------|--------|
| `Arc<T>` | Redux Store 引用 | 多消费者共享同一数据 | Arc 有显式引用计数 |
| `Mutex<T>` | 数据库事务锁 | 独占访问保护 | Rust 编译期检查 |
| `Arc<Mutex<T>>` | Context + useState | 共享 + 可变 | Rust 需要显式加锁 |
| `RwLock<T>` | 读写分离数据库 | 读并发写独占 | Rust 是内存级别 |
| 引用计数 | JS 垃圾回收 | 计数跟踪 | Rust 确定性释放 |
| `MutexGuard` | try-finally | 自动清理 | Rust 是 RAII 模式 |

---

## 6. 【反直觉点】

### 误区1：Arc 本身就能修改数据 ❌

**错误观点：** "Arc 是智能指针，肯定可以修改内部数据吧？"

**为什么错？**
- `Arc<T>` 只提供共享所有权，不提供内部可变性
- `Arc::clone()` 返回的是 `Arc<T>`，只能获得 `&T`
- 修改数据需要 `&mut T`，但 Arc 无法提供

**为什么人们容易这样错？**
- 在其他语言中，引用通常可以修改
- "智能指针"听起来像是功能很强大
- 混淆了"共享"和"可变"的概念

**正确理解：**
```rust
use std::sync::Arc;

let data = Arc::new(vec![1, 2, 3]);

// 错误：Arc<Vec<i32>> 只能获得 &Vec<i32>
// data.push(4); // 编译错误！

// 正确：Arc<T> 只能读取
println!("{:?}", *data); // OK

// 如果需要修改，必须组合 Mutex
use std::sync::Mutex;
let data = Arc::new(Mutex::new(vec![1, 2, 3]));

// 现在可以修改了
data.lock().unwrap().push(4);
```

**记忆口诀：**
> Arc 管共享，Mutex 管修改，想要两者都要 Arc<Mutex<T>>

---

### 误区2：Mutex 很慢，应该尽量避免 ❌

**错误观点：** "锁很昂贵，能不用就不用，用原子类型代替一切。"

**为什么错？**
- 现代 Mutex 实现已经非常高效（无竞争时几乎零开销）
- 原子类型只能处理简单数据（数字、指针）
- 复杂数据结构必须用 Mutex 保护
- 过度使用原子操作反而更难正确实现

**为什么人们容易这样错？**
- 教科书上的锁描述过于简化
- 听说过"无锁编程"就以为锁都是坏的
- 混淆了"锁竞争"和"锁本身"的开销

**正确理解：**
```rust
use std::sync::{Arc, Mutex};
use std::sync::atomic::{AtomicUsize, Ordering};

// 场景1：简单计数器 - 用原子类型
let counter = Arc::new(AtomicUsize::new(0));
counter.fetch_add(1, Ordering::SeqCst);

// 场景2：复杂数据结构 - 必须用 Mutex
let config = Arc::new(Mutex::new(Config {
    pattern: String::new(),
    paths: vec![],
    options: HashMap::new(),
}));

// 场景3：需要多步原子操作 - 用 Mutex
let account = Arc::new(Mutex::new(Account { balance: 1000 }));
{
    let mut acc = account.lock().unwrap();
    if acc.balance >= 100 {
        acc.balance -= 100; // 检查和扣款必须原子
    }
}
```

**选择指南：**
| 场景 | 推荐方案 |
|------|---------|
| 简单计数器 | `AtomicUsize` |
| 布尔标志 | `AtomicBool` |
| 复杂数据结构 | `Mutex<T>` |
| 读多写少 | `RwLock<T>` |
| 生产者-消费者 | Channel |

---

### 误区3：RefCell 可以用于多线程 ❌

**错误观点：** "RefCell 提供内部可变性，多线程也能用吧？"

**为什么错？**
- `RefCell<T>` 没有实现 `Sync` trait
- 它的借用检查是运行时的，不是原子的
- 多线程同时借用会导致未定义行为

**为什么人们容易这样错？**
- RefCell 和 Mutex 都提供内部可变性
- 都有"借用"的概念
- 不清楚 Send/Sync trait 的含义

**正确理解：**
```rust
use std::cell::RefCell;
use std::sync::Mutex;
use std::thread;

// RefCell - 单线程内部可变性
let cell = RefCell::new(5);
{
    let mut borrow = cell.borrow_mut();
    *borrow += 1;
}

// 错误：RefCell 不能跨线程
// let cell = RefCell::new(5);
// thread::spawn(move || {
//     *cell.borrow_mut() += 1; // 编译错误！
// });

// 正确：多线程用 Mutex
let mutex = Mutex::new(5);
let mutex = std::sync::Arc::new(mutex);
let mutex_clone = std::sync::Arc::clone(&mutex);
thread::spawn(move || {
    *mutex_clone.lock().unwrap() += 1;
});
```

**对比表：**
| 特性 | `RefCell<T>` | `Mutex<T>` |
|------|-------------|-----------|
| 线程安全 | 否 | 是 |
| 借用检查 | 运行时 | 运行时 |
| 检查方式 | 非原子 | 原子锁 |
| Sync | 否 | 是 |
| 使用场景 | 单线程 | 多线程 |

---

## 7. 【实战代码】

```rust
use std::sync::{Arc, Mutex, RwLock};
use std::thread;
use std::time::{Duration, Instant};
use std::collections::HashMap;

fn main() {
    // ===== 场景1：基础 Arc 共享 =====
    println!("===== 场景1：Arc 基础共享 =====\n");

    let data = Arc::new(vec![1, 2, 3, 4, 5]);
    println!("初始引用计数: {}", Arc::strong_count(&data));

    let mut handles = vec![];

    for i in 0..3 {
        let data = Arc::clone(&data);
        println!("克隆后引用计数: {}", Arc::strong_count(&data));

        let handle = thread::spawn(move || {
            println!("  线程 {}: 读取数据 {:?}", i, *data);
            let sum: i32 = data.iter().sum();
            println!("  线程 {}: 计算总和 = {}", i, sum);
        });
        handles.push(handle);
    }

    for h in handles {
        h.join().unwrap();
    }

    println!("所有线程结束后引用计数: {}\n", Arc::strong_count(&data));

    // ===== 场景2：Arc<Mutex<T>> 共享可变状态 =====
    println!("===== 场景2：Arc<Mutex<T>> 计数器 =====\n");

    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];

    for i in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter.lock().unwrap();
            *num += 1;
            println!("  线程 {} 将计数器增加到 {}", i, *num);
        });
        handles.push(handle);
    }

    for h in handles {
        h.join().unwrap();
    }

    println!("最终计数: {}\n", *counter.lock().unwrap());

    // ===== 场景3：RwLock 读多写少场景 =====
    println!("===== 场景3：RwLock 读写分离 =====\n");

    let config = Arc::new(RwLock::new(HashMap::new()));

    // 初始化配置
    {
        let mut cfg = config.write().unwrap();
        cfg.insert("max_depth", 10);
        cfg.insert("thread_count", 4);
        cfg.insert("ignore_hidden", 1);
        println!("  初始化配置: {:?}", *cfg);
    }

    let mut handles = vec![];

    // 多个读者并发读取
    for i in 0..5 {
        let config = Arc::clone(&config);
        let handle = thread::spawn(move || {
            let cfg = config.read().unwrap();
            println!("  读者 {}: max_depth = {:?}", i, cfg.get("max_depth"));
        });
        handles.push(handle);
    }

    // 一个写者更新配置
    {
        let config = Arc::clone(&config);
        let handle = thread::spawn(move || {
            thread::sleep(Duration::from_millis(10));
            let mut cfg = config.write().unwrap();
            cfg.insert("max_depth", 20);
            println!("  写者: 更新 max_depth = 20");
        });
        handles.push(handle);
    }

    for h in handles {
        h.join().unwrap();
    }

    println!("  最终配置: {:?}\n", *config.read().unwrap());

    // ===== 场景4：处理 Mutex 中毒 =====
    println!("===== 场景4：Mutex 中毒处理 =====\n");

    let data = Arc::new(Mutex::new(vec![1, 2, 3]));

    let data_clone = Arc::clone(&data);
    let handle = thread::spawn(move || {
        let mut guard = data_clone.lock().unwrap();
        guard.push(4);
        println!("  子线程: 添加元素后 {:?}", *guard);
        panic!("故意触发 panic！");
    });

    let _ = handle.join(); // 忽略 panic

    // 处理中毒的 Mutex
    match data.lock() {
        Ok(guard) => println!("  正常获取锁: {:?}", *guard),
        Err(poisoned) => {
            println!("  Mutex 被中毒！尝试恢复...");
            let guard = poisoned.into_inner();
            println!("  恢复的数据: {:?}", *guard);
        }
    }
    println!();

    // ===== 场景5：模拟 fd 配置共享 =====
    println!("===== 场景5：模拟 fd 配置共享 =====\n");

    #[derive(Debug)]
    struct SearchConfig {
        pattern: String,
        max_depth: Option<usize>,
        ignore_hidden: bool,
        extensions: Vec<String>,
    }

    let config = Arc::new(SearchConfig {
        pattern: String::from("*.rs"),
        max_depth: Some(10),
        ignore_hidden: true,
        extensions: vec!["rs".into(), "toml".into()],
    });

    println!("搜索配置: {:?}\n", config);

    // 模拟搜索结果统计
    let stats = Arc::new(Mutex::new((0usize, 0usize))); // (文件数, 匹配数)

    let directories = vec![
        "/home/user/projects",
        "/home/user/documents",
        "/home/user/downloads",
        "/home/user/code",
    ];

    let mut handles = vec![];

    for dir in directories {
        let config = Arc::clone(&config);
        let stats = Arc::clone(&stats);

        let handle = thread::spawn(move || {
            println!("  搜索线程启动: {}", dir);

            // 模拟搜索过程
            thread::sleep(Duration::from_millis(50));

            // 使用共享配置（只读）
            let depth = config.max_depth.unwrap_or(usize::MAX);
            let pattern = &config.pattern;

            // 模拟找到的文件
            let files_found = 10;
            let matches_found = 3;

            println!(
                "  {} 搜索完成: 模式={}, 深度限制={}, 找到 {} 文件, {} 匹配",
                dir, pattern, depth, files_found, matches_found
            );

            // 更新统计（需要锁）
            let mut s = stats.lock().unwrap();
            s.0 += files_found;
            s.1 += matches_found;
        });
        handles.push(handle);
    }

    for h in handles {
        h.join().unwrap();
    }

    let final_stats = stats.lock().unwrap();
    println!("\n搜索统计: 扫描 {} 文件, 匹配 {} 个\n", final_stats.0, final_stats.1);

    // ===== 场景6：性能对比 =====
    println!("===== 场景6：Mutex vs RwLock 性能对比 =====\n");

    let iterations = 100_000;

    // Mutex 测试
    let mutex_data = Arc::new(Mutex::new(0));
    let start = Instant::now();

    let handles: Vec<_> = (0..4)
        .map(|_| {
            let data = Arc::clone(&mutex_data);
            thread::spawn(move || {
                for _ in 0..iterations / 4 {
                    let guard = data.lock().unwrap();
                    let _ = *guard; // 只读操作
                }
            })
        })
        .collect();

    for h in handles {
        h.join().unwrap();
    }

    let mutex_time = start.elapsed();
    println!("  Mutex (读取 {} 次): {:?}", iterations, mutex_time);

    // RwLock 测试
    let rwlock_data = Arc::new(RwLock::new(0));
    let start = Instant::now();

    let handles: Vec<_> = (0..4)
        .map(|_| {
            let data = Arc::clone(&rwlock_data);
            thread::spawn(move || {
                for _ in 0..iterations / 4 {
                    let guard = data.read().unwrap();
                    let _ = *guard; // 只读操作
                }
            })
        })
        .collect();

    for h in handles {
        h.join().unwrap();
    }

    let rwlock_time = start.elapsed();
    println!("  RwLock (读取 {} 次): {:?}", iterations, rwlock_time);

    if rwlock_time < mutex_time {
        println!("  结论: 读多写少场景，RwLock 更快\n");
    } else {
        println!("  结论: 竞争不激烈时，Mutex 和 RwLock 差异不大\n");
    }

    println!("===== 所有场景演示完毕 =====");
}
```

**运行输出示例：**
```
===== 场景1：Arc 基础共享 =====

初始引用计数: 1
克隆后引用计数: 2
克隆后引用计数: 3
克隆后引用计数: 4
  线程 0: 读取数据 [1, 2, 3, 4, 5]
  线程 0: 计算总和 = 15
  线程 1: 读取数据 [1, 2, 3, 4, 5]
  线程 1: 计算总和 = 15
  线程 2: 读取数据 [1, 2, 3, 4, 5]
  线程 2: 计算总和 = 15
所有线程结束后引用计数: 1

===== 场景2：Arc<Mutex<T>> 计数器 =====

  线程 0 将计数器增加到 1
  线程 1 将计数器增加到 2
  ...
最终计数: 10

===== 场景3：RwLock 读写分离 =====

  初始化配置: {"max_depth": 10, "thread_count": 4, "ignore_hidden": 1}
  读者 0: max_depth = Some(10)
  读者 1: max_depth = Some(10)
  ...
  写者: 更新 max_depth = 20
  最终配置: {"max_depth": 20, ...}

===== 场景4：Mutex 中毒处理 =====

  子线程: 添加元素后 [1, 2, 3, 4]
  Mutex 被中毒！尝试恢复...
  恢复的数据: [1, 2, 3, 4]

===== 场景5：模拟 fd 配置共享 =====

搜索配置: SearchConfig { pattern: "*.rs", max_depth: Some(10), ... }

  搜索线程启动: /home/user/projects
  搜索线程启动: /home/user/documents
  ...

搜索统计: 扫描 40 文件, 匹配 12 个

===== 场景6：Mutex vs RwLock 性能对比 =====

  Mutex (读取 100000 次): 12.345ms
  RwLock (读取 100000 次): 8.234ms
  结论: 读多写少场景，RwLock 更快

===== 所有场景演示完毕 =====
```

---

## 8. 【面试必问】

### 问题1："Arc 和 Rc 有什么区别？什么时候用哪个？"

**普通回答（❌ 不出彩）：**
"Arc 是线程安全的，Rc 不是。多线程用 Arc，单线程用 Rc。"

**出彩回答（✅ 推荐）：**

> **Arc 和 Rc 的核心区别在于引用计数的原子性：**
>
> 1. **实现机制**：
>    - `Rc` 使用普通的 `Cell<usize>` 存储引用计数
>    - `Arc` 使用 `AtomicUsize` 存储引用计数
>    - 原子操作保证了多线程环境下计数的正确性
>
> 2. **Trait 实现**：
>    ```rust
>    // Rc<T> 没有实现 Send 和 Sync
>    // Arc<T> 在 T: Send + Sync 时实现 Send + Sync
>    ```
>
> 3. **性能差异**：
>    - `Rc` 的 clone/drop 是普通加减，几乎零开销
>    - `Arc` 的 clone/drop 是原子操作，有 CPU 内存屏障开销
>    - 在单线程环境，Rc 比 Arc 快约 10-30%
>
> 4. **选择原则**：
>    - 数据只在单线程内使用 → `Rc<T>`
>    - 数据需要跨线程共享 → `Arc<T>`
>    - 编译器会阻止 Rc 跨线程使用
>
> **在 fd 源码中**：配置需要在多个工作线程间共享，所以必须使用 `Arc<Config>`。如果只在主线程处理配置，可以用 `Rc<Config>`。

**为什么这个回答出彩？**
1. ✅ 解释了底层实现差异
2. ✅ 提到了 Send/Sync trait
3. ✅ 给出了性能对比数据
4. ✅ 联系实际项目说明应用

---

### 问题2："什么是 Mutex 中毒？如何处理？"

**普通回答（❌ 不出彩）：**
"当持有锁的线程 panic 时，Mutex 会中毒。用 unwrap 或 into_inner 处理。"

**出彩回答（✅ 推荐）：**

> **Mutex 中毒是 Rust 的安全机制：**
>
> 1. **触发条件**：
>    - 线程 A 获取 Mutex 的锁
>    - 线程 A 在持有锁期间 panic
>    - Mutex 被标记为"中毒"状态
>
> 2. **设计目的**：
>    - 防止其他线程访问可能不一致的数据
>    - 持有锁时 panic 可能意味着数据更新到一半
>    - 这是 Rust "宁可安全错误，不要静默失败" 的体现
>
> 3. **处理策略**：
>    ```rust
>    // 策略1：忽略中毒（如果数据不一致可接受）
>    let guard = mutex.lock().unwrap_or_else(|e| e.into_inner());
>
>    // 策略2：传播错误
>    let guard = mutex.lock()?;
>
>    // 策略3：清除中毒状态（Rust 1.77+）
>    mutex.clear_poison();
>
>    // 策略4：检查是否中毒
>    if mutex.is_poisoned() {
>        // 特殊处理
>    }
>    ```
>
> 4. **最佳实践**：
>    - 保持临界区代码简单，减少 panic 可能
>    - 使用 `catch_unwind` 捕获可能的 panic
>    - 对于重要数据，优先传播错误而非忽略
>
> **在 fd 这类 CLI 工具中**：单个文件处理失败不应该中毒整个搜索，所以通常选择忽略中毒或使用 Channel 避免共享可变状态。

**为什么这个回答出彩？**
1. ✅ 解释了中毒的触发条件和设计目的
2. ✅ 给出了多种处理策略
3. ✅ 提到了最新的 API（clear_poison）
4. ✅ 联系实际应用场景

---

## 9. 【化骨绵掌】

### 卡片1：什么是共享所有权？ 🤝

**一句话：** 多个变量同时"拥有"同一份数据，数据在最后一个所有者离开时释放。

**举例：**
```rust
// 单一所有权：只有一个所有者
let s1 = String::from("hello");
let s2 = s1; // s1 失效

// 共享所有权：多个所有者
let s1 = Arc::new(String::from("hello"));
let s2 = Arc::clone(&s1); // s1 和 s2 都有效
```

**应用：** fd 的多个工作线程需要共享同一份搜索配置，共享所有权是唯一方案。

---

### 卡片2：Arc 基础 🔢

**一句话：** `Arc<T>` = Atomic Reference Counted，通过原子计数实现线程安全的共享所有权。

**举例：**
```rust
let data = Arc::new(vec![1, 2, 3]);
let data2 = Arc::clone(&data); // 引用计数 +1

thread::spawn(move || {
    println!("{:?}", data2); // 安全访问
}); // 线程结束，引用计数 -1
```

**应用：** `Arc::clone()` 只增加计数（几纳秒），不复制数据，非常高效。

---

### 卡片3：引用计数原理 📊

**一句话：** 每次 clone 计数 +1，每次 drop 计数 -1，归零时释放数据。

**举例：**
```rust
let a = Arc::new(5);      // count = 1
let b = Arc::clone(&a);   // count = 2
let c = Arc::clone(&a);   // count = 3
drop(b);                   // count = 2
drop(c);                   // count = 1
drop(a);                   // count = 0，数据释放
```

**应用：** 理解计数机制能帮助你避免内存泄漏（如循环引用）。

---

### 卡片4：Mutex 基础 🔐

**一句话：** `Mutex<T>` = Mutual Exclusion，互斥锁，同一时刻只允许一个线程访问数据。

**举例：**
```rust
let mutex = Mutex::new(0);

{
    let mut guard = mutex.lock().unwrap();
    *guard += 1;
} // guard 离开作用域，锁自动释放
```

**应用：** Mutex 是保护共享可变数据的标准方式，Rust 编译器强制你使用它。

---

### 卡片5：MutexGuard RAII 🛡️

**一句话：** `lock()` 返回 `MutexGuard`，它在离开作用域时自动释放锁。

**举例：**
```rust
fn safe_update(mutex: &Mutex<i32>) {
    let mut guard = mutex.lock().unwrap();
    *guard += 1;
    // 无论如何退出函数，guard 都会 drop，锁都会释放
}
```

**应用：** RAII 模式消除了忘记释放锁的可能，这是 C/C++ 中常见的 bug 来源。

---

### 卡片6：Arc<Mutex<T>> 组合 🔗

**一句话：** `Arc` 负责跨线程共享，`Mutex` 负责保护修改，组合使用是标准模式。

**举例：**
```rust
let counter = Arc::new(Mutex::new(0));

let c = Arc::clone(&counter);
thread::spawn(move || {
    *c.lock().unwrap() += 1;
});
```

**应用：** fd 统计匹配文件数量时，如果不用 Channel，就需要 `Arc<Mutex<usize>>`。

---

### 卡片7：RwLock 读写分离 📖

**一句话：** `RwLock<T>` 允许多个读者并发，或单个写者独占，适合读多写少场景。

**举例：**
```rust
let lock = RwLock::new(vec![1, 2, 3]);

// 多个读者可以同时读
let r1 = lock.read().unwrap();
let r2 = lock.read().unwrap();

// 写者需要等待所有读者完成
drop(r1); drop(r2);
let mut w = lock.write().unwrap();
```

**应用：** 配置数据通常读多写少，`Arc<RwLock<Config>>` 比 `Arc<Mutex<Config>>` 更高效。

---

### 卡片8：Mutex 中毒 ☠️

**一句话：** 线程 panic 时持有锁，Mutex 会被标记为"中毒"，保护可能不一致的数据。

**举例：**
```rust
match mutex.lock() {
    Ok(guard) => { /* 正常使用 */ }
    Err(poisoned) => {
        // 选择1：恢复数据
        let guard = poisoned.into_inner();
        // 选择2：传播错误
        return Err("mutex poisoned");
    }
}
```

**应用：** 中毒是 Rust 的安全网，但 fd 更多用 Channel 避免这种情况。

---

### 卡片9：死锁预防 💀

**一句话：** 多个线程以不同顺序获取多个锁会导致死锁，解决方法是固定锁顺序。

**举例：**
```rust
// 死锁示例：
// 线程1：lock(A) → lock(B)
// 线程2：lock(B) → lock(A)

// 解决：所有线程都先 A 后 B
let _a = lock_a.lock().unwrap();
let _b = lock_b.lock().unwrap();
```

**应用：** fd 通过使用 Channel 代替共享状态，从设计上避免了死锁风险。

---

### 卡片10：fd 源码应用总结 🎯

**一句话：** fd 用 `Arc<Config>` 共享只读配置，用 Channel 传递结果，避免 Mutex 竞争。

**架构：**
```
┌─────────┐
│ 主线程   │ Arc<Config>
└────┬────┘     ↓
     │    ┌─────────────────────┐
     │    │      工作线程池       │
     │    │ Worker1 Worker2 ... │
     │    └──────────┬──────────┘
     │               │ Channel
     └───────────────┘
          结果收集
```

**应用：** 理解这个架构是读懂 fd 源码 `walk.rs` 的关键。

---

## 10. 【一句话总结】

**Arc 通过原子引用计数实现线程安全的共享所有权，Mutex 通过互斥锁保护共享可变数据，二者组合 `Arc<Mutex<T>>` 是 Rust 并发编程的核心模式，fd 使用 `Arc<Config>` 在多个工作线程间共享搜索配置，实现高效的并行文件搜索。**

---

## 附录

### 学习检查清单

- [ ] 能用 `Arc::new()` 创建共享数据
- [ ] 理解 `Arc::clone()` 只增加引用计数
- [ ] 能用 `Mutex::new()` 创建互斥锁
- [ ] 掌握 `lock().unwrap()` 获取锁
- [ ] 理解 `MutexGuard` 的 RAII 模式
- [ ] 能正确使用 `Arc<Mutex<T>>` 组合
- [ ] 了解 `RwLock` 的使用场景
- [ ] 知道 Mutex 中毒的处理方式
- [ ] 理解死锁的成因和预防
- [ ] 理解 fd 的配置共享架构

### 下一步学习

1. **Channel 消息传递**：线程间通信的另一种方式
2. **原子类型**：AtomicUsize 等无锁数据类型
3. **crossbeam crate**：更强大的并发原语
4. **fd 源码 walk.rs**：实际的并行遍历实现

### 快速参考

```rust
// Arc 基础
let arc = Arc::new(value);
let clone = Arc::clone(&arc);
let count = Arc::strong_count(&arc);

// Mutex 基础
let mutex = Mutex::new(value);
let guard = mutex.lock().unwrap();
let guard = mutex.try_lock().ok();

// RwLock 基础
let lock = RwLock::new(value);
let read = lock.read().unwrap();
let write = lock.write().unwrap();

// 组合模式
let shared = Arc::new(Mutex::new(value));
let clone = Arc::clone(&shared);
thread::spawn(move || {
    let mut guard = clone.lock().unwrap();
    *guard = new_value;
});

// 处理中毒
let guard = mutex.lock().unwrap_or_else(|e| e.into_inner());
```

### 参考资源

- [Rust Book - Shared-State Concurrency](https://doc.rust-lang.org/book/ch16-03-shared-state.html)
- [std::sync::Arc 文档](https://doc.rust-lang.org/std/sync/struct.Arc.html)
- [std::sync::Mutex 文档](https://doc.rust-lang.org/std/sync/struct.Mutex.html)
- [fd 源码 - config.rs](https://github.com/sharkdp/fd/blob/master/src/config.rs)
- [Rustonomicon - Send and Sync](https://doc.rust-lang.org/nomicon/send-and-sync.html)
