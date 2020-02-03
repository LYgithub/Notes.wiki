# 技巧篇

## 一、三个数找出最大值

```java
    /**
     * 方法一、方法复杂，可拓展性低。
     * @param a
     * @param b
     * @param c
     * @return max
     */
    public static int max1(int a ,int b ,int c){
        if(a>b) {
            if (a > c) {
                return a;
            } else {
                return c;
            }
        }else{
            if(b > c){
                return b;
            }else {
                return c;
            }
        }
    }

    /**
     * 方法二、方法简单
     * @param a
     * @param b
     * @param c
     * @return  max
     */
    public static int max2(int a ,int b ,int c){
        if(a>b&& a>c){
            return a;
        }else if(b>c){
            return b;
        }else{
            return c;
        }
    }

    /**
     * 方法三、方法简单，可拓展性高
     * 运用选择排序的思想
     * @param a
     * @param b
     * @param c
     * @return max
     */

    public static int max3(int a ,int b ,int c){
        int max = a;
        if(max < b){
            max = b;
        }
        if(max < c){
            max = c;
        }
        return max;
    }
```

## 二、Java 的 contiune 的巧妙应用

```java
    /**
     * 计算1000 以内10个最大质数平均值
     */
    public static void number(){
        int sum =0,i = 0;
        outer:for(int j = 1000;j>2;j--){
            for(int x = 2;x<j/2;x++){
                if(j%x == 0){
                    continue outer;
                }
            }
            i++;
            sum += j;
            if(i<10){
                //1 - 9 9个数
                System.out.print(j + "+");
            }else{
                //第 10 个数
                System.out.println(j +"="+sum);
                break;
            }
        }
    }
```

## 三、最大公约数

### 辗转相除法

不需要m 大于 n
测试程序：

```java
public class String_1 {
    public static void main(String[] args) {
        System.out.println("开始测试...");
        test();

        System.out.println("finish");
    }
    /**
     *
     * @param m
     * @param n
     * @return
     */
    public static int gys(int m,int n){
        if(m<n){
            int temp = m;m = n; n = temp;
        }
        int t ;
        do{
            t = m%n;
            m = n;
            n = t;
        }while(t!=0);
        return m;
    }
    public static void test(){
        int i = 1000;
        for (int ix = 1; ix < i; ix++) {
            System.out.println(ix+"测试中。。。");
            for (int j = 1;j<i;j++){
                if(gys(ix,j) != gys(j,ix)){
                    System.out.println(ix+"与"+j+"的最大公约数为："+gys(ix,j));
                    System.out.println(j+"与"+ix+"的最大公约数为："+gys(ix,j));
                }

            }
        }
    }
}
```

---

辗转相除法：

```java
    public int gys(int m,int n){
        int t ;
        do{
            t = m%n;
            m = n;
            n = t;
        }while(t!=0);
        return m;
    }
```

1-999 之间两两相互取余 结果不想等的概率 99.9%
只有当i和j想等时，相互取余想等都为0

```java
public static void test(){
        int sum = 0;
        for(int i=1;i<1000;i++){
            for (int j= 1;j<1000;j++){
                if(i%j == j%i && i!=j){
                    System.out.println(i + "%" + j +"="+ (i%j));
                    System.out.println(j + "%" + i +"="+ (j%i));
                    System.out.println("---");
                    sum ++;
                }
            }
    }
        System.out.println(sum);
        String df  = new DecimalFormat("#.00").format(sum/(999*999.0)*100);
        System.out.println(df+ "%");
    }
```

## 四、转化成十六进制

```java
    public static String change(int a){
        StringBuffer b = new StringBuffer();
        int n;
        do{
            n = a%16;
            if(n< 10 ){
                b.insert(0,n);
            }
            else {
                b.insert(0,(char)(n-10+'A'));
            }
            a/=16;
        }while (a!=0);
        return b.toString();
    }
```
