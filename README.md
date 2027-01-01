# Loon

[在 iPhone 上导入 Loon 主配置](https://www.nsloon.com/openloon/import?sub=https%3A%2F%2Fraw.githubusercontent.com%2FShuMazaizai%2FLoon%2Floon%2FLoon.lcf) · [查看 loon 分支](https://github.com/ShuMazaizai/Loon/tree/loon) · [查看配置源码](https://github.com/ShuMazaizai/Loon/blob/loon/Loon.lcf)

在 Loon 的「远程配置」中也可以粘贴以下地址。

```text
https://raw.githubusercontent.com/ShuMazaizai/Loon/loon/Loon.lcf
```

配置与插件均维护在 `loon` 分支。首次使用请先备份，导入后在设备上单独添加节点订阅。请勿将带口令的订阅地址、证书或自己的完整备份上传到公开仓库。

## 首次使用

1. 保留一份当前配置备份。导入上面的主配置后，在「订阅节点」中添加服务商提供的 Loon 格式订阅，或添加自己在本地转换好的订阅。
2. 更新节点。先在「美国节点」确认有可用线路，再更新规则和插件。若所在网络无法直连 GitHub，先用已有的可用网络导入。
3. 出站模式选「规则」，确认下表中的几项选择。切到全局直连或全局代理时，不能靠这些策略组维持各应用独立出站。
4. 仅使用分流和域名拦截可以不开 MitM。使用 HTTPS 净化时，先检查插件来源和作用域，再在设备上生成、安装并信任自己的 CA，开启 MitM、复写和脚本。不要导入他人的证书。
5. 平时单独更新规则、插件和节点即可。重新导入整份主配置前先备份本机的节点、插件开关和策略选择，以免被覆盖。

## 常用策略

| 分组 | 初次使用建议 | 如何调整 |
| --- | --- | --- |
| AI | 新加坡高级 1 | 可指定日本高级 3。订阅未加载时检查是否停留在 REJECT |
| AppleAI | 跟随 AI | 可单选美国节点。系统中继和私有云使用此组，常见第三方 AI 域名统一进 AI |
| 喜鹊主服 | 香港实验性 1 | 也可选新加坡、美国、日本实验性 1 或直连 |
| 喜鹊反代 | 直连 | 普通反代单独切换 |
| 喜鹊SLC | 直连 | 需要代理时可单选美国实验性 1，优先于普通反代 |
| 美国节点 | 美国自动 | GitHub、Google Voice 等使用。要固定高级 3，可在「美国」中选定再让「美国节点」跟随 |
| 兜底分流 | 国内流量 | 未匹配流量可切到国外流量，后者起初跟随全球加速 |
| IP、Speedtest | 国内流量 | 两组可独立改为国外流量。微信和 B 站优先按各自规则处理 |

精确线路用 `[Remote Filter]` 按名称筛选，订阅名称不限。订阅到达后才会显示相符的节点。支持可选国旗、空格和一个前导零，1 号不会匹配 10 号。若上游重命名，请先从「通用代理 → 全部手选」临时选用，再改筛选表达式。地区组兼顾自动测速与手选，间隔 1200 秒，另有「地区后备」可选。

## 分流和更新范围

- 采用双栈与自动 IPv6 虚拟网卡。没有启用本地回环、共享代理、按家庭 Wi-Fi 自动切换或公共节点订阅。
- App Store 应用下载采用单条 `iosapps.itunes.apple.com` 别名。在所在网络变慢时，注释掉 `[Host]` 中这一行并重载配置，让 DNS 恢复自动调度。
- 只在需要复写的少数接口限制 UDP 443。小红书插件另有站内 QUIC 规则。未全局封锁 STUN。
- AppleFlow 的 55 条规则经转换后写入主配置。iReloc 的 3 条单独放在可选插件。这两处都是快照，不会随 Quantumult X 源文件自动同步。
- 「屏蔽系统更新」位于订阅规则，默认关闭。需要时自行启用，准备检查或安装更新前关闭。
- 手动查询脚本来自 Loon0x00。运行时会通过选定线路访问 IP 或媒体检测服务。出口信息只显示 IP、地区、网络等，不含风险评分。

## 插件选择

启用 21 项，另有 7 项初始关闭。分流广告库仅使用一套 AdRules。专用插件处理具体 App，避免再叠加整合版去广告包。远程资源可能随作者更新而变化。

| 用途 | 来源和边界 |
| --- | --- |
| YouTube | fmz200 的单项插件，脚本来自 Maasea。未叠加双语字幕插件。客户端升级后需重新验证 |
| B 站 | [BiliLite](Plugins/BiliLite.lpx) 仅处理开屏、推荐和 CC 繁转简，使用 Sparkle 和墨鱼脚本 |
| 美团、腾讯视频、哈啰 | [Daily](Plugins/Daily.lpx) 使用美团脚本并限制部分广告域名与路径，部分 SDK 域名也由其他 App 使用 |
| 微信读书、邮箱大师 | [Read](Plugins/Read.lpx) 使用 Maasea 读书脚本，邮箱只处理指定推广接口 |
| 微博、百度、浏览器 | [微博时间线](Plugins/Weibo.lpx)、[百度搜索样式](Plugins/Baidu.lpx)、[快捷搜索](Plugins/Search.lpx) |
| 其他单项 | 小红书、知乎、闲鱼、酷安、12306、航旅纵横、瑞幸、大麦、联通、移动、菜鸟、什么值得买、彩云、百度网盘均采用 fmz200 分拆版 |
| 初始关闭 | 高德地图、网易云音乐、威锋、微信小程序、Sub-Store、BoxJS、[iReloc](Plugins/iReloc.lpx)。按需单独启用，定位异常时先关 iReloc |

Safari 快捷搜索需要将搜索引擎设为 DuckDuckGo 并启用相应的 HTTPS 复写。例如输入 `gh loon` 或 `loon gh` 就能跳转 GitHub 搜索。普通查询不改写。

| 快捷词 | 对应站点 |
| --- | --- |
| gh / yt / bli / db | GitHub / YouTube / 哔哩哔哩 / 豆瓣 |
| bd / zh / yd / zdm | 百度 / 知乎 / 有道 / 什么值得买 |
| wb / wk / tw / tb / jd | 微博 / 中文维基百科 / X / 淘宝 / 京东 |
| trc / tre / trj | 翻译到中文 / 英文 / 日文 |

## 维护参考

- [Loon 手册](https://nsloon.app/docs/Loon/config-example/) · [官方配置示例](https://github.com/Loon0x00/LoonExampleConfig) · [官方查询脚本](https://github.com/Loon0x00/LoonScript)
- [可莉进阶配置](https://github.com/luestr/ProxyResource/blob/main/Tool/Loon/Lcf/zh-CN/Loon_Advanced_Config_By_iKeLee.lcf) · [插件中心](https://hub.kelee.one/) · [墨鱼 Quantumult X](https://ddgksf2013.top/Profile/QuantumultX.conf)
- [fmz200 分拆插件](https://github.com/fmz200/wool_scripts/tree/main/Loon/plugin/split) · [Sparkle](https://github.com/kokoryh/Sparkle) · [Maasea](https://github.com/Maasea/sgmodule) · [ZenmoFeiShi](https://github.com/ZenmoFeiShi/Qx) · [墨鱼脚本](https://github.com/ddgksf2013/Scripts)
- [blackmatrix7](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Loon) · [AdRules](https://github.com/Cats-Team/AdRules) · [RuleGo](https://github.com/ConnersHua/RuleGo) · [AppleFlow](https://github.com/Kianuni/AppleFlow) · [墨鱼分流](https://github.com/ddgksf2013/Filter)
- [Sub-Store](https://github.com/sub-store-org/Sub-Store) · [BoxJS](https://github.com/chavyleung/scripts)

更换同一 App 的插件前先关闭旧版。遇到误杀，先看 Loon 请求记录中的匹配规则，再逐项排查复写和脚本。不要用关闭上游证书校验的方式解决连接异常。
