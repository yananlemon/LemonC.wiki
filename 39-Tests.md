**开发与贡献 · v0.2.0**

# 39 建立可重复的开发环境

## 怎样把本地测试结果和持续集成对齐？

在新的源码工作目录中检查 JDK、Maven 和当前提交。v0.2.0 的 GitHub Actions 使用 Ubuntu 与 Temurin 8 执行 Maven 测试。单独记录 Windows 原生结果。

下面的 clean 会清空本次构建目录 target。只在专门的测试副本执行，避免清掉放在 target 中的发布包、CLI 或自举种子。原生验证另见第 36 章。

## PowerShell 操作

~~~powershell
git rev-parse --short HEAD
java -version
mvn -version
mvn -B clean test
~~~

## 动手验证

在测试报告中记录版本、命令、通过数、失败数和跳过数。出现差异时，优先检查实际使用的 JDK 和工作目录。

**参考**　[.github/workflows/ci.yml](https://github.com/yananlemon/LemonC/blob/v0.2.0/.github/workflows/ci.yml)

---

[38 实战二：统计最高值出现次数](https://github.com/yananlemon/LemonC/wiki/38-Stats) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [40 提交一个可复现的问题](https://github.com/yananlemon/LemonC/wiki/40-Contribute)
