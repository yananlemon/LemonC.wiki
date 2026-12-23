**语言基础 · v0.2.0**

# 08 循环、跳转与变量作用域

## 为什么循环内外可以各有一个 i？

初始化声明的 i 在条件、循环体和更新表达式中可见，循环结束后就离开作用域。后面的声明创建了另一个变量。

i 为 2 时 continue 直接进入更新步骤，i 为 5 时 break 离开循环。实际累加的是 0、1、3、4，得到 8。循环外打印的是新变量 42。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int sum = 0;
        for (int i = 0; i < 6; i++) {
            if (i == 2) { continue; }
            if (i == 5) { break; }
            sum += i;
        }
        int i = 42;
        printf("%d %d", sum, i);
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期输出

~~~text
8 42
~~~

## 动手验证

单独删除 int i = 42 这一行，检查编译器是否报告未声明变量。恢复后尝试在外面再包一层使用 j 的循环。

**参考**　[studio-native/Orbit.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Orbit.lemon)

---

[07 分支与短路求值](https://github.com/yananlemon/LemonC/wiki/07-Branch) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [09 函数、参数与返回值](https://github.com/yananlemon/LemonC/wiki/09-Functions)
