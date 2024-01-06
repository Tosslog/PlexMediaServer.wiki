## N100工控主机 Esxi 直通核显+Plex Media Server+Debian+群晖 NFS
```
此篇文章比较长重在内容理解，看不懂照抄即可。
文中将出现 PMS 即 Plex Media Server 缩写 后续不在追述。
为什么用 ESXi+PMS+NFS？ 数据分离拆开比较方便互不影响。
为什么用 ESXi+PMS？ 因为我环境的问题 你可以不用ESXi 直接裸装linux
为什么用 linux？因为windows 我试过了没成功 而且windows 自身就要吃掉一大部分硬件资源
```

## 教程分为多个部分 文章末尾会有目前遇到的问题汇总。
```
1. 部分章节会有小节不在追述。
2. 部分章节中会出现环环相扣的情况 如某些配置需要再之前的环境配置完毕后
才可继续配置。
```

- Part 1.1 ESXi 的N100核显直通
- Part 1.2 虚拟机PCI设置

***

- Part 2.1 Debian12 安装 英特尔N100核显驱动
- Part 2.2 Debian12 中安装 PMS 服务

***

- Part 3.1 配置群晖 NFS 服务
- Part 3.2 配置群晖 NFS 文件夹权限与角色映射

***

- Part 4 Debian12 挂载群晖 NFS 路径

