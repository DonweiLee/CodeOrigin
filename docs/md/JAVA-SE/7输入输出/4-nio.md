# 四、nio
## 1. nio与io的区别
- NIO和IO之间最大的区别是：`IO是面向流的，NIO是面向块（缓冲区）的`
- Java IO面向流意味着每次从流中读一个或多个字节，直至读取所有字节，它们没有被缓存在任何地方。此外，它不能前后移动流中的数据。如果需要前后移动从流中读取的数据，需要先将它缓存到一个缓冲区。 Java NIO的缓冲导向方法略有不同。数据读取到一个它稍后处理的缓冲区，需要时可在缓冲区中前后移动。这就增加了处理过程中的灵活性

## 2. Buffer
- Java NIO中的Buffer用于和NIO通道进行交互。数据是从通道读入缓冲区，从缓冲区写入到通道中的
- 缓冲区本质上是一块可以写入数据，然后可以从中读取数据的内存。这块内存被包装成NIO Buffer对象，并提供了一组方法，用来方便的访问该块内存

## 3. Channel
- Java NIO的通道类似流，但又有些不同：
	- 既可以从通道中读取数据，又可以写数据到通道。但流的读写通常是单向的
	- 通道可以异步地读写
	- 通道中的数据总是要先读到一个Buffer，或者总是要从一个Buffer中写入
- 利用NIO进行文件拷贝的示例
````java
public class FileCopyWithNIO {
	public void saveToFileSystem(File src, File dist) {
		try{
			FileInputStream fis = new FileInputStream(src);
			FileOutputStream fos = new FileOutputStream(dist);
			FileChannel inChannel = fis.getChannel();
			FileChannel outChannel = fos.getChannel();
			inChannel.transferTo(0, inChannel.size(), outChannel);
			inChannel.close();
			outChannel.close();
			fis.close();
			fos.close();
		}catch(Exception e) {
			e.printStackTrace();
		}
	}
}
````

## 4. 事件及nio的非阻塞读取
- Java NIO的事件选择器允许一个单独的线程来监视多个输入通道，你可以注册多个通道使用一个选择器，然后使用一个单独的线程来“选择”通道：这些通道里已经有可以处理的输入，或者选择已准备写入的通道。这种选择机制，使得一个单独的线程很容易来管理多个通道
- 由于有了事件选择器，因此NIO可以以非阻塞的方式读取数据
- NIO的这些特性在网络通讯方面非常有用，后续将在网络章节利用示例为大家具体介绍非阻塞的网络IO操作