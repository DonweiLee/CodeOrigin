# 五、Iterator
## 1. 迭代器模式
- 在代码开发过程中，集合对象内部结构常常变化各异。但对于这些集合对象，我们希望在不暴露其内部结构的同时，可以让外部客户代码`透明地访问`其中包含的元素
- 同时这种“透明遍历”也为“`同一种算法在多种集合对象上进行操作`”提供了可能。使用面向对象技术将这种遍历机制抽象为“`迭代器对象`”为“应对变化中的集合对象”提供了一种优雅的方法
- 迭代器是一种`标准的设计模式`：
	- 提供一种方法顺序访问一个聚合对象中各个元素, 而又不需暴露该对象的内部表示
   
- 迭代器模式角色组成：
	- 迭代器角色（Iterator）：
		- 迭代器角色负责定义访问和遍历元素的接口
	- 具体迭代器角色（Concrete Iterator）：
		- 具体迭代器角色要实现迭代器接口，并要记录遍历中的当前位置
	- 容器角色（Container）：
		- 容器角色负责提供创建具体迭代器角色的接口
	- 具体容器角色（Concrete Container）：
		- 具体容器角色实现创建具体迭代器角色的接口——这个具体迭代器角色于该容器的结构相关
- Iterator模式可以顺序的访问一个集合中的元素而不必暴露集合的内部情况，在本例中，老师（Teacher）给出了创建点名（Iterator）对象的接口，点名（Iterator）定义了遍历同学出勤情况所需的接口
- Iterator模式的优点是当（ConcreteTeacher）对象中有变化是，比如说同学出勤集合中有加入了新的同学，或减少同学时，这种改动对客户端是没有影响的

## 2. Iterator接口
- 由于Java中数据集合众多，而对数据集合的操作在很多时候都具有极大的共性，于是`Java采用了迭代器为各种集合提供公共的操作接口`
- 使用Java的迭代器iterator可以使得对集合容器的遍历操作完全与其底层相隔离，可以到达极好的解耦效果
- 从之前对迭代器模式的描述上来看，对于能够被迭代器遍历的集合而言（例如Collection），需要能够生成特定的迭代器，因此，JDK提供了Iterable接口，来声明构建迭代器的行为：
````java
public interface Iterable<T> {
	Iterator<T> iterator();
}
````
- Collection接口拓展了接口Iterable，根据以上的对Iterable接口的定义可以发现，其要求实现其的类都提供一个返回迭代器Iterator\<T\>对象的方法
- 自定义的集合类实现了Iterable接口并实现自定义的迭代器后也可以使用增强型for循环进行遍历
- 迭代器接口的声明如下：
````java
package java.util;
public interface Iterator<E> {
	boolean hasNext();
	E next();
	void remove();
}
````
- 对 collection 进行迭代的迭代器。迭代器取代了 Java Collections Framework 中的 Enumeration。迭代器与枚举有两点不同：
	- 迭代器允许调用者利用定义良好的语义`在迭代期间从迭代器所指向的 collection 移除元素`
	- 方法名称得到了改进
- 迭代器接口的方法声明：
![](image/sp220405_171316.png)
- 迭代器使用示例
````java
public class TestIterator {
	public static void main(String[] args) {
		List<Stirng> list = new ArrayList<String>();
		list.add("HELLO");
		list.add("WORLD");
		Iterator<String> it = list.iterator();
		while(it.hasNext()) {
			String str = it.next();
			System.out.println(str);
		}
	}
}
````
````
运行结果：
	HELLO
	WORLD
````

## 3. remove
- 需要注意，如果针对集合构建了迭代器，在使用该迭代器完成迭代之前对原始集合元素结构进行了修改（如删除了某一个元素），那么在迭代器的后续迭代过程中将抛出异常：
````java
public class TestIterator1 {
	public static void main(String[] args) {
		List<String> list = new ArrayList<String>();
		list.add("HELLO");
		list.add("WORLD");
		Iterator<String> it = list.iterator();
		list.remove(1); // 构建迭代器后对原始集合结构做出了修改
		// 仍然使用这个迭代器迭代
		while(it.hasNext()) {
			String str = it.next();
			System.out.println(str);
		}
	}
}
````
![](image/sp220405_171759.png)
- 在这种情况下，需要使用迭代器自身提供的remove方法移出元素：
````java
public class TestIterator2 {
	public static void main(String[] args) {
		List<String> list = new ArrayList<String>();
		list.add("HELLO");
		list.add("WORLD");
		Iterator<String> it = list.iterator();
		while(it.hasNext()) {
			String str = it.next();
			if(str.equals("WORLD")) {
				// 迭代器的remove操作删除的是最近一次由next操作获取的元素，而不是当前游标所指向的元素，因此要删除元素，一定要在next()方法之后
				it.remove();
			}
			System.out.println(str);
		}
		System.out.println("========");
		for(String str : list) {
			System.out.println(str);
		}
	}
}
````
````
运行结果：
	HELLO
	WORLD
	========
	HELLO
````