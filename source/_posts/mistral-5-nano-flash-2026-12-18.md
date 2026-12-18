---
title: "Mistral 5 Nano 和 Flash 发布：95B 能跑单张 Hopper，API 预览价每百万输入 0.105 美元起"
date: 2026-12-18
updated: 2026-12-18
tags:
  - Mistral
  - 开源模型
  - AI资讯
categories:
  - AI资讯
cover: https://xiaa.dpdns.org/file/1797555571865_mistral-5-nano-flash-2026-12-18.png
description: "Mistral 12 月 17 日预览发布 Mistral 5 Nano 与 Flash，95B 的 Nano 能跑单张 Hopper GPU，API 预览定价与许可证条件一并说清。"
---
Mistral 昨天发了两个新模型，名字有点皮，官方昵称叫 NemoChonks。正式名是 Mistral 5 Nano 和 Mistral 5 Flash，12 月 17 日以预览版发布。跟英伟达的 Nemotron Coalition 一起预训练，后训练由 Mistral 自己做。

先说尺寸。Nano 是 95B 参数、激活约 7B，官方说能在单张英伟达 Hopper GPU 上跑，也就是 H100、H200 这一档。Flash 大得多，422B 参数、激活约 24B。两个都是混合专家架构，每次真正干活的只是其中一部分，所以总参数看着吓人，实际算力没那么夸张。

成绩方面要分清谁说的。Flash 在 Artificial Analysis 智能指数上是 40.4 分，这是 Mistral 官方稿里引用的数字。官方还说它跟 DeepSeek、GLM、Qwen 的最新模型打平，体积却小不少。这类横向对比是厂商口径，我没法替你复现，听听就好，真要选型还是拿自己的任务去测。

编码那部分官方给了一个挺具体的例子。他们把自己代码仓库里 200 个已合并的 PR 变成测试任务，这些 PR 没进训练集。结果从一年前 Devstral 2 的 6%，到 10 月 Mistral Large 4 的 60%，再到这次 Flash 的 77%。内部测试，口径在人家手里，但至少比只报公开榜单实在一点。

价格是实打实能核对的。预览期 API 定价：Flash 每百万 token 输入 0.21 美元、缓存输入 0.025 美元、输出 0.60 美元；Nano 正好半价，输入 0.105 美元、缓存输入 0.0125 美元、输出 0.30 美元。权重可以去 Hugging Face 下载，也能在 OpenRouter 和 Mistral 自家平台上直接用，付费用户在 Mistral Vibe 里也能用。

许可证叫 Mistral Ecosystem Open-Weight 5，官方形容为改版 MIT，大意是除非你靠它赚很多钱，比如做模型托管或者本身是大公司，否则免费使用，测试和跑分也允许。具体门槛写在哪、怎么算，官方稿里没展开，真要商用得去读许可证原文，别只看这一句概括。

还有个细节值得留意。官方花了不小篇幅讲网络防御，说 Nano 在 Artificial Analysis 的防御类任务上跟一个体积是它 28 倍的模型并列最高分，同时拒绝恶意请求的比例很高。合法的红队和渗透测试要走他们的 Cyber Program，得先做身份核验。普通读者用不上这部分，知道有这道门就行。

我的看法是，这次发布的信号不在榜单，在尺寸。95B 能塞进单张卡，意味着不少团队不用再租一排 GPU 也能把开源模型跑在自己机房里。预览版还会改，别急着把生产系统全押上去，先拿 API 试一轮自己的活儿更稳。

来源：Mistral 官方博客《Mistral 5. Nano and Flash》，2026 年 12 月 17 日发布。