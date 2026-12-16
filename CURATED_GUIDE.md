# OSINT 实战能力精选指南（Curated Guide）

> **最后核验日期**：`2026-12-15`｜**筛选基线**：从本仓库原 2,014 条工具中，**完全剔除**所有死链、劫持域名、超 2 年僵尸/归档项目及 `🔴` 违法红线工具，按**实战能力与当前可用性**精选出 **104 个主力工具（90 组核心条目）**。

### 快速定位：我想做什么？

| 我现在的需求 | 直达章节 |
| :--- | :--- |
| 保护自己：查邮箱是否泄露、清点旧账号、发图前去定位/脱敏 | [一、个人隐私自查与防泄密](#一个人隐私自查与防泄密保护自己) |
| 鉴别真伪：查网图最早出处、揪出 PS 篡改/隐写、搜视频台词 | [二、图像、视频与信息核真](#二图像视频与信息核真辟谣与鉴伪) |
| 看图/看地：对比历史卫星图、找拍摄地、查航迹/海运/全球态势 | [三、地理定位、卫星影像与全球态势](#三地理定位卫星影像与全球态势geoint) |
| 社媒情报：搜 X 历史归档、YouTube 字幕、TG 公开频道、多媒体留证 | [四、社交媒体与公开社区情报](#四社交媒体与公开社区情报socmint) |
| 网站/运维：域名与邮件安全体检、历史 WHOIS、日志降噪、竞品技术栈 | [五、网站运维、安全自检与竞品分析](#五网站运维安全自检与竞品分析web--infra) |
| 防 404 留档：离线单文件保存网页、高保真取证归档、捞回已删旧页 | [六、历史网页找回与离线固化](#六历史网页找回与离线固化防-404--取证) |
| 商业尽调：查公司股权穿透、制裁名单、海关提单、990 财报、商标广告 | [七、商业、企业股权、供应链与知识产权](#七商业企业股权供应链与知识产权尽调) |
| 加密风控：收款前查地址是否涉黑/冻结、追踪跨链与 DEX 资金流向 | [八、加密资产链上追踪与防脏币风控](#八加密资产链上追踪与防脏币风控crypto) |
| 效率放大：递归侦察框架、浏览器一键派发插件、数据解码与关系图谱 | [九、高星开源综合工作台与效率工具](#九高星开源综合工作台与效率工具) |

### 图例说明
- **可用性**：`🟢 活跃/直连`（实测 HTTP 200 或 GitHub 近 1 年持续维护）｜`🟡 需登录/付费/WAF`（服务在线，但有注册墙、付费墙或反爬限制）
- **隐私边界**：默认均为公开合规/防御研究工具；标注 **`🟠`** 的为双刃剑高隐私敏感工具，**仅限个人自查或合法授权核验，严禁用于人肉开盒、跟踪骚扰或未授权人脸建库**。

---

## 一、个人隐私自查与防泄密（保护自己）

适合日常发图脱敏、排查自己账号是否因第三方泄露或窃密木马暴露、以及清理多年累积的休眠旧号。

| 工具 | 状态 / 维护度 | 核心能力（输入 → 输出） | 合规与使用说明 |
| :--- | :--- | :--- | :--- |
| [EXIFeditor.io](https://www.exifeditor.io) | `Web 🟢` | 纯浏览器本地查看/编辑/彻底清空照片 EXIF、相机型号与 GPS 坐标 | 零上传，发图前脱敏首选 |
| [mailto_analyzer](https://github.com/soxoj/mailto_analyzer) | `GitHub ★77 · 2026-05 🟢` | 本地解析自己导出的 `.mbox` 邮件归档，清点历史注册过的所有网站账号 | 纯离线运行，适合清理旧号 |
| [Clearfront](https://github.com/scottmartinanderson/clearfront) | `GitHub ★14 · 2026-08 🟢` | 开源个人数字足迹自查编排框架，串联检查自身邮箱/用户名暴露面并生成整改清单 | 面向个人防御性自查 |
| [SpyCloud Exposure Check](https://spycloud.com/check-your-exposure/) | `Web 🟢` | 正规威胁情报厂商入口，核查邮箱是否出现在历史泄露或窃密日志中 | 建议仅查本人/自有域邮箱 |
| [Hudson Rock](https://www.hudsonrock.com/threat-intelligence-cybercrime-tools) | `Web 🟢` | 免费核查邮箱或企业域名是否曾因设备中招 Infostealer 木马而暴露 | 正规安全厂商自查工具 |
| [Cover Your Tracks (EFF)](https://coveryourtracks.eff.org) | `Web 🟢` | 检测当前浏览器指纹唯一性、追踪拦截效果与防指纹伪装程度 | EFF 出品，隐私自检标配 |
| [Blackbird](https://github.com/p1ngul1n0/blackbird) | `GitHub ★11.2k · 2026-11 🟢` | 输入用户名或邮箱，并发探测 200+ 公开平台注册足迹与公开元数据 | 适合自查常用 ID 暴露面 |
| [Social Analyzer](https://github.com/qeeqbox/social-analyzer) | `GitHub ★24.7k · 2026-11 🟢` | 覆盖 1,000+ 站点进行多维指纹匹配、置信度评分并生成可视化足迹报告 | 支持 CLI / Web / API |

---

## 二、图像、视频与信息核真（辟谣与鉴伪）

用于核查网传图片是否盗图/移花接木、识别 PS 拼接与隐写载荷、以及音视频本地无损取证分析。

| 工具 | 状态 / 维护度 | 核心能力（输入 → 输出） | 合规与使用说明 |
| :--- | :--- | :--- | :--- |
| [TinEye](https://tineye.com/) | `Web 🟢` | 传统像素级以图搜图，擅长定位图片在全网**最早出现的时间线与原始来源** | 不保存上传图、不涉人脸建库 |
| [Search by Image](https://github.com/dessant/search-by-image) | `GitHub ★3.8k · 2026-06 🟢` | 开源浏览器扩展，右键一键将网页图片派发至 45 个常规搜图引擎交叉核对 | 日常辟谣效率神器 |
| [FactCheckDB](https://imagewhisperer.org/factcheck-db/) | `Web 🟢` | 汇总 Reuters、Snopes 等全球事实核查机构已证伪的网传假图数据库 | 快速排除已知谣言老图 |
| [Sherloq](https://github.com/GuidoBartoli/sherloq) | `GitHub ★3.2k · 2026-07 🟢` | 开源专业图像取证工作台：ELA 误差分析、JPEG 量化表、噪声与克隆篡改检测 | 鉴别截图/照片是否被 PS |
| [Aperi'Solve](https://www.aperisolve.com/) | `Web 🟢` | 一站式在线隐写分析：拆解 RGB/Alpha 位平面并并行跑 `zsteg`/`binwalk`/`exiftool` | 排查图片是否暗藏文件或文本 |
| [LosslessCut](https://github.com/mifi/lossless-cut) | `GitHub ★47.1k · 2026-12 🟢` | 跨平台无损音视频快速切分、抽帧与元数据提取，不重新编码保留原始取证信息 | 视频核查预处理主力 |
| [Mutagen](https://github.com/quodlibet/mutagen) | `GitHub ★2.0k · 2026-11 🟢` | Python 音频元数据深度解析库（MP3/FLAC/OGG/MP4 等全格式标签提取） | 音频文件溯源 |
| [WhatTheFont](https://www.myfonts.com/WhatTheFont/) | `Web 🟢` | 上传图片识别招牌、文档或截图中的字体型号，辅助判断地区/伪造文档 | 字体溯源标配 |
| [Lenso.ai](https://lenso.ai/en) | `Web 🟢 / 🟡` | AI 多维反向搜图，支持按**地点、重复图、物体、人物**分赛道溯源 | 🟠 人像检索受隐私法规严格限制 |
| [PimEyes](https://pimeyes.com/en) | `Web 🟡 付费` | 人脸特征向量跨站搜索，可跨不同发型/角度定位公开网页中的同人照片 | 🟠 仅限查本人肖像被盗用，严禁开盒他人 |

---

## 三、地理定位、卫星影像与全球态势（GEOINT）

覆盖看图反推地点、多年代卫星对照、太阳阴影验算时间戳、以及全球航空/海运/灾害与地缘态势监测。

| 工具 | 状态 / 维护度 | 核心能力（输入 → 输出） | 合规与使用说明 |
| :--- | :--- | :--- | :--- |
| [Bellingcat OSM Search](https://osm-search.bellingcat.com/) | `Web 🟢` | 零代码空间拓扑反查：按画面中地物相对距离（如“塔 80m 内有铁轨+公园”）筛出候选坐标 | 新闻现场核查工业级入口 |
| [Historical Satellite (Iconem)](https://historical-satellite.iconem.com) | `Web 🟢` | 在同一时间轴卷帘对比 Esri Wayback、Google Earth、Bing、Sentinel 多年代历史卫星图 | 核查“旧图新发”与工程进度首选 |
| [ShadowFinder Web](https://kluter.github.io/ShadowFinder-Web/) | `Web 🟢` | 输入物体高度/影长比值与时间戳，用太阳高度角几何画出全球可行经纬度弧带 | 纯本地测算，戳穿伪造时间 |
| [Lookmap](https://lookmap.skzk.dev/) | `Web 🟢` | 直接浏览高清 Apple Look Around 街景并显示采集年份，带一键切 Google 街景对比 | 画质极佳的街景补盲工具 |
| [OpenSwitchMapsWeb](https://tankaru.github.io/OpenSwitchMapsWeb/index.html) | `Web 🟢` | 强力多源地图切换器，把同一坐标一键映射到数十种全球/区域专用底图与街景 | 跨图源核验提效 |
| [Google Earth](https://www.google.com/earth/) | `Web 🟢` | 全球 3D 地形、建筑模型与高分辨率卫星影像浏览 | 地理核查基础底座 |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/map/) | `Web 🟢` | NASA 官方近实时卫星热异常/火点监测地图 | 核查山火、大型工厂事故/爆炸 |
| [adsb.fi](https://globe.adsb.fi/) | `Web 🟢` | 未经商业屏蔽过滤的全球实时 ADS-B / MLAT 航班、公务机与部分军机轨迹 | 开源社区维护，免注册 |
| [SkyVector](https://skyvector.com/) / [FlightConnections](https://www.flightconnections.com/) | `Web 🟢` | 前者查专业航图与飞行计划；后者点选机场直查全球所有直飞航线网络 | 航空路径与中转分析 |
| [VesselFinder](https://www.vesselfinder.com/) / [Global Fishing Watch](https://globalfishingwatch.org/map/) | `Web 🟢` | 全球实时 AIS 船舶位置、港口锚泊拥堵情况与远洋作业轨迹追踪 | 航运与大宗供应链核验 |
| [World Monitor](https://www.worldmonitor.app/) | `Web 🟢` | 开源免费全球态势大屏：整合 63 类图层（冲突/空域/海运/断网/金融）与近千信源，支持 MCP/API | 宏观风控与海外差旅评估 |
| [OONI Explorer](https://explorer.ooni.org/search) | `Web 🟢` | 全球互联网连通性、审查与网络中断公开观测数据库 | 核验地区性断网或封锁事件 |
| [Max Intel Video Location Finder](https://maxintel.org/video-location-finder.html) | `Web 🟢` | 纯浏览器本地分析视频中的招牌、景观与声学线索，生成国家概率与人工研判卡 | 不上传服务器，隐私安全 |
| [GeoSeer](https://geoseeer.com/) / [Oceanir](https://oceanir.ai/) / [GeoAxis](https://geoaxis.ai/) | `Web 🟢 / 🟡` | AI 视觉地理定位：上传无 EXIF 照片/视频，靠招牌、电线杆与建筑立面推理候选坐标与证据 | 🟠 仅限新闻/灾害/反诈核查，严禁定位普通个人生活照 |

---

## 四、社交媒体与公开社区情报（SOCMINT）

针对 X/Twitter、YouTube、Telegram、Instagram 等平台的合规公开检索、历史归档与证据固化。

| 工具 | 状态 / 维护度 | 核心能力（输入 → 输出） | 合规与使用说明 |
| :--- | :--- | :--- | :--- |
| [Filmot](https://filmot.com/) | `Web 🟢` | 覆盖 13.3 亿+ 视频字幕与 7,200 万+ 频道的 YouTube 全文搜索引擎，精确定位台词秒数 | 找原始出处/已删视频元数据神器 |
| [PeekVault](https://peekvault.com/) | `Web 🟢` | 基于 Internet Archive 索引免登录检索 X/Twitter 公开历史快照与已删推文归档 | 零登录、不触发 X 反爬封号 |
| [Telemoon](https://telemoon.app/) | `Web 🟢` | 免登录按主题、国家与关键词检索 Telegram 全球公开频道文章与趋势 | TG 公开情报首选入口 |
| [TGStat](https://tgstat.com) | `Web 🟡 WAF` | 全球 Telegram 公开频道订阅增长、引用传播链与热点榜单统计分析 | 浏览器直接访问正常 |
| [Telegram Search](https://github.com/groupultra/telegram-search) | `GitHub ★4.1k · 2026-12 🟢` | 对已加入群聊与公开频道历史记录进行高速本地导出与模糊全文检索 | 极活跃，适合自用归档 |
| [Telepathy Community](https://github.com/prose-intelligence-ltd/Telepathy-Community) | `GitHub ★1.2k · 2026-12 🟢` | 批量拉取 Telegram 公开群组消息频率、转发溯源与基础关系图谱 | 需自备 TG API 凭证 |
| [Gallery-dl](https://github.com/mikf/gallery-dl) | `GitHub ★20.9k · 2026-12 🟢` | 通吃 X、Instagram、Pixiv、Reddit、Flickr 等数十个平台的原图与完整 JSON 元数据批量归档器 | 多媒体取证固化天花板 |
| [Instaloader](https://github.com/instaloader/instaloader) | `GitHub ★14.1k · 2026-12 🟢` | Meta 高压封锁下唯一持续高频维护的开源 IG 公开内容、Stories 与元数据归档工具 | 注意控速遵守平台规则 |
| [you-get](https://github.com/soimort/you-get) | `GitHub ★56.8k · 2026-11 🟢` | 经典跨平台公开视频/音频/图片命令行下载归档工具 | 覆盖大量国内外视频站 |
| [ReadGZH](https://readgzh.site/) | `Web 🟢` | 将微信公众号公开文章链接解析为干净可读/便于存档的格式 | 公众号文章留证提效 |
| [Star History](https://star-history.com) | `Web 🟢` | 查看并对比任意 GitHub 开源项目的 Star 增长历史曲线，识破刷星与判断项目生命周期 | 开源项目评估标配 |
| [GHunt](https://github.com/mxrch/GHunt) | `GitHub ★20.0k · 2026-04 🟢` | 输入 Gmail 查 Google 公开关联标识、头像与公开 Google Maps 评论轨迹 | 🟠 仅限自查自身 Google 账号暴露或合法授权调查 |
| [TG Phone Number Checker](https://github.com/bellingcat/telegram-phone-number-checker) | `GitHub ★1.9k · 2026-08 🟢` | 校验手机号是否绑定 Telegram 并返回未隐藏的公开用户名/头像 | 🟠 高敏工具，严禁用于批量社工或骚扰 |

---

## 五、网站运维、安全自检与竞品分析（Web & Infra）

用于自有网站上线前安全体检、邮件防伪造配置核查、日志告警降噪、域名沿革追踪及竞品技术栈分析。

| 工具 | 状态 / 维护度 | 核心能力（输入 → 输出） | 合规与使用说明 |
| :--- | :--- | :--- | :--- |
| [Web Check](https://web-check.as93.net/) | `Web 🟢` | 单页输入域名输出全面体检：SSL 证书链、HTTP 安全头、DNS、Cookie、跳转与服务器配置 | 自有站点运维体检神器 |
| [QuorumProof Domain Audit](https://quorumproof.com/tools/domain-security-audit/) | `Web 🟢` | 免注册实时校验域名的 DMARC、SPF、DNSSEC、CAA 与 SMTP TLS-RPT 配置健康度 | 堵住“域名被仿冒发钓鱼邮件” |
| [Dnstwist](https://github.com/elceef/dnstwist) / [Dnstwister](https://dnstwister.report/) | `GitHub ★5.8k · 2025-04 🟢` | 生成自有域名的拼写错误/同形字仿冒变体，监测是否被抢注或搭建钓鱼站 | 纯防御向品牌保护 |
| [WhoisFreaks](https://whoisfreaks.com/) | `Web 🟢 / 🟡` | 覆盖 46 亿+ 记录的实时/历史 WHOIS 与反向 WHOIS（按邮箱/机构反查关联域名集群） | 买老域名查黑历史、企业资产盘点 |
| [DNSlytics](https://dnslytics.com/) / [PassiveDNS (mnemonic)](https://passivedns.mnemonic.no/) | `Web 🟢` | 追溯域名历史解析过的全部 IP、同 IP 旁站关系与 DNS 变更沿革 | 纯被动基础设施溯源 |
| [Hurricane Electric BGP](https://bgp.he.net) | `Web 🟢` | 权威查询全球 IP 段、ASN 自治系统归属、路由宣告与机房上下游拓扑 | 网络排障与归属核查标配 |
| [GreyNoise](https://www.greynoise.io/) | `Web 🟢` | 识别访问你防火墙的可疑 IP 是“全网背景普扫噪声”还是罕见的针对性探测 | 安全运维日志降噪必备 |
| [Criminal IP](https://www.criminalip.io/) / [FOFA](https://fofa.so/) / [Hunter.how](https://hunter.how/) | `Web 🟢 / 🟡` | 公网 IP 端口、服务 Banner、SSL 证书与资产暴露面被动空间测绘引擎 | 查自有资产公网暴露面 |
| [OWASP Amass](https://github.com/owasp-amass/amass) | `GitHub ★15.6k · 2026-12 🟢` | OWASP 官方旗舰攻击面测绘与外部资产发现框架（支持纯被动模式） | 主动枚举仅限自有或书面授权资产 |
| [BuiltWith](https://builtwith.com/) / [Wappalyzer](https://www.wappalyzer.com/) | `Web 🟢 / 🟡` | 纯公开前端指纹识别网站所用 CDN、框架、CMS、埋点分析与 SaaS 技术栈 | 零侵入竞品技术选型调研 |
| [SimilarWeb](https://www.similarweb.com/) | `Web 🟢 / 🟡` | 查看公开网站的流量规模估算、访问来源渠道、受众地区与行业排名 | 市场与竞品流量参考 |
| [MetaDetective](https://github.com/franckferman/MetaDetective) | `GitHub ★514 · 2026-12 🟢` | 批量深度解析目录内 PDF/Office 等文档元数据（作者、软件、路径、时间） | 自查对外发布文档防泄密 |
| [RansomLook](https://www.ransomlook.io/) / [Breach House](https://breach.house/) | `Web 🟢` | 追踪全球勒索软件团伙动态与公开受害名单（已索引 3.7 万+ 机构） | 应急核查自身或供应商是否被点名（切勿下载泄露包） |

---

## 六、历史网页找回与离线固化（防 404 / 取证）

专门解决“关键网页被删/改版 404”以及“需要将现代动态网页长期原样固化留证”的刚需。

| 工具 | 状态 / 维护度 | 核心能力（输入 → 输出） | 合规与使用说明 |
| :--- | :--- | :--- | :--- |
| [SingleFile](https://github.com/gildas-lormeau/SingleFile) | `GitHub ★23.1k · 2026-12 🟢` | 将当前浏览器渲染完的整个网页（含 CSS/图片/字体）一键存成**单个独立 HTML 文件** | 日常资料收藏防 404 必备 |
| [Monolith](https://github.com/Y2Z/monolith) | `GitHub ★15.6k · 2026-12 🟢` | Rust 编写的高速命令行版 SingleFile，适合脚本批量把网页打包为单 HTML | 自动化归档利器 |
| [ArchiveBox](https://archivebox.io) | `Web 🟢` | 强大的开源自托管网页档案馆：一键把 URL 同时固化为 HTML、PDF、截图、WARC 与音视频 | 搭建个人永久知识库首选 |
| [Browsertrix](https://webrecorder.net/browsertrix/) | `Web 🟢` | 用真实浏览器自动抓取重 JS/SPA 动态站点，生成符合国际取证标准的 **WACZ/WARC** 交互归档包 | 专业级高保真网页留证 |
| [WayMore](https://github.com/xnl-h4ck3r/waymore) / [GAU](https://github.com/lc/gau) | `GitHub ★2.8k / ★5.2k · 2026 🟢` | 一键聚合 Wayback Machine、Common Crawl、OTX、URLScan 捞出域名全部历史 URL 与旧版快照 | 找回已下线旧页面最强组合 |
| [Archive.org Downloader](https://github.com/MiniGlome/Archive.org-Downloader) | `GitHub ★1.3k · 2026-12 🟢` | 批量下载 Internet Archive 上公开的归档书籍、文档与媒体资源 | 遵守版权与合理使用范围 |
| [grab-site](https://github.com/ArchiveTeam/grab-site) | `GitHub ★1.6k · 2026-12 🟢` | ArchiveTeam 官方整站镜像爬虫，输出标准 WARC 归档并自带实时监控面板 | 整站备份归档 |

---

## 七、商业、企业股权、供应链与知识产权尽调

面向合作背调、投资研究、跨境贸易核验与竞品广告追踪，数据源全部为官方登记簿或正规商业库。

| 工具 | 状态 / 维护度 | 核心能力（输入 → 输出） | 合规与使用说明 |
| :--- | :--- | :--- | :--- |
| [GLEIF LEI Search](https://search.gleif.org/#/search/) / [Bloomberg LEI](https://lei.bloomberg.com/search?.=1&.=-lastUpdateDate&.=&.=&.=%5B%5D&ts=2447821118) | `Web 🟢` | 全球法人机构识别编码（LEI）官方公开库，查企业法定注册信息与**母子公司直接/最终控制链** | 跨国公司股权穿透免费首选 |
| [OpenSanctions](https://opensanctions.org) | `Web 🟢` | 汇总全球 35+ 权威政府与国际组织的制裁名单、政要（PEP）与高风险实体库 | 商业合作前零成本 KYC 筛查 |
| [Candid 990 Finder](https://candid.org/research-and-verify-nonprofits/990-finder) | `Web 🟢` | 核验美国非营利/慈善机构存续状态，直接下载国税局公开 **IRS Form 990** 财报与高管薪酬 | 识破空壳基金会/伪公益机构 |
| [OEC World](https://oec.world/) | `Web 🟢` | 全球国家与商品品类的宏观进出口贸易流向可视化数据库 | 行业与宏观供应链研究 |
| [Panjiva](https://panjiva.com/) | `Web 🟢 / 🟡` | 标普全球旗下国际贸易库，按海关提单查海外工厂真实出货实绩与上下游采购/供应商网络 | 跨境供应链核验标杆 |
| [TendersInfo](https://www.tendersinfo.com) | `Web 🟢 / 🟡` | 按关键词检索全球政府与大型机构公开招投标项目信息 | 商业机会与项目背调 |
| [WIPO Global Brands DB](https://www3.wipo.int/branddb/en/) | `Web 🟢` | 世界知识产权组织官方商标库（4,600 万+ 记录），按文字/图形/权利人查全球商标归属 | 品牌出海与知识产权核查 |
| [TrustComponent EU VAT](https://www.trustcomponent.com/en/products/vat-checker) | `Web 🟢` | 批量核验欧盟企业 VAT 增值税号真伪与注册抬头 | 欧洲 B2B 交易核验 |
| [FDIC BankFind](https://banks.data.fdic.gov/bankfind-suite/bankfind) / [IBAN Checker](https://www.iban.com/iban-checker) | `Web 🟢` | 前者核查美国银行 FDIC 牌照与承保资质；后者校验国际银行账号（IBAN）结构与开户行 | 跨境收付款防骗核验 |
| [GlimpseHQ](http://glimpsehq.io) / [AdSpy.sh](https://adspy.sh) | `Web 🟢 / 🟡` | 查看目标品牌/域名在 Google、Meta、LinkedIn 当前在投的公开广告素材（AdSpy 含 MCP 服务） | 竞品投放与增长策略调研 |

---

## 八、加密资产链上追踪与防脏币风控（Crypto）

基于完全公开的区块链账本，适合日常收款前防踩雷自检与基础链上资金路径核查。

| 工具 | 状态 / 维护度 | 核心能力（输入 → 输出） | 合规与使用说明 |
| :--- | :--- | :--- | :--- |
| [FreezeRadar](https://freezeradar.com/) | `Web 🟢` | 免登录输入钱包地址，秒查是否已被 USDT/USDC/PAXG/XAUt 发行方拉黑冻结或关联制裁地址 | 收款前防收脏币被连坐必备 |
| [Iris](https://iriscan.app/) | `Web 🟢 / 🟡` | 专业链上追踪工具，支持穿透 DEX Swap、跨链桥追踪资金去向，64 万+ 标签均附引用来源 | 涉诈资金流向核查 |
| [Breadcrumbs](https://www.breadcrumbs.app/) | `Web 🟢 / 🟡` | 交互式加密钱包资金流图谱与风险评分可视化工具 | 直观梳理多跳转账链路 |
| [Bitcoin Tracer](https://learnmeabitcoin.com/tools/path/) | `Web 🟢` | 轻量免费的比特币地址资金路径追踪器，直观展示两地址间的 UTXO 关联 | BTC 基础溯源 |
| [WalletExplorer](https://www.walletexplorer.com/) | `Web 🟢` | 经典比特币钱包聚类索引库，按共同输入启发式合并同一交易所/服务商的关联地址簇 | 识别老牌 BTC 交易所地址 |

---

## 九、高星开源综合工作台与效率工具

用于把多个独立数据源串联起来、统一搜索或做数据解码与关系可视化。

| 工具 | 状态 / 维护度 | 核心能力（输入 → 输出） | 合规与使用说明 |
| :--- | :--- | :--- | :--- |
| [BBOT](https://github.com/blacklanternsecurity/bbot) | `GitHub ★11.6k · 2026-12 🟢` | 高频迭代的开源递归侦察框架，串联域名、证书、Wayback、LeakIX 自动扩展资产图谱 | 主动扫描模块仅限授权目标 |
| [Ubikron Skylight (原 Vortimo)](https://find.osint-tool.com/) | `Web 🟢 / 🟡` | 以邮箱、域名、哈希、手机号或图片为起点的在线聚合查询与案件整理工作台 | 一站式线索发散 |
| [FoxyRecon](https://addons.mozilla.org/ru/firefox/addon/foxyrecon/) | `Web 🟢` | Firefox 扩展，内置 44 个常用 OSINT 查询源，浏览网页时一键派发选中文本 | 轻量级日常浏览器提效 |
| [SearXNG](https://github.com/searxng/searxng) | `GitHub ★40.5k · 2026-12 🟢` | 隐私优先的开源自托管元搜索引擎，同时聚合 70+ 搜索引擎结果且无个人画像追踪 | 调研防信息茧房神器 |
| [Gephi](https://github.com/gephi/gephi) | `GitHub ★6.7k · 2026-12 🟢` | 工业级开源复杂网络与关系图谱可视化软件，支持导入 CSV/图数据生成关联拓扑 | 多维线索可视化分析 |
| [pyWhat](https://github.com/bee-san/pyWhat) | `GitHub ★7.3k · 2026-12 🟢` | 命令行一键识别任意神秘字符串的类型（加密钱包、正则、哈希、IP、证书、Token 格式等） | 遇到未知编码/ID 秒级定性 |
| [Chepy](https://github.com/securisec/chepy) | `GitHub ★1.0k · 2026-04 🟢` | Python 版 CyberChef 命令行工具，支持链式编解码、哈希、正则提取与文件格式解析 | 数据清洗与取证解码 |
| [Malwoverview](https://github.com/alexandreborges/malwoverview) | `GitHub ★4.1k · 2026-09 🟢` | 聚合 VirusTotal、Hybrid Analysis、URLHaus、AlienVault 等威胁情报 API 一键查可疑文件/URL | 收到可疑文件/链接先丢这里测毒 |
| [API-s-for-OSINT](https://github.com/cipher387/API-s-for-OSINT) | `GitHub ★2.6k · 2026-12 🟢` | 原仓库作者持续维护的 OSINT 开放 API 清单，适合把情报源接入自己的自动化脚本/Agent | 自动化开发参考字典 |
| [Advanced Search Operators](https://github.com/cipher387/Advanced-search-operators-list) | `GitHub ★2.2k · 2026-10 🟢` | 覆盖数十个主流搜索引擎的高级搜索语法（Search Operators）速查表 | 纯靠搜索语法就能解决一半情报需求 |
