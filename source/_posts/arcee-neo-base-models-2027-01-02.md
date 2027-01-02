---
title: "Arcee Neo 两款基座模型开放权重：426B 把中间层跑三遍，普通电脑还是跑不动"
date: 2027-01-02
updated: 2027-01-02
tags:
  - Arcee
  - 开源模型
  - 大模型
categories:
  - AI资讯
cover: https://xiaa.dpdns.org/file/1798851520054_arcee-neo-base-models-2027-01-02.png
description: "Arcee AI 1 月 1 日开放 Neo-Flash-Base 与 Neo-Lite-Base 两款基座模型权重，上下文均为 512K；它们不是聊天模型，BF16 权重分别约 852GB 和 413GB。"
---
新年第一天，Arcee AI 把两款新模型的权重放了出来。先说清一个容易误会的地方：这不是能直接聊天的产品，是基座模型。下载下来问它问题，它未必按你想的方式答。

两款模型叫 Neo-Flash-Base 和 Neo-Lite-Base，是 Arcee Neo 系列的头两款，官方定位是第二代预训练语言模型。权重放在 Hugging Face，许可证是 OpenMDW-1.1。

Flash 这款总参数 426B，训练用了 18 万亿 tokens。它有个挺特别的做法，叫层循环。模型本身 48 层，前 12 层和后 12 层各跑一次，中间 24 层跑三遍，中间三遍共用同一组权重。这样有效深度从 48 层变成 96 层。单遍激活参数 7.04B，把重复跑的算进去，每 token 的权重激活量是 13.19B。重复计算不是免费的，这笔账官方在模型卡里写得挺坦白。

Lite 小一些，总参数 206B，每 token 激活 4.07B，训练数据 65 万亿 tokens，官方说用了合成数据扩充语料。两款上下文都是 524,288 tokens，也就是常说的 512K。

门槛在哪？权重体积。Flash 的 BF16 版下载约 852GB，预打包版约 340GB；Lite 的 BF16 版约 413GB，预打包版约 215GB。官方测试配置是四张 NVIDIA GB300。家里电脑想跑，先别想了。

效果怎么样？目前能看的只有官方模型卡里一张代码损失曲线，没有常规基准分数表，也没有第三方复测。官方说后训练版本之后会发，技术报告也在路上。在那之前，参数和结构是事实，强不强还没定论。

对普通读者，这条新闻的看点其实是层循环这个思路：不加参数，把中间层多跑几遍换深度。值不值得，接下来就看后训练版出来后，别人能不能复现出像样的成绩。

来源：Arcee AI 官方模型卡 Neo-Flash-Base（https://huggingface.co/arcee-ai/Neo-Flash-Base）与 Neo-Lite-Base（https://huggingface.co/arcee-ai/Neo-Lite-Base），2027-01-02 核对。