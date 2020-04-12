2020-4-12 10:09:16
通用串行总线(USB)通信设备(Communication devices)的定义由三个类组成：

### 通信设备类(the Communication Device Class, CDC)：
设备级定义，被主机用于识别(确定)含有几种不同类型接口的通信设备。
CDC类是USB组织定义的一类专门给各种通信设备（电信通信设备和中速网络通信设备）使用的USB子类。根据CDC类所针对通信设备的不同，CDC类又被分成以下不同的模型：
1. USB传统纯电话业务（POTS）模型，
>>直接线控制模型（Direct Line Control Model）、抽象控制模型（Abstract Control Model）、USB电话模型（USB Telephone Model）。
2. USB ISDN模型
3. USB网络模型。

CDC协议并非试图去重定义已经存在的那些通信设备连接和控制标准，而是去定义了一种确定设备与主机应该使用哪种现有协议的机制.。CDC会尽可能的使用已存在的通信数据格式，而只是由USB通过恰当的描述符(descriptor)、接口(interface)和服务请求(request)定义去使这些数据格式能够在USB总线上传输。确切来说，CDC规范描述了了一种包含USB接口、数据结构和服务请求的框架，在该框架下种类繁多的通信设备能够被定义和实现。


### 通信接口类(the Communication Interface Class)
定义了一种通用机制，该机制可被用来使能处于USB总线上的所有类型的通信服务，即USB通信设备的控制功能。

### 数据接口类(the Data Interface Class)
定义了一种通用机制，当一种数据不符合任何类的要求时,该机制使这种数据传输能通过USB块传输或同步传输类型在USB总线上进行，即通过USB块传输或同步传输类型去实现任何类型的数据传输的机制。

