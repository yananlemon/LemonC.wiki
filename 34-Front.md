**自举实验 · v0.2.0**

# 34 用 Lemon 构建前端

## front.lbc 是怎样产生的？

GenerateIR.lemon 是这次要编译的源文件。已有前端和后端共同参与这次编译，得到下一代前端。新文件先写到独立目录，保留原种子。

从仓库根目录执行。下面命令假设已按上一章放好三个文件，且 wiki-gen1 目录尚未创建。复制宿主后还缺下一章的后端，先不要用新目录执行 build。

## PowerShell 操作

~~~powershell
New-Item -ItemType Directory .\target\wiki-gen1
Copy-Item .\target\LemonCLI\lemon.exe .\target\wiki-gen1\
.\target\LemonCLI\lemon.exe build .\studio-native\GenerateIR.lemon .\target\wiki-gen1\front.lbc
Get-FileHash .\target\wiki-gen1\front.lbc
~~~

## 动手验证

查看 GenerateIR 中 TokenKind 的使用位置，分别找到读取记号与处理类型的逻辑。对比哈希，若不一致先记录源码版本和种子来源。

**参考**　[studio-native/GenerateIR.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/GenerateIR.lemon)

---

[33 自举的起点](https://github.com/yananlemon/LemonC/wiki/33-Seed) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [35 构建后端并替换种子](https://github.com/yananlemon/LemonC/wiki/35-Back)
