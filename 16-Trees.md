**Lemon Studio · v0.2.0**

# 16 从语法树定位源码

## 怎样从图上找到决定运算次序的节点？

完整版按 F5，找到两个变量的初始化表达式。在语法树里单击节点定位源码，双击有子节点的节点深入，滚轮缩放，拖动画布平移。

从变量 a 的表达式根部向下看，先找乘法，再定位左侧加法。对 b 做同样操作。若当前视图已经显示折叠后的常量，切回原始语法树或换用输入变量。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int a = (2 + 3) * 4;
        int b = 2 + 3 * 4;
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
20 14
~~~

## 动手验证

把常量 2 换成一个用 readInt 读取的变量，输入 2。对比树形变化和输出变化，区分结构与结果。

**参考**　[studio-native/Graph.h](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Graph.h)

---

[15 选择运行引擎](https://github.com/yananlemon/LemonC/wiki/15-Studio) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [17 断点与单步执行](https://github.com/yananlemon/LemonC/wiki/17-Breakpoints)
