**Lemon Studio · v0.2.0**

# 19 从报错回到编辑器

## 如何利用行列号缩小排查范围？

在完整 Studio 中粘贴示例，停笔等待实时检查。先定位第一个错误，再看赋值号左边的声明和右边表达式类型。下方是原生 CLI 的诊断，Studio 文案可能不同。

false 属于 bool，左边要求 int。若变量表示开关，把类型改成 bool；若变量表示数量，改用整数初值。两种改法表达的意图不同。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int n = false;
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期错误（原生版，行号对应上面的代码）

~~~text
lemon: SEMANTIC ERROR 3:17 expected int, got bool
~~~

## 动手验证

按数量语义修复，再加一条打印 n 的语句。检查波浪线消失后再按 F5，确认结果为 0。

**参考**　[src/main/java/site/ilemon/semantic/SemanticVisitor.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/semantic/SemanticVisitor.java)

---

[18 回放递归调用](https://github.com/yananlemon/LemonC/wiki/18-Replay) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [20 词法分析与最长匹配](https://github.com/yananlemon/LemonC/wiki/20-Lexer)
