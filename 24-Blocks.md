**编译原理 · v0.2.0**

# 24 基本块与控制流图

## 为什么一行 while 条件会执行四次？

把程序分成初始化、条件判断、循环体和退出四个逻辑区域。条件为真进入循环体，否则离开。循环体最后跳回判断处。实际编译后的块可能被合并。

手工列出条件读取到的 i，依次为 0、1、2、3。前三次产生输出，最后一次只决定退出。图中的回边解释了为什么源码只写一次条件。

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

## 对照生成的 LBC

以下内容由 v0.2.0 原生 CLI 的 build 命令生成。

~~~text
.version 1
.class Lab
.func main 0 3 VOID
Lt1:
    Mov -3, #0
    Jmp Lt3
Lt3:
    Mov -2, #1
    Jl -3, #3, C1
    Mov -2, #0
C1:
    Jne -2, #0, Lt4
    Jmp Lt5
Lt4:
    Print -3
    Mov -1, -3
    Add -1, #1
    Mov -3, -1
    Jmp Lt3
Lt5:
    Ret
.end
~~~

## 循环路径

~~~mermaid
flowchart TD
A["i = 0"] --> B{"i < 3"}
B -->|真| C["打印 i，随后自增"]
C --> B
B -->|假| D["返回"]
~~~

## 动手验证

把上界改为 0。条件仍检查一次，但循环体执行零次。在控制流图上标出这一条路径。

**参考**　[src/main/java/site/ilemon/ir/IrBlock.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/ir/IrBlock.java)

---

[23 从表达式拆到中间表示](https://github.com/yananlemon/LemonC/wiki/23-IR) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [25 回填与短路分支](https://github.com/yananlemon/LemonC/wiki/25-Patch)
