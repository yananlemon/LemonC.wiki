**Lemon Studio · v0.2.0**

# 18 回放递归调用

## fib(3) 返回 2 后谁接着执行？

运行完成后拖动执行回放滑块。先找到 i 为 3 的最后一轮，再找到其内部的 fib(4)。此前几轮也调用过 fib(3)，只看函数名容易认错。

在调用栈中确认父调用是 fib(4)。子调用返回 2，父调用仍需加上 fib(2) 的 1。回到 main 后才把 3 写入 values[3]。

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

## 最后一轮的调用树

~~~mermaid
flowchart TD
A["fib(4) = 3"] --> B["fib(3) = 2"]
A --> C["fib(2) = 1"]
B --> D["fib(2) = 1"]
B --> E["fib(1) = 1"]
~~~

![递归回放](https://raw.githubusercontent.com/yananlemon/LemonC/v0.2.0/docs/assets/studio.gif)

## 动手验证

从最后一帧向前拖，找出 values[3] 被写入前后两帧。记录当时栈顶函数与输出区的差别。

**参考**　[studio-native/Orbit.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Orbit.lemon)

---

[17 断点与单步执行](https://github.com/yananlemon/LemonC/wiki/17-Breakpoints) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [19 从报错回到编辑器](https://github.com/yananlemon/LemonC/wiki/19-Diagnostics)
