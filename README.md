# Loon 个人配置 · 可莉进阶版

[在 iPhone 上导入](https://www.nsloon.com/openloon/import?sub=https%3A%2F%2Fraw.githubusercontent.com%2FShuMazaizai%2FLoon%2Floon%2FLoon.lcf) · [主配置源码](Loon.lcf) · [可莉进阶模板](https://github.com/luestr/ProxyResource/blob/b7f70ce6ed207a2225851f0a2827675a3a538fe3/Tool/Loon/Lcf/zh-CN/Loon_Advanced_Config_By_iKeLee.lcf) · [可莉插件中心](https://hub.kelee.one/)

在 Loon 中选择「远程配置」并粘贴以下地址。

```text
https://raw.githubusercontent.com/ShuMazaizai/Loon/loon/Loon.lcf
```

## 从上一版切换

1. 先导出旧配置。更新或重新导入上面的**主配置**，只刷新插件无法替换旧的策略组和订阅清单。只在本机保存节点、证书、密钥和备份。
2. 在「订阅节点」添加或恢复服务商订阅，先更新节点，再更新规则和插件。需要本地 Sub-Store 的用户请先确认插件已加载，订阅数据已迁入。在能访问远程资源的网络上完成第一次更新。
3. 选择「规则」模式。确认末尾的 **LAN 和 CN REGION** 两份分流已成功加载。若 CN REGION 载入失败，部分国内请求可能被送往代理，先恢复规则再启用日常代理。
4. 确认 HTTPDNS 拦截器、广告平台拦截器均已加载且启用。若保留了旧配置中的插件，停用与新版重复的单项、整合包和上一版自建插件。导入后重新检查 AI、喜鹊主服和美国出口的实际选择。
5. 分流本身不需要 CA。需要 HTTPS 净化时，先核对远程插件，再在本机生成、安装并信任自己的 CA，启用所需的 MitM、复写和脚本。请不要把个人配置备份上传到此仓库。

## 进阶模板与个人调整

底稿为 iKeLee 的中文 [Loon 进阶配置](https://github.com/luestr/ProxyResource/blob/b7f70ce6ed207a2225851f0a2827675a3a538fe3/Tool/Loon/Lcf/zh-CN/Loon_Advanced_Config_By_iKeLee.lcf)，文件标注 2025-11-08。21 项通用设置中有 2 项改为双栈，其余 19 项沿用模板。保留 8 个基础筛选、14 个网络场景、8 个手选组、6 个自动组和 1 个后备组。补充 7 条指定线路筛选和 13 个服务策略组。

| 项目 | 当前行为 |
| --- | --- |
| 默认分流 | 局域网及中国大陆按原版远程规则直连，其他未命中请求进入「兜底后备策略」。不再默认把未知流量送往直连 |
| 自动选择 | 每个地区每 60 秒测速，切换容差 50 毫秒。后备依次尝试香港、台湾、日本、韩国、新加坡、美国，超时门槛 2000 毫秒 |
| 网络场景 | 默认 Wi-Fi 和蜂窝使用相应策略。移除了原作者的示例 Wi-Fi 及专用 DNS，连接普通 Wi-Fi 不会自动直连。只有路由器本身提供代理时才需要在本机指定 SSID |
| 网络栈 | 默认使用 IPv4 和 IPv6 双栈，沿用系统 DNS 和禁用 STUN 的设置。通话或实时语音异常时可在本机单独测试 disable-stun=false。主配置没有额外全局阻断 UDP 443 |
| DNS 拒绝 | LoopbackIP 是拒绝域名时的 DNS 应答方式。没有启用本地回环隧道、IP 反射或 LocalDevVPN |
| 应用下载 | 沿用[可莉的 App Store CNAME 方法](https://t.me/s/ibilibili/1027)，只给 iosapps.itunes.apple.com 指定金山云别名。速度取决于运营商，若变慢可注释该条 Host |
| 规则更新 | 进阶版原有 6 个远程分流地址全部保留。其余 9 个默认分流取自可莉 [ShuntRules](https://github.com/luestr/ShuntRules)，LAN 与 CN REGION 固定在最后 |
| 额外功能 | iReloc、屏蔽系统更新、IP 归属地 3 个订阅规则默认关闭。iReloc 只在需要时启用，可能影响正常定位 |

### 喜鹊 IPv6 线路

主配置已启用双栈。Loon 并发查询 IPv4 和 IPv6 地址，采用先返回的结果，并根据当前网络决定是否在虚拟网卡上启用 IPv6。下列两行已写入 `[General]`，无需重复添加。

```ini
ip-mode=dual
ipv6-vif=auto
```

喜鹊纯 IPv6 反代走直连时，当前网络需要能访问 IPv6。走代理时，所选出口也要能访问该地址。从 Loon Build 1007 起，启用的插件若显式设置 `ipv6-vif=off`，会覆盖主配置的自动模式。详见 [Loon 通用配置](https://nsloon.app/docs/General/)。

### 常用选线

| 策略 | 选择建议 |
| --- | --- |
| AI | 首选新加坡高级 1，备选日本高级 3。可切到美国自动或全球手动。首次同步节点后检查实际选择 |
| AppleAI | 默认跟随 AI，也可单独选美国出口。AppleFlow 的 Siri 直连规则保留。ChatGPT、Claude、Gemini、Grok 等共用域名由本地规则优先交给 AI |
| 喜鹊主服 | 建议香港实验性 1。可手选港、日、新、美的实验性 1。日本出口受限时请切到香港或新加坡 |
| 喜鹊反代、喜鹊SLC | 两组独立。普通反代默认直连，SLC 先于普通后缀匹配，可单选美国实验性 1 |
| 美国出口 | 供 GitHub、Google Voice 等使用。美国自动、高级 3、美国手动可选 |
| TikTok、国际媒体 | 首项沿用模板的新国手动场景。可以改选美国或其他候选。Netflix 和 YouTube 同属国际媒体 |
| Speedtest | 默认全球手动场景。测试直连时选 DIRECT |
| 哔哩哔哩、Spotify、苹果服务 | 分别保留独立控制。哔哩哔哩和普通苹果服务首项为直连 |

筛选使用名称正则，无需提前写入实际节点。支持有无国旗、不同空格及一个前导零，1 号不会命中 10 号。若上游更名，先切到手选场景并核对订阅后的名称。没有对应地区的线路时，请为依赖该地区的策略选择可用出口。

## 插件来源

主配置引用维护者的远程地址，未把第三方插件正文重新发布到本仓库。默认开启 31 个插件。

| 来源 | 开启数量 | 内容 |
| --- | ---: | --- |
| [可莉](https://hub.kelee.one/) | 27 | HTTPDNS 拦截、广告平台拦截、快捷搜索、防 DNS 泄漏、BoxJS、Sub-Store 和 21 项应用插件 |
| [Loon 官方](https://github.com/Loon0x00/LoonScript/tree/main/MediaCheck) | 1 | MediaCheck，手动查询出口 IP 和流媒体。运行时会访问第三方测试服务 |
| [Kianuni](https://github.com/Kianuni/AppleFlow) | 1 | AppleFlow 原生 Loon 插件。插件中的 PROXY 绑定 AppleAI，APNs 和第三方 AI 的特殊分流由主配置处理 |
| [fmz200](https://github.com/fmz200/wool_scripts/tree/main/Loon/plugin/split) | 2 | 美团及美团外卖、中国移动 |

**可莉的 21 项应用插件**覆盖 YouTube、哔哩哔哩、小红书、微博、知乎、闲鱼、酷安、12306、航旅纵横、瑞幸、大麦、菜鸟、什么值得买、彩云天气、百度网盘、百度搜索、腾讯视频、网易邮箱大师、智联招聘、腾讯文档和 123 云盘。

**另外 8 项默认关闭**，包括 TestFlight、Script Hub、可莉节点检测、高德地图、网易云音乐、微信小程序、Spotify 和中国联通。需要可莉节点检测时先关官方 MediaCheck。联通插件含较宽的 URL 匹配，建议用到时再开。

- 使用[可莉快捷搜索](https://github.com/luestr/ProxyResource/blob/main/Resource/Markdown/QuickSearch/README.md)前将 Safari 搜索引擎设为 DuckDuckGo。试试 `gh loon`。快捷词及无前缀搜索行为由上游决定。
- 上一版的 AdRules、单独的 B 站繁转简、微信读书、哈啰和部分网页改写未另行叠加。YouTube 只启用一个主插件。插件覆盖范围与之前不同。
- 旧版 [Plugins](Plugins) 文件仅保留给旧订阅，当前版本没有引用其中任何插件。个人 DNS 别名也未放入本仓库。

## 维护与回退

- 更新日常规则和插件只需刷新相应资源。上游发布的新主模板不会自动覆盖个人选线与策略。更新整份配置前备份本地更改。
- 先检查资源下载状态，再核对请求命中规则和策略。检查 AppleAI 时可看 mask.icloud.com，检查 AI 时可看 api.openai.com。已有连接可能需要重连。
- 配置发布前核对了进阶模板、插件链接出处、分组引用、线路筛选和本地分流。未在 iPhone 上运行，无法保证所有上游插件实时可达或互不影响。
- [查看上一版](https://github.com/ShuMazaizai/Loon/tree/0c2c54a2f52f51cba05235574c5112073ef3f277) · [上一版主配置原文](https://raw.githubusercontent.com/ShuMazaizai/Loon/0c2c54a2f52f51cba05235574c5112073ef3f277/Loon.lcf)。上一版还引用原先分支内的插件及其他远程资源。

## 署名

本主配置由 ShuMazaizai/Loon 基于 [iKeLee](https://t.me/iKeLee) 的 [ProxyResource 进阶模板](https://github.com/luestr/ProxyResource/blob/b7f70ce6ed207a2225851f0a2827675a3a538fe3/Tool/Loon/Lcf/zh-CN/Loon_Advanced_Config_By_iKeLee.lcf) 改编，修改了网络场景、选线、分流、插件、主机映射和证书设置。主配置按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 共享。其他规则及插件的权利归各自作者所有，另见 [AppleFlow](https://github.com/Kianuni/AppleFlow)、[墨鱼分流](https://github.com/ddgksf2013/Filter) 和[个人定位规则来源](https://github.com/ShuMazaizai/QuantumultX/blob/main/iReloc.list)。
