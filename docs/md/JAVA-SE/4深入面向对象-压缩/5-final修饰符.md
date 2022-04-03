# 五、final修饰符
## 1. 常量
- 在Java中，final关键字有最终的，不可修改的含义
- final关键字有三种用途，可以分别应用于变量、成员方法和类
- 如果将某个变量修饰为final，那么该变量就成为常量，一般语法：
````
【访问权限】 final 数据类型 常量名 = 值;
````
- 常量在声明时必须初始化，声明之后不能对其进行二次赋值，其后任何试图对常量进行赋值的语句都将报错
- 常量示例：
````java
public class FinalVal {
	final int i = 10; // 通过final说明i为常量，常量必须初始化
	public void foo() {
		i = 100; // 错误！任何视图为i赋值的操作都将报错
	}
}
````

## 2. final方法
- 如果将某个成员方法修饰为final，则意味着该方法不能被子类覆盖，这就和抽象方法必须由子类实现的规定互相矛盾，因此，final和abstract不能同时修饰一个方法
- final方法的一般声明格式是：
````
【访问权限】 final 返回值类型 方法名(参数列表) {
	...
}
````
- final方法示例：
````java
public class FinalMethod {
	public final void foo() { //foo方法为final方法，子类不能覆盖
	}
}

class FinalMethodSub extends FinalMethod {
	public void foo() { // 编译器报错，试图覆盖final方法！
	}
}
````

## 3. final类
- 如果将某个类修饰为final，则说明该类无法被继承，一般语法：
````
【访问权限】 final class 类名 {
	成员列表
}
````
- final类示例：
````java
public final class FinalClass { // FinalClass类为最终类，不能被继承

}

class FinalClassSub extends FinalClass { //报错，试图继承final类！

}
````
- Java中有一个最常用的final类：java.lang.String