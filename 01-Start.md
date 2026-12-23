**快速入门 · v0.2.0**

# 01 从源码到运行结果

## 一个程序需要哪些工具？

把编译和执行分开看。Lemon 是写程序的语言，LemonC 是项目名，LemonVM 负责执行字节码。Studio 把编辑、运行和观察过程放到同一窗口。

先看下面的入口。类包住函数，运行从 main 开始；printf 写出文本，反斜杠 n 表示换行。第一次可以只读，第二章准备环境，第三章再实际运行。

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

## 原生运行路线

~~~mermaid
flowchart TD
A["源文件 .lemon"] --> B["前端 front.lbc"] --> C["中间表示 IR"] --> D["后端 back.lbc"] --> E["字节码 .lbc"] --> F["C++ LemonVM 执行"]
~~~

## 动手验证

只想看结果选 CLI，想观察栈帧选完整 Studio。试着说出两条路线最后分别在哪儿看到输出。

**参考**　[README.zh-CN.md](https://github.com/yananlemon/LemonC/blob/v0.2.0/README.zh-CN.md)

---

[首页](https://github.com/yananlemon/LemonC/wiki/) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [02 选择与安装 Windows 版本](https://github.com/yananlemon/LemonC/wiki/02-Install)
