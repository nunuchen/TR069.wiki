Study for TR069 stack

- 輔助SW RD在軟體進入QA cycle之前做系統功能整合性測試, 測試內容包含
* 分享器功能, NAT/port forwarding/firewall/parental control
* Web UI
* WiFi
* Performance
* ALG
* DSL/GPON
* TR69/TR98/TR181
* IPv6


針對
* TR-069 Amendment 6, CPE WAN Management Protocol, Broadband Forum, April 2018.
* TR-098 Amendment 2 Corrigendum 1, Internet Gateway Device Data Model for TR-069, Broadband Forum, December 2014.
* TR-181 Issue 2 Amendment 13, Device Data Model, Broadband Forum, September 2019.



from : [[http://www.cash.idv.tw/wordpress/2012/02/25/tr-069-%E5%B0%8F%E8%A8%BB%E8%A7%A3/|小註解]]
TR 069是DSL Fourm提出来的一种协议，即CWMP协议，主要是对 用户终端设备的管理。
其功能主要有两块组成ACS(Auto Config Server)和CPE(Customer Pression Equalment)。其具体功能请参考TR-069协议，网络上也有介绍，在此不再多说了。
最近公司接到了一个项目，主要是对电信的AP(Access Point)设备进行性能监控和管理。我也是项目组的开发人员，主要是负责ACS的搭建。
根据协议的描述 CPE会定时呼叫ACS,ACS也可以呼叫CPE。ACS呼叫CPE的时候，其实是
向CPE发送一个ConnectionRequest,经过授权认证等过程后，CPE会发个Inform给ACS,
其中包含了EventCode，根据EnventCode我们就可已知道是CPE主动呼叫的,还是ACS呼叫后，CPE才建立的连接。TR-069规定响应ACS的呼叫后的Inform Event Code是6 Connection Request。
我也是第一次进行通信方面的开发，以前没有接触过的东西。首先得要下个协议，在这里我有个感受，就是要下个原版的TR-069协议，自己去慢慢的理解，不懂单词要查，虽然是全英文的，但是也是最权威的，也是原滋原味的。
可能看了协议后会觉得很蒙，很多代名词都不懂。SOAP,RPC。SOAP和PRC感觉有点像WebService,其实我也没有webservice的开发经验，但是我觉得在TR-069协议中，ACS 通过SOAP协议指定要调用CPE的哪些方法，以及需要的参数。然后通过RPC在CPE端执行指定的方法，返回方法执行后的结果。然后在通过SOAP协议返回执行后的结果给CPE。
假如A系统有个查询手机号码的归属地的功能，那么B系统中也要实现这个功能，那么两个系统可以通过通信的方式进行数据交互。B系统通过SOAP协议指定需要执行的功能（方法）和参数（手机号码），然后发送给A系统。A系统接受了SOAP协议包含的XML，开始解析，然后调用自身的method，然后将执行后的结果封装成XML 格式的数据后发给B系统，B系统解析后获取执行的结果。总之，最重要的是通信。


ACS和CPE都是支持HTTP协议，所有ACS只需要有HTTP容器就可以了。所以很自然的，我们就想到了Servlet来实现。我也不知道是啥格式的XML,但是公司催的紧，所有赶紧开工了。既然不知道怎么实现，但是CPE会定时呼叫的，所有先把它呼叫后的东西接收过来看看，到底是什么。
