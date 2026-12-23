**语言基础 · v0.2.0**

# 05 变量和基本类型

## 如何让值、变量与输出格式对应？

int 表示整数，double 保存双精度浮点数，char 表示字符，bool 保存真假。等号右侧先求值，再把结果交给左侧变量。

这里用 7.0 和 2.0 明确要求浮点运算。条件表达式 n > 0 产生布尔结果。格式串中的 %d、%f、%c 依次接收整数、浮点数和字符。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int n = 7;
        double average = 7.0 / 2.0;
        char grade = 'A';
        bool ok = n > 0;
        if (ok) {
            printf("%d %f %c", n, average, grade);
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
7 3.5 A
~~~

## 动手验证

把 n 改成 0，输出应为空。再只把条件改成 n >= 0，观察 average 是否跟着 n 变化，并说明原因。

**参考**　[docs/LEMON_LANGUAGE_SPEC.md](https://github.com/yananlemon/LemonC/blob/v0.2.0/docs/LEMON_LANGUAGE_SPEC.md)

---

[04 保存并重复执行字节码](https://github.com/yananlemon/LemonC/wiki/04-Build) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [06 表达式与优先级](https://github.com/yananlemon/LemonC/wiki/06-Expressions)
