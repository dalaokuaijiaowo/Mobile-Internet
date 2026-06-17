# 实验4

## 实验内容

完成 ex-1.py 至 ex-6.py 的运行
完成 ex-1.py 至 ex-6.py 的代码功能描述及关键功能逐行注释说明
代码功能描述：请描述各脚本的输入及输出，以及整个脚本的功能
关键功能逐行注释说明：对于各脚本中的关键步骤，增加注释说明其功能和各参数含义

## 实验步骤
事先开启网卡监听
![1778134959663](image/readme/1778134959663.png)

### ex-1.py

```python
import sys
from scapy.all import *

def PacketHandler(pkt):
    print(pkt.summary())

sniff(
    iface=sys.argv[1],
    count=int(sys.argv[2]),
    prn=PacketHandler
)
```
**功能**：
- 监听网络接口，捕获指定数量的数据包，并打印每个数据包的摘要信息。

**逐行解释**：
1. `import sys`：导入 `sys` 模块，用于读取命令行参数。
2. `from scapy.all import *`：导入 Scapy 库的所有功能，用于网络数据包处理。
3. `def PacketHandler(pkt)`：定义一个函数，用于处理捕获到的数据包。
4. `print(pkt.summary())`：打印数据包的摘要信息。
5. `sniff(...)`：
   - `iface=sys.argv[1]`：指定监听的网络接口。
   - `count=int(sys.argv[2])`：指定捕获的数据包数量。
   - `prn=PacketHandler`：捕获到的数据包将传递给 `PacketHandler` 函数处理。

![1778134819606](image/readme/1778134819606.png)

### ex-2.py

```python
#!/usr/bin/env python3
import sys
from scapy.all import *

def PacketHandler(pkt):
    if pkt.haslayer(Dot11):
        print(pkt.summary())
    else:
        print("Not an 802.11 pkt")

sniff(
    iface=sys.argv[1],
    count=int(sys.argv[2]),
    prn=PacketHandler,
    monitor=True
)
```
**功能**：
- 监听无线网络接口，捕获指定数量的数据包，判断是否为 802.11 数据包并打印摘要。

**逐行解释**：
1. `if pkt.haslayer(Dot11)`：检查数据包是否包含 802.11 层。
2. `print(pkt.summary())`：如果是 802.11 数据包，打印其摘要。
3. `print("Not an 802.11 pkt")`：否则，打印提示信息。
4. `monitor=True`：启用监听模式，用于捕获无线数据包。

![1778134835327](image/readme/1778134835327.png)

### ex-3.py

```python
#!/usr/bin/env python3
import sys
from scapy.all import *

devices = set()

def PacketHandler(pkt):
    if pkt.haslayer(Dot11):
        dot11_layer = pkt.getlayer(Dot11)

        if dot11_layer.addr2 and dot11_layer.addr2 not in devices:
            devices.add(dot11_layer.addr2)

            frame_type = dot11_layer.payload.name if dot11_layer.payload else "Unknown"

            print(len(devices), dot11_layer.addr2, frame_type)

sniff(
    iface=sys.argv[1],
    count=int(sys.argv[2]),
    prn=PacketHandler,
    monitor=True
)
```
**功能**：
- 捕获无线数据包，记录并打印唯一设备的 MAC 地址及帧类型。

**逐行解释**：
1. `devices = set()`：初始化一个集合，用于存储唯一的设备 MAC 地址。
2. `dot11_layer.addr2`：获取发送方的 MAC 地址。
3. `frame_type = dot11_layer.payload.name`：获取帧的类型。
4. `print(len(devices), dot11_layer.addr2, frame_type)`：打印设备数量、MAC 地址和帧类型。

![1778134849512](image/readme/1778134849512.png)
![1778134855771](image/readme/1778134855771.png)

### ex-4.py

```python
#!/usr/bin/env python3
import sys
from scapy.all import *

ssids = set()

def PacketHandler(pkt):
    if not pkt.haslayer(Dot11Beacon):
        return

    dot11 = pkt[Dot11]
    elt = pkt.getlayer(Dot11Elt)

    while elt:
        if elt.ID == 0 and elt.info:  # SSID element
            ssid = elt.info.decode(errors="ignore")

            if ssid and ssid not in ssids:
                ssids.add(ssid)
                print(len(ssids), dot11.addr3, ssid)

        elt = elt.getnext(Dot11Elt)

sniff(
    iface=sys.argv[1],
    count=int(sys.argv[2]),
    prn=PacketHandler,
    monitor=True
)
```
**功能**：
- 捕获无线数据包，提取并打印唯一的 SSID 和对应的 BSSID。

