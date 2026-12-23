**编译原理 · v0.2.0**

# 26 检查中间表示的结构

## 输出正确一次能说明所有分支都合法吗？

考虑一个常量条件下从未进入的分支。即使示例运行成功，未走到的路径仍可能含有无效目标。阅读验证器时，先列出它遍历哪些结构，再找失败分支的报错文本。

用第 24 章的四个逻辑区域画图，逐条核对每个跳转的目标是否存在，再检查函数返回路径。把结构合法和算法是否达到预期分开记录。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int i = 0;
        while (i < 3) {
            printf("%d", i);
            i++;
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
012
~~~

## 动手验证

将循环上界从 3 改成 2。程序仍能正常编译，却少输出一个数字。写一条断言来捕捉这种语义回归。

**参考**　[src/main/java/site/ilemon/ir/IrVerifier.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/ir/IrVerifier.java)

---

[25 回填与短路分支](https://github.com/yananlemon/LemonC/wiki/25-Patch) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [27 比较 JVM 和 LemonVM 后端](https://github.com/yananlemon/LemonC/wiki/27-Backends)
