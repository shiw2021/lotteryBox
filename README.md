小火箭网络共享
0. 连接同一个wifi。如果对方是网线台式机（无Wi-Fi），判断和操作难度都很大，直接放弃。
1. 获取小火箭的ip和端口。 通过app设置：设置-代理-代理共享-启用共享-打开， 复制ip+端口， 关闭https解密。 具体看下面三张截图
<img width="1018" height="1024" alt="image" src="https://github.com/user-attachments/assets/70501774-4a5e-4a2a-b90c-84019a4ea5fd" />
<img width="1024" height="980" alt="image" src="https://github.com/user-attachments/assets/03dfe353-7688-4d65-879a-9f4e1e45b775" />
<img width="1024" height="793" alt="image" src="https://github.com/user-attachments/assets/0bcaf45e-686d-4c59-878f-4cd3b3eb07da" />


2. 确认其他电脑能ping到小火箭的ip（有些公司内网会禁用设备之间通信，如果不通就没意义继续了）
让对方打开终端，ping xx.xx.xx.xx 

3. 小火箭保持vpn开启、电脑开启。下面等同事配置好代理，对方的网络会完全依赖我们的电脑vpn

4. 同事在自己的电脑上配置系统/wifi代理
4.1 同事是 mac：wifi内配置http+https代理到小火箭ip+port。


4.2 同事是windows（联想/Thinkpad）：系统设置-网络-代理：配置ip+port

5. 如果两个电脑的连接中断（小火箭电脑关机） 同事配置的代理ip无法连接，会无法联网，让同事将代理关闭即可。
