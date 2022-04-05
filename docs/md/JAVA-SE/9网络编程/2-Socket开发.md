# 二、Socket开发
## 1. Socket与ServerSocket通讯过程
- -ava语言对TCP协议网络通信使用java.net包中的Socket和ServerSocket进行支持；Socket被称为“套接字”，用来描述IP地址和端口；
- Socket与ServerSocket的通讯过程简要描述如下：
![](image/sp220405_174511.png)
- java.net.Socket类中的构造方法和常用方法：
![](image/sp220405_174553.png)
- java.net.ServerSocket类中的构造方法和常用方法：
![](image/sp220405_174631.png)
- 使用Socket与ServerSocket进行TCP协议通讯编程：
````java
// 客户端部分代码
public class ClientSocketTest {
	public static void main(String[] args) {
		// 创建Socket，指点ip，port
		Socket socket = new Socket("127.0.0.1", 4700);
		// 获得键盘输入
		BufferedReader sin = new BufferedReader(new InputStreamReader(System.in));
		// 获得基于Socket的输入流和输出流
		PrintWriter os = new PrintWriter(socket.getOutputStream());
		BufferedReader is = new BufferedReader(new InputStreamReader(socket.getInputStream()));
		String readline;
		readline = sin.readLine();
		// 向服务器写数据
		while(!readline.equals("exit")) {
			os.println(readline);
			os.flush();
			readline = sin.readLine();
		}
	}
}

````
````
运行结果：
	你好，服务器，我是客户端
	Server:你好，客户端，我是服务器
	你在干什么呢，服务器？
	Server:我在监听你的请求啊，哈哈哈
````
````java
// 服务端部分代码
public class ServerSocketTest {
	public static void main(String[] args) {
		try{
			ServerSocket server = null;
			try{
				// 创建ServerSocket对象，指定端口是4700
				server = new ServerSocket(4700);
				System.out.println("服务器启动成功");
			}catch(Exception e) {
				System.out.println("服务器启动出错");
			}
			Socket socket = null;
			try{
				// 调用ServerSocket的accept方法，可以接受客户端的请求
				socket = server.accept();
			}
		}catch(Exception e) {
			e.printStackTrace();
		}
	}
}
````
````
运行结果：
	服务器启动成功
	Client:你好，服务器，我是客户端
	你好，客户端，我是服务器
	Client:你在干什么呢，服务器？
	我在监听你的请求啊，哈哈哈
````

## 2. TCP通讯线程特性
- 基于TCP协议的通讯，客户端和服务器端都使用Socket对象获取输入流和输出流；使用IO流对象读写数据进行通讯；
- ServerSocket的accept方法是阻塞的，当服务器端接受了一个客户端请求建立连接后，就不会为其他客户端服务；如果需要服务器端为多个客户端服务，必须`为每个客户端启动一个新的线程`；
- 启动两个客户端，情况如下：
![](image/sp220405_175907.png)
- 基于TCP协议的通讯，客户端和服务器端都使用Socket对象获取输入流和输出流；使用IO流对象读写数据进行通讯；
- 如果需要服务器端为多个客户端服务，必须为每个客户端启动一个新的线程；
- 让我们编写一个存在问题的例子，以便说明该问题：
````java
private static ArrayList<Socket> socketsPool = new ArrayList<Socket>();
// 启动线程，在线程中处理请求
new Thread(new ThreadServer()).start();
// 调用ServerSocket的accept方法，可以接受客户端的请求，并返回当前的socket对象，加入到集合列表中
while(true) {
	socket = server.accept();
	socketsPool.add(socket);
}
````
- 如上所示，TCPServer02类，启动一个线程对每个客户端连接进行服务，同时在一个无限循环中接收客户端的请求，并把获得的socket对象存储在集合列表中；
- ThreadServer类负责处理客户端的请求：
````java
   
