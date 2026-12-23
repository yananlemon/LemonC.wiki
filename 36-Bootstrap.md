**自举实验 · v0.2.0**

# 36 验证两代自举

## 字节完全相同能够证明什么？

验证脚本先用清单检查示例输出，再测试输入、异常和非法字节码。随后在临时目录里生成两代前后端，每代生成后与原种子逐字节比较。

在仓库根目录执行，需要 Python 3 和匹配的 CLI。脚本为原生子进程清空 PATH 并移除 Java 环境变量。两代相同说明此环境下可重复生成，仍需独立测试验证语言语义。

## 两代比较关系

~~~mermaid
flowchart TD
A["原始种子"] --> B["第一代前端与后端"] --> C["第二代前端与后端"]
A --> D{"同名文件逐字节相等？"}
B --> D
C --> D
D -->|是| E["继续检查示例行为"]
D -->|否| F["定位首个不同的组件"]
~~~

## PowerShell 操作

~~~powershell
python native-vm/verify.py target/LemonCLI
~~~

通过时的关键输出

~~~text
87 manifest outputs matched
generation 1 identical
generation 2 identical
native verification passed
~~~

## 动手验证

如果第一代就不同，核对 seed 和源码；若只有第二代不同，检查第一代实际加载的组件及构建路径。保留最早失败的输出。

**参考**　[native-vm/verify.py](https://github.com/yananlemon/LemonC/blob/v0.2.0/native-vm/verify.py)

---

[35 构建后端并替换种子](https://github.com/yananlemon/LemonC/wiki/35-Back) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [37 实战一：插入排序](https://github.com/yananlemon/LemonC/wiki/37-Sort)
