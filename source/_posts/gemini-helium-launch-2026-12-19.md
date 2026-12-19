---
title: "谷歌发布 Gemini Helium：输出少四成，价格没涨，专为高频活儿而来"
date: 2026-12-19
updated: 2026-12-19
tags:
  - Gemini
  - 谷歌
  - AI模型
categories:
  - AI资讯
cover: https://xiaa.dpdns.org/file/1797642007813_gemini-helium-launch-2026-12-19.png
description: "谷歌 12 月 18 日发布 Gemini Helium，API 输入 1.50 美元、输出 7.50 美元每百万 tokens，输出比上一代少 40% 以上。"
---
谷歌 12 月 18 日发布了 Gemini Helium。定位写得很直白：给高频工作流、并行子智能体和复杂日常任务用的快模型。它对标的是上一代 Gemini Hydrogen，卖点不是「更聪明一大截」，而是同样的活儿少花钱、少等一会儿。

先说价格，这个最实在。API 每百万输入 tokens 1.50 美元，输出 7.50 美元，上下文窗口 100 万 tokens。谷歌官方博客就是这么写的。跟 Hydrogen 同价，没涨。

那便宜在哪？谷歌说，在默认思考档位下，Helium 能达到 Hydrogen 最高档的智能分数，输出 tokens 却少了 40% 以上。输出是计费的大头，少输出就等于少花钱。内部实时编程测试里，中档思考时估算成本降了 20% 到 30%，最高档 xhigh 时编程轮次完成速度最高快一倍。这些是谷歌自己的内部测试，外部还没独立复核，先当厂商口径看。

跑分方面，谷歌引用 Artificial Analysis Intelligence Index v5.1：Helium 在 xhigh 档 55 分，Hydrogen 是 50 分。长上下文也有个数字：GraphWalks 在 256k 到 1M tokens 区间，Helium 86.8%，Hydrogen 58.5%。这些都是发布稿里公布的成绩，口径以谷歌为准。

普通人能在哪用上？发布当天就开始推送：Gemini API、Google AI Studio、Google Antigravity、Gemini for business、Gemini app，还有 Google AI Pro 和 Ultra 订阅者在搜索 AI Mode 里也能用。它还成了本周早些时候上线的 Gemini agent 的默认模型。推送是分批的，你的账号里还没出现不奇怪。

说句实在的，这类「快模型」对普通人的意义不在跑分。以前让 AI 干多步骤的活儿，慢和贵是两个坎：查资料、改文件、来回调用工具，每一步都要等、都要花钱。输出少四成、速度快一倍，意味着同样的预算能多跑几轮。写代码的人感受最明显，日常用 Gemini app 的人，感受到的会是回复更快、多步骤任务更不容易中途掉链子。

要注意的也有。官方稿没说 Hydrogen 什么时候退役，也没说免费用户在搜索 AI Mode 里什么时候能用上，这两点别听二手消息猜，以官方后续公告为准。还有，思考档位分好几档，档位越高越慢越贵，真用 API 的人记得按任务选档，别默认全开最高档。

还有个细节值得说：这次谷歌给 Helium 重新加回了 minimal 思考档位，专门给延迟敏感和高频调用的场景。思考档位这件事，本质是拿时间和钱换质量。简单分类、批量改写这类活儿开低档就够，复杂推理再往上加。以前很多模型默认往高档跑，用户为用不上的思考深度买单。现在档位分得细，账算得清，对调用量大的人是实打实的省钱。普通用户不用操心这个，app 里默认档位已经替你选好了，知道有这么回事就行。

来源：Google 官方博客《Gemini Helium: fast AI for high-volume workloads》，2026 年 12 月 18 日。