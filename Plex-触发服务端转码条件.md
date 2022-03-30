# 远程播放

- 触发条件：在本地客户端非常确认可以正确解码所需要的编码时(音/视频)，但是远程播放仍然强制转码。
- 解决方案：在本地客户端 (设置 -> 视频质量) 中将功能，"远程串流"&"以原始质量播放较小的视频" 设置为开启状态

# 字幕
- 黄色标识会触发转码
- 测试结果会因环境版本更新而发生改变，因此下列结果意味着随时会发生变化且我们不会即使响应更新下列结果。
- 下列数据均是爱好者自行测试，并非官方或权威测试，以下结果不具备官方和权威性仅供参考。
 
| 平台     | 版本  | 固化字幕 | 测试日期 | 触发服务端转码 |
| ------- | ------------ | -------------- | -------------- | -------------- | 
| Windows | * | 自动         | 2022-03-26 | ![](https://img.shields.io/badge/App-ass-44cc11?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-srt-44cc11?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-pgs-44cc11?logo=plex&style=flat-square) |
| Windows | * | 自动         | 2022-03-26 | ![](https://img.shields.io/badge/WebBrowser-ass-FDD017?logo=plex&style=flat-square) ![](https://img.shields.io/badge/WebBrowser-srt-44cc11?logo=plex&style=flat-square) ![](https://img.shields.io/badge/WebBrowser-pgs-FDD017?logo=plex&style=flat-square) |
| IOS     | * | 自动         | 2022-03-26 | ![](https://img.shields.io/badge/App-ass-44cc11?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-srt-44cc11?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-pgs-44cc11?logo=plex&style=flat-square) |
| Android | * | 自动         | 2022-03-26 | ![](https://img.shields.io/badge/App-ass%E2%89%8850%25-FDD017?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-srt-44cc11?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-pgs-44cc11?logo=plex&style=flat-square) |
| Playstation 5 | * | 自动         | 2022-03-26 | ![](https://img.shields.io/badge/App-ass-FDD017?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-srt-44cc11?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-pgs-44cc11?logo=plex&style=flat-square) |
| Xbox Series S/X | * | 自动         | 2022-03-26 | ![](https://img.shields.io/badge/App-ass-FDD017?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-srt-44cc11?logo=plex&style=flat-square) ![](https://img.shields.io/badge/App-pgs-44cc11?logo=plex&style=flat-square) |
```
- 某些平台遇到 ass 字幕问题如Android，可设置固化字幕为*图像*，即可串流但仅兼容部分样式。
- 某些平台遇到 ass 字幕问题如Windows-WebBrowser，可设置固化字幕*图像*，即可串流。
- 某些平台遇到 pgs 字幕问题如Windows-WebBrowser，可设置固化字幕*始终*，即可串流。
```
- **根据上述信息简之当遇到字幕触发转码时，临时解决方案就是调整固化字幕设置为图像或者始终。**
# 硬件
- 触发条件：常见情况下拥有 英特尔 7代 以下的 CPU 不支持更新的编码类型造成无法解码，这通常体现在使用了7代CPU 进行 H265、AV-1解码将会失败
- 解决方案更换本地客户端能够支持解码的设备或CPU

# 视频编码
- 触发条件：本地客户端设备不支持当前解码 
- 常见编码格式包括但不限于下列格式

![](https://img.shields.io/badge/AV-1-44cc11?style=flat-square) 
![](https://img.shields.io/badge/VP-9-44cc11?style=flat-square) 
![](https://img.shields.io/badge/MPEG-AVC/H.264-44cc11?style=flat-square) 
![](https://img.shields.io/badge/MPEG-HEVC/H.265-44cc11?style=flat-square) 

- 解决方案：
```
- 更换本地客户端能够支持解码的设备或CPU
```
# 音频编码

- 触发条件：本地客户端设备对音频解码不支持
- 常见音频包括但不限于下列格式
音频格式一

![](https://img.shields.io/badge/AV1/VP9-Opus-018bdd?style=flat-square) 
![](https://img.shields.io/badge/MPEG-ACC-018bdd?style=flat-square) 

![](https://img.shields.io/badge/Digital-AC3-018bdd?logo=dolby&style=flat-square) 
![](https://img.shields.io/badge/DigitalDigitalPlus-AC3-018bdd?logo=dolby&style=flat-square) 
![](https://img.shields.io/badge/DigitalEX-EAC3-018bdd?logo=dolby&style=flat-square) 
![](https://img.shields.io/badge/TrueHD-MLP-018bdd?logo=dolby&style=flat-square)

![](https://img.shields.io/badge/HD-MA-FDD017?&style=flat-square&logoWidth=32&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAIAAAAAyCAMAAACj4iOHAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAyNpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDYuMC1jMDAyIDc5LjE2NDQ2MCwgMjAyMC8wNS8xMi0xNjowNDoxNyAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIiB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIgeG1sbnM6c3RSZWY9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZVJlZiMiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIDIxLjIgKFdpbmRvd3MpIiB4bXBNTTpJbnN0YW5jZUlEPSJ4bXAuaWlkOjA1QjVGRDhDOTBDNTExRUM4MUIzRTFEODhCRDgyNEVGIiB4bXBNTTpEb2N1bWVudElEPSJ4bXAuZGlkOjA1QjVGRDhEOTBDNTExRUM4MUIzRTFEODhCRDgyNEVGIj4gPHhtcE1NOkRlcml2ZWRGcm9tIHN0UmVmOmluc3RhbmNlSUQ9InhtcC5paWQ6MDVCNUZEOEE5MEM1MTFFQzgxQjNFMUQ4OEJEODI0RUYiIHN0UmVmOmRvY3VtZW50SUQ9InhtcC5kaWQ6MDVCNUZEOEI5MEM1MTFFQzgxQjNFMUQ4OEJEODI0RUYiLz4gPC9yZGY6RGVzY3JpcHRpb24+IDwvcmRmOlJERj4gPC94OnhtcG1ldGE+IDw/eHBhY2tldCBlbmQ9InIiPz7ht6j/AAAAzFBMVEW/v7/JycnDw8O+vr7s7OzIyMjT09PGxsbAwMD9/f3Ozs7FxcXr6+vMzMzBwcHV1dXCwsLNzc3e3t7u7u7Kysrt7e3S0tLPz8/ExMTo6Ojn5+f29vb09PTl5eX6+vrp6enb29vq6ura2tr+/v7c3Nzh4eHy8vL8/Pzm5ubz8/Pf39/x8fHZ2dng4ODQ0NDR0dHv7+/Y2Nj39/fHx8fk5OTW1ta9vb319fXX19fj4+P5+fnw8PDU1NTi4uL7+/vLy8vd3d34+Pj////////HhBKMAAAARHRSTlP/////////////////////////////////////////////////////////////////////////////////////////AHHSjxIAAAL4SURBVHja7JjZYqowEIZHw76DuCDgVnetW7V7z2nh/d/p4NZim4RWOHLTufSfJB9OZjIJhBTjV8xXK3tqmKEBTSwGWCv8AtDG3OUL8AJyngC64QXV3AD+sKoYiXkBjLTlXpRyAagj/yjmATAVJh+ieWkA0WQbcfHCAG6R+ySqlwRQUO+LeEGAByhjxL+XAwCseEEAASvaeQMUfv+B1ACDvtJmPPHcTcgSFho8rVvPM8mU5steuUEAaHQMUDv10lN5OL1BzyGPB5jJfGS1a6xY34r2ybT9iiCo3aYnHlxWjCVpIDmfAXTUGsSnuprLwblWe59VMXgH79PnkCp+ALDSVZCdFQ+zjqFEc+u5R4COGmRqe4AGuqO7sccQgJvt+vsQ9G2i/gKaPZurrQMA/Gx2Ge1siBWtrbRvTXnyDO5JFiCCW9+ipmEFK94kVZHgtHEEUkEJAqMpUwG4hDrAkgEgDnCN36cNLakQJQCIHTJAaRMDIGwAIUwJQAjR3obcO8DaIYcyHQCibWTvWKpAo2yTdADrNjWXbg8A+EW6j+kBQoOezfzTDkCn1PKUAPQgBMF9bwtwTcmTtAAhiFSC9TRyef2fAOEN9SwKfCuEKuUwSQ8Qdu+pBJU7wNfBpZgRQHRtpucC4E8McZMVQBTlNwrAFEr4XahlBxBKChmgDYRcuWITASrfbkoLZIAlhD6eryxlBxBWyeciENsR95bUURwA7O8DSMRjsQuUkmlJVAB87IbWTlz4zEh8f0LxSADCriNasT9ryQ4AfhOrMsgATVe8krMBvqtMyq/wQDmQdiVvVTwHIOQbia6DhcP8IYmO/HExgdEZAKFdT9E4T5ASvxn1il8/R2SS3oiaaIL1GI31eaXDkK86Ax3VP98NW2h8MmDCmkbyK5kjFJrxYY/tTQ1V69t2QlxwyMS84riWDC0Rdzl1ZyDrD23F73I88BGhrgHGhM5pji24Iop+BYSEmtlixBNRMUEo6NawrTT98b0kA9jjt7jDPwEGAByjCTad/0SIAAAAAElFTkSuQmCC) 
![](https://img.shields.io/badge/HD-HRA-FDD017?&style=flat-square&logoWidth=32&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAIAAAAAyCAMAAACj4iOHAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAyNpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDYuMC1jMDAyIDc5LjE2NDQ2MCwgMjAyMC8wNS8xMi0xNjowNDoxNyAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIiB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIgeG1sbnM6c3RSZWY9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZVJlZiMiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIDIxLjIgKFdpbmRvd3MpIiB4bXBNTTpJbnN0YW5jZUlEPSJ4bXAuaWlkOjA1QjVGRDhDOTBDNTExRUM4MUIzRTFEODhCRDgyNEVGIiB4bXBNTTpEb2N1bWVudElEPSJ4bXAuZGlkOjA1QjVGRDhEOTBDNTExRUM4MUIzRTFEODhCRDgyNEVGIj4gPHhtcE1NOkRlcml2ZWRGcm9tIHN0UmVmOmluc3RhbmNlSUQ9InhtcC5paWQ6MDVCNUZEOEE5MEM1MTFFQzgxQjNFMUQ4OEJEODI0RUYiIHN0UmVmOmRvY3VtZW50SUQ9InhtcC5kaWQ6MDVCNUZEOEI5MEM1MTFFQzgxQjNFMUQ4OEJEODI0RUYiLz4gPC9yZGY6RGVzY3JpcHRpb24+IDwvcmRmOlJERj4gPC94OnhtcG1ldGE+IDw/eHBhY2tldCBlbmQ9InIiPz7ht6j/AAAAzFBMVEW/v7/JycnDw8O+vr7s7OzIyMjT09PGxsbAwMD9/f3Ozs7FxcXr6+vMzMzBwcHV1dXCwsLNzc3e3t7u7u7Kysrt7e3S0tLPz8/ExMTo6Ojn5+f29vb09PTl5eX6+vrp6enb29vq6ura2tr+/v7c3Nzh4eHy8vL8/Pzm5ubz8/Pf39/x8fHZ2dng4ODQ0NDR0dHv7+/Y2Nj39/fHx8fk5OTW1ta9vb319fXX19fj4+P5+fnw8PDU1NTi4uL7+/vLy8vd3d34+Pj////////HhBKMAAAARHRSTlP/////////////////////////////////////////////////////////////////////////////////////////AHHSjxIAAAL4SURBVHja7JjZYqowEIZHw76DuCDgVnetW7V7z2nh/d/p4NZim4RWOHLTufSfJB9OZjIJhBTjV8xXK3tqmKEBTSwGWCv8AtDG3OUL8AJyngC64QXV3AD+sKoYiXkBjLTlXpRyAagj/yjmATAVJh+ieWkA0WQbcfHCAG6R+ySqlwRQUO+LeEGAByhjxL+XAwCseEEAASvaeQMUfv+B1ACDvtJmPPHcTcgSFho8rVvPM8mU5steuUEAaHQMUDv10lN5OL1BzyGPB5jJfGS1a6xY34r2ybT9iiCo3aYnHlxWjCVpIDmfAXTUGsSnuprLwblWe59VMXgH79PnkCp+ALDSVZCdFQ+zjqFEc+u5R4COGmRqe4AGuqO7sccQgJvt+vsQ9G2i/gKaPZurrQMA/Gx2Ge1siBWtrbRvTXnyDO5JFiCCW9+ipmEFK94kVZHgtHEEUkEJAqMpUwG4hDrAkgEgDnCN36cNLakQJQCIHTJAaRMDIGwAIUwJQAjR3obcO8DaIYcyHQCibWTvWKpAo2yTdADrNjWXbg8A+EW6j+kBQoOezfzTDkCn1PKUAPQgBMF9bwtwTcmTtAAhiFSC9TRyef2fAOEN9SwKfCuEKuUwSQ8Qdu+pBJU7wNfBpZgRQHRtpucC4E8McZMVQBTlNwrAFEr4XahlBxBKChmgDYRcuWITASrfbkoLZIAlhD6eryxlBxBWyeciENsR95bUURwA7O8DSMRjsQuUkmlJVAB87IbWTlz4zEh8f0LxSADCriNasT9ryQ4AfhOrMsgATVe8krMBvqtMyq/wQDmQdiVvVTwHIOQbia6DhcP8IYmO/HExgdEZAKFdT9E4T5ASvxn1il8/R2SS3oiaaIL1GI31eaXDkK86Ax3VP98NW2h8MmDCmkbyK5kjFJrxYY/tTQ1V69t2QlxwyMS84riWDC0Rdzl1ZyDrD23F73I88BGhrgHGhM5pji24Iop+BYSEmtlixBNRMUEo6NawrTT98b0kA9jjt7jDPwEGAByjCTad/0SIAAAAAElFTkSuQmCC) 
![](https://img.shields.io/badge/HD-DS-FDD017?&style=flat-square&logoWidth=32&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAIAAAAAyCAMAAACj4iOHAAAAGXRFWHRTb2Z0d2FyZQBBZG9iZSBJbWFnZVJlYWR5ccllPAAAAyNpVFh0WE1MOmNvbS5hZG9iZS54bXAAAAAAADw/eHBhY2tldCBiZWdpbj0i77u/IiBpZD0iVzVNME1wQ2VoaUh6cmVTek5UY3prYzlkIj8+IDx4OnhtcG1ldGEgeG1sbnM6eD0iYWRvYmU6bnM6bWV0YS8iIHg6eG1wdGs9IkFkb2JlIFhNUCBDb3JlIDYuMC1jMDAyIDc5LjE2NDQ2MCwgMjAyMC8wNS8xMi0xNjowNDoxNyAgICAgICAgIj4gPHJkZjpSREYgeG1sbnM6cmRmPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5LzAyLzIyLXJkZi1zeW50YXgtbnMjIj4gPHJkZjpEZXNjcmlwdGlvbiByZGY6YWJvdXQ9IiIgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIiB4bWxuczp4bXBNTT0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL21tLyIgeG1sbnM6c3RSZWY9Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9zVHlwZS9SZXNvdXJjZVJlZiMiIHhtcDpDcmVhdG9yVG9vbD0iQWRvYmUgUGhvdG9zaG9wIDIxLjIgKFdpbmRvd3MpIiB4bXBNTTpJbnN0YW5jZUlEPSJ4bXAuaWlkOjA1QjVGRDhDOTBDNTExRUM4MUIzRTFEODhCRDgyNEVGIiB4bXBNTTpEb2N1bWVudElEPSJ4bXAuZGlkOjA1QjVGRDhEOTBDNTExRUM4MUIzRTFEODhCRDgyNEVGIj4gPHhtcE1NOkRlcml2ZWRGcm9tIHN0UmVmOmluc3RhbmNlSUQ9InhtcC5paWQ6MDVCNUZEOEE5MEM1MTFFQzgxQjNFMUQ4OEJEODI0RUYiIHN0UmVmOmRvY3VtZW50SUQ9InhtcC5kaWQ6MDVCNUZEOEI5MEM1MTFFQzgxQjNFMUQ4OEJEODI0RUYiLz4gPC9yZGY6RGVzY3JpcHRpb24+IDwvcmRmOlJERj4gPC94OnhtcG1ldGE+IDw/eHBhY2tldCBlbmQ9InIiPz7ht6j/AAAAzFBMVEW/v7/JycnDw8O+vr7s7OzIyMjT09PGxsbAwMD9/f3Ozs7FxcXr6+vMzMzBwcHV1dXCwsLNzc3e3t7u7u7Kysrt7e3S0tLPz8/ExMTo6Ojn5+f29vb09PTl5eX6+vrp6enb29vq6ura2tr+/v7c3Nzh4eHy8vL8/Pzm5ubz8/Pf39/x8fHZ2dng4ODQ0NDR0dHv7+/Y2Nj39/fHx8fk5OTW1ta9vb319fXX19fj4+P5+fnw8PDU1NTi4uL7+/vLy8vd3d34+Pj////////HhBKMAAAARHRSTlP/////////////////////////////////////////////////////////////////////////////////////////AHHSjxIAAAL4SURBVHja7JjZYqowEIZHw76DuCDgVnetW7V7z2nh/d/p4NZim4RWOHLTufSfJB9OZjIJhBTjV8xXK3tqmKEBTSwGWCv8AtDG3OUL8AJyngC64QXV3AD+sKoYiXkBjLTlXpRyAagj/yjmATAVJh+ieWkA0WQbcfHCAG6R+ySqlwRQUO+LeEGAByhjxL+XAwCseEEAASvaeQMUfv+B1ACDvtJmPPHcTcgSFho8rVvPM8mU5steuUEAaHQMUDv10lN5OL1BzyGPB5jJfGS1a6xY34r2ybT9iiCo3aYnHlxWjCVpIDmfAXTUGsSnuprLwblWe59VMXgH79PnkCp+ALDSVZCdFQ+zjqFEc+u5R4COGmRqe4AGuqO7sccQgJvt+vsQ9G2i/gKaPZurrQMA/Gx2Ge1siBWtrbRvTXnyDO5JFiCCW9+ipmEFK94kVZHgtHEEUkEJAqMpUwG4hDrAkgEgDnCN36cNLakQJQCIHTJAaRMDIGwAIUwJQAjR3obcO8DaIYcyHQCibWTvWKpAo2yTdADrNjWXbg8A+EW6j+kBQoOezfzTDkCn1PKUAPQgBMF9bwtwTcmTtAAhiFSC9TRyef2fAOEN9SwKfCuEKuUwSQ8Qdu+pBJU7wNfBpZgRQHRtpucC4E8McZMVQBTlNwrAFEr4XahlBxBKChmgDYRcuWITASrfbkoLZIAlhD6eryxlBxBWyeciENsR95bUURwA7O8DSMRjsQuUkmlJVAB87IbWTlz4zEh8f0LxSADCriNasT9ryQ4AfhOrMsgATVe8krMBvqtMyq/wQDmQdiVvVTwHIOQbia6DhcP8IYmO/HExgdEZAKFdT9E4T5ASvxn1il8/R2SS3oiaaIL1GI31eaXDkK86Ax3VP98NW2h8MmDCmkbyK5kjFJrxYY/tTQ1V69t2QlxwyMS84riWDC0Rdzl1ZyDrD23F73I88BGhrgHGhM5pji24Iop+BYSEmtlixBNRMUEo6NawrTT98b0kA9jjt7jDPwEGAByjCTad/0SIAAAAAElFTkSuQmCC)

- 解决方案：
``` 
- 更换本地客户端能够支持当前播放的音频文件设备
- 增加前级解码器DAC等，需要注意的是设备要支持你要播放的音频格式例如上面所述
- Windows下如果确认声卡支持当前播放格式尝试更新声卡驱动或者安装相关程序如 Dobly-Atmos等等
```

