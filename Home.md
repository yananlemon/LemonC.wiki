# LemonC 学习指南

**适用版本 [v0.2.0](https://github.com/yananlemon/LemonC/releases/tag/v0.2.0) · Windows x64**　[English README](https://github.com/yananlemon/LemonC/blob/v0.2.0/README.md) · [中文说明](https://github.com/yananlemon/LemonC/blob/v0.2.0/README.zh-CN.md)

Lemon 是一门静态类型的类 C 语言。想看程序怎样执行，可以从 Studio 入手。想了解编译器怎样编译自己，可以沿着下面的源码路线读下去。

## 三条学习路线

- **第一次写程序**　[02 选择与安装 Windows 版本](https://github.com/yananlemon/LemonC/wiki/02-Install) → [03 运行第一个程序](https://github.com/yananlemon/LemonC/wiki/03-Hello) → [11 一维数组和动态长度](https://github.com/yananlemon/LemonC/wiki/11-Arrays) → [37 实战一：插入排序](https://github.com/yananlemon/LemonC/wiki/37-Sort)
- **想看程序怎样执行**　[15 选择运行引擎](https://github.com/yananlemon/LemonC/wiki/15-Studio) → [17 断点与单步执行](https://github.com/yananlemon/LemonC/wiki/17-Breakpoints) → [18 回放递归调用](https://github.com/yananlemon/LemonC/wiki/18-Replay) → [30 栈帧与函数返回](https://github.com/yananlemon/LemonC/wiki/30-Frames)
- **研究编译器自举**　[20 词法分析与最长匹配](https://github.com/yananlemon/LemonC/wiki/20-Lexer) → [23 从表达式拆到中间表示](https://github.com/yananlemon/LemonC/wiki/23-IR) → [28 阅读 LBC 文本字节码](https://github.com/yananlemon/LemonC/wiki/28-Format) → [33 自举的起点](https://github.com/yananlemon/LemonC/wiki/33-Seed)

## 先选一个入口

| 我想做什么 | 下载或阅读 | 第一步 |
| --- | --- | --- |
| 看递归调用和栈帧 | [完整 Studio](https://github.com/yananlemon/LemonC/releases/download/v0.2.0/LemonStudio-win64.zip) | 完整解压，启动 `LemonStudio.exe`，打开 `Orbit.lemon` |
| 在终端运行程序 | [原生 CLI](https://github.com/yananlemon/LemonC/releases/download/v0.2.0/LemonCLI-win64.zip) | 解压后在 `lemon.exe` 所在目录打开 PowerShell |
| 不带 Java 的桌面运行环境 | [原生 Studio](https://github.com/yananlemon/LemonC/releases/download/v0.2.0/LemonStudioNative-win64.zip) | 需要 JVM 对照和执行回放时请选择完整版 |
| 从源码构建 | [构建指南](https://github.com/yananlemon/LemonC/blob/v0.2.0/README.zh-CN.md) | 在项目根目录运行 `mvn package` |

## 首页实验 A · 用循环计算平方数

新建纯文本文件 `Squares.lemon`，放到 `lemon.exe` 旁边。保留同目录的 `front.lbc` 和 `back.lbc`。

~~~lemon
class Squares {
    void main() {
        int values[4];
        for (int i = 0; i < values.length; i++) {
            values[i] = i * i;
            printf("%d\n", values[i]);
        }
    }
}
~~~

在 PowerShell 中运行：

~~~powershell
.\lemon.exe run .\Squares.lemon
~~~

预期输出：

~~~text
0
1
4
9
~~~

数组有 4 个元素，下标从 0 到 3。最后一次执行循环体时，`i` 是 3，所以最后一行是 9。

**动手试试**　把数组长度改为 5。循环条件使用了 `values.length`，因此无需修改循环，最后一行会变成 16。再把打印语句移到循环外，看看编译器怎样报告变量 `i` 超出作用域。原生运行器只应执行可信程序。

## 首页实验 B · 跟踪一次递归返回

在完整版 Studio 中打开 [Orbit.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Orbit.lemon)，编译运行。预期结果是 `count=20, fib=3`。

![Studio 中的递归与执行回放](https://raw.githubusercontent.com/yananlemon/LemonC/v0.2.0/docs/assets/studio.gif)

1. 找到 `count = (2 + 3) * 4`。在语法树中观察加法表达式怎样成为乘法的左操作数。
2. 把时间轴移到最后一轮循环。此时 `i = 3`，程序要把 `fib(4)` 的结果存进 `values[3]`。
3. 跟踪 `fib(4)` 调用的 `fib(3)`。后者返回 2 时，控制权回到 `fib(4)`，它还要加上 `fib(2)` 返回的 1。

**为什么会得到 3？** 这个示例规定 `n < 3` 时返回 1。四轮循环结束后，数组依次保存 1、1、2、3。

## 继续学习

| 主题 | 练习与参考 |
| --- | --- |
| 标准输入与排序 | 运行 [InputSort.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/InputSort.lemon)，输入 `5 9 3 7 1 4`。首个 5 是长度，排序结果应为 `1 3 4 7 9`。 |
| 二维数组与结构体 | 比较 [Matrix.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Matrix.lemon) 和 [Students.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Students.lemon) 如何组织数据。 |
| 语言规则 | 查阅[语言规范](https://github.com/yananlemon/LemonC/blob/v0.2.0/docs/LEMON_LANGUAGE_SPEC.md)和[能力说明](https://github.com/yananlemon/LemonC/blob/v0.2.0/docs/LEMON_CAPABILITIES.md)。 |
| 编译原理 | 从[编译器架构](https://github.com/yananlemon/LemonC/blob/v0.2.0/docs/ARCHITECTURE.md)读到[控制流回填](https://github.com/yananlemon/LemonC/blob/v0.2.0/docs/BACKPATCHING_CONTROL_FLOW.md)，跟踪条件分支的跳转目标。 |
| 自举 | Java 编译器支持 JVM 和 LemonVM。用 Lemon 编写的编译器输出 LemonVM 字节码。对照[原生运行时说明](https://github.com/yananlemon/LemonC/blob/v0.2.0/native-vm/README.md)和[验证脚本](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/verify-toolchain.ps1)，检查连续两代编译结果是否一致。 |

遇到问题时，请在 [Issues](https://github.com/yananlemon/LemonC/issues) 中附上版本、运行方式、最小示例、预期输出和实际报错。

## 全部 40 章

### 快速入门

- [01 从源码到运行结果](https://github.com/yananlemon/LemonC/wiki/01-Start)
- [02 选择与安装 Windows 版本](https://github.com/yananlemon/LemonC/wiki/02-Install)
- [03 运行第一个程序](https://github.com/yananlemon/LemonC/wiki/03-Hello)
- [04 保存并重复执行字节码](https://github.com/yananlemon/LemonC/wiki/04-Build)

### 语言基础

- [05 变量和基本类型](https://github.com/yananlemon/LemonC/wiki/05-Types)
- [06 表达式与优先级](https://github.com/yananlemon/LemonC/wiki/06-Expressions)
- [07 分支与短路求值](https://github.com/yananlemon/LemonC/wiki/07-Branch)
- [08 循环、跳转与变量作用域](https://github.com/yananlemon/LemonC/wiki/08-Loops)
- [09 函数、参数与返回值](https://github.com/yananlemon/LemonC/wiki/09-Functions)
- [10 字符串、字符和混合输入](https://github.com/yananlemon/LemonC/wiki/10-Text)
- [11 一维数组和动态长度](https://github.com/yananlemon/LemonC/wiki/11-Arrays)
- [12 二维数组与行列遍历](https://github.com/yananlemon/LemonC/wiki/12-Matrix)
- [13 结构体与字段修改](https://github.com/yananlemon/LemonC/wiki/13-Records)
- [14 枚举与状态判断](https://github.com/yananlemon/LemonC/wiki/14-Enums)

### Lemon Studio

- [15 选择运行引擎](https://github.com/yananlemon/LemonC/wiki/15-Studio)
- [16 从语法树定位源码](https://github.com/yananlemon/LemonC/wiki/16-Trees)
- [17 断点与单步执行](https://github.com/yananlemon/LemonC/wiki/17-Breakpoints)
- [18 回放递归调用](https://github.com/yananlemon/LemonC/wiki/18-Replay)
- [19 从报错回到编辑器](https://github.com/yananlemon/LemonC/wiki/19-Diagnostics)

### 编译原理

- [20 词法分析与最长匹配](https://github.com/yananlemon/LemonC/wiki/20-Lexer)
- [21 递归下降与表达式结构](https://github.com/yananlemon/LemonC/wiki/21-Parser)
- [22 类型检查与错误阶段](https://github.com/yananlemon/LemonC/wiki/22-Semantic)
- [23 从表达式拆到中间表示](https://github.com/yananlemon/LemonC/wiki/23-IR)
- [24 基本块与控制流图](https://github.com/yananlemon/LemonC/wiki/24-Blocks)
- [25 回填与短路分支](https://github.com/yananlemon/LemonC/wiki/25-Patch)
- [26 检查中间表示的结构](https://github.com/yananlemon/LemonC/wiki/26-Verify)
- [27 比较 JVM 和 LemonVM 后端](https://github.com/yananlemon/LemonC/wiki/27-Backends)

### LemonVM

- [28 阅读 LBC 文本字节码](https://github.com/yananlemon/LemonC/wiki/28-Format)
- [29 跟踪一条算术指令](https://github.com/yananlemon/LemonC/wiki/29-Opcodes)
- [30 栈帧与函数返回](https://github.com/yananlemon/LemonC/wiki/30-Frames)
- [31 数组对象与边界检查](https://github.com/yananlemon/LemonC/wiki/31-Heap)
- [32 定位运行期除零](https://github.com/yananlemon/LemonC/wiki/32-Runtime)

### 自举实验

- [33 自举的起点](https://github.com/yananlemon/LemonC/wiki/33-Seed)
- [34 用 Lemon 构建前端](https://github.com/yananlemon/LemonC/wiki/34-Front)
- [35 构建后端并替换种子](https://github.com/yananlemon/LemonC/wiki/35-Back)
- [36 验证两代自举](https://github.com/yananlemon/LemonC/wiki/36-Bootstrap)

### 综合实战

- [37 实战一：插入排序](https://github.com/yananlemon/LemonC/wiki/37-Sort)
- [38 实战二：统计最高值出现次数](https://github.com/yananlemon/LemonC/wiki/38-Stats)

### 开发与贡献

- [39 建立可重复的开发环境](https://github.com/yananlemon/LemonC/wiki/39-Tests)
- [40 提交一个可复现的问题](https://github.com/yananlemon/LemonC/wiki/40-Contribute)
