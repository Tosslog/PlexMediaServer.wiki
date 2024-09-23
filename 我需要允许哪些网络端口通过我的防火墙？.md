注意：本文讨论的是运行 Plex Media Server 的计算机本地防火墙中的端口。这不是讨论路由器上的端口。

确保防火墙允许的最重要端口是 Plex Media Server 用于通信的主 TCP 端口：

- TCP：32400（访问 Plex Media Server）[必需]

以下附加端口也在本地网络中用于不同的服务：

- UDP：1900（访问 Plex DLNA 服务器）
- UDP：5353（较旧的 Bonjour/Avahi 网络发现）
- TCP：8324（通过 Plex Companion 控制 Plex for Roku）
- UDP：32410、32412、32413、32414（当前 GDM 网络发现）
- TCP：32469（访问 Plex DLNA 服务器）