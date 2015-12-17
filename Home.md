Welcome to the clr-via-csharp-4th-edition-code wiki!


## CH24 运行时的序列化
主要内容：
### Quick Start
1. 序列化有3种，BinarySerializer， XmlSerializer，SoapSerializer
2. 可以把多个对象序列化到一个流中
3. 序列化过程包含了Type及其Assembly信息，因此需要强签名的类型，或者定义AssemblyResolve事件
### 控制序列化
1. 可以用NonSerialized标签来指定某些属性不被序列化
2. OnDeserialized, OnSerialized标签控制序列化过程
3. FormatterService 序列化的过程
4. 基于Iserializable接口实现的序列化
5. Streaming Context
6. 如果扩展序列化方式，用Surrogate来实现