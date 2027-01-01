# 指纹浏览器和住宅代理怎么选？三个选型算例

资料日期：2027-01-01 · 来源：[zhaotoday/fingerprint-browser](../README.md) · [浏览器套餐](../README.md#指纹浏览器) · [代理报价](../README.md#代理)

先按每天的操作量筛选套餐，再看并发和团队席位，最后按实际购买单位算总价。下面是根据公开价目做的假设算例，不是性能实测或厂商排名。

## 保存 12 个环境，每天打开 25 次，免费版够用吗？

如果 12 个环境已建好，只看保存数量和每日打开次数，[ixBrowser](https://www.ixbrowser.com/en/pricing) 和 [NSTBrowser](https://www.nstbrowser.io/en/pricing) 的免费版都满足。前者能保存 100 个、每天打开 100 次；后者是 500 个标准环境、每天启动 30 次。

如果必须第一天就新建全部 12 个环境，结论会变。ixBrowser 免费版每天只能新建 10 个，至少需要两天。NSTBrowser 的启动额度也不能当成新建额度，需另查创建限制。

[Hubstudio](https://www.hubstudio.cn/pricing/index.html) 免费版不限环境总数，但每天只能打开 20 次，比需求少 5 次。[DICloak](https://dicloak.cn/pricing) 免费版能保存 5 个环境、每天打开 15 次，两项都不够。

## 100 个云端配置能同时开 100 个窗口吗？

不能从配置数推断并发数。以 [Kameleo 免费版](https://kameleo.io/pricing) 为例，100 个云端配置对应 2 个并发浏览器，另有 300 分钟使用时长和 3 个团队席位。两名成员各运行一个浏览器就用满了并发额度，第三个席位不会增加并发。

团队选型时应分别记录：要保留的配置数、每天新建和启动次数、峰值同时运行数、成员人数，以及所需 API 在该档位是否可用。

## 每月用 6 GB 代理流量，该买多大的包？

按 [IPWO 动态住宅价目](https://www.ipwo.net/pricing/residential-proxies)，5 GB 包为 ¥100，20 GB 包为 ¥350。假设只比较这两档、允许重复购买、没有剩余流量，且不考虑税费和折扣：

- 买两个 5 GB 包：`2 × ¥100 = ¥200`，用完 6 GB 后剩 4 GB。
- 买一个 20 GB 包：支出 ¥350，用完 6 GB 后剩 14 GB。

20 GB 包每 GB 便宜 ¥2.50，但本次多付 ¥150。若流量能结转且下月仍有需求，应按整个有效期重算。按 IP 租期计费的静态代理不能直接套用这个公式。

## 公开仓库都能商用吗？

不能仅凭公开可见或 Star 数量判断。先看具体版本的 `LICENSE`，再核对依赖、预编译内核和云服务条款。没有明确的开源许可时，不要假定拥有修改或再分发权。参见 [GitHub 的仓库许可说明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)。

项目实现、驱动和检测工具也不等价。例如，[WebDriver](WebDriver%20简介.md) 描述自动化控制接口，[Selenium](Selenium%20简介.md) 提供自动化工具；两者都不是浏览器套餐。
