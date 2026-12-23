**语言基础 · v0.2.0**

# 12 二维数组与行列遍历

## 如何用一个 2×3 的例子查出行列颠倒？

第一个下标选行，第二个选列。外层遍历 rows，内层遍历 cols。用长方形代替正方形做测试能更早发现两个上界写反。

第一行贡献 7，第二行的 10 自增后贡献 11，合计 18。这里 length 取第一维长度，不能把它当成总元素个数。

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

在第 0 行第 0 列写入 4，预期总和变成 22。用纸列出六个坐标，对照第 17 章逐步验证。

**参考**　[studio-native/Matrix.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Matrix.lemon)

---

[11 一维数组和动态长度](https://github.com/yananlemon/LemonC/wiki/11-Arrays) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [13 结构体与字段修改](https://github.com/yananlemon/LemonC/wiki/13-Records)
