# LemonC 学习指南

**适用版本 [v0.2.0](https://github.com/yananlemon/LemonC/releases/tag/v0.2.0) · Windows x64**　[English README](https://github.com/yananlemon/LemonC/blob/v0.2.0/README.md) · [中文说明](https://github.com/yananlemon/LemonC/blob/v0.2.0/README.zh-CN.md)

Lemon 是一门静态类型的类 C 语言。想看程序怎样执行，可以从 Studio 入手。想了解编译器怎样编译自己，可以沿着下面的源码路线读下去。

## 先选一个入口

| 我想做什么 | 下载或阅读 | 第一步 |
| --- | --- | --- |
| 看递归调用和栈帧 | [完整 Studio](https://github.com/yananlemon/LemonC/releases/download/v0.2.0/LemonStudio-win64.zip) | 完整解压，启动 `LemonStudio.exe`，打开 `Orbit.lemon` |
| 在终端运行程序 | [原生 CLI](https://github.com/yananlemon/LemonC/releases/download/v0.2.0/LemonCLI-win64.zip) | 解压后在 `lemon.exe` 所在目录打开 PowerShell |
| 不带 Java 的桌面运行环境 | [原生 Studio](https://github.com/yananlemon/LemonC/releases/download/v0.2.0/LemonStudioNative-win64.zip) | 需要 JVM 对照和执行回放时请选择完整版 |
| 从源码构建 | [构建指南](https://github.com/yananlemon/LemonC/blob/v0.2.0/README.zh-CN.md) | 在项目根目录运行 `mvn package` |

## 第一课 · 用循环计算平方数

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

## 第二课 · 跟踪一次递归返回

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