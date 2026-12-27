# 影视仓 / TVBox 接口

点播（CMS）+ 直播 + 多仓聚合，2026-12-27 实测可用。

## 接口地址（影视仓直接填，国内直连）

多仓入口（推荐）：
```
https://ghproxy.net/https://raw.githubusercontent.com/cnc10151/tvbox-api/main/index.json
```

单线路配置（不想选仓时直接用）：
```
https://ghproxy.net/https://raw.githubusercontent.com/cnc10151/tvbox-api/main/config/allinone.json
```

## 接口地址（GitHub 直连，海外/挂代理用）

多仓入口：`https://raw.githubusercontent.com/cnc10151/tvbox-api/main/index.json`

## 文件说明

| 文件 | 内容 |
| --- | --- |
| sources.json | 数码宝贝 App 初始源列表（9 条，导入即用） |
| index.json | 多仓入口，指向 3 条线路（走 ghproxy 镜像） |
| index-raw.json | 多仓入口，子线路走 GitHub raw 直链 |
| config/allinone.json | 线路A：5 个点播源 + 2 个直播源 |
| config/line-b.json | 线路B：2 个点播源 + 1 个直播源（轻量） |
| config/line-c.json | 线路C：纯直播 |

## sources.json（数码宝贝 App 用）

格式与本 App 的导入/导出格式一致：`{name, url, cat, tags, note, fav}`，`cat` 取值只能是
`综合 / 影视 / 直播 / 动漫 / 纪录片 / 音乐 / 其他`。

导入方式：App「仓库」页 → 导入 → 粘贴 `sources.json` 全文 → 确认。重复 URL 会自动跳过。

地址：`https://ghproxy.net/https://raw.githubusercontent.com/cnc10151/tvbox-api/main/sources.json`

共 9 条：5 个点播 CMS 源（影视）+ 2 个整仓配置（综合）+ 2 个直播源（直播）。

## 点播源（type 1，苹果CMS JSON，无需 spider jar）

| 站点 | API | 片库量（实测） |
| --- | --- | --- |
| 无尽资源 | https://api.wujinapi.me/api.php/provide/vod/ | 128367 |
| 光束资源 | https://api.guangsuapi.com/api.php/provide/vod/ | 122069 |
| 360资源 | https://360zy.com/api.php/provide/vod/ | 77998 |
| 天宇资源 | https://tyyszy.com/api.php/provide/vod/ | 78710 |
| 百度资源 | https://api.apibdzy.com/api.php/provide/vod/ | 50273 |

## 直播源

| 名称 | 地址 | 格式 |
| --- | --- | --- |
| 直播·IPV4 | https://live.zbds.top/tv/iptv4.txt | txt |
| 直播·M3U | https://live.zbds.top/tv/iptv4.m3u | m3u |

## 维护

CMS 源会不定期换域名。失效后改 `config/*.json` 里的 `api` 字段与 `sources.json` 里的 `url` 字段即可，结构不用动。
直播 txt 若失效，换 `lives.url` 即可。
