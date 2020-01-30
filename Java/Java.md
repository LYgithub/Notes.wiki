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

### 基本数据类型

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

### 数据输入

```java
    Scanner reader = new Scanner(System.in);
    //reader.next()  读取一个单词 ，charAt 是第几个字符，字从0 开始编号
    char x = reader.next().charAt(0);
    int a = reader.nextInt();
```

## 三、执行结构

### 跳转语句

- continue:$\color{red}{不使用“返回值”时}$表示跳出该次循环，即之后的代码不在执行。  
但是，该语句可以通过 指定跳转位置，改变跳转的方向

```java
     /**
     * 跳转指令
     */
    public static void GoTo(){
        outer:for (int j = 0; j < 10 ; j++) {
            //不用参数时continue 返回的位置  
            for (int i = 0; i<10;i++){
                    if (i>5) {
                    System.out.println(j+" "+ i);
                    continue outer;
                }
            }
        }
    }
    public static void GoTo(){
        for (int j = 0; j < 10 ; j++) {
            for (int i = 0; i<10;i++){
                if (i>5) {
                    System.out.println(j+" "+ i);
                    break;
                }
            }
        }
    }
```

- 以上代码通过 $\color{red}{outer:}$ 指定了continue的跳转位置，所以在此处相当于$\color{red}{break}$ 
  - 通过该方法可以跳出多重循环。 $\color{red}{但区别于 GOTO语句}$

```java
    /**
     * 跳转指令
     */
    public static void GoTo(){
        test:for (int j = 0; j < 10 ; j++) {
            for (int i = 0; i<10;i++){
                for(int px = 1;px <10;px++) {
                    if (i > 5) {
                        System.out.println(j + " " + i);
                        continue test;
                    }
                }
            }
        }

    }
```
