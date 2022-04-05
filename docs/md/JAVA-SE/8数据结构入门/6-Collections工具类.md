# 六、Collections工具类
## 1. 对象集合排序
- 和Arrays.sort()方法一样，Collections类也提供了sort()方法对集合内部中的元素按照元素的自然排序方式进行排序：
![](image/sp220405_172218.png)
- 对象集合排序示例
````java
static class User implements java.lang.Comparable<User> { // 实现自然排序比较器
	String name;
	int age;
	// 排序比较规则
	public int compareTo(User that) {
		return age- that.age;
	}
	public User(String name, int age) {
		this.name = name;
		this.age = age;
	}
	public String toString() {
		return name + "[" + age + "]";
	}
	public static void main(String[] args) {
		List<User> ulist = new ArrayList<User>();
		ulist.add(new User("Jerry", 26));
		ulist.add(new User("Tom", 31));
		ulist.add(new User("Jim", 12));
		ulist.add(new User("Eric", 30));
		java.util.Collections.sort(ulist); // 排序
		for(User u : ulist) {
			System.out.println(u);
		}
	}
}
````
````
运行结果：
	Jim[12]
	Jerry[26]
	Eric[30]
	Tom[31]
````
- 当然，我们也可以在调用sort方法时指定比较器

## 2. 线程安全的集合版本
- 集合框架中的新工具大多是非同步的，如果在并发环境中直接访问可能会导致各种问题，而Vector、Hashtable等老旧工具还继续保留的主要原因是维持向下兼容，因此我们希望能够获取新的集合工具的线程安全版本，而Collections工具类则为我们提供了这方面的支持
- Collections获取线程安全集合的重要方法：
![](image/sp220405_172738.png)
