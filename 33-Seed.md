**自举实验 · v0.2.0**

# 33 自举的起点

## 编译器还没编译时，谁来编译它？

从 v0.2.0 的 LemonCLI 包取一份可工作的种子。lemon.exe 是 C++ 宿主，front.lbc 与 back.lbc 是已经编译好的编译器组件。运行新程序和从零生成第一份种子是两件事。

在源码仓库根目录建立 target/LemonCLI，放入这三个文件。确保源码与种子属于同一版本。记录两份字节码的哈希，作为后续比较基准。

## PowerShell 操作

~~~powershell
Get-FileHash .\target\LemonCLI\*.lbc
~~~

## 动手验证

分别指出运行现成的 .lbc、编译新的 .lemon、从头构建原生宿主需要哪些组件。最后一步还需要 C++17 编译器。

**参考**　[native-vm/README.md](https://github.com/yananlemon/LemonC/blob/v0.2.0/native-vm/README.md)

---

[32 定位运行期除零](https://github.com/yananlemon/LemonC/wiki/32-Runtime) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [34 用 Lemon 构建前端](https://github.com/yananlemon/LemonC/wiki/34-Front)
