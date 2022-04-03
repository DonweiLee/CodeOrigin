# 二、Exception的层次关系
## 1. API中标准异常的继承树关系
- API中标准异常的顶级父类是Throwable类；
- Throwable类有两个子类：Exception和Error；所有异常都是Exception类的直接或间接子类；所有错误都是Error的直接或间接子类；
![](image/sp220403_204915.png)

## 2. 运行时异常与非运行时异常的区别
- Exception有很多子类；这些子类又可以分为两大类；
- 即**运行时异常**和**非运行时异常**;RuntimeException的子类都是运行时异常，其他的都是非运行时异常；
![](image/sp220403_205056.png)
- 运行时异常：也称为非检测异常（unchecked Exception）， 这些异常在编译期不检测，程序中可以选择处理，也可以不处理。如果不处理运行时会中断，但是编译没问题；
- 非运行时异常：也称为检测异常（checked Exception）, 是必须进行处理的异常，如果不处理，将发生编译期错误；
````java
public static void main(String[] args) {
	// 除数为0，会有数学异常，但是数学异常是运行期异常，所以编译期不检测，可以不处理也不报错
	System.out.println(100/0);	
	// 下面代码会有文件没找到异常，是非运行期异常，在编译期检测，不处理就报编译错误
	FileReader fr = new FileReader(new File("a.txt"));
}
````

## 3. 常见运行时异常的概念（空指针、数学、格式、造型）
- 运行时异常经常在编程时发生，了解每种异常的概念有助于高效调试程序；
- RuntimeException的子类都是运行时异常；
![](image/sp220403_205442.png)

**NullPointerException-空指针异常**
- 发生前提：当对一个空对象，即没有初始化，依然为null的对象调用属性或方法时；
````java
public static void main(String[] args) {
	String s = null;
	// s目前为null，调用其方法，就会发生空指针异常
	System.out.println(s.length());	
}
````
![](image/sp220403_205642.png)

**ArithmeticException-数学异常**
- 发生前提：整数除以0时发生
````java
public static void main(String[] args) {
	// 浮点数除以0不会发生数学异常
	System.out.println(10.0/0);	
	// 整数除以0会发生数学异常
	System.out.println(10/0);
}
````
![](image/sp220403_205908.png)

**IndexOutOfBoundsException**：
- 索引越界异常，包括字符串索引StringIndexOutOfBoundsException和数组索引ArrayIndexOutOfBoundsException两种；
- 发生前提：当访问字符串中的字符或者数组中的元素，超过了其长度时；
````java
public static void main(String[] args) {
	String s = "hello";
	int[] a = new int[3];
	// 数组长度为3，索引最大值为2，访问第3个，将发生索引越界异常
	System.out.println(a[3]);
	// 字符串长度为5，索引最大值为4，访问第5个字符，将发生索引越界异常
	System.out.println(s.charAt(5));
}
````
![](image/sp220403_210429.png)
![](image/sp220403_210455.png)

**NumberFormatException-数字格式异常**
- 发生前提：当把一个字符串转换成数字时，字符串内容不是数字时发生；
````java
public static void main(String[] args) {
	String s = "abc";
	System.out.println(Integer.parseInt(s));	
}
````
![](image/sp220403_210623.png)

**ClassCastException-类型转换异常**
- 发生前提：把父类对象转换成不相关的子类类型时；
````java
public static void main(String[] args) {
	Object o = new Object();
	// o是父类型Object的对象，String是它的子类，父类对象不能强制转换为子类
	String s = (String)o;	
}
````
![](image/sp220403_210845.png)

## 4. 非运行时异常在编译期检测的特性
- 前面演示了几种常见的运行时异常，可见编译期的时候根本不需要任何处理，编译通过，不过在运行时抛出异常，中断执行；
- 而运行时异常恰恰相反，在编译期就会被检测，并强制处理，不处理发生编译错误；