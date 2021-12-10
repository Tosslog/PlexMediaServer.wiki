- 注:下面所说的{X}为替换标识
# 媒体数据库
- [![](https://img.shields.io/badge/IMDB-com-E6B91E?logo=imdb&style=flat-square)](https://www.imdb.com/)
- [![](https://img.shields.io/badge/TMDB-org-01D277?logo=the-movie-database&style=flat-square)](https://www.themoviedb.org/)
- [![](https://img.shields.io/badge/TVDB-com-green?logo=&style=flat-square)](https://thetvdb.com/)
# 电影命名
[![](https://img.shields.io/badge/%E7%82%B9%E6%AD%A4%E5%AE%98%E6%96%B9%E5%8E%9F%E6%96%87-Forums-E5A00D?logo=plex&style=flat-square)](https://support.plex.tv/articles/categories/your-media/naming-your-movie-media-files/)
- 电影规范简单说就是除了签名与年份以外的垃圾都不要最标准，并且一定要用英文命名，国产电影也一样要用英文。不知道的可以去[![](https://img.shields.io/badge/TMDB-org-01D277?logo=the-movie-database&style=flat-square)](https://www.themoviedb.org/)查英文片名。
- 举例 钢铁侠 3是2013年上映 那么尽量不要写3这种续集标识，以免会搜刮到别的电影并且合并，导致你找不到已经搜刮的电影，可以尝试用年份代替。
- 建议实例:
```
{X}/iron.man.2013.mp4
```


# 剧集命名
[![](https://img.shields.io/badge/%E7%82%B9%E6%AD%A4%E5%AE%98%E6%96%B9%E5%8E%9F%E6%96%87-Forums-E5A00D?logo=plex&style=flat-square)](https://support.plex.tv/articles/categories/your-media/naming-and-organizing-tv-shows/)

- 季节命名规范必不可缺 S0{X}E0{X} 这种标识信息
S0{X}可以写在目录内也可以写在文件名上，总之要有。

- 建议实例:
```
目录方式:
{X}/S0{X}/The.X-Files.E21.mp4

文件名方式:
{X}/The.X-Files.S08E21.mp4
```
# 到底要不要保留文件名的后缀信息
- h265 web sd cmct这类信息是都该留下还是删掉，简单说你留着也没意义PLEX会自动识别过滤掉，但是某些情况下PLEX不认识这些新标识就会产生反面效应会将标识当做片名或者其他信息作为参数，所以建议删掉干干净净只留下 片名.年份 即可。
