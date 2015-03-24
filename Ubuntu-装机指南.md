# Ubuntu 装机指南

本文适用对象: SA

## 安装

按照安装说明即可。请注意如果RAID或LVM尝试失败，则务必不要浪费时间，使用默认的LVM分区即可。

安装时注意在选择软件时要使用空格选择openssh

## 网络

### dhcp

```
auto eth0
iface eth0 inet dhcp
```
注意把eth0换成实际的网卡名

### static

```
auto eth0
iface eth0 inet static
address xxx.xxx.xxx.xxx
netmask xxx.xxx.xxx.xxx
gateway xxx.xxx.xxx.xxx
dns-nameservers xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
```
## ssh

0. 首先添加ssh public key, 在`$HOME`下创建`.ssh`目录,并在`.ssh`目录中添加`authorized_keys`文件,文件内容为ssh public key.
0. 测试此时ssh登陆是否需要密码
0. 用root权限编辑`/etc/ssh/sshd_config`,找到`# PasswordAuthentication yes`改为`PasswordAuthentication no`
0. `sudo service ssh restart`,并在没有key的机器上尝试登陆,应当显示`Permission denied (publickey).`
0. 编辑`sshd_config`修改端口`Port 22`为其他端口

## 用户

### 添加用户
```
sudo adduser username
```

### 添加到sudo用户组
```
sudo adduser username sudo
```

注意,由于禁止了密码登陆,需要为该用户添加`.ssh/authorized_keys`, 添加时务必先`sudo su username`切换到该用户