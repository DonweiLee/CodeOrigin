# 六、static
## 1. staic成员特征
- 有些属性是群体中每个个体共享取值的，比如：
![](image/sp220403_143305.png)
- 很明显，全世界的人对应的种群属性应该保持一致
- 如果保持之前每个对象维护自己属性副本的认知，那么考虑以下情况：
- 某一天生物学家宣布，人类的种群归属名称应该有一个细微的调整，那么所有对象的种群属性值都需要修改为新值，考虑到现在地球上有70亿人口…
--- 
- 同样的，为了满足封装性要求，我们应该在类中提供一个修改种群属性的方法，而之前方法调用也依赖于对象，再一次面对70亿次的方法调用…
- 如果必须这样才能完成此类程序功能的编写，世界上还能剩下一个程序员算我输…
- 那么采用何种策略能够解决这种让所有人尴尬症都犯了的问题呢？
--- 
- 针对一个类所有对象的共性属性，Java采用static成员完成统一调用
- static 在变量或方法之前，表明它们是属于类的，称为类方法（静态方法）或类变量（静态变量）。若无static修饰，则是实例方法和实例变量
- 和类的其他成员属性不同，static成员并不存放在对象对应的堆空间中，通过对JVM的分析发现，其会将static成员存放在方法区中，每个对象的相应static共享同一段内存
- static成员的特征可以用如下的示意图描述：
![](image/sp220403_143502.png)

## 2. static属性
- 在成员变量前加static关键字，可以将其声明为静态成员变量
- 如果类中成员变量被定义为静态，那么不论有多少个对象，静态成员变量只有一份内存拷贝，即所有对象共享该成员变量
- 静态成员变量的作用域只在类内部，但其生命周期却贯穿整个程序
- 在没有实例化对象时，可以通过类名访问静态成员变量
- 也可以通过对象访问静态成员变量，但不论使用的是哪个对象，访问到的都是同一个变量(因此建议不管是否有对象均由类名调用，更符合逻辑)
- static属性示例
````java
public class StaticTest {
	public static void main(String[] args) {
		Cat cat = null;
		for(int i=1; i<5; i++) {
			cat = new Cat();
			new Dog();
		}
		System.out.println(cat.couter);
		System.out.println(Dog.couter);
	}
}
class Cat {
	public int counter = 0;
	public Cat() {
		counter++;
	}
}
class Dog {
	public static int counter = 0; // 静态成员，所有对象共享，因此每构建一个对象后该计数器累加
	public Dog() {
		counter++;
	}
}
````
````
运行结果：
	1
	5
````

## 3. static final 常量
- 可以将static和final联合起来使用
- 当一个变量被static和final共同修饰时，其和仅用static修饰的变量的差异在于声明时必须初始化，而且在整个程序生命周期内不能再对这个变量进行二次赋值
- static final常量通常用于保存整个应用程序共享的常量值，例如：
````java
public static final String APP_NAME = "OA System @Nirvana";
````

## 4. static方法
- 在成员方法前加static关键字，可以将其声明为静态成员方法
- 静态成员方法只能对方法自生的局部变量或类的静态成员变量进行操作
- 静态成员方法没有this引用
- 和静态成员变量一样，可以通过类名或对象访问静态成员方法（建议使用类名）
- static方法示例：
````java
public class HumanStatic {
	public static String population = "灵长目，人科人属";
	
	// static方法只能操作方法自身的局部变量或类的static成员
	public static void setPopulation(String new Population) {
		population = new Population;
	}
	
	public static void main(String[] args) {
		// 通过类名直接调用static方法
		HumanStatic.setPopulation("灵长目，类人猿科人属");
		System.out.println(HumanStatic.population);
	}
}
````
````
运行结果：
	灵长目，类人猿科人属
````

## 5. static方法和实例方法之间互相调用的情况
- 实例方法中可以直接调用static方法
- static方法中无法直接调用本类中声明的其他实例方法，如果需要调用，只能在方法体中构建本类的对象，然后利用该对象调用实例方法
- static方法可以直接调用本类中声明的其他static方法
- 实例方法中可以直接访问static成员变量而static方法中不能直接访问非static的成员变量

## 6. static import
- JDK1.5中引入了“Static Import”机制，借助这一机制，可以用略掉所在的类或接口名的方式，来使用静态成员
- 之前我们是这样调用静态方法的：
````java
public class StaticTmporTest {
	public static void main(String[] args) {
		System.out.println(Math.abs(-100));
	}
}
````
- 现在可以这么简化：
````java
// static import后可以省略类名直接使用导入的成员
import static java.lang.Math.abs;

public class StaticTmporTest {
	public static void main(String[] args) {
		System.out.println(abs(-100));
	}
}
````
- static import也可以使用通配符，如import static java.lang.Math.*表示导入Math类中所有的静态成员
- 使用import static语句，可以导入一个类里的一切被static修饰的东西，包括变量、常量、方法和内类
- 去掉静态成员前面的类型名，固然有助于在频繁调用时显得简洁，但是同时也失去了关于“这个东西在哪里定义”的提示信息，增加了阅读理解的麻烦。如果导入的来源很著名（比如java.lang.Math），或者来源的总数比较少，这个问题并不严重；但是在不属于这两种的情况下，这就不是基本可以忽略的问题了
--- 
- Static Import不能突破Java语言中原有的访问控制机制的限制，不过也并不在这方面增加新的约束。原来有权限访问的静态成员，都可以被导入和使用；而原来无权限访问的静态成员，用了这个方法之后也仍然是不能访问
- 不同的类（接口）可以包括名称相同的静态成员。因此，在进行Static Import的时候，可能会出现“两个语句导入同名的静态成员”的情况。在这种时候，Java会这样来加以处理：
	- 如果两个语句都是精确导入的形式，或者都是按需导入的形式，那么会造成编译错误。
	- 如果一个语句采用精确导入的形式，一个采用通配符*按需导入的形式，那么采用精确导入的形式的一个有效。
- 如果两个同名的静态成员一个是属性，而另一个是方法，那么因为使用时的写法有差异，不会造成任何的冲突

## 7. this为什么不能在static方法中使用
- 之所以在非静态方法中可以使用this，是因为非静态方法参数传递时，有一个隐式参数this，这个this就是调用该方法的对象本身比如：
````java
Object 0 = new Object();
o.toString();
````
- 实际上是有参数传递的toString(Object this),且o == this这样在非静态方法中就可以通过this来得到调用对象的其他成员和方法，私有成员的也行
- 静态方法是属于类而并不属于某个对象。其在加载类时就已经被虚拟机初始化，此时不存在任何对象的概念，所以没有办法传递隐式参数this，自然也就不能通过this调用对象本身了，    但这并不意味这不能调用非静态域。我们可以通过显示参数传递来做到这一点