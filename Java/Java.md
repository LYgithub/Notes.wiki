# Java笔记

## 一、Java的Terminal执行

1. 创建 `.java`文件
   1. 命令：vim filename.java
   2. 注意：文件名与类名一致

2. 将源文件编译成字解码文件
   1. 命令： java filename.java
   2. 结果：生成`.class` 文件

3. 执行过程  
   1. java filename
   2. 注意：`没有后缀`

    ![Java1_1](https://gitee.com/KawYang/Notes/raw/master/Image/Java/Java1_1.png)

## 二、数据类型

```java
public class Main{
    public static void main(String []args){
        int x,y,sum;
        x = 3;
        y = 5;
        sum = x + y;
        System.out.println(sum);
    }
}
```
