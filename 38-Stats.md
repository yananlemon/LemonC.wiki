**综合实战 · v0.2.0**

# 38 实战二：统计最高值出现次数

## 全是负数时怎样找到真正的最大值？

先保证 n 为正，再用第一个实际数据初始化 best 和次数。后面只读取 n-1 个数。更大的数会清空旧纪录，相等的数只增加计数。

对示例输入，初始最大值为 -8。读到 -3 后替换，-5 不改变结果，第二个 -3 让次数变成 2。整个算法只保存固定数量的变量。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int n = readInt();
        if (n <= 0) {
            printf("empty");
            return;
        }
        int best = readInt();
        int wins = 1;
        for (int i = 1; i < n; i++) {
            int x = readInt();
            if (x > best) {
                best = x;
                wins = 1;
            } else if (x == best) {
                wins++;
            }
        }
        printf("max=%d count=%d", best, wins);
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

标准输入

~~~text
5 -8 -3 -5 -3 -7
~~~

预期输出

~~~text
max=-3 count=2
~~~

## 动手验证

输入 0 应返回 empty；输入 1 -4 应返回 max=-4 count=1；输入 4 3 3 8 8 应得到 max=8 count=2。扩展为同时记录第一次取得最大值的位置。

**参考**　[studio-native/InputSort.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/InputSort.lemon)

---

[37 实战一：插入排序](https://github.com/yananlemon/LemonC/wiki/37-Sort) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [39 建立可重复的开发环境](https://github.com/yananlemon/LemonC/wiki/39-Tests)
