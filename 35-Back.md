**自举实验 · v0.2.0**

# 35 构建后端并替换种子

## 如何确认新编译器真的参与下一次构建？

沿用上一章的目录。用原种子编译 EmitLbc.lemon，写入第一代目录。第一代目录现在应同时拥有宿主、前端和后端。

先让第一代运行 Orbit，预期得到 count=20, fib=3。再显式调用第一代目录的 exe 构建第二代。构建命令前面的路径决定使用哪套编译器。

## PowerShell 操作

~~~powershell
.\target\LemonCLI\lemon.exe build .\studio-native\EmitLbc.lemon .\target\wiki-gen1\back.lbc
.\target\wiki-gen1\lemon.exe run .\studio-native\Orbit.lemon
New-Item -ItemType Directory .\target\wiki-gen2
.\target\wiki-gen1\lemon.exe build .\studio-native\GenerateIR.lemon .\target\wiki-gen2\front.lbc
.\target\wiki-gen1\lemon.exe build .\studio-native\EmitLbc.lemon .\target\wiki-gen2\back.lbc
Get-FileHash .\target\wiki-gen*\*.lbc | Format-List Path,Hash
~~~

## 动手验证

核对两代同名组件的哈希。比较时将前端与前端配对，后端与后端配对。不要把两个不同组件放在一起判断一致性。

**参考**　[studio-native/EmitLbc.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/EmitLbc.lemon)

---

[34 用 Lemon 构建前端](https://github.com/yananlemon/LemonC/wiki/34-Front) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [36 验证两代自举](https://github.com/yananlemon/LemonC/wiki/36-Bootstrap)
