# home-apps-rules

定制 OpenWrt 固件首页「应用分类」域名规则库的更新源。

固件首页按终端/应用统计流量时，用这份规则按 DNS 应答域名后缀识别应用
（识别优先级：用户自定义规则 > 本规则库域名分类 > nDPI > 端口推断；
BT 做种、IPTV、代理节点、Lucky 转发由固件采样器按行为判定，不在本规则库写死端口；
代理节点按用户私有配置（`uci home.proxy.hosts` 服务器域名）动态解析的
目的 IP 判定，Hysteria 跳跃端口段不单独判定，避免误吞同段 P2P 流量；
Lucky 转发按本机 lucky 进程实际监听端口判定。个人服务器域名与端口
不进入本公开规则库）。

## 文件

- `home-apps.tsv` — 规则文件，固件的规则库更新地址指向它的 raw 链接：
  `https://raw.githubusercontent.com/terryz89/home-apps-rules/main/home-apps.tsv`

## 格式

TSV，首行版本，其后每行一条规则，至少 5 列：

```
#version	12
应用名	类别	品牌色	徽标字	域名后缀(逗号分隔)	端口(逗号分隔,可空)
```

- 域名后缀按后缀匹配：`qq.com` 可匹配 `*.qq.com`；写更具体的后缀
  （如 `pvp.qq.com`）会优先于宽泛后缀。
- 规则只依据公开域名后缀，不包含私有协议签名；识别不到的应用由
  nDPI / 端口推断兜底，不编造规则。端口列仅用于有明确证据的专用
  服务端口（如 Meraki 云管理隧道 7351），P2P/做种类流量不写死端口。

## 版本

- v12（2027-01-01）：346 条。每日识别（真机 DNS/nDPI 实测）：
  新增群晖Synology（`synology.com`/`synology.cn`/
  `quickconnect.to`/`quickconnect.cn`，NAS 更新/QuickConnect 实测）、
  荣耀Honor（`hihonor.com`/`hihonorcloud.com`，手机云服务实测）、
  TMDB（`themoviedb.org`）、极光推送（`jpush.cn`）、
  Stripe（`stripe.com`）单独条目并显示官方 logo；
  微信补 `wechatpay.cn`/`weixin.qq.com.cn`；拼多多补
  `pinduoduo.net`/`pddugc.com`；Microsoft 补 `skype.com`；
  Apple 补 `cdn-apple.com`；中国联通补 `wo.cn`；
  支付宝补 `alipay.com.cn`；百度补 `bdurl.net`。
  通用 CDN/GSLB 不整域收录，避免误吞。

- v11（2026-12-31）：341 条。每日识别（真机 DNS/nDPI 实测）：
  新增 Plex 单独条目（`plex.tv`/`plex.bz`，NAS Plex pubsub 实测，
  logo 已在首页图标集）；Apple 补 `apple-dns.net`/`apple-dns.cn`/
  `aaplimg.com`/`icloud.com.cn` 及 APNs 专用端口 5223
  （`courier.push.apple.com` 实测）；Microsoft 补
  `cloud.microsoft`（Outlook/Teams/Office 服务网格实测）；
  WPS 补 `wpsdns.com`；支付宝补 `alipaydns.com`；YouTube 补
  googlevideo 证书别名 `xn--ngstr-lra8j.com`；百度补
  `shifen.com`（百度自建 CNAME 域）。通用 CDN/GSLB
  （cloudfront/akamai/tdns*/cdnhwc 等）不整域收录，避免误吞。

