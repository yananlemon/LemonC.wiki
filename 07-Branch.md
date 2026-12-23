**语言基础 · v0.2.0**

# 07 分支与短路求值

## 为什么除数为零却没有报错？

逻辑与从左到右求值。左侧已经为假时，整个条件必然为假，因此右侧除法不执行。这条规则常用于先检查下标、再访问数组。

n 为 0 走 else。n 为 3 时右侧得到 4 > 2，进入第一个分支。n 为 6 时虽然能做除法，但 2 > 2 为假。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int n = 0;
        if (n != 0 && 12 / n > 2) {
            printf("large");
        } else {
            printf("skip");
        }
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期输出

~~~text
skip
~~~

## 动手验证

分别测试 0、3、6。记下进入右半个条件的两组输入，区分左侧失败和右侧失败。

**参考**　[docs/BACKPATCHING_CONTROL_FLOW.md](https://github.com/yananlemon/LemonC/blob/v0.2.0/docs/BACKPATCHING_CONTROL_FLOW.md)

---

[06 表达式与优先级](https://github.com/yananlemon/LemonC/wiki/06-Expressions) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [08 循环、跳转与变量作用域](https://github.com/yananlemon/LemonC/wiki/08-Loops)
