**LemonVM · v0.2.0**

# 29 跟踪一条算术指令

## Add 为什么只有两个操作数？

LemonVM 的 Add 使用两地址形式。把目标原值和来源相加，结果写回目标。可在 Opcode.java 对照 Mov、Add 和 Sub 的注释。

从下面的实际指令中找到常量 8 所在的初始化操作。沿数据流跟到加法，再找 Print 读取的位置。若中间有 Mov，先在纸上复制对应的值。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int total = 8;
        total += 2;
        printf("%d", total);
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期输出

~~~text
10
~~~

## 对照生成的 LBC

以下内容由 v0.2.0 原生 CLI 的 build 命令生成。

~~~text
.version 1
.class Lab
.func main 0 2 VOID
Lt1:
    Mov -2, #8
    Mov -1, -2
    Add -1, #2
    Mov -2, -1
    Print -2
    Ret
.end
~~~

## 动手验证

把 += 改成 -=。新的数值应为 6，比较两份指令，找出发生变化的操作。

**参考**　[src/main/java/site/ilemon/vm/Opcode.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/vm/Opcode.java)

---

[28 阅读 LBC 文本字节码](https://github.com/yananlemon/LemonC/wiki/28-Format) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [30 栈帧与函数返回](https://github.com/yananlemon/LemonC/wiki/30-Frames)
