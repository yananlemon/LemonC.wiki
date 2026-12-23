**Lemon Studio · v0.2.0**

# 15 选择运行引擎

## 为什么两台电脑按 F5 看到的面板不一样？

完整 Studio 的 F5 走 Java 工具链，可观察图形和回放。配好原生工具链后用 F7 跑 C++ LemonVM。精简版 F5 直接原生运行，不提供完整调试视图。

打开 Orbit.lemon，在完整版按 F5，记录最后一行。再用原生引擎运行同一份编辑器内容。先对照输出，再比较两个界面能观察的状态。

## Orbit.lemon

~~~lemon
class Orbit {
    int fib(int n) {
        if (n < 3) {
            return 1;
        } else {
            return fib(n - 1) + fib(n - 2);
        }
    }

    void main() {
        int count;
        int values[4];
        int i;
        count = (2 + 3) * 4;
        for (i = 0; i < 4; i++) {
            values[i] = fib(i + 1);
        }
        printf("count=%d, fib=%d\n", count, values[3]);
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Orbit.lemon
~~~

预期输出

~~~text
count=20, fib=3
~~~

## 动手验证

把乘数 4 改为 5。count 应为 25，递归结果仍为 3。若编辑器处于运行状态，用 Shift+F5 停止后再改。

**参考**　[studio-native/README.md](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/README.md)

---

[14 枚举与状态判断](https://github.com/yananlemon/LemonC/wiki/14-Enums) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [16 从语法树定位源码](https://github.com/yananlemon/LemonC/wiki/16-Trees)