## Part 1.1 ESXi 的N100核显直通
![](https://github.com/Tosslog/PlexMediaServer/blob/main/img/wiki/%E5%85%B3%E4%BA%8E%E4%B8%80%E7%AF%87%20N100%20%E5%A6%82%E4%BD%95%E5%9C%A8%20ESXi+linux+PMS%E5%AE%9E%E7%8E%B0%E7%A1%AC%E8%A7%A3%20%E5%8F%AF%E4%BB%A5%E4%BD%9C%E4%B8%BA%E6%95%99%E7%A8%8B%E7%9A%84%E8%AE%B0%E5%BD%95/P1.1-ESXI-%E9%85%8D%E7%BD%AE%E7%9B%B4%E9%80%9A.png?raw=true)

## Part 1.2 虚拟机PCI设置
![](https://github.com/Tosslog/PlexMediaServer/blob/main/img/wiki/%E5%85%B3%E4%BA%8E%E4%B8%80%E7%AF%87%20N100%20%E5%A6%82%E4%BD%95%E5%9C%A8%20ESXi+linux+PMS%E5%AE%9E%E7%8E%B0%E7%A1%AC%E8%A7%A3%20%E5%8F%AF%E4%BB%A5%E4%BD%9C%E4%B8%BA%E6%95%99%E7%A8%8B%E7%9A%84%E8%AE%B0%E5%BD%95/P1.2-ESXI-%E9%85%8D%E7%BD%AE%E8%99%9A%E6%8B%9F%E6%9C%BA-1.png?raw=true)

![](https://github.com/Tosslog/PlexMediaServer/blob/main/img/wiki/%E5%85%B3%E4%BA%8E%E4%B8%80%E7%AF%87%20N100%20%E5%A6%82%E4%BD%95%E5%9C%A8%20ESXi+linux+PMS%E5%AE%9E%E7%8E%B0%E7%A1%AC%E8%A7%A3%20%E5%8F%AF%E4%BB%A5%E4%BD%9C%E4%B8%BA%E6%95%99%E7%A8%8B%E7%9A%84%E8%AE%B0%E5%BD%95/P1.2-ESXI-%E9%85%8D%E7%BD%AE%E8%99%9A%E6%8B%9F%E6%9C%BA-2.png?raw=true)

![](https://github.com/Tosslog/PlexMediaServer/blob/main/img/wiki/%E5%85%B3%E4%BA%8E%E4%B8%80%E7%AF%87%20N100%20%E5%A6%82%E4%BD%95%E5%9C%A8%20ESXi+linux+PMS%E5%AE%9E%E7%8E%B0%E7%A1%AC%E8%A7%A3%20%E5%8F%AF%E4%BB%A5%E4%BD%9C%E4%B8%BA%E6%95%99%E7%A8%8B%E7%9A%84%E8%AE%B0%E5%BD%95/P1.2-ESXI-%E9%85%8D%E7%BD%AE%E8%99%9A%E6%8B%9F%E6%9C%BA-3.png?raw=true)

![](https://github.com/Tosslog/PlexMediaServer/blob/main/img/wiki/%E5%85%B3%E4%BA%8E%E4%B8%80%E7%AF%87%20N100%20%E5%A6%82%E4%BD%95%E5%9C%A8%20ESXi+linux+PMS%E5%AE%9E%E7%8E%B0%E7%A1%AC%E8%A7%A3%20%E5%8F%AF%E4%BB%A5%E4%BD%9C%E4%B8%BA%E6%95%99%E7%A8%8B%E7%9A%84%E8%AE%B0%E5%BD%95/P1.2-ESXI-%E9%85%8D%E7%BD%AE%E8%99%9A%E6%8B%9F%E6%9C%BA-4.png?raw=true)

![](https://github.com/Tosslog/PlexMediaServer/blob/main/img/wiki/%E5%85%B3%E4%BA%8E%E4%B8%80%E7%AF%87%20N100%20%E5%A6%82%E4%BD%95%E5%9C%A8%20ESXi+linux+PMS%E5%AE%9E%E7%8E%B0%E7%A1%AC%E8%A7%A3%20%E5%8F%AF%E4%BB%A5%E4%BD%9C%E4%B8%BA%E6%95%99%E7%A8%8B%E7%9A%84%E8%AE%B0%E5%BD%95/P1.2-ESXI-%E9%85%8D%E7%BD%AE%E8%99%9A%E6%8B%9F%E6%9C%BA-5.png?raw=true)

## Part 2.1 Debian12 安装 英特尔N100核显驱动
```
# apt-get update && apt-get install intel-gpu-tools -y
```
### 检查GPU运行状态
```
# intel_gpu_top

intel-gpu-top: Intel Alderlake_n (Gen12) @ /dev/dri/card1 -    0/   0 MHz; 100% RC6;        0 irqs/s

         ENGINES     BUSY                                                              MI_SEMA MI_WAIT
       Render/3D    0.00% |                                                          |      0%      0%
         Blitter    0.00% |                                                          |      0%      0%
           Video    0.00% |                                                          |      0%      0%
    VideoEnhance    0.00% |                                                          |      0%      0%
```

## Part 2.2 Debian12 中安装 PMS 服务
参考文献(国外站):[Install-Plex-Media-Server-on-Debian-12-11-or-10-via-APT](https://www.linuxcapable.com/how-to-install-plex-media-server-on-debian-linux/#Install-Plex-Media-Server-on-Debian-12-11-or-10-via-APT)
- 在这里我将直接摘录原文中我所使用过的命令，有其他需求的请自行前往原文参考。
- 下面原文中都配有 sudo 如果你已经在 root用户下操作 请删除所有的 sudo 关键字

### 第 1 步：在安装 Plex 之前更新 Debian 系统
- 首先更新您的 Debian 系统，以确保安装过程顺利进行。这可确保所有现有软件包都是最新的：
```
# sudo apt update && sudo apt upgrade
```

### 第 2 步：为 Plex 安装初始必需的软件包
- Plex 安装需要一些额外的软件包。通过运行以下命令来安装它们：
- 这些软件包将提供用于处理 Plex 存储库的工具，包括安全连接和 GPG 密钥管理。
```
# sudo apt install dirmngr ca-certificates software-properties-common apt-transport-https curl -y
```

### 第 3 步：在 Debian 上导入 Plex APT 存储库
- 将 Plex 存储库添加到您的 Debian 系统，以从官方源代码安装 Plex。这可确保您使用 APT 软件包管理器直接从官方存储库安装和更新软件。
- 首先，打开终端并使用以下命令导入 Plex GPG 密钥：
- 此命令下载 Plex GPG 密钥，该密钥用于验证存储库中软件包的真实性。
```
# curl -fsSL https://downloads.plex.tv/plex-keys/PlexSign.key | gpg --dearmor | sudo tee /usr/share/keyrings/plex.gpg > /dev/null
```

- 接下来，将 Plex 存储库添加到您的系统中：
此命令在目录中创建一个新文件，其中包含有关 Plex 存储库的必要信息。sources.list.d
```
echo "deb [signed-by=/usr/share/keyrings/plex.gpg] https://downloads.plex.tv/repo/deb public main" | sudo tee /etc/apt/sources.list.d/plexmediaserver.list
```

### 第 4 步：在 Debian 上通过 APT 命令安装 Plex 媒体服务器
- 在安装 Plex 之前，请更新您的软件包索引以包含新添加的 Plex 存储库：
```
# sudo apt update
```
- 现在您可以使用以下命令在 Debian 上安装 Plex Media Server：
```
# sudo apt install plexmediaserver
```

```
在安装过程中，您可能会看到一个提示，询问您是否要将导入的存储库列表替换为 Plex。

键入“N”继续安装，因为您不想替换导入的存储库列表。这是因为正确的 GPG 签名密钥已经到位。
```

- 如果服务未处于活动状态，请使用以下命令启动 Plex Media Server：
```
# sudo systemctl start plexmediaserver
```
- 要确保 Plex Media Server 在系统启动时自动启动，请使用以下命令启用该服务：
```
# sudo systemctl enable plexmediaserver
```
- 取消 Plex Media Server 在系统启动时自动启动，请使用以下命令启用该服务：
```
systemctl disable plexmediaserver
```
- 如果出于任何原因需要重新启动 Plex Media Server 服务，请使用以下命令：
```
# sudo systemctl restart plexmediaserver
```

### 在 Debian 上更新 Plex 媒体服务器
- 使您的 Plex 媒体服务器保持最新状态，以确保您拥有最新功能、错误修复和安全补丁。
- 若要检查更新，请运行以下命令：
```
# sudo apt update
```

### 如果有可用的更新，请使用以下命令更新 Plex Media Server：upgrade
```
# sudo apt upgrade plexmediaserver
```
或者一次更新所有软件包以及 Plex Media Server：
```
# sudo apt upgrade
```

### 从 Debian 中删除 Plex 媒体服务器
- 如果您不再希望使用 Plex 并希望将其从 Debian 系统中删除，请按照以下步骤操作。
- 执行以下命令以从系统中删除 Plex Media Server：
```
# sudo apt remove plexmediaserver
```

## Part 3.1 配置群晖 NFS 服务
![](https://github.com/Tosslog/PlexMediaServer/blob/main/img/wiki/%E5%85%B3%E4%BA%8E%E4%B8%80%E7%AF%87%20N100%20%E5%A6%82%E4%BD%95%E5%9C%A8%20ESXi+linux+PMS%E5%AE%9E%E7%8E%B0%E7%A1%AC%E8%A7%A3%20%E5%8F%AF%E4%BB%A5%E4%BD%9C%E4%B8%BA%E6%95%99%E7%A8%8B%E7%9A%84%E8%AE%B0%E5%BD%95/P3.1-%E7%BE%A4%E6%99%96-NFS%E6%9C%8D%E5%8A%A1%E9%85%8D%E7%BD%AE-1.png?raw=true)

## Part 3.2 配置群晖 NFS 文件夹权限与角色映射
![](https://github.com/Tosslog/PlexMediaServer/blob/main/img/wiki/%E5%85%B3%E4%BA%8E%E4%B8%80%E7%AF%87%20N100%20%E5%A6%82%E4%BD%95%E5%9C%A8%20ESXi+linux+PMS%E5%AE%9E%E7%8E%B0%E7%A1%AC%E8%A7%A3%20%E5%8F%AF%E4%BB%A5%E4%BD%9C%E4%B8%BA%E6%95%99%E7%A8%8B%E7%9A%84%E8%AE%B0%E5%BD%95/P3.1-%E7%BE%A4%E6%99%96-NFS%E6%9C%8D%E5%8A%A1%E9%85%8D%E7%BD%AE-2.png?raw=true)

参考文献:[http://www.taodudu.cc/news/show-1036478.html?action=onClick](http://www.taodudu.cc/news/show-1036478.html?action=onClick)


## Part 4 Debian12 挂载群晖 NFS 路径
- 回到跟目录 开始操作
- 目录中有空格，尽量不要这样做，非要用空格需要加英文双引号""如 /mnt/"xxx xxx"/xxx
```
# apt update
# apt install nfs-common
# cd / 
# cd mnt
# markdir diskname (diskname是你想使用的映射盘名字)
# mount -t nfs 192.168.x.x:/volume1/Media/xxx /mnt/diskname
```
- /volume1/Media/xxx 是群晖的路径 具体可以在群晖中你想要共享的文件夹右键属性可以看到
- 查看挂载结果
```
# df -h
```
# 目前遇到的问题
## 服务器开机启动PMS 无法加载核显驱动 
- 问题分析：可能是因为启动主机时在核显驱动未加载完成PMS服务已经开始启动导致没有识别到核显驱动。
### 解决方案一：重启PMS服务
```
# systemctl restart plexmediaserver
```
### 解决方案二：延迟启动PMS服务 有待改进
1. 停止自动启动PMS服务
```
systemctl disable plexmediaserver
```
2. 在你方便找到的路径创建脚本
```
# vim pms_sleep_start.sh
```
3. 键入下面所有内容并保存shift+z+z 内容包含#
```
#!/bin/sh
sleep 180
systemctl start plexmediaserver
```
4. 赋予执行权限
```
# chmod +x pms_sleep_start.sh
```
5. 创建/etc/rc.local
```
# vim /etc/rc.local
```
6. 键入下面所有内容并保存shift+z+z 内容包含#
```
#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

nohup pms_sleep_start.sh &

exit 0
```
7. 赋予权限
```
# chmod a+x /etc/rc.local
```
8. 重启rc.local服务
```
# systemctl restart rc.local
```



