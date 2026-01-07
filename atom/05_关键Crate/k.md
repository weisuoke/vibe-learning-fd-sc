# 05_关键Crate 知识点列表

> Layer 5: fd 依赖的关键第三方库

## 知识点清单

| 编号 | 知识点 | 状态 | 说明 |
|------|--------|------|------|
| 01 | clap命令行解析 | ✅ 完成 | 命令行参数定义与解析 |
| 02 | regex正则表达式 | ✅ 完成 | 高性能正则匹配 |
| 03 | ignore文件过滤 | ✅ 完成 | gitignore 规则与并行遍历 |
| 04 | walkdir目录遍历 | ✅ 完成 | 递归目录遍历 |
| 05 | crossbeam并发原语 | 待编写 | 高级并发数据结构 |

## 学习依赖

```
Layer 4 (并发与系统)
    ↓
01_clap → 02_regex → 03_ignore → 04_walkdir → 05_crossbeam
    ↓
Layer 6 (fd源码)
```

## fd 源码关联

- **clap**: fd 的 CLI 接口定义，所有命令行参数
- **regex**: 文件名模式匹配的核心引擎
- **ignore**: 目录遍历 + gitignore 规则处理
- **walkdir**: ignore 的底层依赖
- **crossbeam**: 并行遍历的通道实现
