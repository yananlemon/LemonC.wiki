**综合实战 · v0.2.0**

# 37 实战一：插入排序

## 怎样在不覆盖待插入元素的情况下移动数组？

第一项输入是元素数量。每轮循环开始时，前 i 个元素已经有序。先把 values[i] 存入 temp，再把比它大的元素向右移动，最后把 temp 放入空位。

输入 9、3、7 时，第一轮得到 3、9，第二轮先把 9 移到右边，再把 7 放到中间。条件先检查 j > 0，避免访问负下标。

## InputSort.lemon

~~~lemon
class InputSort {
    void main() {
        int count;
        int i;
        int j;
        int temp;
        count = readInt();
        if (count < 0) {
            printf("Expected a nonnegative count.");
            return;
        }
        int values[count];
        for (i = 0; i < count; i++) {
            values[i] = readInt();
        }
        for (i = 1; i < count; i++) {
            temp = values[i];
            j = i;
            while (j > 0 && values[j - 1] > temp) {
                values[j] = values[j - 1];
                j--;
            }
            values[j] = temp;
        }
        for (i = 0; i < count; i++) {
            if (i > 0) { printf(" "); }
            printf("%d", values[i]);
        }
        printLine();
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\InputSort.lemon
~~~

标准输入

~~~text
5 9 3 7 1 4
~~~

预期输出

~~~text
1 3 4 7 9
~~~

## 动手验证

增加两个测试。输入 4 2 2 -1 0 应输出 -1 0 2 2；输入 0 时只有换行。思考把大于改为大于等于会如何影响相等元素的先后顺序。

**参考**　[studio-native/InputSort.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/InputSort.lemon)

---

[36 验证两代自举](https://github.com/yananlemon/LemonC/wiki/36-Bootstrap) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [38 实战二：统计最高值出现次数](https://github.com/yananlemon/LemonC/wiki/38-Stats)
