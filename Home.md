## Prepare
### java
#### 常规基础问题
##### String，StringBuilder,StringBuffer
- 都是final类，都不允许被继承；
- String类长度是不可变的，StringBuffer和StringBuilder类长度是可以改变的；
- StringBuffer类是线程安全的，StringBuilder不是线程安全的；
- **String**是不可变的对象，因此每次在对String类进行改变的时候都会生成一个新的string对象，然后将指针指向新的string对象，所以经常要改变字符串长度的话不要使用string，因为每次生成对象都会对系统性能产生影响，特别是当内存中引用的对象多了以后，JVM的GC就会开始工作，性能就会降低；
- 使用**StringBuffer**类时，每次都会对StringBuffer对象本身进行操作，而不是生成新的对象并改变对象引用，所以多数情况下推荐使用StringBuffer，特别是字符串对象经常要改变的情况
- **StringBuilder**是5.0新增的，此类提供一个与 StringBuffer 兼容的 API，但不保证同步。该类被设计用作 StringBuffer 的一个简易替换，用在字符串缓冲区被单个线程使用的时候（这种情况很普遍）。如果可能，建议优先采用该类，因为在大多数实现中，它比 StringBuffer 要快。两者的方法基本相同
- 在某些情况下，String对象的字符串拼接其实是被Java Compiler编译成了StringBuffer对象的拼接，所以这些时候String对象的速度并不会比StringBuffer对象慢
- 基本原则：如果要操作少量的数据，用String ；单线程操作大量数据，用StringBuilder ；多线程操作大量数据，用StringBuffer。
- 不要使用String类的”+”来进行频繁的拼接，因为那样的性能极差的，应该使用StringBuffer或StringBuilder类
- StringBuilder一般使用在方法内部来完成类似”+”功能，因为是线程不安全的，所以用完以后可以丢弃。StringBuffer主要用在全局变量中
##### [equals and ==](https://www.cnblogs.com/qianguyihao/p/3929585.html)
- 基础数据类型，== 比较的是他们的值
- 引用数据类型，== 比较的是他们在内存中的存放地址（堆内存地址）
- 对于引用数据类型，除非是同一个new出来的对象，他们的比较后的结果为true，否则比较后结果为false。因为每new一次，都会重新开辟堆内存空间。
- equals()这个方法的初始默认行为是比较对象的内存地址值，在一些类库当中这个方法被重写了，如String、Integer、Date，一般都是用来比较对象的成员变量值是否相同
##### static
- static关键字可以用来修饰代码块表示静态代码块，修饰成员变量表示全局静态成员变量，修饰方法表示静态方法，不能修饰普通类，可以修饰内部类
- static变量和普通成员变量区别
    - static变量属于类，不单属于任何对象；普通成员变量属于某个对象
    - static变量位于方法区；普通成员变量位于堆区。
    - static变量生命周期与类的生命周期相同；普通成员变量和其所属的对象的生命周期相同。
    - 在对象序列化时（Serializable），static变量会被排除在外（因为static变量是属于类的，不属于对象）
- 静态内部类
    - 非静态内部类对象持有外部类对象的引用（编译器会隐式地将外部类对象的引用作为内部类的构造器参数）；而静态内部类对象不会持有外部类对象的引用
- 静态方法
    - 在静态方法中不能访问类的非静态成员变量和非静态成员方法，因为非静态成员方法/变量都是必须依赖具体的对象才能够被调用
    - 非静态方法是可以访问静态方法与静态成员变量的。
- 静态变量
    - 静态变量属于类，在内存中只有一个复制，只要静态变量所在的类被加载，这个静态变量就会被分配空间，因此就可以被使用了
##### final，finally，finalize
- final
    -  如果一个类被声明为final,意味着它不能再派生新的子类，不能作为父类被继承；
    - 将变量或方法声明为final,可以保证他们使用中不被改变。被声明为final的变量必须在声明时给定初值，而以后的引用中只能读取，不可修改，被声明为final的方法也同样只能使用，不能重载。
- finally
    - 在异常处理时提供finally块来执行清楚操作。如果抛出一个异常，那么相匹配的catch语句就会执行，然后控制就会进入finally块，如果有的话。
    - finally的代码一定执行吗：不一定，finally块的执行时间点在try和catch中return语句的表达式值计算之后返回之前。 不论try和catch代码块中有没有return语句，执行顺序都是先计算try或catch中return语句的表达式的值并暂存，然后执行finally代码块。若finally代码块中无return，则返回之前try或catch中暂存的return语句的表达式的值；若finally代码块中有return，则直接就地返回。
