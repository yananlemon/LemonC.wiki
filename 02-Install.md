**快速入门 · v0.2.0**

# 02 选择与安装 Windows 版本

## 怎样验证下载和解压都正确？

从[发布页](https://github.com/yananlemon/LemonC/releases/tag/v0.2.0)下载对应 ZIP 和 SHA256SUMS.txt。Windows x64 命令行选 LemonCLI，图形调试选 LemonStudio，免 Java 桌面运行选 LemonStudioNative。

把下载文件放在同一目录。先运行下面前两行，逐位核对哈希，大小写不影响结果。相同后再解压到新目录。完整 Studio 内置运行时，保留所有子目录。

## PowerShell 操作

~~~powershell
Get-FileHash .\LemonCLI-win64.zip -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
Expand-Archive .\LemonCLI-win64.zip -DestinationPath .\LemonCLI
Get-ChildItem .\LemonCLI
~~~

## 动手验证

在 CLI 目录确认 lemon.exe、front.lbc、back.lbc 同时存在。若结果不符，停止使用该压缩包并重新下载。

**参考**　[native-vm/README.md](https://github.com/yananlemon/LemonC/blob/v0.2.0/native-vm/README.md)

---

[01 从源码到运行结果](https://github.com/yananlemon/LemonC/wiki/01-Start) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [03 运行第一个程序](https://github.com/yananlemon/LemonC/wiki/03-Hello)
