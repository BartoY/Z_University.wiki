# 聊天室设计

## 界面设计

聊天框界面如下图所示：

![聊天框界面](https://github.com/BartoY/image/blob/main/image-20210225164931302.png)

## 聊天室功能

本设计需实现客户端和服务端之间的通信，程序分为服务器端和客户端，即两个main class。

每个客户端先连接服务器，然后任意客户端发消息，都会经过服务器处理，然后服务器将消息分发个每个连接上的客户端。

客户端可以持续不断的给服务器发送消息，中间不能丢失任何一条信息。

客户端的聊天记录框也可以实时更新大家发送的最新消息。

**界面设计分为三个布局**：

首先是聊天内容框，该部分采用创建滚动面板，并将文本域放入其中。

然后是消息输入框，采用的是文本域。

最后有一个发送按钮，用来将输入框中的内容发送到其他端，并将发送的内容展示在聊天框中。

## 整体思路

本次聊天器设计为两个客户端进行聊天，两个客户端通过服务器进行通信，客户端A和客户端B分别将所要发送的消息发至服务器，服务器再将接收到的消息分别进行转发。

* 采用C/S模式（客户端/服务器）
* 客户端与服务器的连接，使用套接字建立TCP连接
* 客户端方面：客户端在与服务器建立连接后，通过Socket对象获取输入输出流从而与服务器端进行通信
* 服务器方面：服务器端的套接字ServerSocket对象在调用accept()方法监听客户端的连接，当与客户端成功建立连接后，返回Socket对象，从而利用该Socket对象获取输入输出流进而与客户端通信

## 通信过程

第一步：创建一个简单的服务器，能将客户机发来的字符串显示出来，并且再回送给客户机
Java中编写网络通信程序，就必须用到java.net包下面的API； 在指定端口上创建一个java.net.ServerSocket对象。

```java
	ServerSocket serverSocket = new ServerSocket(5000);
```

第二步：当服务器创建成功后，要让服务器进入等待状态，等待其它的客户机来连结它。

```java
	Socket clientSocket = serverSocket.accept();
```

第三步：通过client对象得到输入/输出流

```
	this.socket = clientSocket;
	InputStreamReader inputStreamReader = new InputStreamReader(socket.getInputStream());
	reader = new BufferedReader(inputStreamReader);
```

第四步：根据输入流对象读取数据，向输出流对象写入数据，读到的，即是客户机发来的，写出的即是发给客户机的。	

![image-20210317200534177](https://github.com/BartoY/image/blob/main/image-20210313162204459.png)

## 类间关系图

![image-20210313112400013](https://github.com/BartoY/image/blob/main/image-20210313112400013.png)

