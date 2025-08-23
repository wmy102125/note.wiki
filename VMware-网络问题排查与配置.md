## VMware安装
https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion
会跳转到BROADCOM账号和密码详见我自己的邮箱
https://access.broadcom.com/default/ui/v1/signin/verify/
<img width="1632" height="645" alt="image" src="https://github.com/user-attachments/assets/bb3519e6-5730-48f5-8e4d-e2bf4baecec3" />
<img width="1734" height="651" alt="image" src="https://github.com/user-attachments/assets/cc86da9f-fd67-4797-892b-2276e333a1e0" />
<img width="1896" height="759" alt="image" src="https://github.com/user-attachments/assets/ba65081c-6d17-457b-b1d0-a8a273d7e7c6" />
我的是windows系统
如果是iso的选择这个去下载
<img width="1920" height="990" alt="image" src="https://github.com/user-attachments/assets/d71c907c-8959-43b8-9b6c-d7b246df9647" />
我刚点进来的时候，这个下载按钮点不动，那是因为I agreee这个里面的内容没有看，所以这个选项没有勾选的原因
<img width="1854" height="710" alt="image" src="https://github.com/user-attachments/assets/176bcc02-7893-4401-8b84-e1f1c793f17a" />
<img width="1701" height="291" alt="image" src="https://github.com/user-attachments/assets/e1a96dee-2775-45ff-bb62-d7fc610b0ba5" />
点击I agree后面超链接进去看完里面的内容，这个按钮才会可选，选上之后就能点击下载了，如果还不行就点进去把里面内容的子链接也点进去翻一遍
下载完成后直接双击.exe的安装
#下载linux操作系统我下载的ubuntu
https://ubuntu.com/download/desktop
<img width="2783" height="1703" alt="image" src="https://github.com/user-attachments/assets/c37f6cb3-cf30-456f-b69d-23f7748e0c68" />
这里我的版本号是22.0的我这个抄袭别人的图
<img width="947" height="894" alt="image" src="https://github.com/user-attachments/assets/1d5bf590-73a4-4b07-9e75-99a7ddf3a017" />
<img width="947" height="894" alt="image" src="https://github.com/user-attachments/assets/423f85e9-a6c5-4c33-8206-b096d791f10a" />
<img width="947" height="894" alt="image" src="https://github.com/user-attachments/assets/df8f44d1-be9b-4cfe-80cf-1c7bafe74246" />
<img width="947" height="894" alt="image" src="https://github.com/user-attachments/assets/16c35364-1803-4cc6-bb75-c7cd6a0df34a" />
我的项目需要内存8G的
<img width="1041" height="996" alt="image" src="https://github.com/user-attachments/assets/03b34bd4-2a4a-4f3a-a1f5-4531fce6a0ae" />
接下来重要的是网络设置了，如果用的是自己家的网或者是有线就很方便，直接选择网络设置桥接模式
桥接：可以共享主机的网络，如果主机网络挂了vpn，是可以走vpn的
NAT：使用主机网络，但是走不了vpn
<img width="947" height="894" alt="image" src="https://github.com/user-attachments/assets/c0195835-2101-488e-b02b-776b8c993122" />
<img width="947" height="894" alt="image" src="https://github.com/user-attachments/assets/dcc25079-5acb-4d7b-937d-f630ffe98610" />
<img width="947" height="894" alt="image" src="https://github.com/user-attachments/assets/5f3eb35c-cb14-4019-83a8-9448fcb54a6f" />
自己的vpn首先要检查下是否开启了监听所有ip端口的选项，我的vpn工具是clash，我一开这个选项没有打开，在虚拟机那边的浏览器就没法访问外网
<img width="1262" height="828" alt="image" src="https://github.com/user-attachments/assets/9478ef1d-8190-43ee-b6d4-015bf2e5a179" />
## 虚拟机的浏览器设置
<img width="1257" height="627" alt="image" src="https://github.com/user-attachments/assets/15e86fb9-0ee4-4d81-8d3b-bf42d1eb7b9e" />
<img width="1116" height="681" alt="image" src="https://github.com/user-attachments/assets/d487ce09-e02c-4498-8b11-e1cb0227f49d" />

No proxy for

``
localhost;127.*;10.*;172.16.*;172.17.*;172.18.*;172.19.*;172.20.*;172.21.*;172.22.*;172.23.*;172.24.*;172.25.*;172.26.*;172.27.*;172.28.*;172.29.*;172.30.*;172.31.*;192.168.*
``

以上完成后，虚拟机的浏览器可以访问外网了
如果是自己家的网络，这样设置就可以了，自己主机能访问vpn，那么虚拟机也可以访问vpn走外网
但是我的情况不行，我用的公司的wifi，公司Wi-Fi网络启用了 **AP隔离**，导致桥接模式失败。虚拟机无法作为独立设备与网络中的其他设备（包括主机）通信
因为公司网络怎么配置都不行，所以猜测启动了AP隔离
我打开terminal终端输入命令开始curl -I https://www.google.com发现没有curl命令，sudo apt curl 下载不下来
说明我没有外网，我先curl用国内镜像下载下来，继续后续步骤进行外网访问的设置

解决方案：虚拟机NAT+在虚拟机里设置HTTP/HTTPS代理，让所有外网请求走主机VPN
<img width="1056" height="972" alt="image" src="https://github.com/user-attachments/assets/c968777f-369b-48b8-b0f4-d99f9a893435" />
在主机windows下查看局域网ip，我的主机ip是10.56.68.20

``ipconfig``

<img width="942" height="1005" alt="image" src="https://github.com/user-attachments/assets/f35da11e-caf1-4b7a-90c4-e7ac69330fd7" />
## 在虚拟机中配置代理

``
export http_proxy="http://10.56.68.20:7890"
export https_proxy="http://10.56.68.20:7890"
``

再次测试curl -I https://www.google.com还是不行，需要加上我们主机ip

``
curl -x http://10.56.68.20 -I https://www.google.com 
``
成功

为了方便使用，直接配置个脚本来执行虚拟机的代理配置




