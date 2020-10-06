- Plex Media Server的主要数据目录位置将根据您的操作系统而有所不同。以下是默认位置。
# Windows
```
On Windows, the content is located inside of the user directory.

在Windows上，内容位于用户目录内
```
```
%LOCALAPPDATA%\Plex Media Server
```
# OS X
```
Using the Finder’s “Go” menu, select Go To Folder… then enter the following in the dialog box that pops up:

使用Finder的“转到”菜单，选择“转到文件夹...”，然后在弹出的对话框中输入以下内容：
```
```
~/Library/Application Support/Plex Media Server/
```
# Linux and Other Devices
## General
```
In general, the location for the various Linux versions of Plex Media Server will be found under:

通常，可以在以下位置找到各种Linux版本的Plex Media Server的位置：
```
```
$PLEX_HOME/Library/Application Support/Plex Media Server/
```
## ASUSTOR
```
/volume1/Plex/Library
```
## Debian, Fedora, CentOS, Ubuntu
```
/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/
```
## FreeBSD
```
/usr/local/plexdata/Plex Media Server/
```
## FreeNAS
```
${JAIL_ROOT}/var/db/plexdata/Plex Media Server/
```

## NVIDIA SHIELD
```
In a default instal