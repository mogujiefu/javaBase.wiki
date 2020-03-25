# 1. final：

final可以修饰：属性，方法，类，局部变量（方法中的变量）

final修饰的属性的初始化可以在编译期，也可以在运行期，初始化后不能被改变。

final修饰的属性跟具体对象有关，在运行期初始化的final属性，不同对象可以有不同的值。

final修饰的属性表明是一个常数（创建后不能被修改）。

final修饰的方法表示该方法在子类中不能被重写，final修饰的类表示该类不能被继承。

对于基本类型数据，final会将值变为一个常数（创建后不能被修改）；但是对于对象句柄（亦可称作引用或者指针），final会将句柄变为一个常数（进行声明时，必须将句柄初始化到一个具体的对象。而且不能再将句柄指向另一个对象。但是，对象的本身是可以修改的。这一限制也适用于数组，数组也属于对象，数组本身也是可以修改的。方法参数中的final句柄，意味着在该方法内部，我们不能改变参数句柄指向的实际东西，也就是说在方法内部不能给形参句柄再另外赋值）。

# 2. static：

static可以修饰：属性，方法，代码段，内部类（静态内部类或嵌套内部类）

static修饰的属性的初始化在编译期（类加载的时候），初始化后能改变。

static修饰的属性所有对象都只有一个值。

static修饰的属性强调它们只有一个。

static修饰的属性、方法、代码段跟该类的具体对象无关，不创建对象也能调用static修饰的属性、方法等

static和“this、super”势不两立，static跟具体对象无关，而this、super正好跟具体对象有关。

static不可以修饰局部变量。

# 3. static final和final static：

static final和final static没什么区别，一般static写在前面。

static final：

static修饰的属性强调它们只有一个，final修饰的属性表明是一个常数（创建后不能被修改）。static final修饰的属性表示一旦给值，就不可修改，并且可以通过类名访问。

static final也可以修饰方法，表示该方法不能重写，可以在不new对象的情况下调用。

很多时候会容易把static和final关键字混淆，static作用于成员变量用来表示只保存一份副本，而final的作用是用来保证变量不可变。看下面这个例子：
```java 
public class Guatu {

    public final double i = Math.random();
    public static double j = Math.random();

}
```

```java
public class Demo {

    public static void main(String[] args) {

        Guatu guatu1 = new Guatu();
        Guatu guatu2 = new Guatu();

        System.out.println("第1次，i=" + guatu1.i);
        System.out.println("第2次，i=" + guatu2.i);
        System.out.println("第1次，j=" + guatu1.j);
        System.out.println("第2次，j=" + guatu2.j);


    }
}

```
在上面结果未输出之前，大家可以猜测一下，2次i，j输出的值是否一致？
==================================================================
运行一次，结果：
第1次，i=0.6650146878074094
第2次，i=0.48300489987414363
第1次，j=0.7284162601407699
第2次，j=0.7284162601407699

运行这段代码就会发现，每次打印的两个j值都是一样的，而i的值却是不同的。

# 4. 为什么需要将Logger对象声明为private static final类型的？
举例：
```java
@Controller
public class JspController {
    private static final Logger logger = LoggerFactory.getLogger(JspController.class);

    @RequestMapping("/jspIndex")
    public String jspIndex() {

        logger.info("springboot 集成logger 日志成功!!!");

        return "jspIndex";
    }

}
```