**逐行解释**：
1. `if not pkt.haslayer(Dot11Beacon)`：检查数据包是否为 Beacon 帧。
2. `elt.ID == 0`：检查是否为 SSID 元素。
3. `ssid = elt.info.decode(errors="ignore")`：解码 SSID 信息。
4. `print(len(ssids), dot11.addr3, ssid)`：打印 SSID 数量、BSSID 和 SSID。

![1778134867553](image/readme/1778134867553.png)

### ex-5.py

```python
#!/usr/bin/env python3
import sys
from scapy.all import *

client_probes = set()

def PacketHandler(pkt):
    if not pkt.haslayer(Dot11ProbeReq):
        return

    client_mac = pkt[Dot11].addr2
    elt = pkt.getlayer(Dot11Elt)

    while elt:
        if elt.ID == 0 and elt.info:  # SSID field
            ssid = elt.info.decode(errors="ignore")

            if client_mac and ssid:
                entry = (client_mac, ssid)

                if entry not in client_probes:
                    client_probes.add(entry)
                    print(f"[+] New Probe: {client_mac} -> {ssid}")

        elt = elt.getnext(Dot11Elt)

    # 每抓到一个包就刷新一次表格（可选）
    print("\n-------- Client Probes Table --------")
    for idx, (mac, ssid) in enumerate(client_probes, start=1):
        print(f"{idx:02d} {mac}  ->  {ssid}")
    print("--------------------------------------\n")

sniff(
    iface=sys.argv
)
```
**功能**：
- 捕获 Probe Request 数据包，记录并打印客户端的 MAC 地址和探测的 SSID。

**逐行解释**：
1. `if not pkt.haslayer(Dot11ProbeReq)`：检查是否为 Probe Request 数据包。
2. `entry = (client_mac, ssid)`：创建客户端 MAC 和 SSID 的元组。
3. `client_probes.add(entry)`：将新探测记录添加到集合中。
4. `print(...)`：打印探测记录表。

![1778134926969](image/readme/1778134926969.png)

### ex-6.py

```python
#!/usr/bin/env python3
import sys
from scapy.all import *

hidden_ssid_aps = set()

def PacketHandler(pkt):
    # 发现隐藏 SSID（空 SSID 的 Beacon）
    if pkt.haslayer(Dot11Beacon):
        bssid = pkt[Dot11].addr3
        elt = pkt.getlayer(Dot11Elt)

        ssid = None
        while elt:
            if elt.ID == 0:
                ssid = elt.info
                break
            elt = elt.getnext(Dot11Elt)

        if ssid is not None and len(ssid) == 0:
            if bssid not in hidden_ssid_aps:
                hidden_ssid_aps.add(bssid)
                print(f"[+] Hidden SSID AP found: {bssid}")

    # 尝试解隐藏 SSID（Probe Response）
    elif pkt.haslayer(Dot11ProbeResp):
        bssid = pkt[Dot11].addr3

        if bssid in hidden_ssid_aps:
            elt = pkt.getlayer(Dot11Elt)
            while elt:
                if elt.ID == 0 and elt.info and len(elt.info) > 0:
                    revealed_ssid = elt.info.decode(errors="ignore")
                    print(f"[!] Hidden SSID Revealed: {revealed_ssid} ({bssid})")
                    break
                elt = elt.getnext(Dot11Elt)


sniff(
    iface=sys.argv[1],
    count=int(sys.argv[2]),
    prn=PacketHandler,
    monitor=True
)
```
**功能**：
- 发现隐藏的 SSID，并尝试通过 Probe Response 数据包解码隐藏的 SSID。

**逐行解释**：
1. `if pkt.haslayer(Dot11Beacon)`：检查是否为 Beacon 帧。
2. `if len(ssid) == 0`：判断 SSID 是否为空（隐藏）。
3. `if pkt.haslayer(Dot11ProbeResp)`：检查是否为 Probe Response 数据包。
4. `revealed_ssid = elt.info.decode(errors="ignore")`：解码隐藏的 SSID 并打印。

![1778134877225](image/readme/1778134877225.png)