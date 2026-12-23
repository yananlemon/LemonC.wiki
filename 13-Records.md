**语言基础 · v0.2.0**

# 13 结构体与字段修改

## 为什么调用 award 后总分会变？

Student 把姓名、年龄和分数组织在一起。students[0] 先取得第一个学生，再用点号访问字段。award 接收该学生并修改其 score。

比较调用前后总分。原本为 90 加 80，函数把第一个学生的分数增加 2.5，随后 total 遍历数组，所以能读到变化。

## Students.lemon

~~~lemon
class Students {
    struct Student {
        String name;
        int age;
        double score;
    }

    void award(Student s) {
        s.score += 2.5;
    }

    double total(Student list[]) {
        double sum = 0.0;
        int i;
        for (i = 0; i < list.length; i++) {
            sum += list[i].score;
        }
        return sum;
    }

    void main() {
        Student students[2];
        students[0].name = "Lemon";
        students[0].age = 18;
        students[0].score = 90.0;
        students[1].score = 80.0;
        award(students[0]);
        printf("%s %d %f", students[0].name, students[0].age, total(students));
    }
}
~~~

在原生 CLI 目录中保存同名文件，运行以下命令。

~~~powershell
.\lemon.exe run .\Students.lemon
~~~

预期输出

~~~text
Lemon 18 172.5
~~~

## 动手验证

暂时注释掉 award 那一行。总分应回到 170。再给第二位学生加分，判断姓名和年龄是否受影响。

**参考**　[studio-native/Students.lemon](https://github.com/yananlemon/LemonC/blob/v0.2.0/studio-native/Students.lemon)

---

[12 二维数组与行列遍历](https://github.com/yananlemon/LemonC/wiki/12-Matrix) · [总目录](https://github.com/yananlemon/LemonC/wiki/) · [14 枚举与状态判断](https://github.com/yananlemon/LemonC/wiki/14-Enums)
