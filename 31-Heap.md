**LemonVM · v0.2.0**

# 31 数组对象与边界检查

## 长度为 2 的数组为什么拒绝下标 2？

分配数组后只有下标 0 和 1。运行时访问必须同时满足下标非负和小于长度。检查诊断，区分数组长度、访问下标和 LBC 行号。

将赋值改到 a[1]，再打印该元素。运行成功后把下标改为从 readInt 读取，分别用 0、1、2 测试。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int a[2];
        a[2] = 7;
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期错误（原生版，行号对应上面的代码）

~~~text
lemon: LBC line 7: Index 2 outside length 2
~~~

## 动手验证

为长度 n 设计最小边界集合。包含 -1、0、n-1、n；当 n 为 0 时没有合法位置。

**参考**　[src/main/java/site/ilemon/vm/VmArray.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/vm/VmArray.java)

---

[30 栈帧与函数返回](https://github.com/yananlemon/LemonC/wiki/30-Frames) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [32 定位运行期除零](https://github.com/yananlemon/LemonC/wiki/32-Runtime)
