# 实验内容

## 1.详细记录实验所使用的无线网卡基本信息；

无线网卡正反面高清照片；

该网卡的硬件和软件特性支持情况；

## 2.使用 asciinema 记录一次典型的 airodump-ng 无线嗅探操作过程（限时 1分钟之内），在 markdown 实验报告中附上 private 分享链接；

开启监听模式；

channel hopping 模式抓包持续 10 秒左右；

指定 channel 抓包持续 10 秒左右，并记录抓包结果到文件供后续分析；

## 3.使用 Wireshark 的 802.11 PSK 解密功能解密分析一个包含「浏览器访问HTTP 明文通信网站的完整过程」的抓包结果文件；

SampleCaptures/wpa-Induction.pcap

SSID “Coherer”

password “Induction”

## 4.思考题

通过分析抓包保存的 pcap 文件：

查看统计当前信号覆盖范围内一共有多少独立的SSID？其中是否包括隐藏SSID？

SSID包含在哪些类型的802.11帧？

## 5.扩展：如何分析出一个指定手机在抓包时间窗口内在手机端的无线网络列表可以看到哪些SSID？这台手机尝试连接了哪些SSID？最终加入了哪些SSID？

# 实验步骤

## 1.详细记录实验所使用的无线网卡基本信息；

无线网卡正反面高清照片；

![1773905221969](image/README/1773905221969.png)

![1773905211949](image/README/1773905211949.png)

**该网卡的硬件和软件特性支持情况**

Ralink RT3070 网卡状态极佳，完整支持**监听模式**和 **数据包注入** ，能在 2.4GHz 频段捕获 WPA 握手包并发动攻击，驱动兼容性完美。

![1774504919148](image/README/1774504919148.png)

## 2.使用 asciinema 记录一次典型的 airodump-ng 无线嗅探操作过程（限时 1分钟之内），在 markdown 实验报告中附上 private 分享链接；

开启监听模式；

```
sudo airmon-ng check kill
sudo airmon-ng start wlan0
```

channel hopping 模式抓包持续 10 秒左右；

![1774506796086](image/README/1774506796086.png)

指定 channel 抓包持续 10 秒左右，并记录抓包结果到文件供后续分析；

![1774506804820](image/README/1774506804820.png)

## *3.使用 Wireshark 的 802.11 PSK 解密功能解密分析一个包含「浏览器访问HTTP 明文通信网站的完整过程」的抓包结果文件；

SampleCaptures/wpa-Induction.pcap

![1774506825296](image/README/1774506825296.png)

SSID “Coherer”

password “Induction”

![1774506850666](image/README/1774506850666.png)

## 4.思考题

通过分析抓包保存的 pcap 文件：

![1774506894160](image/README/1774506894160.png)

**查看统计当前信号覆盖范围内一共有多少独立的SSID？其中是否包括隐藏SSID？**

在过滤栏输入：`wlan.fc.type_subtype == 0x08`然后按回车。这将过滤出所有的 信标帧 。

观察 “IEEE 802.11 Wireless LAN management frame” 数据包的详细信息，展开 `802.11 Wireless Management`-> `Tagged Parameters`-> `SSID parameter set`。这里会显示 SSID。 如果此处显示 `SSID: <length: 0>`或为空，则代表这是一个隐藏 SSID 。

有1个，没隐藏SSID

**SSID包含在哪些类型的802.11帧？**

SSID 主要包含在以下类型的 802.11 管理帧中：

1. 信标帧 ：

* 帧类型/子类型 ：`0x08`(Beacon)
* 作用 ：接入点（AP）定期广播，宣告网络存在。这是获取 SSID 最主要、最直接的来源。 对于非隐藏网络，SSID 在此帧中明文传输 。

1. 探测请求帧 ：

* 帧类型/子类型 ：`0x04`(Probe Request)
* 作用 ：客户端设备主动发送，询问“附近是否有 SSID 为 ‘XXX’ 的网络？”。其中包含客户端想要连接的 SSID。 这是发现隐藏 SSID 的重要来源 ，因为客户端在请求中会直接说出隐藏网络的名称。

1. 探测响应帧 ：

* 帧类型/子类型 ：`0x05`(Probe Response)
* 作用 ：当 AP 收到一个探测请求，并且请求中的 SSID 与自己匹配（或请求是广播的）时，它会回复此帧。回复中包含自己的 SSID 和其他网络参数。

1. 关联请求帧 和  重关联请求帧 ：

   * 帧类型/子类型 ：`0x00`(Association Request), `0x02`(Reassociation Request)
   * 作用 ：客户端正式请求加入网络时发送。帧中必须包含目标网络的 SSID。 这是捕获隐藏 SSID 的另一个可靠方法 ，因为客户端在关联时必须明文提供 SSID。
