**语言基础 · v0.2.0**

# 10 字符串、字符和混合输入

## 什么时候用整行读取？

姓名里可能有空格，第一行使用 readLine。第二行用 readDouble 和 readChar 依次读分数和等级。双引号包住字符串，字符可以通过下标访问。

输入 Andy Lee 时，空格也占一个位置，所以长度为 8，首字符是 A。条件先排除空姓名，避免对空串取第一个字符。

## Greeting.lemon

~~~lemon
class Greeting {
    String greet(String name) {
        return "Hello " + name;
    }
    void main() {
        String name = readLine();
        double score = readDouble();
        char grade = readChar();
        String message = greet(name);
        if (name != "" && message == "Hello " + name) {
            printf("%s %d %c %f %c", message, name.length, name[0], score, grade);
        }
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Greeting.lemon
~~~

标准输入

~~~text
Andy Lee
98.5 A
~~~

预期输出

~~~text
Hello Andy Lee 8 A 98.5 A
~~~

## 动手验证

把第一行换成 Ada，保持第二行不变。预测长度和首字符。原生 Studio 请在运行前把两行都填到程序输入区。

**参考**　[studio-native/Greeting.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Greeting.lemon)

---

[09 函数、参数与返回值](https://github.com/yananlemon/LemonC/wiki/09-Functions) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [11 一维数组和动态长度](https://github.com/yananlemon/LemonC/wiki/11-Arrays)
