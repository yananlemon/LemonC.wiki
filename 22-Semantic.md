**编译原理 · v0.2.0**

# 22 类型检查与错误阶段

## 语法正确的声明为什么无法运行？

声明本身具有类型名、变量名、等号、表达式和分号，结构完整。语义检查还要比较声明要求的类型与初值的类型。

用 CLI 执行 build，指定一个从未用过的输出文件名。检查诊断中的 expected 和 got，并确认没有可用的新字节码。旧构建产物可能造成误判。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        int n = false;
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期错误（原生版，行号对应上面的代码）

~~~text
lemon: SEMANTIC ERROR 3:17 expected int, got bool
~~~

## 动手验证

把 false 改成 0 后重试。再在变量名处使用一个未声明的名字作为右值，区分类型不匹配和名字查找失败。

**参考**　[studio-native/Semantic.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Semantic.lemon)

---

[21 递归下降与表达式结构](https://github.com/yananlemon/LemonC/wiki/21-Parser) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [23 从表达式拆到中间表示](https://github.com/yananlemon/LemonC/wiki/23-IR)
