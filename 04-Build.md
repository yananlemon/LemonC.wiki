**快速入门 · v0.2.0**

# 04 保存并重复执行字节码

## 修改源文件会改变已编译的结果吗？

把 Lab.lemon 保存到 CLI 目录。run 适合快速试验，build 将结果保存在磁盘上，exec 读取已经生成的文件。

先按下方命令运行，再把源码中的 6 改成 9。命令行重新 run 得到 9 和 18，直接 exec 旧文件仍得到 6 和 12。build 会拒绝覆盖已有文件，请更换输出名。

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

## PowerShell 操作

~~~powershell
.\lemon.exe build Lab.lemon Lab.lbc
.\lemon.exe exec Lab.lbc
~~~

## 动手验证

把新版本保存为 Lab2.lbc，分别执行两个版本。解释为什么运行旧文件时不用再次读取源代码。

**参考**　[native-vm/main.cpp](https://github.com/yananlemon/LemonC/blob/v0.2.0/native-vm/main.cpp)

---

[03 运行第一个程序](https://github.com/yananlemon/LemonC/wiki/03-Hello) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [05 变量和基本类型](https://github.com/yananlemon/LemonC/wiki/05-Types)
