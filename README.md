# Nim 编程语言 Hello World 演示

## 简介

本项目展示 Nim 编程语言的最基础用法，通过经典的 Hello World 程序，帮助你快速了解 Nim 的基本语法和程序结构。

## 基本原理

Nim 是一种编译型语言，语法简洁优雅，融合了 Python 的易用性和 C 的高性能。

## 启动和使用

### 环境要求

- Nim 编译器 (nim >= 2.0)
- 可以通过以下方式安装：

```bash
# macOS
brew install nim

# Linux
sudo apt install nim

# Windows
# 下载安装包: https://nim-lang.org/install_windows.html
```

### 运行命令

```bash
# 编译并运行
nim c -r hello.nim

# 或者使用 run 命令直接运行
nim run hello.nim

# 编译为 C 代码查看（了解 Nim 如何编译）
nim c --compileOnly hello.nim
```

## 教程

### 什么是 Nim？

Nim 是一种静态类型、编译型语言，设计目标是：

1. **高性能** - 编译为优化的 C/C++/JS 代码
2. **简洁** - 语法像 Python，易读易写
3. **强大** - 支持元编程、并发、内存管理

### 第一个 Nim 程序

打开 `hello.nim`，内容如下：

```nim
# 这是注释
echo "Hello, World!"
```

核心要点：
- `#` 开头是注释
- `echo` 是打印输出的关键字（类似 Python 的 print）
- 不需要分号，语句换行结束

### 基本程序结构

Nim 程序的基本结构：

```nim
# 入口点不需要 main 函数
# 文件顶部直接写代码，从上往下执行

echo "第一行"
echo "第二行"
```

### 变量声明

Nim 支持多种变量声明方式：

```nim
# 静态类型声明
var x: int = 10
let y: string = "hello"  # let 声明不可变变量
const z: int = 100       # const 编译时常量

# 类型推断（推荐）
var name = "Nim"         # 自动推断为 string
var count = 42            # 自动推断为 int

# 使用下划线忽略返回值
discard someFunction()
```

### 字符串输出

Nim 的 `echo` 支持多种输出方式：

```nim
# 基本输出
echo "Hello"

# 多个参数（自动加空格）
echo "Hello", " ", "World"

# 字符串插值（需要启用 experimental 特性）
echo "Hello $1" % ["Nim"]

# 使用 $ 变量名
let name = "Nim"
echo "Hello $name"
```

## 关键代码详解

```nim
echo "Hello, World!"
```

这一行代码做了：
1. `echo` - Nim 的输出函数，类似于其他语言的 print/println
2. `"Hello, World!"` - 字符串字面量，用双引号包裹

Nim 的 `echo` 非常智能，会自动在参数之间添加空格，并在末尾换行。

## 总结

本 demo 展示了 Nim 的最基础语法：
- 注释使用 `#`
- 输出使用 `echo`
- 不需要分号
- 变量使用 `var`/`let`/`const` 声明

下一章我们将学习 Nim 的函数定义。
