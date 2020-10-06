# Plex Dance

- 什么是Plex Dance？

Plex Dance是一套完整的操作流程让Plex完全清除库中元数据的缓存。用来解决搜刮中遇到的各种奇怪问题。

# 步骤
- 1、将库中需要清除缓存的内容移动到另一个非库的目录
- 2、执行扫描资料库文件
- 3、双清（设置-故障排除-优化数据库及清理软件包）
- 4、把第一步移走的内容移回原处
- 5、再次扫描资料库文件

# 增强版

如果以上方法没能解决搜刮问题，请使用以下方法：
- 1、将库中需要清除缓存的内容移动到另一个非库的目录
- 2、执行扫描资料库文件
- 3、双清（设置-故障排除-优化数据库及清理软件包）
- 4、停止plex服务
- 5、找到tmdb或者tvdb的缓存文件夹
## 以windows为例
```
TVDB：
C:\Users\你的用户名\AppData\Local\Plex Media Server\Plug-in Support\Caches\com.plexapp.agents.thetvdb

TMDB：
C:\Users\你的用户名\AppData\Local\Plex Media Server\Plug-in Support\Caches\com.plexapp.agents.themoviedb
 
备份后删除com.plexapp.agents.thetvdb或者com.plexapp.agents.themoviedb文件夹
```

- 6、启动plex服务
- 7、把第一步移走的内容移回原处
- 8、再次扫描资料库文件