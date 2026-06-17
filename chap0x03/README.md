# Evil Twin 攻击实验报告

## 实验目的

1. 理解 Evil Twin 攻击的原理和实现方式
2. 掌握使用 hostapd 和 dnsmasq 搭建软 AP 的方法
3. 学习无线网络流量捕获和分析技术
4. 了解 DNS 查询监控和中间人攻击的实现机制

## 实验原理

### Evil Twin 攻击概述

Evil Twin（邪恶双子）攻击是一种无线网络攻击方式，攻击者创建一个与合法无线网络相同或相似的虚假接入点，诱使受害者连接到该虚假网络，从而实施中间人攻击、流量窃听、数据篡改等恶意行为。

## 实验步骤

### 环境准备

#### 检查网卡是否支持 AP 模式

```bash
iw list
```

查看输出中的 `Supported interface modes` 部分，确认包含 `* AP` 字样：

```
Supported interface modes:
 * IBSS
 * managed
 * AP
 * AP/VLAN
 * monitor
```
![1775115486919](image/readme/1775115486919.png)

#### 安装必要软件

```bash
apt-get update
apt-get install -y hostapd dnsmasq
```
![1775115510169](image/readme/1775115510169.png)
### 配置 hostapd

创建 hostapd 配置文件 `/etc/hostapd/hostapd.conf`：

```bash
cat << EOF > /etc/hostapd/hostapd.conf
ssid=just_a_joke
wpa_passphrase=JokePassword
interface=wlan0
auth_algs=3
channel=6
driver=nl80211
hw_mode=g
logger_stdout=-1
logger_stdout_level=2
max_num_sta=5
rsn_pairwise=CCMP
wpa=2
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP CCMP
EOF
```
![1775116197692](image/readme/1775116197692.png)
**配置参数说明：**

| 参数               | 说明                 |
| ---------------- | ------------------ |
| `ssid`           | 无线网络名称             |
| `wpa_passphrase` | WPA 密码             |
| `interface`      | 无线网卡接口名称           |
| `channel`        | 无线信道（1-14）         |
| `driver`         | 驱动程序（通常为 nl80211）  |
| `hw_mode`        | 硬件模式（g 表示 802.11g） |
| `max_num_sta`    | 最大连接设备数            |
| `wpa`            | WPA 版本（2 表示 WPA2）  |

### 配置 dnsmasq

#### 备份原配置文件

```bash
cp /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
```

#### 创建新配置文件

```bash
cat << EOF > /etc/dnsmasq.conf
log-facility=/var/log/dnsmasq.log
#address=/#/10.10.10.1
#address=/google.com/10.10.10.1
interface=wlan0
dhcp-range=10.10.10.10,10.10.10.250,12h
dhcp-option=3,10.10.10.1
dhcp-option=6,10.10.10.1
#no-resolv
log-queries
EOF
```
![1775716414003](image/readme/1775716414003.png)
**配置参数说明：**

| 参数              | 说明            |
| --------------- | ------------- |
| `log-facility`  | 日志文件路径        |
| `interface`     | 监听的网络接口       |
| `dhcp-range`    | DHCP 地址池范围和租期 |
| `dhcp-option=3` | 设置网关地址        |
| `dhcp-option=6` | 设置 DNS 服务器地址  |
| `log-queries`   | 记录 DNS 查询日志   |

#### 启动 dnsmasq 服务

```bash
service dnsmasq start
```
![1775715149948](image/readme/1775715149948.png)
### 配置网络

#### 配置无线网卡 IP 地址

```bash
ifconfig wlan0 up
ifconfig wlan0 10.10.10.1/24
```
![1775716377542](image/readme/1775716377542.png)
#### 配置防火墙和流量转发

```bash
# 清空现有规则
iptables -t nat -F
iptables -F

# 配置 NAT 规则
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT
![1775715539266](image/readme/1775715539266.png)
# 开启 IP 转发
echo '1' > /proc/sys/net/ipv4/ip_forward
```
![1775715552104](image/readme/1775715552104.png)
**规则说明：**

- `MASQUERADE`：动态 NAT，将 wlan0 的流量通过 eth0 转发出去
- `FORWARD`：允许从 wlan0 到 eth0 的数据包转发
- `ip_forward`：启用 Linux 内核的 IPv4 数据包转发功能

### 启动 Evil Twin AP

#### 启动 hostapd（调试模式）

```bash
hostapd -d /etc/hostapd/hostapd.conf
```
![1775716588087](image/readme/1775716588087.png)
参数说明：

- `-d`：启用调试输出
- `-dd`：更详细的调试输出

#### 开始抓包（新终端窗口）

```bash
tcpdump -i wlan0 -w wlan0.pcap
```
通过 Wireshark 打开 `wlan0.pcap` 文件，可以分析：
![1775716540281](image/readme/1775716540281.png)