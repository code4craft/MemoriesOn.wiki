Java VM相关
-------
讨论组：

[http://hllvm.group.iteye.com/](http://hllvm.group.iteye.com/)

RednaxelaFX活跃的组，质量很高

### Java如何debug:

JPDA:

[http://www.ibm.com/developerworks/cn/java/j-lo-jpda1/](http://www.ibm.com/developerworks/cn/java/j-lo-jpda1/)

### Java如何设置agent:

JDK5:
[http://blog.csdn.net/qyongkang/article/details/7799603](http://blog.csdn.net/qyongkang/article/details/7799603)

JDK6:
AttachAPI 可动态触发
[http://qyongkang.iteye.com/blog/1628000](http://qyongkang.iteye.com/blog/1628000)


### Java如何操作bytecode:

ASM

javassist

aspectj(涉及部分bytecode的操作)

### Java中的socks代理

OIO可用：

	-DsocksProxyHost=127.0.0.1 -DsocksProxyPort=40310

NIO无法享受这个代理

我写了一个javaagent来完成这个事，具体来说就是将SPI中得SelectorPrivider实现换成自己定制的实现。

[mocksocks](https://github.com/code4craft/mocksocks)
	
### JVM学习资料

[为什么不要读HotSpot源码](http://www.slideshare.net/RednaxelaFX/hotspot-vm20120303)

[Maxine VM](http://file.ithome.com.tw/20130806/A2-1425%20-%201510.pdf)

[简单VM的实现](http://hllvm.group.iteye.com/group/topic/38476)

[MaxineVM](https://wikis.oracle.com/display/MaxineVM/Home)

[ajvm](https://github.com/cloudsec/ajvm) 阿里云的哥们写的一个简单VM实现

[http://club.alibabatech.org/articles.htm](http://club.alibabatech.org/articles.htm) 笔记

### HotSpot后门

Serviceability Agent

[http://rednaxelafx.iteye.com/blog/727938](http://rednaxelafx.iteye.com/blog/727938)