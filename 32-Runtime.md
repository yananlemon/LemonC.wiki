**LemonVM · v0.2.0**

# 32 定位运行期除零

## 为什么同一份字节码有时能运行有时失败？

除数来自标准输入，编译时还不知道它的值。输入 0 时除法无法完成。下方错误中的 LBC 行号指向生成文件，不能直接当作 Lemon 源文件行号。

用 build 保存字节码，分两次 exec，分别输入 3 与 0。前一次得到 4，后一次失败。定位 Div 后，追踪除数从哪条读取指令传来。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int n = readInt();
        printf("%d", 12 / n);
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

标准输入

~~~text
0
~~~

预期错误（原生版，行号对应上面的代码）

~~~text
lemon: LBC line 8: Division by zero
~~~

## 对照生成的 LBC

以下内容由 v0.2.0 原生 CLI 的 build 命令生成。

~~~text
.version 1
.class Lab
.func main 0 3 VOID
Lt1:
    ReadInt -3
    Mov -2, -3
    Mov -1, #12
    Div -1, -2
    Print -1
    Ret
.end
~~~

## 动手验证

在除法前增加 n == 0 的提前返回路径。再次验证 0、3 和 -3，确认正常路径仍能执行。

**参考**　[native-vm/main.cpp](https://github.com/yananlemon/LemonC/blob/v0.2.0/native-vm/main.cpp)

---

[31 数组对象与边界检查](https://github.com/yananlemon/LemonC/wiki/31-Heap) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [33 自举的起点](https://github.com/yananlemon/LemonC/wiki/33-Seed)