while (true) {
	//迭代列表中所有socket
	for (int i=0;i<socketspool.size();i++) {
		Socket socket=socketspool.get(i);
		DataInputStream is;
		try {
		//获得socket相关的输入流
		is = new DataInputStream(socket.getInputStream()); 
		//读客户端的信息
		line = is.readUTF();
		//在服务器端打印客户端传过来的信息
		System.out.println("Client:" + line);
	}
}
````
- 如上所示，ThreadServer类中，在一个无限循环中，迭代集合列表中的所有socket对象，读取客户端发过来的信息，并进行打印输出。
- TCPClient02类向服务器端发送消息：
````java
try {
	//创建Socket对象
	Socket socket = new Socket("127.0.0.1", 5700);
	//获得键盘输入流
	BufferedReader sin = new BufferedReader(new InputStreamReader(System.in));
	//获得与socket对象有关的输入输出流
	DataOutputStream os = new DataOutputStream(socket.getOutputStream());
	DataInputStream is = new DataInputStream(socket.getInputStream());
	String readline;
	// 向服务器写数据
	while (true) {
		readline = sin.readLine();
		System.out.println(readline);
		//向服务器写字符串
		os.writeUTF(readline);
	}
}
````
- 如上所示，TCPClient02类中，将键盘输入写到服务器端；
- 启动TCPServer02，运行2次TCPClient02，模拟2个客户端向服务器端发送消息：
![](image/sp220405_180527.png)
   
- 通过分析这个案例，可以发现：
	- 当服务器与客户端1建立连接后，当客户端1发送信息后，服务器端就会去读取信息；
	- 客户端2与服务器建立链接后，虽然可以发送消息，但是服务器却并未去读取；
	- 有当客户端1再次发送消息，服务器读取的时候，会同时读取到客户端2发送的1条消息；
- 结论：
	- 在一个线程里处理多个客户端请求会发生阻塞问题；
	- 如果要同时服务多个客户端，则必须为每个客户端启动一个线程提供服务；

## 3. 单一服务器对多客户端提供网络服务
- 实际编程中，我们通常需要一个服务器对多个客户端提供网络服务；
- 要实现一个服务器对多个客户端提供网络服务，则在接受请求后，启动一个独立线程为当前客户端服务即可；
![](image/sp220405_180633.png)
- 服务类TCPServer03，用来接收客户端的请求，并创建线程启动线程：
````java
ServerSocket server = null;
try{
	server = new ServerSocket(6700);
	System.out.println("服务器启动成功");
}catch(Exception e) {
	System.out.println("服务器启动出错");
}
Socket socket = null;
try{
	while(true) {
		socket = server.accept();
		MultiThreadServer st=new MultiThreadServer(socket);
		Thread thread=new Thread(st);
		clients.add(st);
		thread.start();
	}
}catch(Exception e) {
}
````
- 如上所示，TCPServer03类中，在无限循环中接收请求，创建线程并启动线程；
- 线程类MultiThreadServer，用来对客户端提供服务：
````java
is = new DataInputStream(socket.getInputStream());
os = new DataOutputStream(socket.getOutputStream());
while (true) {
	line = is.readUTF();
	System.out.println("Client "+socket.hashCode()+"说：" + line);
	TCPServer03.sendToAll("Client "+socket.hashCode()+"说:"+line);
	if (line.equals("exit")) {
		break;
	}
}
````
- 如上所示，MultiThreadServer类中，读取客户端发过来的信息，再群发到所有的客户端。
- 运行两次客户端TCPClient03类，模拟两个客户端对服务器端发送请求：
````java
Runnable runnable = new Runnable() {
	@Override
	public void run() {
		while (true) {
			try {
				String readline = is.readUTF();
				System.out.println(readline);
				if (readline.equals("exit")) {
					break;
				}
			}catch (Exception ex) {
				ex.printStackTrace();
			}
		}
	}
};
new Thread(runnable).start();
while (true) {
	readline = sin.readLine();
	os.writeUTF(readline);
}
````