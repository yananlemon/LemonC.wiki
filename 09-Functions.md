**语言基础 · v0.2.0**

# 09 函数、参数与返回值

## 调用结束后结果去了哪里？

把调用拆成三步。计算实参 a，进入 twice 并让形参 x 接收值，最后把返回结果赋给 b。调用者保留自己的局部变量。

把 x + x 写成 x * 2，输出应保持不变。再把调用改成 twice(twice(a))，内层先返回 12，外层再返回 24。

## Lab.lemon

~~~lemon
class Lab {
    int twice(int x) {
        return x + x;
    }
    void main() {
        int a = 6;
        int b = twice(a);
        printf("%d %d", a, b);
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期输出

~~~text
6 12
~~~

## 动手验证

给 twice 增加一行打印 x 的语句，观察嵌套调用的先后次序。第 30 章会从指令层解释这个过程。

**参考**　[src/main/java/site/ilemon/vm/RuntimeStack.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/vm/RuntimeStack.java)

---

[08 循环、跳转与变量作用域](https://github.com/yananlemon/LemonC/wiki/08-Loops) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [10 字符串、字符和混合输入](https://github.com/yananlemon/LemonC/wiki/10-Text)
