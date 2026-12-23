**编译原理 · v0.2.0**

# 27 比较 JVM 和 LemonVM 后端

## 怎么在两种执行环境之间做有效比较？

Java 编译器可走两条后端路径。在同一版本、同一源码和同一输入下分别记录标准输出、诊断和退出状态。原生 CLI 演示的是 LemonVM 路径。

先检查整数表达式，再加入浮点和标准输入。以仓库根目录为工作目录运行下方测试；查看测试类里的样例和断言，确认它实际上比较了什么。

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

## 两条生成路径

~~~mermaid
flowchart TD
A["Java 前端"] --> B["IR"]
B --> C["JVM 后端"] --> D["JVM"]
B --> E["LemonVM 后端"] --> F["LemonVM"]
~~~

## PowerShell 操作

~~~powershell
mvn -Dtest=BackendEquivalenceTest test
~~~

## 动手验证

若输出不同，先区分换行差异与数值差异，再缩小到一条表达式。不要用整段 trim 掩盖丢失的空格。

**参考**　[src/test/java/BackendEquivalenceTest.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/test/java/BackendEquivalenceTest.java)

---

[26 检查中间表示的结构](https://github.com/yananlemon/LemonC/wiki/26-Verify) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [28 阅读 LBC 文本字节码](https://github.com/yananlemon/LemonC/wiki/28-Format)
