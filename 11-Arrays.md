**语言基础 · v0.2.0**

# 11 一维数组和动态长度

## 最后一个合法下标是多少？

数组长度来自运行时变量 n。长度为 4 时，合法下标为 0 到 3。最后一次循环写入 3 乘 3，然后更新到 4，条件失败。

将填写和打印放在同一轮循环中，可以定位是哪个位置先出错。若需要倒序输出，应先填完整个数组，再从 length 减一开始读。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int n = 4;
        int a[n];
        for (int i = 0; i < a.length; i++) {
            a[i] = i * i;
            printf("%d\n", a[i]);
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
0
1
4
9
~~~

## 动手验证

把长度改成 5，新增一行 16。再把小于改成小于等于，观察多执行的一轮为什么越界。

**参考**　[src/main/java/site/ilemon/vm/VmArray.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/vm/VmArray.java)

---

[10 字符串、字符和混合输入](https://github.com/yananlemon/LemonC/wiki/10-Text) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [12 二维数组与行列遍历](https://github.com/yananlemon/LemonC/wiki/12-Matrix)