- v10（2026-12-31）：340 条。主流 AI 服务统一纳入（国内+国外），
  新增 36 家单独识别、类别统一 AI 并显示官方 logo：Gemini、Grok、
  Perplexity、Microsoft Copilot、Meta AI、Poe、Character.AI、
  Mistral AI、Hugging Face、Midjourney、Runway、Suno、ElevenLabs、
  Ideogram、Leonardo AI、Adobe Firefly、Cursor、
  Devin/Windsurf、Replit、Lovable、v0、GitHub Copilot、文心一言、
  腾讯元宝、讯飞星火、MiniMax/海螺AI、阶跃星辰、百川智能、万知、天工AI、
  秘塔AI、商汤商量、扣子Coze、即梦AI、可灵AI、纳米AI。豆包类别
  由「生活」修正为 AI；已有七家补确切服务域名（ChatGPT
  `chatgpt.com`、Kimi `kimi.com`、智谱 `chatglm.cn`/`bigmodel.cn`/
  `z.ai`、通义 `qianwen.com`/`tongyi.aliyun.com` 等）。通用父域
  （`google.com`、`microsoft.com`、`baidu.com`、`tencent.com`、
  `aliyun.com` 等）不整域收录，只写确切服务子域，靠后缀最长匹配
  优先于父域规则，避免误吞。

- v9（2026-12-31）：304 条。「AI服务」合并行拆分为 OpenAI、
  Claude、DeepSeek、Kimi、智谱AI、通义千问（原域名集合不变），
  新增 Muse（`muse.ai`），各家单独识别并显示官方 logo。

- v8（2026-12-30）：298 条。真机端口识别：爱奇艺补
  `gitv.tv`（电视银河奇异果；5100 长连接无域名/SNI，由固件
  采样器按行为判定：同终端有爱奇艺流 + 未识别 5100）；新增
  先声智能 `ssapi.cn`（8080 日志上报实测）。8080 为通用端口
  不写死命名（微信/迅雷域名已被现有后缀覆盖）；4064 手机 P2P
  上传应用未确认，不硬加；18844 迅雷 peer 已由迅雷行为判定覆盖。

- v7（2026-12-30）：297 条（条目不变）。光鸭云盘补
  `guangyacdn.com`；其下载节点 IP 直连 HTTPS、无域名/SNI，
  由固件采样器按行为判定（同终端有光鸭流 + 未识别 443
  大下行下载形态），不写死节点 IP/段。

- v6（2026-12-29）：297 条（条目不变）。抖音补缺口域名
  `douyinpic.com`、`douyincdn.com`、`zijieapi.com`。

- v5（2026-12-29）：297 条（条目不变）。代理节点与 Lucky 转发
  纳入采样器行为判定（见上），公开规则库仅同步说明与版本号。

- v4（2026-12-29）：297 条。真机流量识别补强：新增光鸭云盘
  （`guangyapan.com` 域名；其 P2P 下载端口不写死）、Meraki 云管理
  （`meraki.com` + 管理隧道端口 7351）；爱奇艺补充
  `opencdniqiyistatich3v6.jomodns.com` 具体子域（`jomodns.com` 为
  通用 CDN 域名，不整域收录，避免误吞其他服务）。

- v3（2026-12-29）：295 条。应用与域名信息参考 OAF 免费特征库
  v26.4.10（destan19 / openappfilter.com）整理合并：新增 183 个应用、
  为已有应用补充 22 个域名；仅取域名后缀信息，不包含 OAF 的协议
  签名内容。无完整域名（仅关键词/端口/载荷特征）的应用未收录。

- v2（2026-12-29）：112 条。由 v1 的 43 条扩充，新增企业微信、腾讯会议、
  王者荣耀/和平精英/英雄联盟等游戏、西瓜视频/芒果TV/咪咕/央视网、
  喜马拉雅/酷狗/酷我、豆瓣/闲鱼、携程/同程/汽车之家/贝壳/58/BOSS直聘/
  猎聘/顺丰/菜鸟、夸克/UC/360、小米/华为/OPPO/vivo/联想/三星/戴尔、
  三大运营商、五大行、人民网/新华网/凤凰网/搜狐，以及 Apple/Microsoft/
  Amazon/Netflix/Disney+/Spotify/X/Meta/WhatsApp/Discord/Reddit/Twitch/
  Zoom/Dropbox/Adobe/NVIDIA/Docker/npm/PyPI/PlayStation/任天堂/Xbox 等。
- v1：43 条，随固件内置。

## 更新方式

固件 LuCI 首页设置里填上面的 raw 地址，可手动「立即检查更新」或开启
自动更新（每天至多一次）。下载后固件会校验 `#version` 行与每行列数，
校验失败保留旧版不覆盖。
