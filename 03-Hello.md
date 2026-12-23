**快速入门 · v0.2.0**

# 03 运行第一个程序

## 如何区分文件问题和程序问题？

进入解压后的 CLI 文件夹，在地址栏输入 powershell 回车。用编辑器保存下面的 UTF-8 纯文本，文件名必须是 Lab.lemon。打开文件扩展名显示，排除误存成 .txt 的情况。

命令中的点和反斜杠指定当前目录。若找不到命令，先执行 Get-Location 和 Get-ChildItem 核对目录；若提示语法错误，再检查半角引号、括号和行末分号。

## Lab.lemon

~~~lemon
class Lab {
    void main() {
        printf("Hello Lemon!\n");
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期输出

~~~text
Hello Lemon!
~~~

## 动手验证

把 Hello Lemon! 换成自己的名字，再复制一行 printf。去掉第一行的换行符，预测两句会怎样排列。

**参考**　[docs/RELEASE-v0.2.0.md](https://github.com/yananlemon/LemonC/blob/v0.2.0/docs/RELEASE-v0.2.0.md)

---

[02 选择与安装 Windows 版本](https://github.com/yananlemon/LemonC/wiki/02-Install) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [04 保存并重复执行字节码](https://github.com/yananlemon/LemonC/wiki/04-Build)
