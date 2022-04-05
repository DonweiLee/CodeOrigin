# 三、UDP通讯
## 1. 利用DatagramSocket发送和接收UDP数据报
- Java语言中使用数据报(Datagram)进行基于UDP的网络编程；
- 数据报（Datagram）如同邮件系统，不能保证可靠的传输，而面向链接的TCP就好比打电话，双方能肯定对方接受到了信息；
- Java API中java.net包提供了DatagramSocket和DatagramPacket两个类，用来支持数据报通信；
- DatagramSocket用于在程序之间建立传送数据报的通信连接；
- DatagramPacket则用来表示一个数据报；
- 用数据报方式进行网络编程时，无论客户端还是服务器端都要建立一个DatagramSocket对象，用来接收或发送数据报，然后使用DatagramPacket类对象作为传输数据的载体；
- 客户端
````java
// 创建DatagramSocket对象，绑定端口3456
DatagramSocket sendSocket = new DatagramSocket(3456);
// 准备好要发送的数据，类型为byte[]
String string = "Hello,I come form ICSS!";
byte[] databyte = new byte[100];
databyte = string.getBytes();
// 创建数据报，封装了要发送的数据，数据长度，服务器地址，以及服务器端口为5000
DatagramPacket sendPacket = new DatagramPacket(databyte,
string.length(), InetAddress.getByName("127.0.0.1"), 5000);
// 使用DatagramSocket对象将数据报sendPacket发送到服务器
sendSocket.send(sendPacket);
System.out.println("发送数据:" + string);
````
- 服务端
````java
// 创建DatagramSocket对象，用来接收数据，端口为5000
DatagramSocket receiveSocket = new DatagramSocket(5000);
byte buf[] = new byte[1000];
DatagramPacket receivePacket = new DatagramPacket(buf, buf.length);
System.out.println("startinig to receive packet");
while (true) {
	// 使用DatagramSocket接收数据报
	receiveSocket.receive(receivePacket);
	// 解析数据报中的信息，获得主机名及端口、数据等
	String name = receivePacket.getAddress().toString();
	System.out.println("来自主机：" + name + "端口："+ receivePacket.getPort());
	String s = new String(receivePacket.getData(), 0, receivePacket.getLength());
	System.out.println("接收数据: " + s);
}
````