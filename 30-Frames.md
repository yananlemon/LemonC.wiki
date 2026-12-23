**LemonVM · v0.2.0**

# 30 栈帧与函数返回

## 调用者怎样拿到 twice 的返回值？

在 main 中找到 Push 和 Call。进入 twice 后，读取参数并完成加法。返回前，结果写到 _RetVal。Ret 把执行位置交还调用者。

继续往下读 main 的第一条返回后指令。它将 _RetVal 复制到一个槽位。两个函数中相同的负数编号应放回各自栈帧理解。

## Lab.lemon

~~~lemon
class Lab {
    int twice(int x) {
        return x + x;
    }
    void main() {
        int a = 6;
        int b = twice(a);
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
6 12
~~~

## 对照生成的 LBC

以下内容由 v0.2.0 原生 CLI 的 build 命令生成。

~~~text
.version 1
.class Lab
.func twice 1 1 INT
Lt1:
    Mov -1, -3
    Add -1, -3
    Mov _RetVal, -1
    Ret
.end
.func main 0 3 VOID
Lt3:
    Mov -3, #6
    Push -3
    Call _twice
    Mov -2, _RetVal
    Mov -1, -2
    Print -3
    Print " "
    Print -1
    Ret
.end
~~~

## 参数和返回值的去向

~~~mermaid
flowchart TD
A["main 保存 a = 6"] --> B["Push 传入 6"] --> C["twice 计算 6 + 6"] --> D["_RetVal 保存 12"] --> E["main 读取返回值并赋给 b"]
~~~

## 动手验证

逐步跟踪 6、12 两个数的去向。再把函数调用写两次，观察为什么需要在下一次调用前保留第一次的结果。

**参考**　[src/main/java/site/ilemon/vm/RuntimeStack.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/vm/RuntimeStack.java)

---

[29 跟踪一条算术指令](https://github.com/yananlemon/LemonC/wiki/29-Opcodes) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [31 数组对象与边界检查](https://github.com/yananlemon/LemonC/wiki/31-Heap)
