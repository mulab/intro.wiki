# TBD

## Machine Setup

按照[Ubuntu 装机指南](https://github.com/mulab/intro/wiki/Ubuntu-%E8%A3%85%E6%9C%BA%E6%8C%87%E5%8D%97) 进行机器安装.

## Network Setup

如果所有的host machine在同一个局域网并且相互都可以访问到, 跳过此步.

否则, 首先选择一台主机按照[VPN 指南](https://github.com/mulab/intro/wiki/VPN%E6%8C%87%E5%8D%97) 中的[Server](https://github.com/mulab/intro/wiki/VPN%E6%8C%87%E5%8D%97#server)一节安装VPN server(在Docker容器中)

对其他的主机, 按照如下步骤修改docker的bridge ip范围, 这是为了让多台host machine之间的docker网络能够通过vpn共享所必需的.

1. 修改`/etc/default/docker` 加入`DOCKER_OPTS="--bip 10.0.0.1/16"` (假设该台host machine的docker网段为10.0.0.0-10.0.255.255, 网关地址为10.0.0.1)
2. 停止docker服务.`sudo service docker stop`.
3. 安装`brctl`,`sudo apt-get install bridge-utils`
4. 清除旧有的nat规则`iptables -t nat -F`
5. 删除docker0,`sudo ifconfig docker0 down`,`sudo brctl delbr docker0`
6. 启动docker, `sudo service docker start`
7. `docker ps`和`ifconfig`确认docker daemon启动并且ip正确.

[参考](https://docs.docker.com/articles/networking/) #Customizing docker0

然后按照[VPN 指南](https://github.com/mulab/intro/wiki/VPN%E6%8C%87%E5%8D%97) 中的[配置client和server子网互访](https://github.com/mulab/intro/wiki/VPN%E6%8C%87%E5%8D%97#%E9%85%8D%E7%BD%AEclient%E5%92%8Cserver%E5%AD%90%E7%BD%91%E4%BA%92%E8%AE%BF)设置多台host machine的docker网络互相访问