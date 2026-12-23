**Lemon Studio · v0.2.0**

# 17 断点与单步执行

## 累加器在哪一步从 7 变为 18？

用完整版打开 Matrix.lemon，把光标放到 total += a[i][j] 所在行，按 F9 设置断点，再按 F5。暂停发生在该行执行之前。

第一次暂停先记 i、j、total。按 Ctrl+F5 继续到下一次命中。到坐标 (1,0) 时，执行前 total 是 7，跨过加法后才变为 18。

## Matrix.lemon

~~~lemon
class Matrix {
    int sum(int a[][]) {
        int total = 0;
        int i;
        int j;
        for (i = 0; i < a.rows; i++) {
            for (j = 0; j < a.cols; j++) {
                total += a[i][j];
            }
        }
        return total;
    }

    void main() {
        int rows = 2;
        int a[rows][3];
        a[0][2] = 7;
        a[1][0] = 10;
        a[1][0]++;
        printf("%d x %d = %d", a.length, a.cols, sum(a));
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Matrix.lemon
~~~

预期输出

~~~text
2 x 3 = 18
~~~

## 动手验证

用 F10 跨过语句，F11 进入调用，Shift+F11 跳出函数。在 main 调用 sum 处比较 F10 和 F11 对调用栈的影响。

**参考**　[studio-native/README.md](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/README.md)

---

[16 从语法树定位源码](https://github.com/yananlemon/LemonC/wiki/16-Trees) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [18 回放递归调用](https://github.com/yananlemon/LemonC/wiki/18-Replay)
