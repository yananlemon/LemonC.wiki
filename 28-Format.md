**LemonVM · v0.2.0**

# 28 阅读 LBC 文本字节码

## 一个字节码文件里有哪些边界？

从 .version 和 .class 开始，按 .func 与 .end 切出函数。以冒号结束的是标签。先定位 main，再沿 Call 找到 twice，最后沿 Ret 回到调用方。

下面是原生 CLI 对本页程序生成的完整结果。带井号的整数是立即数，负数操作数在这里表示槽位，不要把 Mov 的源操作数 -3 误读成数字常量负三。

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

## 动手验证

用 build 保存 Lab.lbc，再用 Get-Content 查看。把 6 改成 8 后生成第二个文件，寻找立即数的变化。

**参考**　[src/main/java/site/ilemon/vm/VmBytecodeParser.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/vm/VmBytecodeParser.java)

---

[27 比较 JVM 和 LemonVM 后端](https://github.com/yananlemon/LemonC/wiki/27-Backends) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [29 跟踪一条算术指令](https://github.com/yananlemon/LemonC/wiki/29-Opcodes)
