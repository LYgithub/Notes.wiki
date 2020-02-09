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

- continue: $\color{red}{不使用“返回值”时}$ 表示跳出该次循环，即之后的代码不在执行。  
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

## 四、Math类

### Math类与数学函数

![Math_1](https://gitee.com/KawYang/Notes/raw/master/Image/Java/Math_1.png)
![Math_2](https://gitee.com/KawYang/Notes/raw/master/Image/Java/Math_2.png)
![Math_3](https://gitee.com/KawYang/Notes/raw/master/Image/Java/Math_3.png)

## 五、字符串

String 不可变  
声明：直接赋值或者new一个

```java
String s1 = "abc";
String s2 = "abc";
String s3 = new String ("abc");
String s4 = new String ("abc");
```

区别：

- 执行完 s1 会在字符池 创建一个“abc”字符串
- 执行s2 会在字符池中查找是否有一样的字符串。有将首地址赋给s2

- s3 和 s4 new了两个不同的存储空间，所以不在一个区域。
  
### 比较

- == ：比地址不必内容
- equals() :比较内容
- equalsIgnoreCase() :忽略大小写比较
  - //如果其他语言不提供可以将字符串都转换成小写后比较
- compareTo() : 比较大小（0，+，—）
- compareToIgnoreCase(): 忽略大小写

```java
    public static void main(String[] args) {
        String s1 = "abc";
        String s2 = "abc";
        String s3 = "ABC";
        String s4 = new String("abc");
        System.out.println("s1.compareTo(s2):"+s1.compareTo(s2));
        System.out.println("s1.compareToIgnoreCase(s3):"+s1.compareToIgnoreCase(s3));
        //比较的是地址啊
        System.out.println("s1 == s2:"+ (s1 == s2));
        //比较的是内容
        System.out.println("s1.equals(s2):"+ s1.equals(s2));
        //忽略大小写比较
        System.out.println("s1.equalsIgnoreCase(s3):"+s1.equalsIgnoreCase(s3));
        System.out.println("s1 == s4:"+(s1 == s4));
        System.out.println("s1.equals(s4):"+s1.equals(s4));
    }
```

```vim
String s1 = "abc";
String s2 = "abc"
String s3 = "ABC";
String s4 = new String("abc");
------------------------------
s1.compareTo(s2):0
s1.compareToIgnoreCase(s3):0
s1 == s2:true
s1.equals(s2):true
s1.equalsIgnoreCase(s3):true
s1 == s4:false
s1.equals(s4):true
```

### 常用方法

- 长度 ： length()  
- 连接 ：+ or concat()  
- 判断开头结尾 ：
  - startsWith()  
  - endsWith()
- 取子串：
  - (从第几个字符开始截取,结束)
  - 左闭右开
  - substring(int,int)

![String_1](https://gitee.com/KawYang/Notes/raw/master/Image/Java/String_1.png)

![String_2](https://gitee.com/KawYang/Notes/raw/master/Image/Java/String_2.png)

### StringBuffer

字符串可以修改

```java
    public static void main(String[] args) {
        StringBuffer s1 = new StringBuffer();
        s1.append("Hello");
        s1.append("World!");
        //HelloWorld!
        s1.insert(5," ");
        //Hello World!
        s1.replace(11,12,"?");
        //Hello World?
        s1.delete(0,6);
        // World?
    }
```

### Random 类

- Random random = new Random(int a);  
//a 是种子
- random.nextInt(int b)  
//b 是生成的范围（从0开始到b）$\color{red}{「左闭右开」}$

```java
    public static void main(String[] args) {
        try{

            Random random1 = new Random         (1);
            Random random2 = new Random(1);
            for (int i = 0; i < 10; i++) {
                System.out.print(random1.nextInt(10)+"\t");
            }
            System.out.println();
            Thread.sleep(1000);
            for (int i = 0; i < 10; i++) {
                System.out.print(random2.nextInt(10)+"\t");
            }
            System.out.println();

        }catch (Exception e){
            System.out.println(e);
            e.printStackTrace();
        }
    }
```

## 六、时间和日历

### Date类

yy :年  MM :月  dd :日  
E : 星期  G：公元  
HH:时  mm:分  ss:秒

```java
    public static void DateTest(){

        Date date = new Date();
        System.out.println(date);
        String patten = "yy-MM-dd";
        SimpleDateFormat sdf = new SimpleDateFormat(patten);
        String timePattern = sdf.format(date);
        System.out.println(timePattern);
        patten = "yyyy年MM月dd日,E HH时mm分ss秒";
        sdf = new SimpleDateFormat(patten);
        timePattern = sdf.format(date);
        System.out.println(timePattern);
    }
```

### Calendar类

$\color{red}{(calendar.get(Calendar.DAY\_OF\_WEEK)+6)\%7 }$

```java

    public static void CalendarTest(){

        Calendar calendar = Calendar.getInstance();
        /**
         *  日期
         */
        //或者calender.get(1);
        int year = calendar.get(Calendar.YEAR);
        //从0开始
        int month = calendar.get(Calendar.MONTH)+1;
        int day = calendar.get(Calendar.DATE);
        System.out.println(year+"年"+month+"月"+day+"日");
        /**
         *  时间
         */
        //Calendar.HOUR 是12 进制 HOUR_OF_DAY 24小时制
        int hour = calendar.get(Calendar.HOUR_OF_DAY);
        int minute = calendar.get(Calendar.MINUTE);
        int second = calendar.get(Calendar.SECOND);
        System.out.println(hour+":"+minute+":"+second);
        //日期设置
        calendar.set(2007,11,21);
        System.out.println(calendar.get(Calendar.MONTH));

        //星期 一 -> 2
        //星期 六 -> 7
        //星期 日 -> 1
        System.out.println((calendar.get(Calendar.DAY_OF_WEEK)+6)%7);
    }
```

## 七、类

### 基本规则

自定义的数据类型，包含属性和操作
> (首字母大写，变量和方法首字母小写)
> 变量用名词或者形容词
> 方法名用动词
> 返回值是boolen型 明前加is
> 名有多个单词，除首单词外，其余单词首字母大写

```java
class Point {
    int x,y;
    move(int x,int y);
    show();
}
```

### 方法重载

Java 也通过参数的类型区别方法  
重载：方法名相同，参数不同：个数、类型、次序不同  
$\color{red}{不包括返回值}$

```java
    class Fushu{
        double shi,xu;
        Fushu add(Fushu f){
            Fushu f1;
            f1 = new Fushu();
            f1.shi = f.shi + shi;
            f1.xu = f.xu + xu;
            return f1;
        }
        Fushu add(double f){
            Fushu f1;
            f1 = new Fushu();
            f1.shi = f + shi;
            f1.xu = xu;
            return f1;
        }
    }
```

### 构造函数

### 类变量与类方法

实例变量：创建对象时，分配内存，通过对象访问这些对象  
类变量：在常见第一个类时分配空间，和其他类共享  
类变量和类方法何以通过对象访问也可通过类名进行访问

```java
    class Point{
        static int color;
        static void move();
    }
```

## 八、图形化界面

### $\color{#099}{组件和容器}$

抽象窗口工具包 AWT  
Swing

AWT容器：
|基本组件|名称|||
|:--:|   :--:|:--|--|
|window类|  窗口类|无边框和标题,不能附加到其他的容器||
|Frame类|框架类|可以有一个菜单条，否则与window十分相似||
|Dailog类| 对话框类|只有在一个相应的Frame类存在才存在||
|Panel类| 面板类|在窗口里边进行划分||

控件

Button、Label、TextField、TextArea。。。

![Form_0](https://gitee.com/KawYang/Notes/raw/master/Image/Java/Form_0.png)
![Form_1](https://gitee.com/KawYang/Notes/raw/master/Image/Java/Form_1.png)

### 窗体程序的创建

使用控件直接申请，创建相应对象，然后通过对象内置函数进行设置控件功能等

```java
package win1;

import java.awt.*;

/**
 * @author Mac
 * @Project Name: WinForm
 * @Package Name: win1
 * Created by MacBook Air on 2020/02/05.
 * Copyright © 2020 KawYang. All rights reserved.
 */
public class MyFrame {
    public static void main(String[] args) {
        //窗口标题 Hello world
        Frame fr = new Frame("Hello World");
        fr.setSize(500,500);
        fr.setBackground(Color.cyan);
        Panel pa = new Panel();
        pa.setSize(530,630);
        pa.setBackground(Color.GRAY );
        fr.add(pa);
        fr.setVisible(true);
    }
}
```

效果图：  

![Form_2](https://gitee.com/KawYang/Notes/raw/master/Image/Java/Form_2.png)

---

### $\color{#188}{Button创建}$

```java
public class MyButton {
    public static void main(String[] args) {
        Frame fr = new Frame("MyButton");
        fr.setLayout(new FlowLayout());
        Button button1 = new Button("OK");
        Button button2 = new Button("OPEN");
        Button button3 = new Button("CLOSE");
        button1.setEnabled(true);
        button2.setEnabled(false);
        fr.add(button1);
        fr.add(button2);
        fr.add(button3);
        fr.setSize(300,300);
        fr.setVisible(true);
    }
}
```

效果图：

![From_3](https://gitee.com/KawYang/Notes/raw/master/Image/Java/Form_3.png)

### $\color{#189}{登录页面}$

```java
public class Login {
    public static void main(String[] args) {
        JFrame fr = new JFrame("Login");
        fr.setSize(400,100);
        fr.setBackground(Color.cyan);
        //设置窗体在桌面上的位置
        fr.setLocation(300,300);
        //容器
        Container fr_container = fr.getContentPane();
        //设置布局
        fr_container.setLayout(new FlowLayout());
        fr_container.add(new JLabel("User"));
        fr_container.add(new JTextField("user1",10));
        fr_container.add(new JLabel("Passed"));
        fr_container.add(new JPasswordField("passed",10));
        fr_container.add(new JButton("OK"));
        fr_container.add(new JButton("Cancel"));
        fr.setVisible(true);
    }
}

```