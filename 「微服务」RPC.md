### RPC远程过程调用（Remote Proceduce Call）

![](https://github.com/love-somnus/interview/wiki/20180301164224990.png)

- RPC技术是指RPC协议：定义了rpc实现的规范，核心过程包括了客户端和服务端的`通讯协议`(tcp)、`寻址`、`数据序列化和反序列化`（**比如：Protobuf、Kryo、Hessian、Jackson 等，它们可以取代 Java 默认的序列化，从而提供更高效的性能**）。

**http、dubbo-rpc、rmi都属于rpc的其中一种协议**

![](https://github.com/love-somnus/interview/wiki/20180301164239237.png)

> 1. 地址：服务提供者地址；
> 2. 端口：协议指定开放的端口；
> 3. 运行服务:
>>- netty（默认）
>>- mina
>>- RMI 服务
>>- servlet 容器（jetty、Tomcat、Jboss）
> 4. 报文编码（编解码）：协议报文编码 。注①:http 报文编码 。注②:Dubbo 报文编码
> 5. dubbo序列化方式：
>>- Hessian2Serialization、(默认)
>>- DubboSerialization、
>>- JavaSerialization
>>- JsonSerialization

![](https://github.com/love-somnus/interview/wiki/20180301164312998.png)


**Dubbo中所支持RPC协议使用**

|名称 |实现描述 |连接描述 | 适用场景|
|---| ---|--- | ---|
|dubbo |传输服务: mina, netty(默认), grizzy <br> 序列化: dubbo, hessian2(默认), java, fastjson |单个长连接 <br>NIO异步传输 | 1、常规RPC调用 <br>2、传输数据量小 <br>3、提供者少于消费者|
|rmi |传输：java rmi 服务<br> 序列化：java原生二进制序列化 |多个短连接<br> BIO同步传输 |1、常规RPC调用 <br>2、与原RMI客户端集成 <br>3、可传少量文件 <br>4、不支持防火墙穿透|
|hessian |传输服务：servlet容器<br>序列化：hessian二进制序列化 |基于Http 协议传输<br>依懒servlet容器配置 | 1、提供者多于消费者<br>2、可传大字段和文件<br> 3、跨语言调用|
|http |传输服务：servlet容器<br>序列化：http表单 |依懒servlet容器配置 | 1、数据包大小混合|
|thrift |与thrift RPC 实现集成，并在其基础上修改了报文头 |长连接<br>NIO异步传输 | |

- RPC框架：对上述核心过程进行了封装，不需要开发人员自己去定义协议，实现序列化的细节工作，这样的组件称为RPC框架

>常见RPC框架有thrift、gRpc、dubbo、motan