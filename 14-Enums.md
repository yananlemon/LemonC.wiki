**语言基础 · v0.2.0**

# 14 枚举与状态判断

## 怎样让状态值在源码中有名字？

枚举把可选成员放进同一个类型，用 Color.Green 表明值属于哪一组。在条件中显式比较成员，避免让读者猜测数字含义。

打开词法器源码，找到 TokenKind。它用命名成员区分关键字、字面量和运算符。读一个分支时可以直接看出它在处理哪类输入。

## Lab.lemon

~~~lemon
class Lab {
    enum Color { Red, Green }
    void main() {
        Color c = Color.Green;
        if (c == Color.Green) { printf("go"); }
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Lab.lemon
~~~

预期输出

~~~text
go
~~~

## 动手验证

增加 Yellow 成员和对应分支，让 Yellow 输出 wait。再故意拼错一个成员名，记录编译阶段的提示。

**参考**　[studio-native/Lexer.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Lexer.lemon)

---

[13 结构体与字段修改](https://github.com/yananlemon/LemonC/wiki/13-Records) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [15 选择运行引擎](https://github.com/yananlemon/LemonC/wiki/15-Studio)
