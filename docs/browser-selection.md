# 指纹浏览器和住宅代理怎么选？三个选型算例

资料日期：2027-01-01 · 来源：[zhaotoday/fingerprint-browser](../README.md) · [浏览器套餐](../README.md#指纹浏览器) · [代理报价](../README.md#代理)

选浏览器时，先看每天要新建和打开多少个环境，再看同时要开几个窗口、团队需要多少个席位。买代理时，按实际要买的流量包或租期算总价。下面的例子按假设用量和厂商公开报价计算，不涉及性能实测或厂商排名。

## 保存 12 个环境，每天打开 25 次，免费版够用吗？

如果 12 个环境都已建好，只考虑环境总数和每日打开次数，[ixBrowser](https://www.ixbrowser.com/en/pricing) 和 [NSTBrowser](https://www.nstbrowser.io/en/pricing) 的免费版都够用。前者能保存 100 个环境，每天可打开 100 次；后者能保存 500 个标准环境，每天可启动 30 次。

如果必须在第一天建好全部 12 个环境，ixBrowser 免费版就不够用：每天最多新建 10 个，至少要分两天。至于 NSTBrowser，每日启动次数不等于新建次数，还得单独确认新建上限。

[Hubstudio](https://www.hubstudio.cn/pricing/index.html) 免费版不限环境总数，但每天只能打开 20 次，比需求少 5 次。[DICloak](https://dicloak.cn/pricing) 免费版能保存 5 个环境、每天打开 15 次，两项都不够。

## 100 个云端配置能同时开 100 个窗口吗？

不一定。配置数和并发数是两项不同的限制。以 [Kameleo 免费版](https://kameleo.io/pricing) 为例，虽然能保存 100 个云端配置，但同时只能运行 2 个浏览器。套餐还包含 300 分钟使用时长和 3 个团队席位。两名成员各开一个浏览器，就用完了并发额度。即使还有一个空席位，也不能再开一个浏览器。

给团队选套餐时，先列出要保留的配置数、每天新建和启动的次数、最忙时要同时运行的浏览器数，以及使用人数。如果需要调用 API，还要确认所选套餐是否支持。

## 每月用 6 GB 代理流量，该买多大的包？

按 [IPWO 动态住宅价目](https://www.ipwo.net/pricing/residential-proxies)，5 GB 包为 ¥100，20 GB 包为 ¥350。假设只比较这两档，账户里没有剩余流量，可以重复买包，且不计税费和折扣：

- 买两个 5 GB 包：`2 × ¥100 = ¥200`，用完 6 GB 后剩 4 GB。
- 买一个 20 GB 包：支出 ¥350，用完 6 GB 后剩 14 GB。

20 GB 包每 GB 便宜 ¥2.50，但这次买它反而要多花 ¥150。如果剩余流量可以结转，下个月也用得上，就要按整个有效期的用量重新算。静态代理按 IP 租期收费时，不能直接套用这个算法。

## 公开仓库都能商用吗？

不能只看仓库是否公开、Star 有多少。先看所用版本的 `LICENSE`，再核对依赖、预编译内核和云服务各自的条款。如果项目没有明确的开源许可，不要默认自己有权修改或再分发。参见 [GitHub 的仓库许可说明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)。

还要分清项目实现、驱动和检测工具各自的用途。例如，[WebDriver](WebDriver%20简介.md) 描述自动化控制接口，[Selenium](Selenium%20简介.md) 提供自动化工具；两者都不是浏览器套餐。
