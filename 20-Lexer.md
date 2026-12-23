**编译原理 · v0.2.0**

# 20 词法分析与最长匹配

## 加号后紧跟等号时要读几个字符？

观察 total += 2 这一行。标识符、复合赋值符、整数和分号构成四个记号。词法器在看到加号时需要查看后续字符，区分加法、自增和复合赋值。

在源码里搜索处理加号的分支，再到 TokenKind 定义中对照种类。记号保留的位置信息能帮助后续阶段把诊断指回源代码。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int total = 8;
        total += 2;
        printf("%d", total);
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期输出

~~~text
10
~~~

## 动手验证

把 += 改成 + =。两个字符中间出现空格，无法再组成同一个复合赋值符。记录最早报告错误的位置。

**参考**　[src/main/java/site/ilemon/lexer/Lexer.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/lexer/Lexer.java)

---

[19 从报错回到编辑器](https://github.com/yananlemon/LemonC/wiki/19-Diagnostics) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [21 递归下降与表达式结构](https://github.com/yananlemon/LemonC/wiki/21-Parser)
