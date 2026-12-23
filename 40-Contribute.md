**开发与贡献 · v0.2.0**

# 40 提交一个可复现的问题

## 维护者需要哪些证据才能复现问题？

先在未修改的发布版中复现，保留最小源码、输入、命令、实际诊断与期望结果。示例中的类型拒绝属于预期行为，可用它练习记录诊断。

对编译器改动，先加能说明问题的测试，再修改实现。涉及两条后端时分别记录 JVM、LemonVM 的表现。提交文档时确认当前 Git 仓库是 Wiki，避免把嵌套目录加入主仓库。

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

打开[问题列表](https://github.com/yananlemon/LemonC/issues)先查重。写出一个别人能直接复制运行的复现步骤，删去本地用户名、绝对路径和凭据。

**参考**　[src/test/java/AllExamplesVmTest.java](https://github.com/yananlemon/LemonC/blob/v0.2.0/src/test/java/AllExamplesVmTest.java)

---

[39 建立可重复的开发环境](https://github.com/yananlemon/LemonC/wiki/39-Tests) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [首页](https://github.com/yananlemon/LemonC/wiki/)
