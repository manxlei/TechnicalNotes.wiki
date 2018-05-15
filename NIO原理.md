Good Article:

Netty原理剖析
https://blog.csdn.net/excellentyuxiao/article/details/53390408

NIO是Reactor模式：
结构上有点类似生产者和消费者模型，即一个或多个生产者将事件放入一个Queue中，而一个或者多个消费者主动的从这个队列中poll事件来处理；而Reactor模式则没有Queue来做缓冲
