**编译原理 · v0.2.0**

# 25 回填与短路分支

## 生成跳转时还不知道目标位置怎么办？

先记录需要补目标的跳转。等对应的基本块建立后，再把待处理的出口指向目标。对于 A 与 B，只有 A 的真出口需要连接到 B 的入口。

把 A 写成 n 不等于 0，把 B 写成除法比较。A 为假和 B 为假都应去同一条 else 路径；B 为真去打印 large 的路径。结合字节码，按标签找出绕开除法的边。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int n = 0;
        if (n != 0 && 12 / n > 2) {
            printf("large");
        } else {
            printf("skip");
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
skip
~~~

## 对照生成的 LBC

以下内容由 v0.2.0 原生 CLI 的 build 命令生成。

~~~text
.version 1
.class Lab
.func main 0 5 VOID
Lt1:
    Mov -5, #0
    Mov -4, #1
    Jne -5, #0, C1
    Mov -4, #0
C1:
    Mov -3, -4
    Jne -4, #0, Lt9
    Jmp Lt10
Lt9:
    Mov -2, #12
    Div -2, -5
    Mov -1, #1
    Jg -2, #2, C2
    Mov -1, #0
C2:
    Mov -3, -1
    Jmp Lt10
Lt10:
    Jne -3, #0, Lt3
    Jmp Lt4
Lt3:
    Print "large"
    Jmp Lt5
Lt4:
    Print "skip"
    Jmp Lt5
Lt5:
    Ret
.end
~~~

## 条件求值顺序

~~~mermaid
flowchart TD
A{"n 不等于 0"} -->|真| B{"12 / n > 2"}
A -->|假| D["输出 skip"]
B -->|真| C["输出 large"]
B -->|假| D
~~~

## 动手验证

若改成逻辑或，应让哪个出口去右侧？先用不会除零的两个比较写出实验，再判断真假出口如何互换。

**参考**　[src/main/java/site/ilemon/ir/Backpatcher.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/main/java/site/ilemon/ir/Backpatcher.java)

---

[24 基本块与控制流图](https://github.com/yananlemon/LemonC/wiki/24-Blocks) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [26 检查中间表示的结构](https://github.com/yananlemon/LemonC/wiki/26-Verify)
