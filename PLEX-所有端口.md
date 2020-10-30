# 最重要端口是Plex Media Server用于通信的主要TCP端口
TCP：32400（用于访问Plex Media Server）[必需]

# 以下端口也用于不同的服务：
- UDP：1900（用于访问Plex DLNA服务器）
- TCP：3005（用于通过Plex Companion控制Plex家庭影院）
- UDP：5353（用于较早的Bonjour / Avahi网络发现）
- TCP：8324（用于通过Plex Companion控制Roku的Plex）
- UDP：32410、32412、32413、32414（用于当前的GDM网络发现）
- TCP：32469（用于访问Plex DLNA服务器）