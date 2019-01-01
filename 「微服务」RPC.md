### RPC远程过程调用（Remote Proceduce Call）

RPC技术是指RPC协议：定义了rpc实现的规范，核心过程包括了客户端和服务端的通讯协议、寻址、数据序列化和反序列化（**比如：Protobuf、Kryo、Hessian、Jackson 等，它们可以取代 Java 默认的序列化，从而提供更高效的性能**）。http、dubbo-rpc、rmi都属于rpc的其中一种协议

RPC框架：对上述核心过程进行了封装，不需要开发人员自己去定义协议，实现序列化的细节工作，这样的组件称为RPC框架

常见RPC框架有thrift、gRpc、dubbo、motan