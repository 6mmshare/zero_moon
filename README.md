# zero_moon

第一部分：在甲骨文云上生成 Moon 配置文件（约 2 分钟）请通过 SSH 工具登录您的甲骨文韩国服务器，直接一行一行复制运行以下命令：

1. 安装并加入您的网络
curl -s https://zerotier.com | sudo bash
sudo zerotier-cli join 你的16位Network_ID

获取甲骨文的 ZeroTier 10位设备ID输入以下命令查看状态：
sudo zerotier-cli status


3. 一键生成并自动配置 Moon 文件为了免去手动用 nano 缝缝补补改 JSON 文件的麻烦，我们直接用一行拼装命令，把您的甲骨文公网 IP 和刚才拿到的 10位设备ID 塞进配置文件（请把下面命令中大写的中文部分替换为您真实的参数，保留斜杠和9993）：
cd /var/lib/zerotier-one
sudo zerotier-idtool initmoon identity.public > moon.json
sudo sed -i 's/"stableEndpoints": \[]/"stableEndpoints": ["你的甲骨文公网IP\/9993"]/g' moon.json
sudo zerotier-idtool genmoon moon.json

4. 让配置生效并重启服务运行完上面的命令后，您的目录下会生成一个类似于 000000xxxxxxxxxx.moon 的文件。我们把它移动到专用文件夹并重启：
sudo mkdir -p moons.d
sudo mv 000000*.moon moons.d/
sudo systemctl restart zerotier-one

最关键的一步（不要漏掉）：请登录您的 甲骨文云网页控制台，进入“实例详情 -> 虚拟云网络 -> 安全列表 -> 入站规则”，务必添加一条规则：放行 UDP 协议的 9993 端口。如果甲骨文自身的云防火墙没开这个端口，Moon 节点将无法接收任何流量。


第二部分：让家里的 NAS（iStoreOS）抱上大腿（约 30 秒）回到您浏览器里那个 iStoreOS 的黑色内置终端命令行里，直接复制运行下面这一行命令（把其中的 xxxxxxxxxx 替换为您刚才记下的甲骨文 10位设备ID）：

zerotier-cli orbit xxxxxxxxxx xxxxxxxxxx
验证方法：输入 zerotier-cli listmoons，如果输出的列表中成功出现了您的甲骨文 ID，说明 NAS 端已经随时准备好让甲骨文代劳中转了。


第三部分：让您的 Windows 笔记本电脑关联 Moon（约 30 秒）回到您笔记本上那个已经用 管理员身份 打开的黑色 Windows PowerShell 窗口中，同样运行这行绑定命令（同样把 xxxxxxxxxx 换成甲骨文的 10位设备ID）：
zerotier-cli orbit xxxxxxxxxx xxxxxxxxxx


（最终热点测试）全部绑定好后，让笔记本继续保持连接 手机热点 状态。在笔记本的 PowerShell 窗口中输入：
zerotier-cli peers



