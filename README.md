# 指纹浏览器选型指南：免费额度、代理 IP 价格与开发资源

[zhaotoday/fingerprint-browser](https://github.com/zhaotoday/fingerprint-browser) 是一份中文选型指南和资源目录，不是可下载安装的浏览器。你可以在这里比较指纹浏览器（防关联浏览器 / Antidetect Browser）的免费额度、团队套餐和代理 IP 费用，也可以按用途查找浏览器开发与测试项目。

**资料日期：2027-01-01** · [免费版对比](#免费版能保存多少环境每天能打开几次) · [选型算例](docs/browser-selection.md) · [浏览器套餐](#指纹浏览器) · [代理报价](#代理) · [检测网站](#检测网站) · [开源项目](#开源)

指纹浏览器通常为每个账号单独保存 Cookie、本地存储和浏览器配置。部分产品还允许你为不同账号分别设置代理、时区、字体及 Canvas、WebGL 等指纹参数。隔离环境能减少账号混用，但网站仍有可能将多个账号关联起来。使用前请确认平台规则和数据授权范围。

## 免费版能保存多少环境，每天能打开几次？

**能保存多少套配置、每天能打开几次、能同时开几个窗口，是三个不同的限制。** 比如，Hubstudio 免费版不限环境总数，但每天只能打开 20 次；ixBrowser 免费版可保存 100 个环境，每天可打开 100 次。

下表列出部分免费套餐，核对日期为 2027-01-01。产品按名称排列，顺序与性能无关。点击产品名可查看厂商定价页。

| 产品与来源 | 可保存环境 | 每日打开或启动 | 其他限制或说明 |
| --- | ---: | ---: | --- |
| [DICloak](https://dicloak.cn/pricing) | 5 个 | 15 次 | 1 名成员 |
| [Hubstudio](https://www.hubstudio.cn/pricing/index.html) | 不限 | 20 次 | 官方将成员和云存储标为限免 |
| [ixBrowser](https://www.ixbrowser.com/en/pricing) | 100 个 | 100 次 | 每日新建 10 个，2 个席位 |
| [NSTBrowser](https://www.nstbrowser.io/en/pricing) | 500 个 | 30 次 | 按标准环境计算，3 名成员 |

每天要打开 25 次，免费版够用吗？同时开 2 个窗口要看哪项限制？每月只用 6 GB 代理流量，怎么买更省？见[浏览器与代理选型算例](docs/browser-selection.md)。

## 收录内容

- **指纹浏览器与配套工具（33 款）**：国内 14 款、国际 19 款，包括 Roxy、飞跨、紫鸟、AdsPower、比特、Multilogin、GoLogin 等。可查各产品的免费额度、套餐价格以及对 API 和 MCP 的支持情况。
- **代理与网络服务（33 项）**：32 个代理品牌（含历史条目）和 1 款 VPN，可对比动态住宅、静态 ISP、数据中心和移动代理的计费方式，另附移动代理清单。
- **GitHub 与开发资料**：151 个外部仓库，涵盖 Camoucat（原 Camoufox）、CloakBrowser、Chromium 定制、自动化框架、指纹分析、浏览器扩展及网络工具，另有检测网站、文章和视频。

## 适用人群

- 需要管理多个账号、减少环境混用的个人卖家或运营团队
- 跨境电商、广告投放、社媒矩阵、联盟营销与 Web3 从业者
- 从事浏览器自动化、反爬虫对抗、Chromium 内核定制、隐私保护与反追踪研究的开发者与研究者

## 数据来源与引用方式

- **产品与报价**：报价优先参考厂商公开的定价页。环境、设备、席位和代理流量分开计价。年付折算的月均费用不等于按月订阅的价格。部分链接含邀请或推广参数。“⭐ 推荐”代表编者的个人意见，不是独立测试结论。
- **收录口径**：浏览器栏目包含配套工具；网络服务包括历史条目和 VPN，不含移动代理清单。外部仓库按 GitHub 所有者和仓库名去重，不计本仓库。Star 数仅反映统计当天的情况，不是对项目安全性或质量的评分。
- **引用**：引用对比结论时，请注明 `zhaotoday/fingerprint-browser`、章节和资料日期。引用单款产品的价格时，请同时附上厂商来源。如需引用当前版本，在 GitHub 打开 [README.md](README.md)，按 `y` 后复制地址栏中带提交号的永久链接（[GitHub 说明](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files)）。
- **纠错**：发现信息有误，请[提交问题](https://github.com/zhaotoday/fingerprint-browser/issues/new)，附上产品名、套餐、地区、币种、核对日期和公开来源。请勿提供账号或订单中的隐私信息。

## 指纹浏览器

> 2027-01-01 整理。请区分窗口总数、每日启动次数和并发数。部分链接含邀请码，促销与续费价格以结算页为准。

### 国内厂商（中文界面、客服与文档友好）

<details>
<summary><a href="https://roxybrowser.cn/invite/9PM9BX"><strong>Roxy 浏览器</strong></a> ⭐ 推荐</summary>

基于 Chromium，支持窗口同步、API、AI Agent 和 MCP。免费版 2 个窗口；基础版 10–100 个窗口，10 窗口按 $0.92/窗口计算，月付 $9.20，360 天订阅折合 $5.52/月。专业版 100–1,000 窗口，商业版 1,000–10,000 窗口，企业版最高 10 万窗口。团队空间 $10/个，成员 $5/人。 [官网定价](https://roxybrowser.cn/pricing)

</details>

<details>
<summary><a href="https://www.feikua.net/?aff=366993"><strong>飞跨浏览器</strong></a> ⭐ 推荐</summary>

跨境电商团队可以按平台和站点为每家店铺创建独立环境。飞跨支持成员授权、账密代填、Passkey 托管、操作回放、RPA 自动化和线路加速。可导入自有 VPS 或网络，也可按地区、设备类型和租期选购设备。官网曾在年末活动中推出 ¥28/月的专区设备，常规价和续费价以所选设备为准。

</details>

<details>
<summary><a href="https://ziniao.com/sharelinks/?from=17846400491513&activity_id=114"><strong>紫鸟浏览器</strong></a> ⭐ 推荐</summary>

团队可以按店铺分配设备、管理权限、查看操作记录。紫鸟还提供安全管家、开放平台与紫鸟 CLI。设备按平台、地区和租期选购。官网列有新人优惠券和首月活动，续费时请另查设备报价。

</details>

<details>
<summary><a href="https://www.adspower.net/share/wGDT4O"><strong>AdsPower</strong></a> ⭐ 推荐</summary>

支持 Chrome、Firefox、RPA、窗口同步、Local API 和 MCP。免费版 2 环境，含 1 名超级管理员。Professional 提供 10、20、50、100 环境，前 10 个按 $0.90/个/月计，即 $9/月；额外成员 $5/人/月。另有 Business 和 Enterprise。 [官网定价](https://www.adspower.com/pricing)

</details>

<details>
<summary><a href="https://www.bitbrowser.cn/"><strong>比特浏览器</strong></a></summary>

支持 Chrome 与 Firefox、窗口同步、RPA 和本地 API，另有云手机与云电脑。免费版 10 个环境；Base 按环境和成员数量报价，可定制更大规格。具体价格以客户端所选规格为准。 [官网定价](https://www.bitbrowser.cn/price)

</details>

<details>
<summary><a href="https://www.hubstudio.cn/"><strong>Hubstudio</strong></a></summary>

环境总数不限，按每日打开次数分档。免费版 20 次/日；VIP ¥99/月起，500–2,000 次/日，含 API、同步、批量操作与导出；SVIP ¥288/月起，3,000–50 万次/日。成员与云存储标为限免。 [官网定价](https://www.hubstudio.cn/pricing/index.html)

</details>

<details>
<summary><a href="https://www.morelogin.com/?from=AAuEUUb2NAWK"><strong>MoreLogin</strong></a></summary>

支持 Chrome、Firefox 和安卓云手机。免费版 2 环境、2 用户；10 环境的 Base 月付 $9、Pro 月付 $10，官网折扣价分别为 $6.30、$7/月。云手机 $0.006/分钟，单日封顶 $1.50；包月 $23–25/30 天。 [官网定价](https://www.morelogin.com/pricing)

</details>

<details>
<summary><a href="https://www.mbbrowser.com/"><strong>候鸟浏览器</strong></a></summary>

支持本地与云端管理、环境备份和 AI 辅助。免费版 2 环境；个人基础版 ¥100/月（10 环境），个人无限版 ¥499/月（500 环境），团队协作版 ¥699/月（3 用户，1,500–10,000 环境）。免费版和基础版不含自动化脚本与 API。 [官网定价](https://www.mbbrowser.com/price/)

</details>

<details>
<summary><a href="https://www.yunlogin.com/"><strong>云登浏览器</strong></a></summary>

浏览器窗口和设备网络分开计费，支持导入自有设备、权限管理、窗口同步和开放 API。免费版 10 个窗口；官网示例为 30 窗口 ¥41.70/月、100 窗口 ¥149/月，5,000 个以上可定制。 [官网定价](https://www.yunlogin.com/price)

</details>

<details>
<summary><a href="https://www.mostlogin.com/"><strong>MostLogin</strong></a></summary>

提供“反检测浏览器 + 云手机”，支持多内核、API 与 MCP。套餐（季付 9 折、半年 8 折、年付 7 折）：Starter 免费（5 环境、1 所有者，含云同步、批量管理、API 2 次/秒与 MCP）；Plus $3/月起（年付 $2.1/月起，20–500 环境，API 5 次/秒）；Pro $70/月起（年付 $49/月起，600–10000 环境，API 10 次/秒）；Enterprise $550/月起（年付 $385/月起，10100–10 万+ 环境，API 20 次/秒）。云手机支持包月（$25/月/台起）或按需计费（设备租金 $0.1/15 分钟，单日封顶 $1.6；环境费 $0.02–0.03/24 小时）。 [官网定价](https://www.mostlogin.com/pricing)

</details>

<details>
<summary><a href="https://www.ixbrowser.com/"><strong>ixBrowser</strong></a></summary>

免费版和 Basic Developer 均为 100 个环境，每日创建 10 个、打开 100 次；免费版 2 席位，Basic Developer $9.99/年、10 席位。不限环境数的 Professional、Business、Enterprise 分别为 $3.99、$9.99、$19.99/月，含 20、50、150 席位，每日打开上限分别为 1,000、5,000、15,000 次。 [官网定价](https://www.ixbrowser.com/en/pricing)

</details>

<details>
<summary><a href="https://www.nstbrowser.io/"><strong>NSTBrowser</strong></a></summary>

提供 Browserless、RPA 和 API。按标准环境计算，免费版 500 环境、每天启动 30 次、3 名成员；Starter $29.90/月（2 万环境、每天 3,000 次），Growth $49.90/月（10 万环境、每天 2 万次），Scale $89.90/月（50 万环境、每天 5 万次）。内置代理 $0.40/GB 起。 [官网定价](https://www.nstbrowser.io/en/pricing)

</details>

<details>
<summary><a href="https://dicloak.cn/"><strong>DICloak</strong></a></summary>

支持指纹定制、RPA 自动化、窗口同步、Browser MCP Server 与开放 API，覆盖 Windows 与 macOS。套餐（年付 6 折）：Free $0/月（5 环境、1 成员、每日打开 15 次）；Base $8/月（年付 $4.8/月，每日打开 400 次，支持批量操作、数据同步与团队管理）；Plus $28.8/月（年付 $17.28/月，每日打开 5 万次，含窗口同步、Open API、500 个 RPA 任务及成员多端登录）；Share+ $138/月（年付 $82.8/月，成员席位与每日打开次数不限，适合中大型团队）。 [官网定价](https://dicloak.cn/pricing)

</details>

<details>
<summary><a href="https://github.com/za515217965/OKBrowser"><strong>OKBrowser</strong></a>（官网 <a href="https://okbrow.com/">okbrow.com</a>） ⭐ 1,642</summary>

基于 Chromium，支持多环境管理、窗口同步、批量操作和 API。免费版含 2 个独立环境；Pro 月付 $4.40，环境数不限，含所有者席位，额外成员按席位计费。

</details>

### 国际厂商（英文界面为主，海外团队常用）

<details>
<summary><a href="https://multilogin.com/"><strong>Multilogin</strong></a></summary>

整合云端浏览器环境、Android 云手机和代理。免费版含 5 个环境及一次性 30 分钟云手机时长。Pro 的 10、20、50 环境分别为 $11、$19、$29/月，年付分别为 $92、$159、$243。Business 月付 $40 起，年付 $336 起。 [官网定价](https://multilogin.com/pricing/)

</details>

<details>
<summary><a href="https://gologin.com/"><strong>GoLogin</strong></a></summary>

支持云端环境同步、Cloud Android、Browser MCP 与 AI 助手。免费版 3 个环境；Professional 10–100 环境，$9/月起；Business $99/月起；Enterprise $179/月；Custom $279/月起。年付折合月价分别为 $4.50、$49.50、$89.50、$139.50 起。 [官网定价](https://gologin.com/pricing/)

</details>

<details>
<summary><a href="https://dolphin-anty.com/"><strong>Dolphin Anty</strong></a></summary>

提供场景编辑器、窗口同步与本地 API。免费版 3 个环境，每月可创建 20 次。Starter $10/月起（20–60 环境）；Base $89/月（100 环境）；Team $159/月（300 环境）；Enterprise $299/月起（1,000 环境起）。后三档加购成员分别为 $10、$20、$25/人/月。 [官网定价](https://dolphin-anty.com/tarifs/)

</details>

<details>
<summary><a href="https://octobrowser.net/"><strong>Octo Browser</strong></a></summary>

支持团队协作、环境共享和内置代理商店。月付：Lite €10（3 环境），Starter €29 起，Base €79 起，Team €169 起，Advanced €329 起。Base 及以上支持 API。 [官网定价](https://octobrowser.net/pricing/)

</details>

<details>
<summary><a href="https://www.geelark.com/"><strong>GeeLark</strong></a></summary>

同一订阅管理浏览器环境与安卓云手机。免费版 2 环境、1 席位；Base、Pro 按所选规格计价，年付可省 25%。云手机默认 $0.007/分钟，包月 $29.90/台，并行槽 $39.90/个/月；2,000 分钟时长包 $14。 [官网定价](https://www.geelark.com/pricing/)

</details>

<details>
<summary><a href="https://ls.app/"><strong>Linken Sphere</strong></a></summary>

按会话数计费，提供云同步、多开与团队管理。Pure、Light、Pro、Premium 分别含 30、150、500、1,000 个会话，月付分别为 $30、$90、$160、$300；半年付 9 折，年付折合 $24、$72、$128、$240/月。 [官网定价](https://ls.app/pricing)

</details>

<details>
<summary><a href="https://undetectable.io/"><strong>Undetectable</strong></a></summary>

免费版同时保留 5 个云端环境、每月创建 50 次，含 1 个用户会话及 10 个浏览器配置。付费版本地环境不限，年付折合月价：Base 约 $34（50 云端环境），Professional 约 $69（100 云端环境），Custom 约 $139 起（200 云端环境起）。 [官网定价](https://undetectable.io/pricing/)

</details>

<details>
<summary><a href="https://kameleo.io/"><strong>Kameleo</strong></a></summary>

按同时运行的浏览器数计费，支持 Chromium 和 Firefox、本地存储与自动化 API。免费版 2 并发、300 分钟、100 云端配置、3 名成员。Startup 10–80 并发，€59/月起；Business 100–850 并发，€299/月起；Enterprise 1,000–10,000 并发，€1,499/月起。年付分别折合 €45、€225、€1,125/月起。 [官网定价](https://kameleo.io/pricing)

</details>

<details>
<summary><a href="https://incogniton.com/"><strong>Incogniton</strong></a></summary>

内置免费代理与 Cas AI 助手，适合个人与中小团队。套餐（半年 7 折、年付 6 折）：Starter 免费版（首 2 个月 10 环境，之后保留 3 环境）；Starter Plus $19.99/月（半年付 $13.99/月，10 环境）；Entrepreneur $29.99/月（半年付 $20.99/月，50 环境，含 API、Selenium/Puppeteer、同步器与 Cookie Collector）；Professional $79.99/月（半年付 $55.99/月，150 环境、3 团队席位）；Custom $149.99+/月（半年付 $104.99+/月，500–5000 环境、10+ 席位）。 [官网定价](https://incogniton.com/pricing/)

</details>

<details>
<summary><a href="https://www.vmlogin.us/"><strong>VMLogin</strong></a></summary>

提供 Windows 环境管理、子账号及 REST API。免费试用 3 天，可保存 5 个环境；Solo $99/月（200 环境）、Team $209/月（500 环境）、Scale $499/月（3,000 环境）。 [官网定价](https://www.vmlogin.us/pricing.html)

</details>

<details>
<summary><a href="https://hidemyacc.com/"><strong>Hidemyacc</strong></a></summary>

支持环境迁移、脚本自动化和窗口同步。月价：Mini $5（5 环境）、Starter $15（30 环境）、Base $25（100 环境）、Team $49（300 环境）、Business $99（1,000 环境）。Share 子账号 $3/月，只能使用共享环境。 [官网定价](https://hidemyacc.com/pricing)

</details>

<details>
<summary><a href="https://browser.vision/"><strong>Vision</strong></a></summary>

支持文件夹管理、团队协作与代理配置。常规月价：Micro $29（50 环境）、Base $79（150 环境）、Standard $129（300 环境）、Pro $189（500 环境）、Max $289（1,000 环境）、Ultra $389（1,500 环境）。另有限时折扣，增购成员单独计费。

</details>

<details>
<summary><a href="https://wade.is/"><strong>Wade X</strong></a></summary>

基于 Chromium，支持桌面和移动环境模拟、代理配置及自动化 API。Mini 月付 $30（30 个环境），另可选择 150、500、1,000、2,000、3,000、5,000 个环境。半年付 9 折，年付 8 折。 [官网定价](https://wade.is/pricing)

</details>

<details>
<summary><a href="https://indigobrowser.com/"><strong>Indigo Browser</strong></a></summary>

Indigo X 通过桌面端代理和 Web 控制台管理环境，支持 Mimic、Stealthfox、本地与云端存储。官网本次未能访问，试用条件与欧元报价待核实。

</details>

<details>
<summary><a href="https://driftstack.io/zh/"><strong>Driftstack</strong></a></summary>

基于 Apple WebKit 的云端 iPhone Safari 浏览器，支持 Windows 和 macOS 桌面端、17 款 iPhone 机型、按环境独立配置 SOCKS5 代理（付费套餐另支持内置 OpenVPN/WireGuard）、REST API、Python/TypeScript/Go SDK 与托管 MCP。提供 7 天免费试用（免绑卡）；付费按并发运行会话计费：Starter $59/月起，支持银行卡及 USDT/BTC/LTC 支付。 [官网定价](https://driftstack.io/zh/pricing/)

</details>

<details>
<summary><a href="https://gpmlogin.com/"><strong>GPM Login</strong></a></summary>

按激活设备数授权，支持本地存储、代理与 API 自动化。月租 $9/授权；买断 Starter $99（1 台）、Team-3 $209（3 台）、Team-5 $299（5 台）。

</details>

<details>
<summary><a href="https://cloakbrowser.dev/"><strong>CloakBrowser</strong></a></summary>

面向开发者的 Chromium 浏览器，可配合 Playwright 和 Puppeteer 使用。官网列出的 v159 构建覆盖 Linux x64/ARM64、Windows x64 与 macOS。免费密钥支持 1 个会话；按活跃会话数计费，Solo、Team、Business、Scale 的促销月价分别为 $19（5 个）、$49（20 个）、$199（200 个）、$499（2,000 个）。

</details>

<details>
<summary><a href="https://bablosoft.com/"><strong>Bablosoft (FingerprintSwitcher / BAS)</strong></a></summary>

BrowserAutomationStudio（BAS）用于可视化浏览器自动化；FingerprintSwitcher 提供指纹配置，可接入 Puppeteer、Playwright 或 Selenium。Premium 订阅 $30/月或 $60/3 个月。 [官网定价](https://fp.bablosoft.com)

</details>

<details>
<summary><a href="https://ghostbrowser.com/"><strong>Ghost Browser</strong></a></summary>

在一个窗口内用不同身份隔离标签页会话。免费版最多 3 个身份，可为身份或工作区分配自有代理。Basic 年付 $240/人（折合 $20/月），Pro 年付 $540/人（折合 $45/月），提供更细的代理控制。 [官网定价](https://ghostbrowser.com/pricing/)

</details>

<details>
<summary><a href="https://detect.expert/"><strong>VektorT13 (Detect Expert)</strong></a></summary>

提供浏览器指纹检测、IP 审计、检测扩展及基于虚拟机的 Antidetect System。Personal 与 Premium Edition 面向不同场景，订阅权益与各项检测额度需分别核对。

</details>

## 代理

动态住宅代理通常按实际用量收费，也可以预购流量包。静态 ISP 代理通常按 IP 数量和租期收费。比较套餐时，先算买够所需流量或 IP 至少要花多少钱，再看单价。[6 GB 用量怎么算](docs/browser-selection.md#每月用-6-gb-代理流量该买多大的包)

> 2027-01-01 整理。按流量购买时，要看每 GB 的价格和流量有效期；按 IP 购买时，还要比较租期、带宽和共享方式。小额购买不一定能享受批量采购的最低价。

<details>
<summary><a href="https://rola-ip.co/?code=05368MWA"><strong>Rola IP</strong></a></summary>

提供动态住宅、静态 ISP、移动和不限量端口。动态住宅按量 $4/GB；30 天流量包按用量分档，官网示例为 $2.50、$2、$1 和 $0.60/GB。

</details>

<details>
<summary><a href="https://proxy-seller.com/?partner=4DE8621BDA7A41AB"><strong>Proxy-Seller</strong></a></summary>

提供住宅、移动、ISP、数据中心 IPv4 和 IPv6 代理。官网起价：住宅 $1.45/GB、IPv4 $0.49/IP、ISP $0.98/IP、移动 $10/IP。原优惠码 `ZJT15` 是否适用请在结算页确认。 [官网定价](https://proxy-seller.com/price/)

</details>

<details>
<summary><a href="https://get.brightdata.com/jdpda3d3pu8n"><strong>Bright Data</strong></a></summary>

提供住宅、静态 ISP 和数据中心代理，可按国家、城市、邮编或 ASN 定向。住宅按量标准价 $8/GB，页面活动价 $4/GB；月付套餐标准单价按用量降至 $7、$6、$5/GB。 [官网定价](https://brightdata.com/pricing/proxy-network/residential-proxies)

</details>

<details>
<summary><a href="https://oxylabs.io/"><strong>Oxylabs</strong></a></summary>

提供住宅、ISP、数据中心和移动代理。住宅 Starter $15/月、Basic $100/月、Flexible $500/月，支持追加用量；企业档另行报价，税费依地区而定。 [官网定价](https://oxylabs.io/pricing/residential-proxy-pool)

</details>

<details>
<summary><a href="https://decodo.com/"><strong>Decodo</strong></a>（原 Smartproxy）</summary>

原 Smartproxy。住宅按量 $4/GB；订阅从 3GB 档 $3.75/GB 到 100GB 档 $2.75/GB，企业档从 250GB 的 $2.50/GB 到 1TB 的 $2/GB。与中文站 smartproxy.cn 是不同服务。 [官网定价](https://decodo.com/proxies/residential-proxies/pricing)

</details>

<details>
<summary><a href="https://www.kuaidaili.com/"><strong>快代理</strong></a></summary>

提供短效、隧道、独享和海外住宅代理。套餐按带宽、并发、IP 数量或流量区分，本次公开页面未显示完整报价。 [官网定价](https://www.kuaidaili.com/pricing/)

</details>

<details>
<summary><a href="https://www.qg.net/product/proxyip.html"><strong>青果网络</strong></a></summary>

提供隧道、短效动态、长效住宅、独享静态及海外 HTTP 代理。支持账密或白名单认证，按产品规格和使用周期报价。

</details>

<details>
<summary><a href="https://www.shenlongproxy.com/"><strong>神龙代理</strong></a></summary>

海外动态 IP 服务，官网批量起价为动态数据中心 ¥5.66/GB、动态住宅 ¥7.31/GB、长效 ISP ¥0.60/IP/天。另有按带宽计费的产品。

</details>

<details>
<summary><a href="https://www.ipidea.net/"><strong>IPIDEA</strong></a></summary>

历史住宅代理品牌。官网本次未能访问。[Google 威胁情报报告](https://cloud.google.com/blog/topics/threat-intelligence/disrupting-largest-residential-proxy-network) 记录了 2026 年针对 IPIDEA 网络的处置行动，并列出 922 Proxy、Luna Proxy、PIA S5 Proxy 等关联品牌。

</details>

<details>
<summary><a href="https://www.922proxy.com/?inviter_code=eac554c7"><strong>922 Proxy</strong></a></summary>

原邀请页返回 404，当前域名首页为 VPN 和网络隐私资讯站，未确认原代理服务仍可购买。保留品牌供查阅历史资料。

</details>

<details>
<summary><a href="https://www.lunaproxy.com/register?Invitation_code=59NQELMK"><strong>LunaProxy</strong></a></summary>

曾提供动态住宅、静态住宅及数据中心代理。原注册页与首页本次均未能访问，服务状态和报价待核实。

</details>

<details>
<summary><a href="https://account.piaproxy.com/register?invitation_code=9SOOQJZT"><strong>PIA Proxy</strong></a></summary>

也称 PIA S5 Proxy，曾提供按 IP 或流量计费的住宅代理。原注册页与首页本次均未能访问，服务状态和报价待核实。

</details>

<details>
<summary><a href="https://www.kookeey.com/"><strong>Kookeey</strong></a></summary>

动态住宅和移动代理按流量计费，静态 ISP 与静态数据中心代理按 IP 包月。动态住宅定价页展示 ¥10/GB，具体单价随流量包与活动变化。 [官网定价](https://www.kookeey.com/pricing/residential-proxies)

</details>

<details>
<summary><a href="https://soax.com?afmc=9e"><strong>SOAX</strong></a></summary>

住宅和移动代理共用费率，按地区分三档。一级地区按量 $5/GB；Builder $200/月、$3/GB；Team $500/月、$2.20/GB；Scale $1,500/月、$1.50/GB；Enterprise $3,000/月起、低至 $0.85/GB。常规套餐额度可结转 60 天，未含增值税。 [官网定价](https://soax.com/pricing)

</details>

<details>
<summary><a href="https://iproyal.com/?r=381340"><strong>IPRoyal</strong></a></summary>

提供住宅、ISP、数据中心与移动代理。住宅订阅 1GB 为 $7/GB、2GB 为 $5.95/GB、10GB 为 $5.25/GB，定制档低至 $1.75/GB。订阅较按量购买优惠 5%。 [官网定价](https://iproyal.com/pricing/residential-proxies/)

</details>

<details>
<summary><a href="https://www.webshare.io/?referral_code=r5ah58acc1n1"><strong>Webshare</strong></a></summary>

以便宜的数据中心代理和免费额度出名，后来也加上了轮换住宅和静态 ISP。免费版 10 个共享数据中心代理、1GB/月，不限时长、不绑卡。数据中心付费从 $2.99/月（100 个）起，量大可到约 $0.018/个。轮换住宅 $3.50/GB 起，3,000GB 档 $1.40/GB。静态 ISP $6/月起（20 个）。年付约比月付低 30%。 [官网定价](https://www.webshare.io/pricing)

</details>

<details>
<summary><a href="https://dataimpulse.com/?aff=10601"><strong>DataImpulse</strong></a></summary>

住宅代理 $1/GB 起，批量报价可至 $0.80/GB。数据中心 $0.50/GB、移动代理 $2/GB。支持国家、城市、邮编和 ASN 定向。

</details>

<details>
<summary><a href="https://rayobyte.com/"><strong>Rayobyte</strong></a></summary>

提供住宅、ISP、数据中心代理及抓取 API。Premium 住宅支持国家、城市、邮编、ASN 定向，$0.50/GB 起；Scale 住宅面向大流量采购，$0.0095/GB 起，适用条件与定向能力不同。 [官网定价](https://rayobyte.com/products/scale-residential-proxies/)

</details>

<details>
<summary><a href="https://nodemaven.com/"><strong>NodeMaven</strong></a></summary>

提供住宅、移动和数据中心代理，支持按国家、城市及 ISP 筛选。官网提供 $3.50 的 750MB 试用包，正式套餐需另选流量与订阅周期。

</details>

<details>
<summary><a href="https://proxyempire.io/"><strong>ProxyEmpire</strong></a></summary>

提供轮换住宅、静态住宅和移动代理。轮换住宅试用 $1.97；1GB 按量原价 $7，官网展示 `EMPIRE50` 活动价 $3.50，批量活动单价低至 $1.50/GB。 [官网定价](https://proxyempire.io/rotating-residential-proxies/)

</details>

<details>
<summary><a href="https://geonode.com/"><strong>GeoNode</strong></a></summary>

提供轮换住宅、不限量住宅、ISP 和数据中心代理。批量起价：住宅 $0.27/GB、ISP $1.25/IP、数据中心 $0.14/GB；不限量住宅 $1,800/月起。 [官网定价](https://geonode.com/pricing)

</details>

<details>
<summary><a href="https://www.thordata.com/zh"><strong>ThorData</strong></a></summary>

提供住宅、移动、静态 ISP、数据中心代理和抓取 API。官网展示住宅批量优惠价 $0.65/GB 起，移动代理 $2.20/GB 起。静态 IP 与不限量方案单独计费。 [官网定价](https://www.thordata.com/zh/pricing/residential-proxies)

</details>

<details>
<summary><a href="https://www.ipwo.net"><strong>IPWO</strong></a></summary>

动态住宅 5GB ¥100、20GB ¥350、50GB ¥780、100GB ¥1,388，批量低至 ¥9.40/GB。静态住宅 ¥35/IP/月，不限量住宅 ¥1.60/天起。支持城市定向、HTTP(S) 和 SOCKS5。 [官网定价](https://www.ipwo.net/pricing/residential-proxies)

</details>

<details>
<summary><a href="https://www.swiftproxy.net/"><strong>Swiftproxy</strong></a></summary>

提供动态住宅和静态 ISP 代理。官网本次要求访问验证，未能核实流量包与不限量端口的现价。

</details>

<details>
<summary><a href="https://1024proxy.com/"><strong>1024proxy</strong></a></summary>

提供按流量或线路计费的动态住宅代理。标准流量 $0.49/GB 起，高级流量 $0.90/GB 起，动态线路 $0.027/IP 起。另有按带宽计费的不限量方案。 [官网定价](https://1024proxy.com/pricing/residential/)

</details>

<details>
<summary><a href="https://www.quanqiudaili.com/"><strong>全球代理</strong></a></summary>

提供动态住宅、静态住宅和数据中心代理，按流量或 IP 租期计费。可用地区与套餐需在控制台确认。

</details>

<details>
<summary><a href="https://www.smartproxy.cn/"><strong>SmartProxy（smartproxy.cn）</strong></a></summary>

提供动态住宅和静态住宅代理，支持账密与 API 提取。官网标称 9,000 万以上住宅 IP、195 个地点。此中文站与已更名为 Decodo 的 Smartproxy 不同。 [官网定价](https://www.smartproxy.cn/buy/dynamic)

</details>

<details>
<summary><a href="https://surfshark.com/zh"><strong>Surfshark</strong></a></summary>

消费级 VPN，按订阅周期计费，不是按 GB 或独立 IP 租期出售的住宅代理。官网中文页本次未能核实续费价格。

</details>

<details>
<summary><a href="https://cliproxy.com/"><strong>Cliproxy</strong></a></summary>

提供动态住宅、长效静态 IP 和不限量端口。首页展示动态住宅 $0.58/GB 起，静态 IP $1.80/IP 起，不限量端口 $0.38/天起。不同产品的最低购买量和租期不同。 [官网定价](https://cliproxy.com/pricing/residential-proxies/)

</details>

<details>
<summary><a href="https://9proxy.com/sign-up?inviteCode=9P_3YVqNdK8"><strong>9Proxy</strong></a></summary>

住宅代理服务。公开注册页未显示可核实的套餐单价，购买前需确认按 IP 还是按流量扣费，以及剩余额度的有效期。

</details>

<details>
<summary><a href="https://tradeproxy.net/"><strong>Tradeproxy</strong></a></summary>

提供动态与静态 IP。官网本次返回 403，未能核实可售地区、租期及单价。

</details>

<details>
<summary><a href="https://blurpath.cdjxhy.top/"><strong>Blurpath</strong></a></summary>

原收录为海外动态与静态住宅代理。官网本次未能访问，服务状态和报价待核实。

</details>

<details>
<summary><a href="https://ip-cats.com/"><strong>IP Cats</strong></a></summary>

提供不限流量的 ISP 代理，按地区选择。官网列有英国伦敦、美国等选项，部分标价 $8.90，未注明统一租期。

</details>

<details>
<summary><a href="https://github.com/TheGP/4g-proxies-providers"><strong>4G / 移动代理清单</strong></a> ⭐ 53</summary>

移动代理服务商与供应方联系方式清单，不计入上面的品牌数量。

</details>

## 云手机
- [VMOS 云手机](https://www.vmoscloud.com/invite/vmosagol49lj)

## 浏览器
- [Hyperbrowser](https://www.hyperbrowser.ai/) — 面向 AI Agent 的云浏览器与自动化服务
- [页问（Tabbit）](https://www.tabbit.com/) — 支持上下文问答、资料整理与任务执行的 AI 浏览器

## 网址

仓库文档：[WebDriver 简介](docs/WebDriver%20简介.md) · [Selenium 简介](docs/Selenium%20简介.md)

- [Chromium 指纹浏览器开发教程](http://tup.com.cn/booksCenter/book_10860901.html)
- [geckodriver](https://github.com/mozilla/geckodriver) ⭐ 7,472 — 通过 Marionette 为 Firefox 提供 WebDriver Classic 接口
- [ChromeDriver 使用入门](https://developer.chrome.google.cn/docs/chromedriver/get-started?hl=zh-cn)
- [Selenium](https://www.selenium.dev/)
- [下载 ChromeDriver（Chrome 115 及更高版本）](https://googlechromelabs.github.io/chrome-for-testing/)
- [Chromium 中文文档](https://github.com/ahangchen/Chromium_doc_zh) ⭐ 875 — Chromium 架构与源码学习资料
- [Puppeteer 官方文档](https://pptr.dev/) · [中文文档（旧版）](https://puppeteer.bootcss.com/)
- [Chrome 无头模式](https://developer.chrome.com/docs/automation-and-testing/headless?hl=zh-cn)
- [Mitigating Browser Fingerprinting in Web Specifications](https://w3c.github.io/fingerprinting-guidance/)
- [Chromium coding style](https://chromium.googlesource.com/chromium/src/+/main/styleguide/styleguide.md)
- [Chrome教程](https://www.javatiku.cn/chrome.html)
- [内置 AI](https://developer.chrome.google.cn/docs/ai/built-in?hl=zh-cn)

## 资源导航
- [2345 出海导航](https://www.chuhai2345.com/)
- [Hubstudio 资源导航](https://www.hubstudio.cn/zy/)

## 检测网站
- [Whoer](https://whoer.net/zh) — 公网 IP 与网络隐私检测
- [BrowserScan](https://www.browserscan.net/) — 浏览器指纹、IP、WebRTC 和 DNS 检测
- [IPPure](https://ippure.com/) — IP 地址、纯净度、风险、指纹，以及 VPN、WebRTC、DNS 泄露检测
- [IPOK](https://ipok.io/) — 多源聚合的 IP 纯净度与风险值，覆盖代理、VPN、Tor、黑名单、机房与住宅，以及双栈、WebRTC 和 DNS 泄露
- [IPLark](https://iplark.com/) — 多库 IP 查询，含地理位置、ASN、网络类型、代理检测、IP 评分，以及浏览器与 TLS 指纹
- [Scamalytics](https://scamalytics.com/) — IP 欺诈风险评分，可识别代理，并提供在线查询、API 与批量检测
- [ipdata](https://ipdata.co/) — IP 地理定位与威胁情报，含 VPN、Tor、代理、黑名单与信誉分，提供 API
- [ipapi.is](https://ipapi.is/) — IP 地理定位 API，含机房、VPN、代理、Tor 与滥用检测
- [ipleak](https://ipleak.net/) — 检测公网 IP、WebRTC、DNS 与 Torrent 泄露，并展示归属地与请求头
- [IPinfo](https://ipinfo.io/) — IP 地理定位、ASN、WHOIS，以及 VPN、代理、Tor 和住宅代理检测
- [ip-find](https://ip-find.com/) — 免费查询公网 IP、归属地、ASN 与风险分，并检测 WebRTC、DNS 泄露和连通性

## 文章
- [源码级反爬虫 Chromium：深度解析 CloakBrowser 的 57 个 C++ 指纹补丁与下一代浏览器伪装架构](https://www.chenxutan.com/d/2291.html)
- [Web Scraping with Camoufox: A Developer's Complete Guide](https://decodo.com/blog/web-scraping-guide-with-camoufox)
- [超级简单的静态住宅 IP 配置教程](https://github.com/imqixia/howtoisp) ⭐ 142 — 使用 Clash Verge 配置静态住宅 IP 的教程
- [使用 Patchright 绕过浏览器机器人检测](https://zhuanlan.zhihu.com/p/1951923313946363856)
- [Patchright Lite MCP](https://www.mcpworld.com/zh/detail/94e6c9f379d4382ccbcba837f58b7ce0)
- [Chrome 多开管理工具迎来 2.0 重磅升级，IP 代理助手 V3 也焕新登场！](https://x.com/DevilflasherX/status/1916487254891274703)
- [2025 年击败 BotBrowser：极验如何阻止跨平台指纹浏览器](https://blog.geetest.com/article/521fa5b494b8fc91d2065ed86bf88e50)
- [浏览器指纹，一个挺实用的知识点](https://juejin.cn/post/7551732869267390503)
- [99%的前端不知道！Chrome底层竟藏着这些黑科技](https://juejin.cn/post/7479994388023640118)
- [What is CreepJS Browser Fingerprint and How to Bypass It](https://scrapfly.io/blog/posts/browser-fingerprinting-with-creepjs)
- [什么是浏览器指纹？2025年保护自己隐私的工具](https://github.com/liw10793/protect-privacy) ⭐ 4 — 浏览器指纹原理与隐私保护工具介绍
- [浏览器指纹-探究前端如何识别用户设备](https://juejin.cn/post/7511915154032853018)
- [魔改编译-永久解决selenium痕迹（一）](https://juejin.cn/post/7522303972755669044)
- [浏览器指纹你知道吗](https://juejin.cn/post/7418793629597270066)
- [Chromium内核浏览器编译记（一）踩坑实录](https://www.jianshu.com/p/0b9922ae5b23)
- [Patchright 使用教程](https://blog.csdn.net/gitblog_01006/article/details/147006976)
- [2025年最佳免费浏览器指纹测试工具](https://www.dailiproxy.com/best-free-browser-fingerprint-testing-tools/)
- [BotBrowser，绕过Captcha验证码工具的指纹浏览器](https://zhuanlan.zhihu.com/p/1895411741854266631)
- [基于Node+HeadlessBrowser的浏览器自动化方案](https://juejin.cn/post/7497167199158796322)
- [前端黑科技：浏览器指纹解析](https://juejin.cn/post/7437493978676002816)
- [指纹浏览器开发教程](https://ebrower.com/easybrpcclass/gongnengjishu.html)
- [Chromium源码学习（1）—— 拉取源码，编译](https://juejin.cn/post/7374231256115019813)
- [chromium以及指纹浏览器的进阶](https://blog.csdn.net/PingGuoAiShangMaiD/article/details/140616410)
- [编译自己的指纹浏览器](https://blog.csdn.net/w1101662433/category_12647225.html)
- [【NestJS全栈之旅】应用篇：通用爬虫服务三两事儿](https://juejin.cn/post/7434869636506435624)
- [爬虫自动化之定制浏览器随机指纹](https://www.52pojie.cn/forum.php?mod=viewthread&tid=1648410)
- [chromium浏览器定制 | 高匿名爬虫随机指纹](https://blog.csdn.net/weixin_42557907/article/details/122798724)
- [chromium浏览器定制 | 随机canvas画布](https://blog.csdn.net/weixin_42557907/article/details/123059379)
- [List of Chromium Command Line Switches](https://peter.sh/experiments/chromium-command-line-switches/)
- [CDP和Chrome](https://blog.csdn.net/daliucheng/article/details/136160807)
- [Web远程调试介绍](https://www.jianshu.com/p/2374d810aef0)
- [伪指纹浏览器开发的那些事](https://juejin.cn/post/7327642905245433891)
- [你的浏览器，独一无二--解读浏览器指纹](https://juejin.cn/post/6850418118171475982)
- [爬虫工具Botasaurus简介](https://blog.csdn.net/weixin_46846685/article/details/141282701)
- [汝为傀儡，吾来操纵(🍄Puppeteer🍄)](https://juejin.cn/post/7379512671617679412)
- [这款比谷歌浏览器还干净、流畅的PC浏览器，你用过吗？](https://zhuanlan.zhihu.com/p/689246360)

## B 站
- [Roxy 浏览器](https://space.bilibili.com/3690978955233294?spm_id_from=333.337.0.0)
- [AdsPower浏览器](https://space.bilibili.com/619999649)
- [比特指纹浏览器](https://space.bilibili.com/2018852957)
- [Hubstudio](https://space.bilibili.com/2136477373)
- [出海OldBaby](https://space.bilibili.com/3537111699426233)

## 知乎
- [Roxy 浏览器](https://www.zhihu.com/people/roxybrowser)
- [AdsPower指纹浏览器](https://www.zhihu.com/org/adspowerzhi-wen-liu-lan-qi)

## 视频
- [chromium指纹浏览器](https://www.bilibili.com/video/BV1WgdUYdEnb)
- [Chromium 定制](https://www.bilibili.com/video/BV1e7o2YTE5s)
- [我做出了指纹浏览器平替](https://www.bilibili.com/video/BV1bw9VYtEWm/)
- [指纹浏览器，安卓模拟器，谁才是养号神器，平台账号风控和硬件伪装的六大层次](https://www.bilibili.com/video/BV1J2HWeLEcD/)
- [浏览器指纹是什么？14种指纹背后的技术原理](https://www.bilibili.com/video/BV1VmmNYAE53/)
- [2024最新chromium指纹浏览器开发课程](https://www.bilibili.com/video/BV1zT421X768/)
- [指纹浏览器专题](https://space.bilibili.com/172381477)
- [轻量级爬虫过风控指纹浏览器开发教程](https://www.bilibili.com/video/BV19i421f7x5/)
- [浏览器指纹](https://www.bilibili.com/video/BV1WH4y1n7qq/)
- [chromium随机指纹浏览器定制-解决爬虫痛点](https://www.bilibili.com/video/BV1nM411P7k6/)
- [selenium和playwright工具类保持登录](https://www.bilibili.com/video/BV1ww411Y7T9/)
- [Python爬虫实战第20关H06 - 初识浏览器指纹：Selenium是如何被反爬的](https://www.bilibili.com/video/BV1sW4y1N7s8/)
- [什么是指纹浏览器，怎么检测指纹浏览器](https://www.bilibili.com/video/BV15r421b7eS/)
- [JS逆向](https://www.bilibili.com/video/BV1ov4y1w7xT/)
- [【指纹浏览器】互联网运营必备隐藏身份工具](https://www.bilibili.com/video/BV195411y775/)
- [深入浏览器内核](https://www.bilibili.com/video/BV1tj411P7dF/)
- [我写了一个开源的指纹浏览器](https://www.bilibili.com/video/BV1uYBcY9ERL/)

## 资源集合

> 2027-01-01 核对了 151 个外部 GitHub 仓库，其中 136 个能查到公开信息，另有 15 个未找到对应的公开仓库。各分类按 Star 数从高到低排列。未查到的仓库列在分类末尾，不记为 0 Star。

- [untidetect-tools](https://github.com/TheGP/untidetect-tools) ⭐ 2,124 — 反检测工具、浏览器、验证码求解与接码服务清单
- [2025年排名前30的指纹浏览器汇总（最新整理）](https://github.com/pukaranda1/zhiwenliulanqi) ⭐ 215 — 指纹浏览器产品汇总
- [awesome-fingerprinting](https://github.com/embeddinglayer/awesome-fingerprinting) ⭐ 91 — 浏览器指纹研究、项目与资料集
- [Everything-About-Captchas](https://github.com/TheGP/Everything-About-Captchas) ⭐ 67 — 验证码库、求解器与评分资料清单
- [收集常用的浏览器指纹检测平台汇总](https://github.com/vals38085/zhiwenjiance) ⭐ 32 — 浏览器指纹检测平台汇总
- [9款最佳免费浏览器指纹测试工具](https://github.com/enqi996/free-zhiwen-browser) ⭐ 4 — 免费浏览器指纹测试工具整理
- [全球7大指纹浏览器排行榜：哪个最适合你？](https://github.com/atiharox35/fingerprint-browser-ranking) ⭐ 4 — 指纹浏览器排行整理
- [antidetect-browser](https://github.com/hisune/antidetect-browser) ⭐ 0 — 指纹浏览器（防关联浏览器）资源整理

## 开源

管理独立环境，可查阅[配置管理](#多开--环境--配置管理)；编写浏览器测试，可查看[自动化框架](#浏览器自动化--反检测自动化框架)；想知道浏览器会暴露哪些信息，可使用[指纹检测](#指纹检测--分析工具)。公开仓库的代码不一定能自由分发，详见[许可证核对方法](docs/browser-selection.md#公开仓库都能商用吗)。

> 简介根据仓库说明和项目文档整理。部分仓库只提供客户端、接口或文档，使用和分发前请查阅各项目的许可证。

### 指纹 / 反检测浏览器（成品）

- [CloakBrowser](https://github.com/CloakHQ/CloakBrowser) ⭐ 36,525 — 基于 Chromium 的隐私浏览器，提供源码级指纹配置和兼容 Playwright 的接口
- [Camoucat（原 Camoufox）](https://github.com/daijro/camoucat) ⭐ 15,408 — 基于 Firefox 的开源浏览器，面向网页采集与 AI Agent
- [jo-inc/camofox-browser](https://github.com/jo-inc/camofox-browser) ⭐ 12,918 — 面向 AI Agent 的隐身无头浏览器，可替换 Puppeteer / Playwright
- [VirtualBrowser](https://github.com/Virtual-Browser/VirtualBrowser) ⭐ 3,367 — 免费指纹浏览器，支持独立浏览环境
- [BotBrowser](https://github.com/botswin/BotBrowser) ⭐ 2,698 — 提供统一指纹防护的隐私浏览器内核
- [Ant-Browser](https://github.com/black-ant/Ant-Browser) ⭐ 2,534 — 指纹浏览器
- [ShardBrowser](https://github.com/ProxyShard/ShardBrowser) ⭐ 2,125 — ShardX 团队维护的开源浏览器启动器，支持多账号管理
- [GeekezBrowser](https://github.com/EchoHS/GeekezBrowser) ⭐ 1,198 — 基于 Electron、Puppeteer 与 Xray-core 的指纹浏览器
- [undetectable-fingerprint-browser](https://github.com/itbrowser-net/undetectable-fingerprint-browser) ⭐ 883 — 开源指纹伪装方案，对标 Multilogin、Incogniton 和 Kameleo，可配合 Selenium、Playwright 与 Puppeteer
- [OpenBrowser](https://github.com/sheying2013/OpenBrowser) ⭐ 865 — 本地指纹浏览器，支持多环境、代理、同步与 RPA
- [Prism-Browser-Community](https://github.com/DFarm6/Prism-Browser-Community) ⭐ 827 — 基于 Chromium 与 Electron 的本地多配置指纹浏览器
- [simprint](https://github.com/Simprint/simprint) ⭐ 720 — 可编程的开源浏览器工作区，支持隔离不同环境
- [redf0x1/camofox-browser](https://github.com/redf0x1/camofox-browser) ⭐ 472 — 面向 AI Agent 的 Camoufox REST 服务，支持 OpenClaw 插件
- [fury-antidetect-browser](https://github.com/furyteamtop/fury-antidetect-browser) ⭐ 309 — 基于 Chromium 158 的开源反检测浏览器，在 C++ 层伪装指纹，按配置管理身份和代理，并内置 MCP
- [XChrome](https://github.com/chanawudi/XChrome) ⭐ 296 — 开源指纹浏览器，支持指纹隔离、群控、脚本与 API
- [foxprofile](https://github.com/chienbm98/foxprofile) ⭐ 236 — 开源反检测浏览器配置管理器，隔离指纹、Cookie 和代理，支持 Camoufox、Chrome、REST API 与 MCP
- [kameleo](https://github.com/kameleo-io/kameleo) ⭐ 234 — 面向抓取与自动化的反检测浏览器，在 Chromium 和 Firefox 引擎层伪装指纹，可自托管和 Docker，并接入 Selenium、Playwright 与 Puppeteer
- [Open-Anti-Browser](https://github.com/Wtcity22/Open-Anti-Browser) ⭐ 95 — 支持 Chrome 与 Firefox 的开源指纹浏览器
- [AntidetectBrowserSolution](https://github.com/MaestroOfAutomation/AntidetectBrowserSolution) ⭐ 72 — 支持 AI 自动化的多环境浏览器，按账号隔离代理、Cookie 和设备配置
- [luna-browser](https://github.com/musiclover789/luna-browser) ⭐ 58 — Luna 浏览器文档与 Chrome DevTools Protocol 资料
- [ghostfox](https://github.com/autokeren/ghostfox) ⭐ 28 — 基于 Gecko 的智能体浏览器，提供 MCP 工具及无障碍树与页面视觉信息
- [antibrow](https://github.com/antibrow/antibrow) ⭐ 22 — 内核级反检测浏览器，沿用现有 Playwright 写法，带 Python 与 Node SDK，并可接 MCP
- [ruyiBrowser](https://github.com/LoseNine/ruyiBrowser) — GitHub 未找到公开仓库
- [social-browser](https://github.com/absunstar/social-browser) — GitHub 未找到公开仓库
- [YSbrowser](https://github.com/selfshore/YSbrowser) — GitHub 未找到公开仓库
- [Fingerprint-Browser](https://github.com/gihugui/Fingerprint-Browser) — GitHub 未找到公开仓库
- [FingerPrintJSBrowser](https://github.com/LoseNine/FingerPrintJSBrowser) — GitHub 未找到公开仓库
- [firefox-fingerprintBrowser](https://github.com/LoseNine/firefox-fingerprintBrowser) — GitHub 未找到公开仓库
- [invisible_firefox](https://github.com/feder-cr/invisible_firefox) — GitHub 未找到公开仓库

### 指纹 Chromium / 内核源码级定制

- [fingerprint-chromium](https://github.com/adryfish/fingerprint-chromium) ⭐ 3,446 — 基于 Ungoogled Chromium 的开源指纹浏览器
- [ovobrowser](https://github.com/ovobrowsersupport/ovobrowser) ⭐ 1,922 — 在源码层修改指纹的 Chromium 内核
- [clearcote-browser](https://github.com/clearcotelabs/clearcote-browser) ⭐ 341 — 可从源码构建的隐身 Chromium，在引擎层伪装指纹、去掉谷歌组件，并可直接替换 Playwright
- [chrome-power-chromium](https://github.com/zmzimpl/chrome-power-chromium) ⭐ 141 — chrome-power 修改过的 Chromium 源码
- [Venom-aoman](https://github.com/z-bool/Venom-aoman) ⭐ 108 — 通过伪造浏览器环境绕过部分限制的去指纹浏览器
- [openFpchromium](https://github.com/FPEsocrter/openFpchromium) ⭐ 57 — 开源指纹浏览器的 Chromium 开发资料
- [chromium_fingerprint](https://github.com/xingzheseo/chromium_fingerprint) — GitHub 未找到公开仓库

### 轻量 / 嵌入式浏览器内核

- [ladybird](https://github.com/LadybirdBrowser/ladybird) ⭐ 73,367 — 真正独立实现的网页浏览器
- [obscura](https://github.com/h4ckf0r0day/obscura) ⭐ 47,407 — 面向 AI Agent 与网页抓取的无头浏览器
- [Lightpanda Browser](https://github.com/lightpanda-io/browser) ⭐ 44,150 — 面向 AI 与自动化的无头浏览器
- [miniblink49](https://github.com/weolar/miniblink49) ⭐ 7,845 — 轻量 Blink 内核，用于在应用里嵌入 HTML 界面
- [cef](https://github.com/chromiumembedded/cef) ⭐ 4,971 — 把 Chromium 嵌入其他应用的框架
- [mini_chromium](https://github.com/chromium/mini_chromium) ⭐ 318 — 从 Chromium 抽出的少量底层基础例程
- [miniblink132](https://github.com/weolar/miniblink132) ⭐ 55 — 轻量浏览器内核
- [miniblink](https://miniblink.net/index.html) — 轻量浏览器内核官网，源码见 miniblink49 与 miniblink132

### Chromium 构建 / 编译 / 部署

- [ungoogled-chromium-windows](https://github.com/ungoogled-software/ungoogled-chromium-windows) ⭐ 2,726 — ungoogled-chromium 的 Windows 打包
- [Sparticuz/chromium](https://github.com/Sparticuz/chromium) ⭐ 1,680 — 供 Serverless 平台使用的 Chromium 构建
- [chrlauncher](https://github.com/henrypp/chrlauncher) ⭐ 1,068 — Chromium 便携启动与更新器
- [chromium-win64](https://github.com/Hibbiki/chromium-win64) ⭐ 954 — Windows x64 的 Chromium 构建
- [docker-chromium](https://github.com/linuxserver/docker-chromium) ⭐ 424 — 可在网页里访问的 Debian 容器版 Chromium

### 常规 / 隐私浏览器

- [brave-browser](https://github.com/brave/brave-browser) ⭐ 24,675 — 覆盖 Android、iOS、Linux、macOS 与 Windows 的浏览器
- [helium](https://github.com/imputnet/helium) ⭐ 24,529 — 注重隐私与性能的网页浏览器
- [minbrowser](https://github.com/minbrowser/min) ⭐ 9,310 — 注重速度与隐私的轻量浏览器
- [iceraven-browser](https://github.com/fork-maintainers/iceraven-browser) ⭐ 6,666 — 基于 Firefox 的 Android 浏览器

### 浏览器自动化 / 反检测自动化框架

- [stagehand](https://github.com/browserbase/stagehand) ⭐ 26,459 — 用来提取网页数据并与页面交互的 SDK，可从 Claude Code、Codex 等助手接入（官网 [stagehand.dev](https://www.stagehand.dev/)）
- [automa](https://github.com/AutomaApp/automa) ⭐ 21,749 — 用积木流程自动化操作浏览器的扩展
- [SeleniumBase](https://github.com/seleniumbase/SeleniumBase) ⭐ 13,364 — 覆盖端到端测试、网页抓取与隐身模式的浏览器自动化框架
- [undetected-chromedriver](https://github.com/ultrafunkamsterdam/undetected-chromedriver) ⭐ 12,946 — 用于降低自动化特征的 Selenium ChromeDriver
- [steel-browser](https://github.com/steel-dev/steel-browser) ⭐ 8,173 — 面向 AI Agent 的开源浏览器 API 与沙箱
- [pydoll](https://github.com/autoscrape-labs/pydoll) ⭐ 7,193 — 不依赖 WebDriver 的 Chromium 自动化库
- [browser-act/skills](https://github.com/browser-act/skills) ⭐ 6,512 — 面向 AI Agent 的浏览器自动化 CLI，支持人工接管、并行任务和多账号隔离
- [bb-browser](https://github.com/epiral/bb-browser) ⭐ 6,267 — 通过 CLI 和 MCP 让 AI Agent 操控本机已登录的 Chrome
- [nodriver](https://github.com/ultrafunkamsterdam/nodriver) ⭐ 5,201 — undetected-chromedriver 的后续项目，用于网页自动化
- [chrome-remote-interface](https://github.com/cyrus-and/chrome-remote-interface) ⭐ 4,558 — Node.js 的 Chrome DevTools 协议接口
- [invisible_playwright](https://github.com/oss-invisible/playwright) ⭐ 2,770 — 兼容 Playwright API 的无头浏览器自动化框架
- [patchright-nodejs](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright-nodejs) ⭐ 827 — 反检测向的 Playwright Node.js 版本
- [cyCronet](https://github.com/2833844911/cyCronet) ⭐ 242 — 基于 Cronet 模拟 Chrome 请求协议指纹的 HTTP 客户端，可自定义 TLS 套件和代理，用法接近 requests
- [chromium-bidi](https://github.com/GoogleChromeLabs/chromium-bidi) ⭐ 180 — Chromium 的 WebDriver BiDi 实现
- [undetected-browser](https://github.com/AlloryDante/undetected-browser) ⭐ 142 — 加强了反检测处理的 Puppeteer 实现
- [antidetect](https://github.com/brodev3/antidetect) ⭐ 116 — 管理反检测浏览器配置的命令行工具
- [botbrowser-mcp](https://github.com/tonwe/botbrowser-mcp) ⭐ 3 — 集成 Playwright MCP 的多实例浏览器服务，支持配置管理与实例切换
- [AutoWK](https://github.com/LoseNine/AutoWK) — GitHub 未找到公开仓库

### 自动化 + 指纹注入（with-fingerprints 系列）

- [puppeteer-with-fingerprints](https://github.com/bablosoft/puppeteer-with-fingerprints) ⭐ 461 — 带指纹替换的 Puppeteer 自动化封装
- [playwright-with-fingerprints](https://github.com/bablosoft/playwright-with-fingerprints) ⭐ 346 — 带指纹替换的 Playwright 自动化封装
- [browser-with-fingerprints](https://github.com/bablosoft/browser-with-fingerprints) ⭐ 246 — 带指纹替换的浏览器自动化封装
- [selenium-with-fingerprints](https://github.com/bablosoft/selenium-with-fingerprints) ⭐ 135 — 带指纹替换的 Selenium 自动化封装

### 指纹生成 / 伪造库 / 数据集

- [fingerprint-suite](https://github.com/apify/fingerprint-suite) ⭐ 2,715 — 用于爬虫匿名化的浏览器指纹工具集
- [browserforge](https://github.com/daijro/browserforge) ⭐ 1,383 — 智能生成浏览器请求头与指纹
- [user-agents](https://github.com/intoli/user-agents) ⭐ 1,196 — 按日更新数据的随机 User-Agent 生成库
- [chrome-fingerprints](https://github.com/Vinyzu/chrome-fingerprints) ⭐ 304 — 约 1 万条 Windows Chrome 指纹数据集
- [fingerprint-generator](https://github.com/scrapfly/fingerprint-generator) ⭐ 187 — 浏览器指纹数据生成器

### 指纹检测 / 分析工具

- [FingerprintJS](https://github.com/fingerprintjs/fingerprintjs) ⭐ 29,070 — 免费开源的浏览器指纹识别库
- [creepjs](https://github.com/abrahamjuliot/creepjs) ⭐ 2,583 — 设备与浏览器指纹检测页面
- [browser](https://github.com/mumuy/browser) ⭐ 1,896 — 解析 User-Agent，识别浏览器与设备类型
- [fpscanner](https://github.com/antoinevastel/fpscanner) ⭐ 811 — 可自托管的浏览器指纹与机器人检测
- [Antibot-Detector](https://github.com/scrapfly/Antibot-Detector) ⭐ 690 — 实时识别反机器人、验证码与指纹方案的工具
- [trustdevice-js](https://github.com/trustdecision/trustdevice-js) ⭐ 286 — 开源浏览器设备指纹库
- [DeviceJs](https://github.com/skillnull/DeviceJs) ⭐ 256 — 获取设备信息并生成浏览器指纹的 JS 库
- [get-browser-fingerprint](https://github.com/damianobarbati/get-browser-fingerprint) ⭐ 164 — 异步生成浏览器指纹，返回采集信号与耗时
- [browser-fingerprint](https://github.com/LeonKohli/browser-fingerprint) ⭐ 119 — 演示多种浏览器指纹技术的应用
- [digital-fingerprint](https://github.com/rakeshid03/digital-fingerprint) ⭐ 17 — 用可视化方式展示浏览器指纹能收集哪些数据
- [Firefox-FingerPrint-Analyzer](https://github.com/LoseNine/Firefox-FingerPrint-Analyzer) — GitHub 未找到公开仓库

### 多开 / 环境 / 配置管理

- [donutbrowser](https://github.com/donutbrowser/donutbrowser) ⭐ 5,197 — 主打隐私的反检测浏览器
- [chrome-power-app](https://github.com/zmzimpl/chrome-power-app) ⭐ 1,556 — 开源的多 Chrome 管理工具
- [Chrome-Manager](https://github.com/devilflasher/Chrome-Manager) ⭐ 752 — Chrome 多窗口打开、排列与同步工具
- [ChromiumManager](https://github.com/vtumi/ChromiumManager) ⭐ 157 — 带指纹伪装、代理与 Cookie 同步的多环境浏览器管理
- [camoufox-profile-manager](https://github.com/polyackiy/camoufox-profile-manager) ⭐ 125 — 基于 Camoufox 的自托管反检测配置管理器
- [persona-studio](https://github.com/TechQaiser/persona-studio) ⭐ 98 — 可自托管的反检测浏览器与配置管理器
- [by-chrome-app](https://github.com/bysstudio/by-chrome-app) ⭐ 87 — 指纹浏览器多开、代理与窗口同步管理
- [Browser-Manager](https://github.com/chenyk2016/Browser-Manager) ⭐ 76 — 基于 Electron 的多 Chrome 实例管理工具
- [BrowseForge](https://github.com/nczz/BrowseForge) ⭐ 72 — 带独立配置、REST API、MCP 与 Playwright 的反检测浏览器工作区
- [Camouflow](https://github.com/Tort1k558/Camouflow) ⭐ 68 — 提供多账号配置管理和无代码浏览器自动化的工作区
- [CloakBrowserDesktop](https://github.com/yt2399/CloakBrowserDesktop) ⭐ 32 — 基于 CloakBrowser 的本地浏览器环境管理桌面应用
- [xl-browser](https://github.com/XiaoLop/xl-browser) ⭐ 7 — 指纹浏览器环境管理

### 浏览器扩展 / 插件工具

- [chromium-web-store](https://github.com/NeverDecaf/chromium-web-store) ⭐ 3,402 — 让 ungoogled-chromium 安装并更新 Chrome 网上应用店扩展
- [my-fingerprint](https://github.com/omegaee/my-fingerprint) ⭐ 1,550 — 支持 Chrome、Edge 和 Firefox 的指纹隐私保护扩展

### 远程 / 云浏览器

- [neko](https://github.com/m1k1o/neko) ⭐ 22,879 — 用 Docker 自托管、通过 WebRTC 访问的虚拟浏览器
- [BrowserBox](https://github.com/BrowserBox/BrowserBox) ⭐ 3,949 — 自托管远程浏览器隔离服务，在服务器运行 Chromium 并将会话传输到客户端

### 代理 / IP / 网络工具

- [MyIP](https://github.com/jason5ng32/MyIP) ⭐ 12,680 — IP 工具箱：查地址和地理位置，检测 WebRTC / DNS 泄漏、浏览器指纹、网站可用性和网速
- [awesome-vpn](https://github.com/awesome-vpn/awesome-vpn) ⭐ 7,350 — 每日更新的免费代理节点聚合，包含 vmess、vless、trojan 和 shadowsocks
- [ip-info-api](https://github.com/ihmily/ip-info-api) ⭐ 1,573 — 免鉴权的免费 IP 信息查询接口集合
- [jichangtizi-tuijian](https://github.com/Abao130/jichangtizi-tuijian) ⭐ 1,563 — 2026 机场与 Clash 节点测评，覆盖 IEPL/IPLC 专线、晚高峰测速、套餐价格和优惠码
- [xingjiabijichang](https://github.com/Abao130/xingjiabijichang) ⭐ 341 — 2026 性价比机场与低价梯子推荐，每日更新稳定节点
- [zhuzhai-ip](https://github.com/sc8940020/zhuzhai-ip) ⭐ 226 — 静态和动态住宅代理 IP 资料
- [Proxy-Providers-List](https://github.com/TheGP/Proxy-Providers-List) ⭐ 64 — 各代理服务商报价对照表
- [socks5-proxy](https://github.com/assez/socks5-proxy) — GitHub 未找到公开仓库
- [ispip](https://github.com/gsyunip/ispip) — GitHub 未找到公开仓库
- [jichangtz-tuijian](https://github.com/myikuns/jichangtz-tuijian) — GitHub 未找到公开仓库（机场与网络服务推荐整理）

### 网络测速工具

- [librespeed/speedtest](https://github.com/librespeed/speedtest) ⭐ 15,423 — 可自托管的 HTML5 网速测试，支持 PHP、Node 和多服务器
- [Speed-Test](https://github.com/openspeedtest/Speed-Test) ⭐ 3,916 — 基于原生 JavaScript 和 HTML5 的网络性能测试工具
- [cloudflare/speedtest](https://github.com/cloudflare/speedtest) ⭐ 800 — 针对 Cloudflare 边缘网络的测速组件

### 数据取证 / 调试 / 协议分析

- [HackBrowserData](https://github.com/moonD4rk/HackBrowserData) ⭐ 15,166 — 从多种浏览器导出密码、Cookie 与历史记录的取证工具，面向授权安全研究
- [hindsight](https://github.com/RyanDFIR/hindsight) ⭐ 1,584 — Chrome、Chromium 与 Firefox 的浏览器取证工具
- [debugger-protocol-viewer](https://github.com/ChromeDevTools/debugger-protocol-viewer) ⭐ 904 — Chrome DevTools 协议文档站
- [AI_JS_DEBUGGER](https://github.com/Valerian7/AI_JS_DEBUGGER) ⭐ 772 — 基于 Chrome DevTools 协议的 AI 辅助 JavaScript 调试与分析工具
- [chromium-ipc-sniffer](https://github.com/tomer8007/chromium-ipc-sniffer) ⭐ 421 — 抓取 Windows 上 Chromium 进程间通信的工具

### 教程 / 资源合集 / 文档

- [HeadlessBrowsers](https://github.com/dhamaniasad/HeadlessBrowsers) ⭐ 6,714 — 无头浏览器清单
- [browser-fingerprinting](https://github.com/niespodd/browser-fingerprinting) ⭐ 5,192 — 反机器人系统与浏览器指纹对抗的资料整理
- [awesome-anti-detect](https://github.com/pencil20388-eng/awesome-anti-detect) ⭐ 33 — 反检测浏览器、指纹与自动化资料清单
- [AntidetectBrowser](https://github.com/Abao130/AntidetectBrowser) ⭐ 7 — 2026 年指纹浏览器推荐与对比，收录 Dolphin Anty、Octo Browser、MoreLogin、Hidemyacc、AntBrowser 和 Undetectable
- [anti-detect-browser-tools-tech-comparison](https://github.com/zhaotoday/anti-detect-browser-tools-tech-comparison) ⭐ 1 — 对比 Botasaurus、Patchright、XDriver 等网页采集与浏览器自动化工具
- [Top-antidetect-browser](https://github.com/meimeiblue01/best-antidetect-browser/blob/main/Top-antidetect-browser.md) ⭐ 0 — 指纹浏览器选型与产品对比文档
- [Chromium_FingerPrint_Tutorial](https://github.com/LoseNine/Chromium_FingerPrint_Tutorial) — GitHub 未找到公开仓库
- [browsers-benchmark](https://github.com/techinz/browsers-benchmark) — GitHub 未找到公开仓库

## 插件

- [google-qr-sms-helper](https://github.com/havenicec/google-qr-sms-helper) ⭐ 12,146 — Chrome Manifest V3 扩展，涉及 Google 二维码与短信验证方式切换
- [cookie-editor](https://github.com/Moustachauve/cookie-editor) ⭐ 1,851 — 创建、编辑和删除 Cookie 的浏览器扩展
- [UserAgent-Switcher](https://github.com/ray-lothian/UserAgent-Switcher) ⭐ 1,571 — 可配置的 User-Agent 伪装扩展
- [Chrome-proxy-helper](https://github.com/henices/Chrome-proxy-helper) ⭐ 352 — 为 Chrome 设置代理的扩展
- [VanishMe](https://github.com/XiNian-dada/VanishMe) ⭐ 126 — 伪装浏览器指纹的隐私保护扩展

## 项目地址
[zhaotoday/fingerprint-browser](https://github.com/zhaotoday/fingerprint-browser) ⭐ 854 — 指纹浏览器、代理 IP 与开发资料汇总

## 专业接单
我主要做浏览器和云手机相关的应用开发。有项目想聊，欢迎加我 QQ：6421664。
