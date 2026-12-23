**编译原理 · v0.2.0**

# 21 递归下降与表达式结构

## 词法器给出一串记号后，谁决定运算顺序？

从解析表达式的入口沿方法调用向下读，找出处理加减和乘除的层次。加法的右侧可以先解析出完整的乘法子树。遇到左括号则进入一轮新的表达式解析。

按前缀形式记下两棵树，分别是乘(加(2,3),4) 和 加(2,乘(3,4))。先画结构再代入数值，可以把解析错误与求值错误区分开。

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

故意删去右括号。观察下一个记号在什么位置暴露了问题。恢复后用第 16 章方法核对树形。

**参考**　[src/main/java/site/ilemon/parser/Parser.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/parser/Parser.java)

---

[20 词法分析与最长匹配](https://github.com/yananlemon/LemonC/wiki/20-Lexer) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [22 类型检查与错误阶段](https://github.com/yananlemon/LemonC/wiki/22-Semantic)
