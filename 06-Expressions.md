**语言基础 · v0.2.0**

# 06 表达式与优先级

## 同样三个数为什么得到 20 和 14？

第一行先得到 5，再乘以 4。第二行的乘法先构成子表达式，得到 12，再加 2。括号改变了表达式的结构。

在纸上分别画两棵树。第一棵根节点是乘法，第二棵是加法。每个叶子写一个整数，自底向上算一次，再核对控制台。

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

## 第一个表达式的语法树

~~~mermaid
flowchart TD
A["乘法"] --> B["加法"]
A --> C["4"]
B --> D["2"]
B --> E["3"]
~~~

## 动手验证

把两处 4 都换为 0。第一棵树结果归零，第二棵树仍留下 2。用这个输入判断括号有没有生效。

**参考**　[src/main/java/site/ilemon/parser/Parser.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/parser/Parser.java)

---

[05 变量和基本类型](https://github.com/yananlemon/LemonC/wiki/05-Types) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [07 分支与短路求值](https://github.com/yananlemon/LemonC/wiki/07-Branch)
